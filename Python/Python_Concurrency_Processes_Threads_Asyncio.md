# Python Concurrency, Processes, Threads and Asyncio
## Interview Questions and Answers with Programs

## 1. What is a Program?

A program is a set of instructions written to perform a specific task.

Example:

```python
print("Hello World")
print("Python Programming")
```

When we execute a Python program, the operating system starts a process to run it.

## 2. What is a Process?

A process is an instance of a running program.

Each process has:

- Its own memory space.
- Its own Python interpreter.
- Its own process ID (PID).
- Its own resources.

Example:

```python
import os

print("Process ID:", os.getpid())
```

### Multiple processes

```python
import multiprocessing
import os

def task():
    print("Running process:", os.getpid())

if __name__ == "__main__":
    p1 = multiprocessing.Process(target=task)
    p2 = multiprocessing.Process(target=task)

    p1.start()
    p2.start()

    p1.join()
    p2.join()
```

Both processes execute independently.

## 3. What is a Thread?

A thread is the smallest unit of execution within a process.

A process can have multiple threads.

Threads share the process's memory space, including objects in the heap, but each thread has its own execution stack and local variables.

Example:

```python
import threading

def task():
    print("Executing thread")

t1 = threading.Thread(target=task)
t2 = threading.Thread(target=task)

t1.start()
t2.start()

t1.join()
t2.join()
```

### Process vs Thread

| Feature | Process | Thread |
|---|---|---|
| Memory | Separate address space | Shared process memory |
| Creation | Relatively expensive | Relatively lightweight |
| Communication | IPC mechanisms | Shared memory and synchronization |
| Failure isolation | Generally stronger | Threads share process fate |
| Context switching | Generally more expensive | Generally less expensive |
| Use case | CPU-intensive tasks | I/O-intensive tasks |

## 4. What is Concurrency?

Concurrency means multiple tasks make progress during overlapping periods.

They don't necessarily execute at exactly the same time.

Example:

Imagine three API calls, each taking three seconds.

Sequential execution:

```python
import time

def api_call(name):
    print(f"Starting {name}")
    time.sleep(3)
    print(f"Completed {name}")

start = time.time()

api_call("API 1")
api_call("API 2")
api_call("API 3")

print("Total time:", time.time() - start)
```

Expected execution time: approximately 9 seconds.

Concurrent execution using threads:

```python
import threading
import time

def api_call(name):
    print(f"Starting {name}")
    time.sleep(3)
    print(f"Completed {name}")

start = time.time()

threads = []

for i in range(3):
    t = threading.Thread(target=api_call, args=(f"API {i+1}",))
    threads.append(t)
    t.start()

for t in threads:
    t.join()

print("Total time:", time.time() - start)
```

Expected execution time: approximately 3 seconds.

The API calls overlap while waiting for I/O.

## 5. What is Parallelism?

Parallelism means multiple tasks execute simultaneously, typically on different CPU cores.

Example:

- CPU core 1 executes task A.
- CPU core 2 executes task B.
- CPU core 3 executes task C.

Concurrency is about overlapping progress.

Parallelism is about simultaneous execution.

## 6. What is the GIL in Python?

GIL stands for Global Interpreter Lock.

In conventional CPython builds with the GIL enabled, only one thread at a time can execute Python bytecode within a given interpreter.

This means Python threads are not generally effective for CPU-bound parallel execution in a standard GIL-enabled interpreter.

However, threads are useful for I/O-bound tasks because the GIL is released during many blocking I/O operations.

Note: Modern Python also supports optional free-threaded builds, starting with Python 3.13. Their behavior and compatibility differ from standard GIL-enabled builds.

## 7. What is Multithreading?

Multithreading means executing multiple threads within one process.

Best suited for:

- API calls.
- Database calls.
- File downloads.
- Network requests.
- I/O-intensive operations.

### Example: ThreadPoolExecutor

```python
from concurrent.futures import ThreadPoolExecutor
import time

def download_file(file_id):
    print(f"Downloading file {file_id}")
    time.sleep(2)
    return f"File {file_id} downloaded"

with ThreadPoolExecutor(max_workers=5) as executor:

    results = executor.map(download_file, range(1, 11))

    for result in results:
        print(result)
```

Explanation:

- ThreadPoolExecutor creates a pool of reusable threads.
- max_workers=5 means at most five worker threads execute concurrently.
- Ten download tasks are submitted.
- Tasks are processed in batches as workers become available.

## 8. What is Multiprocessing?

Multiprocessing uses multiple operating-system processes to execute tasks independently.

Best suited for:

- CPU-intensive calculations.
- Image processing.
- Large-scale data transformations.
- Machine learning preprocessing.
- Computationally intensive tasks.

### Example

```python
from multiprocessing import Pool
import os

def calculate_square(number):
    print("Process ID:", os.getpid())
    return number * number

if __name__ == "__main__":

    with Pool(processes=4) as pool:

        results = pool.map(
            calculate_square,
            [1, 2, 3, 4, 5, 6]
        )

    print(results)
```

Output:

```text
[1, 4, 9, 16, 25, 36]
```

Four worker processes can execute CPU tasks in parallel, subject to available CPU resources.

## 9. What is Asyncio?

Asyncio is Python's asynchronous programming framework.

It uses:

- Event loop.
- Coroutines.
- async and await.
- Tasks.
- Futures.

It is particularly useful for applications that perform many concurrent I/O operations.

Examples:

- Calling multiple external APIs.
- Database requests.
- Microservice communication.
- LLM API calls.
- Network operations.

### Example: Asyncio

```python
import asyncio
import time

async def api_call(name):

    print(f"Starting {name}")

    await asyncio.sleep(3)

    print(f"Completed {name}")

async def main():

    start = time.time()

    await asyncio.gather(
        api_call("API 1"),
        api_call("API 2"),
        api_call("API 3")
    )

    print("Total time:", time.time() - start)

asyncio.run(main())
```

Expected execution time: approximately 3 seconds.

### Explanation

1. async defines a coroutine.
2. await allows the coroutine to suspend while waiting.
3. The event loop schedules other ready coroutines.
4. asyncio.gather runs multiple awaitables concurrently.
5. The event loop manages their execution.

Important: asyncio does not automatically create multiple threads or processes.

## 10. Difference Between Threading, Multiprocessing and Asyncio

| Feature | Threading | Multiprocessing | Asyncio |
|---|---|---|---|
| Execution | Multiple threads | Multiple processes | Multiple coroutines |
| Memory | Shared | Separate | Same process |
| GIL impact | Important for CPU-bound work | Separate processes avoid shared GIL limitation | Cooperative event-loop execution |
| CPU-bound | Usually not ideal | Excellent use case | Not suitable without offloading |
| I/O-bound | Good | Possible, but heavier | Excellent |
| Overhead | Moderate | Higher | Usually low |
| Best use case | Blocking I/O | CPU-heavy tasks | High-volume async I/O |

## 11. What is a Race Condition?

A race condition happens when multiple threads access shared data concurrently and the result depends on execution timing.

Example:

```python
import threading

counter = 0

def increment():

    global counter

    for _ in range(100000):
        counter += 1

t1 = threading.Thread(target=increment)
t2 = threading.Thread(target=increment)

t1.start()
t2.start()

t1.join()
t2.join()

print(counter)
```

The result should logically be 200000, but concurrent updates can cause lost increments.

The exact behavior depends on Python implementation and execution details.

## 12. How Do You Prevent Race Conditions?

Use synchronization mechanisms such as Lock.

```python
import threading

counter = 0
lock = threading.Lock()

def increment():

    global counter

    for _ in range(100000):

        with lock:
            counter += 1

t1 = threading.Thread(target=increment)
t2 = threading.Thread(target=increment)

t1.start()
t2.start()

t1.join()
t2.join()

print(counter)
```

Output:

```text
200000
```

The lock ensures only one thread at a time executes the protected critical section.

## 13. What is a Deadlock?

A deadlock occurs when two or more threads wait indefinitely for resources held by each other.

Example scenario:

- Thread A holds Lock 1 and waits for Lock 2.
- Thread B holds Lock 2 and waits for Lock 1.

Neither thread can proceed.

Ways to prevent deadlocks:

- Acquire locks in a consistent order.
- Avoid unnecessary nested locks.
- Use timeouts when acquiring locks.
- Keep critical sections small.

## 14. What is a Semaphore?

A semaphore limits how many threads can access a resource concurrently.

Example:

```python
import threading
import time

semaphore = threading.Semaphore(3)

def api_call(api_id):

    with semaphore:

        print(f"API {api_id} started")

        time.sleep(2)

        print(f"API {api_id} completed")

threads = []

for i in range(10):

    t = threading.Thread(
        target=api_call,
        args=(i,)
    )

    threads.append(t)
    t.start()

for t in threads:
    t.join()
```

Only three threads can enter the protected section simultaneously.

Use case:

Limit concurrent requests to an external API to avoid exceeding rate limits.

## 15. What is a ThreadPoolExecutor?

ThreadPoolExecutor manages a pool of worker threads.

Instead of manually creating threads, it manages worker execution and task submission.

```python
from concurrent.futures import ThreadPoolExecutor

def process(number):
    return number * 2

with ThreadPoolExecutor(max_workers=4) as executor:

    futures = [
        executor.submit(process, i)
        for i in range(10)
    ]

    for future in futures:
        print(future.result())
```

Important methods:

- submit(): Submit one task.
- map(): Execute a collection of tasks.
- result(): Retrieve task output.
- shutdown(): Shut down the executor.

## 16. What is ProcessPoolExecutor?

ProcessPoolExecutor manages a pool of separate worker processes.

```python
from concurrent.futures import ProcessPoolExecutor

def calculate(number):
    return number ** 2

if __name__ == "__main__":

    with ProcessPoolExecutor(max_workers=4) as executor:

        results = executor.map(
            calculate,
            range(10)
        )

    print(list(results))
```

Use it for CPU-intensive operations.

## 17. What is the Difference Between Asyncio.gather and create_task?

### asyncio.gather()

Runs multiple awaitables concurrently and collects their results.

```python
results = await asyncio.gather(
    task1(),
    task2(),
    task3()
)
```

### asyncio.create_task()

Schedules a coroutine as a task on the running event loop.

```python
task = asyncio.create_task(task1())

result = await task
```

Use create_task when you want to schedule a coroutine and manage its lifecycle separately.

Use gather when you want to run multiple awaitables together and collect their results.

## 18. How Does FastAPI Handle Concurrency?

FastAPI supports both synchronous and asynchronous endpoints.

### Async endpoint

```python
from fastapi import FastAPI
import asyncio

app = FastAPI()

@app.get("/data")
async def get_data():

    await asyncio.sleep(2)

    return {"message": "Data retrieved"}
```

The event loop can process other asynchronous requests while this endpoint waits.

### Synchronous endpoint

```python
from fastapi import FastAPI
import time

app = FastAPI()

@app.get("/data")
def get_data():

    time.sleep(2)

    return {"message": "Data retrieved"}
```

FastAPI runs ordinary synchronous path operations in a thread pool, allowing the event loop to handle other work.

Important:

Do not call blocking operations directly inside an async endpoint because they can block the event loop.

## 19. How Would You Implement Concurrency in an AI Application?

Consider an AI application where 500 analysts query financial research documents.

I would use:

1. FastAPI async endpoints for handling concurrent requests.
2. Async HTTP clients for external LLM API calls.
3. Asynchronous database drivers where supported.
4. Asyncio for concurrent I/O operations.
5. ThreadPoolExecutor for blocking I/O libraries that lack async support.
6. ProcessPoolExecutor for CPU-intensive document processing.
7. Message queues for asynchronous document ingestion.
8. Semaphores to limit concurrent LLM requests.
9. Kubernetes horizontal scaling to add service instances.

Example architecture:

```text
              500 ANALYSTS
                    |
                    v
                API GATEWAY
                    |
                    v
                  FASTAPI
                    |
              ASYNC EVENT LOOP
                    |
          +---------+---------+
          |         |         |
          v         v         v
        RAG       LLM       Database
       Search     API        Calls
          |         |         |
          +---------+---------+
                    |
                 RESPONSE
```

For document ingestion:

```text
        CENTRALIZED DOCUMENT REPOSITORY
                      |
                      v
                 MESSAGE QUEUE
                      |
                      v
               INGESTION WORKERS
                      |
             +--------+--------+
             |                 |
             v                 v
         CPU WORK          I/O WORK
       Multiprocessing     Asyncio
             |                 |
             +--------+--------+
                      |
                      v
                VECTOR DATABASE
```

## 20. Senior Python Interview Questions

### Q1. When would you use multithreading instead of multiprocessing?

I would use multithreading for I/O-bound operations such as external API calls, database calls, and file downloads.

I would use multiprocessing for CPU-bound tasks such as image processing, complex calculations, and CPU-intensive document transformations.

### Q2. Can Python threads execute in parallel?

In standard GIL-enabled CPython, only one thread at a time executes Python bytecode within an interpreter.

However, threads can overlap I/O operations, and native extensions may release the GIL. Free-threaded Python builds also support parallel execution under appropriate conditions.

### Q3. Can asyncio improve performance for CPU-intensive tasks?

No. Asyncio is designed primarily for I/O-bound concurrency.

A long-running CPU-intensive operation can block the event loop.

I would offload CPU-heavy work to a process pool.

### Q4. What happens if an async function calls time.sleep()?

It blocks the event loop.

Other coroutines scheduled on that event loop cannot make progress until the blocking sleep finishes.

Use:

```python
await asyncio.sleep(2)
```

instead.

### Q5. What is the difference between start() and join()?

- start(): Starts a thread's execution.
- join(): Makes the calling thread wait until the target thread finishes.

### Q6. What is the difference between concurrency and parallelism?

Concurrency means multiple tasks make progress during overlapping periods.

Parallelism means multiple tasks execute simultaneously.

### Q7. How do you limit the number of concurrent API requests?

I would use asyncio.Semaphore for asynchronous requests or threading.Semaphore for threaded applications.

This prevents excessive concurrent requests and helps respect external API rate limits.

### Q8. What is a context switch?

A context switch occurs when the CPU switches execution from one thread or process to another.

It involves saving the current execution state and restoring another execution state.

Excessive context switching can negatively impact performance.

### Q9. What is IPC?

IPC stands for Inter-Process Communication.

It allows separate processes to exchange information.

Examples:

- Pipes.
- Queues.
- Shared memory.
- Sockets.

### Q10. What is a daemon thread?

A daemon thread is a background thread that does not prevent the Python process from exiting.

Daemon threads should not be used for critical tasks that require guaranteed cleanup or completion.

---

# 21. Quick Revision

| Topic | Remember |
|---|---|
| Program | Set of executable instructions |
| Process | Running instance of a program |
| Thread | Execution unit within a process |
| Concurrency | Overlapping task progress |
| Parallelism | Simultaneous execution |
| Multithreading | Multiple threads in one process |
| Multiprocessing | Multiple independent processes |
| Asyncio | Asynchronous event-loop programming |
| GIL | Global Interpreter Lock |
| Lock | Protects shared data |
| Semaphore | Limits concurrent access |
| Race condition | Result depends on execution timing |
| Deadlock | Threads wait indefinitely for resources |
| ThreadPoolExecutor | Pool of worker threads |
| ProcessPoolExecutor | Pool of worker processes |
| Coroutine | Function declared using async def |
| Event loop | Schedules and runs asynchronous tasks |

## 22. Interview Cheat Sheet

**I/O-bound workload:**
Use asyncio or multithreading.

**CPU-bound workload:**
Use multiprocessing.

**High-volume API calls:**
Use asyncio with an async HTTP client and concurrency limits.

**Blocking third-party library:**
Use a thread pool where appropriate.

**Large document processing:**
Use asynchronous queues, worker pools, and multiprocessing for CPU-heavy stages.

**Enterprise FastAPI application:**
Use async endpoints, non-blocking I/O, bounded concurrency, and horizontal scaling.

**Remember:** Asyncio, multithreading, and multiprocessing solve different concurrency problems. Choose based on the workload, not simply because one approach is faster.
