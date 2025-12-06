# ☕ Java Enterprise Application Architecture Guide

<div align="center">

![Java](https://img.shields.io/badge/Java-17+-orange?style=for-the-badge&logo=java)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.0+-green?style=for-the-badge&logo=spring)
![Architecture](https://img.shields.io/badge/Architecture-Hexagonal-blue?style=for-the-badge)

**A production-ready e-commerce order service built with Spring Boot**

_Following Hexagonal Architecture (Ports & Adapters) pattern_

</div>

---

## 👋 Hey there!

So you're looking at this codebase and wondering "Where do I even start?" or "Where should I add this new feature?" - I've been there! This guide is here to help you understand not just _what_ each file does, but _why_ it exists and _how_ everything fits together.

Think of this as your friendly neighborhood architecture tour guide. Let's dive in! 🚀

---

## 📑 Quick Navigation

- [What's This Architecture About?](#-whats-this-architecture-about)
- [The Big Picture](#-the-big-picture)
- [Project Structure](#-project-structure)
- [Understanding Each Component](#-understanding-each-component)
- [How Everything Connects](#-how-everything-connects)
- [Adding New Features (Step by Step)](#-adding-new-features-step-by-step)
- [Pro Tips & Best Practices](#-pro-tips--best-practices)
- [Quick Reference Cheat Sheet](#-quick-reference-cheat-sheet)

---

## 🎯 What's This Architecture About?

Ever heard of **Hexagonal Architecture**? It's also called "Ports & Adapters" - basically, it's a way to keep your business logic safe from all the messy framework stuff.

Here's the idea in plain English:

- **Domain Layer**: Your pure business logic (no Spring, no JPA, nothing fancy - just Java)
- **Application Layer**: The "orchestrator" that coordinates things
- **Adapter Layer**: All the framework-specific stuff (Spring controllers, JPA entities, etc.)

The cool part? Your business logic doesn't care if you're using Spring Boot, Quarkus, or writing servlets. It just works! 🎉

---

## 🗺️ The Big Picture

Let me show you how data flows through this system:

```
┌─────────────────────────────────────────────────────────┐
│         🌐 Inbound Adapters (How requests come in)       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │
│  │   REST API   │  │   GraphQL    │  │   gRPC       │   │
│  │  (Controllers)│  │  (Future?)   │  │  (Future?)   │   │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘   │
└─────────┼─────────────────┼─────────────────┼──────────┘
          │                 │                 │
          └─────────────────┼─────────────────┘
                            │
          ┌─────────────────▼─────────────────┐
          │    🎮 Application Layer            │
          │    (Use Cases & Orchestration)    │
          │  ┌────────────┐  ┌──────────────┐ │
          │  │  Ports In  │  │  Ports Out   │ │
          │  │ (Use Cases)│  │ (Interfaces)│ │
          │  └────────────┘  └──────────────┘ │
          └─────────────────┬─────────────────┘
                            │
          ┌─────────────────▼─────────────────┐
          │      💎 Domain Layer              │
          │    (Pure Business Logic)          │
          │  ┌──────────┐  ┌───────────────┐ │
          │  │ Entities │  │ Value Objects │ │
          │  │  Events  │  │  Repositories │ │
          │  └──────────┘  └───────────────┘ │
          └─────────────────┬─────────────────┘
                            │
          ┌─────────────────┼─────────────────┐
          │                 │                 │
┌─────────▼─────────┐  ┌───▼──────┐  ┌──────▼──────────┐
│ 🔌 Outbound       │  │ 💾 DB    │  │ 🌍 External     │
│    Adapters       │  │          │  │    Services     │
│  ┌──────────────┐ │  │  ┌─────┐ │  │  ┌────────────┐ │
│  │  JPA Repos   │ │  │  │PostgreSQL│  │  │  Stripe   │ │
│  │  Kafka       │ │  │  └─────┘ │  │  └────────────┘ │
│  └──────────────┘ │  └──────────┘  └─────────────────┘
└───────────────────┘
```

> 💡 **Key Insight**: Notice how dependencies flow **inward**? That's the magic - outer layers depend on inner layers, never the other way around!

---

## 📁 Project Structure

Here's what your project looks like:

```
ecommerce-order-service-java/
├── .github/workflows/ci-cd.yml          # 🤖 Automated deployments
├── docs/                                 # 📚 Documentation
│   ├── architecture.md
│   └── api-contracts.md
├── config/                               # ⚙️ Environment configs
│   ├── application-dev.yml
│   ├── application-staging.yml
│   └── application-prod.yml
├── build.gradle.kts                      # 🔨 Build configuration
├── src/
│   ├── main/java/com/example/ecommerce/order/
│   │   ├── OrderServiceApplication.java  # 🚀 Entry point
│   │
│   │   ├── domain/                       # 💎 Business core
│   │   │   ├── model/                    # Your business entities
│   │   │   ├── valueobject/              # Immutable value objects
│   │   │   ├── event/                    # Domain events
│   │   │   └── repository/               # Repository interfaces
│   │
│   │   ├── application/                  # 🎮 Use cases
│   │   │   ├── port/
│   │   │   │   ├── in/                   # Input ports (use cases)
│   │   │   │   └── out/                  # Output ports (interfaces)
│   │   │   ├── service/                  # Use case implementations
│   │   │   └── dto/                      # Data transfer objects
│   │
│   │   ├── adapter/                      # 🔌 Framework stuff
│   │   │   ├── in/                       # Inbound (controllers)
│   │   │   │   └── web/
│   │   │   └── out/                      # Outbound (DB, APIs, etc.)
│   │   │       ├── persistence/
│   │   │       ├── payment/
│   │   │       └── messaging/
│   │
│   │   ├── config/                       # ⚙️ Spring configuration
│   │   └── shared/                       # 🔗 Shared utilities
│   │
│   └── resources/
│       ├── application.yml
│       └── db/migration/                 # 🗄️ Database migrations
├── Dockerfile
└── README.md
```

---

## 🔍 Understanding Each Component

Let me walk you through each part and explain it like we're having a coffee chat ☕

### 🚀 Root Level - The Essentials

#### `.github/workflows/ci-cd.yml`

**What it is**: Your automated deployment pipeline  
**What it does**:

- Every time you push code, it automatically runs tests
- If tests pass, it builds a Docker image
- Then it deploys to staging or production

**Think of it as**: Your robot assistant that makes sure everything works before deploying

**When to touch it**: When you need to add new deployment steps or change environments

---

#### `build.gradle.kts`

**What it is**: Your project's dependency manager (like `package.json` for Node.js)  
**What it does**:

- Lists all the libraries you're using (Spring Boot, JPA, Kafka, etc.)
- Defines how to build your project
- Manages versions

**Pro tip**: When adding a new library, add it here first!

---

#### `Dockerfile`

**What it is**: Instructions for building your app as a container  
**What it does**: Creates a lightweight, portable version of your app that runs anywhere

**When to modify**: When you need to change Java version, add system dependencies, or optimize the image size

---

### 📚 Configuration Files (`config/`)

#### `application-*.yml` files

**What they are**: Environment-specific settings  
**Why separate files?**:

- `dev.yml` might use a local database
- `prod.yml` uses the real production database
- Different logging levels, feature flags, etc.

**How it works**: Spring Boot picks the right file based on `spring.profiles.active`

**Example**:

```yaml
# application-dev.yml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/orders_dev
  logging:
    level: DEBUG  # More verbose in dev

# application-prod.yml
spring:
  datasource:
    url: jdbc:postgresql://prod-db:5432/orders
  logging:
    level: INFO   # Less verbose in prod
```

> ⚠️ **Important**: Never commit secrets here! Use environment variables or a secrets manager.

---

### 📖 Documentation (`docs/`)

#### `docs/architecture.md`

Your detailed architecture documentation. When someone asks "Why did we do it this way?" - point them here!

#### `docs/api-contracts.md`

Your API documentation. Think Swagger/OpenAPI. This is what frontend developers and API consumers read.

---

### 💎 Domain Layer - The Heart of Your App

This is where your **pure business logic** lives. No Spring, no JPA, no nothing - just Java and your business rules.

#### `domain/model/` - Your Business Entities

**Files like**: `Order.java`, `OrderItem.java`, `Payment.java`

**What they are**: The core objects in your business domain

**Key characteristics**:

- They contain **business rules** (not just getters/setters)
- They're **rich domain models** (they know how to validate themselves)
- They're **framework-agnostic** (could work in any Java app)

**Example mindset**:

```java
// ❌ Bad (anemic model)
public class Order {
    private String status;
    // just getters and setters...
}

// ✅ Good (rich domain model)
public class Order {
    private OrderStatus status;

    public void cancel() {
        if (status == OrderStatus.SHIPPED) {
            throw new DomainException("Cannot cancel shipped order");
        }
        this.status = OrderStatus.CANCELLED;
        this.addEvent(new OrderCancelledEvent(this.id));
    }
}
```

**When to add here**: When you have a new business concept (like `Customer`, `Product`, `Invoice`)

---

#### `domain/valueobject/` - Immutable Values

**Files like**: `Money.java`

**What they are**: Objects that represent values, not entities. They have no identity - two `Money` objects with the same amount and currency are equal.

**Why use them?**:

- Type safety (instead of `double amount`, you have `Money amount`)
- Validation built-in
- Business logic (like `money.add(otherMoney)`)

**Example**:

```java
Money price = new Money(100.00, "USD");
Money tax = new Money(10.00, "USD");
Money total = price.add(tax);  // Returns new Money(110.00, "USD")
```

---

#### `domain/event/` - Domain Events

**Files like**: `OrderCreatedEvent.java`

**What they are**: Things that happened in your domain that other parts of the system might care about

**Why use them?**:

- Decouple components
- Enable event-driven architecture
- Audit trail

**Example flow**:

1. Order is created → `OrderCreatedEvent` is published
2. Inventory service listens → Reduces stock
3. Notification service listens → Sends confirmation email
4. Analytics service listens → Tracks metrics

---

#### `domain/repository/` - Data Access Interfaces

**Files like**: `OrderRepository.java`

**Important**: These are **interfaces only**! No implementations here!

**Why?**:\*\*

- Your domain doesn't care HOW data is stored (PostgreSQL? MongoDB? File system?)
- You can swap implementations without changing business logic
- Makes testing easier (just mock the interface)

**The implementation lives in**: `adapter/out/persistence/OrderRepositoryAdapter.java`

---

### 🎮 Application Layer - The Orchestrator

This layer coordinates everything. It doesn't contain business rules (those are in domain), but it orchestrates the workflow.

#### `application/port/in/` - Use Case Interfaces

**Files like**: `CreateOrderUseCase.java`, `CancelOrderUseCase.java`

**What they are**: Interfaces that define what your application can do

**Think of them as**: The "API" of your application layer

**Example**:

```java
public interface CreateOrderUseCase {
    OrderDto execute(CreateOrderCommand command);
}
```

**When to add**: When you have a new user action (like "Update Order Status" or "Refund Order")

---

#### `application/port/out/` - Output Ports

**Files like**: `LoadOrderPort.java`, `SaveOrderPort.java`

**What they are**: Interfaces for things your application needs from the outside world

**Why separate from repositories?**: You might need to load orders from cache, database, or external API. The port abstracts this.

---

#### `application/service/` - Use Case Implementations

**Files like**: `OrderApplicationService.java`

**What it does**: Implements the use cases defined in `port/in/`

**Example flow**:

```java
public class OrderApplicationService implements CreateOrderUseCase {
    public OrderDto execute(CreateOrderCommand command) {
        // 1. Validate input
        // 2. Load products from repository
        // 3. Create Order domain entity
        // 4. Apply business rules (via domain)
        // 5. Save via repository
        // 6. Publish event
        // 7. Return DTO
    }
}
```

---

#### `application/dto/` - Data Transfer Objects

**Files like**: `OrderDto.java`

**What they are**: Simple objects for transferring data between layers

**Why not use domain entities?**:

- Domain entities might have methods/behavior you don't want to expose
- DTOs are optimized for serialization (JSON, XML, etc.)
- Keeps layers decoupled

---

### 🔌 Adapter Layer - The Framework Stuff

This is where all the "dirty" framework code lives. Your domain doesn't know this exists!

#### `adapter/in/web/` - REST Controllers

**Files like**: `OrderController.java`, `HealthController.java`

**What they are**: Your REST API endpoints

**What they do**:

- Receive HTTP requests
- Call use cases from application layer
- Return HTTP responses

**Example**:

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {

    @Autowired
    private CreateOrderUseCase createOrderUseCase;

    @PostMapping
    public ResponseEntity<OrderDto> createOrder(@RequestBody CreateOrderRequest request) {
        OrderDto order = createOrderUseCase.execute(request.toCommand());
        return ResponseEntity.ok(order);
    }
}
```

**When to add**: When you need a new REST endpoint

---

#### `adapter/out/persistence/` - Database Stuff

**Files like**:

- `OrderJpaEntity.java` - JPA entity (maps to database table)
- `OrderRepositoryAdapter.java` - Implements `OrderRepository` using JPA

**What they do**:

- `OrderJpaEntity` is the database representation (with JPA annotations)
- `OrderRepositoryAdapter` converts between domain entities and JPA entities

**Why separate?**: Your domain `Order` might be different from your database `OrderJpaEntity`. The adapter handles the conversion.

---

#### `adapter/out/payment/` - External Services

**Files like**: `StripePaymentAdapter.java`

**What it does**: Talks to Stripe's API to process payments

**When to add**: When you need to integrate with a new external service (email, SMS, analytics, etc.)

---

#### `adapter/out/messaging/` - Message Brokers

**Files like**: `KafkaOrderPublisherAdapter.java`

**What it does**: Publishes domain events to Kafka

**Why?**: Other services can listen to these events and react (like updating inventory, sending notifications, etc.)

---

### ⚙️ Configuration (`config/`)

#### `BeanConfig.java`

**What it does**: Wires everything together - tells Spring which implementations to use for which interfaces

**Example**:

```java
@Configuration
public class BeanConfig {
    @Bean
    public OrderRepository orderRepository() {
        return new OrderRepositoryAdapter(jpaOrderRepository);
    }
}
```

---

#### `SecurityConfig.java`

**What it does**: Configures authentication and authorization

**When to modify**: When you need to add new security rules, change authentication method, etc.

---

### 🔗 Shared Components (`shared/`)

#### `shared/error/`

**Files like**: `DomainException.java`

**What they are**: Common exception classes used across layers

**Why shared?**: So everyone uses the same exception types, making error handling consistent

---

### 📦 Resources (`resources/`)

#### `application.yml`

**What it is**: Main Spring Boot configuration

**What it contains**: Server port, database URLs, feature flags, etc.

---

#### `db/migration/`

**Files like**: `V1__orders.sql`, `V2__add_customer_table.sql`

**What they are**: Flyway database migration scripts

**Naming convention**: `V{version}__{description}.sql`

**When to add**: Every time you need to change the database schema

---

## 🔄 How Everything Connects

Let me show you what happens when someone creates an order:

```
1. 📱 Client sends: POST /api/orders
   ↓
2. 🌐 OrderController.createOrder() receives request
   ↓
3. 🎮 Calls CreateOrderUseCase.execute()
   ↓
4. 🎯 OrderApplicationService.createOrder() orchestrates:
   ↓
5. 💎 Creates Order domain entity (business rules applied here!)
   ↓
6. 💾 Calls SaveOrderPort.save() (interface)
   ↓
7. 🔌 OrderRepositoryAdapter.save() (implementation)
   ↓
8. 💾 JPA saves to PostgreSQL
   ↓
9. 📢 OrderCreatedEvent published
   ↓
10. 🔌 KafkaOrderPublisherAdapter publishes to Kafka
   ↓
11. ✅ Returns OrderDto to controller
   ↓
12. 📱 HTTP 201 Created response sent to client
```

> 💡 **Notice**: The flow goes from outer layers (controllers) to inner layers (domain), then back out. The domain layer never knows about HTTP or databases!

---

## ➕ Adding New Features (Step by Step)

Let's say you want to add a "Customer" entity. Here's exactly where to put everything:

### Scenario 1: Adding a New Entity (Customer)

**Step 1: Domain Layer** (Start here - it's the core!)

```
✅ Create: domain/model/Customer.java
   - Add business logic, validation methods

✅ Create: domain/repository/CustomerRepository.java
   - Just the interface! No implementation yet
```

**Step 2: Application Layer**

```
✅ Create: application/port/in/CreateCustomerUseCase.java
✅ Create: application/port/in/GetCustomerUseCase.java
✅ Create: application/service/CustomerApplicationService.java
   - Implements the use cases
✅ Create: application/dto/CustomerDto.java
```

**Step 3: Adapter Layer**

```
✅ Create: adapter/out/persistence/CustomerJpaEntity.java
   - JPA annotations, maps to database table

✅ Create: adapter/out/persistence/CustomerRepositoryAdapter.java
   - Implements CustomerRepository using JPA
   - Converts between Customer (domain) and CustomerJpaEntity

✅ Create: adapter/in/web/CustomerController.java
   - REST endpoints for customer operations
```

**Step 4: Database**

```
✅ Create: resources/db/migration/V2__customers.sql
   - CREATE TABLE customers (...)
```

**Step 5: Configuration**

```
✅ Update: config/BeanConfig.java
   - Register CustomerRepositoryAdapter as a bean
   - Wire it to CustomerRepository interface
```

**Step 6: Documentation**

```
✅ Update: docs/api-contracts.md
   - Document the new customer endpoints
```

**That's it!** 🎉

---

### Scenario 2: Adding a New External Service (Email)

**Step 1: Define the Interface**

```
✅ Create: application/port/out/SendEmailPort.java
   - Interface for sending emails
```

**Step 2: Implement the Adapter**

```
✅ Create: adapter/out/email/SendGridEmailAdapter.java
   - Implements SendEmailPort
   - Talks to SendGrid API
```

**Step 3: Configuration**

```
✅ Update: config/application.yml
   - Add SendGrid API key (use env vars!)

✅ Update: config/BeanConfig.java
   - Register SendGridEmailAdapter
```

**Step 4: Use It**

```
✅ Update: application/service/OrderApplicationService.java
   - Inject SendEmailPort
   - Send email after order creation
```

---

### Scenario 3: Adding a New REST Endpoint

**Step 1: Use Case (if needed)**

```
✅ Create: application/port/in/UpdateOrderStatusUseCase.java
✅ Implement in: application/service/OrderApplicationService.java
```

**Step 2: Controller**

```
✅ Update: adapter/in/web/OrderController.java
   - Add new @PutMapping("/orders/{id}/status")
```

**Step 3: Document**

```
✅ Update: docs/api-contracts.md
```

**Done!** Simple, right? 😊

---

## ✅ Pro Tips & Best Practices

### 🎯 The Golden Rule: Dependency Direction

```
adapter → application → domain
   ↑         ↑           ↑
   └─────────┴───────────┘
   (always point inward!)
```

**What this means**:

- Controllers can call use cases ✅
- Use cases can use domain entities ✅
- Domain entities can't use controllers ❌
- Domain entities can't use JPA ❌

**Why?**: Your business logic stays pure and testable!

---

### 📝 Naming Conventions

| Type        | Naming                  | Example                       |
| ----------- | ----------------------- | ----------------------------- |
| Entities    | PascalCase              | `Order.java`                  |
| Use Cases   | PascalCase + UseCase    | `CreateOrderUseCase.java`     |
| Ports       | PascalCase + Port       | `LoadOrderPort.java`          |
| Adapters    | PascalCase + Adapter    | `OrderRepositoryAdapter.java` |
| Controllers | PascalCase + Controller | `OrderController.java`        |
| DTOs        | PascalCase + Dto        | `OrderDto.java`               |

---

### 🧪 Testing Strategy

- **Domain**: Pure unit tests, no mocks needed (it's just Java!)
- **Application**: Unit tests with mocked ports
- **Adapters**: Integration tests (test with real database, use Testcontainers)

---

### 🔐 Security Tips

- ✅ Authentication in `SecurityConfig.java`
- ✅ Authorization checks in use cases
- ✅ Never commit secrets to config files
- ✅ Use environment variables or secrets manager
- ✅ Validate all inputs

---

### 🚨 Common Mistakes to Avoid

1. **Don't put business logic in controllers** - Controllers should be thin!
2. **Don't put JPA annotations in domain entities** - Keep domain pure!
3. **Don't skip the repository interface** - Always define it in domain first
4. **Don't return domain entities from controllers** - Use DTOs!
5. **Don't make domain depend on application** - Dependencies flow inward!

---

## 🚀 Quick Reference Cheat Sheet

| I Want To...           | Start Here                     | Then Go To...                                     |
| ---------------------- | ------------------------------ | ------------------------------------------------- |
| Add a new entity       | `domain/model/`                | `domain/repository/` → `adapter/out/persistence/` |
| Add a new use case     | `application/port/in/`         | `application/service/` → `adapter/in/web/`        |
| Add a REST endpoint    | `adapter/in/web/`              | `application/port/in/`                            |
| Add a database table   | `resources/db/migration/`      | `adapter/out/persistence/`                        |
| Integrate external API | `adapter/out/{service}/`       | `application/port/out/`                           |
| Add a domain event     | `domain/event/`                | `adapter/out/messaging/`                          |
| Add configuration      | `config/application-{env}.yml` | Auto-loaded by Spring                             |
| Add a DTO              | `application/dto/`             | Used by controllers & services                    |

---

## 📚 Want to Learn More?

- [Hexagonal Architecture Explained](https://alistair.cockburn.us/hexagonal-architecture/) - The original paper
- [Spring Boot Docs](https://spring.io/projects/spring-boot) - Official documentation
- [Clean Architecture by Uncle Bob](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) - The philosophy behind it

---

## 💬 Final Thoughts

Remember: **The domain is king!** Everything else exists to serve it. Keep your business logic pure, testable, and framework-agnostic.

If you're ever unsure where something goes, ask yourself: "Does this contain business logic?"

- **Yes** → Domain layer
- **No, but it orchestrates business logic** → Application layer
- **No, it's framework-specific** → Adapter layer

Happy coding! 🎉

---

## 👨‍💻 About the Author

<div align="center">

### Made with ❤️ by **Chinmaya Jena**

**Enterprise Software Architect & Full-Stack Developer**

Passionate about building scalable, maintainable, and production-ready applications. This guide is the result of years of experience working with enterprise Java applications and learning from the best practices in the industry.

**Connect with me:**

- 💼 [LinkedIn](https://www.linkedin.com/in/chinmaya-jena)
- 🐙 [GitHub](https://www.linkedin.com/in/chinmaya-jena-934ba71b2/)
- 📧 Email: jenachinmaya51@gmail.com
<!-- - 🌐 [Portfolio/Website](https://chinmayajena.dev) -->

---

**Questions? Found a mistake? Have suggestions?**

Feel free to open an issue, start a discussion, or reach out directly! I'm always happy to help and learn from the community.

</div>

---

## 📚 References & Credits

This architecture guide is based on industry best practices, production experience, and the following excellent resources:

### Architecture Patterns

- **Hexagonal Architecture** - [Alistair Cockburn](https://alistair.cockburn.us/hexagonal-architecture/) - The original paper that introduced this pattern
- **Clean Architecture** - [Robert C. Martin (Uncle Bob)](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) - The philosophy and principles
- **Domain-Driven Design** - [Eric Evans](https://www.domainlanguage.com/ddd/) - Strategic and tactical design patterns

### Spring & Java Ecosystem

- **Spring Boot Documentation** - [Official Spring Boot Docs](https://spring.io/projects/spring-boot)
- **Spring Framework** - [Spring Framework Reference](https://docs.spring.io/spring-framework/reference/)
- **Java Best Practices** - Community knowledge and experience

### Books & Resources

- "Clean Architecture" by Robert C. Martin
- "Domain-Driven Design" by Eric Evans
- "Implementing Domain-Driven Design" by Vaughn Vernon
- "Spring in Action" by Craig Walls

### Community & Inspiration

- The amazing Java and Spring Boot community
- Countless developers sharing their experiences
- Production systems that taught valuable lessons
- Code reviews and architecture discussions

---

<div align="center">

**⭐ If this guide helped you, consider giving it a star!**

**Made with ❤️ for developers who care about clean code**

_Last updated: 2025_

</div>
