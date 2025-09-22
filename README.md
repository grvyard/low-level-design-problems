# Low-Level Design (LLD) Practice Questions

## Table of Contents
- [Beginner Level Questions](#beginner-level-questions)
- [Intermediate Level Questions](#intermediate-level-questions)
- [Advanced Level Questions](#advanced-level-questions)
- [Design Pattern Focused Questions](#design-pattern-focused-questions)
- [Real-World System Questions](#real-world-system-questions)
- [Object-Oriented Design Questions](#object-oriented-design-questions)
- [Data Structure Design Questions](#data-structure-design-questions)
- [Concurrency & Threading Questions](#concurrency--threading-questions)
- [Practice Approach](#practice-approach)

---

## Beginner Level Questions
### Basic Object-Oriented Design
- **Library Management System**
    - Books, members, librarians
    - Borrowing, returning, searching functionality
    - Different book types (novels, textbooks, magazines)

- **ATM Machine**
    - Basic operations, authentication, transactions
    - Handle savings and checking accounts

- **Calculator**
    - Arithmetic + scientific operations
    - Strategy pattern for operations

- **Tic-Tac-Toe Game**
    - Two-player, game board, logic
    - Winner detection and game states

- **Student Management System**
    - Manage students, courses, grades
    - Enrollment, grade calculation, reporting
    - Undergraduate and graduate students

- **Online Shopping Cart**
    - Products, cart operations, checkout
    - Different product types, pricing

- **Hotel Room Booking System**
    - Rooms, reservations, guests
    - Room types, pricing strategies

- **Employee Management System**
    - Employees, salary calculation, departments
    - Reporting structures

---

## Intermediate Level Questions
### More Complex Business Logic
- **Parking Lot System** – multi-level, vehicle types, spot allocation, fee calculation
- **Elevator System** – multiple elevators, scheduling, emergency handling
- **Chess Game** – pieces, movement rules, check/checkmate/stalemate
- **Online Chat System** – users, chat rooms, private/group messaging
- **Restaurant Management System** – menu, order, billing, tables, waiters, kitchen ops
- **Movie Ticket Booking System** – theaters, shows, seats, bookings, payment, cancellation
- **Online Auction System** – items, bidding, auction types, payment processing
- **Food Delivery System** – restaurants, orders, delivery partners, ratings/reviews

---

## Advanced Level Questions
### Complex System Design
- **Distributed Cache System** – eviction policies, consistency, replication
- **Rate Limiter** – token bucket, sliding window, distributed strategy
- **URL Shortener** – aliases, analytics, scalability, expiration
- **Social Media News Feed** – posts, followers, feed generation, performance
- **Real-time Collaborative Editor** – simultaneous editing, version control, conflict resolution
- **Notification System** – email/SMS/push/in-app, preferences, scheduling
- **Logging Framework** – log levels, filtering, output destinations, rotation
- **Search Engine** – crawling, indexing, ranking, relevance scoring

---

## Design Pattern Focused Questions
### Pattern Implementation
- **Media Player** – Strategy pattern for codecs, playlists
- **Coffee Machine** – Decorator pattern for add-ons
- **Database Connection Pool** – Singleton pattern
- **Payment Processing** – Factory pattern for multiple methods
- **Event Management** – Observer pattern for notifications
- **Remote Control** – Command pattern with macros and undo
- **Vending Machine** – State pattern with inventory and coin handling
- **Data Processor** – Template Method for pipelines

---

## Real-World System Questions
### Industry-Standard Systems
- **Ride-Sharing Service** – drivers, trips, real-time routing, pricing
- **Video Streaming Platform** – upload, streaming, recommendation, multi-device support
- **E-commerce Platform** – catalog, cart, orders, inventory, search, recommendations
- **Social Media Platform** – profiles, posts, interactions, moderation, privacy
- **Online Banking System** – accounts, transactions, compliance, loan management
- **Stock Trading Platform** – order matching, portfolio, real-time data, risk management
- **Learning Management System** – courses, assessments, grading, content types
- **Healthcare Management System** – patient records, appointments, billing, compliance

---

## Object-Oriented Design Questions
### SOLID Principles Focus
- **Single Responsibility Principle** – user management with separate concerns
- **Open/Closed Principle** – shape calculator extensibility
- **Liskov Substitution Principle** – bird hierarchy corrections
- **Interface Segregation Principle** – printer system with specific interfaces
- **Dependency Inversion Principle** – notification system with DI
- **Composition vs Inheritance** – vehicle system with components
- **Polymorphism in Action** – zoo simulation with behaviors
- **Abstraction and Encapsulation** – bank account system with secure encapsulation

---

## Data Structure Design Questions
### Custom Data Structures
- **LRU Cache** – O(1) get/put, eviction policies, thread safety
- **Trie (Prefix Tree)** – insert, search, auto-complete
- **Priority Queue** – heap, dynamic priority, comparator support
- **Graph** – BFS, DFS, weighted/directed/undirected edges
- **Bloom Filter** – fast lookups, hash functions, memory optimization
- **Skip List** – probabilistic balancing, search/insert/delete
- **B-Tree** – indexing, node splitting/merging, range queries
- **Consistent Hashing Ring** – scaling, virtual nodes, load balancing

---

## Concurrency & Threading Questions
### Multi-threaded Systems
- **Thread-Safe Singleton** – lazy/eager init, double-checked locking
- **Producer-Consumer Problem** – synchronization, bounded buffer
- **Reader-Writer Lock** – concurrency, fairness, starvation prevention
- **Thread Pool Implementation** – task submission, work stealing, graceful shutdown
- **Deadlock Detection/Prevention** – resource ordering, timeout handling
- **Message Passing System** – actor-based async communication
- **Concurrent HashMap** – fine-grained locking, resize operations
- **Barrier Synchronization** – dynamic thread counts, timeout/error handling

---

## Practice Approach
### How to Practice These Questions
**Phase 1: Basic Understanding (Questions 1–16)**
- Focus on OOP basics: inheritance, polymorphism, encapsulation
- Practice class design, simple business logic

**Phase 2: Design Patterns (Questions 17–32)**
- Learn common design patterns and their applications
- Refactor code for flexibility and maintainability

**Phase 3: Complex Systems (Questions 33–48)**
- Design for scalability, performance, edge cases, real-world constraints

**Phase 4: Advanced Topics (Questions 49–64)**
- Custom data structures, concurrency/threading
- Performance optimization, system-level concerns  
