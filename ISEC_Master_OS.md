
# SOFTWARE ENGINEERING — SYLLABUS & LESSON FORMAT

**Target:** hireable, able to ship real software. Depth in a core spine, one specialty, one shipped product.

---

# PART 1 — LESSON FORMAT

**Core loop: attempt → understand → build → break → apply. Five sections. Nothing else.**

## 1. TASK
A concrete problem to attempt *before* any explanation. Small, runnable, with one hidden trap.
- Learner reports back: what they tried, what broke.

## 2. MECHANISM
What's actually happening — memory, stack, CPU, network — traced line by line on one concrete example. One analogy, one diagram.
- The trap from §1 is explained here.

## 3. BUILD
The minimal correct solution. Runnable, **WHY**-only comments. Learner types it and confirms the exact expected output before moving on.

## 4. BREAK
3–5 broken variants. Diagnose each: predict the failure, run, confirm, fix.
- One **silent** bug (wrong answer, no crash)
- One edge case
- One performance or resource bug
- One boundary

## 5. TRANSFER
A new problem in an unfamiliar context using the same idea. **No guide.** If you can't do it, the lesson isn't finished.
- One closed-book recall line: *"Explain X in one sentence without looking."*

## What each section trains

| Section | Trains |
|---|---|
| Task | Problem framing |
| Mechanism | Real understanding, not magic |
| Build | Execution, precision |
| Break | Debugging, prediction |
| Transfer | Application, retention |

## Rules
- Full mode = all 5. Never skip §1 or §4.
- If asked for the answer without attempting §1: give it, flag that the skill-building step was skipped.
- No motivational filler, no "why this matters" preamble, no Big Book, no separate misconceptions section (fold into Mechanism or Break).
- Topic is always mapped to a syllabus entry; if out of syllabus, teach it and say so.

## Modes

| Mode | Sections |
|---|---|
| Full (default) | 1–5 |
| Brief | 2, 5 |
| Drill | 4, 5 |
| Debug | 4 expanded to 8–10 bugs |
| Deep dive | 2 expanded + hard transfer |

**Invocation:** "Teach Day 51" · "Brief: Day 51" · "Drill: hash tables" · "Debug: Day 51" · "Deep dive: hashing"

**Day tags below are anchors to the original 365-day numbering.** The curriculum has been pruned to a core spine; tags let any lesson be requested by its original number.

---

# PART 2 — SYLLABUS

## Structure Overview

| Phase | Est. days | Focus |
|---|---|---|
| 1 — Foundations | ~45 | Programming, Git, algorithmic math, DS&A, OS/concurrency concepts |
| 2 — Design, Data & Web | ~55 | Design principles, patterns, web stack, databases, networking, testing, security |
| 3 — Cloud, Ops & Specialty | ~25 | One cloud provider, CI/CD, monitoring, one specialization |
| 4 — Capstone | ~60 | Ship one real full-stack product to production |

**Request rules for AI**
- Deliver any day, any order, any depth. No prerequisites enforced.
- Map topic requests to the nearest entry; if ambiguous, ask.
- Out-of-syllabus topics: teach anyway, note it's outside the list.

---

## PHASE 1 — FOUNDATIONS (~45 days)

### 1.1 Engineering Mindset & Python (Days 1–10)
1. What Software Engineering Really Is & Your First Program
2. Conditionals, Booleans & Making Decisions
3. Loops: `while`, `for` & Iteration Patterns
4. Functions, Scope & the Call Stack
5. Debugging, Exceptions & File I/O
6. Data Structures Intro: Lists, Tuples, Dicts, Sets
7. OOP: Classes & Objects
8. OOP Pillars: Inheritance, Polymorphism, Encapsulation
9. Memory Model: Stack vs Heap, References, Mutability
10. Type System, Type Hints, Virtual Environments & Build Tools

### 1.2 Systems Awareness — brief (Days 31–34)
31. von Neumann Architecture, CPU, Memory, Bus
32. Machine Code vs Assembly, Compilation Process
33. C Basics: Pointers & Manual Memory (read + explain, don't master)
34. Stack Frames, Calling Conventions, Buffer Overflows (conceptual)

### 1.3 Algorithmic Math — brief (Days 11–13, 18–20, 30)
11. Logic: Propositions & Connectives
12. Predicates, Quantifiers, Sets
13. Relations & Functions
18. Binary & Hex
19. Floating Point & Bitwise Operations
20. Graph Theory Basics: Vertices, Edges, Paths, Trees
30. Probability: Axioms, Conditional, Bayes

### 1.4 Git & Tooling (Days 35–39)
35. Git Fundamentals: init, add, commit, branches
36. Git Workflows: remotes, pull, push, conflict resolution
37. Build Automation & the Command Line
38. Code Style, Linting, Documentation (README)
39. Unit Testing with pytest & Test-Driven Development

### 1.5 Data Structures & Algorithms (Days 46–52, 56–64, 66, 68–69)
46. ADTs, Arrays & Linked Lists
47. Stacks, Queues, Deques
48. Trees: BST, Traversals
49. Balanced Trees: AVL, Rotations
50. Heaps & Priority Queues
51. Hash Tables: Collision Resolution, Dynamic Resizing
52. Graphs: Adjacency List/Matrix, BFS, DFS
56. Big-O, Theta, Omega, Amortized Analysis
57. Simple Sorts: Bubble, Selection, Insertion
58. Merge Sort & Recurrence Relations
59. Quick Sort: Pivot Strategies, Worst-Case
60. Heap Sort & Stability
61. Linear-Time Sorts: Counting, Radix, Bucket (brief)
62. Binary Search & Its Variants
63. Divide-and-Conquer, Master Theorem
64. Dynamic Programming: Fibonacci, Coin Change
66. Dijkstra, Bellman-Ford
68. MST: Kruskal, Prim
69. DP: Knapsack, LCS

### 1.6 OS & Concurrency Concepts (Days 71–77, 83)
71. OS Structures, System Calls, Boot Process
72. Processes: PCB, `fork()`, `exec()`
73. Threads, pthreads
74. CPU Scheduling: FCFS, SJF, RR, MLFQ
75. Synchronization: Race Conditions, Mutex
76. Semaphores, Condition Variables
77. Deadlock: Conditions, Prevention, Banker's Algorithm
83. Inter-Process Communication: Pipes, Sockets

---

## PHASE 2 — DESIGN, DATA & WEB (~55 days)

### 2.1 Requirements & Design Principles (Days 86, 89)
86. Requirements: User Stories, Use Cases
89. SOLID & Separation of Concerns

### 2.2 Architecture & Patterns (Days 91–92, 94, 96–99)
91. Architectural Patterns: Layered, Client-Server, Pipes-and-Filters
92. Microservices, Event-Driven, MVC, Hexagonal
94. API Design: REST, gRPC, OpenAPI/Swagger
96. Creational Patterns: Singleton, Factory, Builder
97. Structural Patterns: Adapter, Decorator, Facade
98. Behavioral Patterns: Observer, Strategy, Command
99. Interface Specification & Design by Contract

### 2.3 Web Stack (Days 109–114, 211–215)
109. HTML/CSS Essentials for Engineers
110. JavaScript for Interactive Prototypes
111. A/B Testing & Usability Analytics (brief)
112. UI Development: React Component Model
113. State Management & Offline Storage
114. Full-Stack Mini-Project: Build a Usable Interface
211. Web & Mobile App Engineering: HTML5/CSS3
212. JavaScript Deep Dive: Closures, Async/Await
213. React & State Management
214. Node.js/Express or Django REST
215. GraphQL vs REST, API Versioning

### 2.4 Databases (Days 116–122, 124, 130)
116. Relational Model & Relational Algebra
117. SQL: Joins, Aggregations, Subqueries
118. Advanced SQL: Window Functions, CTEs, ACID
119. ER Diagrams, Normalization to BCNF
120. Indexing: B+ Trees, Hash Indexes, EXPLAIN
121. Concurrency Control, Isolation Levels
122. NoSQL: Document (MongoDB) or Key-Value (Redis) — pick one
124. ORMs (SQLAlchemy / Prisma / equivalent)
130. Full-Stack Data Integration Project

### 2.5 Networking Core (Days 131–137, 139–140, 142)
131. OSI & TCP/IP
132. Ethernet, MAC, ARP, Switches (brief)
133. IP Addressing, Subnetting, CIDR (basics only)
135. TCP: Handshake, Flow & Congestion Control
136. Application Layer: HTTP, DNS, SMTP
137. TLS, Certificates, PKI
139. Socket Programming: TCP/UDP Echo Server
140. Building a Simple HTTP Server
142. WebSockets, HTTP/2, QUIC

### 2.6 Testing (Days 146–148, 150–151, 155)
146. V&V Fundamentals, Test Levels
147. Black-Box: Equivalence Partitioning, Boundary Value
148. White-Box: Statement, Branch, Path Coverage
150. Integration Testing Strategies
151. System & Acceptance Testing
155. Regression Testing & Test Maintenance

### 2.7 Security (Days 157, 236–238)
157. Security Testing (OWASP ZAP)
236. Cryptography: AES, RSA, Hashing
237. Penetration Testing & OWASP Top 10
238. Threat Modeling (STRIDE)

---

## PHASE 3 — CLOUD, OPS & SPECIALTY (~25 days)

### 3.1 DevOps & SRE Basics (Days 171–173)
171. DevOps Practices, Continuous Delivery
172. SRE: SLI, SLO, Error Budgets (concepts)
173. Incident Management & Postmortems

### 3.2 Cloud — one provider, deeply (Days 216–220, 223–225, 227)
216. Cloud Platforms: pick AWS, Azure, or GCP — learn it deeply
217. Infrastructure as Code: Terraform
218. Kubernetes Deep Dive
219. Load Balancing, API Gateways
220. Serverless: Lambda / equivalent
223. Monitoring: Prometheus, Grafana, structured logs
224. Cloud Security: IAM, Network Policies
225. Cost Optimization & FinOps (basics)
227. High Availability & Disaster Recovery (basics)

### 3.3 Career (Days 209, 353)
209. Resume, Portfolio, Interviewing
353. Negotiation & Lifelong Learning

### 3.4 Specialization — pick exactly one (from the cut list)
Candidates: ML (231–235), NLP (249–250), Cybersecurity (236–238 deep),
Graphics (239–241), Robotics (242–243), Blockchain (244–246), Quantum (247–248),
Game Dev (251–252), HPC/GPU (256–257), Language Engineering (258–259).
Depth in one beats shallow in ten.

---

## PHASE 4 — CAPSTONE (~60 days)

One real product, requirements → production. Condensed from original Days 271–330.

| Milestone | Days | Deliverable |
|---|---|---|
| Kickoff | 271–274 | Problem statement, stakeholders, user stories |
| Design | 277–280, 284 | Architecture diagram, OpenAPI spec, DB schema, test strategy |
| Threat model | 290 | STRIDE pass on the design |
| Sprint 1 | 293–295 | Core feature + unit tests + CI/CD |
| Sprint 2 | 296–298 | Second feature + API/data integration + security hardening |
| Sprint 3 | 299–300 | Third feature + mid-project review |
| Sprint 4 | 301–303 | Fourth feature + performance tuning |
| Sprint 5 | 304–305 | Fifth feature + code review & refactor |
| Integration | 306–308 | Full integration, regression, load test |
| Validation | 309–312 | Usability, security, acceptance, accessibility |
| Deploy | 314–315 | Production deploy + monitoring & logging |
| Launch | 322–323 | Go-live + post-launch monitoring |
| Close-out | 324, 328, 330 | Technical report, portfolio, retrospective |

**Rules:** ship something users can touch; tests before features; no feature without a passing CI run; deploy early and often.

---

## COMPRESS — one brief lesson each, know-it-exists level

| Topic | Original days |
|---|---|
| Digital logic, flip-flops, ALU | 41–42 |
| ISA, RISC vs CISC | 43 |
| Assembly programming, CPU datapath | 44–45 |
| Mathematical induction, proof techniques | 14–15 |
| Combinatorics, pigeonhole | 16 |
| Boolean algebra, K-maps | 17 |
| Matrices, Gaussian elimination | 22–23 |
| Determinants, eigenvalues | 24 |
| Limits, derivatives, integrals, series | 25–28 |
| Differential equations | 29 |
| Union-Find, tries, segment trees, Fenwick | 53–54 |
| Skip lists, Bloom filters | 55 |
| Topological sort, DAGs | 65 |
| Floyd-Warshall, Johnson's | 67 |
| KMP, greedy | 70 |
| Virtualization, containers deep | 82 |
| Signals, timers, shell implementation | 84 |
| OS security, capabilities | 85 |
| Traceability matrices | 88 |
| PlantUML, UML deep | 90 |
| Component & connector models, 4+1 views | 93 |
| ATAM, design reviews | 95 |
| Model-driven engineering | 100 |
| Product lines, feature modeling | 101 |
| Task analysis, cognitive walkthrough | 103 |
| Figma prototyping | 104 |
| Usability evaluation | 105 |
| WCAG / accessibility | 106 |
| Interaction patterns, IA | 107–108 |
| NoSQL: column-family, graph | 123 |
| Warehousing, OLAP | 125 |
| ETL, Airflow | 126 |
| Hadoop, Spark, MapReduce | 127 |
| Kafka, Flink | 128 |
| GDPR / data governance | 129 |
| Routing: RIP, OSPF, BGP | 134 |
| Firewalls, IDS/IPS, DDoS | 138 |
| Multiplexed I/O: select, epoll | 141 |
| Message queues, gRPC | 143 |
| Wireshark troubleshooting | 144 |
| Retries, circuit breakers | 145 |
| MC/DC coverage | 149 |
| Selenium, SonarQube | 152–153 |
| Symbolic execution, Spin | 154 |
| JMeter, k6 | 156 |
| Reliability engineering | 158 |
| Temporal logic, model checking | 159 |
| Test data management, CI testing | 160 |
| WBS, Gantt, COCOMO, planning poker | 161–162 |
| Agile at scale (SAFe, LeSS) | 163 |
| Risk, config, change management | 164–166 |
| Metrics, ISO 25010, technical debt | 167–168 |
| Team dynamics, supplier management | 169–170 |
| CMMI, ISO 15504, Lean SE | 174–175 |
| Formal methods landscape, Z, Alloy, SPIN | 176–180 |
| Real-time scheduling, RTOS, embedded | 181–195 |
| Software economics, pricing, TCO | 196–200 |
| IP, licensing, ethics, case studies | 201–206 |
| Technical writing, presentations | 207–208 |
| Negotiation | 210 |
| Data lakes, object storage | 222 |
| Chaos engineering | 226 |
| Hybrid cloud, edge | 228 |
| Formatting/capstone prep days | 229–230 |
| Language engineering, metaprogramming | 258–259 |
| Consolidation, Feynman, review days | 331–332, 359–361 |
| Shell mastery, Vim, Linux internals, eBPF | 340–342 |
| DB administration, replication | 343 |
| Multi-cloud, cost architecture | 344 |
| SOC2, ISO 27001 | 345 |
| i18n / l10n | 346 |
| Docs-as-code, Mermaid, LaTeX | 347 |
| Open source contribution | 348 |
| Profiling, perf, flame graphs | 349 |
| Incident forensics, threat hunting | 350 |
| Advanced BGP, anycast, CDNs | 351 |
| GraphQL advanced, gRPC streaming | 352 |
| Paper deep dives (MapReduce, Transformer) | 354–355 |
| Ethics debate, AI alignment | 356 |
| Future of SE, LLMs | 357 |
| Personal project, final challenges | 358, 362–365 |

---

## CUT — not part of the core path

- Deep formal methods and specification languages (Z, B, Event-B, JML, Coq, TLA+)
- Proof-writing and combinatorics depth
- Calculus depth (eigenvalues, Taylor, ODEs)
- Building a CPU: MIPS assembly, single-cycle datapath, ISAs
- Kernel-depth OS: page replacement algorithms, inodes, disk scheduling
- Big-org process: SAFe, CMMI, outsourcing, supplier management
- Economics / entrepreneurship as engineering topics
- Niche verticals as obligations: graphics, robotics, blockchain, quantum, bioinformatics, GPU/HPC
- Traceability matrices, formal requirements management tools
- Safety-critical standards (DO-178C, ISO 26262, IEC 61508) unless you enter that field
- Multi-provider cloud breadth — one provider, deeply

---

## THE MUST-BE-ABLE-TO-DO CHECKLIST

- Read a stack trace and fix the bug
- Write tests before trusting code
- Design a normalized schema and write the SQL
- Build and deploy a full-stack app to production
- Debug a race condition, an N+1 query, and a bad index
- Read an OWASP Top 10 report and fix each item
- Use Git in a real workflow with branches and PRs
- Explain the big-O of what you wrote without being asked
- Write a clear README and a one-page design doc

**This list, not the day count, is the target.**

---

## Topic Index

| Subject | Days |
|---|---|
| Python & programming basics | 1–10 |
| Systems awareness | 31–34 |
| Algorithmic math | 11–13, 18–20, 30 |
| Git & tooling | 35–39 |
| Data structures | 46–55 |
| Algorithms & analysis | 56–70 |
| OS & concurrency concepts | 71–77, 83 |
| Requirements & design principles | 86, 89 |
| Architecture & patterns | 91–100 |
| Web / frontend / JavaScript | 109–114, 211–215 |
| Databases | 116–130 |
| Networking | 131–145 |
| Testing & QA | 146–160 |
| Security | 157, 236–238 |
| DevOps & SRE | 171–173 |
| Cloud | 216–230 |
| Career | 209, 353 |
| Specialization (pick one) | 231–260 |
| Capstone | 271–330