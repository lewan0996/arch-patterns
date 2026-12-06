# Architecture choices

Architecture choices happen at several levels, from how the system is deployed to how each module handles use cases and models business behavior.

## System composition

| Level | Options |
| --- | --- |
| System composition | Modular monolith, microservices |
| Client-facing composition | Public monolith host, direct single-service API, browser or mobile backend for frontend (BFF), machine audience API |
| Routing from client-facing APIs | Direct service calls, shared gateway |
| Microservice layout | Flat single-module service, modular service |

```mermaid
---
config:
  htmlLabels: false
---
flowchart TB
    Client --> Host
    Client --> BFF

    subgraph Monolith["Modular monolith<br/>One deployment"]
        Host["Public API host"] --> ModuleA["Module A"] & ModuleB["Module B"]
    end

    subgraph Microservices["Microservices<br/>Independent deployments"]
        BFF["BFF"] --> Gateway["Shared gateway<br/>(optional)"]
        Gateway --> ServiceA["Microservice A"] & ServiceB["Microservice B"]
    end
```

A backend for frontend (BFF) serves a specific web or mobile app. The BFF can handle service routing itself. A machine audience API can use the same routing options for software clients.

## Inside a modular monolith

```mermaid
---
config:
  htmlLabels: false
---
flowchart TB
    Host["Public API host"] --> BApi & AApi

    subgraph ModuleB["Module B"]
        BApi["API<br/>Endpoint definition"] --> BApp["Application"]
        BApi -.-> BInfra["Infrastructure"]
        BInfra --> BApp & BDomain["Domain"]
        BApp --> BDomain & BContract["Contract"]
        BApi --> BContract
    end

    subgraph ModuleA["Module A"]
        AApi["API<br/>Endpoint definition"] --> AApp["Application"]
        AApi -.-> AInfra["Infrastructure"]
        AInfra --> AApp & ADomain["Domain"]
        AApp --> ADomain & AContract["Contract"]
        AApi --> AContract
    end

    BApp ==> AContract
```

Arrows point from the project that depends on another project to the project it references. Dotted arrows mark the API references used for dependency injection. The bold arrow highlights the reference from Module B’s Application to Module A’s Contract.

Module B queries Module A in process through A’s public query contract when it needs a current answer. For asynchronous work, A commits its change and the outgoing fact in one transaction. B receives the fact asynchronously and handles it in its own transaction. Each module accesses only its own data.

Each module chooses its application flow, domain model, and code organization.

## Inside a microservice

A microservice can be organized internally as a modular monolith or as a flat single-module service. In either case, it deploys as one service.

### Modular microservice

```mermaid
---
config:
  htmlLabels: false
---
flowchart TB
    Host["API host"] --> ModuleA & ModuleB
    ModuleA["Module A<br/>API (endpoint definition)<br/>Application · Domain<br/>Infrastructure · Contract"]
    ModuleB["Module B<br/>API (endpoint definition)<br/>Application · Domain<br/>Infrastructure · Contract"]
```

The API host composes named modules through their APIs. Each module has its own five projects under `Modules/<ModuleName>`.

### Flat single-module microservice

```mermaid
---
config:
  htmlLabels: false
---
flowchart TB
    API["API<br/>Host and endpoints"] --> Application["Application"]
    API -.-> Infrastructure["Infrastructure"]
    API --> Contract["Contract"]
    Infrastructure --> Application & Domain["Domain"]
    Application --> Domain & Contract
```

The API project owns startup and endpoints for the single module. All five projects sit directly under the service folder.

For calls between independently deployed services, see [Communication between microservices](service-communication.md).

## Choices by layer

| Level | Options |
| --- | --- |
| Code organization | Technical layers, business capability or use-case slices |
| Application layer | [Direct service calls](application-layer/direct-service-calls.md), [CQRS](application-layer/cqrs.md) |
| Domain layer | [Anemic model](domain-layer/anemic-model.md), [Rich domain model (DDD-style)](domain-layer/rich-domain-model.md) |
