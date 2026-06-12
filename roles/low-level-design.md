# Low Level Design (LLD) Interview Guide

[← Roles](./README.md) · [← README](../README.md)

> OOP, design patterns, SOLID principles, UML, and machine coding for LLD rounds.

---

## What is LLD?

Low Level Design interviews test your ability to **design class structures, APIs, and interactions** for a well-scoped problem — parking lot, elevator, chess, vending machine, etc.

**Typical format:** 45–60 min · define classes · apply patterns · write pseudo-code or actual code · discuss extensibility

---

## Core concepts (30 questions)

| # | Question |
|---|----------|
| 1 | Explain all SOLID principles with examples |
| 2 | Composition vs inheritance — when to prefer each |
| 3 | Abstract class vs interface |
| 4 | Encapsulation in practice |
| 5 | Polymorphism — compile time vs runtime |
| 6 | Dependency injection — constructor vs setter |
| 7 | Inversion of control |
| 8 | Factory pattern — simple vs abstract factory |
| 9 | Singleton — thread-safe implementations |
| 10 | Builder pattern — when to use |
| 11 | Prototype pattern |
| 12 | Adapter pattern |
| 13 | Decorator pattern |
| 14 | Facade pattern |
| 15 | Proxy pattern |
| 16 | Observer pattern |
| 17 | Strategy pattern |
| 18 | Command pattern |
| 19 | State pattern |
| 20 | Template method pattern |
| 21 | Iterator pattern |
| 22 | Chain of responsibility |
| 23 | MVC vs MVP vs MVVM |
| 24 | Repository pattern |
| 25 | Unit of Work pattern |
| 26 | DTO vs Entity vs Domain model |
| 27 | Enum vs Strategy for type behavior |
| 28 | Error handling in class design |
| 29 | Extensibility without modification (OCP) |
| 30 | UML class diagram notation |

---

## Machine coding problems (40 classics)

| # | Problem | Key patterns |
|---|---------|--------------|
| 1 | Parking Lot | Strategy, Factory, Singleton |
| 2 | Elevator System | State, Observer, Scheduler |
| 3 | Library Management | Factory, Repository |
| 4 | ATM Machine | State, Chain of Responsibility |
| 5 | Vending Machine | State, Strategy |
| 6 | Chess Game | Command, Strategy, Composite |
| 7 | Tic-Tac-Toe | Strategy, Observer |
| 8 | Snake and Ladder | Strategy |
| 9 | Splitwise | Observer, Strategy |
| 10 | LRU Cache | HashMap + Doubly Linked List |
| 11 | Rate Limiter | Token Bucket, Sliding Window |
| 12 | Logger (multiple appenders) | Chain of Responsibility, Singleton |
| 13 | Task Scheduler | Priority Queue, Strategy |
| 14 | Hotel Booking System | Factory, Observer |
| 15 | Restaurant Management | State, Observer, Factory |
| 16 | Online Shopping Cart | Builder, Strategy, Observer |
| 17 | Movie Ticket Booking | Singleton, Factory, Strategy |
| 18 | Car Rental System | Factory, Strategy, State |
| 19 | Stack Overflow (mini) | Repository, Observer, Strategy |
| 20 | Pub-Sub System | Observer, Singleton |
| 21 | Key-Value Store | Command, Memento |
| 22 | Traffic Light Controller | State |
| 23 | Meeting Scheduler | Strategy, Factory |
| 24 | File System (ls, mkdir, cd) | Composite, Iterator |
| 25 | Cache with TTL | Strategy, Decorator |
| 26 | Notification System | Observer, Factory, Strategy |
| 27 | Payment Gateway | Strategy, Factory, Adapter |
| 28 | Social Media Feed | Observer, Strategy |
| 29 | Ride Sharing (matching) | Strategy, Observer |
| 30 | Inventory Management | Factory, Observer, Strategy |
| 31 | Coffee Machine | Factory, Decorator |
| 32 | Deck of Cards / Blackjack | Factory, Strategy |
| 33 | Connect Four | Strategy, Observer |
| 34 | Bowling Alley Scoring | Strategy, State |
| 35 | Digital Wallet | Command, Observer, Strategy |
| 36 | Multi-level Cache | Decorator, Strategy |
| 37 | Thread Pool | Factory, Command |
| 38 | Event Bus | Observer, Singleton |
| 39 | Config Manager | Singleton, Observer, Memento |
| 40 | In-Memory Database | Command, Iterator, Factory |

---

## LLD interview framework

```
1. CLARIFY (5 min)
   - Functional requirements
   - Non-functional: concurrency? persistence? scale?
   - Out of scope

2. ENTITIES (10 min)
   - Nouns → classes
   - Relationships: has-a, is-a

3. CLASS DESIGN (20 min)
   - Attributes and methods per class
   - Apply design patterns
   - Draw UML class diagram

4. CODE (15 min)
   - Core methods in pseudo-code or language of choice
   - Handle edge cases

5. EXTENSIBILITY (5 min)
   - How to add new vehicle type / payment method / pricing rule
   - SOLID check
```

---

## LeetCode design problems

| # | Problem | Link |
|---|---------|------|
| 1 | LRU Cache | [LC 146](https://leetcode.com/problems/lru-cache/) |
| 2 | LFU Cache | [LC 460](https://leetcode.com/problems/lfu-cache/) |
| 3 | Design Twitter | [LC 355](https://leetcode.com/problems/design-twitter/) |
| 4 | Design Hit Counter | [LC 362](https://leetcode.com/problems/design-hit-counter/) |
| 5 | Logger Rate Limiter | [LC 359](https://leetcode.com/problems/logger-rate-limiter/) |
| 6 | Design Underground System | [LC 1396](https://leetcode.com/problems/design-underground-system/) |
| 7 | Design Search Autocomplete | [LC 642](https://leetcode.com/problems/design-search-autocomplete-system/) |
| 8 | Design File System | [LC 1166](https://leetcode.com/problems/design-file-system/) |
| 9 | Design Browser History | [LC 1472](https://leetcode.com/problems/design-browser-history/) |
| 10 | Insert Delete GetRandom O(1) | [LC 380](https://leetcode.com/problems/insert-delete-getrandom-o1/) |
| 11 | Time Based Key-Value Store | [LC 981](https://leetcode.com/problems/time-based-key-value-store/) |
| 12 | Max Frequency Stack | [LC 895](https://leetcode.com/problems/maximum-frequency-stack/) |
| 13 | All O`one Data Structure | [LC 432](https://leetcode.com/problems/all-oone-data-structure/) |
| 14 | My Calendar I/II/III | [LC 729](https://leetcode.com/problems/my-calendar-i/) |
| 15 | Snapshot Array | [LC 1146](https://leetcode.com/problems/snapshot-array/) |

→ Full list: [Master List Phase 5](../coding/MASTER-LIST.md)

---

## Best resources

| Resource | Stars | Link |
|----------|-------|------|
| **ashishps1 LLD** | 24K+ | [awesome-low-level-design](https://github.com/ashishps1/awesome-low-level-design) |
| Head First Design Patterns | — | Book |
| Refactoring Guru | — | [refactoring.guru/design-patterns](https://refactoring.guru/design-patterns) |
| Grokking the LLD Interview | — | [Educative course](https://www.educative.io/courses/grokking-the-low-level-design-interview-using-ood-principles) |
| System Design (HLD) | — | [system-design/](../system-design/README.md) |
