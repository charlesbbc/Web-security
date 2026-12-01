# Preventing Race Conditions

Eliminate substates from all endpoints:

* Avoid mixing data from different storage
* Make state changes atomic by datastore's concurrency features (ex. 1 database transactions to check payment matches cart)
* Column uniqueness constraints
* Don't secure 1 data storage layer to secure another (ex. sessions aren't suitable for limit overrun attacks on DBs)
* Framework to keep sessions consistently.
* In some apps, avoid server-side states. Instead with encryption on client, like JWTs (has also risks on JWT attacks).
