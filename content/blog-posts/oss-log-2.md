+++
title = "OSS contribution log #2"
description= "A deep dive into what my OSS contribution on a reverse ETL tool and the implementation challenges I faced on the way."
date = 2026-11-30

[taxonomies]
tags = ["Data Engineering", "Message Queue", "Reverse ETL"]
+++

## Kafka batch delivery is more complicated than you think

Followed by the SQS implementation in my previous commit, I became pretty confident in implementing new data destination — Kafka. (Trust me, I chose this em-dash, not GPT.) 
My goal was to move the clean record from DWH (data warehouse) to Kafka using [Producer.produce() API](https://deepwiki.com/confluentinc/confluent-kafka-python/2.1-producer-api). I estimated it would take around 2-3 weeks to finish implementing this feature.

I was wrong. 

Kafka's data delivery called was more complicated than I thought, which took me around 1-2 weeks to understand. Since my PR was not merged yet, I will talk about the same topic in the next month's log as well.  In this log, I will explain about two things: 1. Type signature of Produce API  2. How data flows while invoking Produce API.

### Asynchronous nature of produce()
Kafka's producer.produce() API can be called as follows:
```python
producer.produce(
	topic=config.topic,
	value=body,
	key=key,
	headers=config.headers,
	on_delivery=report,
)
```
I do not go deep into what topic and key are because I would like you to pay more attention to the last argument. The argument `on_delivery` accepts a callback (a function that is passed as an argument of another function). I defined report() function before this API call. Here is the part of my code for reference:
```python
pending = set()

def on_delivery(index: int, error: Any, message: Any) -> None:
    """
    Update pending, result counters.
    """
    if index not in pending:
        return
    if error is not None:
        self._raise_fatal(error)
    pending.remove(index)
    if error is None:
        result.success += 1
    else:
        fail(index, RuntimeError(f"Kafka delivery failed: {error}"))

def send(body: bytes, key: bytes | None, report: Callable[[Any, Any], None]) -> bool:
    """Call the Kafka's producer API here."""
    # Poll the previous callback before sending
    if result.failed and sync_options.on_error == "fail":
        return False
    try:
        producer.produce(
            topic=config.topic,
            value=body,
            key=key,
            headers=config.headers,
            on_delivery=report,
        )
    except BufferError:
        if result.failed and sync_options.on_error == "fail":
            return False
        raise
    return True

try:
    for index, record in enumerate(records):
        producer.poll(0)
        body, key = _seriealize(record)
        report = partial(on_delivery, index)
        send_record = partial(send, body, key, report)
        try:
            if not with_retry(
                        send_record, retry, retry_on=lambda exc: isinstance(exc, BufferError)
                    ):
                        break
            pending.add(index)
        except:
            pass
        ...
```
Here are some brief contexts to know:
- `partial()` creates a callable that wraps an existing function with some predefined arguments. Here, partial(on_delivery, index) binds the record’s index while leaving error and message for Kafka to supply later. The workflow is like following:
```python
report = partial(on_delivery, 1)
# Later, Kafka calls:
report(error, message)
# This invokes:
on_delivery(1, error, message)
```
- `with_retry()` is drt’s retry helper. Here, it retries only BufferError, which means the local producer queue is full.
- `fail()` is my local helper for recording a failed record in SyncResult. It does not raise the error.

The callback report() I pass keeps track of both successful and failed records. Why do we pass this callback as well instead of just sending data?

When produce() is invoked, the underlying library, librdkafka, pushes the message into the local producer queue in RAM. It handles transmission in the background and can batch queued messages to improve throughput. My code can keep enqueueing messages without waiting for each delivery to finish before starting the next. This is the power of asynchronous message delivery: queue data first and report delivery later.

But asynchronous does not mean I can report success as soon as `produce()` returns. `produce()` associates the reporitng callback with the queued message. Later, when librdkafka has a delivery report, `poll()` or `flush()` services the report and invokes the callback. The `index` I bind with `partial()` lets the callback update the result for the correct input record, even if callbacks arrive in a different order. (e.g. `report(on_delivery, 1)` for `index = 1`. )


### What are poll and flush?
`poll(timeout)` services producer events and invokes any delivery callbacks that are ready. It waits for at most `timeout` seconds for events; `poll(0)` returns immediately.

`flush(timeout)` repeatedly services events and waits for outstanding messages to be delivered, until the queue is empty or the timeout expires. It returns the number of messages still outstanding, so `flush(0)` is an immediate check, not a guarantee that delivery has finished.

The example use case is the following:
```python
for index, record in enumerate(records):
	producer.poll(0)
	...

if pending:
    producer.flush(config.delivery_timeout_s)
...
report = partial(on_delivery, index)
...
```
I placed poll(0) inside the record loop and inside send() to process delivery reports as they become available. librdkafka handles transmission in the background; polling lets my code observe the outcomes. At the end of the record loop, flush(config.delivery_timeout_s) waits for outstanding messages and processes their callbacks, up to the configured timeout.

Now, I hope you have a question like this: If the data delivery failed during an asynchronous call, how could we catch those failures? If the error got raised, how could we stop sending new data to local queues and Kafka brokers?
That is the topic of next month because this error handling really led me to another rabbit hole...

See you next month!