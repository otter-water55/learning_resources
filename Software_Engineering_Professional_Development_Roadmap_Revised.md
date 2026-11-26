# Software Engineering Professional Development Roadmap

## System Design, Microservices, Databases and Domain Modelling

### Purpose

Build a comprehensive understanding of modern backend engineering, distributed systems, data architecture and domain-driven software design. Progress from foundational concepts to production-grade architectural decisions through practical examples, implementation exercises and applied case studies.

The curriculum is language-agnostic, with Python and SQL examples where appropriate. Financial systems are included as an applied example of complex business domains with demanding correctness, reliability and auditability requirements.

**Priority guide:** P1 — Core; P2 — Important; P3 — Extension.

# Part I — System Design

## 1. System design fundamentals

- 1.1 Functional and non-functional requirements
- 1.2 Capacity estimation and back-of-the-envelope calculations
- 1.3 Latency, throughput and bandwidth
- 1.4 Availability, reliability and durability
- 1.5 Horizontal versus vertical scaling
- 1.6 Stateless versus stateful applications
- 1.7 Performance bottlenecks
- 1.8 Single points of failure
- 1.9 SLA, SLO and SLI
- 1.10 Architectural trade-offs

## 2. Networking and communication

- 2.1 TCP/IP and UDP
- 2.2 DNS resolution
- 2.3 HTTP/1.1, HTTP/2 and HTTP/3
- 2.4 TLS and HTTPS
- 2.5 REST APIs
- 2.6 RPC and gRPC
- 2.7 Protocol Buffers
- 2.8 WebSockets and server-sent events
- 2.9 Connection pooling
- 2.10 Serialization and deserialization

## 3. Scalability and infrastructure

- 3.1 Load balancing algorithms
- 3.2 Layer 4 versus Layer 7 load balancing
- 3.3 Reverse proxies
- 3.4 API gateways
- 3.5 Auto-scaling
- 3.6 Database scaling
- 3.7 Distributed computing
- 3.8 Content delivery networks
- 3.9 Resource isolation
- 3.10 Backpressure and load shedding

## 4. Distributed systems fundamentals

- 4.1 CAP theorem
- 4.2 PACELC theorem
- 4.3 Strong versus eventual consistency
- 4.4 Consistency models
- 4.5 Replication
- 4.6 Partitioning and sharding
- 4.7 Consistent hashing
- 4.8 Leader election
- 4.9 Distributed consensus: Raft and Paxos
- 4.10 Distributed locking
- 4.11 Logical clocks and event ordering
- 4.12 Split-brain problems
- 4.13 Network partitions and partial failures

## 5. Caching

- 5.1 Client-side, application and distributed caching
- 5.2 Redis and Memcached
- 5.3 Cache-aside
- 5.4 Read-through caching
- 5.5 Write-through caching
- 5.6 Write-behind caching
- 5.7 Cache invalidation
- 5.8 TTL and eviction policies
- 5.9 Cache stampede
- 5.10 Cache consistency
- 5.11 Caching financial market data

## 6. Asynchronous processing

- 6.1 Synchronous versus asynchronous communication
- 6.2 Message queues
- 6.3 Publish-subscribe architecture
- 6.4 Message brokers
- 6.5 Task scheduling
- 6.6 Batch versus stream processing
- 6.7 Delivery guarantees
- 6.8 Message ordering
- 6.9 Consumer groups
- 6.10 Dead-letter queues
- 6.11 Job orchestration
- 6.12 Distributed worker pools

## 7. System reliability

- 7.1 Fault tolerance
- 7.2 Timeouts and deadlines
- 7.3 Retries and exponential backoff
- 7.4 Circuit breakers
- 7.5 Bulkhead pattern
- 7.6 Idempotency
- 7.7 Graceful degradation
- 7.8 Disaster recovery
- 7.9 RPO and RTO
- 7.10 High-availability architectures
- 7.11 Chaos engineering

## 8. Security and observability

- 8.1 Authentication versus authorization
- 8.2 OAuth 2.0, OpenID Connect and JWT
- 8.3 Role-based access control
- 8.4 Multi-tenant data isolation
- 8.5 Encryption at rest and in transit
- 8.6 Secrets management
- 8.7 Rate limiting
- 8.8 Structured logging
- 8.9 Metrics and monitoring
- 8.10 Distributed tracing
- 8.11 OpenTelemetry
- 8.12 Audit trails


---

# Part II — Microservices Architecture

## 9. Architectural styles

- 9.1 Monolithic architecture
- 9.2 Modular monolith
- 9.3 Service-oriented architecture (SOA)
- 9.4 Microservices architecture
- 9.5 Serverless architecture
- 9.6 Event-driven architecture
- 9.7 Hexagonal architecture
- 9.8 Clean architecture
- 9.9 When not to use microservices

## 10. Service decomposition

- 10.1 Single responsibility principle
- 10.2 Separation of concerns
- 10.3 Business capability decomposition
- 10.4 Domain-based decomposition
- 10.5 Bounded contexts
- 10.6 Coupling and cohesion
- 10.7 Database per service
- 10.8 Shared libraries versus shared services
- 10.9 Service granularity
- 10.10 Distributed monolith anti-pattern

## 11. Inter-service communication

- 11.1 REST-based communication
- 11.2 gRPC-based communication
- 11.3 Event-based communication
- 11.4 Synchronous versus asynchronous dependencies
- 11.5 Service discovery
- 11.6 Client-side versus server-side load balancing
- 11.7 API contracts
- 11.8 API versioning
- 11.9 Backward and forward compatibility
- 11.10 Service mesh

## 12. Distributed transactions

- 12.1 Local versus distributed transactions
- 12.2 Two-phase commit (2PC)
- 12.3 Saga pattern
- 12.4 Saga orchestration
- 12.5 Saga choreography
- 12.6 Compensating transactions
- 12.7 Transactional outbox pattern
- 12.8 Transactional inbox pattern
- 12.9 Change data capture (CDC)
- 12.10 Deduplication
- 12.11 Financial reconciliation

## 13. Event-driven microservices

- 13.1 Commands versus events versus queries
- 13.2 Domain events
- 13.3 Integration events
- 13.4 Event notification
- 13.5 Event-carried state transfer
- 13.6 Event sourcing
- 13.7 CQRS
- 13.8 Event replay
- 13.9 Event schema evolution
- 13.10 Kafka and RabbitMQ
- 13.11 AWS SQS, SNS and EventBridge
- 13.12 Handling out-of-order events

## 14. Microservices deployment

- 14.1 Docker and containerization
- 14.2 Container orchestration
- 14.3 Kubernetes fundamentals
- 14.4 AWS ECS and Fargate
- 14.5 AWS Lambda
- 14.6 Infrastructure as code
- 14.7 CI/CD pipelines
- 14.8 Blue-green deployments
- 14.9 Canary deployments
- 14.10 Rolling deployments
- 14.11 Configuration and feature flags
- 14.12 Zero-downtime database migrations

## 15. Microservices testing

- 15.1 Unit testing
- 15.2 Integration testing
- 15.3 Contract testing
- 15.4 Consumer-driven contracts
- 15.5 End-to-end testing
- 15.6 Service virtualization
- 15.7 Testcontainers
- 15.8 Performance and load testing
- 15.9 Failure injection testing
- 15.10 Testing distributed workflows


---

# Part III — Databases and Data Modelling

## 16. Database fundamentals

- 16.1 Relational database architecture
- 16.2 Tables, rows and columns
- 16.3 Primary and foreign keys
- 16.4 Natural versus surrogate keys
- 16.5 Constraints
- 16.6 Referential integrity
- 16.7 Entity-relationship diagrams
- 16.8 Cardinality and relationships
- 16.9 Logical versus physical data models
- 16.10 OLTP versus OLAP

## 17. Relational database design

- 17.1 First normal form (1NF)
- 17.2 Second normal form (2NF)
- 17.3 Third normal form (3NF)
- 17.4 Boyce-Codd normal form (BCNF)
- 17.5 Denormalization
- 17.6 One-to-one relationships
- 17.7 One-to-many relationships
- 17.8 Many-to-many relationships
- 17.9 Hierarchical data modelling
- 17.10 Polymorphic data modelling
- 17.11 Temporal data modelling
- 17.12 Soft deletes and historical records

## 18. SQL

- 18.1 SELECT, INSERT, UPDATE and DELETE
- 18.2 INNER, LEFT, RIGHT and FULL joins
- 18.3 Aggregations and GROUP BY
- 18.4 Subqueries and correlated subqueries
- 18.5 Common table expressions
- 18.6 Recursive CTEs
- 18.7 Window functions
- 18.8 Views and materialized views
- 18.9 Stored procedures and triggers
- 18.10 Advanced financial reporting queries

## 19. Indexing and query optimization

- 19.1 B-tree and B+ tree indexes
- 19.2 Hash indexes
- 19.3 Clustered versus secondary indexes
- 19.4 Composite indexes
- 19.5 Covering indexes
- 19.6 Index selectivity and cardinality
- 19.7 Query execution plans
- 19.8 Query optimizer fundamentals
- 19.9 Full table scans
- 19.10 N+1 query problem
- 19.11 Pagination strategies
- 19.12 Index maintenance and write overhead

## 20. Transactions and concurrency

- 20.1 ACID properties
- 20.2 Transaction lifecycle
- 20.3 Dirty reads
- 20.4 Non-repeatable reads
- 20.5 Phantom reads
- 20.6 Lost updates
- 20.7 Write skew
- 20.8 Transaction isolation levels
- 20.9 Optimistic locking
- 20.10 Pessimistic locking
- 20.11 Multi-version concurrency control (MVCC)
- 20.12 Deadlocks
- 20.13 Transaction logs and recovery

## 21. Database internals

- 21.1 Storage engines
- 21.2 MySQL InnoDB
- 21.3 Pages and buffer pools
- 21.4 Write-ahead logging
- 21.5 B-tree storage engines
- 21.6 LSM tree storage engines
- 21.7 Memtables and SSTables
- 21.8 Compaction
- 21.9 Row-oriented versus column-oriented storage
- 21.10 Bloom filters

## 22. Database scaling

- 22.1 Primary-replica replication
- 22.2 Multi-leader replication
- 22.3 Leaderless replication
- 22.4 Synchronous versus asynchronous replication
- 22.5 Replication lag
- 22.6 Horizontal partitioning
- 22.7 Vertical partitioning
- 22.8 Range-based sharding
- 22.9 Hash-based sharding
- 22.10 Hot partitions
- 22.11 Database failover
- 22.12 Backups and point-in-time recovery

## 23. NoSQL databases

- 23.1 Relational versus non-relational databases
- 23.2 Document databases
- 23.3 Key-value databases
- 23.4 Wide-column databases
- 23.5 Graph databases
- 23.6 Time-series databases
- 23.7 BASE properties
- 23.8 Polyglot persistence
- 23.9 Access-pattern-driven modelling
- 23.10 Choosing the appropriate database

## 24. MongoDB

- 24.1 Collections and documents
- 24.2 BSON
- 24.3 Embedded documents
- 24.4 Referenced documents
- 24.5 Schema design patterns
- 24.6 Aggregation pipelines
- 24.7 MongoDB indexes
- 24.8 Schema validation
- 24.9 Replica sets
- 24.10 Sharding
- 24.11 MongoDB transactions
- 24.12 Change streams

## 25. DynamoDB

- 25.1 Partition keys
- 25.2 Sort keys
- 25.3 Composite primary keys
- 25.4 Global secondary indexes
- 25.5 Local secondary indexes
- 25.6 Single-table design
- 25.7 Read and write capacity
- 25.8 Eventually and strongly consistent reads
- 25.9 Conditional writes
- 25.10 DynamoDB transactions
- 25.11 DynamoDB Streams
- 25.12 Partition optimization

## 26. Financial data storage

- 26.1 Decimal versus floating-point precision
- 26.2 Monetary data types
- 26.3 Currency representation
- 26.4 Time zones and financial dates
- 26.5 Effective dates versus transaction dates
- 26.6 Bitemporal data modelling
- 26.7 Immutable financial records
- 26.8 Trade versioning
- 26.9 Market data snapshots
- 26.10 Historical valuations
- 26.11 Data lineage
- 26.12 Financial data reconciliation


---

# Part IV — Domain Modelling and Software Architecture

## 27. Object-oriented design

- 27.1 Abstraction
- 27.2 Encapsulation
- 27.3 Inheritance
- 27.4 Polymorphism
- 27.5 Composition versus inheritance
- 27.6 Interfaces and abstract classes
- 27.7 Object relationships
- 27.8 Immutability
- 27.9 Object invariants
- 27.10 SOLID principles
- 27.11 DRY, KISS and YAGNI

## 28. Design patterns

- 28.1 Creational: Factory, Abstract Factory, Builder, Prototype, Singleton
- 28.2 Structural: Adapter, Bridge, Composite, Decorator, Facade, Proxy
- 28.3 Behavioural: Strategy, Observer, Command, State, Template Method, Chain of Responsibility
- 28.4 Enterprise: Repository, Unit of Work, Data Mapper, Service Layer, Specification
- 28.5 Architectural: Dependency Injection, Ports and Adapters, CQRS, Event Sourcing

## 29. Domain-driven design (DDD)

- 29.1 What is a domain?
- 29.2 Business domains and subdomains
- 29.3 Core, supporting and generic subdomains
- 29.4 Ubiquitous language
- 29.5 Strategic versus tactical DDD
- 29.6 Bounded contexts
- 29.7 Context mapping
- 29.8 Entities
- 29.9 Value objects
- 29.10 Aggregates
- 29.11 Aggregate roots
- 29.12 Domain services
- 29.13 Application services
- 29.14 Domain events
- 29.15 Repositories and factories
- 29.16 Anti-corruption layers
- 29.17 Rich versus anemic domain models

## 30. Clean and hexagonal architecture

- 30.1 Dependency inversion
- 30.2 Separation of business logic and infrastructure
- 30.3 Domain layer
- 30.4 Application layer
- 30.5 Infrastructure layer
- 30.6 Presentation layer
- 30.7 Ports and adapters
- 30.8 Dependency injection
- 30.9 Use cases
- 30.10 DTOs versus domain objects
- 30.11 Persistence independence
- 30.12 Framework independence

## 31. Financial domain fundamentals

- 31.1 Financial markets
- 31.2 Asset classes
- 31.3 Private equity
- 31.4 Private debt
- 31.5 Investment portfolios
- 31.6 Financial instruments
- 31.7 Foreign exchange
- 31.8 Interest rates
- 31.9 Derivatives
- 31.10 FX forwards
- 31.11 Interest rate swaps
- 31.12 Futures and options
- 31.13 Hedging
- 31.14 Market and counterparty risk
- 31.15 Mark-to-market valuations
- 31.16 Trade lifecycle

## 32. Financial object modelling

- 32.1 Modelling a Money value object
- 32.2 Modelling currencies and exchange rates
- 32.3 Modelling financial instruments
- 32.4 Modelling investments
- 32.5 Modelling loans and credit facilities
- 32.6 Modelling derivatives
- 32.7 Modelling trades and transactions
- 32.8 Modelling cash flows
- 32.9 Modelling portfolios
- 32.10 Modelling counterparties
- 32.11 Modelling financial exposures
- 32.12 Modelling market data
- 32.13 Modelling valuation strategies
- 32.14 Modelling risk calculations
- 32.15 Modelling financial lifecycle events

## 33. Financial domain-driven architecture

- 33.1 Portfolio management bounded context
- 33.2 Trade execution bounded context
- 33.3 Market data bounded context
- 33.4 Valuation bounded context
- 33.5 Risk management bounded context
- 33.6 Reporting bounded context
- 33.7 Financial business invariants
- 33.8 Financial domain events
- 33.9 Trade amendments and cancellations
- 33.10 Reproducible historical calculations
- 33.11 Financial auditability
- 33.12 Integrating quantitative calculation engines

---

# Part V — Practical System Design Case Studies

Apply the preceding concepts to realistic software architecture problems. For each exercise, document requirements, data models, interfaces, failure scenarios, design alternatives and trade-offs.

| Chapter | Design exercise | Priority |
|---|---|---|
| 34 | Design a URL shortening service | P3 |
| 35 | Design a distributed rate limiter | P2 |
| 36 | Design a distributed cache | P2 |
| 37 | Design a distributed job scheduler | P1 |
| 38 | Design an event-driven payment system | P1 |
| 39 | Design a financial transaction ledger | P1 |
| 40 | Design a market data ingestion platform | P1 |
| 41 | Design a trade management system | P1 |
| 42 | Design a portfolio management platform | P1 |
| 43 | Design a distributed valuation engine | P1 |
| 44 | Design a financial risk calculation engine | P1 |
| 45 | Design a financial reconciliation system | P1 |
| 46 | Design a multi-tenant financial SaaS platform | P1 |
| 47 | Design an integrated financial analytics platform | P1 |

## 47. Capstone — Integrated Financial Analytics Platform

Build a reference architecture for a multi-tenant platform that ingests financial data, manages portfolios and trades, and performs asynchronous valuation and risk calculations. The project is a hypothetical learning exercise.

- 47.1 Requirements gathering
- 47.2 Capacity estimation
- 47.3 High-level system architecture
- 47.4 Domain decomposition
- 47.5 Financial object modelling
- 47.6 Database schema design
- 47.7 REST and gRPC API contracts
- 47.8 Event-driven workflows
- 47.9 Python application services
- 47.10 Performance-critical calculation services
- 47.11 Distributed transaction management
- 47.12 Performance optimization
- 47.13 Failure handling
- 47.14 Security and multi-tenancy
- 47.15 AWS deployment
- 47.16 Testing and observability
- 47.17 Architectural trade-offs

### Illustrative architecture

```text
Clients and external systems
             |
API gateway and authentication
             |
Portfolio / Trade / Market data services
             |
       Event broker
             |
Valuation and risk calculation workers
             |
     Results and reporting
```

Each service owns its data. Select MySQL, MongoDB or DynamoDB according to consistency requirements, data shape and access patterns. Use Python for application services and select suitable computational approaches based on measured performance requirements. Apply security, monitoring, testing and auditability across the architecture.

---

# Recommended learning roadmap

| Phase | Focus | Chapters | Suggested effort |
|---|---|---|---:|
| 1 | Engineering foundations | 1–4, 16–20, 27 | 25% |
| 2 | Microservices | 6–7, 9–13 | 25% |
| 3 | Advanced database design | 22–26 | 15% |
| 4 | Domain modelling | 28–33 | 20% |
| 5 | Production engineering | 5, 8, 14–15, 21 | 5% |
| 6 | Applied system design | 34–47 | 10% |

Suggested effort allocations are flexible. Revisit foundational topics as needed and prioritize hands-on implementation over memorization.

## Chapter learning structure

1. Definition and first principles
2. Problem statement and motivation
3. Internal mechanisms
4. Architecture and visual explanation
5. Practical implementation
6. Python or SQL examples where applicable
7. Advantages, limitations and architectural trade-offs
8. Production failure scenarios
9. Real-world and financial applications
10. Knowledge checks and design review questions
11. Practical exercises
12. Revision notes and key takeaways

## Expected learning outcomes

- Design scalable, reliable and maintainable distributed systems.
- Evaluate service boundaries, communication patterns and consistency requirements.
- Select appropriate database technologies and optimize data access.
- Represent complex business rules using domain-driven design.
- Develop observable, secure and testable backend services.
- Explain architecture decisions and evaluate trade-offs against business requirements.
- Apply the concepts through a complete reference implementation.
