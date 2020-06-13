Welcome to the reactive-toolbox wiki!

## What Is Reactive Toolbox?
__Reactive Toolbox__ is a highly opinionated framework for writing modern, fast and efficient backend applications.

## Motivation
Every project is started because of some kind of motivation behind it.__Reactive Toolbox__ is not an exception.\
The __Reactive Toolbox__ was started as a research for new ways to write Java (and not just Java) backend applications. The main reason is heavy dissatisfaction of current state of the things:
 - Heavily outdated and error prone approaches.\
   Most Java backend application still written using synchronous code, using frameworks which use unnecessarily high amount of runtime reflection and promote "best practices" like code in string constants and exceptions in business logic.
 - Unacceptably high mental overhead doing projects using traditional approaches.\
   Traditional approaches are inherently unsafe and this means that a lot of mental resources are spent to keep in mind potential pitfalls.

Since modern applications are quickly increasing complexity all of the above means that traditional approaches are no more acceptable. Moreover, they are not fun anymore! 

## Reactive Toolbox Way
### Reduce Mental Overhead
__Reactive Toolbox__ borrows several ideas from Functional Programming to reduce mental overhead. Beside core things like immutability and heavy use of [Monads](#monads) and [Monadic behavior](#monadic_behavior), __Reactive Toolbox__ attempts to make [incorrect states unrepresentable](#make_incorrect_state_unrepresentable). Together these approaches significantly simplify writing code. The code overall is much more declarative, simple to write and read, even when you read code written quite long ago.
 Other things which reduce mental overhead:
 - Avoid using exceptions as much as possible and use _Result<T>_ to represent result of operation.
 - Clear separation of nullable and non-nullable values (parameters and results) by using _Option<T>_ to represent nullable values.
### Promise-based Asynchronous Processing Model
__Reactive Toolbox__ adopts asynchronous processing model based on [Promises](#promise_based_processing). This is the same approach as one used in JavaScript, although actual implementation and API is significantly different.
 The _Promise-based_ model has several advantages:
 - It's quite convenient for writing even complex processing scenarios without creating callback hell.
 - It allows writing easily scalable parallel processing code without worrying about synchronization and concurrent access issues.
 - Unlike some other asynchronous processing models it does not introduce any artificial entities like [Observable Streams](http://reactivex.io/).

The _Promise-based_ model is very close to [how application actually looks like](https://dev.to/siy/the-backend-revolution-or-why-iouring-is-so-important-444f) from the point of view of I/O. This means that by writing application this way we reducing abstraction overhead to minimum. 

### Built-in Task Scheduler
__Reactive Toolbox__ has built-in scheduler tuned for processing huge amounts of very small tasks. The Scheduler uses all CPU power available to application as efficiently as possible. The Scheduler achieves this with minimal possible number of threads, minimal number of context switches and minimal thread contention even on CPU's with high number of cores. Overall Task Scheduler is a perfect match for _Promise-based_ asynchronous processing model. Unless application does something very unusual, there is no need to have any other threads or thread pools.
### Fully Asynchronous I/O
__Reactive Toolbox__ is build around asynchronous I/O API introduced in Linix 5.1+ - [io_uring](https://kernel.dk/io_uring.pdf). This API provides very natural and extremely efficient API for implementation of [Proactor](https://en.wikipedia.org/wiki/Proactor_pattern) pattern which is a perfect fit for the _Promise-based_ Asynchronous Processing Model. One of less visible but extremely important properties of the __io_uring__ API: it enables batching/unbatching of the requests/responses when they cross application<->OS kernel boundary. This results to high efficiency while keeping __Reactive Toolbox__ API's simple and transparent.