
# Advanced Software Architecture Patterns

## 1. Project Overview

The project describes the architecture and requirements of an E-commerce System.

The goal is to build an online shopping platform where:

- Customers can browse and search for products.
- Customers can manage shopping carts and place orders.
- Customers can pay online and track deliveries.
- Administrators can manage products, stock, orders, and promotions.
- The system communicates with external payment and shipping providers.

### Main Architectural Goals

- Scalability
- Reliability
- Security
- Maintainability
- Performance

---

## 2. Main Architecture Patterns

### 2.1 Microservices Architecture

**Definition:**

Microservices Architecture divides an application into smaller, independent services. Each service handles a specific business responsibility.

![Microservices](./images/Microservices%20Architecture.jpg)

For the e-commerce system, possible services include:

| Service | Responsibility |
|---|---|
| User Service | Registration and authentication |
| Product Service | Product catalog |
| Inventory Service | Stock management |
| Cart Service | Shopping cart |
| Order Service | Order processing |
| Payment Service | Payment processing |
| Promotion Service | Discounts and offers |
| Shipping Service | Delivery tracking |
| Notification Service | Emails and notifications |

**Advantages:**

- Services can be developed independently.
- Individual services can be scaled separately.
- Easier maintenance of separate business responsibilities.
- A failure in one service does not necessarily bring down the entire application.

**Disadvantages:**

- More complicated deployment.
- Network communication introduces additional failures.
- Data consistency becomes more difficult.
- Monitoring and debugging require additional effort.

### 2.2 Event-Driven Architecture

**Definition:**

Event-Driven Architecture allows services to communicate by publishing and consuming events rather than relying exclusively on direct synchronous requests.

![Event-Driven Architecture](./images/Event%20Driven%20Architecture.jpg)

**Example: Order Creation Workflow**

1. Order Service creates an order.
2. An `OrderCreated` event is published.
3. Inventory Service receives the event.
4. Payment Service processes the payment.
5. Notification Service sends an order confirmation when appropriate.

**Message Broker Examples:**

- Apache Kafka
- RabbitMQ
- AWS SQS

**Advantages:**

- Services are loosely coupled.
- Background tasks can run asynchronously.
- The system can handle higher traffic.
- Temporary failures can be handled through retries.

**Disadvantages:**

- Events can be processed more than once.
- Debugging becomes more complicated.
- Services may temporarily have inconsistent data.
- Event ordering and message delivery need careful management.

---

## 3. Functional Requirements

Functional requirements describe what the system must do.

| Feature | Description | Priority |
|---|---|---|
| Authentication | Registration, login, permissions | High |
| Product Catalog | Browse, search, filter products | High |
| Shopping Cart | Add, remove, update products | High |
| Order Management | Create and track orders | High |
| Payment | Process and verify payments | High |
| Inventory | Manage available stock | High |
| Promotions | Manage discounts and offers | Medium |
| Shipping | Track deliveries | Medium |
| Notifications | Send order updates | Medium |
| Audit and Reporting | Record activities and generate reports | High |

---

## 4. Non-Functional Requirements

Non-functional requirements describe how well the system should operate.

| Requirement | Meaning |
|---|---|
| Performance | Most common storefront responses should complete within 2 seconds under normal load |
| Scalability | Support increasing numbers of customers and orders |
| Security | Protect customer information and payment operations |
| Reliability | Prevent loss of accepted orders |
| Availability | Keep important functionality accessible |
| Maintainability | Separate business responsibilities |
| Usability | Provide an understandable, responsive interface |
| Interoperability | Integrate with external systems |
| Auditability | Track important system activities |

---

## 5. Important Architectural Concepts

### 5.1 API Communication

Services communicate through APIs, usually using HTTP/HTTPS.

Example:

`Frontend → Order Service → Payment Service`

### 5.2 Message Broker

A message broker allows services to exchange events asynchronously.

Example:

`Order Service → Message Broker → Inventory Service`

### 5.3 Idempotency

Idempotency means that repeating the same request should not create duplicate effects.

Example:

If a customer accidentally clicks the checkout button twice, the system should avoid creating two identical orders.

### 5.4 Role-Based Access Control (RBAC)

Different users have different permissions.

- Customer: View their own orders.
- Administrator: Manage products and orders.
- Support Staff: Access permitted customer and order information.
- System Operator: Monitor and maintain the application.

### 5.5 Data Consistency

The system must ensure that order, payment, and inventory information remains consistent.

For example, an order should not be considered successfully paid just because the customer returns from the payment provider.

---

## 6. Important Business Workflows

### 6.1 Order Lifecycle

The typical order workflow:

1. Shopping Cart
2. Checkout
3. Pending Order
4. Payment Verification
5. Payment Successful or Failed
6. Order Processing
7. Shipping
8. Delivered

If payment fails, the system must handle the order and inventory according to the defined business rules.

### 6.2 Payment Lifecycle

Possible payment states:

- Initiated
- Pending
- Successful
- Failed
- Cancelled

The system must validate payment results from the payment provider.

### 6.3 Inventory Lifecycle

Possible inventory states:

- Available
- Reserved (if reservation is implemented)
- Deducted
- Released

This prevents the system from accidentally selling more products than are available.

---

## 7. Security and Reliability

The system must implement several important protections:

- HTTPS for external communication.
- Authentication for protected resources.
- Role-based authorization.
- Secure handling of sensitive information.
- Validation of payment provider callbacks.
- Protection against duplicate orders.
- Audit logging for important operations.
- Regular backups and recovery procedures.

---


## 8. Conclusion

The e-commerce project demonstrates how modern software architecture patterns can be combined to build a scalable and reliable system.

The two most important patterns are:

- **Microservices Architecture**, which separates business functionality into independent services.
- **Event-Driven Architecture**, which enables asynchronous communication between services.

Together, these patterns improve scalability, flexibility, maintainability, and reliability.
