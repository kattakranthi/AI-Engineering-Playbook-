# Python Streams, Iterators, and Generators – Interview Questions and Answers

## 1. What are Streams in Python?

A stream is a sequence of data that can be processed incrementally rather than loading all the data into memory at once.

Python supports stream-oriented processing through:

- Iterators
- Generators
- File objects
- Generator expressions
- Streaming HTTP responses
- Asynchronous generators

### Example: Reading a file as a stream

```python
with open("transactions.txt", "r") as file:
    for line in file:
        print(line)
```

Python reads the file incrementally instead of loading the entire file into memory.

### Without streaming

```python
with open("transactions.txt", "r") as file:
    data = file.readlines()

for line in data:
    print(line)
```

`readlines()` loads all lines into memory.

### With streaming

```python
with open("transactions.txt", "r") as file:
    for line in file:
        print(line)
```

The file is processed line by line.

**Interview answer:**

"Streams allow us to process data incrementally. Instead of loading an entire dataset into memory, we process records as they become available. This is useful for large files, API responses, log processing, and enterprise data pipelines."

---

## 2. What is an Iterator in Python?

An iterator is an object that allows us to access elements one at a time.

An iterator implements two methods:

- `__iter__()`
- `__next__()`

### Example

```python
numbers = [10, 20, 30, 40]

iterator = iter(numbers)

print(next(iterator))  # 10
print(next(iterator))  # 20
print(next(iterator))  # 30
print(next(iterator))  # 40
```

Calling `next()` retrieves the next element.

When there are no more elements, Python raises `StopIteration`.

### Iterator execution flow

```text
List: [10, 20, 30, 40]
          |
          v
      iter(list)
          |
          v
       Iterator
          |
       next()
          |
          v
         10
          |
       next()
          |
          v
         20
          |
       next()
          |
          v
         30
```

### Important distinction

An iterable is an object that can return an iterator.

Examples:

- List
- Tuple
- String
- Dictionary
- Set

An iterator is the object that maintains the iteration state.

**Interview answer:**

"An iterable is an object that can provide an iterator. An iterator implements `__iter__()` and `__next__()` and returns one element at a time. It maintains its current position and raises StopIteration when the elements are exhausted."

---

## 3. What is a Generator in Python?

A generator is a special type of iterator created using a function containing the `yield` keyword or a generator expression.

Generators produce values lazily, meaning values are generated only when requested.

### Normal function using return

```python
def get_numbers():
    return [1, 2, 3, 4, 5]

numbers = get_numbers()

print(numbers)
```

This creates and returns the entire list.

### Generator function using yield

```python
def get_numbers():
    yield 1
    yield 2
    yield 3
    yield 4
    yield 5

numbers = get_numbers()

print(next(numbers))  # 1
print(next(numbers))  # 2
print(next(numbers))  # 3
```

The generator produces one value at a time.

### How yield works

When Python encounters `yield`:

1. It returns the current value.
2. It suspends the function execution.
3. It preserves local variables and execution state.
4. When `next()` is called again, execution resumes from where it stopped.

### Generator execution flow

```text
get_numbers()
     |
     v
 yield 1
     |
 Function pauses
     |
 next()
     |
     v
 yield 2
     |
 Function pauses
     |
 next()
     |
     v
 yield 3
```

**Interview answer:**

"A generator is a special iterator that produces values lazily using the yield keyword. It suspends execution between values and resumes when the next value is requested. Generators are memory efficient, especially when processing large datasets."

---

## 4. Difference between return and yield

| return | yield |
|---|---|
| Returns a value and exits the function | Produces a value and suspends execution |
| Function execution ends | Function can resume |
| Does not create a generator by itself | Makes a function a generator |
| Commonly returns a value or collection | Produces values incrementally |

### Example

```python
def normal_function():
    return 10
    return 20

def generator_function():
    yield 10
    yield 20
```

The normal function returns only `10`.

The generator produces `10` and then `20` on successive iterations.

---

## 5. What is lazy evaluation?

Lazy evaluation means calculating or producing a value only when it is required.

Generators use lazy evaluation.

### Example

```python
def generate_numbers():
    for number in range(1, 1000000):
        yield number

numbers = generate_numbers()

print(next(numbers))
print(next(numbers))
```

Python does not generate all one million values immediately.

It generates values as they are requested.

### Benefits

- Lower memory consumption.
- Efficient processing of large datasets.
- Better support for pipelines.
- Useful for streaming data from APIs and files.

---

## 6. What is the difference between a list and a generator?

| List | Generator |
|---|---|
| Stores elements in memory | Produces elements on demand |
| Eager evaluation | Lazy evaluation |
| Can access elements by index | Cannot directly access by index |
| Can iterate multiple times | Usually exhausted after one complete iteration |
| Higher memory usage for large data | Usually lower memory usage |

### List example

```python
numbers = [x for x in range(1000000)]
```

All one million elements are created and stored.

### Generator expression

```python
numbers = (x for x in range(1000000))
```

Values are produced when requested.

---

## 7. What is a Generator Expression?

A generator expression creates a generator using compact syntax.

### List comprehension

```python
numbers = [x * 2 for x in range(5)]

print(numbers)
```

Output:

```text
[0, 2, 4, 6, 8]
```

### Generator expression

```python
numbers = (x * 2 for x in range(5))

for number in numbers:
    print(number)
```

Output:

```text
0
2
4
6
8
```

### Syntax comparison

```python
# List comprehension
[x * 2 for x in range(10)]

# Generator expression
(x * 2 for x in range(10))
```

Use a list when you need the complete collection or repeated access. Use a generator when you want incremental processing.

---

## 8. What is the difference between an Iterator and a Generator?

| Iterator | Generator |
|---|---|
| General iteration protocol | Special type of iterator |
| Can be implemented using a class | Can be implemented using yield |
| Requires `__iter__()` and `__next__()` | Python generates iterator methods |
| Can have custom iteration logic | Concise way to implement lazy iteration |

### Custom iterator

```python
class NumberIterator:

    def __init__(self, limit):
        self.number = 1
        self.limit = limit

    def __iter__(self):
        return self

    def __next__(self):

        if self.number > self.limit:
            raise StopIteration

        result = self.number
        self.number += 1

        return result


numbers = NumberIterator(3)

for number in numbers:
    print(number)
```

Output:

```text
1
2
3
```

### Equivalent generator

```python
def number_generator(limit):

    for number in range(1, limit + 1):
        yield number


for number in number_generator(3):
    print(number)
```

A generator is generally simpler when you do not need a custom iterator class.

---

## 9. How do you process a large file efficiently?

Suppose we have a file containing 10 million financial transactions.

Loading the entire file into memory could consume significant memory.

### Inefficient approach

```python
with open("transactions.csv", "r") as file:
    records = file.readlines()

for record in records:
    process_transaction(record)
```

### Efficient streaming approach

```python
def read_transactions(file_path):

    with open(file_path, "r") as file:

        for line in file:
            yield line.strip()


def process_transaction(transaction):

    print("Processing:", transaction)


for transaction in read_transactions("transactions.csv"):

    process_transaction(transaction)
```

### Benefits

- Reads records incrementally.
- Avoids storing the entire file in memory.
- Supports large-scale data processing.
- Allows records to be processed as they arrive.

For structured CSV files, Python's `csv` module can also process records incrementally.

```python
import csv

with open("transactions.csv", newline="") as file:

    reader = csv.DictReader(file)

    for row in reader:
        process_transaction(row)
```

---

## 10. What is Streaming API response processing?

Streaming API responses allow an application to receive data incrementally instead of waiting for the complete response.

This is useful when:

- Responses are large.
- Data arrives continuously.
- The application needs to process records as they arrive.
- AI applications stream generated tokens to users.

### Example using Python requests

```python
import requests

url = "https://example.com/large-data"

with requests.get(url, stream=True, timeout=30) as response:

    response.raise_for_status()

    for chunk in response.iter_content(chunk_size=8192):

        if chunk:
            process_chunk(chunk)
```

### Explanation

- `stream=True` avoids eagerly downloading the complete response body.
- `iter_content()` yields response chunks.
- `chunk_size` controls the requested chunk size.
- The application processes chunks incrementally.

This is useful for downloading large reports or processing large API responses.

---

## 11. What is the difference between synchronous and asynchronous streaming?

### Synchronous streaming

The application processes data using normal iteration.

```python
def read_data():

    for number in range(5):
        yield number


for value in read_data():
    print(value)
```

### Asynchronous streaming

The application uses asynchronous generators with `async def` and `yield`.

```python
import asyncio

async def read_data():

    for number in range(5):

        await asyncio.sleep(1)

        yield number


async def main():

    async for value in read_data():
        print(value)


asyncio.run(main())
```

### Comparison

| Synchronous streaming | Asynchronous streaming |
|---|---|
| Uses `yield` | Uses `async def` and `yield` |
| Consumed using `for` | Consumed using `async for` |
| Blocking operations can block execution | Can cooperate with other async tasks |
| Suitable for files and synchronous iterators | Suitable for asynchronous I/O streams |

Important: An asynchronous generator is not automatically parallel. It allows other coroutines to run when it awaits asynchronous operations.

---

## 12. What is an asynchronous generator?

An asynchronous generator is a function declared with `async def` that uses `yield`.

It produces values asynchronously.

### Example

```python
import asyncio

async def transaction_stream():

    transactions = [
        "TXN001",
        "TXN002",
        "TXN003"
    ]

    for transaction in transactions:

        await asyncio.sleep(1)

        yield transaction


async def main():

    async for transaction in transaction_stream():

        print(transaction)


asyncio.run(main())
```

### Important concepts

- `async def`: Defines an asynchronous function.
- `yield`: Produces an item.
- `await`: Suspends execution while awaiting an asynchronous operation.
- `async for`: Consumes an asynchronous iterator.

---

## 13. What is itertools in Python?

`itertools` is a built-in Python module that provides efficient iterator-building functions.

It is useful for working with large collections and building data-processing pipelines.

### Example 1: count()

```python
import itertools

counter = itertools.count(1)

print(next(counter))  # 1
print(next(counter))  # 2
print(next(counter))  # 3
```

### Example 2: chain()

Combines multiple iterables.

```python
import itertools

a = [1, 2, 3]
b = [4, 5, 6]

result = itertools.chain(a, b)

for value in result:
    print(value)
```

Output:

```text
1
2
3
4
5
6
```

### Example 3: islice()

Retrieves a portion of an iterator.

```python
import itertools

numbers = itertools.count(1)

result = itertools.islice(numbers, 5)

print(list(result))
```

Output:

```text
[1, 2, 3, 4, 5]
```

### Example 4: groupby()

Groups consecutive elements based on a key.

```python
import itertools

transactions = [
    ("A", 100),
    ("A", 200),
    ("B", 300),
    ("B", 400)
]

for customer, records in itertools.groupby(
    transactions,
    key=lambda x: x[0]
):

    print(customer, list(records))
```

Important: `groupby()` groups consecutive matching keys. Sort the input by the grouping key first if you need all matching records grouped together.

---

## 14. What is backpressure in streaming?

Backpressure is a mechanism used to prevent a producer from generating data faster than a consumer can process it.

### Example

Imagine:

- Producer generates 10,000 records per second.
- Consumer processes 1,000 records per second.

The producer is generating data faster than the consumer can handle.

This can cause:

- Growing queues.
- Increased memory usage.
- Higher latency.
- Application instability.

### Architecture

```text
Producer
   |
   | 10,000 records/sec
   |
   v
Message Queue
   |
   | 1,000 records/sec
   |
   v
Consumer
```

### Solutions

1. Bounded queues.
2. Consumer throttling.
3. Rate limiting.
4. Flow control.
5. Batch processing.
6. Scaling consumers.
7. Pausing upstream reads when appropriate.

**Interview answer:**

"Backpressure controls the flow of data between producers and consumers. It prevents a fast producer from overwhelming a slower consumer. In Python, we can implement basic backpressure using bounded queues, semaphores, and producer-consumer coordination."

### Example using asyncio.Queue

```python
import asyncio

async def producer(queue):

    for number in range(10):

        await queue.put(number)

        print("Produced:", number)

    await queue.put(None)


async def consumer(queue):

    while True:

        item = await queue.get()

        try:

            if item is None:
                break

            print("Processing:", item)

            await asyncio.sleep(1)

        finally:
            queue.task_done()


async def main():

    queue = asyncio.Queue(maxsize=3)

    await asyncio.gather(
        producer(queue),
        consumer(queue)
    )


asyncio.run(main())
```

The bounded queue limits how many items can wait in memory. When the queue is full, `await queue.put()` waits until the consumer creates space.

---

## 15. How do generators help in ETL pipelines?

ETL stands for Extract, Transform, Load.

Generators can help process records incrementally.

### Example

```python
def extract():

    transactions = [
        {"amount": 100},
        {"amount": 200},
        {"amount": 300}
    ]

    for transaction in transactions:
        yield transaction


def transform(records):

    for record in records:

        record["amount"] = record["amount"] * 1.1

        yield record


def load(records):

    for record in records:

        print("Loading:", record)


data = extract()

transformed_data = transform(data)

load(transformed_data)
```

### Pipeline

```text
Extract
   |
   v
Generator
   |
   v
Transform
   |
   v
Generator
   |
   v
Load
```

Each stage processes one record and passes it to the next stage.

This is called lazy pipeline processing.

---

## 16. What are common mistakes when using generators?

### Mistake 1: Trying to access an element by index

```python
numbers = (x for x in range(5))

print(numbers[0])  # TypeError
```

Generators do not support direct indexing.

Correct approach:

```python
numbers = (x for x in range(5))

print(next(numbers))
```

### Mistake 2: Reusing an exhausted generator

```python
numbers = (x for x in range(3))

print(list(numbers))
print(list(numbers))
```

Output:

```text
[0, 1, 2]
[]
```

The generator has already been consumed.

If you need to iterate multiple times, create a new generator or use a reusable collection.

### Mistake 3: Using yield without understanding execution

```python
def numbers():

    print("Starting")

    yield 1

    print("Continuing")

    yield 2
```

The function does not execute fully when called. It starts executing when values are requested.

### Mistake 4: Keeping unnecessary references

Even though generators are memory efficient, objects retained in generator local variables can remain in memory while the generator is suspended.

Avoid retaining large objects unnecessarily.

---

# 17. Advanced interview questions

## Q1. Why are generators memory efficient?

**Answer:**

"Generators produce values on demand instead of storing all results in memory. This reduces memory consumption when processing large datasets. They are especially useful for file processing, ETL pipelines, and streaming APIs."

## Q2. Can we iterate over a generator more than once?

**Answer:**

"Normally, a generator is a one-time iterator. Once exhausted, it cannot restart automatically. We can create a new generator by calling the generator function again."

## Q3. What happens when a generator raises StopIteration?

**Answer:**

"StopIteration indicates that the generator has no more values to produce. A for loop handles this internally and terminates iteration. When implementing a generator, we normally use return to finish it rather than explicitly raising StopIteration."

## Q4. What is the difference between yield and yield from?

**Answer:**

"`yield` produces a value from the current generator. `yield from` delegates iteration to another iterable or generator."

Example:

```python
def child():
    yield 1
    yield 2


def parent():
    yield from child()
    yield 3


print(list(parent()))
```

Output:

```text
[1, 2, 3]
```

## Q5. What is the difference between iter() and next()?

**Answer:**

"`iter()` obtains an iterator from an iterable. `next()` retrieves the next item from an iterator."

Example:

```python
numbers = [1, 2, 3]

iterator = iter(numbers)

print(next(iterator))
```

## Q6. When would you use generators instead of lists?

**Answer:**

"I would use generators when processing large datasets, reading files, consuming streaming API responses, or building ETL pipelines where I do not need all the data in memory at once. I would use lists when I need random access, repeated iteration, or the complete collection."

## Q7. How would you process one million transactions efficiently?

**Answer:**

"I would avoid loading all one million transactions into memory. I would use a streaming or paginated approach to retrieve records incrementally, validate and transform them, and write them in controlled batches. I would use bounded queues if producer and consumer speeds differ, and monitor memory, throughput, and processing latency."

## Q8. Are generators thread-safe?

**Answer:**

"Generators are not inherently thread-safe. If multiple threads access the same generator concurrently, execution can produce unexpected behavior or raise an error. I would use a lock or a dedicated producer-consumer queue to coordinate access."

## Q9. Are generators asynchronous?

**Answer:**

"Normal generators are synchronous iterators. Asynchronous generators use async def with yield and are consumed using async for. They are useful when producing data involves asynchronous I/O."

## Q10. Does using a generator guarantee better performance?

**Answer:**

"No. Generators usually reduce memory consumption for incremental processing, but they introduce per-item execution overhead. For small datasets, a list may be simpler and faster. The choice depends on memory requirements, access patterns, and processing needs."

---

# 18. Python streaming concepts – Quick reference

| Concept | Meaning |
|---|---|
| Iterable | Object that can return an iterator |
| Iterator | Object that returns elements one at a time |
| Generator | Special iterator implemented using yield |
| yield | Produces a value and suspends execution |
| return | Exits a function |
| Lazy evaluation | Produces values only when requested |
| Generator expression | Compact syntax for creating generators |
| `iter()` | Creates or obtains an iterator |
| `next()` | Retrieves the next value |
| StopIteration | Indicates that iteration is complete |
| `async for` | Iterates over asynchronous iterators |
| `async yield` | Not valid syntax; asynchronous generators use `async def` with `yield` |
| Backpressure | Controls producer-to-consumer data flow |
| itertools | Built-in iterator utility module |

---

# 19. Enterprise use cases

| Use case | Python concept |
|---|---|
| Processing large CSV files | File iteration / generators |
| Processing API response chunks | Streaming HTTP |
| AI token streaming | Async generators / streaming responses |
| Large ETL pipelines | Generator pipelines |
| Log processing | File streams |
| Real-time event processing | Async iteration / queues |
| Controlling producer-consumer flow | Bounded queues / backpressure |
| Batch transaction processing | Iterators / generators |

## Final interview takeaway

For a senior Python or AI Engineer role, be prepared to explain:

1. Iterable vs iterator vs generator.
2. `yield` vs `return`.
3. Lazy vs eager evaluation.
4. Generator vs list comprehension.
5. Synchronous vs asynchronous generators.
6. Streaming large files and API responses.
7. Backpressure and bounded queues.
8. Producer-consumer architecture.
9. Generator-based ETL pipelines.
10. Memory efficiency and performance trade-offs.
