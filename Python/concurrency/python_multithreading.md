
# Python Multithreading – Interview Notes

## 1. What is Multithreading?

Multithreading is a programming technique that allows multiple threads to execute within a single process concurrently.

A thread is the smallest unit of execution within a process.

### Characteristics

- Threads share process memory.
- Threads share global variables and heap memory.
- Each thread has its own stack.
- Each thread has its own execution state.
- Threads are useful for I/O-bound operations.

### Real-world example

Suppose an application needs to call three external REST APIs.

Sequential execution:
- API 1 takes 3 seconds.
- API 2 takes 3 seconds.
- API 3 takes 3 seconds.
- Total approximately 9 seconds.

Multithreading:
- All three API calls execute concurrently.
- Total approximately 3 seconds, assuming similar response times.

---

## 2. What is a Calling Thread?

A calling thread is the thread that invokes a function or method.

Example:

```python
import threading

def print_message():
    print("Executing inside:",
          threading.current_thread().name)

print("Calling thread:",
      threading.current_thread().name)

print_message()
```

Output:

```text
Calling thread: MainThread
Executing inside: MainThread
```

### Explanation

1. Python starts the program.
2. The main thread executes the first statement.
3. The main thread calls print_message().
4. The function executes in the same main thread.
5. No new thread is created.

IMPORTANT:

Calling a function does not automatically create a new thread.

A new thread is created using threading.Thread().

---

## 3. Calling Thread vs Main Thread vs Worker Thread

### Main Thread

The initial thread that starts executing a Python program.

### Calling Thread

The thread that invokes a particular function or method.

### Worker Thread

A separate thread created to execute a task.

Example:

```python
import threading

def task():
    print("Worker thread:",
          threading.current_thread().name)

print("Before starting worker:",
      threading.current_thread().name)

t = threading.Thread(target=task)

t.start()

print("Main thread continues")

t.join()

print("Main thread finished")
```

Possible output:

```text
Before starting worker: MainThread
Worker thread: Thread-1 (task)
Main thread continues
Main thread finished
```

The middle two messages may appear in a different order.

### Important concepts

- MainThread is the initial thread.
- start() starts a separate thread.
- join() makes the calling thread wait.
- Worker thread executes the assigned task.

---

## 4. How to Create a Thread in Python?

Python provides the threading module.

```python
import threading

def download_file():
    print("Downloading file...")

# Create thread
t1 = threading.Thread(target=download_file)

# Start thread
t1.start()

# Wait for completion
t1.join()

print("Download completed")
```

### Important Thread Methods

| Method | Purpose |
|---|---|
| Thread() | Creates a thread object |
| start() | Starts a new thread |
| run() | Executes the target function |
| join() | Waits for thread completion |
| is_alive() | Checks whether thread is running |
| current_thread() | Returns currently executing thread |

---

## 5. Difference Between start() and run()

### start()

- Starts a new execution thread.
- Internally invokes run().
- Allows concurrent execution.

### run()

- Executes the target function directly.
- Does not create a new thread when called directly.
- Executes in the current calling thread.

Example:

```python
import threading

def task():
    print(threading.current_thread().name)

t1 = threading.Thread(target=task)

# Executes in MainThread
t1.run()

# Executes in a separate thread
t1.start()

t1.join()
```

Possible output:

```text
MainThread
Thread-1 (task)
```

Interview answer:

start() creates a new thread and schedules execution, whereas run() directly executes the target function in the current thread.

---

## 6. Sequential Execution vs Multithreading

### Sequential Execution

```python
import time

def api_call(name):
    print(f"Calling {name}")
    time.sleep(3)
    print(f"{name} completed")

start = time.time()

api_call("API-1")
api_call("API-2")
api_call("API-3")

print("Total time:", time.time() - start)
```

Expected execution time: approximately 9 seconds.

### Multithreading Execution

```python
import threading
import time

def api_call(name):
    print(f"Calling {name}")
    time.sleep(3)
    print(f"{name} completed")

start = time.time()

t1 = threading.Thread(
    target=api_call, args=("API-1",)
)

t2 = threading.Thread(
    target=api_call, args=("API-2",)
)

t3 = threading.Thread(
    target=api_call, args=("API-3",)
)

t1.start()
t2.start()
t3.start()

t1.join()
t2.join()
t3.join()

print("Total time:", time.time() - start)
```

Expected execution time: approximately 3 seconds.

### Why?

All three threads can perform their waiting operations concurrently.

Multithreading is particularly useful for:

- REST API calls.
- Database operations.
- File reading and writing.
- Network communication.
- External service calls.

---

## 7. What is Concurrency vs Parallelism?

### Concurrency

Multiple tasks make progress during overlapping periods.

They do not necessarily execute at exactly the same time.

### Parallelism

Multiple tasks execute at exactly the same time using multiple CPU cores.

Example:

| Concurrency | Parallelism |
|---|---|
| Tasks overlap in execution | Tasks execute simultaneously |
| Can happen on one CPU core | Uses multiple processing cores |
| Useful for I/O workloads | Useful for CPU workloads |

---

## 8. What is GIL in Python?

GIL stands for Global Interpreter Lock.

In traditional CPython builds, GIL allows only one thread at a time to execute Python bytecode within a process.

### Why does GIL exist?

It simplifies interpreter-level memory management and protects internal interpreter operations.

### Impact

- Multithreading is useful for I/O-bound workloads.
- CPU-bound Python code generally cannot achieve true parallel execution through ordinary threads.
- Multiprocessing can execute CPU-bound work in parallel.

Note: Free-threaded CPython builds are also available, allowing execution without the GIL when appropriately configured.

---

## 9. Multithreading vs Multiprocessing

| Feature | Multithreading | Multiprocessing |
|---|---|---|
| Execution | Multiple threads | Multiple processes |
| Memory | Shared process memory | Separate process memory |
| Communication | Easier through shared objects | IPC or shared memory |
| GIL | Affected in traditional CPython | Each process has its own interpreter |
| Resource usage | Generally lower | Generally higher |
| Best suited for | I/O-bound tasks | CPU-bound tasks |

### Multiprocessing Example

```python
from multiprocessing import Process

def calculate():
    print("Processing data")

if __name__ == "__main__":

    p1 = Process(target=calculate)
    p2 = Process(target=calculate)

    p1.start()
    p2.start()

    p1.join()
    p2.join()
```

---

## 10. What is a Race Condition?

A race condition occurs when multiple threads access and modify shared data concurrently, and the final result depends on execution order.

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

Concurrent updates can cause lost increments.

### How to Prevent Race Conditions?

Use threading.Lock().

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

Expected output:

```text
200000
```

### Explanation

- Lock ensures only one thread executes the protected section at a time.
- Other threads wait until the lock is released.
- This protects shared data from concurrent modification.

---

## 11. What is ThreadPoolExecutor?

ThreadPoolExecutor is provided by the concurrent.futures module.

It manages a pool of worker threads.

Instead of manually creating and managing multiple threads, Python manages the thread pool.

Example:

```python
from concurrent.futures import ThreadPoolExecutor
import time

def api_call(api_name):
    print(f"Calling {api_name}")

    time.sleep(2)

    return f"{api_name} completed"

with ThreadPoolExecutor(max_workers=3) as executor:

    futures = [
        executor.submit(api_call, "API-1"),
        executor.submit(api_call, "API-2"),
        executor.submit(api_call, "API-3")
    ]

    for future in futures:
        print(future.result())
```

### Important Methods

| Method | Purpose |
|---|---|
| submit() | Submits an individual task |
| map() | Executes function across an iterable |
| result() | Retrieves the task result |
| done() | Checks whether task completed |
| shutdown() | Shuts down the executor |

---

## 12. Difference Between submit() and map()

### submit()

- Submits one task at a time.
- Returns a Future object.
- Allows independent exception handling.
- Allows retrieving individual results.

Example:

```python
from concurrent.futures import ThreadPoolExecutor

def square(n):
    return n * n

with ThreadPoolExecutor(max_workers=3) as executor:

    future = executor.submit(square, 5)

    print(future.result())
```

Output:

```text
25
```

### map()

- Executes a function across multiple input values.
- Returns results in input order.
- Useful for processing collections.

Example:

```python
from concurrent.futures import ThreadPoolExecutor

def square(n):
    return n * n

with ThreadPoolExecutor(max_workers=3) as executor:

    results = executor.map(
        square,
        [1, 2, 3, 4]
    )

    print(list(results))
```

Output:

```text
[1, 4, 9, 16]
```

---

## 13. What is a Future Object?

A Future represents the result of an asynchronous task.

It allows us to retrieve the result once the task completes.

Example:

```python
from concurrent.futures import ThreadPoolExecutor
import time

def calculate():
    time.sleep(2)
    return 100

with ThreadPoolExecutor(max_workers=1) as executor:

    future = executor.submit(calculate)

    print("Task submitted")

    result = future.result()

    print("Result:", result)
```

Important Future methods:

| Method | Purpose |
|---|---|
| result() | Returns task result |
| done() | Checks completion |
| running() | Checks if task is running |
| cancel() | Attempts to cancel pending task |
| cancelled() | Checks whether task was cancelled |
| exception() | Returns task exception |

---

## 14. What is a Deadlock?

A deadlock occurs when two or more threads wait indefinitely for resources held by each other.

Example:

- Thread 1 holds Lock A and waits for Lock B.
- Thread 2 holds Lock B and waits for Lock A.
- Neither thread can proceed.

### How to Prevent Deadlocks?

1. Acquire locks in a consistent order.
2. Avoid unnecessary nested locks.
3. Use timeouts when acquiring locks.
4. Keep critical sections small.
5. Avoid circular dependencies between locks.

---

## 15. Difference Between Lock and RLock

### Lock

A basic mutual exclusion lock.

A thread must release the lock before it can acquire it again.

### RLock

A reentrant lock.

The same thread can acquire it multiple times.

Example:

```python
import threading

lock = threading.RLock()

def task():

    with lock:

        print("First acquisition")

        with lock:

            print("Second acquisition")

t = threading.Thread(target=task)

t.start()
t.join()
```

| Lock | RLock |
|---|---|
| Basic lock | Reentrant lock |
| Cannot recursively acquire without release | Same thread can acquire repeatedly |
| No ownership-based recursion count | Tracks ownership and acquisition count |

---

## 16. What is a Daemon Thread?

A daemon thread is a background thread that does not prevent the Python program from exiting.

Example:

```python
import threading
import time

def background_task():

    while True:
        print("Background processing")
        time.sleep(1)

t = threading.Thread(
    target=background_task,
    daemon=True
)

t.start()

print("Main program finished")
```

Important:

- Daemon threads run in the background.
- They do not keep the process alive.
- They may stop abruptly when the program exits.
- Use non-daemon threads when graceful completion is required.

---

## 17. What is the difference between Thread and ThreadPoolExecutor?

| Thread | ThreadPoolExecutor |
|---|---|
| Manual thread creation | Manages a pool of threads |
| Manual lifecycle management | Simplifies lifecycle management |
| Suitable for individual tasks | Suitable for many tasks |
| Manual result handling | Future-based result handling |
| More boilerplate | Less boilerplate |

For enterprise applications, ThreadPoolExecutor is often convenient for managing concurrent I/O operations.

---

## 18. Real-World Enterprise Example: Calling Multiple REST APIs

Imagine an enterprise application that retrieves investment data from five external vendors.

### Sequential approach

```python
for vendor in vendors:
    call_vendor_api(vendor)
```

### Multithreading approach

```python
from concurrent.futures import ThreadPoolExecutor, as_completed
import requests

vendors = [
    "https://api.example.com/vendor1",
    "https://api.example.com/vendor2",
    "https://api.example.com/vendor3"
]

def call_vendor_api(url):

    response = requests.get(
        url,
        timeout=10
    )

    response.raise_for_status()

    return response.json()

with ThreadPoolExecutor(max_workers=5) as executor:

    futures = {
        executor.submit(call_vendor_api, url): url
        for url in vendors
    }

    for future in as_completed(futures):

        url = futures[future]

        try:

            result = future.result()

            print(url, result)

        except Exception as e:

            print(f"Failed: {url}, Error: {e}")
```

### Enterprise considerations

1. Configure connection and read timeouts.
2. Implement retry policies.
3. Limit concurrent API requests.
4. Handle exceptions independently.
5. Monitor execution time.
6. Avoid overwhelming downstream services.
7. Use connection pooling.
8. Implement logging and tracing.

---

# 19. Senior Python Interview Questions and Answers

### Q1. What is a calling thread?

The calling thread is the thread that invokes a function or method.

If the main thread calls a function, the function executes in the main thread unless a new thread is explicitly created.

### Q2. What is the difference between start() and run()?

start() creates a separate execution thread and invokes run() internally.

Calling run() directly executes the function in the current thread.

### Q3. What happens if you call join() before start()?

Python raises a RuntimeError because the thread has not been started.

### Q4. Can two threads share the same global variable?

Yes. Threads within the same process share global variables and process memory.

However, concurrent modifications can cause race conditions.

### Q5. What is GIL?

GIL is the Global Interpreter Lock.

In traditional CPython, it allows only one thread at a time to execute Python bytecode within a process.

### Q6. Why is multithreading useful for I/O-bound workloads?

Because threads can perform other work while one thread waits for an API response, database operation, or file operation.

### Q7. Why is multiprocessing better for CPU-bound workloads?

Multiprocessing uses separate processes, each with its own Python interpreter, allowing CPU-bound work to execute in parallel across multiple cores.

### Q8. What is a race condition?

A race condition occurs when multiple threads access shared data concurrently and the result depends on execution order.

### Q9. How do you prevent race conditions?

Use synchronization mechanisms such as Lock, RLock, Semaphore, and Condition.

### Q10. What is ThreadPoolExecutor?

It manages a pool of worker threads and provides a convenient way to execute multiple tasks concurrently.

### Q11. What is a Future?

A Future represents the eventual result of an asynchronous task.

### Q12. What is the difference between submit() and map()?

submit() submits an individual task and returns a Future.

map() executes a function over multiple inputs and returns results in input order.

### Q13. What happens when a worker thread throws an exception?

With ThreadPoolExecutor, the exception is stored in the Future and raised when result() is called.

### Q14. How do you handle timeouts in concurrent API calls?

Configure network timeouts in the HTTP client and use Future.result(timeout=...) when waiting for task completion.

### Q15. How do you limit concurrent API requests?

Configure max_workers in ThreadPoolExecutor or use a threading.Semaphore.

### Q16. How do you shut down a thread pool gracefully?

Use the executor as a context manager or call shutdown(wait=True).

---

# 20. Important Python Concurrency Concepts to Learn

| Concept | Python Module |
|---|---|
| Threading | threading |
| Thread pool | concurrent.futures |
| Multiprocessing | multiprocessing |
| Async programming | asyncio |
| Async HTTP | aiohttp / httpx |
| Synchronization | threading |
| Process communication | multiprocessing |
| Queues | queue |
| Locks | threading |
| Semaphores | threading |

---

# 21. Quick Revision

| Term | Meaning |
|---|---|
| Calling thread | Thread invoking a function |
| Main thread | Initial program execution thread |
| Worker thread | Thread executing a background task |
| start() | Starts a new thread |
| run() | Executes target function |
| join() | Waits for thread completion |
| Lock | Protects shared data |
| RLock | Reentrant lock |
| GIL | Global Interpreter Lock |
| Race condition | Concurrent access causes inconsistent results |
| Deadlock | Threads wait indefinitely for each other |
| ThreadPoolExecutor | Manages worker threads |
| Future | Represents an eventual task result |
| Daemon thread | Background thread that does not keep process alive |

---

# 22. Recommended Folder Structure

AI-Engineering-Playbook/

    Fundamentals/
        Python/
            python_basics.md
            python_oop.md
            python_functions.md
            python_multithreading.md
            python_multiprocessing.md
            python_concurrency.md
            python_asyncio.md
            python_interview_questions.md

