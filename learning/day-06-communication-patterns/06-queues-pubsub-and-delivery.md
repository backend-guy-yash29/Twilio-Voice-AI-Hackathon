# Day 6, part 6: Message queues, pub/sub, brokers and delivery guarantees

Parts 2 to 5 were about a client or a provider talking to a server directly. Inside a backend, services often shouldn't talk directly at all: one drops a message into a **broker**, another picks it up when it's ready. This is **asynchronous messaging**, and it's the backbone of most system design answers. This file covers the foundations; Kafka internals and queue tuning come later in the system design plan.

Back to the overview: [notes.md](notes.md). Previous: [05-webhooks.md](05-webhooks.md). Next: [07-webrtc.md](07-webrtc.md).

## 1. Why put something between two services

- With a direct call (HTTP, gRPC), the caller **waits** and both services must be up at the same moment. If the callee is slow or down, the caller is too. That's **tight coupling**.
- A message in between gives you:
  - **Decoupling in time**: the producer writes and moves on; the consumer processes later, even if it was down when the message was sent.
  - **Buffering / load levelling**: a burst of 10,000 events sits in the queue; consumers work through it at their own pace instead of falling over.
  - **Scaling**: add more consumers to drain faster.
  - **Fan-out**: one event, many interested services, and the producer doesn't need to know who they are.
  - **Reliability**: the broker stores messages durably (on disk, replicated) until they're handled.
- The costs: eventual consistency (the work happens "soon", not now), duplicates and ordering to think about (sections 6 to 8), and one more system to run and monitor.
- Rule of thumb: **sync call** when the caller needs the answer to continue (check a balance, call the LLM); **async message** when it just needs the work to happen (send a receipt, write a summary, update the CRM).

## 2. Message queue: one message, one consumer (point to point)

- A **producer** puts messages in a **queue**; **consumers** take them out. Each message is processed by **one** consumer.
- Several consumers on one queue = **competing consumers**: the queue spreads the work across them. That's how you scale workers.
- A message isn't deleted when it's taken, only when the consumer **acknowledges** it after finishing. If the consumer crashes first, the message becomes visible again and someone else gets it (section 6).
- Examples: AWS SQS, RabbitMQ queues, Celery tasks on Redis or RabbitMQ (what you've used for background jobs), Sidekiq, BullMQ.
- The same idea inside one process is `asyncio.Queue` (Day 4's producer/consumer):

```python
import asyncio, random
random.seed(1)

async def producer(q: asyncio.Queue):
    for i in range(1, 7):
        await q.put(f"call-{i}")        # e.g. "summarise this finished call"
    print("producer: 6 jobs queued, moving on")

async def worker(name: str, q: asyncio.Queue):
    while True:
        job = await q.get()             # each job goes to exactly ONE worker
        await asyncio.sleep(random.uniform(0.05, 0.2))
        print(f"{name} finished {job}")
        q.task_done()

async def main():
    q = asyncio.Queue(maxsize=100)      # bounded: a full queue makes producers wait (backpressure)
    workers = [asyncio.create_task(worker(f"w{n}", q)) for n in (1, 2)]
    await producer(q)
    await q.join()                      # wait until every job is done
    for w in workers: w.cancel()

asyncio.run(main())
# producer: 6 jobs queued, moving on
# w1 finished call-1
# w2 finished call-2
# w1 finished call-3
# w2 finished call-4
# w1 finished call-5
# w2 finished call-6
```

- An in-process queue dies with the process. A **broker** is the same idea as a separate, durable, networked service.

## 3. Pub/sub: one message, every subscriber

- A **publisher** sends a message to a **topic**; **every subscriber** of that topic gets its own copy.
- The publisher doesn't know or care who's listening. Adding a new consumer (analytics, fraud checks) means subscribing; the publisher doesn't change.
- Queue vs pub/sub in one line: a queue **divides** the work, a topic **copies** the news.
- Combined in practice: each subscribing **service** gets a copy, and inside that service several instances share their copy as competing consumers. In Kafka that's a **consumer group**; on AWS it's **SNS topic → one SQS queue per service**.

```python
import asyncio

class Topic:
    """Pub/sub: every subscriber gets its own copy of every message."""
    def __init__(self):
        self.subs: dict[str, asyncio.Queue] = {}
    def subscribe(self, name):
        self.subs[name] = asyncio.Queue()
        return self.subs[name]
    async def publish(self, msg):
        for q in self.subs.values():
            await q.put(msg)

async def service(name, q):
    msg = await q.get()
    print(f"{name} got {msg!r}")

async def main():
    topic = Topic()
    services = [service(n, topic.subscribe(n)) for n in ("billing", "analytics", "crm-sync")]
    await topic.publish("call.completed CA123")      # one publish ...
    await asyncio.gather(*services)                  # ... three independent copies

asyncio.run(main())
# billing got 'call.completed CA123'
# analytics got 'call.completed CA123'
# crm-sync got 'call.completed CA123'
```

## 4. Message brokers: the common ones

- A **broker** is the server that stores and routes messages. Four you should be able to compare:
- **RabbitMQ** (classic message broker): producers send to an **exchange**, which routes to **queues** by rules (direct = exact key, fanout = every bound queue, topic = pattern like `call.*`). Messages are **deleted after ack**. Strong at flexible routing, per-message acks, priorities. Push-based to consumers.
- **Apache Kafka** (distributed log): a topic is split into **partitions**; each partition is an append-only **log** on disk. Messages are **kept for a retention period** (days) whether read or not. Consumers track their own position (**offset**) and can rewind and **replay**. Order is guaranteed **within a partition** (messages with the same key go to the same partition). Huge throughput; the standard for event streaming, analytics pipelines and event sourcing. Pull-based.
- **AWS SQS / SNS** (managed): SQS is a queue (no servers to run; standard queues are at-least-once with best-effort order; FIFO queues keep order per group and dedupe), SNS is pub/sub that fans out to SQS queues, HTTP endpoints, email, SMS.
- **Redis**: Lists as simple queues (Celery uses them), **Pub/Sub** that is fire-and-forget (if no subscriber is connected, the message is gone; great for pushing to WebSocket gateways, bad for anything that must not be lost), and **Streams** (a log with consumer groups and acks, a small Kafka).

| | Queue (RabbitMQ, SQS) | Log (Kafka, Redis Streams) | Redis Pub/Sub |
| --- | --- | --- | --- |
| After a message is handled | Deleted | Kept until retention ends | Never stored |
| Replay old messages | No | Yes (rewind the offset) | No |
| Ordering | Best effort (FIFO options) | Per partition | Per connection |
| Scaling consumers | Competing consumers | One consumer per partition per group | Every subscriber gets all |
| Typical use | Background jobs, task distribution | Event streams, analytics, many readers of the same events | Live fan-out to connected users |

Sending to a managed queue: the SDK call, and the raw HTTP request it makes (not run here: needs AWS credentials; the raw request also needs an AWS SigV4 signature header, which the SDK computes for you):

```python
import boto3, json
sqs = boto3.client("sqs", region_name="ap-south-1")
sqs.send_message(
    QueueUrl="https://sqs.ap-south-1.amazonaws.com/123456789012/call-summaries",
    MessageBody=json.dumps({"call_sid": "CA123", "task": "summarise"}),
)
# {'MessageId': '...', 'MD5OfMessageBody': '...', ...}
```

```bash
curl -X POST https://sqs.ap-south-1.amazonaws.com/ \
  -H "Content-Type: application/x-amz-json-1.0" \
  -H "X-Amz-Target: AmazonSQS.SendMessage" \
  -H "Authorization: AWS4-HMAC-SHA256 Credential=..., SignedHeaders=..., Signature=..." \
  -d '{"QueueUrl": "https://sqs.ap-south-1.amazonaws.com/123456789012/call-summaries",
       "MessageBody": "{\"call_sid\": \"CA123\", \"task\": \"summarise\"}"}'
```

## 5. Push vs pull, and backpressure

- **Push**: the broker sends messages to consumers as they arrive (RabbitMQ, SNS, webhooks). Low latency, but the broker must not drown a slow consumer, so you set a **prefetch** limit (how many unacked messages a consumer may hold).
- **Pull**: consumers ask for the next batch when ready (Kafka, SQS with long polling from part 2). The consumer controls its own pace naturally.
- **Backpressure** = slowing the producer when consumers can't keep up. A bounded queue does it (producers wait when it's full); otherwise the queue grows and you watch **consumer lag** (how far behind consumers are) and scale consumers.

## 6. Delivery semantics: at most once, at least once, exactly once

The question is always the same: what happens if a consumer crashes, or an ack is lost, **between** doing the work and confirming it?

- **At most once**: ack (or commit the offset) **before** processing. A crash mid-work loses the message. Never duplicated, sometimes lost. Fine for metrics, logs, live location pings where the next update replaces this one.
- **At least once**: process, **then** ack. A crash after processing but before the ack means the message is delivered again. Never lost, sometimes duplicated. **The default for almost every real system** (SQS, RabbitMQ with manual acks, Kafka committing after processing, every webhook provider).
- **Exactly once**: every message has its effect exactly one time. Over a network, the broker alone can't promise this for side effects outside it (charging a card, sending an email), because the "did it happen?" signal can always be lost.
  - What systems really offer is **effectively once** = at-least-once delivery **+ idempotent processing** (dedupe by message id, or operations that are naturally safe to repeat, like "set status = completed").
  - Kafka's "exactly-once semantics" (idempotent producer + transactions) covers reading from Kafka and writing back to Kafka atomically; once you touch an outside database or API, you're back to idempotency.
- Interview line: *"I'd use at-least-once delivery and make consumers idempotent with a dedupe table keyed by message id, written in the same transaction as the side effect."*

```python
processed_ids = set()      # production: a table with UNIQUE(message_id) written in the same transaction
balance = {"acct-1": 0}

def handle(msg):
    if msg["id"] in processed_ids:          # seen before: skip the side effect
        print("skip duplicate", msg["id"])
        return
    balance[msg["account"]] += msg["amount"]
    processed_ids.add(msg["id"])
    print("applied", msg["id"], "balance =", balance[msg["account"]])

credit = {"id": "msg-42", "account": "acct-1", "amount": 100}
handle(credit)
handle(credit)        # redelivered after a lost ack
# applied msg-42 balance = 100
# skip duplicate msg-42
```

## 7. Ordering

- A single queue with one consumer keeps order. The moment you add competing consumers or retries, order is gone (message 2 can finish before message 1, which failed and was retried).
- Get order **where it matters, not globally**: Kafka partitions by key (all events for `call_id=CA123` go to one partition, so they're ordered relative to each other), SQS FIFO message groups. Global order across everything doesn't scale.
- Or make order not matter: include a version or timestamp and ignore older updates (same trick as webhooks, part 5).

## 8. Retries and dead letter queues

- When processing fails, at-least-once delivery retries it. Fine for **transient** errors (a timeout, a rate limit). Retry with backoff and jitter.
- But a **poison message** (bad data, a bug that always crashes on it) fails every time. Retried forever, it blocks the queue and burns resources.
- A **dead letter queue (DLQ)** is a separate queue where a message goes after **N failed attempts** (SQS: `maxReceiveCount` on a redrive policy; RabbitMQ: dead-letter exchange; Kafka: you write to a DLQ topic yourself).
- Then: **alert** when the DLQ isn't empty, inspect the messages, fix the bug, and **redrive** them back to the main queue.
- **Visibility timeout** (SQS) / ack timeout: how long a taken-but-unacked message stays hidden. Set it longer than normal processing time, or a slow-but-healthy consumer gets its message redelivered to someone else (a duplicate).

```python
import time
from collections import deque

class ToyQueue:
    """SQS-style queue: receive hides a message, ack deletes it, no ack = redelivery."""
    def __init__(self, visibility_timeout=0.1, max_receives=3):
        self.ready = deque()
        self.in_flight = {}                    # msg id -> (msg, deadline)
        self.receives = {}                     # msg id -> times delivered
        self.dlq = []
        self.vt, self.max_receives = visibility_timeout, max_receives

    def send(self, msg_id, body):
        self.ready.append((msg_id, body))

    def receive(self):
        now = time.monotonic()
        for mid, (msg, deadline) in list(self.in_flight.items()):
            if now >= deadline:                # consumer never acked: put it back
                del self.in_flight[mid]
                self.ready.append(msg)
        if not self.ready:
            return None
        msg = self.ready.popleft()
        mid = msg[0]
        self.receives[mid] = self.receives.get(mid, 0) + 1
        if self.receives[mid] > self.max_receives:      # poison message: park it
            self.dlq.append(msg)
            return self.receive()
        self.in_flight[mid] = (msg, now + self.vt)
        return msg

    def ack(self, msg_id):
        self.in_flight.pop(msg_id, None)

q = ToyQueue()
q.send("m1", "summarise call CA1")
q.send("m2", "summarise call CA2 (corrupt transcript)")

for _ in range(8):
    msg = q.receive()
    if msg is None:
        time.sleep(0.12)                       # wait out the visibility timeout
        continue
    mid, body = msg
    if "corrupt" in body:
        print(f"{mid}: crashed while processing (no ack), delivery #{q.receives[mid]}")
        continue
    print(f"{mid}: processed, ack")
    q.ack(mid)

print("dead letter queue:", q.dlq)
# m1: processed, ack
# m2: crashed while processing (no ack), delivery #1
# m2: crashed while processing (no ack), delivery #2
# m2: crashed while processing (no ack), delivery #3
# dead letter queue: [('m2', 'summarise call CA2 (corrupt transcript)')]
```

## 9. The outbox pattern (one more that interviews love)

- Problem: you save an order to the DB **and** publish `order.created`. If the process crashes between the two, either the DB has it and nobody hears, or the event goes out for an order that was never saved.
- Fix: write the event into an **outbox table in the same DB transaction** as the business row. A separate relay process reads the outbox and publishes to the broker (at least once), marking rows as sent.
- Same idea as the webhook sender's outbox in part 5.

## 10. In the voice agent

- During the call, nothing here is needed: the WebSocket and in-process `asyncio` tasks handle it.
- **After** the call, a queue is the right shape: the call-completed status webhook (part 5) enqueues "summarise CA123, update CRM, send SMS follow-up"; a worker does it with retries; a DLQ catches the ones that keep failing. At hackathon scale `BackgroundTasks` or a Redis-backed Celery task is enough; say in the demo that production would use a durable queue with idempotent workers.
- If several server instances run behind a load balancer and something must reach a live call's WebSocket (a supervisor joins, a tool result arrives from another service), Redis pub/sub fan-out from part 4 is the usual answer.

## Quick revision

- Async messaging decouples services in time, buffers bursts, scales consumers, fans out events; costs: eventual consistency, duplicates, ordering.
- Queue: each message to one consumer (competing consumers). Pub/sub: each subscriber gets a copy. Combined: topic → queue per service / consumer groups.
- RabbitMQ: exchanges route to queues, delete on ack. Kafka: partitioned durable log, offsets, replay, order per partition. SQS/SNS: managed queue / fan-out. Redis Pub/Sub: fire and forget; Redis Streams: small log.
- Push needs prefetch limits; pull paces itself; backpressure via bounded queues and lag monitoring.
- At most once (ack first, may lose), at least once (ack after, may duplicate: the default), exactly once = at least once + idempotent consumers.
- Order only per key/partition; or use versions.
- Poison messages → DLQ after N tries; alert, fix, redrive. Visibility timeout > processing time.
- Outbox: event row in the same transaction as the business row, relayed later.
