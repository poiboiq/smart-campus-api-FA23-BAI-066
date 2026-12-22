## Bug 1: App crashed on start (syntax error)

- File: src/models/ServiceRequest.js
- Why it happened: A comma was missing after the `priority` field in the schema.
- Fix: Added the comma.

## Bug 2: Students could use admin routes

- File: src/middleware/auth.js
- Why it happened: `=` was used instead of `===`, so every user was treated as admin.
- Fix: Changed it to `===`.

## Bug 3: Any user could read any request

- File: src/routes/requests.js
- Why it happened: `GET /:id` had no ownership check, unlike PUT and DELETE.
- Fix: Added the `isOwnerOrAdmin` check, which returns 403.

## Bug 4: Password hash was sent in responses

- File: src/models/User.js
- Why it happened: Register, login and /me returned the whole user document.
- Fix: Added a `toJSON` transform that removes `password`.

## Bug 5: Status steps could be skipped

- File: src/utils/workflow.js
- Why it happened: `canTransition` allowed any later status.
- Fix: Only the next status (`current + 1`) is allowed now.

## Bug 6: Unresolved statistics were wrong

- File: src/routes/requests.js
- Why it happened: Only `Resolved` was excluded, so `Closed` requests were counted.
- Fix: Match only `Submitted`, `Assigned` and `In Progress`.

## Bug 7: Errors leaked details and used wrong status codes

- File: src/middleware/errorHandler.js
- Why it happened: The stack trace was sent to the client, and invalid ids or data returned 500.
- Fix: Removed the stack, return 400 for invalid input and 409 for duplicate email, and hide 500 messages.

## Warning: Duplicate schema index on email

- File: src/models/User.js
- Why it happened: The index was declared by `unique: true` and again by `schema.index()`.
- Fix: Removed the extra `schema.index()` line.
