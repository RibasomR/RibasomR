# Retrying a Python job without charging twice

A worker saves a generated document, then loses the connection before its caller receives the result. The queue delivers the same job again. The customer should get the document that already exists and see a single credit used. There is also a harder case. The generation provider may finish just before the worker crashes, leaving no result in the local database.

A Python service that generates notes uses PostgreSQL to answer two questions on each attempt. Has this job already reserved the user's credits? Is another worker still processing it?

A [runnable FastAPI/PostgreSQL example](https://github.com/RibasomR/python-job-retries) reproduces the reservation, replay and failure cases discussed below. It includes a Docker quick start and concurrent integration tests.

## Reserve credits when the job is created

Creating a billable job and reserving its credits share one database transaction. A unique constraint ties the reservation to the resource type and ID. The service checks for an existing reservation, locks the user's row, then checks again. Another request may have created the reservation while this one waited for the lock.

Suppose a user starts with three credits and requests a note costing one. They now have two credits available and one reserved. If fetching the source times out, the next attempt uses that reservation. Saving a successful result consumes the reserved credit. A terminal failure releases it and restores the balance to three. Both operations lock the reservation row and act only while its state is `reserved`. A second attempt to release the same reservation therefore returns zero additional credits.

## Return the result that already exists

Before starting generation, the worker takes a transaction-scoped PostgreSQL advisory lock keyed by the job ID. A second worker that receives the same job while the first is running returns a `processing` response. Progress updates use separate database sessions, so committing a progress update keeps the job lock in place. The user's balance row remains available while the provider runs. Each active job does keep a database connection open. If that connection drops while generation is still running, PostgreSQL releases the lock and another worker can start. [PostgreSQL advisory locks](https://www.postgresql.org/docs/current/explicit-locking.html#ADVISORY-LOCKS)

When a replay arrives after the first worker has committed, it can acquire the job lock. It then finds the saved note by job ID and returns it. The customer receives the original document and still has two credits available. The lock protects concurrent attempts. Looking up the saved note handles attempts that arrive minutes apart.

## The failure a database lock cannot cover

The regression tests use PostgreSQL and a mocked generation provider. One starts a second worker while the first is still generating and checks that the provider was called once. Another raises an exception immediately after a successful database commit. It checks that recovery returns the saved note and leaves the reservation consumed. A third exercises a temporary fetch failure and checks that a later attempt can acquire the lock while the original reservation remains in place.

If the provider finishes and the worker crashes **before** the local commit, the next worker can find the reserved credit but no saved note. It may call the provider again. Preventing that second external charge would require another mechanism, such as a provider-supported idempotency key derived from the job ID. The customer's credit and the provider's bill have different failure boundaries.
