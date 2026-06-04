# Answers

## 1. In-memory data vs production system

Right now the orders are stored in an in-memory array inside OrdersService. This is fine for a small demo but not good for real production use.

In real system where many users and large data come, we should use a database like PostgreSQL or MySQL. Also we can use ORM like Prisma or TypeORM to handle data easily.

We should also separate logic using repository pattern so service is not directly depending on storage.

This helps in:
- handling large data
- multiple users at same time
- data will not be lost after restart

---

## 2. API error handling

Right now API returns either Order or `{ error: string }`. It works but not best way.

In real projects we should use proper HTTP status codes like:
- 200 for success
- 404 when not found
- 400 for bad request

NestJS already have built-in exceptions like NotFoundException which makes things more clean and standard for frontend also.

---

## 3. Frontend structure improvement

Right now fetch is used directly inside useEffect. This is ok for small project but not good when app grows bigger.

If project becomes large, I will:
- move API calls into separate service file
- use React Query for better data handling
- create custom hooks for reuse

This makes code more clean and easy to manage.

---

## 4. Missing fields in domain model

Current Order and Garment model is very basic. In real laundry system we need more fields.

Like:
- order status (active, completed, cancelled)
- payment status
- price details
- pickup and delivery date
- quantity of clothes
- special notes from customer

Without these, real business use cases will not work properly.

---

## 5. Risks of AI generated code

AI code is helpful but also risky sometimes.

Problems can be:
- missing edge cases
- wrong logic sometimes
- security issues
- not matching real project structure

Before using in production, we should always:
- review code properly
- test it well
- check all edge cases

---

## 6. Real-time updates approach

For real-time updates of garment status, normal REST API is not enough.

We can use WebSockets (Socket.io) or SSE.

This helps frontend get updates instantly when status changes.

But downside is it makes system more complex and needs more server resources compared to simple API.