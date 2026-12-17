# HW4 · Producer–consumer

CISC 3320 Operating Systems

Use Python 3.10 or newer. No third-party packages are required.

1. Each version uses one bounded queue, shared by all producers and consumers.
   Workers use its public methods. The queue owns the synchronization.
2. A producer blocks in `put` when the queue is full. A consumer's `get` frees a slot.
3. A consumer blocks in `get` when the queue is empty. A producer's `put` provides work.
4. After the producers join, the coordinator queues one `None` per consumer.
   Each consumer exits after receiving its sentinel. The coordinator joins them all.

```sh
python3 producer_consumer.py --stress
python3 producer_consumer.py --items 20 --work 100000
```

The stress run checks exact item identities and duplicates. It runs both versions
with 1 + 1 and 3 + 3 workers, each with capacity 1 and 2, twenty times per case.
Processes use `spawn` and a multiprocessing queue, so crossing the queue serializes
items. Threads share objects within one interpreter. On the tested GIL-enabled
Python 3.12 build, the pure-Python loop with 60 items took 0.249 s in the thread
version and 0.123 s in the process version. Both checked the same item identities
and checksum. The GIL serializes Python bytecode across threads on this build.
The elapsed times include startup and IPC, so their difference is an end-to-end
measurement rather than an isolated measurement of the GIL.
