---
layout: default
title: How I stopped my Kafka pipeline from losing or duplicating alerts
---

# How I stopped my Kafka pipeline from losing or duplicating alerts

I built a small streaming system that watches login and web traffic for three kinds of attacks: password brute-forcing, logins from two countries minutes apart, and uploads far larger than a user's normal. Detecting them turned out to be the easy part. The hard part was a question that sounds simple: if the detector crashes halfway through, what happens to the alert it was about to save?

There are two bad answers. The alert disappears, or it shows up twice. In a security tool, the first means a missed attack and the second means an analyst chasing the same incident twice. Here's how I got neither.

## The setup

Events flow through Kafka into a Python detector. When the detector spots an attack, it writes an alert to Postgres, and a FastAPI service serves those alerts to dashboards.

```text
generator -> Kafka (3 partitions) -> detector -> Postgres -> REST API
```

A test generator produces about 20 events per second for 50 simulated users, with attacks planted at random so I can check the results.

## Where alerts get lost

A Kafka consumer tracks its progress with an offset: a bookmark that says "I've handled everything up to here." By default, the client saves that bookmark automatically, on a timer.

That timer is the problem. Picture this order of events:

1. The detector reads an event and decides it's an attack.
2. The client auto-saves the offset. Kafka now considers the event done.
3. The detector crashes before writing the alert to Postgres.

When it restarts, it picks up after the saved offset. The event is never read again, and the alert is gone.

## Fix #1: only save the bookmark after the work is done

I turned off automatic offset storage and saved each offset myself, only after the event was fully processed and any alert was written:

```python
consumer = Consumer({
    "bootstrap.servers": "localhost:9092",
    "group.id": "detector",
    "enable.auto.offset.store": False,   # I decide when an event is "done"
})

msg = consumer.poll(1.0)
alert = detect(msg)
if alert:
    save_alert(alert)          # write to Postgres first
consumer.store_offsets(msg)    # then mark the event as handled
```

Now a crash can only happen *before* the bookmark moves, so on restart the detector reads that event again. Nothing is lost. This is called **at-least-once delivery**.

But "at least once" has a catch: sometimes it's twice.

## Where alerts get duplicated

Say the detector writes the alert, then crashes before saving the offset. On restart it re-reads the same event, detects the same attack, and writes the same alert again.

## Fix #2: make the second write do nothing

Every event has a unique `event_id`, and every alert comes from one rule. So "the same alert" has a precise meaning: the same `(event_id, rule)` pair. I put a unique constraint on that pair and let Postgres ignore repeats:

```sql
INSERT INTO alerts (alert_id, event_id, rule, user_id, severity, details, ...)
VALUES (...)
ON CONFLICT (event_id, rule) DO NOTHING;
```

A replayed event now runs through the detector, produces the identical alert, and the insert quietly does nothing. A write that's safe to repeat like this is called **idempotent**.

Put the two fixes together and you get the result I wanted: replays can happen, but they can't change the outcome. Alerts are never lost and never duplicated.

## Why not use Kafka's exactly-once mode?

Kafka has transactions that promise "exactly once." I looked at them first, but they only cover writes back into Kafka. My alerts go to Postgres, which sits outside that guarantee. A unique constraint was simpler and got me the same result.

## Two smaller decisions that mattered

**Partition by user.** Kafka only keeps events in order within a partition. Every rule compares a user's event with that user's earlier events, so I used `user_id` as the message key. All of one user's events land on the same partition in order, and each detector can keep its own users' state without coordinating with the others.

**Use the time inside the event, not the clock.** If the detector falls behind and then catches up, it processes a minute of events in a second. Measuring "10 failed logins in 60 seconds" with the wall clock would get that wrong. Using each event's own timestamp keeps the answer the same no matter when processing happens.

## Did it work?

In a local run, the detector saved 63 alerts across all three rules. Every one I checked matched a planted attack. The next step on my list is a script that reports precision and recall per rule, so that claim rests on numbers instead of spot checks.

## What I'd change at scale

- Run 3+ Kafka brokers with replication instead of one.
- Move each user's detection state out of memory so a restart doesn't wipe it.
- Track consumer lag per partition, and alert when it keeps growing.

## The takeaway

Any pipeline that can replay data needs an answer for "what if this runs twice?" That includes trading systems replaying a market data feed after a disconnect. My answer was simple: mark work done only after it's saved, and make saving the same thing twice harmless.

The full code and design doc are on [GitHub](https://github.com/Manali0899/realtime-anomaly-detection).
