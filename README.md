# Concurrent Event Management System

A Java-based console application demonstrating multithreading, concurrent task execution, and thread coordination through the Java Thread API.

## Project Overview

The Concurrent Event Management System is an extension of a basic event management application. It demonstrates how independent administrative operations, such as guest registration and budget calculation, can execute using separate threads.

Instead of performing every operation sequentially, the application launches two worker threads, allowing the tasks to execute concurrently.

## Features

- **Concurrent Budget Management:** Calculates venue and catering expenses in a separate thread.
- **Concurrent Guest Registration:** Registers and stores guest names independently.
- **Thread Coordination:** Uses `join()` to coordinate worker thread completion before generating the final report.
- **Consolidated Reporting:** Displays guest information and the calculated event budget.

## Project Architecture

The application contains three main classes:

### 1. BudgetThread
- Extends the Java `Thread` class.
- Overrides the `run()` method.
- Collects venue and catering costs.
- Calculates the total estimated budget.

### 2. GuestThread
- Extends the Java `Thread` class.
- Overrides the `run()` method.
- Collects guest names.
- Uses `ArrayList<String>` to store guest information.

### 3. MultiThreadedEvent
- Acts as the main coordinator.
- Creates both worker threads.
- Starts concurrent execution using `start()`.
- Uses `join()` to wait for worker completion.
- Displays the consolidated event report.

## Technologies Used

- Java
- Java Thread API
- Multithreading
- Object-Oriented Programming
- Java Collections Framework
- ArrayList
- Scanner

## Core Concepts Demonstrated

- **Thread Inheritance:** Creating custom thread classes by extending `Thread`.
- **Concurrent Execution:** Launching independent tasks using `start()`.
- **Thread Coordination:** Using `join()` to wait for worker threads.
- **Method Overriding:** Implementing independent execution logic through `run()`.
- **Dynamic Collections:** Storing guest names using `ArrayList`.

## Execution Flow

1. Initialize the main application.
2. Create the budget and guest registration threads.
3. Start both threads.
4. Allow both tasks to execute concurrently.
5. Wait for their completion using `join()`.
6. Generate the consolidated event report.

## How to Run

### Prerequisites
- Java Development Kit (JDK) installed.
- Java-compatible IDE or terminal.

### Steps

1. Clone or download this repository.
2. Navigate to the project directory.
3. Compile the source file:

   `javac -d out src/eventproject/MultiThreadedEvent.java`

4. Execute the application:

   `java -cp out eventproject.MultiThreadedEvent`

## Important Implementation Note

Both worker threads currently create separate Scanner objects over the shared `System.in` input stream. This can cause input conflicts because both scanners access the same underlying stream.

A future improvement would be to use a single coordinated input mechanism and pass collected data to the worker threads.

The current implementation demonstrates thread creation and coordination; it does not implement explicit shared-data synchronization or thread-safe console input.

## Project Status

Completed foundational multithreading prototype.

## Future Enhancements

- Thread-safe input handling.
- ExecutorService-based task management.
- Improved exception handling.
- Input validation.
- Persistent event data storage.
- Better coordination of concurrent operations.

## License

To be determined.
