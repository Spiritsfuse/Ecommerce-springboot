# E-Commerce Backend API

Author: Dhruv Sharma — GitHub: `https://github.com/Spiritsfuse`

A Spring Boot backend for an e-commerce application with Product, Cart, Order management and Razorpay payment integration. Built for Java 21, Maven and PostgreSQL.

## Architecture

```mermaid
graph TD
    Client[Client / Browser] -->|REST API| Controller
    Controller --> Service
    Service --> Repository
    Repository --> Database[(PostgreSQL)]

    Service -- Create Order --> Razorpay[Razorpay API]
    Razorpay -- Webhook --> Controller
```[PaymentWebhookRequest.java](src/main/java/com/shopping/Ecommerce/dto/PaymentWebhookRequest.java)

## Payment Flow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend
    participant Razorpay

    User->>Frontend: Click "Pay Now"
    Frontend->>Backend: POST /api/payments/create
    Backend->>Razorpay: Create Order ({amount, currency})
    Razorpay-->>Backend: Return razorpay_order_id
    Backend-->>Frontend: Return razorpay_order_id
    
    Frontend->>Razorpay: Open Checkout Popup
    User->>Razorpay: Enter Payment Details
    Razorpay-->>Frontend: Payment Success
    
    Note over Razorpay, Backend: Async Webhook
    Razorpay->>Backend: POST /api/webhooks/payment
    Backend->>Backend: Verify Signature
    Backend->>Backend: Update Order Status to PAID
```

## Prerequisites

- Java 21 (JDK)
- Maven
- PostgreSQL (or run Postgres in Docker)
- Razorpay account (test or live keys)

## Setup

1. Create the database locally:
   - Create a PostgreSQL database named ecommerce_db.
   
    Or run Postgres with Docker:
    ```dockerfile
    docker run --name ecommerce-db -e POSTGRES_PASSWORD=your_db_password -e POSTGRES_DB=ecommerce_db -p 5432:5432 -d postgres:15docker run --name ecommerce-db -e POSTGRES_PASSWORD=your_db_password -e POSTGRES_DB=ecommerce_db -p 5432:5432 -d postgres:15
    ```

2. Add environment variables (create a .env file in project root or set system env vars):
    ```dockerfile
    DB_PASSWORD=your_database_password
    RAZORPAY_KEY_ID=your_key_id
    RAZORPAY_KEY_SECRET=your_key_secret
    RAZORPAY_WEBHOOK_SECRET=your_webhook_secret
    SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/ecommerce_db
    SPRING_DATASOURCE_USERNAME=postgres
    ```

3. Build and run:
    ```dockerfile
    mvn -DskipTests package
    mvn spring-boot:run
    ```
The server will start at http://localhost:8080.

## Configuration notes
- Keep RAZORPAY_KEY_SECRET and RAZORPAY_WEBHOOK_SECRET private; use environment variables or a secrets manager in production.
- If running Postgres in Docker, ensure the application can reach the container (network/ports).
- Use SPRING_PROFILES_ACTIVE or separate application-*.yml for dev/prod differences.

## API Endpoints

### Products
- POST /api/products - Create product
- GET /api/products - List products

### Cart
- POST /api/cart/add - Add to cart
- GET /api/cart/{userId} - View cart
- DELETE /api/cart/{userId}/clear - Clear cart

### Orders
- POST /api/orders - Create order
- GET /api/orders/{orderId} - View order

### Payments
- POST /api/payments/create - Create Razorpay order
- POST /api/webhooks/payment - Webhook for payment status

## Example: create Razorpay order (backend)
Request:
```commandline
curl -X POST http://localhost:8080/api/payments/create \
-H "Content-Type: application/json" \
-d '{"orderId":"<YOUR_ORDER_ID>","amount":5000,"currency":"INR"}'
```

Response (example):
```json
{
"razorpay_order_id": "order_XXXXXXXXXXXX",
"amount": 5000,
"currency": "INR"
}
```

## Webhook verification
- Razorpay sends a signature header (commonly X-Razorpay-Signature) to /api/webhooks/payment.
- Verify the signature using RAZORPAY_WEBHOOK_SECRET before updating order status.
- Ensure the exact request body used in signature verification (no extra whitespace or transformations).

## Testing payments locally
1. Start the app.
2. Create an order (POST /api/orders).
3. Use your frontend checkout or open http://localhost:8080/checkout.html (if present) to use the returned razorpay_order_id.
4. Complete payment in Razorpay test mode and verify via webhook or manual verification.

## Troubleshooting
- Connection errors to Postgres: verify SPRING_DATASOURCE_URL, username/password and Docker port mapping.
- Signature verification fails: confirm webhook secret and that the raw request body is used for HMAC.
- Check application logs for stack traces and missing configuration.

## Development tips
- Run tests: mvn test
- Use Postman/Insomnia to exercise endpoints and replay webhook payloads.
- Keep secrets out of source control; use environment variables or a secrets manager.

<hr></hr>

Project maintained by Dhruv Sharma — GitHub: https://github.com/Spiritsfuse
