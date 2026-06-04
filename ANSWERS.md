# Answers

## 1. In-memory data vs production system

Right now the orders are stored in an in-memory array inside OrdersService. This is fine for a small demo, but not suitable for production.

In a real system with many users and large data, I would move this to a database like PostgreSQL or MySQL. I would also use an ORM like Prisma or TypeORM.

I would also separate the code using a repository layer so the service does not directly depend on data storage.

This helps with:
- handling large scale data
- supporting multiple users at the same time
- keeping data persistent even after server restart

---

## 2. API error handling

Currently the API returns either an Order or `{ error: string }`. This works but is not a good practice.

A better approach is to use proper HTTP status codes like:
- 200 for success
- 404 for not found
- 400 for bad requests

NestJS already provides built-in exceptions like NotFoundException which make API responses more standard and easier for frontend handling.

---

## 3. Frontend structure improvement

Right now fetch is directly used inside useEffect. This is fine for small apps but not scalable.

If the app grows, I would:
- move API calls into a separate service file
- use React Query (TanStack Query) for data fetching
- create reusable hooks for API calls
- manage caching and loading states properly

This keeps the frontend clean and easier to maintain.

---

## 4. Missing fields in domain model

The current Order and Garment model is very basic. In real laundry systems, more fields are needed like:

- order status (active, completed, cancelled)
- payment status (paid, unpaid)
- price and billing details
- pickup and delivery dates
- quantity of garments
- customer notes or special instructions

Without these, real business workflows cannot be properly handled.

---

## 5. Risks of AI-generated code

AI-generated code can be helpful but also risky if not reviewed properly.

Some risks include:
- missing edge cases
- incorrect business logic
- inconsistent code structure
- security issues

Before production, code should always be:
- reviewed manually
- tested properly
- checked for edge cases
- validated against requirements

---

## 6. Real-time updates approach

To show real-time garment status updates, REST APIs are not enough.

We can use:
- WebSockets (Socket.IO)
- or Server-Sent Events (SSE)

This allows the frontend to get updates instantly when a garment status changes.

The tradeoff is that real-time systems are more complex and require more server resources compared to normal REST APIs.