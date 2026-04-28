# E-Commerce Microservices

> Microservices-based e-commerce backend with **product catalog**, **cart**, **checkout**, and **payment integration**. **Kafka** event streaming and **Docker** deploys.

![Build](https://img.shields.io/badge/build-passing-brightgreen) ![License](https://img.shields.io/badge/license-MIT-blue) ![Spring Boot](https://img.shields.io/badge/spring--boot-3.2-green) ![Kafka](https://img.shields.io/badge/kafka-3.x-black) ![Docker](https://img.shields.io/badge/docker-compose-blue)

## Architecture

```mermaid
flowchart TB
    subgraph Client
        UI[Web / Mobile Client]
    end

    subgraph Edge
        GW[API Gateway<br/>Spring Cloud Gateway]
        SD[Service Discovery<br/>Eureka]
    end

    subgraph Services
        PS[product-service]
        CS[cart-service]
        OS[order-service]
        PMS[payment-service]
    end

    subgraph Data
        PDB[(Postgres<br/>products)]
        ODB[(Postgres<br/>orders)]
        RDS[(Redis<br/>cart cache)]
    end

    subgraph Bus
        K{{Kafka}}
    end

    UI --> GW
    GW --> PS
    GW --> CS
    GW --> OS
    GW --> PMS

    PS --> PDB
    CS --> RDS
    OS --> ODB

    GW -.registers.-> SD
    PS -.-> SD
    CS -.-> SD
    OS -.-> SD
    PMS -.-> SD

    OS -- order.created --> K
    K -- order.created --> PMS
    PMS -- payment.completed --> K
    K -- payment.completed --> OS
    OS -- order.confirmed --> K
    K -- order.confirmed --> PS
```

## Event Choreography (Saga)

```mermaid
sequenceDiagram
    participant U as User
    participant OS as order-service
    participant K as Kafka
    participant PMS as payment-service
    participant PS as product-service

    U->>OS: POST /api/orders
    OS->>OS: persist order (PENDING)
    OS->>K: order.created
    K->>PMS: order.created
    PMS->>PMS: charge payment
    PMS->>K: payment.completed
    K->>OS: payment.completed
    OS->>OS: order = CONFIRMED
    OS->>K: order.confirmed
    K->>PS: order.confirmed
    PS->>PS: decrement stock
    OS-->>U: order confirmation
```

## Tech Stack

- **Language:** Java 17
- **Framework:** Spring Boot 3, Spring Cloud Gateway, Spring Cloud Netflix Eureka
- **Messaging:** Apache Kafka (event-driven choreography saga)
- **Persistence:** PostgreSQL (per service), Redis (cart cache)
- **Containers:** Docker, docker-compose, Kubernetes manifests in `k8s/`

## Services

| Service           | Port  | Responsibility                              |
|-------------------|-------|---------------------------------------------|
| `gateway`         | 8080  | Entry point, routing, auth                  |
| `discovery`       | 8761  | Eureka service registry                     |
| `product-service` | 8081  | Catalog, stock, search                      |
| `cart-service`    | 8082  | Session cart in Redis                       |
| `order-service`   | 8083  | Order saga orchestrator                     |
| `payment-service` | 8084  | Payment provider integration (mock Stripe)  |

## Local Run

```bash
cd docker
docker-compose up -d
```

This brings up Postgres, Redis, Kafka + Zookeeper, Eureka, and all services.

## Endpoints (via Gateway @ 8080)

| Method | Path                  | Service           |
|--------|-----------------------|-------------------|
| GET    | `/api/products`       | product-service   |
| POST   | `/api/cart/items`     | cart-service      |
| POST   | `/api/orders`         | order-service     |
| POST   | `/api/payments`       | payment-service   |

## Deployment notes

This project is **not deployed live** — a 6-service Kafka-backed system isn't useful as a public demo (recruiters can't see anything by hitting `/api/products`). The architecture diagrams above and the `docker-compose.yml` are the real deliverable: they show the design decisions and event flow.

To run it: clone, `docker-compose up`, send requests with the included Postman collection in `docs/`.

## License

MIT
