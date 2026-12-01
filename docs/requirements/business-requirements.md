# NEXUS – Business Requirements Document

**Document:** Business Requirements  
**Version:** 1.0  
**Status:** Draft  
**Project:** NEXUS Enterprise Order & Financial Operations Platform

## 1. Business Overview

NEXUS is an enterprise platform designed to digitize and streamline customer, product, order, payment, billing, and notification operations.

The platform provides a centralized business workflow while maintaining independent business capabilities through microservices.

## 2. Business Objectives

1. Centralize customer and product management.
2. Automate order processing.
3. Integrate payment processing into the order lifecycle.
4. Generate and store invoices automatically.
5. Provide timely customer notifications.
6. Provide operational and financial reporting.
7. Support independent scaling and deployment of business capabilities.
8. Provide a foundation for future AI-powered business insights.

## 3. Stakeholders and User Roles

| Role | Responsibilities |
|---|---|
| Super Admin | Full platform access and user management |
| Admin | Manage customers, products, orders, and reports |
| Sales Manager | View customers, products, and orders |
| Finance Manager | Manage payments, invoices, and financial reports |
| Customer | View own profile, orders, payments, and invoices |

Authorization must be enforced at both role and resource level.

## 4. Functional Requirements

### FR-01: Identity and Access Management

- User registration and login.
- Secure password hashing.
- JWT-based authentication.
- Access token validation.
- Refresh token rotation and revocation.
- Role-based access control.
- Permission-based authorization.
- User activation and deactivation.
- Secure service-to-service authentication.

### FR-02: Customer Management

- Create customer profiles.
- Retrieve customer details.
- Update customer information.
- Deactivate customers.
- Manage multiple customer addresses.
- Maintain customer contact information.
- Restrict customers to their own records.

### FR-03: Product Catalogue Management

- Create and update products.
- Retrieve product details.
- Categorize products.
- Activate or deactivate products.
- Maintain product prices.
- Support product search and pagination.
- Preserve product name and price snapshots in order items.

### FR-04: Order Management

- Create an order for a customer.
- Add multiple products to an order.
- Calculate order totals.
- Validate customer and product availability.
- Maintain order statuses.
- Retrieve order details and order history.
- Cancel eligible orders.
- Prevent duplicate order creation where idempotency is required.

Initial order lifecycle:

`PENDING_PAYMENT → CONFIRMED → COMPLETED`

Alternative outcomes:

`PAYMENT_FAILED`, `CANCELLED`

### FR-05: Payment Management

- Initiate payments for orders.
- Integrate a mock payment provider initially.
- Track payment attempts.
- Maintain payment statuses.
- Support payment idempotency.
- Handle payment success and failure.
- Support refunds as a later capability.
- Maintain payment transaction history.

### FR-06: Billing and Invoice Management

- Generate invoices after successful payment.
- Generate downloadable PDF invoices.
- Store invoice metadata in the Billing database.
- Store invoice documents in Amazon S3.
- Retrieve invoice details.
- Allow authorized users to download invoices.
- Prevent duplicate invoice generation for the same order.

### FR-07: Notification Management

- Send order confirmation notifications.
- Send payment success or failure notifications.
- Send invoice availability notifications.
- Maintain notification delivery status.
- Implement retry handling for failed notifications.
- Prevent duplicate event processing.

### FR-08: Analytics and Reporting

- Generate daily sales reports.
- Calculate total order value.
- Track payment success and failure rates.
- Track customer activity.
- Provide revenue summaries.
- Process data through an analytics pipeline.
- Support future S3, Glue, and Athena integration.

### FR-09: AI Assistant (Future Scope)

- Allow business users to ask questions about operational data.
- Retrieve relevant business information.
- Generate grounded answers using retrieval-augmented generation.
- Provide order and payment investigation workflows.
- Use LangGraph for multi-step investigation workflows.
- Enforce access permissions when retrieving business information.

## 5. Non-Functional Requirements

### NFR-01: Performance

- Target p95 response time below 500 ms for ordinary read APIs under a defined test workload.
- Use pagination for large datasets.
- Introduce Redis caching where justified.
- Avoid unnecessary synchronous service dependencies.

### NFR-02: Security

- Use HTTPS for external communication.
- Hash passwords using a secure password hashing algorithm.
- Use short-lived access tokens.
- Store secrets outside source code.
- Enforce role-based and resource-level authorization.
- Validate all incoming requests.
- Apply least-privilege access to cloud resources.

### NFR-03: Reliability

- Implement timeouts for inter-service calls.
- Use controlled retries with backoff.
- Use idempotency for payment operations.
- Use the Transactional Outbox pattern for reliable event publishing.
- Implement duplicate-event detection.
- Support dead-letter queues for failed message processing.

### NFR-04: Scalability

- Services should be independently deployable.
- Services should be independently scalable.
- Asynchronous workflows should reduce unnecessary service coupling.
- Database ownership should remain with individual services.

### NFR-05: Maintainability

- Follow layered architecture.
- Separate API, business logic, persistence, and infrastructure concerns.
- Maintain automated unit and integration tests.
- Document APIs and architectural decisions.

### NFR-06: Observability

- Implement structured logging.
- Use correlation IDs across service requests.
- Capture application errors and service metrics.
- Introduce distributed tracing using OpenTelemetry.

### NFR-07: Data Integrity

- Enforce database constraints.
- Use database transactions within individual services.
- Handle distributed workflows through Saga orchestration.
- Maintain audit history for important business state transitions.

## 6. Business Workflow

### Order-to-Cash Workflow

1. Customer submits an order.
2. Order Service validates the request.
3. Customer and Catalogue services provide required information.
4. Order Service creates an order in pending status.
5. Payment Service initiates payment.
6. Payment result is recorded.
7. Order Service confirms or rejects the order.
8. Billing Service generates the invoice after successful payment.
9. Invoice PDF is uploaded to S3.
10. Notification Service informs the customer.
11. Analytics processes business events for reporting.

## 7. Business Rules

- Only authenticated users can access protected APIs.
- Customers can access only their own customer-related information.
- Only authorized roles can manage products.
- A payment must be associated with a valid order.
- Payment requests must be idempotent.
- An invoice must not be generated twice for the same successful order.
- A failed payment must not result in a confirmed order.
- A billing failure after successful payment must trigger retry or operational intervention, not an automatic refund.
- Services must not directly access another service's database.

## 8. Assumptions and Constraints

- The initial payment provider will be mocked.
- The initial application will run locally using Docker Compose.
- Each service will own its logical database.
- A single PostgreSQL server may host separate databases during local development.
- RabbitMQ will be used for local asynchronous messaging.
- AWS SNS/SQS will be evaluated for cloud deployment.
- Initial development will prioritize core business workflows over advanced infrastructure.

## 9. Out of Scope for Initial Release

- Real payment gateway integration.
- Multi-region deployment.
- Kubernetes.
- Advanced event sourcing.
- Multi-currency settlement.
- Complex inventory reservation.
- Advanced fraud detection.
- Production-grade AI automation.

## 10. Initial Success Criteria

The first functional milestone is achieved when:

- A user can authenticate.
- Authorized users can create customers and products.
- A customer can place an order.
- A mock payment can be processed.
- Successful payment results in order confirmation.
- An invoice PDF can be generated and stored.
- A notification can be generated.
- Order and payment history can be retrieved through APIs.

The system must demonstrate independent service boundaries, database ownership, automated tests, and reliable inter-service communication.