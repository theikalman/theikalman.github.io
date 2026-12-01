---
layout: post
title:  "Exploring Cron for Execution"
date:   2026-12-01 15:33:00
categories: Dev Documentation
tags:
    - Development
    - Documentation
    - DevOps
    - Linux
    - System Design
---

![An engineer at a desk late at night, thinking over cron logs on a laptop](/postimages/cron-late-night-debugging.jpg)

Every engineer has a soft spot for cron. Need to purge old logs at midnight?
Drop a line in crontab. Send a Monday morning digest? Cron. Renew an SSL
certificate? Cron. It is so quietly reliable for those everyday chores that
when we need something to "run on a schedule," reaching for cron feels less
like an architecture decision and more like muscle memory.

That muscle memory is what led me down a rabbit hole recently.

I was working on a backup system where a scheduled job scans a file index and
publishes events to a queue, leaving separate workers to do the actual heavy
lifting of backing up the files. On paper, splitting the publisher from the
worker felt clean. The cron job was small, fast, and simple.

Then I started poking at the edges during design review, and a few nagging
questions wouldn't leave me alone:

- What happens if we deploy a new binary while the publisher is halfway
  through scanning the file index?
- What happens if the index grows so large that the publisher is still running
  when the next scheduled tick fires?
- And what if one machine isn't enough anymore? If I spin up a second box to
  share the load, both cron daemons will wake up on the exact same minute and
  publish every event twice.

The more I thought about it, the more I realized I was asking cron to keep
promises it never actually made. I wanted to separate what cron *really* does
from what we tend to assume it does, and see just how far I could push a
cron-triggered executable before I had to abandon it.

## How cron actually works under the hood

Before breaking things, it helps to look at how minimal cron really is. A
crontab entry is just five time fields and a command:

```
# ┌───────── minute (0-59)
# │ ┌─────── hour (0-23)
# │ │ ┌───── day of month (1-31)
# │ │ │ ┌─── month (1-12)
# │ │ │ │ ┌─ day of week (0-6, Sunday is 0)
# │ │ │ │ │
  0 2 * * *  /usr/local/bin/backup.sh
```

Whether you put that in your user's `crontab -e`, drop a file into
`/etc/cron.d/`, or place a script inside `/etc/cron.daily/`, the execution
model never changes. Once every minute, the cron daemon wakes up, scans its
tables, spawns any command whose schedule matches the current wall-clock
minute, and immediately goes back to sleep.

Looking at that loop, I realized the entire contract of cron fits into a single
sentence:

> If the cron daemon is awake on this machine at a matching minute, it will
> fork and exec your command.

Everything we usually take for granted in modern job runners is conspicuously
absent from that contract. Cron does not know if your command finished, if it
exited with an error, if the machine was powered off when the clock struck
02:00, or if another copy is already running. Cron is purely a trigger,
not an executor. The moment your process starts, you are completely on your
own.

## Why we still love it (and when that's fine)

To be fair, cron has survived since the 1970s, with Paul Vixie's 1987 rewrite
still powering Debian's `cron` and RHEL's `cronie` today, for good reason. It
is pre-installed on virtually every Linux box. There is no cluster to babysit,
no state database to migrate, and virtually zero idle overhead. Even its
five-field syntax has become the universal language for schedules across
Kubernetes, GitHub Actions, and AWS EventBridge.

And for a huge category of tasks, cron's bare-bones contract is plenty.
Deleting temp files older than seven days or running `certbot renew` twice a
day works beautifully because those operations don't care if one tick gets
skipped or if two ticks run back-to-back. `certbot` checks certificate
expiry on disk before doing anything; if a run is missed, the next run catches
it, and if it runs twice, the second run is a harmless no-op.

My backup publisher, however, wasn't `certbot`.

## Breaking cron in a small lab

Reading man pages is one thing, but I wanted to watch cron misbehave in real
time. I spun up a throwaway Debian 13 container (`python:3.13-slim` plus the
`cron` package) and fed it a crontab specifically designed to fail in all the
ways I worried about in production:

```
# Every minute: record that cron fired.
* * * * * root date +\%T >> /lab/tick.log
# Every minute: a 150s job with no protection.
* * * * * root /usr/local/bin/slow-job.sh nolock
# Every minute: the same job behind flock.
* * * * * root flock -n /run/lock/slow.lock /usr/local/bin/slow-job.sh flock || echo "$(date +\%T) flock skipped" >> /lab/slow.log
# Once a minute: dump the environment cron gives a job.
* * * * * root env | sort > /lab/env.txt
# A failing job that prints to stdout. Where does this output go?
* * * * * root echo "something broke" && false
```

`slow-job.sh` simply wrote a start timestamp, slept for 150 seconds, and
wrote an end timestamp, meaning every run deliberately outlived its one-minute
schedule. I let the container run for four and a half minutes, stopped it for
three minutes to simulate a sudden reboot or node outage, and started it back
up.

Even in that ten-minute experiment, almost every production horror story
showed up in the logs.

### The silent holes in time

When I checked `tick.log` after restarting the container (running in UTC), the
outage between `12:18:21` and `12:21:22` looked like this:

```
12:14:01
12:15:01
12:16:01
12:17:01
12:18:01
            <- container stopped at 12:18:21
            <- 12:19, 12:20 and 12:21 never happen
            <- container started again at 12:21:22
12:22:01
12:23:01
```

Cron has no memory. When the container came back at `12:21:22`, cron didn't
look backward to see what it missed; it just waited for `12:22:01`. Worse,
four `slow-job.sh` processes were actively running when I stopped the
container. They were killed mid-execution, never wrote an "end" line, and
were never retried. (`anacron` solves missed runs for laptops, but only at
daily granularity, useless when you're running jobs every few minutes.)

### The pile-up

Meanwhile, the unprotected `nolock` job was happily stacking on top of itself:

```
12:14:01 nolock start pid=23
12:15:01 nolock start pid=49
12:16:01 nolock start pid=71
12:16:31 nolock end   pid=23
12:17:01 nolock start pid=99
12:17:31 nolock end   pid=49
12:18:01 nolock start pid=127
```

By `12:16:01`, three copies of the same script were running concurrently. In
my lab they were just sleeping; in my backup publisher, they would have been
reading the same index, hammering the database, and publishing duplicate
events. Wrapping the command in `flock -n` fixed the pile-up by skipping new
ticks while the lock was held, though that introduces a subtle trap I'll come
back to in a moment.

### Failures that vanish into thin air

My favorite failure in the lab was `echo "something broke" && false`. It
crashed every single minute, seven times in total, and left zero trace.
Traditionally, cron emails stdout/stderr to the user via a local Mail Transfer
Agent. Inside a minimal container, or most modern cloud VMs, there is no MTA
installed, so Debian's cron simply discards the output. If I hadn't written
that line myself, I would never have known it was failing. And if a job never
fires at all because the daemon died, there isn't even an exit code to
ignore.

### Environment surprises and clock quirks

Dumping `env` from inside cron also reminded me why "it works in my terminal"
is the classic cron bug:

```
HOME=/root
LOGNAME=root
PATH=/usr/bin:/bin
PWD=/root
SHELL=/bin/sh
```

No `.bashrc`, `/bin/sh` instead of `bash`, and `/usr/local/bin` isn't even on
`PATH`, meaning `python3` in this container wasn't found unless called by its
full path. Add in the classic gotchas, needing to escape `%` as `\%`, remembering
a trailing newline at the end of the file, local timezone drift across
servers, daylight saving jumps, and the fact that `0 0 1 * 1` runs on the 1st
*and* every Monday, and you start realizing how fragile a raw crontab can be.

Stepping back from the lab, cron's actual delivery guarantee is neither
*at-least-once* nor *at-most-once*. It is **"roughly once, on a single healthy
machine, assuming nothing takes longer than expected."**

## When the script grows into a real service

That brought me back to my original three questions about the backup
publisher. Once a cron job isn't a five-line cleanup script anymore, how do
you actually scale it, deploy it, and keep it from corrupting state?

### Scaling up vs. scaling out

If the file index grows and the executable needs more RAM or CPU to chew
through it, *vertical scaling* is effortless. You resize the VM, and because
everything still runs on one box, cron doesn't care. You pay 24/7 for peak
capacity that you might only use for twenty minutes a night, which isn't great
for your cloud bill, but operationally it's friction-free.

*Horizontal scaling* is where cron hits a brick wall. The golden rule of
scaling any service horizontally is to keep workers stateless and coordinate
shared work externally. Cron gives you neither. If my publisher tracks its
index offset in memory, a restart wipes it out. If I put the same crontab on
three servers to split the load, all three wake up at `02:00` and scan the
exact same index. A local `flock` on `/run/lock` only protects a machine from
itself, not from the machine next to it.

To scale a cron-triggered executable across multiple machines, I had to stop
relying on the scheduler for coordination and move that responsibility into a
shared datastore:

- **Static partitioning:** Give each server an explicit slice of the work, for
  instance, node A only scans tenant IDs ending in `0-4`, and node B handles
  `5-9`. It works, though you still have to manually rebalance if a node dies.
- **Atomic database claiming:** Store pending work items in Postgres and let
  every instance wake up at the same time and claim batches using
  `SELECT ... FOR UPDATE SKIP LOCKED`. Now ten cron instances can collide on
  the exact same second without duplicating a single item.
- **Keep cron tiny, scale the workers:** Put a single lightweight trigger
  behind a distributed lock (like Postgres advisory locks or Redis `SET NX`)
  whose only job is to enqueue work, while stateless workers scale out
  horizontally to drain the queue.

### Shipping updates without breaking mid-run

The deployment story turned out to have its own set of surprises. On a
traditional VM, setting up CI/CD for a cron executable feels almost too easy:
there are no open HTTP sockets to drain and no load balancers to toggle. Your
pipeline builds the binary, copies it to the box, and finishes.

Until a deploy happens *while* the job is running.

On Linux, if your CI/CD pipeline tries to `scp` or `cp` a new binary directly
over an executable that is currently running, the kernel rejects it with
`Text file busy` (`ETXTBSY`). To deploy safely, your pipeline has to write the
artifact to a temporary path like `publisher.new` and atomically `mv` it over
the old path. Even then, the Linux kernel keeps executing the old unlinked
inode in memory until the active run finishes, while the next minute's cron
tick launches the brand-new binary. Without a lock between them, two different
versions of your code will happily run side-by-side.

I also learned the hard way that deploying binaries through CI/CD while
editing `crontab -e` by hand is a recipe for configuration drift. Keeping the
schedule in `/etc/cron.d/backup-publisher` and deploying it alongside the
binary in the same pipeline keeps the schedule, flags, and code in lockstep.
(And if you live in a containerized world like ECS or Kubernetes, bundling
`crond` inside a Docker image feels backwards: you fight PID 1 signal
handling, stdout log shipping gets messy, and every deployment forces a painful
choice between killing a running job mid-flight or setting a massive grace
period that slows down every release.)

## Hardening the executable itself

Despite all these sharp edges, I didn't want to spin up a distributed workflow
engine if a single VM could do the job safely. If you can't make cron smarter,
you have to make the executable itself defensive enough to survive cron's
blind spots.

Here is the checklist I ended up building into the executable before trusting
it with production backups:

1. **Read work from persisted state, not the clock.** Instead of telling the
   publisher "scan files modified in the last hour", which silently loses data
   if a run is skipped, have it track a durable cursor or query for rows marked
   `pending`. If a reboot kills the process halfway through, the next run
   picks up right where it left off.
2. **Make every action idempotent.** Since cron cannot guarantee *at-most-once*
   execution, the executable has to tolerate running twice on the same input.
   Publishing events with deterministic idempotency keys means a duplicate scan
   becomes a harmless no-op downstream.
3. **Never use `flock` without `timeout`.** Earlier I noted that `flock -n`
   stops runs from piling up. The catch is that if a job hangs forever on a
   stuck network socket while holding the lock, every future run is skipped
   silently, turning an overlap bug into a permanent outage. Pairing them bounds
   the blast radius:

   ```bash
   * * * * * timeout -k 10 55s flock -n /run/lock/publisher.lock /usr/local/bin/publisher
   ```
4. **Trap `SIGTERM` for clean exits.** When a deploy script or VM reboot
   interrupts a run, the OS sends `SIGTERM` before `SIGKILL`. Catching
   `SIGTERM` lets the loop finish the current file, flush its cursor to disk
   or Postgres, and exit cleanly instead of leaving half-written state behind.
5. **Emit structured logs and a dead man's switch.** Never rely on cron's
   `MAILTO`. Write structured logs directly to journald or a file, exit
   non-zero on failures, and have the executable ping an external heartbeat
   endpoint (like Healthchecks.io or a Prometheus push metric) as its very
   last step. That way, an alert fires both when the job crashes *and* when
   the server was down and never triggered at all.

## What I walked away with

Looking back at that backup design, exploring cron's failure modes changed how
I treat scheduled tasks in general:

- **Treat cron purely as a clock tick.** Let the schedule decide *when to
  wake up*, and let persisted state decide *what work needs to be done*.
- **Design the executable as if the scheduler is unreliable.** Because it is.
  Idempotency, `SIGTERM` handling, and atomic binary deploys belong in your
  service regardless of what triggers it.
- **Bound your locks.** `flock` without `timeout` just trades loud pile-ups
  for silent starvation.
- **Monitor for silence.** A crashed job leaves a stack trace; a missed cron
  tick leaves nothing at all.

Cron isn't broken, it's just radically honest about how little it does. Once
you stop asking it to be an executor and build your binary to handle the rest,
that 50-year-old daemon still holds up remarkably well.

## On the next post

As much as hardening a cron executable can carry a single-node job, there
comes a point where wrapping state tracking, retries, and distributed locking
around a binary starts feeling like you are reinventing an orchestration
engine by hand, especially when a workflow spans multiple steps and needs to
resume right from step 47 after a worker crash rather than starting over.

In the next post, I'll explore the other end of the spectrum: [durable execution](https://temporal.io/blog/what-is-durable-execution)
engines like [Temporal](https://github.com/temporalio/temporal) and
[Netflix Conductor](https://conductor-oss.org/), and how they
rethink scheduled, multi-step workloads from the ground up.

