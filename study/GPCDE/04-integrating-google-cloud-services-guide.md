# Domain 4 Study Guide — Integrating Applications with Google Cloud Services

> Condensed from the domain 4 question bank in [`04-integrating-google-cloud-services.md`](04-integrating-google-cloud-services.md), organized by the 2026 exam guide: 4.1 data, storage and messaging (lessons 1-5), 4.2 consuming Google Cloud APIs (lessons 6-8), 4.3 troubleshooting and observability (lessons 9-16). Citations look like (Exam N · QM). Many scenarios repeat across exams with new wording (stdout JSON on GKE, Pub/Sub email, Cloud Profiler, OpenTelemetry tracing), so look for paired citations. Items marked "see ⚠️" have a doubtful key or a legacy product, discussed at the end.

---

## 1. Connecting to Cloud SQL, AlloyDB and other private datastores

### Key facts
- **Three separate layers** control a database connection: the **network path** (can packets reach the instance?), **IAM** (may this identity connect?) and **database login** (user/password or IAM database auth). Fix the layer the error points at.
- **Private IP** gives VMs in the VPC a path to Cloud SQL without maintaining an allowlist of VM addresses. Project membership, a "Cloud SQL role for external connections" or a VPN between two projects don't replace it (Exam 1 · Q7).
- **Cloud SQL Auth Proxy** (and the **language connectors** for Java, Python, Go and Node.js) encrypt the connection with TLS and authorize it through IAM. The identity needs **Cloud SQL Client** (`roles/cloudsql.client`, which contains `cloudsql.instances.connect`). Editor, Owner and Cloud SQL Editor are far broader (Exam 2 · Q29).
- **Python API doing CRUD with minimal effort:** the **Cloud SQL Python Connector** with a compatible driver, plus a role that includes `cloudsql.instances.connect`. The Cloud SQL Admin API manages instances, it doesn't run SQL; `cloudsql.instances.login` is for IAM database login, not the connection; there is no Cloud SQL emulator for production (Exam 5 · Q58).
- **Local development against the real instance:** run the **Auth Proxy on your workstation** and point the app at `localhost`. It gives encryption, IAM authorization, and the app still logs in to PostgreSQL normally (Exam 5 · Q32).
- **Workstation with no route into the VPC, instance has no public IP:** run the Auth Proxy on an **internal VM** in the VPC and reach it with **SSH over IAP TCP forwarding**. Authorized networks need a public IP, and exporting the database gives stale data (Exam 6 · Q27).
- **Proxy connects over public IP but policy demands private:** restart it with **`--private-ip`**. The proxy uses the public IP by default when both exist (Exam 6 · Q36).
- **Cloud Run and private IP:** Cloud Run has no VPC address of its own. Give it a path with a **Serverless VPC Access connector** (or **Direct VPC egress**, the newer option). The Auth Proxy and the Java Connector secure the connection but don't create a route (Exam 4 · Q37).
- **Cloud Run → Cloud SQL in another project, database VPC must stay isolated:** a **Private Service Connect endpoint** in the application VPC, Cloud Run attached to that VPC through Serverless VPC Access, and a language connector. VPC Peering would join the networks, and private services access in the app VPC doesn't reach another project's instance (Exam 6 · Q32).
- **Cross-project Cloud SQL "API not enabled" error:** the **Cloud SQL Admin API must be enabled in both projects**, the Cloud Run project and the instance project. The Cloud SQL Client role is granted in the instance project. More quota or another role doesn't fix an enablement error (Exam 6 · Q22).
- **More than 100 connections from one Cloud Run instance:** the **built-in Cloud SQL connection caps each instance at 100 connections per database**. Run the **Auth Proxy as a sidecar** instead. `max_connections`, Enterprise Plus and Admin API quota are other layers (Exam 6 · Q39).
- **AlloyDB in a different project and VPC:** attach both projects to a **Shared VPC** host and use private services access there. Opening port 5433 or giving the Auth Proxy a JSON key doesn't create a network path (Exam 5 · Q46, see ⚠️).
- **Serverless VPC Access connector rules:** it must be in the **same region** as the App Engine app or Cloud Run service (Exam 2 · Q48). If the VPC denies connector egress by default, a removed **firewall allow rule** for the Redis IP and port makes connections time out, even though the connector itself is fine (Exam 6 · Q88).
- **On-premises databases over Cloud VPN hitting the tunnel's throughput limit:** add **more active VPN tunnels with equal-cost (ECMP) routing**. Caching PII in the cloud violates the residency rule, and lowering the MTU or adding a mesh doesn't add bandwidth (Exam 3 · Q37).

### Connection selector

| Situation | Answer | Source |
|---|---|---|
| VMs in the VPC, no IP allowlist | Cloud SQL **private IP** | (Exam 1 · Q7) |
| Proxy's IAM role | **Cloud SQL Client** | (Exam 2 · Q29) |
| Python app, little code | **Cloud SQL Python Connector** | (Exam 5 · Q58) |
| Laptop to Cloud SQL, encrypted + IAM | **Auth Proxy on the laptop**, connect to `localhost` | (Exam 5 · Q32) |
| Laptop, no VPC route, no public IP | Proxy on internal VM + **IAP TCP forwarding** | (Exam 6 · Q27) |
| Proxy must use private IP | **`--private-ip`** | (Exam 6 · Q36) |
| Cloud Run → private IP | **Serverless VPC Access** / Direct VPC egress | (Exam 4 · Q37) |
| Cloud Run → other project, isolated DB VPC | **PSC endpoint** + connector | (Exam 6 · Q32) |
| Cross-project enablement error | Admin API **enabled in both projects** | (Exam 6 · Q22) |
| >100 connections per Cloud Run instance | **Auth Proxy sidecar** | (Exam 6 · Q39) |
| AlloyDB, separate projects | **Shared VPC** (PSC is the newer option) | (Exam 5 · Q46) |

### Decision rules
- "Private IP", "no public IP", "isolated network" → first find the **network path**, then the proxy or connector for auth and encryption (Exam 4 · Q37), (Exam 6 · Q32).
- Read the error: "API not enabled" → enable the API; "permission denied" → IAM role; "timeout" → network path or firewall (Exam 6 · Q22), (Exam 6 · Q88).
- Serverless app can't reach Redis or SQL: check **connector region**, then **firewall rules** (Exam 2 · Q48), (Exam 6 · Q88).

### Traps
- The Auth Proxy, the Java Connector and the "Cloud SQL connections" setting don't give Cloud Run a route to a private IP (Exam 4 · Q37).
- A Memorystore instance having **only a private IP** is normal, not the cause of a failure (Exam 2 · Q48), (Exam 6 · Q88).
- Basic roles (Editor, Owner) are never least privilege (Exam 2 · Q29).
- Moving the database into the app project breaks a stated project boundary (Exam 5 · Q46), (Exam 6 · Q22).

---

## 2. Reading and writing operational data: Firestore, Datastore, Spanner and SQL

### Key facts
- **Read-modify-write in Firestore in Datastore mode** (crediting a balance): do the **get, the calculation and the put in one read-write transaction**. Otherwise two concurrent credits read the same balance and one is lost. An ancestor query or another database doesn't fix the race (Exam 2 · Q3).
- **Large result sets crash Cloud Run with memory errors:** **paginate with a limit and a cursor** that marks the end of the previous page. **Integer offsets** still read (and bill) the skipped entities, a bare limit hides the rest of the catalog, an index doesn't shrink the result, and more memory only hides the problem (Exam 4 · Q35), (Exam 4 · Q56).
- **Mobile app, hierarchical data, offline edits that sync:** **Firestore in Native mode** (mobile SDK with offline persistence). The backend service account needs **`roles/datastore.user`** to read and update. `datastore.viewer` and `bigtable.viewer` are read-only, and Cloud SQL has no offline sync (Exam 3 · Q26).
- **Shopping cart shared across a phone and a desktop:** **one Firestore document per shopper**, keyed by the **stable account ID**. Firestore reads are strongly consistent. IP addresses change, cookies live on one device, and a password is never a key (Exam 6 · Q29).
- **Spanner from Go with minimal session and retry code:** the official **Spanner Cloud Client Library**, which uses gRPC, pools sessions and retries aborted transactions. The generic Google API Client Library, a third-party HTTP client or a hand-built gRPC client all push that work onto you (Exam 3 · Q47).
- **Firestore `429 RESOURCE_EXHAUSTED` from a confirmed project quota, campaign next week:** **request a quota increase and retry with exponential backoff**. Fixed delays add load, and optimizing queries alone doesn't add the headroom the review asked for (Exam 5 · Q20).
- **SQL: combine rows of two tables with the same columns, removing duplicates:** **`UNION`**. `UNION ALL` keeps duplicates, `JOIN` combines columns, `WITH` only names subqueries (Exam 1 · Q9).

### Decision rules
- Concurrent updates to one record → **transaction** around read and write (Exam 2 · Q3).
- "Browse the entire catalog" + "memory" or "reads spike" → **cursor pagination** (Exam 4 · Q35), (Exam 4 · Q56).
- "Offline", "sync", "mobile" → **Firestore Native mode** (Exam 3 · Q26).
- "Recommended client for service X" → **Cloud Client Library** for that service (Exam 3 · Q47).

### Traps
- Raising the memory limit treats the symptom (Exam 4 · Q35), (Exam 4 · Q56).
- "Paginate with offsets" sounds like pagination but still scans every skipped record (Exam 4 · Q35), (Exam 4 · Q56).
- Read the quota stem: when it says the quota is **eligible for an increase** and a known surge is coming, the key includes the increase (Exam 5 · Q20).

---

## 3. Cloud Storage from application code

### Key facts
- **Signed URLs** give time-limited access to **one object** to anyone holding the URL, with no Google account. Keep the bucket private, let your app authorize the guest session, then issue a short-lived signed `GET` URL so the browser fetches the file directly. IAP needs signed-in identities, Cloud Armor IP rules don't identify sessions, and `allUsers` makes everything public (Exam 4 · Q3).
- **App reading from a private bucket:** enforce **public access prevention** on the bucket and grant **Storage Object Viewer** on the bucket to a **dedicated user-managed service account** attached to the Cloud Run service. The Compute Engine default service account is too broad, and signed URLs are for clients without credentials, not for the app itself (Exam 4 · Q50).
- **403 naming the expected service account and the missing `storage.objects.get`:** the token was issued and the request arrived, so it's **authorization**: the role no longer grants the permission on that resource. A rotated key fails authentication (401), a wrong path gives 404, and an Interconnect outage gives timeouts (Exam 3 · Q24).
- **Read only some metadata:** `objects.get` (metadata is the default) with the **`fields`** parameter, for example `fields=size,contentType`. `compose`, `copy` and `patch` create or change objects (Exam 3 · Q57).
- **Empty "folder" in a flat-namespace bucket:** a zero-byte object whose name **ends in `/`** (`users/USER_ID/`). There is no folder content type, and an object without the slash is just a file (Exam 3 · Q28).
- **Upload local files to a bucket:** `gsutil cp LOCAL gs://BUCKET/` works; the current equivalent is **`gcloud storage cp`**. There is no top-level `gcloud cp`, `hadoop fs` needs `-cp`, and `gcloud dataproc` has no `cp` (Exam 1 · Q3).
- **Measure transfer performance for Customer Care:** **`gsutil perfdiag -o output.json gs://BUCKET`**. `gsutil test` and `gcloud services test` don't exist (Exam 2 · Q5).
- **Request-rate ramp-up:** a previously idle bucket suddenly hit with thousands of requests per second returns 429 and 5xx while Cloud Storage redistributes load. **Ramp traffic up gradually**. The XML API, more buckets or relaying errors don't help (Exam 1 · Q31).

### Decision rules
- "No Google account", "guest", "browser fetches directly", "time-limited" → **signed URL** (Exam 4 · Q3).
- "Protect against accidental public exposure" → **public access prevention** + IAM on a dedicated service account (Exam 4 · Q50).
- 403 + names the permission → fix **IAM on the resource**, not keys or network (Exam 3 · Q24).
- Idle bucket + sudden spike → **ramp up**. Errors under ordinary growing load → **exponential backoff** (lesson 7) (Exam 1 · Q31).

### Traps
- Copying an object (`objects.copy`) or composing one just to read metadata moves data you were told to leave alone (Exam 3 · Q57).
- Creating then deleting a temporary object leaves no placeholder behind (Exam 3 · Q28).
- `gsutil` is legacy but still valid; don't pick an invalid `gcloud` command because it looks newer (Exam 1 · Q3).

---

## 4. BigQuery and streaming data pipelines

### Key facts
- **`insertAll` called once per row in a loop:** **put several rows in each request**. More threads or a Cloud Storage object per row add overhead. For new high-throughput code, the **Storage Write API** is the current recommendation (Exam 1 · Q18).
- **Storage Write API, safe retry after a lost acknowledgment:** a **committed-type write stream with an explicit offset** for every append. Retrying at the same offset can't insert the batch twice. The **default stream is at-least-once**, and Kafka or a dedup function are extra systems (Exam 5 · Q19).
- **Running queries as a service account (`bq`, scripts):** **BigQuery Job User on the project that runs the job + BigQuery Data Viewer on the source dataset**. Data Editor adds writes you don't need, and a view or table copy doesn't fix permissions (Exam 1 · Q55).
- **Exactly one stored result per Pub/Sub message, low overhead:** a **Dataflow streaming pipeline in exactly-once mode** reading with Beam **`PubsubIO`**, writing to a sink that supports exactly-once writes. A second dedup job, a BigQuery staging table plus cleanup, or a Spark cluster all add work (Exam 3 · Q23).
- **High-volume votes counted per topic in 30-minute windows, raw votes kept:** **Pub/Sub → Dataflow → BigQuery**, reported in **Data Studio** (called Looker Studio from 2022 to 2026). Memorystore isn't durable event storage, functions don't do windowed aggregation, and CSV to Sheets doesn't scale (Exam 6 · Q94).

### Decision rules
- "Many small rows, one call each" → **batch rows per request** (Exam 1 · Q18).
- "Retry without duplicates" + Storage Write API → **committed stream + offsets** (Exam 5 · Q19).
- "Permission error running a query" → **Job User + Data Viewer** at the right scopes (Exam 1 · Q55).
- "Stream + windows/counts + analytics" → **Pub/Sub → Dataflow → BigQuery** (Exam 6 · Q94), (Exam 3 · Q23).

### Traps
- Multithreading single-row inserts is a distractor: fewer, bigger requests win (Exam 1 · Q18).
- Building your own dedup layer when Dataflow or the Write API already gives exactly-once (Exam 3 · Q23), (Exam 5 · Q19).

---

## 5. Pub/Sub messaging patterns

### Key facts
- **The subscription is the unit of delivery.** Each subscription gets a copy of every message. Subscribers attached to the **same** subscription **share** the messages.
- **Competing consumers:** a pool of identical audit workers uses **one shared topic + one pull subscription**. A subscription per worker duplicates every message, and a topic per publisher makes consumers listen to many topics. **Pull** lets each worker start retrieval and **cap outstanding messages (flow control)** (Exam 2 · Q22), (Exam 6 · Q91).
- **Fan-out:** independent consumers that each need every message get **one subscription each** (Exam 6 · Q100).
- **Timestamped stock prices, subscriber keeps the newest:** **pull subscription with ordering and exactly-once both disabled**. The timestamp check already discards stale or duplicate updates, and pull (StreamingPull) gives throughput, low latency and flow control. **Exactly-once delivery is pull-only**, so "push + exactly-once" is impossible (Exam 5 · Q7).
- **When the stem demands per-symbol order:** enable **message ordering on a pull subscription** and have publishers set the **symbol as the ordering key**. Different keys are still processed independently (Exam 5 · Q12).
- **Don't lose email requests when a function returns 500s:** **publish each request to Pub/Sub** and let the function consume it, through a **Pub/Sub trigger with retries enabled** (Exam 5 · Q13) or an **authenticated push subscription** (Exam 6 · Q56). Messages persist until acknowledged. One-second caller retries, a nine-minute timeout or a Memorystore hand-off don't add durability.
- **Each message to Cloud Storage and BigQuery, Cloud Run does both writes, fewest resources:** **one topic, one push subscription, one Cloud Run service** that writes both destinations and returns success only after both succeed. A push subscription has one endpoint, and two subscriptions plus two services is more to operate. Make both writes **idempotent**, because a failure on the second write causes redelivery (Exam 6 · Q105).
- **Coordinating multi-step processing (resize → crop → watermark) with visible runs:** **Workflows**, which logs executions to **Cloud Logging**. Managed Service for Apache Airflow (formerly Cloud Composer) plus Managed Service for Apache Spark (formerly Dataproc) is big-data tooling, Cloud Build is CI/CD, and Apigee exposes APIs (Exam 5 · Q41).

### Subscription design selector

| Goal | Topology | Source |
|---|---|---|
| N identical workers share the load | 1 topic, **1 pull subscription** | (Exam 2 · Q22), (Exam 6 · Q91) |
| N different consumers each get everything | 1 topic, **N subscriptions** | (Exam 6 · Q100) |
| Latest value per entity, messages carry timestamps | **Pull**, ordering and exactly-once **off** | (Exam 5 · Q7) |
| Strict order per entity required | Pull + **ordering key** = entity ID | (Exam 5 · Q12) |
| Durable hand-off to a flaky consumer | **Publish to Pub/Sub**, trigger or push with retries | (Exam 5 · Q13), (Exam 6 · Q56) |
| Two destinations, one service, fewest resources | 1 topic, **1 push sub**, 1 service writes both | (Exam 6 · Q105) |

### Decision rules
- "Share the processing workload", "workers pull", "cap unacknowledged messages" → **one pull subscription** for the pool (Exam 2 · Q22), (Exam 6 · Q91).
- Message has a timestamp or version → let the consumer drop stale ones; **no ordering**. Stem explicitly asks for order → **ordering key** (Exam 5 · Q7), (Exam 5 · Q12).
- "Minimize lost requests" → **Pub/Sub between producer and consumer** (Exam 5 · Q13), (Exam 6 · Q56).
- "Minimize resources" vs "independent retry per destination": the first favors one service writing both, the second favors two subscriptions (Exam 6 · Q105).

### Traps
- Push + exactly-once doesn't exist (Exam 5 · Q7).
- A separate pull subscription per worker sends every message to every worker (Exam 2 · Q22), (Exam 6 · Q91).
- "One push subscription delivering to two services" isn't possible: one push subscription, one endpoint (Exam 6 · Q105).

---

## 6. Calling Google Cloud APIs: enabling, client options and efficient requests

### Key facts
- **Enable the service first.** Every Google Cloud API must be enabled in the project that makes the call (`gcloud services enable sqladmin.googleapis.com`, or the console API Library). For cross-project setups, check the **caller's project** too (Exam 6 · Q22).
- **Ways to call an API**, in Google's order of preference:
  - **Cloud Client Libraries**: idiomatic, handle auth (ADC), retries, pagination and, for services like Spanner, gRPC sessions. The recommended default (Exam 3 · Q47).
  - **Google API Client Libraries**: older, generated REST wrappers. Use only when no Cloud Client Library exists.
  - **REST** directly: for languages without libraries; you add the OAuth token and retries yourself (Exam 6 · Q92).
  - **gRPC**: binary Protocol Buffers over HTTP/2, lower latency and streaming. Cloud Client Libraries use it under the hood where available.
  - **API Explorer** (the "Try this API" panel in the reference docs): run a method from the browser to learn its request and response shape. It's for exploration, not production.
  - **gcloud CLI** for scripts: list commands accept **`--filter`** (and `--format`), so filtering happens at the source instead of in your code. Data-plane clients (HBase, Redis, MySQL) are for data, not inventory (Exam 3 · Q7).
- **Restrict returned data (partial response):** the **`fields`** parameter (a field mask) returns only what you name, like `fields=size,contentType`. Update methods take an **`updateMask`** so only listed fields change (Exam 3 · Q57).
- **Paginate:** list methods return a page plus a **`nextPageToken`**; send it back as `pageToken`. In Firestore/Datastore queries, the same idea is a **cursor**. Offsets re-read skipped data (Exam 4 · Q35), (Exam 4 · Q56).
- **Batch:** send many items in one call where the API supports it (BigQuery `insertAll` with many rows, Pub/Sub publisher batching, the JSON API's HTTP batch endpoint that bundles up to 100 calls). Fewer round trips beat more parallel tiny calls (Exam 1 · Q18).
- **Cache results:** reuse values that don't change during an instance's life. Read the project ID and region from the metadata server **once at startup and cache them in memory** (Exam 3 · Q50). For API responses, use **ETags** (`If-None-Match` returns `304 Not Modified`) and short-TTL caches such as Memorystore for hot reads.
- **Reaching Google APIs without an external IP:** enable **Private Google Access on the subnet**. Carrier Peering connects on-premises networks to Google, VPC Peering connects VPCs, and Shared VPC shares subnets. None of them give a VM API access (Exam 2 · Q37), (Exam 6 · Q86).

### API-call techniques

| Exam guide topic | Technique | Source |
|---|---|---|
| Enabling services | `gcloud services enable` in the calling project | (Exam 6 · Q22) |
| Client choice | Cloud Client Library > Google API Client Library > raw REST | (Exam 3 · Q47), (Exam 6 · Q92) |
| Restricting return data | `fields` partial response | (Exam 3 · Q57) |
| Paginating | page tokens / cursors | (Exam 4 · Q35), (Exam 4 · Q56) |
| Batching | many rows/items per request | (Exam 1 · Q18) |
| Caching | cache stable values in memory, ETags | (Exam 3 · Q50) |
| Filtering lists | `gcloud ... list --filter` | (Exam 3 · Q7) |
| Handling errors | exponential backoff (lesson 7) | (Exam 1 · Q16) |

### Decision rules
- "Minimize code you maintain" when calling a service → **Cloud Client Library** (Exam 3 · Q47).
- "Filter in Google Cloud CLI syntax" → pass it to **`--filter`**, don't reimplement it (Exam 3 · Q7).
- "Only these properties", "minimize payload" → **`fields`** (Exam 3 · Q57).
- "No external IP" + "Google API" → **Private Google Access** (Exam 2 · Q37), (Exam 6 · Q86).

### Traps
- Peering and Shared VPC sound like connectivity fixes but don't reach Google APIs (Exam 2 · Q37), (Exam 6 · Q86).
- A custom gRPC client "for performance" is more code, not more speed, than the official library (Exam 3 · Q47).
- An enablement error is not an IAM error: granting another role won't fix it (Exam 6 · Q22).

---

## 7. Error handling: retries, exponential backoff and quotas

### Key facts
- **Retryable errors:** HTTP **408, 429** and **5xx** (500, 502, 503, 504) are usually transient. 4xx errors like 400, 401, 403 and 404 are not: fix the request or the permissions.
- **Truncated exponential backoff with jitter** is Google's recommended retry strategy: wait 1 s, 2 s, 4 s … (plus random jitter) up to a maximum delay and a maximum number of attempts. Only retry **idempotent** operations, or make them idempotent (Exam 2 · Q21).
- **429 Too Many Requests at peak:** **retry with truncated exponential backoff**. Cache-Control metadata, a multi-regional storage class or a quota request don't fix the immediate throttling (Exam 1 · Q16).
- **Tenfold jump in 429s after going viral:** **exponential backoff on 429** recovers now and stays stable later. Moving media to Firestore, trimming calls alone, or a home-made concurrency cap don't fit (Exam 5 · Q28).
- **504 on uploads, user still in the flow:** bounded exponential backoff, ideally the **client library's own retry settings**. A fixed one-second delay, a Retry button or a ten-minute queue are the distractors (Exam 3 · Q25).
- **503 and the app gives up:** **increase the delay between retries up to an attempt limit**. Constant or decreasing delays and batch retries at a threshold are wrong (Exam 2 · Q21).
- **Backoff vs ramp-up vs quota:** backoff handles transient throttling; a **gradual ramp-up** handles a cold bucket hit suddenly (Exam 1 · Q31); a **quota increase** helps only when you hit a real, raisable project quota and have time before the next surge (Exam 5 · Q20).

### Decision rules
- Any 429/5xx from a Google API → **exponential backoff** (Exam 1 · Q16), (Exam 2 · Q21), (Exam 3 · Q25), (Exam 5 · Q28).
- "Fixed delay" is always a distractor when backoff is offered (Exam 3 · Q25), (Exam 5 · Q20).
- Quota confirmed + surge planned → **quota increase + backoff** (Exam 5 · Q20).

### Traps
- Retrying "every second" from every caller makes overload worse (Exam 2 · Q21).
- Pushing the retry onto the user (a Retry button) fails "recover automatically" (Exam 3 · Q25).
- Spreading load across many buckets isn't the fix for a ramp-up problem (Exam 1 · Q31).

---

## 8. Service accounts and credentials for API calls

### Key facts
- **Code runs as a service account.** On Compute Engine, Cloud Run and GKE, client libraries use **Application Default Credentials (ADC)**, which pick up the attached service account. No key files.
- **Metadata server:** `http://metadata.google.internal/computeMetadata/v1/...` with the header **`Metadata-Flavor: Google`**. It returns project ID, region, custom instance metadata and access tokens.
  - **No client library for your language:** get an **OAuth 2.0 access token from the metadata server** and send it as `Authorization: Bearer TOKEN`. API keys don't carry a service-account identity, and a token saved at startup expires (Exam 6 · Q92).
  - **Project ID and region on Cloud Run:** query the metadata server and **cache** the values. Environment variables need per-deployment config, and Cloud Asset Inventory is slow and indirect (Exam 3 · Q50).
  - **Golden image, per-environment config:** set custom instance metadata (`DATABASE`) when you create the VM and **read it from the metadata server**. Metadata isn't exposed as an environment variable, and one image per environment defeats the golden image (Exam 2 · Q33).
- **GKE workloads:** **Workload Identity Federation for GKE** links the Pod's Kubernetes ServiceAccount to an IAM service account. Short-lived tokens renew automatically through the client libraries, so there are no keys and almost no code change (Exam 2 · Q31), (Exam 3 · Q49). Keys in Secrets, KMS, Vault or source code are all distractors.
- **Local tools acting as a service account (Terraform):** `gcloud auth application-default login --impersonate-service-account SA_EMAIL`. Your user needs **`roles/iam.serviceAccountTokenCreator`** on the account. JSON keys on a laptop or in Vault are what Google tells you to avoid (Exam 3 · Q56).
- **Acting on a user's own data (their Google Drive):** a **web-application OAuth client ID** requesting a narrow scope like **`drive.file`**, giving a per-user access token after consent. Service accounts aren't the user, and **domain-wide delegation** covers one Workspace domain only and is far too broad (Exam 6 · Q93).
- **Service-to-service invocation:** run the caller as a **dedicated service account** and grant it **Cloud Run Invoker** on the target (Cloud Run functions run on a Cloud Run service). Viewer can't invoke, IAP is for users, and an OAuth client ID is for user consent (Exam 2 · Q50).
- **Least privilege at the right scope:** grant roles on the **resource** (bucket, dataset, service) where you can, and to a **dedicated** account, not a default one (Exam 4 · Q50), (Exam 1 · Q55).

### Credential options compared

| Option | Verdict | Source |
|---|---|---|
| Attached service account + ADC | ✅ Default answer | (Exam 6 · Q92) |
| Metadata-server token for raw REST | ✅ | (Exam 6 · Q92) |
| Workload Identity Federation for GKE | ✅ GKE | (Exam 2 · Q31), (Exam 3 · Q49) |
| Impersonated ADC for local tools | ✅ Laptops, Terraform | (Exam 3 · Q56) |
| OAuth client ID + narrow scope | ✅ User's data | (Exam 6 · Q93) |
| JSON key (Secret, Vault, laptop, code) | ❌ | (Exam 3 · Q49), (Exam 3 · Q56) |
| API key as identity | ❌ | (Exam 6 · Q92) |
| Domain-wide delegation for consumer users | ❌ | (Exam 6 · Q93) |

### Decision rules
- GKE + Google API → **Workload Identity Federation for GKE** (Exam 2 · Q31), (Exam 3 · Q49).
- "On behalf of the signed-in user" → **OAuth client ID + scope** (Exam 6 · Q93).
- "Only approved services may invoke" → **Invoker role** on the target for the caller's account (Exam 2 · Q50).
- Runtime facts (project, region, per-VM config) → **metadata server** (Exam 3 · Q50), (Exam 2 · Q33).

### Traps
- Anything with a service account **key**, however well stored, is a distractor (Exam 3 · Q49), (Exam 3 · Q56).
- `gcloud auth application-default login` with your own user skips the required deployment identity (Exam 3 · Q56).
- "Viewer" can't invoke (Exam 2 · Q50).

---

## 9. Getting logs into Cloud Logging

### Key facts
- **Cloud Run:** anything written to **stdout or stderr** goes to Cloud Logging. Point the existing logger at the standard streams; no client library, cron copy or public log URL needed (Exam 6 · Q85).
- **GKE:** with workload logging on, the managed agent collects container stdout/stderr. Write **one JSON object per line** and each line becomes a **structured entry** (`jsonPayload`) whose fields you can filter and index (Exam 4 · Q46), (Exam 6 · Q65), (Exam 6 · Q2). CSV stays a text payload, and a separate Fluent Bit agent, a sidecar or the Logging API are more setup.
- **Standardize logs across GKE services and make them easy to analyze:** **single-line JSON on stdout** plus an **aggregated Cloud Logging sink to BigQuery** for SQL (Exam 2 · Q20).
- **Compute Engine:** install the **Ops Agent** and configure it to collect the app's files. It replaces the legacy logging (fluentd) and monitoring (collectd) agents (Exam 1 · Q15), (Exam 2 · Q26). After installing it, the first step is a **custom `files` receiver** for the app's log file. Error Reporting, full API access and sinks don't identify the file (Exam 1 · Q23).
- **Third-party node-level logging agent on GKE:** deploy it as a **DaemonSet**, which runs one Pod per node, including new and replaced nodes. A Deployment doesn't follow nodes, and SSH installs don't survive node replacement (Exam 3 · Q30).

### Collection selector

| Platform | Least-effort path | Source |
|---|---|---|
| Cloud Run | stdout/stderr | (Exam 6 · Q85) |
| GKE, need fields | single-line JSON on stdout | (Exam 4 · Q46), (Exam 6 · Q65), (Exam 6 · Q2) |
| GKE, standardize + analyze | JSON stdout + sink to BigQuery | (Exam 2 · Q20) |
| Compute Engine log files | Ops Agent + files receiver | (Exam 1 · Q15), (Exam 2 · Q26), (Exam 1 · Q23) |
| Third-party agent on every GKE node | DaemonSet | (Exam 3 · Q30) |

### Decision rules
- "Least setup", "existing logger" → change the **format or destination of the existing logger**, not the library (Exam 6 · Q85), (Exam 6 · Q65).
- "Fields you can filter or index" → **JSON**, not CSV or plain text (Exam 4 · Q46), (Exam 6 · Q2).
- "Without modifying the code" on a VM → **Ops Agent** (Exam 1 · Q15).

### Traps
- The Cloud Logging client library works, but it's more code than stdout (Exam 6 · Q85), (Exam 4 · Q46).
- Writing to `/var/log` or naming a directory in VM metadata doesn't ship logs (Exam 1 · Q15).
- Syslog piping, daily cron uploads and the collectd agent (Exam 2 · Q26).
- OpenTelemetry or Managed Service for Prometheus don't structure log entries (Exam 6 · Q2).

---

## 10. Querying, routing and analyzing logs

### Key facts
- **Query across clusters:** Cloud Logging aggregates container logs from every cluster. Use **`gcloud logging read FILTER`** or Logs Explorer. `kubectl logs` is one cluster at a time, and `journalctl` reads node logs, not container stdout (Exam 1 · Q41).
- **Filter by monitored resource and labels:** for "every container on these nodes", filter `resource.type="k8s_container"`, the node-name label with the regex operator **`=~`**, and `log_id("stdout")`. `k8s_node` is the node's own logs, and a job-name label misses other containers (Exam 6 · Q38).
- **Log-based metrics:** a **counter** metric counts matching entries. Match a path family with a **prefix or regex** on the real field (`jsonPayload.path =~ "^/api/alpha/"`). In a substring match, `*` is a literal character. Exporting and counting yourself is extra work (Exam 1 · Q40).
- **Sinks (Log Router):** each sink evaluates every entry independently, so a **new filtered sink** adds a copy without changing existing routing. Destinations: log buckets (including in another project), BigQuery, Cloud Storage, Pub/Sub.
  - **Copy selected logs to a restricted security project:** a **user-defined log bucket in the security project** + a **filtered sink** in the app project. `_Required` can't be copied by a job, and changing `_Default` stops local storage (Exam 4 · Q39).
  - **Near-real-time push to a third-party HTTPS endpoint:** **sink → Pub/Sub topic → push subscription** to the endpoint (Exam 3 · Q48).
  - **Several independent analyses, each needing every entry:** **sink → one topic, one subscription per process** (Exam 6 · Q100).
  - **Per-second request statistics with analytics disabled on the bucket:** **sink → BigQuery**, then `GROUP BY TIMESTAMP_TRUNC(timestamp, SECOND)`. With analytics allowed, Log Analytics (shown in the console as Observability Analytics) runs SQL on an upgraded bucket directly. Histograms and summary charts can't compute per-second statistics (Exam 6 · Q3).
- **Compare logs with Prometheus metrics, alert fast and cheaply:** send Prometheus metrics through **Google Cloud Managed Service for Prometheus**, create **log-based metrics**, and alert in **Cloud Monitoring**. BigQuery or Bigtable exports add cost and delay (Exam 2 · Q51).

### Sink destination selector

| Need | Destination | Source |
|---|---|---|
| SQL analytics | BigQuery | (Exam 2 · Q20), (Exam 6 · Q3) |
| Real-time push to an external endpoint | Pub/Sub + push subscription | (Exam 3 · Q48) |
| Several real-time consumers | Pub/Sub + one subscription each | (Exam 6 · Q100) |
| Restricted copy in another project | Log bucket in that project | (Exam 4 · Q39) |
| Count or alert on matching entries | Log-based metric (no sink) | (Exam 1 · Q40), (Exam 2 · Q51) |

### Decision rules
- "Count log entries" → **log-based counter metric** (Exam 1 · Q40).
- "Send a copy" → **add a sink**, don't modify `_Default` (Exam 4 · Q39).
- "As they arrive", "near real time" → **Pub/Sub sink**, not Cloud Storage files or API polling (Exam 3 · Q48), (Exam 6 · Q100).

### Traps
- Polling the Logging API with a scheduled function doesn't scale (Exam 3 · Q48), (Exam 6 · Q100).
- Cloud Storage sinks are batch files, not real time (Exam 3 · Q48).
- `resource.type="k8s_node"` for container stdout (Exam 6 · Q38).

---

## 11. Metrics, alerting and hybrid monitoring

### Key facts
- **Alerting = Cloud Monitoring alerting policy + notification channel.** It's the minimal-development answer for degraded performance, an error-rate threshold or a memory range. Scheduled functions, Composer/Airflow jobs, console refreshes and `kubectl top` scripts are all distractors (Exam 1 · Q26), (Exam 4 · Q32), (Exam 5 · Q8).
  - **More than 15% of requests return 500:** a **ratio** condition (500 count ÷ all requests) over the window (Exam 4 · Q32).
  - **GKE memory below 20% or above 80% of limits:** a metric-threshold policy on **container memory limit utilization** (Exam 5 · Q8).
- **Users can't reach the app behind a load balancer:** **uptime checks** with an alerting policy. LB and MIG health checks steer traffic and autoheal but don't alert, and smoke tests check behavior (Exam 1 · Q29).
- **Process absent for 5 minutes, agent installed, app can't change:** a **process-health** condition (matching process count below 1 for 5 minutes). Metric absence needs a metric the app itself emits (Exam 1 · Q5).
- **Process memory on a VM:** install the **Ops Agent** first; it reports per-process metrics like `processes/rss_usage`. Hypervisor metrics don't include guest memory (Exam 1 · Q42).
- **BigQuery query runtimes:** the built-in **`query/execution_times`** metric in Cloud Monitoring. Trace doesn't see inside BigQuery, and slot usage isn't duration (Exam 1 · Q44).
- **Legacy on-premises monitoring alerts too late for cloud apps:** collect with Cloud Logging and Cloud Monitoring, **evaluate alerts in Google Cloud**, and forward logs or incident notifications to the existing platform. No big-bang replacement, and the Ops Agent alone doesn't change who detects incidents (Exam 1 · Q1), (Exam 2 · Q59).
- **Cloud Run fails only under heavy load:** compare the **instance count with the configured maximum instances** and raise it if it's the limit. Minimum instances help cold starts, not peak capacity (Exam 5 · Q33).

### Signal selector

| Question asks | Answer | Source |
|---|---|---|
| "Is it reachable from outside?" | Uptime check | (Exam 1 · Q29) |
| "Has this process stopped?" | Process-health condition | (Exam 1 · Q5) |
| "Error rate above X%" | Ratio alerting policy | (Exam 4 · Q32) |
| "Memory outside a range" | Metric-threshold policy | (Exam 5 · Q8) |
| "Degraded performance, minimal dev" | Cloud Monitoring alerting | (Exam 1 · Q26) |
| "Process memory on a VM" | Ops Agent | (Exam 1 · Q42) |
| "BigQuery query duration" | `query/execution_times` | (Exam 1 · Q44) |
| "Keep the old monitoring tool" | Alert in Google Cloud, forward | (Exam 1 · Q1), (Exam 2 · Q59) |
| "Fails only at peak load" | Check max instances | (Exam 5 · Q33) |

### Decision rules
- "Minimal custom development" → **native alerting policy**, never a scheduled function (Exam 1 · Q26), (Exam 4 · Q32), (Exam 5 · Q8).
- "Cannot modify the app" → agent-based metrics (Ops Agent, process health) (Exam 1 · Q5), (Exam 1 · Q42).

### Traps
- Error Reporting captures exceptions; it isn't a resource-alerting tool (Exam 1 · Q26).
- Pub/Sub and Cloud Run functions don't "monitor resources" (Exam 1 · Q26).
- Returning traffic on-premises for an A/B test doesn't fix late alerts (Exam 1 · Q1), (Exam 2 · Q59).

---

## 12. Error Reporting, live debugging and AI-assisted troubleshooting

### Key facts
- **Error Reporting** reads errors from Cloud Logging and **groups them by stack trace**. An entry is recognized only if it has a **stack trace** (or the Error Reporting structured format). On Cloud Run, log exceptions to **stderr** (Exam 5 · Q59).
- **Exceptions show as one-line text and never reach Error Reporting:** log the **full stack trace to stderr in a single entry**. `System.out.println(exception)` prints only the message, bucket region doesn't matter, and the Monitoring client library is unrelated (Exam 6 · Q99).
- **Day-busy, night-idle containerized service with Error Reporting:** **Cloud Run** (scales to zero) + errors to **stderr**. GKE Autopilot costs more for this pattern, and Cloud Storage isn't an Error Reporting source (Exam 5 · Q59).
- **Live debugging (legacy):** **logpoints** add log output at a source line on every execution without redeploying; **snapshots** capture variables once. **Cloud Debugger** shut down in May 2023 and the open-source **Snapshot Debugger** is archived, so these appear only as historical or self-maintained scenarios (Exam 1 · Q21), (Exam 3 · Q43). Today, use structured logs, Trace and Profiler.
- **`CrashLoopBackOff`:** read the crashed container's logs with **`kubectl logs POD --previous`** first. IAM, egress logs and `exec` into a restarting container come later or don't work (Exam 5 · Q24).
- **AI-assisted observability** (no bank questions yet, from Google docs): **Gemini Cloud Assist** in the console.
  - In **Logs Explorer**, *Investigate/Explain log* sends an entry to Gemini, which summarizes it and, for errors, lists likely causes and fixes.
  - **Gemini Cloud Assist investigations** run root-cause analysis across logs, metrics, errors, Cloud Asset Inventory and App Hub, started from Logs Explorer, an alert or the chat panel. The result is probable causes and recommended next steps, which can be attached to a support case.
  - Gemini can also help write **Logging queries, SQL for Log Analytics and PromQL** in Cloud Monitoring. Treat its output as a hypothesis to verify, not a fix to apply blindly.

### Decision rules
- Errors missing from Error Reporting → **stack trace + stderr** (Exam 6 · Q99), (Exam 5 · Q59).
- "Repeated observations at a line, no redeploy" → logpoint (legacy) (Exam 1 · Q21), (Exam 3 · Q43).
- Pod restarting → **logs of the previous container** (Exam 5 · Q24).
- "AI-assisted", "summarize this error", "probable root cause" → **Gemini Cloud Assist** (investigations).

### Traps
- Snapshot vs logpoint: a snapshot fires once; "repeatedly over 12 hours" means logpoint (Exam 3 · Q43).
- Trace and Monitoring show latency and health, not variable values (Exam 1 · Q21).

---

## 13. Distributed tracing, trace context and load tests

### Key facts
- **Trace = one request across services; span = one timed operation.** Spans share a **trace ID** that travels in a header between services: W3C **`traceparent`** (current) or Google's legacy **`X-Cloud-Trace-Context`**. Without propagation, each service starts its own trace and the request can't be followed.
- **Instrument with OpenTelemetry** and export to **Cloud Trace**; find slow requests in **Trace Explorer** (the old Analysis reports page was removed in 2025). Metrics dashboards, stdout path logs and tcpdump don't show per-request timing across services (Exam 4 · Q48), (Exam 6 · Q62).
- **App with no telemetry, slow calls to third-party APIs:** add the **OpenTelemetry SDK** and instrument request handlers **and outbound calls**. Forwarding `X-Cloud-Trace-Context` only links existing spans, and the Ops Agent or Prometheus don't see per-call time (Exam 6 · Q53).
- **Force one request to be traced:** send a valid **`traceparent` with the sampled flag `01`** when the app uses a parent-based sampler. Repeating requests, waiting, or adding attributes don't guarantee sampling (Exam 4 · Q8).
- **Spans across cloud providers:** a **Zipkin collector** forwarding to Cloud Trace, with Cloud Trace for analysis. OpenTelemetry is the current path. Profiler, Debugger and Fluentd don't produce request spans (Exam 2 · Q7, see ⚠️).
- **Read the trace:** four sequential 30 ms calls inside a 133 ms request, with all inputs known up front → **make the calls in parallel**. A bigger instance or SSD doesn't shorten waiting (Exam 1 · Q53).
- **Load tests:** trace the requests from the load-test clients to see which hop slows under load (Exam 5 · Q39). Run a **distributed load-testing framework (Locust, JMeter) on GKE**, scale the worker Pods, and give their egress **several source IPs**. cURL on instance groups and containers in Cloud Shell don't scale (Exam 4 · Q49).

### Decision rules
- "Which operation across services is slow" → **OpenTelemetry → Cloud Trace** (Exam 4 · Q48), (Exam 6 · Q62), (Exam 5 · Q39).
- "No metrics yet" + slow external calls → **instrument with OpenTelemetry** (Exam 6 · Q53).
- "Capture this one request" → **sampled `traceparent`** (Exam 4 · Q8).
- Sequential independent calls in a trace → **parallelize** (Exam 1 · Q53).

### Traps
- Header propagation alone doesn't create telemetry (Exam 6 · Q53).
- Elapsed-time headers in responses or log-based heatmaps are home-made tracing (Exam 5 · Q39).
- Trace measures latency, not CPU or memory per function (that's Profiler) (Exam 4 · Q48).

---

## 14. Profiling with Cloud Profiler

### Key facts
- **Cloud Profiler** samples running code in production with low overhead and shows **flame graphs** per function. Profile types: **CPU time**, **wall time** (includes waiting), **heap** (memory in use) and allocations, depending on the language.
- Enabling it: add the Profiler package (Go, Node.js, Python) and start the agent, or add the agent to the JVM startup flags for Java. Very few code changes (Exam 6 · Q87), (Exam 5 · Q10).
- **Which functions burn CPU and heap in a Go service on GKE:** **Cloud Profiler CPU and heap profiles** (Exam 4 · Q18), (Exam 5 · Q10). High CPU during quiet periods: Profiler **CPU-time flame graphs** from those periods (Exam 4 · Q6).
- **Java service: which methods use CPU and where elapsed time goes:** **CPU-time and wall-time profiles** (Exam 3 · Q54).
- **Fast locally, slow on Compute Engine:** profile where the slowdown happens; **Profiler first**, before a support case, timing logs or Debugger snapshots (Exam 1 · Q54), (Exam 6 · Q87).

### Profiler vs the other tools

| Stem asks | Tool | Source |
|---|---|---|
| "Which functions use the most CPU / memory?" | **Profiler** | (Exam 4 · Q6), (Exam 4 · Q18), (Exam 5 · Q10) |
| "CPU time and elapsed (wall) time per method" | **Profiler** | (Exam 3 · Q54) |
| "Slower deployed than locally" | **Profiler** | (Exam 1 · Q54), (Exam 6 · Q87) |
| "Which request or service hop is slow?" | **Trace** | (Exam 4 · Q48) |
| "Group exceptions" | **Error Reporting** | (Exam 6 · Q99) |

### Decision rules
- "Function", "method", "call path", "CPU", "heap", "flame graph" → **Profiler** (Exam 4 · Q18), (Exam 3 · Q54).

### Traps
- SSH + `top` shows processes, not functions; a CPU dashboard confirms what you already know (Exam 4 · Q6).
- Log timestamp scripts and per-call log lines are manual and imprecise (Exam 4 · Q18), (Exam 5 · Q10).
- OpenTelemetry traces show span latency, not CPU per function (Exam 5 · Q10), (Exam 3 · Q54).

---

## 15. Troubleshooting Compute Engine VMs and GKE clusters

### Key facts
- **VM running but SSH fails:** read the **serial port output** first (console, `gcloud compute instances get-serial-port-output`, or API). Don't reboot, delete or snapshot first: diagnose before you destroy (Exam 1 · Q60).
- **Custom (Packer) image won't boot:** inspect the VM's **serial port output** for boot errors, and the **Cloud Audit Logs** record of the serial-port access. Rebuilding or exporting the disk comes later (Exam 2 · Q39).
- **Guest OS doesn't finish booting (choose two):** check for a **full boot disk** and a **corrupted file system**. Firewall rules, dropped packets and another SSH user assume the OS is up (Exam 2 · Q60).
- **Typo in a boot config file, VM stuck in emergency mode:** enable the **interactive serial console** and fix the file from the recovery shell. SSH, scp and RDP need networking (Exam 3 · Q27).
- **`kubectl` times out after `get-credentials` succeeded:** Cloud Shell's **outgoing IP isn't in the cluster's authorized networks**. An RBAC denial returns an error, not a timeout, and node firewall rules don't apply to the control plane (Exam 4 · Q2).
- **`CrashLoopBackOff`:** `kubectl logs POD --previous` (Exam 5 · Q24).
- **Node-level agents:** DaemonSet (Exam 3 · Q30).
- **Know about GKE upgrades and security bulletins:** **cluster notifications to Pub/Sub**. Polling the API, release-note queries and RSS digests aren't tied to your clusters (Exam 4 · Q54).
- **Serverless app returns 502 because Redis is unreachable:** connector in the **wrong region** (Exam 2 · Q48) or a removed **egress firewall allow rule** (Exam 6 · Q88).

### Symptom → first check

| Symptom | First check | Source |
|---|---|---|
| VM running, SSH dead | Serial port output | (Exam 1 · Q60) |
| New image won't boot | Serial port output + audit logs | (Exam 2 · Q39) |
| OS never finishes booting | Disk full, file system corrupt | (Exam 2 · Q60) |
| Emergency mode, need to edit a file | Interactive serial console | (Exam 3 · Q27) |
| `kubectl` timeout | Authorized networks | (Exam 4 · Q2) |
| `CrashLoopBackOff` | `kubectl logs --previous` | (Exam 5 · Q24) |
| Want upgrade/bulletin alerts | Cluster notifications → Pub/Sub | (Exam 4 · Q54) |
| 502, Redis timeout from serverless | Connector region, firewall | (Exam 2 · Q48), (Exam 6 · Q88) |

### Decision rules
- No SSH or no boot → **serial port** (read it, or the interactive console to fix) (Exam 1 · Q60), (Exam 2 · Q39), (Exam 3 · Q27).
- Timeout = network path; error message = permission (Exam 4 · Q2).

### Traps
- Rebooting or recreating a VM destroys the evidence (Exam 1 · Q60).
- "Cloud Shell must be in the same VPC" for an external endpoint (Exam 4 · Q2).

---

## 16. Resolving issues through safe releases and access fixes

### Key facts
- **Fast rollback after full cutover without waiting for Pods:** **blue-green**. The old version stays deployed, so rollback is a routing change (Exam 2 · Q55).
- **Cloud Run regression risk at the same endpoint:** deploy a **new revision with a small traffic share** and raise it in stages; roll back by moving traffic to the stable revision. A separate service behind a load balancer is more to manage (Exam 6 · Q28).
- **Urgent patch for a large MIG without losing capacity:** set **`maxSurge` to 100%** (with `maxUnavailable` 0) so a full set of new VMs starts in parallel. Raising `maxUnavailable` cuts capacity, and opportunistic mode waits for other events (Exam 3 · Q32).
- **Block untested images on Cloud Run:** **Binary Authorization** with an attestation created after tests pass. A tagged no-traffic revision tests but doesn't enforce, and provenance alone doesn't block deployment (Exam 5 · Q25).
- **Backward-incompatible API version on GKE behind one hostname:** **Ingress path rules** route the old URLs to the current Service and the new URLs to a new Service (Exam 3 · Q45).
- **C++ service with custom libraries, no servers or cluster:** build a **custom container with Cloud Build** and deploy it to **Cloud Run**. Cloud Run functions use managed language runtimes (Exam 4 · Q57).
- **Sign-in in front of an app without building it:** **IAP** with `roles/iap.httpsResourceAccessor` (not `tunnelResourceAccessor`, which is for TCP/SSH) and Cloud Run for hosting (Exam 5 · Q26). Behind a global external Application Load Balancer on GKE: **IAP on the backend service + Google-managed certificate** (Exam 6 · Q55).
- **Another team needs write access only in its own namespace:** a Kubernetes **`RoleBinding`** in that namespace to the built-in `admin` ClusterRole. Project-level IAM Editor gives write access to every namespace (Exam 4 · Q1).

### Decision rules
- "Roll back instantly after full cutover" → **blue-green**; "limit impact first" → **canary / revision traffic split** (Exam 2 · Q55), (Exam 6 · Q28).
- "As fast as possible without reducing capacity" + spare quota → **`maxSurge` 100%** (Exam 3 · Q32).
- "Reject images that haven't passed tests" → **Binary Authorization** (Exam 5 · Q25).
- "Users must sign in, no sign-in code" → **IAP** (Exam 5 · Q26), (Exam 6 · Q55).

### Traps
- Rolling updates and canaries need replacement Pods to scale back up on rollback (Exam 2 · Q55).
- cert-manager and NGINX auth are self-managed when a managed option exists (Exam 6 · Q55).
- Basic IAM roles to scope Kubernetes access (Exam 4 · Q1).

---

## ⚠️ Questionable answers

| Item | Issue |
|---|---|
| **(Exam 2 · Q7)** | Keys a **Zipkin collector** forwarding spans to Cloud Trace. That integration is legacy; **OpenTelemetry** exporting to Cloud Trace is Google's current recommendation, also for services outside Google Cloud. Choose OpenTelemetry if offered. A note was added to the explanation. |
| **(Exam 5 · Q46)** | Keys **Shared VPC** for AlloyDB across projects. It's the best of the options offered, but AlloyDB also supports **Private Service Connect**, which avoids sharing a whole network. A note was added. |
| **(Exam 1 · Q21)**, **(Exam 3 · Q43)** | Both key **logpoints**. Cloud Debugger shut down in 2023, and Snapshot Debugger is archived. The stems now frame them as historical or self-maintained tools, so the keys are right, but on today's exam prefer structured logging, Trace or Profiler when the debugger isn't stated. |
| **(Exam 6 · Q105)** | Keys **one push subscription and one Cloud Run service writing both destinations**, because the stem says "minimize the number of resources". If the stem instead stresses independent retries or decoupling per destination, two subscriptions with two services is the better design. Read the requirement. |

---

## Last-minute cheat sheet

- Database connection = **network path + IAM + DB login**. Cloud SQL private IP for VMs, **Cloud SQL Client** for the proxy (Exam 1 · Q7), (Exam 2 · Q29).
- Laptop → Cloud SQL: **Auth Proxy on localhost**; no VPC route → proxy on internal VM + **IAP TCP forwarding**; force private → **`--private-ip`** (Exam 5 · Q32), (Exam 6 · Q27), (Exam 6 · Q36).
- Python → **Cloud SQL Python Connector** (Exam 5 · Q58). Cloud Run → private IP: **Serverless VPC Access** (Exam 4 · Q37); isolated DB VPC in another project → **PSC endpoint** (Exam 6 · Q32).
- Cross-project Cloud SQL: **Admin API in both projects** (Exam 6 · Q22). >100 connections per Cloud Run instance → **proxy sidecar** (Exam 6 · Q39). AlloyDB across projects → **Shared VPC** (Exam 5 · Q46).
- Connector must be in the **same region**; check **egress firewall rules** (Exam 2 · Q48), (Exam 6 · Q88). Saturated VPN → **more tunnels + ECMP** (Exam 3 · Q37).
- Concurrent update → **transaction** (Exam 2 · Q3). Big lists → **cursor pagination** (Exam 4 · Q35), (Exam 4 · Q56). Offline mobile → **Firestore Native + `datastore.user`** (Exam 3 · Q26). Cross-device cart → **Firestore doc per account ID** (Exam 6 · Q29).
- Spanner → **Cloud Client Library** (Exam 3 · Q47). Firestore quota hit + surge coming → **quota increase + backoff** (Exam 5 · Q20). Dedup rows → **`UNION`** (Exam 1 · Q9).
- Guests fetch private files → **signed URL** (Exam 4 · Q3). App reads bucket → **public access prevention + dedicated SA** (Exam 4 · Q50). 403 naming the permission → **IAM** (Exam 3 · Q24).
- Partial metadata → **`fields`**; folder → name ending in **`/`** (Exam 3 · Q57), (Exam 3 · Q28). `gsutil cp` / **`gcloud storage cp`**; **`gsutil perfdiag -o`** (Exam 1 · Q3), (Exam 2 · Q5).
- Cold bucket spike → **ramp up**; 429/503/504 → **truncated exponential backoff** (Exam 1 · Q31), (Exam 1 · Q16), (Exam 2 · Q21), (Exam 3 · Q25), (Exam 5 · Q28).
- `insertAll` → **many rows per request**; Write API retries → **committed stream + offsets**; queries → **Job User + Data Viewer** (Exam 1 · Q18), (Exam 5 · Q19), (Exam 1 · Q55).
- Exactly-once from Pub/Sub → **Dataflow exactly-once + `PubsubIO`**; votes in windows → **Pub/Sub → Dataflow → BigQuery → Data Studio** (Exam 3 · Q23), (Exam 6 · Q94).
- Worker pool → **one shared pull subscription** (Exam 2 · Q22), (Exam 6 · Q91). Timestamped prices → **pull, ordering + exactly-once off** (Exam 5 · Q7); order required → **ordering key** (Exam 5 · Q12).
- Don't lose emails → **Pub/Sub in front of the function** (Exam 5 · Q13), (Exam 6 · Q56). Two writes, fewest resources → **one push sub, one service** (Exam 6 · Q105). Multi-step image processing → **Workflows + Cloud Logging** (Exam 5 · Q41).
- `gcloud ... list --filter` (Exam 3 · Q7). No external IP → **Private Google Access** (Exam 2 · Q37), (Exam 6 · Q86).
- No client library → **metadata-server token as Bearer** (Exam 6 · Q92). Project/region → **metadata server, cached** (Exam 3 · Q50). Per-env config on a golden image → **custom metadata** (Exam 2 · Q33).
- GKE → **Workload Identity Federation for GKE** (Exam 2 · Q31), (Exam 3 · Q49). Terraform as an SA → **impersonated ADC** (Exam 3 · Q56). User's Drive → **OAuth client + `drive.file`** (Exam 6 · Q93). Service-to-service → **Invoker** (Exam 2 · Q50).
- Logs: Cloud Run → **stdout/stderr** (Exam 6 · Q85); GKE fields → **single-line JSON** (Exam 4 · Q46), (Exam 6 · Q65), (Exam 6 · Q2), (Exam 2 · Q20); VM files → **Ops Agent + files receiver** (Exam 1 · Q15), (Exam 2 · Q26), (Exam 1 · Q23); node agent → **DaemonSet** (Exam 3 · Q30).
- All clusters → **`gcloud logging read`**; filter by node label with **`=~`** (Exam 1 · Q41), (Exam 6 · Q38). Count entries → **log-based counter** (Exam 1 · Q40).
- Sinks: copy to security project → **log bucket there** (Exam 4 · Q39); real-time external → **Pub/Sub push** (Exam 3 · Q48); several consumers → **sub each** (Exam 6 · Q100); per-second stats, no analytics → **BigQuery** (Exam 6 · Q3). Prometheus + logs → **Managed Prometheus + log-based metrics** (Exam 2 · Q51).
- Alerts → **Cloud Monitoring policy** (Exam 1 · Q26), (Exam 4 · Q32), (Exam 5 · Q8). Unreachable → **uptime check** (Exam 1 · Q29). Process gone → **process health** (Exam 1 · Q5). VM process memory → **Ops Agent** (Exam 1 · Q42). BigQuery runtimes → **`query/execution_times`** (Exam 1 · Q44).
- Old monitoring tool too slow → **alert in Google Cloud, forward** (Exam 1 · Q1), (Exam 2 · Q59). Fails at peak → **max instances** (Exam 5 · Q33).
- Error Reporting → **full stack trace to stderr** (Exam 6 · Q99), (Exam 5 · Q59). Logpoints are legacy (Exam 1 · Q21), (Exam 3 · Q43). AI help → **Gemini Cloud Assist investigations**.
- Slow hop → **OpenTelemetry → Cloud Trace → Trace Explorer** (Exam 4 · Q48), (Exam 6 · Q62), (Exam 6 · Q53), (Exam 5 · Q39). Force a trace → **`traceparent` sampled `01`** (Exam 4 · Q8). Cross-cloud → Zipkin/OTel + Trace (Exam 2 · Q7). Sequential calls → **parallelize** (Exam 1 · Q53). Load test → **distributed on GKE** (Exam 4 · Q49).
- Functions burning CPU/heap → **Cloud Profiler** (Exam 4 · Q6), (Exam 4 · Q18), (Exam 5 · Q10), (Exam 3 · Q54), (Exam 1 · Q54), (Exam 6 · Q87).
- No SSH / no boot → **serial port** (Exam 1 · Q60), (Exam 2 · Q39), (Exam 3 · Q27); boot checks → **disk full, FS corrupt** (Exam 2 · Q60). `kubectl` timeout → **authorized networks** (Exam 4 · Q2). Crash loop → **`logs --previous`** (Exam 5 · Q24). GKE bulletins → **notifications to Pub/Sub** (Exam 4 · Q54).
- Instant rollback → **blue-green** (Exam 2 · Q55); Cloud Run → **revision traffic split** (Exam 6 · Q28); urgent MIG patch → **`maxSurge` 100%** (Exam 3 · Q32); gate images → **Binary Authorization** (Exam 5 · Q25); API v2 → **Ingress path rules** (Exam 3 · Q45); C++ → **custom container on Cloud Run** (Exam 4 · Q57); sign-in → **IAP** (Exam 5 · Q26), (Exam 6 · Q55); namespace access → **RoleBinding** (Exam 4 · Q1).
