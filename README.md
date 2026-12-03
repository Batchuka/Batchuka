# Matheus Corteletti Delfino

**Senior Software Engineer · Backend, Platform, and Industrial Systems**

I build software where distributed systems, automation, and real-world operations meet. My professional work centers on backend and platform engineering with Java, Spring Boot, Python, AWS, APIs, and event-driven architectures. In parallel, I study Control and Automation Engineering and develop open-source research around dynamic simulation, industrial protocols, and supervisory control.

**[Portfolio (English)](https://batchuka.github.io/en/)** · [LinkedIn](https://www.linkedin.com/in/matheus-corteletti/) · [Green Cinnamon Labs](https://github.com/Green-Cinnamon-Labs)

## What I work on

- **Backend and platform systems** - API-first services, microservices, relational data modeling, asynchronous workflows, and production reliability.
- **Automation and cloud** - Python automation, AWS Lambda, ECS/Fargate, SQS, EventBridge, Docker, and CI/CD.
- **Industrial computing** - process simulation, OPC-UA, control systems, Kubernetes operators, and human-machine interfaces.
- **Technical leadership** - architecture, code review, incident response, and helping engineering teams turn operational problems into maintainable software.

## Research lines

My research lives in [Green Cinnamon Labs](https://github.com/Green-Cinnamon-Labs), an open-source lab I maintain, organized in research lines. Three of them share one simulated plant: the Tennessee Eastman process, rewritten in Rust ([`spec-tennessee-eastman`](https://github.com/Batchuka/spec-tennessee-eastman) records how it was built).

### Gajeiro · Industrial supervision with Kubernetes
My Control and Automation Engineering thesis (approved with honors): declarative supervision of the Tennessee Eastman process, judging the plant against a cost function and loop quality over OPC UA. A paper based on it was submitted to IEEE ICIT 2027.
- [`plant-supervisor`](https://github.com/Green-Cinnamon-Labs/plant-supervisor): Kubernetes controller (Go) that evaluates the plant against a policy declared as resources and writes the verdict to its status, never to the plant.
- [`gajeiro-research`](https://github.com/Batchuka/gajeiro-research): the thesis research and the papers derived from it.

### Monjolo · Dynamic systems simulation
- [`monjolo`](https://github.com/Green-Cinnamon-Labs/monjolo): deterministic Rust runtime for continuous process simulation, with composable models, RK4 integration and an OPC UA adapter.
- [`tep-plant`](https://github.com/Green-Cinnamon-Labs/tep-plant): the Tennessee Eastman plant built on it.
- [`tep-optimizer`](https://github.com/Green-Cinnamon-Labs/tep-optimizer): steady-state economic optimizer (Ricker, 1995) that calls the plant model as an HTTP function.

### Hefesto · Supervisory applications
- [`tep-ihm`](https://github.com/Green-Cinnamon-Labs/tep-ihm): web HMI following ISA-101, with the live process diagram, the supervisor's verdict and recorded sessions.
- [`tep-historian`](https://github.com/Green-Cinnamon-Labs/tep-historian): collects every OPC UA signal and serves window statistics and per-loop performance over HTTP.

### Mnemósine and Pítia · AI engineering and quantum computing
- [`lab-latent-memory`](https://github.com/Green-Cinnamon-Labs/lab-latent-memory): experiments on persistent latent memory for language models.
- [`spec-pitia`](https://github.com/Green-Cinnamon-Labs/spec-pitia): a reproducible, question-driven notebook on translating real problems into quantum circuits.

## Backend and platform

- [`demo-event-driven`](https://github.com/Batchuka/demo-event-driven): an orchestrator and three microservices (finance, customs clearance, logistics) that react to each other's events, in Spring Boot with Docker Compose.
- [`spec-hermes`](https://github.com/Batchuka/spec-hermes) *(in progress)*: an equipment financing process on AWS event buses (EventBridge, SQS, Lambda, Spring Boot), one service per business domain, driven by use cases and ADRs.
- [`PyTRobot`](https://github.com/Batchuka/rpa-stateMachine-framework): Python RPA framework built on a transactional state machine, with its own CLI. Born at WM Trading.

## Core technologies

`Java` · `Python` · `Go` · `Rust` · `TypeScript` · `SQL`  
`Spring Boot` · `AWS` · `Kubernetes` · `Docker` · `gRPC` · `OPC-UA` · `GitHub Actions`

