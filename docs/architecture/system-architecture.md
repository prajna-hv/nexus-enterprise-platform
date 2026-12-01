# NEXUS – System Architecture

**Version:** 1.0  
**Architecture Style:** Microservices + Event-Driven Architecture

## 1. Architecture Overview

NEXUS follows a microservices architecture in which business capabilities are separated into independently deployable services.

Each service owns its business logic, database, API contracts, and persistence operations.

The platform uses:

- REST APIs for synchronous communication.
- Message-based communication for asynchronous workflows.
- Saga orchestration for distributed business transactions.
- Transactional Outbox for reliable event publishing.
- Database-per-service logical ownership.

## 2. High-Level Architecture

```mermaid
flowchart TB
    Client[React Frontend]
    Gateway[API Gateway]

    Identity[Identity Service]
    Customer[Customer Service]
    Catalogue[Catalogue Service]
    Order[Order Service]
    Payment[Payment Service]
    Billing[Billing Service]
    Notification[Notification Service]

    Analytics[Analytics Service]
    AI[AI Assistant Service]

    DB[(PostgreSQL Databases)]
    Redis[(Redis)]
    Broker[Message Broker]
    S3[(Amazon S3)]

    Client --> Gateway

    Gateway --> Identity
    Gateway --> Customer
    Gateway --> Catalogue
    Gateway --> Order
    Gateway --> Payment
    Gateway --> Billing

    Order --> Customer
    Order --> Catalogue
    Order --> Payment

    Order --> DB
    Identity --> DB
    Customer --> DB
    Catalogue --> DB
    Payment --> DB
    Billing --> DB
    Notification --> DB

    Order --> Broker
    Payment --> Broker
    Billing --> Broker
    Broker --> Notification
    Broker --> Analytics

    Billing --> S3

    Customer --> Redis
    Catalogue --> Redis

    AI --> Analytics
    AI --> Order
```

The diagram represents logical dependencies. Each service has its own database ownership; the shared PostgreSQL box represents a possible common database server, not a shared application database.

## 3. Service Responsibilities

### 3.1 Identity Service

Responsibilities:

- User registration and login.
- Password hashing and verification.
- JWT issuance and validation support.
- Refresh token management.
- Roles and permissions.
- User account management.

Database ownership:

- users
- roles
- permissions
- user_roles
- role_permissions
- refresh_tokens

### 3.2 Customer Service

Responsibilities:

- Customer profiles.
- Address management.
- Contact management.
- Customer search and retrieval.

Database ownership:

- customers
- customer_addresses
- customer_contacts

### 3.3 Catalogue Service

Responsibilities:

- Product management.
- Product categories.
- Pricing management.
- Product search.

Database ownership:

- products
- product_categories
- product_prices

### 3.4 Order Service

Responsibilities:

- Order creation.
- Order item management.
- Order status transitions.
- Order history.
- Saga orchestration.
- Publishing order lifecycle events.

Database ownership:

- orders
- order_items
- order_status_history
- order_sagas
- outbox_events

Order items maintain snapshots of product names and prices to preserve historical order information.

### 3.5 Payment Service

Responsibilities:

- Payment initiation.
- Payment processing through a mock provider initially.
- Payment attempt tracking.
- Refund handling.
- Idempotency.

Database ownership:

- payments
- payment_attempts
- refunds
- idempotency_keys
- outbox_events

### 3.6 Billing Service

Responsibilities:

- Invoice generation.
- Invoice metadata management.
- PDF generation.
- S3 document storage.
- Invoice retrieval.

Database ownership:

- invoices
- invoice_items
- invoice_documents
- outbox_events

### 3.7 Notification Service

Responsibilities:

- Event-driven notification processing.
- Email generation.
- Notification delivery.
- Retry handling.
- Delivery status tracking.

Database ownership:

- notification_templates
- notifications
- notification_attempts
- processed_events

### 3.8 Analytics Service

Responsibilities:

- Business metrics.
- Sales reporting.
- Payment metrics.
- Revenue summaries.
- Data transformation pipelines.

### 3.9 AI Assistant Service – Future Scope

Responsibilities:

- LLM integration.
- Retrieval-augmented generation.
- Business data retrieval.
- Multi-step investigations using LangGraph.
- Permission-aware responses.

## 4. Communication Architecture

### Synchronous Communication

REST APIs will be used when an immediate response is required.

Examples:

- Frontend to API Gateway.
- Order Service to Customer Service for customer validation.
- Order Service to Catalogue Service for product information.
- Order Service to Payment Service to initiate payment.

Synchronous calls must use:

- Connection and read timeouts.
- Controlled retries where safe.
- Correlation IDs.
- Authentication between services.
- Circuit breakers where justified.

### Asynchronous Communication

A message broker will be used for workflows that do not require an immediate response.

Local development:

- RabbitMQ.

AWS deployment:

- Amazon SNS and SQS.

Example events:

- OrderCreated
- PaymentSucceeded
- PaymentFailed
- OrderConfirmed
- InvoiceGenerationRequested
- InvoiceGenerated
- NotificationRequested

Events should have versioned schemas and include event IDs, timestamps, correlation IDs, and relevant business identifiers.

## 5. Distributed Transaction Management

NEXUS will use the Saga pattern for distributed order processing.

The Order Service acts as the Saga orchestrator.

Example workflow:

```mermaid
sequenceDiagram
    participant Client
    participant Order
    participant Customer
    participant Catalogue
    participant Payment
    participant Billing
    participant Notification

    Client->>Order: Create Order
    Order->>Customer: Validate Customer
    Customer-->>Order: Valid
    Order->>Catalogue: Validate Products
    Catalogue-->>Order: Valid
    Order->>Order: Create Pending Order
    Order->>Payment: Initiate Payment
    Payment-->>Order: Payment Result

    alt Payment Successful
        Order->>Order: Confirm Order
        Order-->>Billing: OrderConfirmed Event
        Billing->>Billing: Generate Invoice
        Billing-->>Notification: InvoiceGenerated Event
        Notification->>Notification: Send Notification
    else Payment Failed
        Order->>Order: Mark Payment Failed
    end
```

A billing failure after successful payment will be retried or escalated for operational handling. It will not automatically reverse a successful payment.

## 6. Transactional Outbox Pattern

Each service that publishes events will use an outbox table.

The business update and event record are written within the same local database transaction.

A background publisher delivers pending events to the message broker.

Consumers maintain processed-event records to avoid applying the same event multiple times.

Message delivery is treated as at-least-once. Consumers must be idempotent.

## 7. Database Architecture

Each microservice owns its data.

Initial local development may use one PostgreSQL server with separate databases and credentials per service.

Example:

```text
PostgreSQL Server
│
├── identity_db
├── customer_db
├── catalogue_db
├── order_db
├── payment_db
├── billing_db
└── notification_db
```

Rules:

- No cross-service database access.
- No cross-service foreign keys.
- No shared ORM models.
- Data is exchanged through APIs or events.
- Each service manages its own schema migrations through Alembic.

## 8. Security Architecture

- JWT-based authentication.
- Short-lived access tokens.
- Rotating refresh tokens.
- Password hashing.
- Role-based access control.
- Resource-level authorization.
- Service-to-service authentication.
- Secrets stored securely.
- HTTPS for external communication.

For distributed token verification, the Identity Service can publish public keys through JWKS. Services validate access tokens using the trusted public key.

## 9. Infrastructure Architecture

Local environment:

- Docker Compose.
- PostgreSQL.
- Redis.
- RabbitMQ.
- FastAPI services.
- React frontend.

AWS environment:

- ECS Fargate for long-running services.
- ECR for container images.
- RDS PostgreSQL.
- S3 for documents and data.
- SNS/SQS for messaging.
- Lambda for scheduled and event-driven tasks.
- Glue and Athena for analytics.
- Secrets Manager.
- CloudWatch.
- Terraform.

## 10. Observability

The platform will implement:

- Structured application logs.
- Correlation IDs.
- Health-check endpoints.
- Error tracking.
- Service metrics.
- Distributed tracing using OpenTelemetry.

## 11. Architectural Evolution

The architecture will evolve incrementally.

Initial priority:

1. Core services.
2. Authentication and authorization.
3. Database ownership.
4. Order-to-payment workflow.
5. Invoice generation.
6. Event-driven notifications.
7. Reliability and automated testing.
8. Cloud deployment.
9. Analytics and AI capabilities.

Advanced capabilities will be introduced only when the core workflows are stable.