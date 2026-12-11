# Food Delivery — Microservices Project

This is simple practice to review how to use RabbitMQ with NestJS. A food delivery platform built as a set of independent **NestJS microservices** that communicate asynchronously through **RabbitMQ** and persist data in **PostgreSQL (Neon)** using **Drizzle ORM**.

## Architecture Overview

```
                 HTTP (REST)              RabbitMQ                    RabbitMQ
Client ──────────────────────► order-service ──► kitchen-service ──► rider-service
                        POST /orders    "order_created"     "order_ready"
                               │                  │                   │
                          orders table       tickets table      dispatches table
                        (own Neon DB)      (own Neon DB)      (own Neon DB)
```

The order flow:

1. **order-service** receives an order via `POST /orders`, saves it to its own `orders` table with status `pending`, and emits an `order_created` event to the `kitchen_queue`.
2. **kitchen-service** consumes `order_created`, creates a kitchen ticket (status `received`) in its `tickets` table, simulates cooking (a 2-second delay), then emits `order_ready` to the `rider_queue`.
3. **rider-service** consumes `order_ready`, assigns a rider, and records the delivery in its `dispatches` table (status `dispatched`).

Each service owns its own database and table — there is no shared database between services.

## Repository Structure

This repo is the umbrella project. Each service lives in its own **git submodule** (and its own GitHub repository):

| Submodule | Repository | Role |
|---|---|---|
| [`order-service`](./order-service) | [Food-delivery_orders-service](https://github.com/ARJ99/Food-delivery_orders-service.git) | Public REST API — creates orders, publishes `order_created` |
| [`kitchen-service`](./kitchen-service) | [Food-delivery_kitchen-service](https://github.com/ARJ99/Food-delivery_kitchen-service.git) | Kitchen worker — consumes `order_created`, prepares tickets, publishes `order_ready` |
| [`rider-service`](./rider-service) | [Food-delivery_rider-service](https://github.com/ARJ99/Food-delivery_rider-service.git) | Delivery worker — consumes `order_ready`, dispatches a rider |

## Tech Stack

- **Framework:** NestJS (TypeScript, ESM)
- **Communication:** RabbitMQ via `@nestjs/microservices` (`Transport.RMQ`, event patterns)
- **Database:** PostgreSQL (Neon serverless) via Drizzle ORM + `drizzle-kit` migrations
- **Package manager:** pnpm
- **Testing:** Jest (unit + e2e)
- **Linting:** oxlint
- **Infrastructure:** Docker Compose for the RabbitMQ broker

## Getting Started

### Prerequisites

- Node.js (v20+)
- pnpm
- Docker (for RabbitMQ)
- A Neon (or any PostgreSQL) database per service

### 1. Clone with submodules

```bash
git clone --recurse-submodules https://github.com/ARJ99/food-delivery.git
cd food-delivery

# If you already cloned without submodules:
git submodule update --init --recursive
```

### 2. Start RabbitMQ

```bash
docker compose up -d
```

This starts RabbitMQ 4.3.8 with the management plugin:

- AMQP broker: `amqp://localhost:5672` (user/pass: `guest` / `guest`)
- Management UI: http://localhost:15672

### 3. Configure each service

Each service loads its environment from a `.env` file (via `dotenv`). Create a `.env` in **each** submodule with:

```env
DATABASE_URL=postgresql://<user>:<password>@<host>/<dbname>?sslmode=require
PORT=3000          # order-service only
```

### 4. Run database migrations (per service)

```bash
cd order-service   && pnpm install && pnpm run db:mig
cd ../kitchen-service && pnpm install && pnpm run db:mig
cd ../rider-service && pnpm install && pnpm run db:mig
```

(Use `pnpm run db:gen` after editing a service's `src/db/schema.ts` to generate a new migration.)

### 5. Start the services

Order matters: kitchen and rider should be running before orders come in.

```bash
# Terminal 1
cd kitchen-service && pnpm run start:dev

# Terminal 2
cd rider-service && pnpm run start:dev

# Terminal 3
cd order-service && pnpm run start:dev
```

### 6. Place an order

```bash
curl -X POST http://localhost:3000/orders \
  -H "Content-Type: application/json" \
  -d '{"customerName": "Alice", "item": "Pizza", "quantity": 2}'
```

The response returns the `orderId`. Watch the kitchen and rider terminals — the event flows through the whole chain automatically.

## Event Contracts

| Event | Publisher | Consumer | Queue | Payload |
|---|---|---|---|---|
| `order_created` | order-service | kitchen-service | `kitchen_queue` | `{ orderId, customerName, item, quantity }` |
| `order_ready` | kitchen-service | rider-service | `rider_queue` | `{ orderId, customerName, item }` |

## Data Models (per service)

- **order-service** — `orders`: `id`, `customerName`, `item`, `quantity`, `status` (default `pending`), `createdAt`
- **kitchen-service** — `tickets`: `id`, `orderId`, `customerName`, `item`, `status` (default `received`), `createdAt`
- **rider-service** — `dispatches`: `id`, `orderId`, `customerName`, `item`, `riderStatus` (default `dispatched`), `createdAt`

## Testing

Each service exposes the same scripts:

```bash
pnpm run test        # unit tests
pnpm run test:e2e    # e2e tests
pnpm run test:cov    # coverage
```

## Notes

- RabbitMQ credentials (`guest`/`guest`) and the broker URL are currently hardcoded in each service's `main.ts` / `app.module.ts` — suitable for local development, to be externalized before production.
- All queues are created as `durable` so messages survive a broker restart.
