# Inter-Process Communication: Proxy Server and Cache Server

Due to academic integrity, the project source code and detailed report are private. This public summary outlines the core objectives, challenges, and achievements. Code/reports cannot be shared, even on request.

## Project Overview

This project focused on designing and implementing a multi-part system to explore inter-process communication (IPC) and proxy server concepts in a UNIX/Linux environment. The assignment was divided into two main parts:

### Part 1: HTTP Proxy Server

- **Objective:** Extend a basic file server to act as a proxy, translating custom client requests into HTTP requests to a remote web server and relaying responses back to the client.
- **Key Skills:** Network programming, HTTP protocol, multi-threading, use of third-party libraries (libcurl), and robust error handling.
- **Outcome:** Built a multi-threaded proxy server capable of efficiently handling concurrent client requests and translating them into HTTP transactions, with proper resource management and error reporting.

### Part 2: Shared Memory Cache Server

- **Objective:** Implement a cache server and a proxy server that communicate via shared memory and message queues, simulating a high-performance local caching layer for file requests.
- **Key Skills:** POSIX shared memory, POSIX message queues, process synchronization (semaphores), multi-threaded design, and inter-process signaling/cleanup.
- **Outcome:** Developed a system where multiple proxy processes can interact with a single cache process using IPC mechanisms, supporting concurrent file transfers and robust synchronization.

## Project Resposibilities

- Designed and implemented both the proxy and cache server components, including all IPC mechanisms and synchronization logic.
- Developed a robust protocol for communication between processes, ensuring correctness and efficiency under concurrent workloads.
- Integrated signal handling for graceful cleanup of IPC resources.
- Extensively tested the system for correctness, concurrency, and resource management, including edge cases such as process startup order and error conditions.

## Learning Outcomes

- Gained hands-on experience with advanced UNIX/Linux IPC mechanisms (shared memory, message queues, semaphores).
- Deepened understanding of multi-threaded server architectures and synchronization challenges.
- Improved skills in designing robust, scalable systems for concurrent environments.
- Practiced defensive programming and resource management in systems-level C code.

## Technologies Used

- C (POSIX APIs)
- libcurl (HTTP client)
- POSIX threads (pthreads)
- POSIX shared memory and message queues
- Linux/UNIX development environment

## Project Impact

This project strengthened my ability to design and implement high-performance, concurrent systems using low-level OS primitives. It also reinforced best practices in resource management, error handling, and clean process termination—skills directly applicable to systems programming, backend engineering, and distributed systems roles.
