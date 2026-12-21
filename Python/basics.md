# Python REST APIs, Asyncio, Concurrency and Multithreading

## 1. Python REST APIs

### Q1. What is a REST API?

REST stands for Representational State Transfer.

A REST API is an architectural style that allows applications to communicate over HTTP using standard methods.

For example, a Python application can expose REST endpoints that allow another application to retrieve, create, update, or delete data.

Common HTTP methods:

| HTTP Method | Purpose | Example |
|---|---|---|
| GET | Retrieve data | Get customer details |
| POST | Create data | Create customer |
| PUT | Replace/update resource | Update customer |
| PATCH | Partially update resource | Update customer email |
| DELETE | Delete resource | Delete customer |

### Q2. What is FastAPI?

FastAPI is a modern Python web framework used to build high-performance REST APIs.

It supports:

- Asynchronous programming using async and await.
- Automatic API documentation.
- Request validation using Pydantic.
- Type hints.
- Dependency injection.
- Integration with Python ML and AI applications.

Example:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/customers/{customer_id}")
async def get_customer(customer_id: int):
    return {
        "customer_id": customer_id,
        "name": "John"
    }
```

When we call:

```text
GET /customers/101
```

Response:

```json
{
    "customer_id": 101,
    "name": "John"
}
```

### Q3. What is the difference between Flask and FastAPI?

| Feature | Flask | FastAPI |
|---|---|---|
| Framework | Lightweight web framework | Modern API framework |
| Async support | Available with limitations | Built-in async support |
| Validation | Usually requires extensions | Pydantic integration |
| API documentation | Additional configuration | Automatic OpenAPI docs |
| Type hints | Optional | Strongly integrated |
| Common use | Web applications and APIs | REST APIs and AI services |

### Q4. What is Pydantic?

Pydantic is a Python library used for data validation and serialization.

FastAPI uses Pydantic models to validate incoming API requests.

Example:

```python
from pydantic import BaseModel

class Customer(BaseModel):
    customer_id: int
    name: str
    email: str

customer = Customer(
    customer_id=101,
    name="John",
    email="john@example.com"
)

print(customer.model_dump())
```

If the customer ID is supplied as an invalid value, Pydantic validates the input and reports a validation error.

### Q5. How do you handle exceptions in FastAPI?

FastAPI provides HTTPException to return appropriate HTTP error responses.

Example:

```python
from fastapi import FastAPI, HTTPException

app = FastAPI()

@app.get("/customers/{customer_id}")
async def get_customer(customer_id: int):

    if customer_id <= 0:
        raise HTTPException(
            status_code=400,
            detail="Invalid customer ID"
        )

    return {"customer_id": customer_id}
```

### Q6. What are common HTTP status codes?

| Status | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Validation Error |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

### Q7. How do you secure a Python REST API?

Common security techniques:

1. Authentication using OAuth 2.0 or OpenID Connect.
2. JWT token validation.
3. Role-based access control.
4. Input validation.
5. HTTPS/TLS.
6. Rate limiting.
7. Secure secret management.
8. Logging and monitoring.
9. Preventing SQL injection.
10. Avoiding sensitive information in logs.

For enterprise AI applications, API authentication and authorization should be enforced before allowing users to access LLM services or enterprise documents.

---

# 2. Python Asyncio

## Q8. What is Asyncio?

Asyncio is a Python library used to write asynchronous programs.

It is particularly useful for I/O-bound operations such as:

- Calling external REST APIs.
- Database queries using async drivers.
- Reading and writing files using asynchronous libraries.
- Calling LLM APIs.
- Waiting for network responses.

Asyncio allows a program to perform other work while an asynchronous operation is waiting for a result.

It generally uses an event loop to schedule and execute coroutines.

## Q9. What are async and await?

`async` defines a coroutine function.

`await` suspends the current coroutine until an awaitable operation can provide its result, allowing the event loop to run other tasks.

Example:

```python
import asyncio

async def get_customer():
    print("Calling customer API")

    await asyncio.sleep(2)

    print("Customer response received")

    return {"customer_id": 101}

async def main():

    customer = await get_customer()

    print(customer)

asyncio.run(main())
```

Execution:

```text
Calling customer API
        |
        v
Wait for 2 seconds
        |
        v
Customer response received
        |
        v
Print customer details
```

Important:

`asyncio.sleep()` is non-blocking. It gives the event loop an opportunity to execute other tasks.

## Q10. What is a coroutine?

A coroutine is a function defined using the async keyword.

It can suspend execution using await and resume later.

Example:

```python
async def get_data():
    return "Data received"
```

Calling the function directly:

```python
result = get_data()
```

Returns a coroutine object, not the final result.

To execute it:

```python
result = await get_data()
```

Or execute it from synchronous application entry code using asyncio.run().

## Q11. What is an Event Loop?

An event loop is responsible for scheduling and executing asynchronous tasks.

It manages coroutines and determines which coroutine can execute when another coroutine is waiting.

Example:

```text
             Event Loop
                 |
       +---------+---------+
       |         |         |
     Task 1    Task 2    Task 3
       |         |         |
    API call  DB call   LLM call
       |         |         |
    Waiting   Waiting   Waiting
       |         |         |
       +---------+---------+
                 |
          Resume tasks
                 |
                 v
          Collect results
```

The event loop can switch between ready coroutines without creating a separate OS thread for each coroutine.

## Q12. What is the difference between async and synchronous programming?

### Synchronous execution

Operations execute sequentially.

Example:

```python
import time

def api_call(name):
    print(f"Starting {name}")

    time.sleep(3)

    print(f"Completed {name}")

api_call("API 1")
api_call("API 2")
api_call("API 3")
```

Total execution time is approximately:

```text
3 + 3 + 3 = 9 seconds
```

### Asynchronous execution

```python
import asyncio

async def api_call(name):
    print(f"Starting {name}")

    await asyncio.sleep(3)

    print(f"Completed {name}")

async def main():

    await asyncio.gather(
        api_call("API 1"),
        api_call("API 2"),
        api_call("API 3")
    )

asyncio.run(main())
```

Total execution time is approximately:

```text
3 seconds
```

All three operations are waiting concurrently.

The actual time depends on scheduling and external service behavior.

## Q13. What is asyncio.gather()?

asyncio.gather() runs multiple awaitable operations concurrently and collects their results.

Example:

```python
import asyncio

async def get_customer():
    await asyncio.sleep(2)
    return "Customer"

async def get_account():
    await asyncio.sleep(3)
    return "Account"

async def main():

    results = await asyncio.gather(
        get_customer(),
        get_account()
    )

    print(results)

asyncio.run(main())
```

Output:

```text
['Customer', 'Account']
```

The total waiting time is approximately 3 seconds rather than 5 seconds.

## Q14. What is asyncio.create_task()?

create_task() schedules a coroutine to run as an asyncio Task.

Example:

```python
import asyncio

async def process_order():
    await asyncio.sleep(3)
    print("Order processed")

async def main():

    task = asyncio.create_task(process_order())

    print("Other work can execute")

    await task

asyncio.run(main())
```

The task is scheduled to run while the main coroutine continues executing.

## Q15. What is the difference between gather() and create_task()?

| Feature | gather() | create_task() |
|---|---|---|
| Purpose | Run multiple awaitables together | Schedule one coroutine |
| Returns | Combined results | Task object |
| Execution | Coordinates multiple awaitables | Schedules a coroutine |
| Common use | Parallel API calls | Background concurrent task |

They can also be used together.

## Q16. What is asyncio.Semaphore?

A Semaphore limits the number of concurrent operations.

Example:

Suppose we have 100 API requests but want to allow only 10 concurrent calls.

```python
import asyncio

semaphore = asyncio.Semaphore(10)

async def call_api(i):

    async with semaphore:

        print(f"Calling API {i}")

        await asyncio.sleep(2)

        print(f"Completed API {i}")

async def main():

    tasks = [
        call_api(i)
        for i in range(100)
    ]

    await asyncio.gather(*tasks)

asyncio.run(main())
```

Only 10 coroutines can enter the protected section at the same time.

The remaining requests wait until a slot becomes available.

## Q17. What is asyncio.Lock?

asyncio.Lock prevents multiple coroutines from accessing a shared resource simultaneously.

Example:

```python
import asyncio

lock = asyncio.Lock()

counter = 0

async def increment():

    global counter

    async with lock:

        counter += 1

async def main():

    tasks = [
        increment()
        for _ in range(1000)
    ]

    await asyncio.gather(*tasks)

    print(counter)

asyncio.run(main())
```

Expected output:

```text
1000
```

The lock protects the shared counter from concurrent coroutine access.

Note: asyncio.Lock is designed for synchronization among coroutines in an event loop, not as a thread-safe lock across OS threads.

---

# 3. Python Concurrency

## Q18. What is Concurrency?

Concurrency means managing multiple tasks during overlapping periods of time.

The tasks may make progress by taking turns rather than necessarily executing simultaneously.

Example:

An AI application needs to:

1. Retrieve documents from a vector database.
2. Call an external customer API.
3. Retrieve account information from a database.
4. Call an LLM.

Instead of waiting for each I/O operation sequentially, the application can perform multiple operations concurrently.

## Q19. What is Parallelism?

Parallelism means executing multiple operations simultaneously, generally on multiple CPU cores.

Example:

A system has four CPU cores.

It can execute four CPU-bound processes simultaneously, assuming sufficient available resources.

## Q20. What is the difference between Concurrency and Parallelism?

| Feature | Concurrency | Parallelism |
|---|---|---|
| Meaning | Multiple tasks make progress | Multiple tasks execute simultaneously |
| Execution | May take turns | Simultaneous execution |
| CPU cores | Can work with one core | Generally multiple cores |
| Main objective | Manage multiple tasks | Execute tasks simultaneously |
| Example | Async API calls | Multiprocessing |

Important:

Concurrency is about task coordination. Parallelism is about simultaneous execution.

## Q21. What are I/O-bound and CPU-bound operations?

### I/O-bound operations

Operations spend most of their time waiting for external resources.

Examples:

- Calling REST APIs.
- Database queries.
- Network communication.
- Reading files.
- Calling external LLM APIs.

Suitable approaches:

- Asyncio.
- Multithreading.

### CPU-bound operations

Operations spend most of their time performing calculations.

Examples:

- Image processing.
- Large mathematical calculations.
- Data transformations.
- CPU-intensive machine learning computations.

Suitable approaches:

- Multiprocessing.
- Native libraries that release the GIL.
- Distributed processing when necessary.

## Q22. What is the Python GIL?

GIL stands for Global Interpreter Lock.

In conventional CPython builds with the GIL enabled, it is a mechanism that allows only one thread at a time to execute Python bytecode within a process.

This affects CPU-bound multithreading because multiple Python threads generally cannot execute Python bytecode in parallel within that process.

However, threads can overlap during I/O operations, and some native extensions release the GIL during computation.

Modern CPython also offers optional free-threaded builds, so the GIL behavior depends on the Python build and version.

## Q23. Does Asyncio provide parallel execution?

Not by itself.

Asyncio generally runs coroutines on a single event-loop thread.

It provides concurrency by allowing coroutines to suspend during I/O waits and allowing other coroutines to run.

For CPU-bound operations, use multiprocessing, an appropriate native library, or an executor.

## Q24. What is the difference between Blocking and Non-blocking I/O?

### Blocking I/O

The current thread waits until an operation completes.

Example:

```python
import time

def get_data():
    time.sleep(5)
    return "Data received"
```

The thread cannot execute other Python work during the sleep.

### Non-blocking asynchronous I/O

```python
import asyncio

async def get_data():
    await asyncio.sleep(5)
    return "Data received"
```

The coroutine suspends and the event loop can run other tasks.

---

# 4. Python Multithreading

## Q25. What is Multithreading?

Multithreading means running multiple threads within a single process.

Each thread has its own execution flow but shares the process memory.

It is commonly used for I/O-bound operations.

Example:

An application needs to call five external REST APIs.

Instead of waiting for each API sequentially, it can use multiple threads to make overlapping calls.

## Q26. How do you implement multithreading in Python?

Python provides the threading module.

Example:

```python
import threading
import time

def call_api(name):

    print(f"Starting {name}")

    time.sleep(3)

    print(f"Completed {name}")

threads = []

for i in range(5):

    thread = threading.Thread(
        target=call_api,
        args=(f"API {i}",)
    )

    threads.append(thread)

    thread.start()

for thread in threads:
    thread.join()

print("All API calls completed")
```

Execution:

```text
Main Thread
    |
    +---- Thread 1 -> API 1
    |
    +---- Thread 2 -> API 2
    |
    +---- Thread 3 -> API 3
    |
    +---- Thread 4 -> API 4
    |
    +---- Thread 5 -> API 5
```

All five threads can overlap while waiting for I/O.

## Q27. What is thread.start()?

start() creates and starts a new thread.

Example:

```python
thread.start()
```

It schedules the thread to execute its target function.

## Q28. What is thread.join()?

join() makes the calling thread wait until another thread completes.

Example:

```python
thread.start()

thread.join()

print("Thread completed")
```

Without join(), the main thread does not explicitly wait at that point for the worker thread to finish.

## Q29. What is ThreadPoolExecutor?

ThreadPoolExecutor manages a pool of worker threads.

It avoids manually creating and managing threads for every operation.

Example:

```python
from concurrent.futures import ThreadPoolExecutor
import time

def call_api(i):

    time.sleep(2)

    return f"API {i} completed"

with ThreadPoolExecutor(max_workers=5) as executor:

    results = executor.map(
        call_api,
        range(10)
    )

    for result in results:
        print(result)
```

Only five worker threads can execute tasks concurrently.

The remaining tasks wait for available workers.

## Q30. What is a Race Condition?

A race condition occurs when multiple threads access and modify shared data, and the final result depends on the timing of their execution.

Example:

Two threads increment the same counter.

Without proper synchronization, updates can be lost.

Solution:

Use a Lock or another suitable synchronization mechanism.

## Q31. What is Thread Lock?

A thread lock ensures that only one thread at a time can access a protected critical section.

Example:

```python
import threading

counter = 0

lock = threading.Lock()

def increment():

    global counter

    for _ in range(10000):

        with lock:

            counter += 1

threads = []

for _ in range(5):

    thread = threading.Thread(
        target=increment
    )

    threads.append(thread)

    thread.start()

for thread in threads:
    thread.join()

print(counter)
```

Expected output:

```text
50000
```

## Q32. What is Deadlock?

Deadlock occurs when two or more threads wait indefinitely for resources held by each other.

Example:

```text
Thread 1 holds Lock A
Thread 2 holds Lock B

Thread 1 waits for Lock B
Thread 2 waits for Lock A

Both threads wait forever.
```

Ways to prevent deadlocks:

1. Acquire locks in a consistent order.
2. Avoid holding locks for long periods.
3. Use timeouts when appropriate.
4. Minimize nested locking.
5. Release locks safely using context managers.

## Q33. What is the difference between threading.Lock and threading.RLock?

Lock:

A normal mutual exclusion lock. A thread cannot acquire the same lock again while it already holds it.

RLock:

A reentrant lock. The same thread can acquire it multiple times and must release it the corresponding number of times.

---

# 5. Python Multiprocessing

## Q34. What is Multiprocessing?

Multiprocessing uses multiple operating system processes to execute tasks.

Each process has its own Python interpreter and memory space.

It is useful for CPU-bound tasks because separate processes can execute Python code in parallel across CPU cores.

Example:

```python
from multiprocessing import Process
import os

def process_task(name):

    print(
        f"Process {name}, PID: {os.getpid()}"
    )

if __name__ == "__main__":

    processes = []

    for i in range(4):

        process = Process(
            target=process_task,
            args=(i,)
        )

        processes.append(process)

        process.start()

    for process in processes:
        process.join()
```

## Q35. What is the difference between Multithreading and Multiprocessing?

| Feature | Multithreading | Multiprocessing |
|---|---|---|
| Execution unit | Thread | Process |
| Memory | Shared within process | Separate process memory |
| GIL impact | Relevant in conventional CPython | Each process has its own interpreter |
| Best suited for | I/O-bound tasks | CPU-bound tasks |
| Communication | Shared memory | IPC, queues, pipes |
| Resource overhead | Generally lower | Generally higher |

## Q36. What is ProcessPoolExecutor?

ProcessPoolExecutor manages a pool of worker processes.

Example:

```python
from concurrent.futures import ProcessPoolExecutor

def calculate_square(number):

    return number * number

if __name__ == "__main__":

    with ProcessPoolExecutor(
        max_workers=4
    ) as executor:

        results = executor.map(
            calculate_square,
            range(10)
        )

        print(list(results))
```

This distributes CPU work across processes.

---

# 6. Asyncio vs Multithreading vs Multiprocessing

## Q37. When should you use each approach?

| Scenario | Recommended approach |
|---|---|
| Calling 100 external REST APIs | Asyncio |
| Calling blocking APIs using synchronous libraries | Multithreading |
| CPU-intensive calculations | Multiprocessing |
| Processing images in parallel | Multiprocessing or native libraries |
| Calling multiple LLM APIs | Asyncio |
| Database calls using async drivers | Asyncio |
| File operations using blocking libraries | Multithreading |
| Large CPU-heavy data transformations | Multiprocessing or distributed processing |

## Q38. Can we combine Asyncio and Multithreading?

Yes.

Python allows asynchronous applications to use thread pools for blocking operations.

Example:

```python
import asyncio
import time

def blocking_operation():

    time.sleep(3)

    return "Completed"

async def main():

    result = await asyncio.to_thread(
        blocking_operation
    )

    print(result)

asyncio.run(main())
```

`asyncio.to_thread()` runs the blocking function in a separate thread so that it does not block the event-loop thread.

This is particularly useful when integrating older synchronous libraries into an asynchronous application.

---

# 7. Practical Enterprise AI Architecture Example

## Q39. How would you design a Python FastAPI application that calls multiple external services concurrently?

Scenario:

A user asks an AI assistant for retirement account information.

The application needs to:

1. Retrieve customer information.
2. Retrieve investment information.
3. Retrieve retirement-plan information.
4. Retrieve relevant documents from a vector database.
5. Call an LLM to generate the response.

Architecture:

```text
                 User
                   |
                   v
              FastAPI API
                   |
                   v
           Authentication Layer
                   |
                   v
            Request Validation
                   |
                   v
            Async Orchestrator
                   |
       +-----------+-----------+
       |           |           |
       v           v           v
   Customer    Investment   Retirement
     API          API         API
       |           |           |
       +-----------+-----------+
                   |
                   v
             Vector Database
                   |
                   v
             Retrieved Context
                   |
                   v
                 LLM API
                   |
                   v
             Response Validation
                   |
                   v
                User
```

### Example Implementation

```python
import asyncio
from fastapi import FastAPI

app = FastAPI()

async def get_customer():

    await asyncio.sleep(2)

    return {
        "customer": "John"
    }

async def get_investments():

    await asyncio.sleep(3)

    return {
        "investments": ["Fund A", "Fund B"]
    }

async def get_retirement_plan():

    await asyncio.sleep(2)

    return {
        "plan": "Retirement Plan"
    }

@app.get("/retirement-summary")
async def retirement_summary():

    customer, investments, plan = await asyncio.gather(
        get_customer(),
        get_investments(),
        get_retirement_plan()
    )

    return {
        "customer": customer,
        "investments": investments,
        "plan": plan
    }
```

The three independent operations run concurrently.

Their combined waiting time is approximately three seconds rather than seven seconds.

In production, also implement:

- Authentication and authorization.
- Request timeouts.
- Retry policies for transient failures.
- Circuit breakers.
- Concurrency limits.
- Structured logging.
- Distributed tracing.
- Error handling.
- Idempotency where applicable.

Note: These examples use simulated waits. Real integrations require appropriate async HTTP clients, database drivers, and external service configurations.

---

# 8. Important Senior Python Interview Questions

## Q40. Does Python support true multithreading?

Yes, Python supports multiple threads.

However, conventional GIL-enabled CPython generally allows only one thread at a time to execute Python bytecode within a process.

Threads remain useful for I/O-bound operations.

## Q41. Why is Asyncio suitable for calling multiple APIs?

API calls spend significant time waiting for network responses.

Asyncio allows the event loop to execute other coroutines during these waiting periods, improving resource utilization and throughput.

## Q42. What happens if we use time.sleep() inside an async function?

time.sleep() blocks the current thread, including the event-loop thread if called directly from a coroutine running on that loop.

This prevents other coroutines on that loop from making progress during the sleep.

Use:

```python
await asyncio.sleep(5)
```

instead.

## Q43. What happens if we call a blocking database library inside an async endpoint?

The blocking operation can block the event-loop thread and reduce the ability of the application to handle other requests.

Solutions:

1. Use an asynchronous database driver.
2. Run blocking database operations in a thread pool.
3. Use a suitable synchronous execution model.

## Q44. How do you prevent too many concurrent API requests?

Use:

- asyncio.Semaphore.
- Connection pooling.
- Rate limiting.
- Bounded task queues.
- Request timeouts.

## Q45. What is a ThreadPool?

A ThreadPool is a collection of reusable worker threads.

Instead of creating a new thread for every request, the application submits tasks to a pool.

This reduces thread creation overhead and allows concurrency to be controlled.

## Q46. What is the difference between asyncio.gather() and asyncio.TaskGroup?

Both coordinate multiple asynchronous tasks.

- gather() collects results from multiple awaitables.
- TaskGroup provides structured concurrency: child tasks are managed within a defined scope, and failures trigger coordinated cancellation of remaining tasks.

TaskGroup is available in Python 3.11 and later.

Example:

```python
import asyncio

async def task_one():
    await asyncio.sleep(2)
    return "Task 1"

async def task_two():
    await asyncio.sleep(3)
    return "Task 2"

async def main():

    async with asyncio.TaskGroup() as tg:

        task1 = tg.create_task(task_one())

        task2 = tg.create_task(task_two())

    print(task1.result())
    print(task2.result())

asyncio.run(main())
```

## Q47. What is an asyncio.Queue?

An asyncio.Queue is an asynchronous, FIFO queue used to exchange data between coroutines.

It is useful for producer-consumer patterns.

Example:

```python
import asyncio

async def producer(queue):

    for i in range(5):

        await queue.put(i)

        print("Produced:", i)

async def consumer(queue):

    while True:

        item = await queue.get()

        try:
            print("Consumed:", item)

        finally:
            queue.task_done()

async def main():

    queue = asyncio.Queue()

    consumer_task = asyncio.create_task(
        consumer(queue)
    )

    await producer(queue)

    await queue.join()

    consumer_task.cancel()

    try:
        await consumer_task
    except asyncio.CancelledError:
        pass

asyncio.run(main())
```

## Q48. What is a context switch?

A context switch occurs when the execution moves from one thread or process to another.

The operating system saves the current execution state and restores another execution state.

Context switching has overhead, so creating too many threads or processes can reduce performance.

## Q49. What is thread-safe code?

Thread-safe code behaves correctly when accessed by multiple threads concurrently.

Common approaches:

- Locks.
- Thread-safe queues.
- Immutable data.
- Proper synchronization.
- Avoiding shared mutable state.

## Q50. What is the difference between asyncio.Lock and threading.Lock?

asyncio.Lock synchronizes coroutines running on an event loop.

threading.Lock synchronizes OS threads.

They are not interchangeable.

---

# 9. Quick Interview Revision

| Concept | Important point |
|---|---|
| REST API | Communication using HTTP methods |
| FastAPI | Python framework for building APIs |
| Pydantic | Data validation and serialization |
| Asyncio | Asynchronous programming |
| async | Defines coroutine function |
| await | Suspends coroutine until awaitable completes |
| Event Loop | Schedules asynchronous tasks |
| Coroutine | Asynchronous execution unit |
| gather() | Runs multiple awaitables concurrently |
| create_task() | Schedules coroutine as a task |
| Semaphore | Limits concurrent operations |
| Asyncio Lock | Synchronizes coroutines |
| Concurrency | Multiple tasks make overlapping progress |
| Parallelism | Tasks execute simultaneously |
| Multithreading | Multiple threads in one process |
| Multiprocessing | Multiple OS processes |
| GIL | Coordinates Python bytecode execution in conventional CPython |
| Race Condition | Result depends on concurrent execution timing |
| Deadlock | Tasks wait indefinitely for each other |
| ThreadPoolExecutor | Manages reusable worker threads |
| ProcessPoolExecutor | Manages reusable worker processes |

---

# 10. Key Takeaways

1. Use FastAPI to build Python REST APIs.
2. Use Pydantic for request validation.
3. Use Asyncio for concurrent I/O-bound workloads.
4. Use Multithreading for blocking I/O operations.
5. Use Multiprocessing for CPU-bound Python workloads.
6. Understand the Python GIL.
7. Use Locks to protect shared mutable state.
8. Use Semaphores to control concurrency.
9. Use ThreadPoolExecutor for managing worker threads.
10. Use ProcessPoolExecutor for managing worker processes.
11. Understand the difference between concurrency and parallelism.
12. Avoid blocking calls inside asynchronous endpoints.
13. Implement timeouts, retries, rate limits, and monitoring in production APIs.
