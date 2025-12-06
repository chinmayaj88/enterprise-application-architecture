# 🚀 Node.js Enterprise Application Architecture Guide

<div align="center">

![Node.js](https://img.shields.io/badge/Node.js-18+-green?style=for-the-badge&logo=node.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-blue?style=for-the-badge&logo=typescript)
![Architecture](https://img.shields.io/badge/Architecture-Clean-blue?style=for-the-badge)

**A production-ready e-commerce order service built with Node.js & TypeScript**

*Following Clean Architecture principles*

</div>

---

## 👋 Welcome!

Hey! So you're looking at this codebase and thinking "This looks organized... maybe too organized?" or "Where do I even put my new feature?" - I totally get it! 

This guide is your friendly companion to understanding not just the *what* and *where*, but the *why* behind every folder and file. Think of me as that colleague who sits down with you and explains everything over a cup of coffee ☕

Let's make sense of this together!

---

## 📑 Table of Contents

- [What's Clean Architecture?](#-whats-clean-architecture)
- [The Big Picture](#-the-big-picture)
- [Project Structure](#-project-structure)
- [Understanding Each Component](#-understanding-each-component)
- [How Everything Flows Together](#-how-everything-flows-together)
- [Adding New Features (Real Examples)](#-adding-new-features-real-examples)
- [Pro Tips & Gotchas](#-pro-tips--gotchas)
- [Quick Reference](#-quick-reference)

---

## 🎯 What's Clean Architecture?

In simple terms, Clean Architecture is about organizing your code in **layers** where:

- **Inner layers** (domain) don't know about **outer layers** (frameworks)
- **Business logic** stays pure and testable
- You can **swap frameworks** without rewriting business code
- **Dependencies point inward** (like an onion 🧅)

Think of it like this:
- **Domain** = Your business rules (the "what")
- **Application** = Your use cases (the "how to orchestrate")
- **Infrastructure** = External stuff (databases, APIs, frameworks)
- **Interfaces** = Entry points (HTTP, events, cron jobs)

The beauty? Your business logic doesn't care if you're using Express, Fastify, or writing raw Node.js. It just works! 🎉

---

## 🗺️ The Big Picture

Here's how a request flows through the system:

```
┌─────────────────────────────────────────────────────────┐
│         🌐 Interfaces Layer (How requests come in)        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │   HTTP API   │  │   Scheduler  │  │   Events     │  │
│  │  (Express)   │  │   (Cron)     │  │  (Consumers) │  │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  │
└─────────┼─────────────────┼─────────────────┼──────────┘
          │                 │                 │
          └─────────────────┼─────────────────┘
                            │
          ┌─────────────────▼─────────────────┐
          │    🎮 Application Layer            │
          │    (Use Cases & Workflows)         │
          │  ┌──────────────────────────────┐ │
          │  │  CreateOrderUseCase          │ │
          │  │  CancelOrderUseCase          │ │
          │  │  GetOrderDetailsUseCase      │ │
          │  └──────────────────────────────┘ │
          └─────────────────┬─────────────────┘
                            │
          ┌─────────────────▼─────────────────┐
          │      💎 Domain Layer               │
          │    (Pure Business Logic)           │
          │  ┌──────────┐  ┌───────────────┐ │
          │  │ Entities │  │ Value Objects │ │
          │  │ Services │  │   Events      │ │
          │  │ Repos    │  │               │ │
          │  └──────────┘  └───────────────┘ │
          └─────────────────┬─────────────────┘
                            │
          ┌─────────────────┼─────────────────┐
          │                 │                 │
┌─────────▼─────────┐  ┌───▼──────┐  ┌──────▼──────────┐
│ 🔌 Infrastructure │  │ 💾 DB    │  │ 🌍 External     │
│                   │  │          │  │    Services     │
│  ┌──────────────┐ │  │  ┌─────┐ │  │  ┌────────────┐ │
│  │  Prisma      │ │  │  │PostgreSQL│  │  │  Stripe   │ │
│  │  Redis       │ │  │  └─────┘ │  │  └────────────┘ │
│  │  Kafka       │ │  └──────────┘  └─────────────────┘
│  │  Winston     │ │
│  └──────────────┘ │
└───────────────────┘
```

> 💡 **Key Insight**: Notice how everything flows inward? That's the magic - outer layers depend on inner layers, never the reverse!

---

## 📁 Project Structure

Here's your project layout with some friendly notes:

```
ecommerce-order-service/
├── .github/workflows/ci-cd.yml          # 🤖 Auto-deploy on push
├── docs/                                 # 📚 Your documentation
│   ├── architecture.md
│   ├── api-contracts.md
│   └── decisions/                        # ADRs (why we made decisions)
│       └── adr-0001-clean-arch.md
├── config/                               # ⚙️ Environment configs
│   ├── default.json                      # Base config
│   ├── development.json                  # Dev overrides
│   ├── staging.json                      # Staging overrides
│   └── production.json                  # Prod overrides
├── scripts/                              # 🛠️ Utility scripts
│   ├── migrate-db.ts                     # Run migrations
│   ├── seed-products.ts                  # Seed test data
│   └── local-dev.sh                      # One-command dev setup
├── src/
│   ├── app.ts                            # 🚀 App bootstrap & DI
│   ├── server.ts                         # HTTP server setup
│   │
│   ├── domain/                           # 💎 Business core (pure logic!)
│   │   ├── entities/                    # Your business objects
│   │   ├── value-objects/                # Immutable values
│   │   ├── services/                     # Domain services
│   │   ├── events/                        # Domain events
│   │   └── repositories/                 # Repository interfaces
│   │
│   ├── application/                       # 🎮 Use cases & orchestration
│   │   ├── use-cases/                    # Business workflows
│   │   ├── dto/                          # Data transfer objects
│   │   └── services/                     # Application services
│   │
│   ├── infrastructure/                   # 🔌 External world
│   │   ├── db/                           # Database (Prisma)
│   │   ├── payment/                      # Payment gateways
│   │   ├── messaging/                    # Message brokers
│   │   ├── cache/                        # Caching (Redis)
│   │   ├── logging/                      # Logging (Winston)
│   │   └── config/                       # Config provider
│   │
│   ├── interfaces/                       # 🌐 Entry points
│   │   ├── http/                         # REST API
│   │   │   ├── express-app.ts
│   │   │   ├── routes/                   # Route handlers
│   │   │   └── middleware/               # Express middleware
│   │   ├── scheduler/                    # Cron jobs
│   │   └── events/                       # Event consumers
│   │
│   ├── shared/                           # 🔗 Shared utilities
│   │   ├── errors/                       # Common errors
│   │   └── utils/                        # Helper functions
│   │
│   └── di/                               # 🔧 Dependency injection
│       └── container.ts                  # DI container setup
│
├── test/                                 # 🧪 Your tests
│   ├── unit/                             # Unit tests
│   ├── integration/                       # Integration tests
│   └── e2e/                              # End-to-end tests
├── Dockerfile                            # 🐳 Container definition
├── package.json                          # 📦 Dependencies
└── README.md
```

---

## 🔍 Understanding Each Component

Let me break down each part in a way that actually makes sense! 😊

### 🚀 Root Level Files

#### `.github/workflows/ci-cd.yml`
**What it is**: Your automated deployment pipeline  
**What it does**:
- Runs when you push code
- Runs tests, builds Docker image, deploys
- Your safety net before code hits production

**Think of it as**: Your robot QA engineer that never sleeps 🤖

---

#### `package.json`
**What it is**: Your project's manifest file  
**What it contains**:
- All your dependencies (Express, Prisma, etc.)
- Scripts (`npm run dev`, `npm test`, etc.)
- Project metadata

**Pro tip**: When adding a new library, add it here with `npm install <package>`

---

#### `Dockerfile`
**What it is**: Instructions for containerizing your app  
**What it does**: Creates a portable, consistent environment

**When to modify**: When you need different Node version, add system packages, or optimize image size

---

### 📚 Configuration (`config/`)

#### `config/*.json` files
**What they are**: Environment-specific settings  
**How it works**: The `node-config` library merges these based on `NODE_ENV`

**Example**:
```json
// default.json (base config)
{
  "server": {
    "port": 3000
  },
  "database": {
    "host": "localhost"
  }
}

// development.json (overrides for dev)
{
  "database": {
    "host": "localhost",
    "name": "orders_dev",
    "logging": true
  },
  "logLevel": "debug"
}

// production.json (overrides for prod)
{
  "database": {
    "host": "prod-db.example.com",
    "name": "orders_prod",
    "logging": false
  },
  "logLevel": "info"
}
```

> ⚠️ **Security Note**: Never commit secrets! Use environment variables or a secrets manager.

---

### 📖 Documentation (`docs/`)

#### `docs/architecture.md`
Your detailed architecture docs. When someone asks "Why did we choose this?" - this is your answer!

#### `docs/api-contracts.md`
Your API documentation. This is what frontend devs and API consumers read. Keep it updated!

#### `docs/decisions/adr-*.md`
**Architecture Decision Records** - Documents why you made important decisions. Super helpful for future you (or your team)!

**Example ADR topics**:
- Why Clean Architecture?
- Why Prisma over TypeORM?
- Why Kafka for messaging?

---

### 🛠️ Scripts (`scripts/`)

#### `scripts/migrate-db.ts`
**What it does**: Runs Prisma migrations  
**When to use**: During deployment or when you change the schema

#### `scripts/seed-products.ts`
**What it does**: Populates database with test data  
**When to use**: Setting up a new dev environment or testing

#### `scripts/local-dev.sh`
**What it does**: One-command setup for local development  
**What it does**:
- Starts PostgreSQL, Redis, Kafka (via Docker)
- Runs migrations
- Seeds data
- Starts the app in watch mode

**Life saver for new team members!** 🎉

---

### 💎 Domain Layer - The Business Heart

This is where your **pure business logic** lives. No Express, no Prisma, no nothing - just TypeScript and your business rules.

#### `domain/entities/` - Your Business Objects

**Files like**: `Order.ts`, `OrderItem.ts`, `Product.ts`, `Payment.ts`

**What they are**: The core objects in your business domain

**Key characteristics**:
- **Rich domain models** (not just data bags)
- **Business logic lives here** (validation, rules, behavior)
- **Framework-agnostic** (could work in any TypeScript/JavaScript app)

**Example**:
```typescript
// ❌ Bad (anemic model)
export class Order {
  public status: string;
  // just properties, no behavior...
}

// ✅ Good (rich domain model)
export class Order {
  private status: OrderStatus;
  private items: OrderItem[];
  
  public cancel(): void {
    if (this.status === OrderStatus.SHIPPED) {
      throw new DomainError("Cannot cancel shipped order");
    }
    this.status = OrderStatus.CANCELLED;
    this.publishEvent(new OrderCancelledEvent(this.id));
  }
  
  public calculateTotal(): Money {
    // Business logic here!
    return this.items.reduce((total, item) => 
      total.add(item.getPrice()), Money.zero()
    );
  }
}
```

**When to add here**: When you have a new business concept (Customer, Invoice, Shipment, etc.)

---

#### `domain/value-objects/` - Immutable Values

**Files like**: `Money.ts`, `OrderStatus.ts`

**What they are**: Objects that represent values, not entities. They have no identity - two `Money` objects with the same amount and currency are equal.

**Why use them?**:
- Type safety (instead of `number amount`, you have `Money amount`)
- Built-in validation
- Business logic (like `money.add(otherMoney)`)

**Example**:
```typescript
export class Money {
  constructor(
    public readonly amount: number,
    public readonly currency: string
  ) {
    if (amount < 0) {
      throw new DomainError("Amount cannot be negative");
    }
    if (!currency) {
      throw new DomainError("Currency is required");
    }
  }
  
  add(other: Money): Money {
    if (this.currency !== other.currency) {
      throw new DomainError("Cannot add different currencies");
    }
    return new Money(this.amount + other.amount, this.currency);
  }
  
  equals(other: Money): boolean {
    return this.amount === other.amount && 
           this.currency === other.currency;
  }
}

// Usage
const price = new Money(100.00, "USD");
const tax = new Money(10.00, "USD");
const total = price.add(tax);  // Returns new Money(110.00, "USD")
```

---

#### `domain/services/` - Domain Services

**Files like**: `OrderDomainService.ts`, `PricingService.ts`

**What they are**: Services that contain business logic that doesn't belong to a single entity

**When to use**: When logic spans multiple entities or is too complex for one entity

**Example**:
```typescript
export class OrderDomainService {
  validateOrderCanBeCreated(
    order: Order, 
    availableInventory: Map<string, number>
  ): void {
    // Complex validation that involves multiple entities
    for (const item of order.items) {
      const available = availableInventory.get(item.productId);
      if (!available || available < item.quantity) {
        throw new DomainError(
          `Insufficient inventory for product ${item.productId}`
        );
      }
    }
  }
}
```

---

#### `domain/events/` - Domain Events

**Files like**: `OrderCreatedEvent.ts`, `PaymentCompletedEvent.ts`

**What they are**: Things that happened in your domain that other parts care about

**Why use them?**:
- **Decouple components** (order service doesn't need to know about inventory)
- **Enable event-driven architecture**
- **Audit trail** (what happened and when)

**Example flow**:
1. Order created → `OrderCreatedEvent` published
2. Inventory service listens → Reduces stock
3. Notification service listens → Sends confirmation email
4. Analytics service listens → Tracks metrics

**Example**:
```typescript
export class OrderCreatedEvent {
  constructor(
    public readonly orderId: string,
    public readonly customerId: string,
    public readonly total: Money,
    public readonly occurredAt: Date = new Date()
  ) {}
}
```

---

#### `domain/repositories/` - Repository Interfaces

**Files like**: `OrderRepository.ts`, `ProductRepository.ts`

**Important**: These are **interfaces only**! No implementations!

**Why?**:
- Domain doesn't care HOW data is stored (PostgreSQL? MongoDB? File?)
- You can swap implementations without changing business logic
- Makes testing super easy (just mock the interface)

**Example**:
```typescript
export interface OrderRepository {
  findById(id: string): Promise<Order | null>;
  save(order: Order): Promise<void>;
  findByCustomerId(customerId: string): Promise<Order[]>;
}
```

**The implementation lives in**: `infrastructure/db/PrismaOrderRepository.ts`

---

### 🎮 Application Layer - The Orchestrator

This layer coordinates everything. It doesn't contain business rules (those are in domain), but it orchestrates the workflow.

#### `application/use-cases/` - Use Case Implementations

**Files like**: `CreateOrderUseCase.ts`, `CancelOrderUseCase.ts`, `GetOrderDetailsUseCase.ts`

**What they are**: Business workflows - one use case per file

**What they do**:
- Orchestrate domain entities and services
- Use repository interfaces (not implementations)
- Return DTOs (not domain entities)

**Example**:
```typescript
export class CreateOrderUseCase {
  constructor(
    private orderRepo: OrderRepository,
    private productRepo: ProductRepository,
    private eventPublisher: EventPublisher
  ) {}
  
  async execute(request: CreateOrderRequest): Promise<OrderResponse> {
    // 1. Validate input
    // 2. Load products from repository
    const products = await this.productRepo.findByIds(request.productIds);
    
    // 3. Create domain entity
    const order = new Order(
      request.customerId,
      products.map(p => new OrderItem(p.id, p.price, request.quantities[p.id]))
    );
    
    // 4. Apply business rules (via domain)
    order.validate();
    
    // 5. Save via repository
    await this.orderRepo.save(order);
    
    // 6. Publish domain event
    await this.eventPublisher.publish(new OrderCreatedEvent(order.id, ...));
    
    // 7. Return DTO
    return OrderResponse.fromDomain(order);
  }
}
```

**When to add**: When you have a new user action or business workflow

---

#### `application/dto/` - Data Transfer Objects

**Files like**: `CreateOrderRequest.ts`, `OrderResponse.ts`

**What they are**: Simple objects for transferring data between layers

**Why not use domain entities?**:
- Domain entities might have methods/behavior you don't want to expose
- DTOs are optimized for serialization (JSON)
- Keeps layers decoupled

**Example**:
```typescript
export interface CreateOrderRequest {
  customerId: string;
  productIds: string[];
  quantities: Record<string, number>;
}

export interface OrderResponse {
  id: string;
  customerId: string;
  status: string;
  total: number;
  items: OrderItemResponse[];
}
```

---

#### `application/services/` - Application Services

**Files like**: `OrderAppService.ts`

**What they are**: Optional layer for coordinating multiple use cases

**When to use**: When you need to coordinate multiple use cases or provide a facade

---

### 🔌 Infrastructure Layer - The External World

This is where all the "dirty" framework code lives. Your domain doesn't know this exists!

#### `infrastructure/db/` - Database Access

**Files like**: 
- `PrismaOrderRepository.ts` - Implements `OrderRepository` using Prisma
- `prisma/schema.prisma` - Database schema definition
- `prisma/migrations/` - Migration files

**What they do**: 
- `PrismaOrderRepository` converts between domain entities and database records
- `schema.prisma` defines your database structure
- Migrations track schema changes

**Example**:
```typescript
export class PrismaOrderRepository implements OrderRepository {
  constructor(private prisma: PrismaClient) {}
  
  async findById(id: string): Promise<Order | null> {
    const record = await this.prisma.order.findUnique({
      where: { id },
      include: { items: true }
    });
    
    if (!record) return null;
    
    // Convert database record to domain entity
    return this.toDomain(record);
  }
  
  async save(order: Order): Promise<void> {
    // Convert domain entity to database record
    const data = this.toPersistence(order);
    await this.prisma.order.upsert({
      where: { id: order.id },
      create: data,
      update: data
    });
  }
  
  private toDomain(record: any): Order {
    // Conversion logic here
  }
  
  private toPersistence(order: Order): any {
    // Conversion logic here
  }
}
```

**When to add**: When you need to persist a new entity

---

#### `infrastructure/payment/` - Payment Gateways

**Files like**: `StripePaymentClient.ts`

**What it does**: Talks to Stripe's API to process payments

**When to add**: When you need to integrate with a new payment provider (PayPal, Square, etc.)

---

#### `infrastructure/messaging/` - Message Brokers

**Files like**: `KafkaOrderEventPublisher.ts`

**What it does**: Publishes domain events to Kafka

**Why?**: Other services can listen to these events and react (inventory, notifications, analytics, etc.)

---

#### `infrastructure/cache/` - Caching

**Files like**: `RedisOrderCache.ts`

**What it does**: Caches frequently accessed data in Redis

**Why?**: Performance! Reduces database load

---

#### `infrastructure/logging/` - Logging

**Files like**: `WinstonLogger.ts`

**What it does**: Structured logging using Winston

**Why?**: Better observability, easier debugging

---

### 🌐 Interfaces Layer - Entry Points

This is where requests come in (HTTP, events, cron jobs).

#### `interfaces/http/` - REST API

##### `express-app.ts`
**What it does**: Sets up Express app, middleware, routes

##### `routes/` - Route Handlers
**Files like**: `order.routes.ts`, `product.routes.ts`, `health.routes.ts`

**What they do**: Handle HTTP requests, call use cases, return responses

**Example**:
```typescript
// interfaces/http/routes/order.routes.ts
router.post('/orders',
  authMiddleware,
  validateRequest(CreateOrderRequest),
  async (req, res, next) => {
    try {
      const useCase = container.get<CreateOrderUseCase>('CreateOrderUseCase');
      const result = await useCase.execute(req.body);
      res.status(201).json(result);
    } catch (error) {
      next(error);
    }
  }
);
```

**When to add**: When you need a new REST endpoint

##### `middleware/` - Express Middleware
**Files like**: `auth-middleware.ts`, `error-handler.ts`, `request-logger.ts`

**What they do**: Handle cross-cutting concerns (auth, logging, error handling)

---

#### `interfaces/scheduler/` - Cron Jobs

**Files like**: `order-cleanup-cron.ts`

**What it does**: Scheduled tasks that run on a schedule

**Example**: Clean up old orders every night at 2 AM

---

#### `interfaces/events/` - Event Consumers

**Files like**: `PaymentEventConsumer.ts`

**What it does**: Listens to events from message broker, calls use cases

**Example**: When payment service publishes "PaymentCompleted", update order status

---

### 🔗 Shared Components (`shared/`)

#### `shared/errors/`
**Files like**: `DomainError.ts`, `PaymentFailedError.ts`

**What they are**: Common error classes used across layers

**Why shared?**: Consistent error handling across the app

---

#### `shared/utils/`
**Files like**: `DateUtils.ts`

**What they are**: Helper functions that are framework-agnostic

**When to add**: When you have utility functions that don't belong to a specific layer

---

### 🔧 Dependency Injection (`di/`)

#### `di/container.ts`
**What it does**: Wires everything together - tells the DI container which implementations to use

**Example**:
```typescript
// src/di/container.ts
container.register<OrderRepository>('OrderRepository',
  () => new PrismaOrderRepository(prismaClient)
);

container.register<CreateOrderUseCase>('CreateOrderUseCase',
  () => new CreateOrderUseCase(
    container.get<OrderRepository>('OrderRepository'),
    container.get<ProductRepository>('ProductRepository'),
    container.get<EventPublisher>('EventPublisher')
  )
);
```

**When to modify**: When you add new classes that need to be injected

---

## 🔄 How Everything Flows Together

Let me show you what happens when someone creates an order:

```
1. 📱 Client: POST /api/orders
   ↓
2. 🌐 order.routes.ts handler receives request
   ↓
3. 🔒 auth-middleware.ts validates token
   ↓
4. 🎮 CreateOrderUseCase.execute() called
   ↓
5. 💎 Order domain entity created (business rules applied!)
   ↓
6. 🎯 OrderDomainService.validate() checks business rules
   ↓
7. 💾 OrderRepository.save() called (interface)
   ↓
8. 🔌 PrismaOrderRepository.save() (implementation)
   ↓
9. 💾 Prisma saves to PostgreSQL
   ↓
10. 📢 OrderCreatedEvent published
   ↓
11. 🔌 KafkaOrderEventPublisher.publish() sends to Kafka
   ↓
12. 📦 OrderResponse DTO created
   ↓
13. 📱 HTTP 201 Created response sent to client
```

> 💡 **Notice**: The flow goes from outer layers (routes) to inner layers (domain), then back out. The domain layer never knows about HTTP or databases!

---

## ➕ Adding New Features (Real Examples)

Let's walk through some real scenarios:

### Scenario 1: Adding a Customer Entity

**Step 1: Domain Layer** (Start here!)
```
✅ Create: domain/entities/Customer.ts
   - Add business logic, validation
   
✅ Create: domain/repositories/CustomerRepository.ts
   - Just the interface!
```

**Step 2: Application Layer**
```
✅ Create: application/use-cases/CreateCustomerUseCase.ts
✅ Create: application/use-cases/GetCustomerUseCase.ts
✅ Create: application/dto/CreateCustomerRequest.ts
✅ Create: application/dto/CustomerResponse.ts
```

**Step 3: Infrastructure Layer**
```
✅ Update: infrastructure/db/prisma/schema.prisma
   - Add Customer model
   
✅ Run: npx prisma migrate dev --name add_customer
   
✅ Create: infrastructure/db/PrismaCustomerRepository.ts
   - Implements CustomerRepository
```

**Step 4: Interfaces Layer**
```
✅ Create: interfaces/http/routes/customer.routes.ts
   - Add REST endpoints
```

**Step 5: Dependency Injection**
```
✅ Update: src/di/container.ts
   - Register CustomerRepository
   - Register use cases
```

**Step 6: Documentation**
```
✅ Update: docs/api-contracts.md
   - Document new endpoints
```

**Done!** 🎉

---

### Scenario 2: Adding Email Notifications

**Step 1: Define Interface**
```
✅ Create: application/port/out/SendEmailPort.ts
   - Interface for sending emails
```

**Step 2: Implement Adapter**
```
✅ Create: infrastructure/email/SendGridEmailClient.ts
   - Implements SendEmailPort
   - Talks to SendGrid API
```

**Step 3: Configuration**
```
✅ Update: config/default.json
   - Add SendGrid config (use env vars for API key!)
```

**Step 4: Dependency Injection**
```
✅ Update: src/di/container.ts
   - Register SendGridEmailClient
```

**Step 5: Use It**
```
✅ Update: application/use-cases/CreateOrderUseCase.ts
   - Inject SendEmailPort
   - Send confirmation email after order creation
```

---

### Scenario 3: Adding a New REST Endpoint

**Step 1: Use Case** (if needed)
```
✅ Create: application/use-cases/UpdateOrderStatusUseCase.ts
```

**Step 2: Route**
```
✅ Update: interfaces/http/routes/order.routes.ts
   - Add PUT /orders/:id/status endpoint
```

**Step 3: Document**
```
✅ Update: docs/api-contracts.md
```

**That's it!** Simple! 😊

---

## ✅ Pro Tips & Gotchas

### 🎯 The Golden Rule: Dependency Direction

```
interfaces → application → domain
     ↑           ↑           ↑
     └───────────┴───────────┘
     (always point inward!)

infrastructure → domain (implements interfaces)
```

**What this means**:
- Routes can call use cases ✅
- Use cases can use domain entities ✅
- Domain entities can't use routes ❌
- Domain entities can't use Prisma ❌

**Why?**: Your business logic stays pure and testable!

---

### 📝 Naming Conventions

| Type | Naming | Example |
|------|--------|---------|
| Entities | PascalCase | `Order.ts` |
| Use Cases | PascalCase + UseCase | `CreateOrderUseCase.ts` |
| Repositories | PascalCase + Repository (interface), Prisma + Name (impl) | `OrderRepository.ts`, `PrismaOrderRepository.ts` |
| Routes | kebab-case | `order.routes.ts` |
| Events | PascalCase + Event | `OrderCreatedEvent.ts` |
| DTOs | PascalCase + Request/Response | `CreateOrderRequest.ts` |

---

### 🧪 Testing Strategy

- **Domain**: Pure unit tests, no mocks (it's just TypeScript!)
- **Application**: Unit tests with mocked repositories
- **Infrastructure**: Integration tests (use test containers for DB)
- **Interfaces**: E2E tests

---

### 🚨 Common Mistakes to Avoid

1. **Don't put business logic in routes** - Routes should be thin!
2. **Don't put Prisma types in domain** - Keep domain pure!
3. **Don't skip the repository interface** - Always define it in domain first
4. **Don't return domain entities from routes** - Use DTOs!
5. **Don't make domain depend on application** - Dependencies flow inward!

---

### 💡 Pro Tips

- **Start with domain** - When adding a feature, start from the inside out
- **Use TypeScript strictly** - Enable strict mode, use types everywhere
- **Keep use cases focused** - One use case = one responsibility
- **Test domain logic thoroughly** - It's the most important part!
- **Document as you go** - Update API docs when you add endpoints

---

## 🚀 Quick Reference

| I Want To... | Start Here | Then Go To... |
|--------------|------------|---------------|
| Add a new entity | `domain/entities/` | `domain/repositories/` → `infrastructure/db/` |
| Add a new use case | `application/use-cases/` | `interfaces/http/routes/` |
| Add a REST endpoint | `interfaces/http/routes/` | `application/use-cases/` |
| Add a database table | `infrastructure/db/prisma/schema.prisma` | Run migration → `infrastructure/db/Prisma*Repository.ts` |
| Integrate external API | `infrastructure/{service}/` | `application/use-cases/` |
| Add a domain event | `domain/events/` | `infrastructure/messaging/` |
| Add a scheduled job | `interfaces/scheduler/` | `application/use-cases/` |
| Add an event consumer | `interfaces/events/` | `application/use-cases/` |
| Add middleware | `interfaces/http/middleware/` | Register in `express-app.ts` |
| Add a DTO | `application/dto/` | Used by routes & use cases |
| Add configuration | `config/{env}.json` | Loaded by `infrastructure/config/ConfigProvider.ts` |

---

## 📚 Want to Learn More?

- [Clean Architecture by Uncle Bob](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) - The original article
- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices) - Awesome resource
- [TypeScript Deep Dive](https://basarat.gitbook.io/typescript/) - Master TypeScript
- [Prisma Docs](https://www.prisma.io/docs) - Database toolkit
- [Express Guide](https://expressjs.com/en/guide/routing.html) - Web framework

---

## 💬 Final Thoughts

Remember: **The domain is king!** Everything else exists to serve it. Keep your business logic pure, testable, and framework-agnostic.

If you're ever unsure where something goes, ask yourself:
- **"Does this contain business logic?"** → Domain layer
- **"Does this orchestrate business logic?"** → Application layer
- **"Is this framework-specific?"** → Infrastructure/Interfaces layer

And most importantly: **Don't overthink it!** Start simple, refactor as you learn. Architecture is a journey, not a destination. 🚀

Happy coding! 🎉

---

## 👨‍💻 About the Author

<div align="center">

### Made with ❤️ by **Chinmaya Jena**

**Enterprise Software Architect & Full-Stack Developer**

Passionate about building scalable, maintainable, and production-ready applications. This guide is the result of years of experience working with Node.js, TypeScript, and modern web architectures, learning from the best practices in the industry.

**Connect with me:**
- 💼 [LinkedIn](https://www.linkedin.com/in/chinmaya-jena)
- 🐙 [GitHub](https://www.linkedin.com/in/chinmaya-jena-934ba71b2/)
- 📧 Email: jenachinmaya51@gmail.com
<!-- - 🌐 [Portfolio/Website](https://chinmayajena.dev)  -->

---

**Questions? Found something confusing? Have suggestions?**

Feel free to open an issue, start a discussion, or reach out directly! I'm always happy to help and learn from the community.

</div>

---

## 📚 References & Credits

This architecture guide is based on industry best practices, production experience, and the following excellent resources:

### Architecture Patterns
- **Clean Architecture** - [Robert C. Martin (Uncle Bob)](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) - The original article and philosophy
- **Hexagonal Architecture** - [Alistair Cockburn](https://alistair.cockburn.us/hexagonal-architecture/) - Ports and Adapters pattern
- **Domain-Driven Design** - [Eric Evans](https://www.domainlanguage.com/ddd/) - Strategic and tactical design patterns

### Node.js & TypeScript Ecosystem
- **Node.js Best Practices** - [Node.js Best Practices Repository](https://github.com/goldbergyoni/nodebestpractices) - Comprehensive best practices
- **TypeScript Handbook** - [Official TypeScript Documentation](https://www.typescriptlang.org/docs/handbook/intro.html)
- **Prisma Documentation** - [Prisma Official Docs](https://www.prisma.io/docs) - Modern database toolkit

### Express.js & Web Frameworks
- **Express.js Guide** - [Express.js Official Documentation](https://expressjs.com/en/guide/routing.html)
- **Node.js Official Docs** - [Node.js Documentation](https://nodejs.org/docs/)

### Books & Resources
- "Clean Architecture" by Robert C. Martin
- "Domain-Driven Design" by Eric Evans
- "Node.js Design Patterns" by Mario Casciaro
- "TypeScript Deep Dive" by Basarat Ali Syed

### Community & Inspiration
- The amazing Node.js and TypeScript community
- Countless developers sharing their experiences on GitHub, Stack Overflow, and blogs
- Production systems that taught valuable lessons
- Code reviews and architecture discussions with peers
- Open source projects that demonstrate best practices

---

<div align="center">

**⭐ If this guide helped you, consider giving it a star!**

**Made with ❤️ for developers who care about clean code**

*Last updated: 2025*

</div>
