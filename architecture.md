# System Architecture

The following diagram illustrates how the system manages high-frequency IoT ingestions asynchronously to prevent database bottlenecks.

`mermaid
graph TD;
    A[IoT Fleet Sensors] -->|HTTP POST /telemetry| B[API Ingestion Gateway]
    B -->|Fast Buffer Enqueue| C[(Redis Streams / Message Queue)]
    C -->|Throttled Stream| D[Background Worker Cluster]
    D -->|Bulk Batch Writes| E[(PostgreSQL Primary DB)]
    D -->|Cache Latest State| F[(Redis Cache)]
`

### Engineering Highlights
* **Decoupled Architecture:** Sensors receive an immediate '202 Accepted' response as soon as the payload hits the queue, dropping response latencies below 15ms.
* **Database Protection:** Workers pull data in batches of 500 rows, optimizing database indexing and eliminating transaction lockups.
