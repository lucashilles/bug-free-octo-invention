# Professional Cloud Developer — Practice Exam 6

105 questions.

## Question 1

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are building a new application whose internal microservices run on Cloud Run. The services exchange a high volume of requests, and some calls need to deliver large sets of records incrementally. Which approach best minimizes service-to-service latency while supporting high throughput?

- [ ] A. Use REST for service-to-service calls and configure Apigee rate limits to protect high-priority traffic during bursts.
- [x] B. Enable end-to-end HTTP/2 on the Cloud Run services. Use gRPC for service-to-service calls and streaming RPCs for large results delivered incrementally.
- [ ] C. Use HTTP REST for service-to-service calls. Paginate large results and add indexes to speed up database queries.
- [ ] D. Use SOAP for service-to-service calls. Exchange XML messages and define a SOAP contract for each service.

### Explanation

**Correct Answer**

**B.** Enable end-to-end HTTP/2 on the Cloud Run services. Use gRPC for service-to-service calls and streaming RPCs for large results delivered incrementally.

**Exam Reasoning Explanation**

The question targets the communication path between services. gRPC uses compact Protocol Buffers messages, and HTTP/2 can multiplex concurrent calls over a connection. When a call produces records over time, a streaming RPC lets the receiving service process them as they arrive.

**Key Exam Clues**

  * “internal microservices run on Cloud Run” identifies the platform and the service-to-service communication path.

  * “a high volume of requests” makes efficient serialization and concurrent calls valuable.

  * “deliver large sets of records incrementally” points to streaming because the receiver can consume records before the full result is ready.

**Why This Is Correct**

Google Cloud recommends HTTP/2 for gRPC on Cloud Run and requires it for gRPC streaming. <https://docs.cloud.google.com/run/docs/triggering/grpc>

With end-to-end HTTP/2 enabled, the receiving container must accept cleartext HTTP/2 (`h2c`) on the port specified by `PORT`. Use unary RPCs for ordinary request-response calls and streaming RPCs when a sequence of records should flow through one call.

**Why the Other Options Are Not the Best Fit**

  * **A. Different Use Case.** Apigee rate limiting controls how much traffic reaches a backend and can protect it during spikes. The proposed design adds a proxy to the internal call path and focuses on traffic admission.

  * **C. Different Use Case.** Pagination bounds the size of each response, and indexes can speed up database queries. Retrieving a complete paginated result still requires multiple API calls.

  * **D. Technically Possible but Not Best.** SOAP provides structured XML messages and service contracts. XML envelopes can add bytes and parsing work to frequent calls, with no SOAP interoperability requirement in this scenario.

**Exam Trap**

A large payload alone is a weak reason to use streaming. The deciding clue is that the receiver needs records incrementally. A unary RPC remains appropriate when the consumer needs one complete response.

**Foundation Concept**

gRPC defines how services call methods and exchange messages. HTTP/2 provides the transport, including the ability to carry concurrent calls over one connection. A streaming RPC carries multiple messages within a single call.

**Real-World Connection**

A telemetry service can stream batches of metrics to a processing service as they become available. The processor can start work on the first batch while the sender continues delivering records.

**Memory Hook**

Cloud Run gRPC runs over HTTP/2. Stream when the receiver can use messages as they arrive.

**30-Second Exam Takeaway**

For high-throughput internal calls on Cloud Run, select gRPC with end-to-end HTTP/2. Use streaming when a call needs to deliver records progressively.

**Official References**

  * [**Cloud Run — Using gRPC.**](https://docs.cloud.google.com/run/docs/triggering/grpc) Covers internal service communication, Protocol Buffers, and HTTP/2 requirements for streaming. 

  * [**Apigee — Rate-limiting.**](https://docs.cloud.google.com/apigee/docs/api-platform/develop/rate-limiting) Explains how proxy policies control request volume and protect backends during traffic surges. 

  * [**W3C — SOAP 1.2 Messaging Framework.**](https://www.w3.org/TR/soap12-part1/) Defines SOAP message structure and its XML envelope.

---

## Question 2

*Domain 4: Integrating Applications with Google Cloud Services*

Your company replaced its monolithic e-commerce application with microservices on Google Kubernetes Engine (GKE). GKE already forwards the containers’ plain-text application logs to Cloud Logging. Your team wants to search new log entries by fields such as order ID and event type and make those fields available for custom indexing. What should you do with the least effort?

- [x] A. Configure each microservice to write one single-line JSON object per log entry to `stdout` or `stderr`.
- [ ] B. Ask the SRE team to enable Google Cloud Managed Service for Prometheus on the GKE cluster.
- [ ] C. Add OpenTelemetry instrumentation libraries to each microservice.
- [ ] D. Write application logs to an `emptyDir` volume and use a sidecar to forward the files’ contents to the Cloud Logging API.

### Explanation

**Correct Answer**

**A.** Configure each microservice to write one single-line JSON object per log entry to `stdout` or `stderr`.

**Exam Reasoning Explanation**

The team already has a working log collection pipeline. Changing the log format gives that pipeline structured fields to ingest. Engineers can then filter by field in Logs Explorer and configure custom indexes for fields they query frequently.

**Key Exam Clues**

  * “already forwards” means the existing GKE logging agent can collect the new output format.

  * “search new log entries by fields” calls for structured key-value pairs.

  * “available for custom indexing” means Cloud Logging needs to receive those values as individual fields.

**Why This Is Correct**

GKE’s built-in logging agent parses single-line JSON from container `stdout` or `stderr` into structured Cloud Logging entries. <https://docs.cloud.google.com/logging/docs/structured-logging>

Application fields such as `orderId` appear under `jsonPayload`, so engineers can filter on `jsonPayload.orderId`. Frequently queried string or integer fields can also be added to a custom index on the log bucket.

**Why the Other Options Are Not the Best Fit**

  * **B. Different Use Case.** Managed Service for Prometheus collects metrics for monitoring and alerting. The task concerns fields inside application log entries.

  * **C. Technically Possible but Not Best.** OpenTelemetry can deliver structured logs when configured to export log records to Google Cloud Observability. Adding instrumentation libraries alone leaves log export to configure.

  * **D. Technically Possible but Not Best.** A sidecar can forward files, but it adds a volume and a container to each workload. The plain-text records still need to be parsed into fields.

**Exam Trap**

Searchability and indexing are separate. Cloud Logging can filter by a JSON field as soon as it ingests the structured record. A custom index is a separate bucket configuration that can speed up frequent queries.

**Foundation Concept**

A plain-text message is stored in `textPayload` as a string. A structured record stores application fields in `jsonPayload`, where queries can address each field by its path.

**Real-World Connection**

If checkout, payment, and fulfillment all log the same `orderId` field, an engineer can filter for one order across all three services during an incident.

**Memory Hook**

One JSON object per log line makes application fields queryable. A bucket index speeds up frequent field queries.

**30-Second Exam Takeaway**

When GKE already collects container logs, emit single-line JSON to `stdout` or `stderr` for field-level search. Configure custom indexes separately for frequently queried fields.

**Official References**

  * [Cloud Logging — Structured logging. ](https://docs.cloud.google.com/logging/docs/structured-logging)Explains GKE’s JSON parsing, field-level queries, and how exported OpenTelemetry logs are mapped. 

  * [**Cloud Logging — Improve query time with custom indexing.**](https://docs.cloud.google.com/logging/docs/analyze/custom-index) Describes bucket-level indexes and supported field types.

  * [**Google Cloud Managed Service for Prometheus.**](https://docs.cloud.google.com/stackdriver/docs/managed-prometheus) Documents metrics collection and PromQL queries.

---

## Question 3

*Domain 4: Integrating Applications with Google Cloud Services*

You are preparing to load-test a Cloud Run service with traffic that spikes over a few seconds. You need to calculate request counts and latency statistics for each one-second interval from the service’s request logs. The platform team requires analytics to stay disabled on the existing Cloud Logging bucket. Which approach requires the least setup?

- [ ] A. Filter the service’s request logs in Logs Explorer and use its histogram to analyze each second.
- [ ] B. Estimate per-second request counts and latency from the summary charts in Cloud Monitoring.
- [x] C. Create a Log Router sink with an inclusion filter for the service’s request logs. Route the matching entries to BigQuery and aggregate them by second.
- [ ] D. Route the request logs to Pub/Sub, process them with Dataflow, and write them to Cloud SQL for PostgreSQL for analysis.

### Explanation

**Correct Answer**

**C.** Create a Log Router sink with an inclusion filter for the service’s request logs. Route the matching entries to BigQuery and aggregate them by second.

**Exam Reasoning Explanation**

The analysis needs individual request records and their timestamps. A filtered sink delivers those records directly to BigQuery, where SQL can group them into one-second intervals. This meets the requirement without deploying a processing pipeline.

**Key Exam Clues**

  * “each one-second interval” calls for grouping individual records by timestamp.

  * “the service’s request logs” identifies the entries the sink should route.

  * “analytics to stay disabled” rules out running SQL directly on the existing bucket through Observability Analytics.

**Why This Is Correct**

Cloud Logging can route entries that match a sink’s inclusion filter directly to a BigQuery dataset. <https://docs.cloud.google.com/logging/docs/export/configure_export_v2>

Create the sink before the test and give its writer identity permission to write to the destination dataset. In BigQuery, group the exported records by `TIMESTAMP_TRUNC(timestamp, SECOND)` to calculate request counts and latency statistics for each populated interval.

**Why the Other Options Are Not the Best Fit**

  * **A. Different Use Case.** Logs Explorer helps you locate individual entries near a spike. Its histogram cannot calculate the requested per-second latency statistics.

  * **B. Violates Requirement.** Estimating from summary charts cannot recover the actual request counts or latency statistics for each second.

  * **D. Technically Possible but Not Best.** Pub/Sub, Dataflow, and Cloud SQL can support the analysis, but they add a messaging layer, a processing job, and a database to configure.

**Exam Trap**

A histogram can show where a spike occurred. Calculating request counts and latency statistics for the same one-second intervals requires aggregating the underlying records.

**Foundation Concept**

A Log Router sink selects and delivers log entries. BigQuery performs the aggregation. Grouping by the log entry’s event timestamp preserves the timing of the test when log delivery is delayed.

**Real-World Connection**

A five-second traffic surge can be hard to see in a minute-level chart. Per-second counts and latency statistics can show whether response times rose immediately or peaked a few seconds into the surge.

**Memory Hook**

Filter at the sink. Group by event time in SQL.

**30-Second Exam Takeaway**

When you need per-second statistics from Cloud Run request logs and bucket analytics is disabled, create a filtered BigQuery sink before the test. Use SQL to group the incoming records into one-second intervals.

**Official References**

  * [**Cloud Logging — Route logs to supported destinations**](https://docs.cloud.google.com/logging/docs/export/configure_export_v2)**.** Covers sink inclusion filters, BigQuery destinations, and writer permissions. 

  * [**Cloud Logging — Analyze logs using Logs Explorer and Observability Analytics.**](https://docs.cloud.google.com/logging/docs/log-analytics) Explains the distinction between inspecting log entries and running aggregate queries. 

  * [**BigQuery — Timestamp functions.**](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/timestamp_functions) Documents `TIMESTAMP_TRUNC` and its supported time granularities.

---

## Question 4

*Domain 3: Configuring Cloud-Native Applications for Deployment*

You are building a public e-commerce API backed by HTTP-triggered Cloud Run functions. Customers sign in through your application’s identity provider. Each API call must be authorized for the signed-in customer, and traffic must be encrypted from the client to the public endpoint and from that endpoint to the functions. Which design meets these requirements as traffic grows?

- [ ] A. Expose the functions over HTTPS, use IAM to grant customers invocation permissions, and monitor security findings in Security Command Center.
- [x] B. Expose the functions through Apigee. Validate customer tokens, enforce permissions for each API operation, and require HTTPS on both connections.
- [ ] C. Put the functions behind an HTTPS Application Load Balancer and use Cloud Armor to filter malicious traffic and mitigate DDoS attacks.
- [ ] D. Put the functions behind an HTTPS API Gateway endpoint and use an API key as the sole credential for customer requests.

### Explanation

**Correct Answer**

**B.** Expose the functions through Apigee. Validate customer tokens, enforce permissions for each API operation, and require HTTPS on both connections.

**Exam Reasoning Explanation**

Apigee can enforce customer authentication and operation-level authorization before forwarding a request. HTTPS protects both connections. The functions can require authenticated invocation so the proxy has its own identity when calling the backend.

**Key Exam Clues**

  * “your application’s identity provider” identifies where the customer credentials come from.

  * “authorized for the signed-in customer” calls for per-user permissions on API operations.

  * “from that endpoint to the functions” extends the encryption requirement to the backend connection.

**Why This Is Correct**

Apigee’s `VerifyJWT` policy can verify a signed customer token and validate its issuer, audience, expiration, and configured claims. <https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/verify-jwt-policy>

Use the verified claims to enforce the permissions required by each route. Require HTTPS on both hops. Keep the Cloud Run functions authenticated, grant Apigee’s service account `roles/run.invoker` on the backend services, and have Apigee present a Google-signed ID token.

**Why the Other Options Are Not the Best Fit**

  * **A. Different Use Case.** Cloud IAM governs invocation by Google Cloud principals, and Security Command Center surfaces security findings. This design lacks a policy that evaluates the application identity provider’s customer tokens and operation permissions.

  * **C. Different Use Case.** Cloud Armor provides DDoS mitigation and request filtering. Those controls address malicious traffic patterns and leave per-customer authorization to another layer.

  * **D. Violates Requirement.** An API key identifies a consumer project for quota, billing, and monitoring. A key-only configuration cannot establish which customer is signed in or which operations that customer may perform.

**Exam Trap**

HTTPS, API keys, and user tokens solve different problems. HTTPS encrypts the connection, an API key identifies the consumer project, and a verified user token provides the identity and claims needed for authorization.

**Foundation Concept**

Authentication establishes who is calling. Authorization determines which operation that caller may perform. Backend authentication separately establishes which service may invoke the function.

**Real-World Connection**

For an order-history request, Apigee can verify the shopper’s token and require an order-read permission. The function can then check that the requested order belongs to that shopper.

**Memory Hook**

Verify the customer at the proxy. Authenticate the proxy to the function. Encrypt both hops.

**30-Second Exam Takeaway**

When a public Cloud Run functions API needs application-level customer authorization, use Apigee to validate tokens and enforce permissions. Require HTTPS on both connections and authenticated invocation at the backend.

**Official References**

  * [**Apigee — VerifyJWT policy.**](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/verify-jwt-policy) Documents token verification and checks for issuer, audience, and authorization claims. 

  * [**Apigee — Using Google authentication.**](https://docs.cloud.google.com/apigee/docs/api-platform/security/google-auth/overview) Explains how a proxy authenticates to a Google Cloud backend using an ID token. 

  * [API Gateway — Use API Keys. ](https://docs.cloud.google.com/api-gateway/docs/authenticate-api-keys)Explains what an API key identifies and why key-only access is unsuitable for sensitive calls.

---

## Question 5

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your customer support chat service runs on Cloud Run. It saves each completed conversation as a uniquely named text file in a private Cloud Storage bucket. Before the chat window closes, the service gives the customer a download link. The link must work without a Google Cloud sign-in and expire 2 hours after it is issued. Which approach follows Google-recommended security practices?

- [x] A. Generate a V4 signed URL for reading the individual transcript object. Set the URL to expire after 2 hours.
- [ ] B. Grant `allUsers` the Storage Object Viewer role on the transcript bucket. Delete each transcript 2 hours after it is created.
- [ ] C. Create a separate Cloud Storage bucket for each customer. Grant the customer read access through an IAM condition that expires after 2 hours.
- [ ] D. Use object ACLs to grant `allUsers` `READER` access to each transcript. Delete each transcript 2 hours after it is created.

### Explanation

**Correct Answer**

**A.** Generate a V4 signed URL for reading the individual transcript object. Set the URL to expire after 2 hours.

**Exam Reasoning Explanation**

The customer needs temporary access to one private object through a link. A signed URL authorizes that specific download and expires independently of the transcript’s storage lifetime.

**Key Exam Clues**

  * “private Cloud Storage bucket” means the download must preserve private access settings.

  * “without a Google Cloud sign-in” points to authorization carried by the URL.

  * “expire 2 hours after it is issued” specifies the link’s lifetime.

**Why This Is Correct**

Cloud Storage signed URLs grant time-limited access to a specific resource and operation. The recipient can use the URL without supplying their own credentials.

<https://docs.cloud.google.com/storage/docs/access-control/signed-urls>

Sign a `GET` request for the transcript with a service account that has `storage.objects.get` permission on the object. Set the URL lifetime to 2 hours and deliver it in the customer’s HTTPS chat session. Anyone who obtains the URL can use it while it is active, so treat it as a temporary credential.

**Why the Other Options Are Not the Best Fit**

  * **B. Violates Requirement.** Granting Storage Object Viewer to `allUsers` at the bucket level allows anyone to list and read the transcripts. Deleting them later leaves them publicly exposed during the access window.

  * **C. Violates Requirement.** An IAM condition can expire access for an authenticated principal. It still requires the customer to authenticate as that principal and adds a bucket for every customer.

  * **D. Violates Requirement.** An object ACL limits the grant to one transcript, but `allUsers` makes that transcript publicly readable until deletion.

**Exam Trap**

A unique object name makes a transcript easier to identify. If an ACL grants `allUsers` read access, anyone who discovers the object URL can retrieve it.

**Foundation Concept**

A signed URL is a bearer credential scoped to a resource, an operation, and an expiration time. Cloud Storage checks those constraints when it receives the request.

**Real-World Connection**

A help desk can retain transcripts under its support retention policy while giving customers a 2-hour download window. When the link expires, the support team can still retrieve the transcript using its own authorized access.

**Memory Hook**

One private object, one download operation, one expiration time: use a signed URL.

**30-Second Exam Takeaway**

For a temporary download from a private Cloud Storage bucket without a Google Cloud sign-in, generate a V4 signed `GET` URL for the individual object. Set the expiration to the requested access window.

**Official References**

  * [**Cloud Storage — Signed URLs**](https://docs.cloud.google.com/storage/docs/access-control/signed-urls)**.** Explains object scope, supported operations, expiration, and access by URL holders. 

  * [**Cloud Storage — Make data public.**](https://docs.cloud.google.com/storage/docs/access-control/making-data-public) Documents the public exposure created by bucket-level and object-level grants to 

  * [**IAM — Configure temporary access.**](https://docs.cloud.google.com/iam/docs/configuring-temporary-access) Explains how conditional role bindings grant time-bound access to an IAM principal.

---

## Question 6

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your company records stock prices in an internal database and needs an API to serve current quotes. Most requests are for a small subset of stock symbols. Clients need the quote in the same HTTP response and can tolerate a brief, defined delay in seeing price updates. Which design best minimizes response latency as read traffic grows?

- [ ] A. Store the entire stock dataset in Memorystore for Redis and serve every quote request directly from Redis.
- [x] B. Cache frequently requested quotes in Memorystore for Redis. Check Redis first and query the internal database when the requested quote is missing or expired.
- [ ] C. Store the stock dataset in a BigQuery table and run a query against that table for each incoming quote request.
- [ ] D. Store the stock dataset in Bigtable and publish each request to Pub/Sub for a worker to retrieve the quote before the API responds.

### Explanation

**Correct Answer**

**B.** Cache frequently requested quotes in Memorystore for Redis. Check Redis first and query the internal database when the requested quote is missing or expired.

**Exam Reasoning Explanation**

Repeated requests for popular symbols can use the same cached quote within the allowed freshness window. Each cache hit avoids a database read, reducing response latency and database load as request volume grows. The internal database supplies quotes that are missing or expired.

**Key Exam Clues**

  * “a small subset of stock symbols” means a limited set of cached quotes can serve much of the traffic.

  * “the same HTTP response” calls for a synchronous lookup.

  * “a brief, defined delay” gives the API a freshness window for serving cached quotes.

**Why This Is Correct**

Google Cloud documents using Memorystore for Redis to serve repeated reads from memory and querying the backing database when a cached result is absent or expired. <https://docs.cloud.google.com/appengine/docs/standard/using-memorystore>

The API can look up each quote by stock symbol and populate the cache for frequently requested symbols after a miss. Set the cache expiration to fit the permitted freshness window. If the application needs to reflect a price change sooner, refresh or invalidate the entry when the price changes.

**Why the Other Options Are Not the Best Fit**

  * **A. Technically Possible but Not Best.** Serving all quotes from Redis requires enough memory for the full dataset and a mechanism to keep that copy current. The request pattern concentrates the benefit of caching on popular symbols.

  * **C. Different Use Case.** BigQuery is designed for analytical SQL workloads, such as analyzing historical price trends. Running a query for each individual quote adds unnecessary work to the API’s read path.

  * **D. Technically Possible but Not Best.** Bigtable supports fast keyed reads. Placing Pub/Sub before each lookup adds asynchronous delivery and worker processing that the API must wait for before it can respond.

**Exam Trap**

Both A and B use Redis. The deciding clue is that a small subset of symbols drives most reads. Caching that subset captures the benefit of fast Redis lookups while letting the internal database serve the rest.

**Foundation Concept**

With **cache-aside** , the application checks the cache, reads the authoritative store on a miss, and decides whether to cache the result. The pattern works best when requests repeat within the period that a cached value can be served.

**Real-World Connection**

During a market-open surge, thousands of users may request quotes for the same few stocks. The API can serve repeated lookups from Redis while fetching less-requested symbols from the internal database on demand.

**Memory Hook**

Frequent reads and a freshness window: cache the popular records and fetch misses from the source.

**30-Second Exam Takeaway**

When a synchronous API receives repeated reads for a small subset of records, use an in-memory cache in front of the existing database. Keep cache expiration within the permitted freshness window and query the database on a miss.

**Official References**

  * [**Caching data with Memorystore**](https://docs.cloud.google.com/bigquery/docs/introduction) — Documents checking Redis first, falling back to persistent storage, and handling expired entries.

  * [BigQuery overview ](https://docs.cloud.google.com/bigquery/docs/introduction)— Describes the analytical workloads relevant to option C. 

  * [**What is Pub/Sub?**](https://docs.cloud.google.com/pubsub/docs/overview) — Explains asynchronous message delivery and worker queues relevant to option D.

---

## Question 7

*Domain 3: Configuring Cloud-Native Applications for Deployment*

Your e-commerce site saves each completed order as a new document in the Firestore `orders` collection. Once the order is saved, the customer should receive an email containing their order number and purchase summary. Your company already has an email delivery API. Which approach requires the least deployment effort?

- [ ] A. Create a log-based metric for order creation and configure a Cloud Monitoring alerting policy with an email notification channel.
- [ ] B. Deploy an email-sending application on Compute Engine and have the checkout application invoke it over HTTP.
- [ ] C. Publish a Pub/Sub message when the `orders/` API returns HTTP `200 OK` and deploy a subscriber to send the confirmation.
- [x] D. Deploy a Cloud Run function triggered by document creation in the Firestore `orders` collection. Have the function build the personalized confirmation and call the email delivery API.

### Explanation

**Correct Answer**

**D.** Deploy a Cloud Run function triggered by document creation in the Firestore `orders` collection. Have the function build the personalized confirmation and call the email delivery API.

**Exam Reasoning Explanation**

The successful Firestore write is the event that should start email processing. A managed trigger passes the new order to the function, which can use its fields to personalize the message. This avoids provisioning a VM or adding a publisher to the checkout API.

**Key Exam Clues**

  * “a new document” identifies the Firestore document-created event.

  * “order number and purchase summary” means the handler needs the saved order data.

  * “already has an email delivery API” means the new deployment only needs to handle the event and compose the message.

**Why This Is Correct**

Cloud Run functions can receive Firestore document events through an Eventarc trigger. <https://docs.cloud.google.com/run/docs/triggering/trigger-functions-with-firestore-documents>

Filter `google.cloud.firestore.document.v1.created` events to the `orders/{orderId}` document path. Use the new document’s fields to compose the email. Firestore events can be delivered more than once, so make the send idempotent, for example by passing the order ID as an idempotency key if the email provider supports it.

**Why the Other Options Are Not the Best Fit**

  * **A. Different Use Case.** Cloud Monitoring sends incident notifications to configured recipients. The workflow needs to select a recipient and compose a message from each order.

  * **B. Technically Possible but Not Best.** A VM can host the sender, but it adds VM provisioning and maintenance as well as an HTTP integration with checkout.

  * **C. Technically Possible but Not Best.** Pub/Sub can decouple the systems, but this approach adds a publisher, a topic, a subscription, and a subscriber. Firestore already emits the event the function needs.

**Exam Trap**

A general Firestore write trigger also fires on updates. Use a creation trigger so later changes, such as shipping status updates, leave the original confirmation workflow alone.

**Foundation Concept**

A managed event trigger connects a saved business record to background processing. The handler can process that event independently of the original checkout request.

**Real-World Connection**

Checkout can return success as soon as the order is saved. If the email provider is temporarily unavailable, email delivery can retry independently.

**Memory Hook**

New order document → creation trigger → personalized email.

**30-Second Exam Takeaway**

When each new order is a Firestore document, use a document-created trigger to invoke a Cloud Run function. Build the email from the saved order and account for duplicate event delivery.

**Official References**

  * [**Cloud Run — Trigger functions with Firestore documents.**](https://docs.cloud.google.com/run/docs/triggering/trigger-functions-with-firestore-documents) Covers Eventarc setup, document filters, and at-least-once event delivery.

  * [**Cloud Monitoring — Create and manage notification channels**](https://docs.cloud.google.com/monitoring/support/notification-options)**.** Explains how email channels deliver alerting notifications to configured recipients.

  * [**Pub/Sub — What is Pub/Sub?**](https://docs.cloud.google.com/pubsub/docs/overview) Explains the publisher, topic, and subscriber roles in asynchronous message delivery.

---

## Question 8

*Domain 2: Building and Testing Applications*

Your e-commerce site runs behind a global external Application Load Balancer. You want to run a randomized A/B test comparing the current product recommendation algorithm with a new one. Each shopping session displays one recommendation set, and the application records which version served it so purchases can be attributed to that version. How should you divide eligible live requests between the two versions at a configured ratio?

- [ ] A. Route requests to the two versions based on an existing HTTP header value.
- [ ] B. Mirror eligible requests to the new version while serving responses from the current version.
- [ ] C. Enable the new recommendation algorithm with a feature flag on a single application instance.
- [x] D. Configure weighted traffic splitting between two backend services, one for each algorithm.

### Explanation

**Correct Answer**

**D.** Configure weighted traffic splitting between two backend services, one for each algorithm.

**Exam Reasoning Explanation**

Both variants need to serve real shoppers. Weighted routing controls the share of eligible requests sent to each algorithm. Recording the variant for each session lets the team compare purchase conversion between the groups.

**Key Exam Clues**

  * “randomized A/B test” calls for assigning eligible traffic to a control and a treatment.

  * “one recommendation set” makes the shopping session the unit of comparison.

  * “at a configured ratio” points to backend service weights.

**Why This Is Correct**

A global external Application Load Balancer can distribute matching requests across backend services in proportion to their configured weights, including for A/B tests. <https://docs.cloud.google.com/load-balancing/docs/https/traffic-management-global>

Configure `weightedBackendServices` in the URL map. Equal weights target an even split over time. Record the version that actually served each recommendation set and use it to attribute purchases.

**Why the Other Options Are Not the Best Fit**

  * **A. Different Use Case.** Header-based routing follows an assignment already encoded in the request. It needs a separate mechanism to assign shoppers randomly.

  * **B. Violates Requirement.** Mirroring sends a copy of the request to the new version. Shoppers still see recommendations from the current version, so the test cannot measure how the new recommendations affect purchases.

  * **C. Technically Possible but Not Best.** A flag on one instance ties exposure to ordinary instance selection. It gives the team no explicit control over the traffic ratio between algorithms.

**Exam Trap**

Backend weights control the share of matching requests. If the experiment needs the same shopper to see one variant across multiple visits, the application needs to persist the shopper’s assignment.

**Foundation Concept**

Define the unit of assignment and measure outcomes at that same level. Here, each session sees one variant, so the team can compare the percentage of sessions that result in a purchase.

**Real-World Connection**

A retailer could target an even split between the two algorithms and compare purchases per session. Measuring rates accounts for small differences in the number of sessions served by each version.

**Memory Hook**

Weighted routing splits live exposure. The recorded variant connects exposure to sales.

**30-Second Exam Takeaway**

Use weighted backend services when both versions must serve live requests at a defined ratio. Record the serving variant and compare purchase outcomes for the assigned sessions.

**Official References**

  * [**Cloud Load Balancing — Traffic management overview.**](https://docs.cloud.google.com/load-balancing/docs/https/traffic-management-global) Describes weighted traffic splitting, header matching, and request mirroring. 

  * [**Cloud Load Balancing — Set up traffic management.**](https://docs.cloud.google.com/load-balancing/docs/https/setting-up-global-traffic-mgmt) Shows how to configure weighted backend services in a URL map. 

  * [Firebase — About A/B Testing. ](https://firebase.google.com/docs/ab-testing/ab-concepts)Explains variant weights, persistent assignment, and how to interpret experiment results.

---

## Question 9

*Domain 2: Building and Testing Applications*

Your CI/CD pipeline uses Cloud Build to build container images, pushes them to Artifact Registry with the `latest` tag, and deploys that image reference to GKE. When you attempted a rollback 24 hours after a rollout, a newer build had already moved the tag. How should you change the pipeline to make future rollbacks reliable with the least overhead?

- [ ] A. Use Helm charts to manage GKE deployments and roll back Helm release revisions that reference `latest`.
- [ ] B. Create a separate Artifact Registry repository for every application version and store each version’s image in its own repository.
- [x] C. Build one image per application release, publish it to the existing repository with a unique version tag, and deploy using that release-specific reference.
- [ ] D. Rebuild the image for each environment and tag it with the environment name before deploying it.

### Explanation

**Correct Answer**

**C.** Build one image per application release, publish it to the existing repository with a unique version tag, and deploy using that release-specific reference.

**Exam Reasoning Explanation**

The rollback failed because `latest` pointed to a different image by the time the team needed it. A unique version tag that is never reassigned gives each release a stable reference. The pipeline can deploy the previously built image directly during a rollback.

**Key Exam Clues**

  * “with the `latest` tag” identifies the mutable reference.

  * “a newer build had already moved the tag” explains why restoring the old deployment configuration could still select a newer image.

  * “least overhead” favors building each release once and storing its versions in the existing repository.

**Why This Is Correct**

Artifact Registry supports multiple image versions in one repository. A version-specific tag can identify a release, and tag immutability can prevent that tag from being reassigned. <https://docs.cloud.google.com/artifact-registry/docs/docker/names>

Have each GKE Deployment reference its release tag or pin the image by digest. Retain the image versions needed for rollback so the cluster can still pull the prior artifact.

**Why the Other Options Are Not the Best Fit**

  * **A. Different Use Case.** Helm can restore an earlier release configuration. If that configuration references `latest`, the tag can still resolve to the newer image.

  * **B. Technically Possible but Not Best.** Separate repositories can isolate versions, but one repository already supports multiple versions. A repository per release adds avoidable management.

  * **D. Violates Requirement.** An environment tag such as `prod` can move on every release, recreating the rollback problem. Rebuilding for each environment also duplicates work.

**Exam Trap**

A rollback restores the Deployment’s earlier image reference. If that reference is a mutable tag, it can resolve to different image content than it did during the original rollout.

**Foundation Concept**

A tag is a human-readable pointer to an image version. A digest identifies the exact image, and tag immutability prevents the pointer from moving.

**Real-World Connection**

A team can promote the same image through test, staging, and production. If `v1.8.0` fails in production, the pipeline can redeploy the retained `v1.7.0` image without rebuilding it.

**Memory Hook**

Build once per release. Deploy a stable reference. Roll back to the retained image.

**30-Second Exam Takeaway**

Give each Cloud Build output a unique release tag in Artifact Registry. Use immutable tags or digest-pinned GKE manifests so a rollback selects the original image.

**Official References**

  * [**Artifact Registry — Repository and image names.**](https://docs.cloud.google.com/artifact-registry/docs/docker/names) Explains image versions, digests, and mutable and immutable tags. 

  * [**Kubernetes — Images.**](https://kubernetes.io/docs/concepts/containers/images/) Explains why `latest` complicates rollbacks and how digest pinning selects an exact image. 

  * [Helm — Rollback. ](https://docs.helm.sh/docs/helm/helm_rollback/)Documents restoring a previous Helm release revision.

---

## Question 10

*Domain 2: Building and Testing Applications*

Three teams are building an e-commerce application in the same Google Cloud project. Team A owns the REST APIs for core application functions. Teams B and C call those APIs from their respective Cloud Run services. Each calling service must authenticate under its own identity. Which design meets this requirement with the least credential-management overhead?

- [ ] A. Team A configures API Gateway to require an API key and shares the key with Teams B and C.
    Teams B and C store the key in Secret Manager and present it when calling the APIs.
- [x] B. Teams B and C create separate service accounts. Team A configures API Gateway to accept signed JWTs from those accounts.
    Teams B and C attach their accounts to their respective Cloud Run services and use those identities to obtain short-lived signed JWTs for API calls.
- [ ] C. Team A configures API Gateway to validate service account JWTs. Teams B and C each create a service account and store its exported key in a separate Secret Manager secret.
    Teams B and C retrieve their keys and use them to sign JWTs for API calls.
- [ ] D. Team A uses Apigee hybrid to issue a shared API key for Teams B and C.
    Teams B and C store the key in Secret Manager and present it when calling the APIs.

### Explanation

**Correct Answer**

**B.**

  1. Teams B and C create separate service accounts. Team A configures API Gateway to accept signed JWTs from those accounts.

  2. Teams B and C attach their accounts to their respective Cloud Run services and use those identities to obtain short-lived signed JWTs for API calls.

**Exam Reasoning Explanation**

Separate service accounts let Team A distinguish the callers and revoke access independently. Using Cloud Run’s attached identities avoids creating, distributing, and rotating exported private keys.

**Key Exam Clues**

  * “respective Cloud Run services” means each workload can have its own runtime service account.

  * “authenticate under its own identity” rules out a shared API key.

  * “least credential-management overhead” favors short-lived credentials backed by Google-managed keys.

**Why This Is Correct**

API Gateway can validate signed JWTs against separate service account issuers configured in the API definition. <https://docs.cloud.google.com/api-gateway/docs/authenticate-service-account>

Each Cloud Run service can use Application Default Credentials to call the IAM Service Account Credentials API’s `signJwt` method, with `iam.serviceAccounts.signJwt` granted on its own account. Google signs the short-lived JWT with a system-managed key. The service sends it as a bearer token, and API Gateway verifies the signature, issuer, and audience.

**Why the Other Options Are Not the Best Fit**

  * **A. Violates Requirement.** The shared API key identifies a consumer project and gives the gateway no way to distinguish Team B’s service from Team C’s.

  * **C. Technically Possible but Not Best.** The exported keys can sign valid JWTs. Storing them in Secret Manager still leaves both teams responsible for rotating and revoking long-lived private keys.

  * **D. Violates Requirement.** Both callers present the same credential. Apigee hybrid also adds a Kubernetes runtime for the team to manage.

**Exam Trap**

A short-lived JWT can be signed with a long-lived key. Check how the workload obtains the signed token as well as how long the token lasts.

**Foundation Concept**

The caller’s service account identifies the workload to API Gateway. The gateway’s backend service account separately authorizes the gateway to invoke a protected backend.

**Real-World Connection**

If Team C retires its process, Team A can remove Team C’s accepted issuer from the gateway configuration. Team B can continue using its own credentials.

**Memory Hook**

One runtime identity per caller. Short-lived tokens with managed signing.

**30-Second Exam Takeaway**

For Cloud Run callers that need independent access to API Gateway, attach a dedicated service account to each service. Configure the gateway to validate those identities and use managed signing for short-lived JWTs.

**Official References**

  * [**API Gateway — Authentication between services**](https://docs.cloud.google.com/api-gateway/docs/authenticate-service-account)**.** Shows how to configure multiple service account issuers and validate JWT claims. 

  * [**IAM Service Account Credentials API**](https://docs.cloud.google.com/iam/docs/reference/credentials/rest/v1/projects.serviceAccounts/signJwt)**—**`**signJwt**`**.** Documents signing with a system-managed private key and the required IAM permission. 

  * [**API Gateway — Choosing an authentication method.**](https://docs.cloud.google.com/api-gateway/docs/authentication-method) Explains the roles of API keys and service account JWTs.

---

## Question 11

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your internal applications run on Cloud Run and read database credentials from Secret Manager. Each application refreshes its credentials at runtime and can cache them for up to 15 minutes. Each database account accepts one password at a time, and you can create a second account with equivalent privileges. How should you rotate the credentials without interrupting service?

- [ ] A. Read the `latest` secret version when each Cloud Run instance starts. Keep that credential for the lifetime of the instance and let new instances pick up the updated value.
- [ ] B. Change the existing database account’s password and publish it as a new secret version. Pin the new version in the application configuration and deploy it during a maintenance window.
- [ ] C. Change the existing database account’s password and publish it as a new secret version. Have running instances read `latest` when their 15-minute cache expires.
- [x] D. Create a second database account and publish its username and password as a new secret version. Refresh `latest` at cache expiry and retire the first account after all instances switch.

### Explanation

**Correct Answer**

**D.** Create a second database account and publish its username and password as a new secret version. Refresh `latest` at cache expiry and retire the first account after all instances switch.

**Exam Reasoning Explanation**

Instances refresh their caches at different times. The second account lets the database accept both credential pairs during the transition. Instances with cached credentials can still open connections while refreshed instances use the new account.

**Key Exam Clues**

  * “cache them for up to 15 minutes” means some instances will continue using the old credentials after publication.

  * “one password at a time” means changing the existing account’s password removes the overlap needed for a safe rotation.

  * “a second account with equivalent privileges” provides that overlap.

**Why This Is Correct**

Google Cloud’s rotation guidance recommends creating the new credential in the external system while keeping the existing credential valid, then publishing the new secret version. <https://docs.cloud.google.com/secret-manager/docs/rotation-recommendations>

Test the second account’s database access before publishing its credentials. Allow time for `latest` to propagate and confirm that all consumers have switched before retiring the original account.

**Why the Other Options Are Not the Best Fit**

  * **A. Violates Requirement.** Startup-only retrieval lets long-running instances retain the old credential beyond the 15-minute cache limit. Those instances can fail to open new connections once it is retired.

  * **B. Violates Requirement.** Version pinning supports controlled rollout and rollback. This plan still changes the existing account’s only password, so instances on the old revision can lose database access during the handover.

  * **C. Violates Requirement.** Changing the password in place invalidates the credentials that instances still have cached. A connection attempt during that interval can fail.

**Exam Trap**

Secret Manager can retain multiple secret versions even when the database accepts only one password for a given account. Zero-downtime rotation depends on which credentials the database accepts during the transition.

**Foundation Concept**

An overlapping rotation keeps both credential pairs valid while consumers migrate. Cache expiry determines when a consumer attempts a refresh. Verified adoption determines when the old credential can be retired.

**Real-World Connection**

An instance that refreshed its cache just before rotation might need to open a database connection several minutes later. Keeping the original account active lets that connection succeed while other instances switch to the new account.

**Memory Hook**

Keep both credentials valid until every consumer switches.

**30-Second Exam Takeaway**

When clients cache credentials and each database account accepts one password, rotate through a second account. Validate the new credential, publish it, and confirm uptake before retiring the original account.

**Official References**

  * [**Secret Manager — About rotation schedules.**](https://docs.cloud.google.com/secret-manager/docs/rotation-recommendations) Covers keeping existing credentials valid, rolling out a new secret version, and retiring the old credential after adoption. 

  * [**Secret Manager — Access a secret version.**](https://docs.cloud.google.com/secret-manager/docs/access-secret-version) Explains `latest` and its consistency behavior. 

  * [Secret Manager — Best practices. ](https://docs.cloud.google.com/secret-manager/docs/best-practices)Explains version pinning for release-based validation and rollback.

---

## Question 12

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are building a temporary image-hosting service for users worldwide. Each uploaded image can be up to 20 MB and must become eligible for automatic deletion 10 days after upload. Deleted images do not need to be recoverable. Which storage design meets these requirements at the lowest cost?

- [ ] A. Store the images in Spanner. Configure a row deletion policy that expires each row 10 days after its creation timestamp.
- [ ] B. Store the images in Bigtable. Configure age-based garbage collection on the image column family to expire cells after 10 days.
- [x] C. Store each image as an object in a Cloud Storage bucket using Standard storage. Configure an Object Lifecycle Management `Delete` rule with an `age` of 10 days.
- [ ] D. Store the images in Firestore. Use Cloud Scheduler to invoke a Cloud Run service that queries for and deletes documents at least 10 days old.

### Explanation

**Correct Answer**

**C.** Store each image as an object in a Cloud Storage bucket using Standard storage. Configure an Object Lifecycle Management `Delete` rule with an `age` of 10 days.

**Exam Reasoning Explanation**

Cloud Storage can hold each 20 MB image as a single object and handle cleanup through a bucket rule. Standard storage has no minimum storage duration, so deleting objects after 10 days avoids early-deletion charges.

**Key Exam Clues**

  * “up to 20 MB” favors storing each image as an object.

  * “automatic deletion 10 days after upload” calls for a lifecycle rule based on object age.

  * “lowest cost” favors built-in cleanup and a storage class suited to short-lived data.

**Why This Is Correct**

Cloud Storage Object Lifecycle Management supports a `Delete` action based on object age, measured from the time the upload successfully completes. <https://docs.cloud.google.com/storage/docs/lifecycle>

At 10 days, the image becomes eligible for deletion. Cloud Storage performs the deletion asynchronously. Because recovery is unnecessary, disabling soft delete on the dedicated bucket avoids charges for retaining deleted images.

**Why the Other Options Are Not the Best Fit**

  * **A. Technically Possible but Not Best.** Spanner supports row deletion policies, but a 20 MB image exceeds its 10 MiB per-cell limit. Storing the image would require splitting it across cells and paying for database capacity.

  * **B. Technically Possible but Not Best.** Bigtable can expire cells by timestamp. The design still requires Bigtable compute capacity and stores files as database cells.

  * **D. Technically Possible but Not Best.** A 20 MB image exceeds Firestore’s 1 MiB document limit. Splitting images across documents and running scheduled cleanup adds reads, deletes, and processing.

**Exam Trap**

A lower storage price per GB-month can be misleading for short-lived files. Nearline has a 30-day minimum storage duration, so deleting an object after 10 days can incur an early-deletion charge.

**Foundation Concept**

A lifecycle rule sets when a live object becomes eligible for deletion. Soft delete separately controls how long a deleted object remains recoverable.

**Real-World Connection**

An event photo-sharing service can apply one lifecycle rule to its uploads bucket. Each image gets its own 10-day window based on when it was uploaded.

**Memory Hook**

Short-lived files: Standard storage plus an age-based delete rule.

**30-Second Exam Takeaway**

Store temporary images as Cloud Storage objects and configure lifecycle deletion at 10 days. Choose Standard storage for the short lifetime and account for soft-delete retention when estimating costs.

**Official References**

  * [**Cloud Storage — Object Lifecycle Management**](https://docs.cloud.google.com/storage/docs/lifecycle)**.** Defines the `Delete` action, the `age` condition, and asynchronous execution. 

  * [**Cloud Storage — Storage classes.**](https://docs.cloud.google.com/storage/docs/storage-classes) Lists minimum storage durations and explains when to use Standard storage. 

  * [**Cloud Storage — Soft delete overview**](https://docs.cloud.google.com/storage/docs/soft-delete)**.** Documents default retention, storage cost implications, and how to disable soft delete.

---

## Question 13

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are deploying a microservices application to Google Kubernetes Engine (GKE). One microservice downloads files from a Cloud Storage bucket. An existing IAM service account has the Storage Object Viewer role on the project that contains the bucket, and the microservice must use that account’s permissions. Workload Identity Federation for GKE is enabled on the node pool where the Pods run. How should you configure the microservice’s access?

- [x] A. Create a Kubernetes ServiceAccount for the microservice. Allow it to impersonate the existing IAM service account, annotate it with the IAM service account’s email, and assign it to the microservice’s Pods.
- [ ] B. Assign the IAM service account to the node pool. Encrypt its service account key file with a symmetric cipher, store it on a persistent volume, and keep the encryption key in Secret Manager.
- [ ] C. Create a Kubernetes ServiceAccount and put a base64-encoded IAM service account key file in a Kubernetes Secret. Annotate the Secret with the Kubernetes ServiceAccount and assign that ServiceAccount to the Pods.
- [ ] D. Assign the IAM service account to the node pool and configure the microservice to use Application Default Credentials to access Cloud Storage.

### Explanation

**Correct Answer**

**A.** Create a Kubernetes ServiceAccount for the microservice. Allow it to impersonate the existing IAM service account, annotate it with the IAM service account’s email, and assign it to the microservice’s Pods.

**Exam Reasoning Explanation**

The Cloud Storage permissions already belong to the IAM service account. Linking it to a dedicated Kubernetes ServiceAccount lets the microservice’s Pods use those permissions through short-lived credentials, without distributing a service account key.

**Key Exam Clues**

  * “One microservice” points to a workload-level identity.

  * “must use that account’s permissions” points to impersonating the existing IAM service account.

  * “Workload Identity Federation for GKE is enabled” identifies the mechanism for obtaining credentials from the Pod.

**Why This Is Correct**

GKE documents linking a Kubernetes ServiceAccount to an IAM service account through an IAM allow policy and a Kubernetes annotation. Both are required for this method. 

<https://docs.cloud.google.com/kubernetes-engine/docs/how-to/workload-identity>

Grant `roles/iam.workloadIdentityUser` **on the existing IAM service account** to the Kubernetes ServiceAccount’s namespace-qualified principal. Set the `iam.gke.io/gcp-service-account` annotation to the IAM service account’s email and set `serviceAccountName` in the Pod template. The application can then use Application Default Credentials (ADC) to obtain short-lived credentials through the GKE metadata server.

**Why the Other Options Are Not the Best Fit**

  * **B. Technically Possible but Not Best.** Encrypting the key file protects the stored copy, but the workload still needs to retrieve, decrypt, and manage a long-lived credential. Federation removes that key-management burden.

  * **C. Incorrect.** Annotating a Kubernetes Secret does not link the two service accounts or make the key available to the Pods. Base64 encoding is reversible and provides no encryption.

  * **D. Incorrect.** Assigning the account to the node pool sets the node’s identity. On federation-enabled nodes, the microservice’s ADC uses the Pod’s configured workload identity.

**Exam Trap**

ADC discovers credentials from the environment. It does not decide which identity a workload should have. In this scenario, the Kubernetes ServiceAccount and its IAM link determine the identity used for Cloud Storage calls.

**Foundation Concept**

The Kubernetes ServiceAccount identifies the workload. The Workload Identity User role authorizes impersonation. The Storage Object Viewer role authorizes the resulting identity to read objects.

**Real-World Connection**

A file-import worker can download objects using its dedicated Kubernetes ServiceAccount while other microservices on the same nodes use their own identities.

**Memory Hook**

Bind the IAM account, annotate the Kubernetes account, and assign it to the Pod.

**30-Second Exam Takeaway**

When a GKE workload must use an existing IAM service account, link a dedicated Kubernetes ServiceAccount through Workload Identity Federation for GKE. Apply the IAM binding and annotation so the Pod can obtain short-lived credentials through ADC.

**Official References**

  * [**GKE — Authenticate to Google Cloud APIs from GKE workloads.**](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/workload-identity) Documents the IAM binding, Kubernetes annotation, and Pod configuration. 

  * [**GKE — About Workload Identity Federation for GKE.**](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/workload-identity) Explains ADC, the GKE metadata server, and short-lived credentials. 

  * [**IAM — Best practices for managing service account keys**](https://docs.cloud.google.com/iam/docs/best-practices-for-managing-service-account-keys)**.** Explains the risks of user-managed keys and why keyless authentication is preferred when available.

---

## Question 14

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your `ecom-web-app` application runs on three GKE clusters in the same Google Cloud project: `ecom-web-app-dev`, `ecom-web-app-qa`, and `ecom-web-app-prod`. The production cluster must block application images at admission unless the release pipeline has approved them. This requirement applies only to production. What should you do?

- [ ] A. Enable Binary Authorization with a project-wide attestation rule and exempt the image paths used by the development and QA clusters.
- [ ] B. Scan container images in Artifact Registry for vulnerabilities and tag image versions that fail the scan as `untrusted`.
- [ ] C. Trigger a Cloud Run function after each Cloud Build image build to verify the image and publish only approved images to Artifact Registry.
- [x] D. Enable Binary Authorization enforcement and define a `clusterAdmissionRules` entry that requires release attestations for `ecom-web-app-prod`.

### Explanation

**Correct Answer**

**D.** Enable Binary Authorization enforcement and define a `clusterAdmissionRules` entry that requires release attestations for `ecom-web-app-prod`.

**Exam Reasoning Explanation**

The requirement applies to Pod admission in one cluster. A cluster-specific rule lets Binary Authorization verify release approval for images deployed to production while development and QA continue to use their applicable policies.

**Key Exam Clues**

  * “same Google Cloud project” makes a cluster-specific rule the way to target one cluster within the project policy.

  * “block application images at admission” calls for enforcement when a workload is deployed.

  * “release pipeline has approved them” points to a verifiable attestation for each approved image.

**Why This Is Correct**

Binary Authorization’s `clusterAdmissionRules` apply to the specified GKE cluster and take precedence over the project’s default admission rule for that cluster. <https://docs.cloud.google.com/binary-authorization/docs/policy-yaml-reference>

Use the `location.name` key for `ecom-web-app-prod`. Set `evaluationMode` to `REQUIRE_ATTESTATION`, list the release attestor in `requireAttestationsBy`, and set `enforcementMode` to `ENFORCED_BLOCK_AND_AUDIT_LOG`. The release pipeline attests the approved image digest, and Binary Authorization verifies that attestation at deployment.

**Why the Other Options Are Not the Best Fit**

  * **A. Violates Requirement.** Image exemptions match image references across the policy. An image exempted for development or QA would also bypass the production rule if deployed there.

  * **B. Different Use Case.** Vulnerability scanning informs release decisions. An `untrusted` tag alone cannot block Pod admission.

  * **C. Different Use Case.** The function governs which images the build pipeline publishes. The production cluster still needs an admission policy that checks each image presented for deployment.

**Exam Trap**

An image exemption follows the image. A cluster-specific admission rule follows the deployment destination.

**Foundation Concept**

An attestation is signed evidence tied to an image digest. The attestor verifies that evidence, and the admission policy determines whether to block the deployment.

**Real-World Connection**

A team can test an image in QA, attest the same digest after approval, and then deploy it to production. Production rejects an image that lacks the required release attestation.

**Memory Hook**

Production-only trust: require the attestation on the production cluster’s admission rule.

**30-Second Exam Takeaway**

When GKE must enforce image approval on a specific cluster, use Binary Authorization with a cluster-specific rule. Require the release attestation and use blocking enforcement.

**Official References**

  * [**Binary Authorization — Policy YAML reference**](https://docs.cloud.google.com/binary-authorization/docs/policy-yaml-reference)**.** Defines `clusterAdmissionRules`, rule precedence, image exemptions, and blocking enforcement. 

  * [**Binary Authorization — Key concepts**](https://docs.cloud.google.com/binary-authorization/docs/key-concepts)**.** Explains image-digest attestations and how attestors verify them at deployment. 

  * [**Artifact Registry — Securing deployments.**](https://docs.cloud.google.com/artifact-registry/docs/secure-deployments) Explains how build and vulnerability checks can feed Binary Authorization’s deploy-time enforcement.

---

## Question 15

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Users of your chat application upload profile pictures to Cloud Storage. After each upload completes, the application must scan the image for adult or violent content and flag it if it exceeds the application’s moderation thresholds. You plan to add watermarking and compression later. Which design minimizes orchestration and operational effort while making processing steps easy to add or remove?

- [ ] A. Trigger a Cloud Run function on each upload and publish a message to Pub/Sub. Deploy GKE subscribers that call the Cloud Vision API and record the moderation result.
- [ ] B. Trigger a Cloud Run function on each upload. Have the function coordinate Cloud Run services that call the Cloud Vision API and record the moderation result.
- [x] C. Configure Eventarc to start a workflow when Cloud Storage finalizes an upload. Define workflow steps that invoke Cloud Run functions to scan the image with the Cloud Vision API and record the moderation result.
- [ ] D. Store uploads in a temporary Cloud Storage bucket. Have the application backend fetch each new image, call the Cloud Vision API, and record the moderation result.

### Explanation

**Correct Answer**

**C.** Configure Eventarc to start a workflow when Cloud Storage finalizes an upload. Define workflow steps that invoke Cloud Run functions to scan the image with the Cloud Vision API and record the moderation result.

**Exam Reasoning Explanation**

Eventarc starts processing when an upload completes. Workflows defines the order of scanning and labeling, so the team can add or remove a processing step by updating the workflow definition. Each function handles a specific task.

**Key Exam Clues**

  * “after each upload completes” points to a Cloud Storage object-finalized event.

  * “moderation thresholds” means the application must evaluate detection results and store a policy decision.

  * “easy to add or remove” favors a workflow with separately defined steps.

**Why This Is Correct**

Eventarc can route Cloud Storage object-finalized events directly to Workflows and pass the uploaded object’s details to the workflow. <https://docs.cloud.google.com/eventarc/standard/docs/workflows/quickstart-storage>

The workflow can invoke a scanning function, evaluate the Cloud Vision API SafeSearch likelihoods against the policy thresholds, and invoke a function to save the moderation label. Give the Eventarc trigger identity permission to execute the workflow and the workflow’s service account permission to invoke the functions.

**Why the Other Options Are Not the Best Fit**

  * **A. Technically Possible but Not Best.** Pub/Sub decouples event producers from consumers. This design adds a publisher and GKE workloads, and the subscribers must coordinate any processing that needs to happen in sequence.

  * **B. Technically Possible but Not Best.** The upload-triggered function can coordinate the services, but each change to the sequence or branching logic requires changing and redeploying the coordinating function.

  * **D. Technically Possible but Not Best.** The application backend can scan uploads, but it also takes on event handling, processing order, and retries as the pipeline grows.

**Exam Trap**

Detecting content and labeling it under a policy are separate steps. SafeSearch returns likelihoods. The application applies its thresholds and records the resulting moderation status.

**Foundation Concept**

Eventarc routes the event. Workflows controls step order, branching, and retries. Cloud Run functions perform the image-processing tasks.

**Real-World Connection**

The team could add a branch that sends approved images to watermarking and compression while routing flagged images for review. The upload trigger can serve both branches.

**Memory Hook**

Eventarc starts it. Workflows sequences it. Functions process it.

**30-Second Exam Takeaway**

For an upload-driven pipeline with a changing set of processing steps, route Cloud Storage object-finalized events through Eventarc to Workflows. Keep scanning and labeling as separate steps so the sequence can evolve.

**Official References**

  * [Eventarc — Trigger Workflows with direct events from Cloud Storage. ](https://docs.cloud.google.com/eventarc/standard/docs/workflows/quickstart-storage)Documents the object-finalized trigger and the event data passed to Workflows. 

  * [**Workflows — Invoke Cloud Run functions or Cloud Run.**](https://docs.cloud.google.com/workflows/docs/calling-run-functions) Explains authenticated function calls from workflow steps. 

  * [**Cloud Vision API — Detect explicit content with SafeSearch**](https://docs.cloud.google.com/vision/docs/detecting-safe-search)**.** Describes supported categories and the likelihood values used to make moderation decisions.

---

## Question 16

*Domain 2: Building and Testing Applications*

Your team needs to strengthen software supply chain controls for services running on Cloud Run. Container builds must produce authenticated, forge-resistant provenance that meets SLSA Build Level 3. Cloud Run must also block deployments of images without the required build attestation. Which approach meets both requirements?

- [ ] A. Have developers build container images on their workstations and publish them to Artifact Registry using immutable version tags.
- [ ] B. Use Cloud Deploy to generate signed build provenance for each container image as it moves through the delivery pipeline.
- [x] C. Build the images with Cloud Build and require verified provenance. Configure Binary Authorization on the Cloud Run services to require an attestation from the trusted build pipeline.
- [ ] D. Build the images with Cloud Build and use Cloud Scheduler to trigger deployments to target environments in a defined sequence.

### Explanation

**Correct Answer**

**C.** Build the images with Cloud Build and require verified provenance. Configure Binary Authorization on the Cloud Run services to require an attestation from the trusted build pipeline.

**Exam Reasoning Explanation**

The requirement spans two stages. Cloud Build produces verifiable evidence about how an image was built. Binary Authorization checks the image’s attestation when Cloud Run deploys a new revision and blocks deployments that fail the policy.

**Key Exam Clues**

  * “SLSA Build Level 3” calls for a build platform capable of generating forge-resistant provenance.

  * “authenticated, forge-resistant provenance” requires evidence tied to the trusted builder and the output image digest.

  * “block deployments” calls for a policy enforced on the Cloud Run services.

**Why This Is Correct**

Cloud Build supports generating provenance that meets SLSA Build Level 3. <https://docs.cloud.google.com/build/docs/securing-builds/generate-validate-build-provenance>

Publish the image to Artifact Registry through the build configuration’s `images` field and set `requestedVerifyOption` to `VERIFIED` so the build fails if provenance generation fails. Then enforce a Binary Authorization policy on the Cloud Run services that requires an attestation from the trusted build pipeline.

**Why the Other Options Are Not the Best Fit**

  * **A. Violates Requirement.** Immutable tags prevent a tag from being reassigned to another image. They provide no evidence about how a workstation built the image.

  * **B. Different Use Case.** Cloud Deploy manages promotion through delivery targets. Build provenance comes from the build platform that produced the image.

  * **D. Violates Requirement.** Cloud Scheduler controls when deployment requests run. The proposed design leaves attestation verification unenforced at deployment.

**Exam Trap**

A successful build and an immutable tag identify an artifact you can deploy. Provenance explains how it was produced, and an attestation policy makes verification a condition of deployment.

**Foundation Concept**

Build provenance records the builder, inputs, and output digest. Binary Authorization uses signed attestations tied to the digest to enforce deployment rules.

**Real-World Connection**

A release pipeline can promote the same image digest from staging to production. Cloud Run checks the attestation for that digest when it deploys the production revision.

**Memory Hook**

Cloud Build produces the evidence. Binary Authorization enforces the deployment rule.

**30-Second Exam Takeaway**

Configure Cloud Build to generate and require SLSA Build Level 3 provenance. On Cloud Run, enforce a Binary Authorization policy that requires the trusted build attestation.

**Official References**

  * [Cloud Build — Generate and validate build provenance. ](https://docs.cloud.google.com/build/docs/securing-builds/generate-validate-build-provenance)Documents SLSA Level 3 support, the `images` field, and `requestedVerifyOption`. 

  * [**Cloud Build — Securing image deployments to Cloud Run and Google Kubernetes Engine.**](https://docs.cloud.google.com/build/docs/securing-builds/secure-deployments-to-run-gke) Explains how Cloud Build attestations and Binary Authorization work together to block unapproved images. 

  * [Cloud Deploy — Overview. ](https://docs.cloud.google.com/deploy/docs/overview)Describes release promotion through an ordered sequence of deployment targets.

---

## Question 17

*Domain 2: Building and Testing Applications*

Your team is releasing an e-commerce update that includes a feature dependent on a third-party service. The service will launch in a few days, and its reliability is still unknown. You need to deploy the application update now, expose the feature to a small group once the dependency is ready, and be able to disable the feature quickly while keeping the release live. What should you do?

- [x] A. Deploy the code with the feature flag off. Once the dependency is available, enable the feature for a small user cohort and expand access gradually as reliability is confirmed.
- [ ] B. Stage the new version in a separate environment, then switch all users to it in a single blue/green cutover.
- [ ] C. Run the old and new application versions side by side and route separate user cohorts to them in an A/B deployment.
- [ ] D. Use a rolling update to replace a small batch of application instances first, then update more instances over time.

### Explanation

**Correct Answer**

**A.** Deploy the code with the feature flag off. Once the dependency is available, enable the feature for a small user cohort and expand access gradually as reliability is confirmed.

**Exam Reasoning Explanation**

The team needs separate controls for deploying the release and exposing the feature. A runtime flag keeps users on the existing path while the dependency is unavailable. If errors rise after launch, the team can turn off the feature through configuration while the deployed release continues serving traffic.

**Key Exam Clues**

  * “deploy the application update now” means code deployment must precede feature activation.

  * “expose the feature to a small group” calls for controlled user targeting.

  * “disable the feature quickly while keeping the release live” calls for a feature-level rollback.

**Why This Is Correct**

Google Cloud documents feature flags as a runtime control for feature availability that can be changed without redeploying code. <https://docs.cloud.google.com/app-lifecycle-manager/flags/flags-overview>

Place the third-party call behind the flag and use the existing application path when the flag is off. Once the dependency is ready, monitor errors and latency in the first cohort before expanding access.

**Why the Other Options Are Not the Best Fit**

  * **B. Technically Possible but Not Best.** Blue/green allows fast traffic reversal, but the proposed cutover exposes all users at once. Reversing it switches users back to the entire previous version.

  * **C. Technically Possible but Not Best.** This A/B design can limit exposure by cohort. Removing the feature requires routing that cohort back to a different application version.

  * **D. Different Use Case.** A rolling update controls how quickly infrastructure replaces application instances. It gives no independent control over which users can access the feature.

**Exam Trap**

A gradual instance rollout controls how much infrastructure runs the new version. A feature flag controls who can use the new behavior within the deployed version.

**Foundation Concept**

Deployment puts code into production. Release makes that code’s behavior available to users. A feature flag lets the team control those events independently.

**Real-World Connection**

An e-commerce team can deploy a new shipping estimate integration with the flag off. If the provider times out during a limited launch, the team can turn off the integration and continue serving the existing shipping estimates.

**Memory Hook**

Deploy with the flag off. Expand by cohort. Disable the feature if the dependency fails.

**30-Second Exam Takeaway**

When an uncertain dependency affects one feature, deploy the code behind a runtime flag. Start with limited exposure and use the flag to disable the feature while keeping the release live.

**Official References**

  * [**Google Cloud — Feature flags overview.**](https://docs.cloud.google.com/app-lifecycle-manager/flags/flags-overview) Explains runtime control of feature availability without redeployment. 

  * [**Firebase — About Remote Config rollouts.**](https://firebase.google.com/docs/remote-config/rollouts/about) Covers percentage-based exposure, reverting a rollout, and how rollouts relate to A/B testing. 

  * [AWS — Use staggered deployment and release strategies. ](https://docs.aws.amazon.com/wellarchitected/latest/devops-guidance/dl.ads.3-use-staggered-deployment-and-release-strategies.html)Describes rolling deployments and blue/green traffic cutovers.

---

## Question 18

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are designing a public API backed by microservices on GKE. Clients use OAuth 2.0 bearer tokens, and requests with a valid token that lacks the required scope must receive HTTP `403 Forbidden`. The API also needs DDoS protection and filtering for SQL injection and cross-site scripting (XSS). Which architecture meets these requirements?

- [x] A. Expose Apigee through an external Application Load Balancer protected by Cloud Armor. Enforce OAuth 2.0 token and scope checks in Apigee before forwarding requests to GKE.
- [ ] B. Put an external Application Load Balancer with Cloud Armor and reCAPTCHA in front of GKE, and route requests directly to the application.
- [ ] C. Run Apache HTTP Server on Cloud Run as a public reverse proxy and configure it to forward valid requests to the API on GKE.
- [ ] D. Configure Cloud Service Mesh with an OpenID Connect identity provider, expose the API through an Istio ingress gateway, and restrict ingress with VPC firewall rules.

### Explanation

**Correct Answer**

**A.** Expose Apigee through an external Application Load Balancer protected by Cloud Armor. Enforce OAuth 2.0 token and scope checks in Apigee before forwarding requests to GKE.

**Exam Reasoning Explanation**

The public API needs two controls. Cloud Armor mitigates DDoS attacks and filters malicious requests at the load balancer. Apigee validates access tokens and checks whether each caller has permission to invoke the requested operation.

**Key Exam Clues**

  * “DDoS protection and filtering” calls for edge protection with web application firewall rules.

  * “OAuth 2.0 bearer tokens” calls for token validation at the API proxy.

  * “valid token that lacks the required scope” means the caller authenticated successfully but lacks permission, which calls for HTTP `403 Forbidden`.

**Why This Is Correct**

Cloud Armor provides DDoS protection for supported external load balancers and preconfigured WAF rules for SQL injection and XSS. <https://docs.cloud.google.com/armor/docs/cloud-armor-overview>

Enable the relevant WAF rules on the load balancer’s security policy. For tokens issued by Apigee, use the `OAuthV2` policy with `VerifyAccessToken` and the scope required for each operation. Insufficient scope produces HTTP `403`. Forward authorized requests to GKE through a backend connection that keeps the API behind the proxy.

**Why the Other Options Are Not the Best Fit**

  * **B. Violates Requirement.** Cloud Armor provides edge protection, and reCAPTCHA helps evaluate bot risk. This design lacks a component that validates OAuth tokens and checks scopes.

  * **C. Violates Requirement.** A reverse proxy can route and filter requests. The proposed configuration leaves out managed DDoS protection and the required WAF rules.

  * **D. Violates Requirement.** Cloud Service Mesh can enforce identity-based access, and VPC firewall rules can restrict network ingress. Those controls leave the public endpoint without the required DDoS and application-layer protections.

**Exam Trap**

HTTP `403` indicates insufficient permission in this OAuth scenario. An expired or invalid token typically produces HTTP `401`.

**Foundation Concept**

Edge protection evaluates traffic patterns and request content. API authorization evaluates what an authenticated caller may do. A request must pass both controls before it reaches the backend.

**Real-World Connection**

A shopper’s token might allow reading orders but lack the scope to cancel one. Apigee rejects the cancellation with `403`, while Cloud Armor filters attack traffic before it reaches the proxy.

**Memory Hook**

Cloud Armor filters traffic. Apigee checks API permissions.

**30-Second Exam Takeaway**

For a public GKE API that needs both WAF protection and OAuth scope enforcement, put Apigee behind a Cloud Armor-protected external Application Load Balancer. Enforce the required scope before forwarding requests to GKE.

**Official References**

  * [Cloud Armor — Overview. ](https://docs.cloud.google.com/armor/docs/cloud-armor-overview)Covers DDoS mitigation and preconfigured protections against SQL injection and XSS. 

  * [**Apigee — OAuthV2 policy.**](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/oauthv2-policy) Documents access-token verification and the HTTP `403` response for insufficient scope. 

  * [Apigee — Architecture overview. ](https://docs.cloud.google.com/apigee/docs/api-platform/architecture/overview)Describes external load balancing in front of Apigee and private routing from Apigee to backend services.

---

## Question 19

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are compiling a compliance report that requires current Artifact Analysis vulnerability findings for a specific set of container images. The images are still in Artifact Registry, but they have not been pulled in more than 30 days and their findings are stale. What should you do?

- [ ] A. Search Cloud Trace for spans containing the original vulnerability findings.
- [ ] B. Create a Pub/Sub pull subscription to receive Artifact Analysis notifications for the images.
- [ ] C. Search Cloud Storage buckets for archived Artifact Analysis scan files.
- [x] D. Pull the affected images from Artifact Registry or push them again, then retrieve the refreshed vulnerability findings.

### Explanation

**Correct Answer**

**D.** Pull the affected images from Artifact Registry or push them again, then retrieve the refreshed vulnerability findings.

**Exam Reasoning Explanation**

Artifact Analysis stops continuously updating vulnerability metadata when an image has gone 30 days without a pull. Pulling the affected image again refreshes its scan metadata so the report can use current findings.

**Key Exam Clues**

  * “current Artifact Analysis vulnerability findings” calls for refreshing the metadata.

  * “still in Artifact Registry” means the original image versions are available to pull.

  * “more than 30 days” identifies the continuous analysis window.

**Why This Is Correct**

Google Cloud documents pulling an image from Artifact Registry to rescan it when its vulnerability metadata is stale or archived. Refreshing the metadata can take up to 24 hours.

<https://docs.cloud.google.com/artifact-analysis/docs/scan-os-automatically>

Use the image digest to select the exact version required by the report. Once analysis completes, retrieve its vulnerability occurrences from Artifact Analysis.

**Why the Other Options Are Not the Best Fit**

  * **A. Different Use Case.** Cloud Trace collects request spans and latency data. Artifact Analysis serves the vulnerability occurrences for container images.

  * **B. Different Use Case.** Pub/Sub delivers notifications when notes or occurrences change. Creating a subscription does not refresh stale findings.

  * **C. Incorrect.** Artifact Analysis exposes archived metadata through its API. Searching Cloud Storage buckets does not refresh that metadata.

**Exam Trap**

The 30-day window is based on the last image pull. Findings become stale after that window. Artifact Analysis archives them after they have been stale for more than 90 days.

**Foundation Concept**

An image digest identifies fixed image content. Its vulnerability findings can change as new advisories become available, even though the image itself is unchanged.

**Real-World Connection**

For an older release, a compliance team can pull its stored digest and report the vulnerabilities currently associated with that exact artifact.

**Memory Hook**

Stale image findings? Pull the digest, then query the occurrences.

**30-Second Exam Takeaway**

When an Artifact Registry image falls outside the 30-day continuous analysis window, pull it again to refresh its vulnerability metadata. Allow up to 24 hours, then retrieve the findings for that digest.

**Official References**

  * [Artifact Analysis — Scan OS packages automatically. ](https://docs.cloud.google.com/artifact-analysis/docs/scan-os-automatically)Documents the 30-day window, archive behavior, and how to refresh findings. 

  * [Artifact Analysis — Investigate vulnerabilities. ](https://docs.cloud.google.com/artifact-analysis/docs/investigate-vulnerabilities)Shows how to query image findings and explains rescanning by pushing an image again. 

  * [**Artifact Analysis — Configure Pub/Sub notifications.**](https://docs.cloud.google.com/artifact-analysis/docs/pub-sub-notifications) Explains notifications for new or updated findings.

---

## Question 20

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

A Python job processes millions of customer record files in a dedicated Cloud Storage bucket. The job must permanently delete the files as soon as processing finishes and confirm deletion before reporting success. You need to reuse the bucket for future runs. Object Versioning and soft delete are disabled, and the files are eligible for permanent deletion. Which approach minimizes API round trips during cleanup?

- [ ] A. Run `gcloud storage rm --recursive gs://BUCKET_NAME/` when the job finishes.
- [ ] B. Delete the bucket through the Google Cloud console after the job finishes.
- [ ] C. Configure Object Lifecycle Management to delete the files when the job finishes.
- [x] D. Add a final Python step that submits batched object deletions to the Cloud Storage JSON API and checks each deletion result.

### Explanation

**Correct Answer**

**D.** Add a final Python step that submits batched object deletions to the Cloud Storage JSON API and checks each deletion result.

**Exam Reasoning Explanation**

The Python job can start cleanup as soon as processing ends. Batching reduces HTTP round trips, and checking each result lets the job confirm deletion before reporting success. The API deletes the objects while preserving the bucket for the next run.

**Key Exam Clues**

  * “millions of customer record files” makes per-object network overhead significant.

  * “confirm deletion before reporting success” makes cleanup part of the job’s completion criteria.

  * “reuse the bucket” limits deletion to the objects.

**Why This Is Correct**

The Cloud Storage JSON API can combine up to 100 individual API calls into one HTTP batch request, reducing network overhead for bulk deletes. `https://docs.cloud.google.com/storage/docs/batch`

Submit multiple batches and check each object’s response. Retry transient failures and report success only after confirming that every target object is gone.

**Why the Other Options Are Not the Best Fit**

  * **A. Violates Requirement.** The recursive command targets the bucket itself. It deletes the contents and then deletes the bucket.

  * **B. Violates Requirement.** Deleting the bucket through the console removes a resource needed for future runs and requires manual intervention.

  * **C. Violates Requirement.** Lifecycle rules run asynchronously when objects meet configured conditions. They do not use the Python job’s completion as a deletion trigger.

**Exam Trap**

An HTTP batch contains independent operations. Check the individual results because some deletions can fail even when the batch receives a response.

**Foundation Concept**

Batching changes how delete requests are transmitted. Bucket settings such as soft delete and Object Versioning determine what remains recoverable after a delete.

**Real-World Connection**

A processing job can handle a failed delete by retrying that object’s operation. It can confirm cleanup without repeating the completed file processing.

**Memory Hook**

Batch the deletes, check each result, keep the bucket.

**30-Second Exam Takeaway**

For cleanup tied to job completion, call the Cloud Storage JSON API from the job. Group up to 100 deletes per request and verify every result before reporting success.

**Official References**

  * [Cloud Storage — Send batch requests. ](https://docs.cloud.google.com/storage/docs/batch)Documents the batch size and individual subrequest responses. 

  * [Cloud Storage — Object Lifecycle Management. ](https://docs.cloud.google.com/storage/docs/lifecycle)Explains lifecycle conditions and asynchronous execution. 

  * [**Google Cloud CLI**](https://docs.cloud.google.com/sdk/gcloud/reference/storage/rm)**—**`**gcloud storage rm**`**.** Documents that recursive deletion of a bucket URI deletes the bucket as well as its contents.

---

## Question 21

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You lead a risk calculation service on Cloud Run at a regulated financial company. An organization policy requires Binary Authorization, and the deployment policy requires attestations from a single trusted attestor. Routine CI/CD deployments occur during a 1-hour change window that starts at 11 PM local time.

A critical security fix must go live before that window, and the new image’s attestation will not be available in time. Your company’s emergency change procedure permits a deployment-specific exception with manager approval, which you have received by email. What should you do?

- [ ] A. Temporarily relax the organization policy, disable Binary Authorization on the service, and deploy the hotfix.
- [ ] B. Sign the hotfix with your private key and ask the project administrator to replace the public key in the existing attestor.
- [x] C. Use Cloud Run’s breakglass procedure for the hotfix deployment and record the emergency justification.
- [ ] D. Add the hotfix image to the Binary Authorization exemption list and deploy it.

### Explanation

**Correct Answer**

**C.** Use Cloud Run’s breakglass procedure for the hotfix deployment and record the emergency justification.

**Exam Reasoning Explanation**

The company has approved a specific emergency deployment. Breakglass lets Cloud Run deploy that revision despite the missing attestation and creates an audit record for the exception.

**Key Exam Clues**

  * “requires Binary Authorization” establishes the normal deployment control.

  * “attestation will not be available in time” explains why this image cannot pass the standard check.

  * “deployment-specific exception with manager approval” points to an authorized, auditable override.

**Why This Is Correct**

Cloud Run provides a breakglass action for deploying an image that fails Binary Authorization policy. It records the action and its justification in Cloud Audit Logs. <https://docs.cloud.google.com/binary-authorization/docs/run/using-breakglass-cloud-run>

Use the approved emergency procedure for this revision and reference the incident or change record in the justification. The justification gives reviewers a record they can reconcile with the manager’s approval.

**Why the Other Options Are Not the Best Fit**

  * **A. Violates Requirement.** Changing the organization policy alters a broader control than the approved exception requires.

  * **B. Violates Requirement.** Replacing the shared attestor’s public key changes which signatures it trusts. Images signed with the previous key could fail verification in future deployments.

  * **D. Technically Possible but Not Best.** An exemption is a policy change that continues to apply to matching images until removed. The approval covers one emergency deployment.

**Exam Trap**

The approval email authorizes the emergency procedure. Binary Authorization still requires a verifiable attestation for the normal deployment path.

**Foundation Concept**

An attestation is cryptographic evidence tied to an image. A breakglass record captures why an authorized operator made an exception for a deployment.

**Real-World Connection**

A release engineer can reference the incident and emergency change record in the breakglass justification. Reviewers can then match the Cloud Audit Logs event to the approved hotfix.

**Memory Hook**

Approved emergency deployment: use breakglass and record the reason.

**30-Second Exam Takeaway**

When a critical Cloud Run fix has an approved emergency exception and its attestation is unavailable, use deployment-specific breakglass. Enter the justification so the deployment is auditable.

**Official References**

  * [**Binary Authorization — Use breakglass on Cloud Run**](https://docs.cloud.google.com/binary-authorization/docs/run/using-breakglass-cloud-run)**.** Documents the emergency procedure, justification, and audit logging. 

  * [**Binary Authorization — Key concepts.**](https://docs.cloud.google.com/binary-authorization/docs/key-concepts) Explains how attestors use public keys to verify image attestations. 

  * [**Binary Authorization — Policy YAML reference**](https://docs.cloud.google.com/binary-authorization/docs/policy-yaml-reference)**.** Describes image exemption patterns and their effect on enforcement.

---

## Question 22

*Domain 4: Integrating Applications with Google Cloud Services*

Your Cloud Run service uses the built-in Cloud SQL integration to connect to a Cloud SQL instance in another project. The service account belongs to the Cloud Run project and already has the Cloud SQL Client role in the database project. The connection fails with a Cloud SQL Admin API enablement error, even though the API is enabled in the database project. What should you do?

- [x] A. Ensure the Cloud SQL Admin API is enabled in both the Cloud Run project and the Cloud SQL instance project.
- [ ] B. Request a higher Cloud SQL Admin API quota for the Cloud SQL Auth Proxy.
- [ ] C. Grant the Cloud Run service account another IAM role that includes `cloudsql.instances.connect` in the database project.
- [ ] D. Migrate the Cloud SQL instance to the project that hosts the Cloud Run service.

### Explanation

**Correct Answer**

**A.** Ensure the Cloud SQL Admin API is enabled in both the Cloud Run project and the Cloud SQL instance project.

**Exam Reasoning Explanation**

The Cloud SQL Client role already authorizes the service account to connect to the instance. The proxy also needs the Cloud SQL Admin API enabled in both projects. Since the database project already has it enabled, enable it in the Cloud Run project.

**Key Exam Clues**

  * “in another project” triggers the cross-project setup requirements.

  * “already has the Cloud SQL Client role” confirms that the service account has the Cloud SQL connection permission.

  * “API enablement error” identifies the missing prerequisite.

**Why This Is Correct**

When the authorizing service account and the Cloud SQL instance belong to different Google Cloud projects, Google requires the Cloud SQL Admin API to be enabled in both projects. <https://docs.cloud.google.com/sql/docs/postgres/connect-run>

The built-in Cloud Run integration uses the Cloud SQL Auth Proxy, which calls this API. Keep the Cloud SQL Client grant on the runtime service account in the project that hosts the instance.

**Why the Other Options Are Not the Best Fit**

  * **B. Different Use Case.** More quota helps when the proxy exceeds API usage limits. An API enablement error requires enabling the API in the relevant project.

  * **C. Incorrect.** `roles/cloudsql.client` already includes `cloudsql.instances.connect` and `cloudsql.instances.get`. Another grant would duplicate the existing permissions.

  * **D. Technically Possible but Not Best.** Cloud SQL supports cross-project connections. Migrating the database adds a cutover to resolve an API configuration issue.

**Exam Trap**

An IAM grant and API enablement are separate. A service account can have permission to connect while a required API is disabled in its project.

**Foundation Concept**

API enablement lets a project use the Cloud SQL Admin API. IAM controls whether a principal can connect to the instance. Database authentication controls its login to the database engine.

**Real-World Connection**

An application team can run Cloud Run in its own project while a platform team manages Cloud SQL centrally. Both projects enable the API, and the platform team grants Cloud SQL Client to the application’s runtime identity in the database project.

**Memory Hook**

Cross-project Cloud SQL: enable the API in both projects and grant access in the instance project.

**30-Second Exam Takeaway**

If Cloud Run connects to Cloud SQL across projects and the runtime identity already has Cloud SQL Client, check API enablement in both projects. An enablement error points to service configuration before IAM or quota changes.

**Official References**

  * [**Cloud SQL — Connect from Cloud Run.**](https://docs.cloud.google.com/sql/docs/postgres/connect-run) Documents the cross-project API enablement and IAM requirements. 

  * [IAM — Cloud SQL roles and permissions. ](https://docs.cloud.google.com/iam/docs/roles-permissions/cloudsql)Lists the permissions included in `roles/cloudsql.client`. 

  * [Cloud SQL — Quotas and limits. ](https://docs.cloud.google.com/sql/docs/quotas)Explains Cloud SQL Admin API quotas and per-project accounting.

---

## Question 23

*Domain 3: Configuring Cloud-Native Applications for Deployment*

You have tested a Python script that reads uploaded files from Cloud Storage and writes extracted records to Bigtable. The `python-script` service account already has the Bigtable User role on the destination table. The code will run in the same Google Cloud project as the source bucket. Processing should start when each upload completes. Which deployment follows Google-recommended authentication practices?

- [ ] A.
    Deploy the code as a Cloud Run function with a Cloud Storage upload trigger.
    Create and distribute a key for the `python-script` service account.
- [ ] B.
    Deploy the code as a containerized Cloud Run service and use Cloud Scheduler to invoke it every minute.
    Attach `python-script` as the runtime service account and grant access through IAM.
- [ ] C.
    Deploy the code as a containerized Cloud Run service and use Cloud Scheduler to invoke it every minute.
    Create and distribute a key for the `python-script` service account.
- [x] D.
    Deploy the code as a Cloud Run function with an Eventarc trigger for finalized objects in the source bucket.
    Attach `python-script` as the runtime service account and use Application Default Credentials with the required IAM permissions.

### Explanation

**Correct Answer**

**D.**

  1. Deploy the code as a Cloud Run function with an Eventarc trigger for finalized objects in the source bucket.

  2. Attach `python-script` as the runtime service account and use Application Default Credentials with the required IAM permissions.

**Exam Reasoning Explanation**

The object-finalized event starts processing after Cloud Storage finishes writing the file. The attached service account gives the function an identity for reading the object and writing to Bigtable without distributing a private key.

**Key Exam Clues**

  * “when each upload completes” points to an object-finalized event.

  * “`python-script` service account already has the Bigtable User role” means the deployment can use that account’s existing write access.

  * “Google-recommended authentication practices” favors credentials from the attached runtime identity.

**Why This Is Correct**

Cloud Run supports Eventarc triggers for `google.cloud.storage.object.v1.finalized` events filtered to a specific bucket. <https://docs.cloud.google.com/run/docs/triggering/storage-triggers>

Give the trigger’s identity permission to invoke the function. For the function’s own API calls, attach `python-script` and grant it Storage Object Viewer on the source bucket. The client libraries use Application Default Credentials, and the existing Bigtable User grant permits writes to the destination table.

**Why the Other Options Are Not the Best Fit**

  * **A. Technically Possible but Not Best.** The upload trigger meets the timing requirement. Exporting a key adds a long-lived credential to distribute, protect, and rotate.

  * **B. Different Use Case.** The attached identity is appropriate, but a schedule starts the service every minute. The service would still have to discover which files arrived since its last run.

  * **C. Technically Possible but Not Best.** This design adds both polling and management of a long-lived private key.

**Exam Trap**

Permission to invoke the function is separate from permission to read the file. The Eventarc identity handles invocation, and the function’s runtime identity handles the Cloud Storage and Bigtable calls.

**Foundation Concept**

Application Default Credentials let the same Python client code use development credentials locally and the attached service account in production.

**Real-World Connection**

When a partner uploads a file, Eventarc identifies the object that finished uploading. The function can read that object directly, avoiding a repeated scan of the entire bucket.

**Memory Hook**

Eventarc starts the work. The attached account authorizes it.

**30-Second Exam Takeaway**

For processing that starts after each Cloud Storage upload, use a Cloud Run function with an Eventarc object-finalized trigger. Attach the workload’s service account and grant source read and destination write permissions through IAM.

**Official References**

  * [**Cloud Run — Create triggers from Cloud Storage events**](https://docs.cloud.google.com/run/docs/triggering/storage-triggers)**.** Documents finalized-object events, bucket filters, and trigger invocation permissions. 

  * [**Google Cloud Authentication — Set up ADC with an attached service account**](https://docs.cloud.google.com/docs/authentication/set-up-adc-attached-service-account)**.** Explains the preferred production authentication method for supported Google Cloud workloads. 

  * [**Bigtable — Access control with IAM**](https://docs.cloud.google.com/bigtable/docs/access-control)**.** Documents the read and write permissions granted by Bigtable User.

---

## Question 24

*Domain 2: Building and Testing Applications*

Your team uses a shared Git repository at a large organization. You want to catch integration problems earlier and deliver software changes more frequently. Which source control workflow follows Google’s recommended practices?

- [ ] A. Have each group work on a shared feature branch and merge it into `main` before each major release.
- [x] B. Have developers make small changes on short-lived branches and merge them into `main` at least daily after automated checks pass.
- [ ] C. Have developers commit directly to `main` before each product release, then run integration tests and revert changes that cause problems.
- [ ] D. Have each group work in its own copy of the repository and merge its changes back into the shared repository before each product release.

### Explanation

**Correct Answer**

**B.** Have developers make small changes on short-lived branches and merge them into `main` at least daily after automated checks pass.

**Exam Reasoning Explanation**

Small, frequent merges limit how far developers’ work diverges from `main`. Automated checks give the team feedback while each change is still easy to understand and fix.

**Key Exam Clues**

  * “shared Git repository” gives developers a common integration branch.

  * “catch integration problems earlier” favors testing changes as they are integrated.

  * “deliver software changes more frequently” favors small batches and frequent merges.

**Why This Is Correct**

DORA’s trunk-based development guidance calls for developers to split work into small batches and merge into the shared trunk at least daily. <https://dora.dev/capabilities/trunk-based-development/>

Keep branches short-lived and run automated checks before merging. Run the build and tests on `main` after each merge to verify that the combined code still works.

**Why the Other Options Are Not the Best Fit**

  * **A. Technically Possible but Not Best.** Keeping group changes on feature branches until a major release allows them to diverge and makes the eventual merge larger.

  * **C. Technically Possible but Not Best.** Direct commits can fit trunk-based development. This workflow delays both integration and testing until the release, when fixes can delay shipment.

  * **D. Technically Possible but Not Best.** Teams can collaborate through repository copies, but merging them only before a release delays feedback about how their changes work together.

**Exam Trap**

The deciding factor is how often changes reach `main`. A developer can commit to a branch every day while the shared codebase goes weeks without seeing those changes.

**Foundation Concept**

Trunk-based development defines how often changes are integrated. Continuous integration adds automated builds and tests to verify those changes together.

**Real-World Connection**

A team can merge a backward-compatible API field first, then merge the client change that uses it. Each change is validated independently, and both teams can build on the updated `main` branch.

**Memory Hook**

Small changes. Short branches. Daily merges.

**30-Second Exam Takeaway**

Choose trunk-based development for earlier integration feedback. Merge small changes into `main` at least daily and use fast automated checks to keep the shared branch working.

**Official References**

  * [**DORA — Trunk-based development.**](https://dora.dev/capabilities/trunk-based-development/) Explains small batches, short-lived branches, and daily integration. 

  * [**DORA — Continuous integration.**](https://dora.dev/capabilities/continuous-integration/) Describes automated testing before and after merges.

  * [**Google Cloud — Re-architecting to cloud native.**](https://cloud.google.com/resources/rearchitecting-to-cloud-native) Recommends integrating into a shared mainline at least daily and verifying each integration with automated tests.

---

## Question 25

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are building an e-commerce application that must update related database rows in a single atomic transaction and read the latest committed data. Company policy requires records to become eligible for automatic deletion 30 days after creation. Background cleanup is acceptable. Which design meets these requirements with the least operational effort?

- [ ] A. Use Bigtable and configure a table-level time-to-live policy that deletes rows based on their creation timestamp.
- [ ] B. Use Spanner and configure Knowledge Catalog to delete records 30 days after creation.
- [x] C. Use Spanner with strong reads and a time-to-live policy that makes rows eligible for deletion 30 days after creation.
- [ ] D. Use Bigtable and configure a column-family garbage collection policy that expires cells 30 days after their timestamps.

### Explanation

**Correct Answer**

**C.** Use Spanner with strong reads and a time-to-live policy that makes rows eligible for deletion 30 days after creation.

**Exam Reasoning Explanation**

Spanner can commit updates to related rows atomically and serve strong reads of committed data. A built-in row deletion policy handles retention without a separate cleanup job.

**Key Exam Clues**

  * “a single atomic transaction” requires all related row updates to commit together.

  * “latest committed data” calls for strong reads.

  * “background cleanup is acceptable” makes a managed TTL policy suitable for the 30-day retention rule.

**Why This Is Correct**

Spanner supports a table-level TTL policy that deletes eligible rows in background batches. Deletion typically occurs within 72 hours of expiration. <https://docs.cloud.google.com/spanner/docs/ttl>

For a GoogleSQL table, set `ROW DELETION POLICY (OLDER_THAN(created_at, INTERVAL 30 DAY))`. Use a read-write transaction for the related updates and strong reads to see transactions committed before the read began.

**Why the Other Options Are Not the Best Fit**

  * **A. Incorrect.** Bigtable applies age-based retention to cell versions through column-family garbage collection. The proposed table-level row deletion policy is unavailable.

  * **B. Different Use Case.** Knowledge Catalog manages metadata and supports data discovery and governance. Spanner’s row deletion policy handles record expiration.

  * **D. Violates Requirement.** Bigtable supports age-based garbage collection, but its transaction atomicity is limited to a single row.

**Exam Trap**

A 30-day TTL sets when a row becomes eligible for deletion. Spanner performs the cleanup asynchronously, so the row can remain visible briefly after it expires.

**Foundation Concept**

Atomicity determines which writes commit together. Read consistency determines which committed writes a reader sees. TTL determines when a record becomes eligible for cleanup.

**Real-World Connection**

A checkout flow can commit an inventory reservation and its related availability update together. A TTL on the short-lived reservations table can remove old records without a scheduled cleanup job.

**Memory Hook**

Atomic updates across rows and automatic expiry: Spanner with TTL.

**30-Second Exam Takeaway**

Choose Spanner when the application needs multi-row transactions and strong reads. Set a 30-day row deletion policy when the retention requirement allows asynchronous cleanup.

**Official References**

  * [**Spanner — Time to live overview**](https://docs.cloud.google.com/spanner/docs/ttl)**.** Explains row expiration, background deletion, and typical cleanup timing. 

  * [**Spanner — Transactions overview.**](https://docs.cloud.google.com/spanner/docs/transactions) Documents atomic read-write transactions and external consistency under the default serializable isolation level. 

  * [**Bigtable — Routing options**](https://docs.cloud.google.com/bigtable/docs/routing)**.** Explains Bigtable’s single-row transaction boundary.

---

## Question 26

*Domain 2: Building and Testing Applications*

Your production microservices application has experienced several reliability incidents. You need to measure whether critical requests still succeed when a dependency becomes unavailable and how quickly normal service returns afterward. Which testing approach best meets this goal?

- [ ] A. Use Apache JMeter to generate heavy traffic on critical endpoints and measure performance under load.
- [ ] B. Run end-to-end tests that verify expected interactions between microservices under normal operating conditions.
- [x] C. Run a controlled chaos engineering experiment that introduces a representative failure and measures application behavior and recovery.
- [ ] D. Add unit tests for critical application code to the Cloud Build pipeline and verify that they pass.

### Explanation

**Correct Answer**

**C.** Run a controlled chaos engineering experiment that introduces a representative failure and measures application behavior and recovery.

**Exam Reasoning Explanation**

The team needs evidence about how the system behaves during a failure. A controlled experiment makes the failure observable, so the team can measure the effect on user requests and see whether recovery mechanisms work.

**Key Exam Clues**

  * “a dependency becomes unavailable” identifies the failure to simulate.

  * “whether critical requests still succeed” calls for measuring service behavior during the failure.

  * “how quickly normal service returns” calls for measuring recovery time.

**Why This Is Correct**

Google Cloud recommends simulating failures to assess fault tolerance and verify that a system recovers as intended. <https://docs.cloud.google.com/architecture/framework/reliability/perform-testing-for-recovery-from-failures>

Start with a bounded scenario in a production-like environment. Establish a baseline for request success and latency, simulate the dependency failure, and observe whether fallback activates and service returns within the expected time.

**Why the Other Options Are Not the Best Fit**

  * **A. Different Use Case.** The JMeter test measures capacity and performance under heavy traffic. It leaves the dependency available, so it cannot verify recovery from its failure.

  * **B. Different Use Case.** These end-to-end tests verify normal interactions. The proposed test does not exercise the application’s failure or recovery paths.

  * **D. Different Use Case.** Unit tests can verify isolated error-handling logic. They do not show whether the deployed services recover together.

**Exam Trap**

High load and component failure are different test conditions. A load test can reveal a capacity limit, while a failure experiment can show whether fallback, failover, and recovery work.

**Foundation Concept**

Fault tolerance is the ability to keep serving during a failure. Recoverability is the ability to return to the expected service level afterward. A resilience test measures both.

**Real-World Connection**

A checkout team can simulate a recommendation service outage and verify that customers can still place orders. It can then measure how long recommendations take to resume.

**Memory Hook**

Introduce a controlled failure. Measure impact. Verify recovery.

**30-Second Exam Takeaway**

Use chaos engineering when the question asks how a system behaves during an unexpected failure and whether it recovers. Choose a representative fault and measure user-facing behavior before, during, and after the experiment.

**Official References**

  * [**Google Cloud Well-Architected Framework — Perform testing for recovery from failures**](https://docs.cloud.google.com/architecture/framework/reliability/perform-testing-for-recovery-from-failures)**.** Covers failure simulation, test scope, and recovery objectives. 

  * [Apache JMeter — Getting Started. ](https://jmeter.apache.org/usermanual/get-started.html)Describes running and analyzing load tests.

  * [Cloud Build — Overview. ](https://docs.cloud.google.com/build/docs/overview)Describes running unit and integration tests as build steps.

---

## Question 27

*Domain 4: Integrating Applications with Google Cloud Services*

Your team tests microservices on developer workstations before deploying them to Cloud Run. The services use a Cloud SQL instance whose public IP address was removed. Your workstation has no private route into the VPC, but you need to query the current database for local tests. How should you connect while keeping Cloud SQL private?

- [ ] A. Add your workstation’s public IP address to the Cloud SQL instance’s authorized networks.
- [x] B. Run the Cloud SQL Auth Proxy on an internal Compute Engine VM in the VPC connected to Cloud SQL. Use SSH over Identity-Aware Proxy (IAP) TCP forwarding to reach the proxy from your workstation.
- [ ] C. Start a client VPN tunnel from your workstation directly to a Cloud VPN gateway and connect to the instance’s private IP address.
- [ ] D. Export the database to Cloud Storage and import the export into a local database for testing.

### Explanation

**Correct Answer**

**B.** Run the Cloud SQL Auth Proxy on an internal Compute Engine VM in the VPC connected to Cloud SQL. Use SSH over Identity-Aware Proxy (IAP) TCP forwarding to reach the proxy from your workstation.

**Exam Reasoning Explanation**

The workstation needs a network path to the live database. IAP provides authenticated access to the intermediary VM. The Cloud SQL Auth Proxy runs on that VM, which can reach the instance over its private IP address.

**Key Exam Clues**

  * “public IP address was removed” rules out a direct connection to a public database endpoint.

  * “no private route into the VPC” calls for an intermediary with private reachability.

  * “query the current database” requires a live connection.

**Why This Is Correct**

Google Cloud documents connecting to private Cloud SQL from outside its VPC through an intermediary VM running the Cloud SQL Auth Proxy, with SSH port forwarding over IAP. <https://docs.cloud.google.com/sql/docs/postgres/connect-to-instance-from-outside-vpc>

Run the proxy on the VM with `--private-ip` and forward a local port to the proxy’s loopback listener. The proxy identity needs Cloud SQL connection permissions, and the application uses its authorized database credentials to sign in.

**Why the Other Options Are Not the Best Fit**

  * **A. Incorrect.** An authorized network entry permits traffic from a source address when a route exists. It cannot create a route from the workstation to the private IP address.

  * **C. Incorrect.** Cloud VPN supports site-to-site IPsec tunnels. It does not provide the workstation dial-in connection described here.

  * **D. Violates Requirement.** An export gives you a snapshot. Changes committed after the export are absent from the local copy.

**Exam Trap**

The Cloud SQL Auth Proxy secures the database connection, but it needs a network path to the instance. For a private-only instance, run it where that private address is reachable.

**Foundation Concept**

IAP authorizes tunnel access to the VM. The Cloud SQL Auth Proxy secures the VM-to-database connection. Database credentials authorize the database login.

**Real-World Connection**

A developer can point a locally running microservice at a loopback port and query current records through the tunnel while the database remains private.

**Memory Hook**

IAP reaches the VM. The proxy reaches private Cloud SQL.

**30-Second Exam Takeaway**

When a workstation needs live access to private Cloud SQL and lacks a VPC route, use an intermediary VM with the Cloud SQL Auth Proxy. Reach the proxy’s loopback port through SSH over IAP.

**Official References**

  * [**Cloud SQL — Connect to an instance from outside its VPC.**](https://docs.cloud.google.com/sql/docs/postgres/connect-to-instance-from-outside-vpc) Documents the intermediary VM, `--private-ip`, and IAP port-forwarding pattern.

  * [**Cloud VPN — Overview.**](https://docs.cloud.google.com/network-connectivity/docs/vpn/concepts/overview) Explains the site-to-site IPsec connectivity model. 

  * [**Cloud SQL — Authorize with authorized networks.**](https://docs.cloud.google.com/sql/docs/postgres/authorize-networks) Describes when source IP allowlisting applies to direct connections.

---

## Question 28

*Domain 4: Integrating Applications with Google Cloud Services*

Your Cloud Run application handles a high volume of production traffic. You need to release a new version at the existing service endpoint while limiting the impact of any regression. You also need a quick way to restore traffic to the stable version. Which deployment strategy should you use?

- [ ] A. Test the changes locally with a Cloud Run emulator, then deploy the new version to the production service.
- [ ] B. Run automated tests in Cloud Build, then send 100% of production traffic to the new version when the tests pass. Roll back if issues appear.
- [x] C. Deploy a new revision of the existing Cloud Run service and send it a small percentage of production traffic. Increase its share to 100% in stages if performance meets expectations.
- [ ] D. Deploy the new version as a separate Cloud Run service. Use Cloud Load Balancing to send it a percentage of traffic and increase that share gradually to 100%.

### Explanation

**Correct Answer**

**C.** Deploy a new revision of the existing Cloud Run service and send it a small percentage of production traffic. Increase its share to 100% in stages if performance meets expectations.

**Exam Reasoning Explanation**

Cloud Run can serve traffic from both revisions at the same service endpoint. Sending a small share to the new revision limits initial exposure and lets the team observe its behavior under production conditions. If it regresses, the team can redirect traffic to the stable revision.

**Key Exam Clues**

  * “existing service endpoint” points to traffic splitting between revisions of one service.

  * “limiting the impact” calls for a small initial rollout.

  * “restore traffic to the stable version” calls for a routing change back to the previous revision.

**Why This Is Correct**

Cloud Run supports deploying a revision with no initial traffic, splitting traffic between revisions, and rolling back by reassigning traffic to an earlier revision. <https://docs.cloud.google.com/run/docs/rollouts-rollbacks-traffic-migration>

Start with a small traffic share. Compare the new revision’s error rate and latency with the stable revision. Expand the share when the metrics meet expectations, or return 100% of traffic to the stable revision if they regress.

**Why the Other Options Are Not the Best Fit**

  * **A. Different Use Case.** Local emulation validates behavior before deployment. It gives the team no staged exposure to real production traffic.

  * **B. Technically Possible but Not Best.** Build-time tests reduce risk, but a 100% cutover exposes all traffic to any regression missed by those tests.

  * **D. Technically Possible but Not Best.** A load balancer can stage traffic across separate services. This adds service and routing configuration when the existing service already supports revision-level traffic splitting.

**Exam Trap**

Passing CI tests is a release gate. A canary rollout adds evidence about how the new revision behaves under live traffic before the team exposes everyone to it.

**Foundation Concept**

A Cloud Run service provides a stable endpoint. A revision represents a specific deployment, and traffic allocation can be changed independently of the revision’s code.

**Real-World Connection**

If the new revision slows checkout requests, the team can send traffic back to the stable revision and investigate the regression without rebuilding the previous image.

**Memory Hook**

One service, two revisions. Start small and shift back if needed.

**30-Second Exam Takeaway**

For a high-traffic Cloud Run release, use native revision traffic splitting. Monitor a small canary, increase traffic in stages, and keep the stable revision available for rollback.

**Official References**

  * [Cloud Run — Rollbacks, gradual rollouts, and traffic migration. ](https://docs.cloud.google.com/run/docs/rollouts-rollbacks-traffic-migration)Documents no-traffic deployments, revision splits, and rollback. 

  * [**Cloud Deploy — Canary deployments to Cloud Run.**](https://docs.cloud.google.com/deploy/docs/deployment-strategies/canary/cloud-run) Explains how the existing service distributes traffic between stable and new revisions. 

  * [**Cloud Run — Test a service locally.**](https://docs.cloud.google.com/run/docs/testing/local) Describes what local Cloud Run emulation supports.

---

## Question 29

*Domain 4: Integrating Applications with Google Cloud Services*

You are building a shopping cart for an e-commerce site. A signed-in shopper can add an item on a phone and then open the cart on a desktop. Both clients must see the same cart, and a fresh read must reflect the latest committed changes. How should you store the carts?

- [ ] A. Store carts in a Spanner table and use each shopper’s encrypted password as the primary key.
- [ ] B. Store carts in a dedicated Memorystore for Redis instance and use each shopper’s IP address as the key.
- [ ] C. Store the cart contents in a `shopping-cart` HTTP cookie on each client.
- [x] D. Store one cart document per shopper in a shared Firestore database and use the shopper’s stable account ID as the document ID.

### Explanation

**Correct Answer**

**D.** Store one cart document per shopper in a shared Firestore database and use the shopper’s stable account ID as the document ID.

**Exam Reasoning Explanation**

The cart belongs to the signed-in account. Both clients resolve the same account ID to the same Firestore document, so each can read the cart updates committed by the other.

**Key Exam Clues**

  * “signed-in shopper” provides a stable account identity.

  * “on a phone” and “on a desktop” call for shared server-side storage.

  * “latest committed changes” calls for strongly consistent reads from the database.

**Why This Is Correct**

Firestore reads are strongly consistent by default and reflect writes committed before the read begins. <https://docs.cloud.google.com/firestore/native/docs/understand-reads-writes-scale>

Use a path such as `carts/{userId}`, deriving `userId` from the authenticated account. When an update depends on the current cart contents, use a transaction so concurrent edits are applied against current data.

**Why the Other Options Are Not the Best Fit**

  * **A. Incorrect.** Spanner supports strong consistency, but a password is a credential that can change. Using it as the cart key ties access to the current password instead of a stable account identifier.

  * **B. Incorrect.** One shopper can use different IP addresses across devices, and several shoppers can share one IP address. The IP address cannot reliably identify the account.

  * **C. Violates Requirement.** Each client stores its own cookie. A cart update made on one client does not update the other client’s cookie.

**Exam Trap**

Choosing a strongly consistent database solves only part of the problem. Both clients must also use the same stable key to locate the shopper’s cart.

**Foundation Concept**

The document ID locates the cart. Authorization determines who may read or update it. The cart service should derive the document path from the verified account identity.

**Real-World Connection**

A shopper adds a product on a phone and changes its quantity on a desktop. Both operations target the same cart document, which remains available when the shopper signs in again.

**Memory Hook**

Same account ID, same cart document, across devices.

**30-Second Exam Takeaway**

For logged-in carts shared across devices, store one Firestore document per stable user ID. Read from the shared database and use transactions for updates that depend on existing cart state.

**Official References**

  * [**Firestore — Understand reads and writes at scale**](https://docs.cloud.google.com/firestore/native/docs/understand-reads-writes-scale)**.** Explains strong reads and visibility of committed writes. 

  * [Firestore — Data model. ](https://docs.cloud.google.com/firestore/native/docs/data-model)Explains document IDs and paths within collections. 

  * [Firebase — Transactions and batched writes. ](https://firebase.google.com/docs/firestore/manage-data/transactions)Explains atomic read-modify-write operations and how Firestore handles concurrent edits.

---

## Question 30

*Domain 2: Building and Testing Applications*

Your Cloud Build pipeline builds a Java application, packages it as a Docker image, and pushes the image to Artifact Registry for deployment to GKE. Build logs show that successive runs rebuild Docker layers even when their inputs have not changed. A compatible image from a previous build is available in Artifact Registry. What should you change to speed up the image build?

- [x] A. Reference the previously built image as a cache source by adding `--cache-from` to the Docker build step.
- [ ] B. Add `--squash` to the Docker build steps to combine newly built layers into a single layer.
- [ ] C. Run the builds in a Cloud Build private pool connected to your VPC.
- [ ] D. Move the container artifacts to Cloud Storage and cache them at edge locations with Cloud CDN.

### Explanation

**Correct Answer**

**A.** Reference the previously built image as a cache source by adding `--cache-from` to the Docker build step.

**Exam Reasoning Explanation**

The logs identify repeated layer construction as the bottleneck. Importing a cache from a previous build lets Docker reuse matching layers and rebuild only the work invalidated by changes.

**Key Exam Clues**

  * “successive runs” means cache reuse must work across builds.

  * “inputs have not changed” identifies layers that can be reused.

  * “available in Artifact Registry” identifies a cache source the build can retrieve.

**Why This Is Correct**

Google Cloud recommends using a previously built Docker image as a cache source with `--cache-from` to speed up Cloud Build runs. <https://docs.cloud.google.com/build/docs/optimize-builds/speeding-up-builds>

In the documented pull-based configuration, pull the cached image before the Docker build step. If you use BuildKit with an external cache, export compatible cache metadata from the earlier build and import it on the next run. Changes to an early layer can invalidate later layers that depend on it.

**Why the Other Options Are Not the Best Fit**

  * **B. Different Use Case.** `--squash` combines newly created layers after the build. It does not import a cache from an earlier run.

  * **C. Different Use Case.** A private pool provides dedicated workers and private network access. The pool itself does not configure Docker to reuse layers across builds.

  * **D. Different Use Case.** Cloud CDN caches content for delivery. Serving artifacts from an edge cache does not tell Docker which build steps it can skip.

**Exam Trap**

A smaller final image can speed up delivery. A reusable build cache speeds up image construction. The build logs point to the second problem.

**Foundation Concept**

Docker checks whether a build instruction and its inputs match a cached result. A match lets the builder reuse that result, while a change can require rebuilding dependent layers.

**Real-World Connection**

A Java Dockerfile can resolve dependencies in a layer based on `pom.xml` before copying application source. When only source code changes, the next build can reuse the dependency layer.

**Memory Hook**

Use `--cache-from` to reuse build work across runs.

**30-Second Exam Takeaway**

When Cloud Build repeatedly rebuilds unchanged Docker layers, import a compatible cache from an earlier build with `--cache-from`. Keep stable dependencies in earlier layers so source changes invalidate less of the cache.

**Official References**

  * [Cloud Build — Best practices for speeding up builds. ](https://docs.cloud.google.com/build/docs/optimize-builds/speeding-up-builds)Shows how to pull a previous image and use it with `--cache-from`. 

  * [**Docker — Inline cache.**](https://docs.docker.com/build/cache/backends/inline/) Documents exporting cache metadata with an image and importing it on a later build. 

  * [**Docker — Image build reference.**](https://docs.docker.com/reference/cli/docker/image/build/) Explains how `--squash` changes the built image’s layers.

---

## Question 31

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are building a dashboard that aggregates ambient temperature readings from thousands of IoT devices across a city. You expect heavy viewer traffic and substantial outbound data transfer after launch. The dashboard can display readings that are a few seconds old. You have selected Memorystore for Redis as the storage backend and need it to be highly available.

How should you configure Memorystore for Redis?

- [ ] A. Use private services access to provide low-latency network connectivity.
- [ ] B. Upgrade the Redis instance to the latest supported engine version.
- [ ] C. Configure Serverless VPC Access to keep Redis traffic off the public internet.
- [x] D. Enable read replicas on the Memorystore for Redis instance.

### Explanation

**Correct Answer**

**D. Enable read replicas on the Memorystore for Redis instance.**

**Exam Reasoning Explanation**

The dashboard needs enough read capacity for many viewers and a backend that can recover from a primary failure. Standard Tier read replicas address both needs. The application can distribute reads across replicas, and Memorystore can promote a replica automatically if the primary fails. Since the dashboard can show slightly older readings, it can tolerate the lag introduced by asynchronous replication.

**Key Exam Clues**

  * **“Heavy viewer traffic”** points to a read workload that can be spread across Redis nodes.

  * **“A few seconds old”** allows reads from replicas that may be behind the primary.

  * **“Highly available”** calls for replication and automatic failover at the storage layer.

**Why This Is Correct**

Memorystore for Redis Standard Tier provides automatic failover and, with read replicas enabled, a read endpoint that distributes connections across those replicas. <https://docs.cloud.google.com/memorystore/docs/redis/high-availability-for-memorystore-for-redis>

The ingestion service can keep writing to the primary endpoint while the dashboard uses the read endpoint. If the primary fails and a replica is promoted, the other replicas can continue serving their existing read connections.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** Private services access establishes private connectivity between your VPC and the managed service. The Redis tier and replica settings determine read capacity and failover.

  * **Option B — Different Use Case.** An engine upgrade changes the Redis version and can briefly reset connections. It leaves the replica configuration unchanged.

  * **Option C — Different Use Case.** Serverless VPC Access lets supported serverless workloads reach private Redis endpoints. It controls how clients reach Redis, while replication controls how Redis handles a primary failure.

**Exam Trap**

Substantial outbound traffic can make a networking option seem relevant. The question asks how to configure the Redis backend. Read replicas distribute the dashboard’s queries to Redis. The dashboard still sends the responses to viewers.

**Foundation Concept**

Standard Tier provides failover even when read replicas are disabled. Enabling read replicas adds an endpoint for serving application reads. Use the primary endpoint when a read must reflect a write that just completed.

**Real-World Connection**

A city telemetry service can publish updated temperature aggregates to the primary while dashboard servers read them from replicas. The Redis client can retry dropped connections during failover.

**Memory Hook**

Send writes to the primary and lag-tolerant reads to replicas.

**30-Second Exam Takeaway**

For a read-heavy Redis workload that can tolerate replication lag, enable Standard Tier read replicas and use the read endpoint. You gain additional read capacity alongside automatic failover.

**Official References**

  * [**Google Cloud — High availability for Memorystore for Redis**](https://docs.cloud.google.com/memorystore/docs/redis/high-availability-for-memorystore-for-redis) — Covers asynchronous replication, the read endpoint, and automatic failover. 

  * [**Google Cloud — Supported environments for Memorystore for Redis**](https://docs.cloud.google.com/memorystore/docs/redis/supported-environments) — Covers private services access and Serverless VPC Access as connectivity options. 

  * [**Google Cloud — About upgrading the Redis version of an instance**](https://docs.cloud.google.com/memorystore/docs/redis/about-upgrading-version) — Describes engine upgrades and their effect on client connections.

---

## Question 32

*Domain 4: Integrating Applications with Google Cloud Services*

You are developing an ecommerce application that runs on Cloud Run. The application needs to connect to a Cloud SQL instance in a separate Google Cloud project. The instance has no public IP address, and its VPC is dedicated to databases and must remain isolated from the application VPC.

How should you connect the application to the database?

- [ ] A. Create a subnet in the application VPC and use it for a Serverless VPC Access connector. Configure a Cloud SQL connection for Cloud Run and use a Cloud SQL language connector.
- [x] B. Create a Private Service Connect endpoint in the application VPC. Attach Cloud Run to that VPC through Serverless VPC Access and connect using a Cloud SQL language connector.
- [ ] C. Configure private services access in the application VPC. Configure a Cloud SQL connection for Cloud Run and use a Cloud SQL language connector.
- [ ] D. Configure VPC Network Peering between the application and database VPCs. Configure Cloud Run to use the instance’s internal IP address and connect using a Cloud SQL language connector.

### Explanation

**Correct Answer**

**B. Create a Private Service Connect endpoint in the application VPC. Attach Cloud Run to that VPC through Serverless VPC Access and connect using a Cloud SQL language connector.**

**Exam Reasoning Explanation**

The application needs private access to one Cloud SQL instance while the database VPC remains isolated. Private Service Connect exposes the instance through an internal endpoint in the application VPC. Serverless VPC Access gives Cloud Run a path to that endpoint, which the language connector uses to establish the database connection.

**Key Exam Clues**

  * **“Separate Google Cloud project”** identifies the administrative boundary. The separate VPCs determine the network path.

  * **“No public IP address”** requires a private path from Cloud Run to the instance.

  * **“Must remain isolated”** favors an endpoint for the individual database service over peering the two VPCs.

**Why This Is Correct**

A Private Service Connect endpoint gives clients in the application VPC private access to a Cloud SQL instance through its service attachment. <https://docs.cloud.google.com/sql/docs/mysql/configure-private-service-connect>

Enable Private Service Connect on the instance and allow the project that will create the endpoint. Configure the instance’s Private Service Connect DNS name to resolve to the endpoint from the application VPC, then set the language connector to use the `PSC` IP type. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** The subnet and Serverless VPC Access connector let Cloud Run send traffic into the application VPC. The design still lacks a private path from that VPC to the Cloud SQL instance. 

  * **Option C — Incorrect.** Private services access connects a particular consumer VPC to the Google-managed service producer network. Setting it up in the application VPC leaves the existing Cloud SQL instance associated with its database VPC. 

  * **Option D — Violates Requirement.** Peering the two VPCs breaks the requested isolation. If the database VPC reaches Cloud SQL through private services access, an additional peering also cannot carry that route because VPC Network Peering is non-transitive. 

**Exam Trap**

“Private IP” describes the address, but reachability depends on where the address is exposed and how the client is routed to it. Start by identifying the VPC that Cloud Run can reach and where the Cloud SQL endpoint will live.

**Foundation Concept**

The three components handle different layers. Serverless VPC Access puts Cloud Run’s outbound traffic on the VPC path. Private Service Connect exposes the database service inside that VPC. The Cloud SQL language connector handles the secure database connection over that path.

**Real-World Connection**

A central database team can authorize an ecommerce project to create an endpoint for its order database. The ecommerce team can then connect from Cloud Run through its own VPC while the database team keeps its other databases isolated.

**Memory Hook**

VPC access gets Cloud Run to the network. Private Service Connect gets it to the database.

**30-Second Exam Takeaway**

When a Cloud Run service needs private access to Cloud SQL across isolated VPCs, place a Private Service Connect endpoint in the application VPC. Give Cloud Run egress to that VPC and configure the Cloud SQL language connector to use the Private Service Connect endpoint.

**Official References**

  * [Google Cloud — Configure Private Service Connect ](https://docs.cloud.google.com/sql/docs/mysql/configure-private-service-connect)— Covers service attachments, allowed consumer projects, endpoint setup, and language connector configuration. 

  * [**Google Cloud — Connect from Cloud Run**](https://docs.cloud.google.com/sql/docs/mysql/connect-run) — Covers VPC egress options for private Cloud SQL connections. 

  * [**Google Cloud — Overview of private services access in Cloud SQL**](https://docs.cloud.google.com/sql/docs/mysql/about-private-services-access) — Explains how private services access uses VPC peering and why an additional peering does not extend reachability.

---

## Question 33

*Domain 3: Configuring Cloud-Native Applications for Deployment*

You are deploying workloads to an existing Google Kubernetes Engine (GKE) Autopilot cluster. The Pods must run on nodes with Arm CPUs, but the cluster currently has no Arm nodes. You want to meet the architecture requirement with minimal cluster administration.

What should you do?

- [x] A. Specify the `Scale-Out` ComputeClass and the `arm64` CPU architecture in the Pod manifest.
- [ ] B. Create a GKE Standard cluster with an Arm node pool and use `nodeSelector` to target that pool.
- [ ] C. Apply taints to the node pools so that GKE schedules the workloads only on Arm nodes.
- [ ] D. Add tolerations to the Pods so that GKE avoids scheduling them on non-Arm nodes.

### Explanation

**Correct Answer**

**A. Specify the**`**Scale-Out**`**ComputeClass and the**`**arm64**`**CPU architecture in the Pod manifest.**

**Exam Reasoning Explanation**

The workload must use Arm, and the existing Autopilot cluster has no matching nodes. A manifest-level request gives Autopilot the information it needs to provision Arm capacity when the Pods are deployed. This meets the placement requirement without creating another cluster or managing a node pool. 

**Key Exam Clues**

  * **“Existing … Autopilot cluster”** points to a workload configuration that lets GKE manage the nodes.

  * **“Must run on nodes with Arm CPUs”** requires an explicit architecture constraint.

  * **“Currently has no Arm nodes”** means GKE must provision matching capacity as well as schedule the Pods.

**Why This Is Correct**

The `Scale-Out` ComputeClass supports both `arm64` and `amd64`, so the manifest must specify `arm64` to require Arm placement with this class. <https://docs.cloud.google.com/kubernetes-engine/docs/concepts/balanced-scale-out-autopilot>

Set `cloud.google.com/compute-class: Scale-Out` and `kubernetes.io/arch: arm64` in the Pod’s `nodeSelector`. Autopilot provisions matching nodes as needed and configures the corresponding taints and tolerations. 

**Why the Other Options Are Not the Best Fit**

  * **Option B — Technically Possible but Not Best.** A Standard cluster can run an Arm node pool and target it with `nodeSelector`. Creating and administering a separate cluster adds work for a requirement the existing Autopilot cluster can meet. 

  * **Option C — Incorrect.** Taints restrict which Pods can use a node. Applying taints alone leaves the workload without an Arm placement requirement or a request for Arm capacity. 

  * **Option D — Incorrect.** A toleration lets a Pod use a node with a matching taint. The scheduler can still place that Pod on an eligible non-Arm node unless the workload specifies an architecture constraint. 

**Exam Trap**

A toleration grants permission to use a tainted node. A required selector controls placement. When the question says a Pod **must** use a particular CPU architecture, look for an explicit architecture selector.

**Foundation Concept**

Autopilot uses the Pod manifest to determine what node capacity to provision. The ComputeClass requests a compute configuration, and the architecture selector narrows placement to the required CPU architecture.

**Real-World Connection**

A team deploying an Arm-compatible image can add the selectors to its Deployment’s Pod template. Autopilot then provisions suitable capacity when the Deployment creates Pods that need it.

**Memory Hook**

A selector requires a match. A toleration permits a match.

**30-Second Exam Takeaway**

To run a workload on Arm in an existing Autopilot cluster, declare the architecture in the Pod manifest and let GKE provision capacity. When using `Scale-Out`, include `arm64` explicitly because the class supports both architectures.

**Official References**

  * [Google Cloud — About Balanced and Scale-Out ComputeClasses in Autopilot clusters ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/balanced-scale-out-autopilot)— Documents the supported architectures, manifest selectors, and automatic node provisioning. 

  * [Google Cloud — Deploy Autopilot workloads on Arm architecture ](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/autopilot-arm-workloads)— Explains Arm placement and how Autopilot provisions Arm nodes. 

  * [Kubernetes — Taints and Tolerations ](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)— Explains the scheduling behavior of taints and tolerations.

---

## Question 34

*Domain 3: Configuring Cloud-Native Applications for Deployment*

You are developing a Python 3 API that will run on Cloud Run behind an existing Apigee proxy. You need to verify that requests sent through the deployed proxy reach the API on Cloud Run. You want to run this integration test as quickly as possible.

What should you do?

- [ ] A. Run the API locally with the Cloud Run emulator and point the Apigee proxy at the emulator to test the integration.
- [x] B. Deploy the API from the current directory with `gcloud run deploy --source .`, then test it through the Apigee proxy targeting Cloud Run.
- [ ] C. Build the container image locally, push it to Artifact Registry, and deploy it to Cloud Run. Point the Apigee proxy at the deployed service and test the integration.
- [ ] D. Package the API source as a ZIP file in Cloud Storage and deploy from that archive with `gcloud run deploy --source`. Point the Apigee proxy at Cloud Run and test the integration.

### Explanation

**Correct Answer**

**B. Deploy the API from the current directory with**`**gcloud run deploy --source .**`**, then test it through the Apigee proxy targeting Cloud Run.**

**Exam Reasoning Explanation**

The test needs to exercise the full request path from Apigee to a deployed Cloud Run service. Deploying from the current directory gives you that backend in one deployment command and skips the separate steps of building and pushing an image locally. Send the test request to the Apigee proxy URL so the request actually exercises the integration. 

**Key Exam Clues**

  * **“Python 3 API”** points to a language supported by Google Cloud buildpacks.

  * **“Through the deployed proxy”** calls for a request to the Apigee endpoint with Cloud Run as its backend.

  * **“As quickly as possible”** favors the deployment path with the fewest manual steps from the source already on disk.

**Why This Is Correct**

`gcloud run deploy --source .` submits the current directory to Cloud Build, stores the resulting image in Artifact Registry, and deploys it to Cloud Run. <https://docs.cloud.google.com/run/docs/deploying-source-code>

Cloud Build uses the project’s Dockerfile if present or Google Cloud buildpacks otherwise. Once the service is deployed, use its URL as the Apigee target. If you change the target in the proxy configuration, deploy the revised proxy before sending the test request. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** The emulator is useful for local testing, but the required test must reach a deployed Cloud Run service. A local emulator also requires additional connectivity before the deployed Apigee proxy can reach it.

  * **Option C — Technically Possible but Not Best.** This produces a deployed backend that Apigee can test. It adds separate image-build and registry-push steps that source deployment handles for you. 

  * **Option D — Incorrect.** The CLI accepts a local directory or a `.tar.gz` archive in Cloud Storage as the source. A ZIP file is unsupported for this command. Even a supported archive would add packaging and upload steps. 

**Exam Trap**

Calling the Cloud Run URL directly can confirm that the API responds. To verify the integration, start the request at Apigee so it exercises the proxy’s routing to Cloud Run.

**Foundation Concept**

Source deployment still builds a container image. The difference is who runs the build and push steps. With `--source`, Google Cloud handles both as part of the deployment.

**Real-World Connection**

A developer can deploy a Python API from a working directory to a test Cloud Run service, point an Apigee test proxy at it, and call the proxy to verify routing and the API response together.

**Memory Hook**

Deploy from source. Test through the proxy.

**30-Second Exam Takeaway**

When the source is already local and you need a live Cloud Run backend quickly, use `gcloud run deploy --source .`. Validate the integration by sending the request to Apigee with the deployed service configured as its target.

**Official References**

  * [**Google Cloud — Deploy services from source code**](https://docs.cloud.google.com/run/docs/deploying-source-code) — Explains the managed build and deployment flow for Python and other supported source projects. 

  * [**Google Cloud CLI**](https://docs.cloud.google.com/sdk/gcloud/reference/run/deploy)**—**`**gcloud run deploy**` — Lists the supported inputs for `--source`, including the Cloud Storage archive format. 

  * [**Apigee — Change the target endpoint**](https://docs.cloud.google.com/apigee/docs/api-platform/get-started/change-endpoint) — Shows how to update, redeploy, and test an existing proxy with a different backend target.

---

## Question 35

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are building a data analytics pipeline with Google Cloud Workflows. At a specific step, the workflow must start an existing Cloud Run job and wait for it to finish before continuing.

What should you do to follow Google-recommended practices?

- [ ] A. Create a Pub/Sub topic and configure the Cloud Run job as a subscriber.
- [x] B. Add a step that executes the Cloud Run job through the Cloud Run Admin API connector.
- [ ] C. Configure an Eventarc trigger for the Cloud Run job and add the trigger as a step in the workflow.
- [ ] D. Identify the Cloud Run job’s container entry point and send it an HTTP request from the workflow.

### Explanation

**Correct Answer**

**B. Add a step that executes the Cloud Run job through the Cloud Run Admin API connector.**

**Exam Reasoning Explanation**

The workflow needs to start the job at a known point and use its outcome to determine what happens next. The Cloud Run Admin API connector starts the execution and waits for the operation to succeed, fail, or time out. That gives the workflow a completion signal without a separate event route or custom polling loop. 

**Key Exam Clues**

  * **“At a specific step”** calls for an explicit action in the workflow definition.

  * **“Cloud Run job”** describes a workload that runs to completion, unlike a service that handles incoming HTTP requests.

  * **“Wait for it to finish”** calls for tracking the job execution through completion.

**Why This Is Correct**

Google documents the Cloud Run Admin API connector as the way to execute a Cloud Run job from a workflow. [ https://docs.cloud.google.com/workflows/docs/calling-run-functions](https://docs.cloud.google.com/workflows/docs/calling-run-functions)

Call `googleapis.run.v2.projects.locations.jobs.run` with the job’s full resource name. The workflow’s service account needs permission to execute the job, and the connector polls the resulting operation until it completes, fails, or times out. For a long-running job, configure the connector timeout to accommodate the expected runtime. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** A Cloud Run job has no HTTP endpoint to receive Pub/Sub push messages. A topic and subscription alone also give the workflow no job completion status. 

  * **Option C — Different Use Case.** Eventarc Advanced can route an event to a Cloud Run job. That starts the job in response to an event. It does not make the Eventarc trigger a callable workflow step that waits for the execution to finish. 

  * **Option D — Incorrect.** The container entry point is the command Cloud Run runs when a job task starts. It is not an HTTP endpoint that Workflows can call. 

**Exam Trap**

Cloud Run services receive requests at a service URL. Cloud Run jobs start through a job execution operation. Identify which resource the question names before choosing how to invoke it.

**Foundation Concept**

Workflows controls the order of pipeline steps. Cloud Run runs the batch tasks. The connector links the two by starting a job execution and reporting its outcome to the workflow.

**Real-World Connection**

A nightly analytics workflow can stage input files, execute a Cloud Run job to aggregate them, and publish the results only after the job succeeds.

**Memory Hook**

To run a job and wait for it, use the job’s `run` connector.

**30-Second Exam Takeaway**

When a workflow step must execute a Cloud Run job and wait for the outcome, call the Cloud Run Admin API connector’s `jobs.run` method. Use the result to continue processing or handle a failed execution.

**Official References**

  * [Google Cloud — Invoke Cloud Run functions or Cloud Run ](https://docs.cloud.google.com/workflows/docs/calling-run-functions)— Identifies the recommended connector for jobs and explains timeout configuration. 

  * [**Google Cloud — Workflows connector reference for Cloud Run**](https://docs.cloud.google.com/workflows/docs/reference/googleapis/run/v2/projects.locations.jobs/run)****`**jobs.run**` — Documents the job resource name, polling behavior, and completion semantics. 

  * [**Google Cloud — Eventarc Advanced event providers and destinations**](https://docs.cloud.google.com/eventarc/advanced/docs/event-providers-targets) — Explains how event routing can target a Cloud Run job.

---

## Question 36

*Domain 4: Integrating Applications with Google Cloud Services*

Your application uses the Cloud SQL Auth Proxy to connect to a Cloud SQL for PostgreSQL instance. The instance has both a public IP address and a private IP address configured through private services access. The proxy runs in a different VPC, and you have verified that its host can reach the instance’s private IP address. The proxy currently connects over the public IP, but your security requirements mandate using the private IP.

What should you do?

- [ ] A. Grant your user account an IAM role that allows it to connect to the Cloud SQL instance.
- [ ] B. Configure VPC Network Peering between the proxy’s VPC and the VPC associated with the Cloud SQL instance.
- [ ] C. Run the Cloud SQL Auth Proxy as a background service.
- [x] D. Restart the Cloud SQL Auth Proxy with the `--private-ip` option.

### Explanation

**Correct Answer**

**D. Restart the Cloud SQL Auth Proxy with the**`**--private-ip**`**option.**

**Exam Reasoning Explanation**

The successful public connection shows that the proxy can authenticate and connect. The reachability check confirms that it also has a working path to the private address. The remaining change is to tell the proxy which address to use.

**Key Exam Clues**

  * **“Both a public IP address and a private IP address”** means the proxy has two possible endpoints.

  * **“Its host can reach the instance’s private IP address”** establishes that the required network path is already available.

  * **“Currently connects over the public IP”** points to the proxy’s default address selection.

**Why This Is Correct**

The Cloud SQL Auth Proxy attempts to connect through the public IPv4 address by default. Starting it with `--private-ip` selects the instance’s private address. <https://docs.cloud.google.com/sql/docs/postgres/connect-auth-proxy>

The flag controls the connection from the proxy to Cloud SQL. It relies on the private network path that the scenario already establishes. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** IAM controls whether the proxy’s identity is authorized to connect. The public connection already succeeds, and granting your own user account a role leaves the proxy’s address selection unchanged. 

  * **Option B — Incorrect.** The proxy host already has private reachability. Also, VPC Network Peering is non-transitive, so an additional peering alone cannot extend an existing private services access connection to another VPC. 

  * **Option C — Different Use Case.** Running the proxy in the background changes how the process is managed. The startup options still determine which database address it uses. 

**Exam Trap**

A different VPC can signal a routing problem, but this scenario explicitly confirms private reachability. Focus on which address the proxy selects.

**Foundation Concept**

Network routing determines whether the proxy can reach an endpoint. IAM determines whether its identity is authorized. The proxy’s startup options determine which endpoint it uses.

**Real-World Connection**

During a migration to private database connectivity, a team can verify private reachability from the proxy host, add `--private-ip` to its startup configuration, and restart the proxy while keeping the application’s local database connection settings.

**Memory Hook**

The network provides the path. `--private-ip` selects the address.

**30-Second Exam Takeaway**

When Cloud SQL has both address types and the proxy host can already reach the private IP, use `--private-ip` to select it. If the private address is unreachable, resolve network connectivity as a separate step.

**Official References**

  * [**Google Cloud — Connect using the Cloud SQL Auth Proxy for PostgreSQL**](https://docs.cloud.google.com/sql/docs/postgres/connect-auth-proxy) — Documents default public IP selection, the `--private-ip` flag, and background operation. 

  * [Google Cloud — About the Cloud SQL Auth Proxy ](https://docs.cloud.google.com/sql/docs/postgres/sql-proxy)— Explains IAM authorization and the requirement for existing network connectivity. 

  * [Google Cloud — Overview of private services access in Cloud SQL for PostgreSQL ](https://docs.cloud.google.com/sql/docs/postgres/about-private-services-access)— Explains the non-transitive behavior of VPC Network Peering.

---

## Question 37

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are building a job scheduler that dispatches work to Compute Engine VMs across your organization. The scheduler uses a persistent cache that must contain only VMs in the `RUNNING` state. When a VM stops, is suspended, or is deleted, the scheduler needs to remove it promptly. When a VM starts or resumes, the scheduler needs to add it once it reaches `RUNNING`.

How should you keep the cache current?

- [ ] A. Create a Cloud Asset Inventory feed for insert and delete events on `compute.googleapis.com/Instance`. Use Eventarc to deliver those events to the cache updater.
- [ ] B. Route organization-level logs to BigQuery. Query the destination table every minute for events from the preceding minute and update the cache.
- [ ] C. Route Compute Engine audit logs through an organization-level sink to Cloud Storage. Use an Eventarc trigger on new log objects to update the cache.
- [x] D. Route Compute Engine lifecycle audit logs through an organization-level sink to Pub/Sub. Use an Eventarc trigger to deliver the messages to the cache updater.

### Explanation

**Correct Answer**

**D. Route Compute Engine lifecycle audit logs through an organization-level sink to Pub/Sub. Use an Eventarc trigger to deliver the messages to the cache updater.**

**Exam Reasoning Explanation**

Cache membership depends on the VM’s power state. A VM can move into or out of `RUNNING` while the instance resource continues to exist. An aggregated log sink can capture lifecycle audit logs from child projects, and Pub/Sub with Eventarc lets the updater react as those entries arrive. 

**Key Exam Clues**

  * **“Across your organization”** calls for an aggregated sink that includes logs from child projects.

  * **“Only VMs in the**`**RUNNING**`**state”** means the updater needs to handle state changes as well as creation and deletion.

  * **“Remove it promptly”** favors event delivery over batched exports or scheduled queries.

**Why This Is Correct**

Cloud Logging publishes matching entries to a Pub/Sub topic as it receives them, enabling near-real-time delivery to the cache updater.<https://docs.cloud.google.com/logging/docs/export/pubsub>

Include both relevant Admin Activity events, such as stop or resume, and System Event entries, such as preemption or automatic restart. Treat each event as a signal to check the VM’s current state. Keep the entry only if the instance exists and reports `RUNNING`. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** The feed is limited to inserts and deletes. Stops, suspends, starts, and resumes can change cache membership without creating or deleting the instance. 

  * **Option B — Technically Possible but Not Best.** Polling adds delay. A query limited to the previous minute can also miss an event that arrives in BigQuery after its timestamp falls outside that window. 

  * **Option C — Technically Possible but Not Best.** Cloud Storage sinks export logs in hourly batches. Eventarc can respond when a log object arrives, but the batching delay can leave unavailable VMs in the cache. 

**Exam Trap**

A stopped or suspended VM still exists in the inventory. An insert-and-delete feed can track which VMs exist while leaving the scheduler with an outdated list of which ones are running.

**Foundation Concept**

Use lifecycle events to identify which cache entry needs attention. Use the current Compute Engine instance status to decide whether that entry belongs in the cache.

**Real-World Connection**

Seed the cache from the current VM inventory, then refresh individual entries as events arrive. Periodic reconciliation can correct drift from delayed or missed events.

**Memory Hook**

Lifecycle events tell you when to check. VM status tells you what to cache.

**30-Second Exam Takeaway**

For a near-real-time cache of running VMs, stream Compute Engine lifecycle audit logs to Pub/Sub and use Eventarc to invoke the updater. Include state transitions as well as creation and deletion, and use the current VM status to decide cache membership.

**Official References**

  * [Google Cloud — View logs routed to Pub/Sub ](https://docs.cloud.google.com/logging/docs/export/pubsub)— Explains near-real-time delivery of log entries to Pub/Sub. 

  * [**Google Cloud — Collate and route organization- and folder-level logs**](https://docs.cloud.google.com/logging/docs/export/aggregated_sinks) — Explains aggregating and filtering logs from child projects. 

  * [Google Cloud — Compute Engine audit logging ](https://docs.cloud.google.com/compute/docs/logging/audit-logging)— Lists audit-logged VM operations, including stop, suspend, and resume.

---

## Question 38

*Domain 4: Integrating Applications with Google Cloud Services*

An ML training job is running on a Google Kubernetes Engine (GKE) cluster with three TPU nodes. You are investigating a performance issue and need to view standard output from **every container on those three nodes** , including containers outside the training job. In the selected log scope, only those nodes have names containing `gke-tpu-9243ec28`.

A training container’s Cloud Logging entry includes these fields.
    
          1. {
      2.   "logName": "projects/gke-tpu-demo-project/logs/stdout",
      3.   "resource": {
      4.     "type": "k8s_container",
      5.     "labels": {
      6.       "cluster_name": "tpu-test",
      7.       "container_name": "tensorflow"
      8.     }
      9.   },
      10.   "labels": {
      11.     "compute.googleapis.com/resource_name": "gke-tpu-9243ec28-wwf5",
      12.     "k8s-pod/batch_kubernetes_io/job-name": "my-training-job"
      13.   }
      14. }

What should you do?

- [ ] A. Run this command in Cloud Shell.
      
            1. gcloud logging read 'resource.type="k8s_node"
        2. labels."compute.googleapis.com/resource_name" = "gke-tpu-9243ec28.*"
        3. log_id("stdout")'
- [ ] B. Apply this filter in Logs Explorer.
      
            1. resource.type="k8s_container"
        2. labels."k8s-pod/batch_kubernetes_io/job-name" = "my-training-job"
        3. log_id("stdout")
- [x] C. Apply this filter in Logs Explorer.
      
            1. resource.type="k8s_container"
        2. labels."compute.googleapis.com/resource_name" =~ "gke-tpu-9243ec28.*"
        3. log_id("stdout")
- [ ] D. Run this command in Cloud Shell.
      
            1. gcloud logging read 'resource.type="k8s_node"
        2. labels."k8s-pod/batch_kubernetes_io/job-name" = "my-training-job"
        3. log_id("stdout")'

### Explanation

**Correct Answer**

**C. Apply this filter in Logs Explorer.**
    
          1.  resource.type="k8s_container"
      2. labels."compute.googleapis.com/resource_name" =~ "gke-tpu-9243ec28.*"
      3. log_id("stdout")

**Exam Reasoning Explanation**

The query needs to match three things: container log entries, the three TPU host nodes, and the standard output stream. The monitored resource type, the node-name label, and `log_id("stdout")` apply those filters independently. 

**Key Exam Clues**

  * **“Every container on those three nodes”** sets the scope by host node, regardless of which Job owns the Pod.

  * `**resource.type: "k8s_container"**` identifies the monitored resource type for container logs.

  * `**gke-tpu-9243ec28**` is the shared node-name prefix, so one pattern can match all three nodes.

  * **“Standard output”** identifies the `stdout` log ID.

**Why This Is Correct**

Google’s sample query for TPU node stdout combines `k8s_container`, a regex on `labels."compute.googleapis.com/resource_name"`, and `log_id("stdout")`. <https://docs.cloud.google.com/logging/docs/view/query-library>

The `=~` operator applies the node-name pattern, and `.*` accommodates the distinct suffix on each TPU node. The query includes container stdout across workloads because it has no Job-name condition. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** `k8s_node` selects node logs. Additionally, `=` treats `.*` as literal characters, so the filter fails to match the node-name pattern. 

  * **Option B — Violates Requirement.** This selects stdout from containers with the training Job’s label and excludes containers from other workloads on the same TPU nodes. 

  * **Option D — Incorrect.** The query selects node-level logs and filters by Job name. The requested entries are container-level stdout scoped by host node.

**Exam Trap**

“Containers running on TPU nodes” describes where the containers run. The log producer is still the container, so use `k8s_container` and filter for the host through its label.

**Foundation Concept**

`resource.type` identifies the source of a log entry. Labels narrow the entries by workload or infrastructure, and `log_id()` selects the stream. Choose each filter based on the scope the investigation requires.

**Real-World Connection**

During a training slowdown, an engineer can use this node-scoped query to compare output from the training containers and other workloads on the same TPU nodes during the same time window.

**Memory Hook**

Use the resource type for **who wrote it** , the node label for **where it ran** , and the log ID for **which stream**.

**30-Second Exam Takeaway**

For all container stdout on a group of GKE nodes, select `k8s_container`, match the host-node label with `=~`, and add `log_id("stdout")`. Use a Job-name filter when the investigation is scoped to that Job.

**Official References**

  * [**Google Cloud — Cloud Logging sample queries**](https://docs.cloud.google.com/logging/docs/view/query-library) — Includes separate examples for TPU node stdout and stdout from a single GKE Job. 

  * [Google Cloud — View GKE logs ](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/view-logs)— Distinguishes container logs from node logs by monitored resource type. 

  * **Google Cloud — Logging query language** — Documents regex matching, comparison operators, and [Google Cloud — Logging query language](https://docs.cloud.google.com/logging/docs/view/logging-query-language)

---

## Question 39

*Domain 4: Integrating Applications with Google Cloud Services*

A Cloud Run service uses the built-in Cloud SQL connection to access a Cloud SQL for PostgreSQL instance running Enterprise edition. The database can accept the additional connections, but each Cloud Run instance needs to open more than 100 simultaneous connections to the same database.

What should you do?

- [ ] A. Upgrade the database instance to Cloud SQL Enterprise Plus edition.
- [ ] B. Increase the PostgreSQL `max_connections` flag on the database instance.
- [x] C. Deploy the Cloud SQL Auth Proxy as a sidecar and route the application’s database connections through it.
- [ ] D. Request a higher queries-per-minute quota for the Cloud SQL Admin API.

### Explanation

**Correct Answer**

**C. Deploy the Cloud SQL Auth Proxy as a sidecar and route the application’s database connections through it.**

**Exam Reasoning Explanation**

The requirement is for more than 100 connections from **one Cloud Run instance**. That limit applies to Cloud Run’s built-in Cloud SQL connection. Routing database traffic through a separately deployed Auth Proxy sidecar changes the connection method and removes that particular cap. 

**Key Exam Clues**

  * **“Built-in Cloud SQL connection”** identifies the connection method that enforces the limit.

  * **“Each Cloud Run instance”** means the application needs higher capacity per instance. Scaling out would increase only the aggregate capacity.

  * **“The database can accept the additional connections”** establishes that PostgreSQL has sufficient connection capacity.

**Why This Is Correct**

Google documents that the built-in integration limits each Cloud Run instance to 100 connections per Cloud SQL database and that this limit does not apply to the Cloud SQL Auth Proxy running as a sidecar. <https://docs.cloud.google.com/sql/docs/postgres/quotas>

Run the proxy alongside the application and configure the application to use the sidecar’s listener instead of the built-in Cloud SQL socket. PostgreSQL’s own connection limit still applies.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** Enterprise Plus changes database capabilities. The built-in Cloud Run connection still enforces its per-instance limit. 

  * **Option B — Different Use Case.** `max_connections` controls how many client connections PostgreSQL accepts. Increasing it leaves the Cloud Run integration’s separate cap in place. 

  * **Option D — Different Use Case.** The Cloud SQL Admin API quota governs management requests, including connector calls to retrieve instance metadata and certificates. PostgreSQL sessions are subject to separate connection limits. 

**Exam Trap**

Cloud Run can open more than 100 connections across several service instances. The question asks for more than 100 from a single instance, so adding replicas does not satisfy it.

**Foundation Concept**

Identify which layer enforces the limit. The Cloud Run integration caps connections from each Cloud Run instance, PostgreSQL caps sessions on the database server, and the Admin API quota governs API requests.

**Real-World Connection**

After switching to a proxy sidecar, size each Cloud Run instance’s connection pool against the database’s total connection budget and the number of service instances that can run concurrently.

**Memory Hook**

The built-in connection has the 100-connection cap. The sidecar changes the connection path.

**30-Second Exam Takeaway**

If one Cloud Run instance needs more than 100 connections to a Cloud SQL database, move off the built-in connection method. A Cloud SQL Auth Proxy sidecar removes that integration cap while the database’s own connection limit remains in effect.

**Official References**

  * [Google Cloud — Cloud SQL for PostgreSQL quotas and limits ](https://docs.cloud.google.com/sql/docs/postgres/quotas)— Documents the built-in connection cap, sidecar exception, PostgreSQL connection limits, and Admin API quota. 

  * [**Google Cloud — Connect from Cloud Run to Cloud SQL for PostgreSQL**](https://docs.cloud.google.com/sql/docs/postgres/connect-run) — Describes the built-in connection and the Auth Proxy sidecar configuration.

---

## Question 40

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are building a mobile game whose microservices will run on GKE and Cloud Run. You do not yet have a player-volume forecast. The game needs storage for its leaderboard, player profiles, chat messages, and news feed. It also collects clickstream events for business intelligence.

Players must be able to reopen previously loaded leaderboard and player-facing content while offline, using the mobile SDK’s built-in cache. Clickstream analysis runs on the backend. You want a cost-effective solution that can scale with demand and is straightforward to operate.

Which storage configuration should you choose?

- [ ] A. Use Firestore for the leaderboard and Cloud SQL for player profiles, chats, and the news feed. Store clickstream events in BigQuery.
- [x] B. Use Firestore for the leaderboard, player profiles, chats, and the news feed. Store clickstream events in BigQuery.
- [ ] C. Use Memorystore for the leaderboard and Firestore for player profiles, chats, and the news feed. Store clickstream events in BigQuery.
- [ ] D. Use Memorystore for the leaderboard and Spanner for player profiles, chats, and the news feed. Store clickstream events in Bigtable.

### Explanation

**Correct Answer**

**B. Use Firestore for the leaderboard, player profiles, chats, and the news feed. Store clickstream events in BigQuery.**

**Exam Reasoning Explanation**

The offline requirement applies to the leaderboard as well as the other player-facing data. The Firebase SDK can cache previously loaded Firestore documents on the device and query them offline. BigQuery serves the separate clickstream workload, where analysts need to aggregate event data for reporting. 

**Key Exam Clues**

  * **“Previously loaded leaderboard and player-facing content”** establishes which data must be available offline.

  * **“Mobile SDK’s built-in cache”** calls for client-side persistence without a custom cache and synchronization layer.

  * **“Clickstream events for business intelligence”** calls for a data warehouse suited to analytical queries.

  * **“Do not yet have a player-volume forecast”** favors managed services that can grow with usage.

**Why This Is Correct**

The Firebase SDK supports persistent offline access to previously loaded Firestore documents and can run queries against those cached documents. 

<https://firebase.google.com/docs/firestore/manage-data/enable-offline>

Store leaderboard scores as documents and query the top entries with descending score order and a result limit. Firestore also fits the player-facing documents, while BigQuery provides serverless SQL analytics for clickstream events. Limiting leaderboard results keeps the number of documents read per request bounded. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** Cloud SQL can store the player-facing data, but the mobile app would need a separate local cache and synchronization logic for it. Only the Firestore leaderboard would get the built-in offline behavior in this configuration. 

  * **Option C — Violates Requirement.** Memorystore for Redis is a good fit for a low-latency online leaderboard. Its sorted sets run on the server, so the app would still need a separate way to cache leaderboard results on the device. 

  * **Option D — Violates Requirement.** The player-facing stores require a separate mobile caching layer. Bigtable can store high-volume event records for low-latency access, while BigQuery directly supports the SQL reporting workload in this scenario. 

**Exam Trap**

“Leaderboard” can point to Redis sorted sets. Check whether players also need to read leaderboard entries offline. A server-side cache helps while the device is connected. A device-side cache serves previously loaded entries after it disconnects.

**Foundation Concept**

Firestore offline persistence belongs to the mobile client SDK. If the mobile app receives Firestore data only through a backend API, the backend’s Firestore client does not populate a cache on the device. 

**Real-World Connection**

The game backend can validate scores before writing them to Firestore. The mobile app can display cached leaderboard and feed entries during a connection loss, while the analytics team queries clickstream events in BigQuery.

**Memory Hook**

Firestore keeps previously loaded game screens available offline. BigQuery supports analysis of player behavior.

**30-Second Exam Takeaway**

When both the leaderboard and player content need built-in mobile offline persistence, use Firestore for both. Store clickstream events in BigQuery when their primary purpose is BI and reporting.

**Official References**

  * [**Firebase — Access data offline**](https://firebase.google.com/docs/firestore/manage-data/enable-offline) — Explains device-side persistence and queries against cached Firestore documents. 

  * [**Firebase — Order and limit data with Cloud Firestore**](https://firebase.google.com/docs/firestore/query-data/order-limit-data) — Documents the query operations used to retrieve the top leaderboard entries. 

  * [Google Cloud — BigQuery overview ](https://docs.cloud.google.com/bigquery/docs/introduction)— Describes serverless SQL analytics and continuous data ingestion.

---

## Question 41

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your team runs a browser-based game with many concurrent players. Players report that the leaderboard takes too long to display the highest scores. The application currently stores and queries scores in Cloud SQL for PostgreSQL. You want to improve top-score response times as much as possible while players continue submitting scores.

What should you do?

- [ ] A. Upgrade the Cloud SQL for PostgreSQL instance to the latest supported database version.
- [x] B. Store leaderboard scores in Memorystore for Redis and serve the rankings from Redis.
- [ ] C. Migrate the PostgreSQL database to AlloyDB for PostgreSQL and serve the rankings from AlloyDB.
- [ ] D. Analyze and optimize the slow leaderboard queries in Cloud SQL for PostgreSQL.

### Explanation

**Correct Answer**

**B. Store leaderboard scores in Memorystore for Redis and serve the rankings from Redis.**

**Exam Reasoning Explanation**

The slow operation is a repeated request for the highest scores under concurrent load. A Redis sorted set maintains the ranking as scores change, so the application can retrieve the top entries directly from an in-memory data structure. This targets the leaderboard’s read path. 

**Key Exam Clues**

  * **“Many concurrent players”** signals that ranking requests can arrive frequently.

  * **“Display the highest scores”** points to a top-N query over data that naturally fits a sorted set.

  * **“Improve top-score response times as much as possible”** favors a data structure designed for ranking over general database tuning.

**Why This Is Correct**

Google identifies gaming leaderboards as a use case for Memorystore for Redis because its in-memory sorted sets maintain an ordered list of scores with unique members. <https://docs.cloud.google.com/memorystore/docs/redis/memorystore-for-redis-overview>

Use each player ID as a member and the player’s score as its sort value. Redis updates the player’s position when the score changes. The leaderboard can then read the highest-ranked entries directly. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** A PostgreSQL upgrade changes the database engine version. The scenario gives no evidence that the current version causes the slowdown, and the upgrade leaves the leaderboard on the same relational query path. 

  * **Option C — Technically Possible but Not Best.** AlloyDB can improve PostgreSQL performance, but migrating the database is a broader change. A Redis sorted set directly serves the frequently requested ranking. 

  * **Option D — Technically Possible but Not Best.** Query tuning can reduce database work and is useful when the application must keep serving rankings from PostgreSQL. A sorted set gives this workload a dedicated, low-latency ranking structure. 

**Exam Trap**

The existing database is a clue about the current design. The decision depends on the operation you need to accelerate. Here, the common request is to fetch the highest scores while scores are changing.

**Foundation Concept**

A Redis sorted set associates each unique member with a score and maintains score order as members are added or updated. That makes it suitable for leaderboards and other ranked views.

**Real-World Connection**

The game can keep match results in PostgreSQL and update a Redis sorted set when a verified score changes. The leaderboard reads from Redis, and the stored results can be used to rebuild the ranking if needed.

**Memory Hook**

Player ID is the member. Score is the sort value.

**30-Second Exam Takeaway**

When the bottleneck is frequently reading the top scores while players keep submitting updates, use a Redis sorted set in Memorystore. Serve the ranking from Redis and keep durable game records in PostgreSQL if the application needs them.

**Official References**

  * [Google Cloud — Memorystore for Redis overview ](https://docs.cloud.google.com/memorystore/docs/redis/memorystore-for-redis-overview)— Identifies sorted sets as a fit for low-latency gaming leaderboards. 

  * [Redis — Sorted sets ](https://redis.io/docs/latest/develop/data-types/sorted-sets/)— Explains how Redis orders members by score and updates their rankings. 

  * [Google Cloud — Use Query Insights to improve query performance ](https://docs.cloud.google.com/sql/docs/postgres/using-query-insights)— Describes how to diagnose and tune slow Cloud SQL queries.

---

## Question 42

*Domain 2: Building and Testing Applications*

Your team manages three GKE clusters. Developers frequently switch among them using `kubectl` from a local terminal on their workstation. Each developer must authenticate with their own identity.

How should you configure cluster access following Google-recommended practices?

- [ ] A. Have developers use Cloud Shell and run `gcloud container clusters get-credentials` there when they need to switch clusters.
- [ ] B. Email developers a file that lists the clusters, users, and contexts, then have them add the entries with `kubectl config set`.
- [ ] C. Have developers open three local terminals and use `kubectl config set` in each terminal to configure a different cluster.
- [x] D. Have developers install the Google Cloud CLI locally and run `gcloud container clusters get-credentials` for the cluster they want to access.

### Explanation

**Correct Answer**

**D. Have developers install the Google Cloud CLI locally and run**`**gcloud container clusters get-credentials**`**for the cluster they want to access.**

**Exam Reasoning Explanation**

Running `get-credentials` on a developer’s workstation creates or updates the cluster entry in that workstation’s `kubeconfig` and makes it the current context. Each developer signs in with their own authorized Google Cloud identity, which GKE uses to authenticate their `kubectl` requests. 

**Key Exam Clues**

  * **“From a local terminal”** means the cluster context must be configured on the workstation.

  * **“Each developer must authenticate with their own identity”** points to individual Google Cloud sign-in.

  * **“Frequently switch among them”** calls for multiple saved contexts in the local `kubeconfig`.

**Why This Is Correct**

Google documents `gcloud container clusters get-credentials` as the command to generate a local GKE context and make it the current `kubectl` context. 

<https://docs.cloud.google.com/kubernetes-engine/docs/how-to/cluster-access-for-kubectl>

Each developer needs `kubectl`, `gke-gcloud-auth-plugin`, and the permissions for the clusters they use. Once the contexts are saved, developers can switch among them with `kubectl config use-context` without fetching the cluster details again. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** The command works in Cloud Shell, where it updates the remote environment’s `kubeconfig`. The question requires access from the developers’ local terminals. 

  * **Option B — Technically Possible but Not Best.** A manually assembled `kubeconfig` can describe clusters and users, but those entries still need a working authentication configuration. The GKE CLI generates that configuration for each developer’s local environment. 

  * **Option C — Incorrect.** `kubectl config set` edits an individual `kubeconfig` value. Opening three terminals that use the same file leaves them sharing its current context. 

**Exam Trap**

`get-credentials` and `use-context` serve different purposes. Use `get-credentials` to configure access to a GKE cluster locally. Use `use-context` to select a context that already exists.

**Foundation Concept**

A context links a cluster, a user entry, and optionally a namespace. The authentication plugin supplies credentials for the developer’s identity. Selecting a context changes the destination for commands, while the developer’s permissions govern what those commands can do.

**Real-World Connection**

A developer can configure development, staging, and production contexts once, then check `kubectl config current-context` before running a command that changes resources.

**Memory Hook**

Get credentials to configure access. Use a context to choose the cluster.

**30-Second Exam Takeaway**

For individual GKE access from a workstation, sign in locally with the Google Cloud CLI and run `get-credentials` for each cluster. Use `kubectl config use-context` for subsequent switches.

**Official References**

  * [Google Cloud — Install kubectl and configure cluster access ](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/cluster-access-for-kubectl)— Covers the authentication plugin, `get-credentials`, and context switching. 

  * [**Google Cloud — Authenticate to the Kubernetes API server**](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/api-server-authentication) — Explains individual identity and OAuth authentication for GKE users. 

  * [Kubernetes — Configure access to multiple clusters ](https://kubernetes.io/docs/tasks/access-application-cluster/configure-access-multiple-clusters/)— Explains how to organize and select contexts in a

---

## Question 43

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are building a C++ HTTP microservice for an application hosted on Google Cloud. The microservice must run in a container that includes several custom libraries developed by your team. You want to minimize maintenance of the infrastructure that runs the service.

How should you deploy the microservice?

- [ ] A. Deploy the microservice using the managed Cloud Run functions runtime.
- [ ] B. Build the container in Cloud Shell and run it on a Compute Engine VM that uses Container-Optimized OS.
- [ ] C. Build the container in Cloud Shell and deploy it to a GKE Standard cluster.
- [x] D. Build the container with Cloud Build and deploy it as a Cloud Run service.

### Explanation

**Correct Answer**

**D. Build the container with Cloud Build and deploy it as a Cloud Run service.**

**Exam Reasoning Explanation**

The container needs to package the compiled C++ executable and its custom libraries. Cloud Build can build that image from a Dockerfile, and Cloud Run can run it on managed infrastructure. This gives the team control of what goes into the image while Google manages the underlying compute. 

**Key Exam Clues**

  * **“C++ HTTP microservice”** fits a Cloud Run service using a container image with its own runtime.

  * **“Custom libraries”** calls for packaging the application’s dependencies in the image.

  * **“Minimize maintenance of the infrastructure”** favors a managed service over operating VM instances or Kubernetes node pools.

**Why This Is Correct**

Cloud Build can build a container image from your Dockerfile, and Cloud Run can deploy that image as long as it meets the container runtime contract. <https://docs.cloud.google.com/run/docs/building/containers>

Include the C++ executable and any libraries it needs at runtime in the image, publish it to Artifact Registry, and deploy it to Cloud Run. The HTTP server must listen on `0.0.0.0` at the port specified by the `PORT` environment variable. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** The supported managed Cloud Run functions runtimes do not include C++. A Cloud Run service can run a container that packages the C++ executable and its dependencies. 

  * **Option B — Technically Possible but Not Best.** Container-Optimized OS can run the image, but the team must provision and configure the Compute Engine VM that hosts it. 

  * **Option C — Technically Possible but Not Best.** GKE Standard can run the image, but it adds Kubernetes cluster and node-pool configuration to the deployment. Building from Cloud Shell does not reduce those runtime responsibilities. 

**Exam Trap**

Custom libraries are a packaging requirement. Once the executable and libraries are in a compatible container image, the service can run on a managed platform.

**Foundation Concept**

Cloud Build creates the deployable image. Cloud Run hosts the running service and manages its infrastructure. The Dockerfile defines the executable and dependencies that travel with the application.

**Real-World Connection**

A team can use a multi-stage Dockerfile to compile the C++ service, then copy the executable and required runtime libraries into the final image that Cloud Run deploys.

**Memory Hook**

Cloud Build packages the service. Cloud Run runs it.

**30-Second Exam Takeaway**

For a C++ HTTP service with custom dependencies and minimal infrastructure maintenance, build a compatible container with Cloud Build and deploy it as a Cloud Run service. Package the required libraries in the image and follow the Cloud Run port contract.

**Official References**

  * [Google Cloud — Build sources to containers ](https://docs.cloud.google.com/run/docs/building/containers)— Covers building a custom image from a Dockerfile with Cloud Build. 

  * [Google Cloud — Cloud Run container runtime contract ](https://docs.cloud.google.com/run/docs/container-contract)— Defines image compatibility and HTTP listener requirements. 

  * [Google Cloud — Cloud Run functions runtimes ](https://docs.cloud.google.com/run/docs/runtimes/function-runtimes)— Lists supported managed function languages.

---

## Question 44

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your company is hosting a global event and will deploy its registration portal on Cloud Run. The marketing team wants attendees to use the company’s domain, such as `register.example.com` or `example.com/register`, so they can publish a branded address.

How should you configure access following Google-recommended practices?

- [ ] A. Create a `CNAME` record that aliases the registration hostname to the default Cloud Run hostname.
- [ ] B. Run HAProxy on a Compute Engine VM and configure it to forward requests for the custom domain to the Cloud Run service.
- [ ] C. Use Cloud Armor to block direct requests to the default Cloud Run URL and allow only requests routed through the custom domain.
- [x] D. Place a global external Application Load Balancer in front of Cloud Run and point the custom hostname’s DNS record to the load balancer’s IP address.

### Explanation

**Correct Answer**

**D. Place a global external Application Load Balancer in front of Cloud Run and point the custom hostname’s DNS record to the load balancer’s IP address.**

**Exam Reasoning Explanation**

The portal needs both a branded public address and a way to route requests to Cloud Run. DNS resolves the hostname to the load balancer’s frontend IP address. The load balancer then uses its URL map to route requests by hostname or path. Google recommends this setup for Cloud Run custom domains. 

**Key Exam Clues**

  * **“Global event”** calls for a public entry point that attendees can reach worldwide.

  * **“**`**register.example.com**`**or**`**example.com/register**`**”** calls for hostname or URL path routing.

  * **“Google-recommended practices”** favors Google Cloud’s managed load balancer over a proxy deployed on a VM.

**Why This Is Correct**

Google recommends a global external Application Load Balancer for mapping a custom domain to Cloud Run because it supports TLS for the custom hostname and routing by URL path. <https://docs.cloud.google.com/run/docs/mapping-custom-domains>

Configure an HTTPS frontend with a certificate for the hostname, attach the Cloud Run service through a serverless network endpoint group (NEG), and set the URL map to route matching requests to that backend. Point the hostname’s DNS record to the load balancer’s static frontend IP address.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** A `CNAME` aliases a DNS name. On its own, it leaves the custom hostname unconfigured in Cloud Run, provides no TLS certificate for that hostname, and cannot route a URL path. 

  * **Option B — Technically Possible but Not Best.** A reverse proxy can forward requests to Cloud Run, but running it on Compute Engine adds responsibility for the VM, proxy configuration, and availability. Google recommends the managed load balancer for this use case. 

  * **Option C — Incorrect.** Cloud Armor filters requests that pass through the load balancer. Direct requests to the default Cloud Run URL can bypass those policies unless Cloud Run ingress or default URL settings restrict them. Cloud Armor also leaves custom-domain routing to the load balancer. 

**Exam Trap**

A DNS record can direct `register.example.com` to a frontend. It cannot direct only `/register` to a backend. The load balancer’s URL map evaluates that path after the request arrives.

**Foundation Concept**

DNS resolves the hostname, the HTTPS frontend presents the certificate, and the URL map selects the backend. These functions work together to serve Cloud Run through a branded address.

**Real-World Connection**

A company could route `example.com/register` to the Cloud Run registration service through the load balancer while sending other paths on the same hostname to its main website.

**Memory Hook**

DNS finds the frontend. The URL map finds the backend.

**30-Second Exam Takeaway**

For a production Cloud Run service that needs a custom hostname or path, use a global external Application Load Balancer with a serverless NEG. Point DNS to the frontend IP and configure the URL map to send matching requests to Cloud Run.

**Official References**

  * [Google Cloud — Map custom domains ](https://docs.cloud.google.com/run/docs/mapping-custom-domains)— Identifies the recommended Cloud Run setup and explains support for TLS and URL path routing.

  * [Google Cloud — Set up a global external Application Load Balancer with Cloud Run ](https://docs.cloud.google.com/load-balancing/docs/https/setup-global-ext-https-serverless)— Covers the static IP, HTTPS frontend, serverless NEG, URL map, and DNS configuration. 

  * [Google Cloud — Cloud Armor integration with Cloud Run ](https://docs.cloud.google.com/armor/docs/integrating-cloud-armor)— Explains where Cloud Armor applies and how direct requests can bypass the load balancer.

---

## Question 45

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You develop the ticketing website for a local concert venue. When a customer selects a seat and submits a reservation, the website must show whether the seat was successfully reserved in the response to that same request.

How should you design the reservation flow?

- [ ] A. Publish the reservation request to a Pub/Sub topic and have the backend subscribe to the topic to process it.
- [ ] B. Write the reservation request to a Cloud Storage bucket and use the object creation event to trigger the reservation backend.
- [ ] C. Add the reservation request to a Cloud Tasks queue and have the task start a workflow that processes it.
- [x] D. Send the reservation in an HTTP `POST` request to an Application Load Balancer that routes it to the reservation backend.

### Explanation

**Correct Answer**

**D. Send the reservation in an HTTP**`**POST**`**request to an Application Load Balancer that routes it to the reservation backend.**

**Exam Reasoning Explanation**

The customer is waiting for the reservation outcome. The backend must check and reserve the seat while handling the request, then return the result through the load balancer. This lets the website distinguish a confirmed reservation from a seat that is already unavailable. 

**Key Exam Clues**

  * **“Successfully reserved”** requires confirmation that the backend completed the reservation.

  * **“That same request”** calls for a synchronous request-response flow.

  * **“Selects a seat”** means the backend must determine availability before returning success.

**Why This Is Correct**

An Application Load Balancer proxies HTTP requests to the backend and returns the backend’s response to the client. <https://docs.cloud.google.com/load-balancing/docs/application-load-balancer>

The backend should return success after committing the reservation. If the seat is unavailable, it can report that outcome in the same response.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** Publishing to Pub/Sub hands the request to an asynchronous subscriber. Successful publication confirms receipt of the message, while seat availability is determined later by the backend. 

  * **Option B — Violates Requirement.** The Cloud Storage upload confirms that the request object was written. The object creation event invokes the reservation backend separately. 

  * **Option C — Violates Requirement.** Cloud Tasks can start a workflow asynchronously. The task can be marked complete when the workflow starts, before the workflow finishes reserving the seat. 

**Exam Trap**

An acknowledgment that work was accepted is different from confirmation that it succeeded. Here, the response needs to reflect the seat’s final reservation outcome.

**Foundation Concept**

Keep an operation synchronous when the caller needs its outcome to continue. Use asynchronous processing for follow-up work whose result can arrive later.

**Real-World Connection**

If two customers request the same seat, the backend can enforce a single successful reservation with an atomic database update. One customer receives confirmation and the other sees that the seat is unavailable. A confirmation email can be sent separately.

**Memory Hook**

Confirm the seat after the reservation commits.

**30-Second Exam Takeaway**

When a customer needs the result in the original response, route the HTTP request directly to the backend that performs the operation. Use queues and events for follow-up work that can finish after the response.

**Official References**

  * [**Google Cloud — Application Load Balancer overview**](https://docs.cloud.google.com/load-balancing/docs/application-load-balancer) — Describes proxy-based HTTP and HTTPS routing to backend services. 

  * [**Google Cloud — What is Pub/Sub**](https://docs.cloud.google.com/pubsub/docs/overview)**?** — Explains asynchronous communication between publishers and subscribers. 

  * [Google Cloud — Queue workflow executions using Cloud Tasks ](https://docs.cloud.google.com/workflows/docs/create-http-task)— Explains asynchronous dispatch and when Cloud Tasks considers the task complete.

---

## Question 46

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your hotel booking API runs on multiple instances. You want to limit each customer to approximately 1,000 room searches and replenish that customer’s allowance after a successful booking. The quota must also reset every 24 hours. Low search latency is more important than exact enforcement, so occasional requests above the target are acceptable.

How should you enforce the quota?

- [ ] A. Record each search and booking in BigQuery. On each search, count the customer’s requests from the previous 24 hours and deny the search if the search count exceeds 1,000 times the booking count.
- [ ] B. Maintain a per-customer counter in each API instance’s memory. Reset it after a successful booking or after 24 hours, and deny searches when the counter exceeds 1,000.
- [ ] C. Maintain a Firestore counter document keyed by customer ID. Reset it after a successful booking or after 24 hours, and deny searches when the counter exceeds 1,000.
- [x] D. Configure a per-customer Apigee Quota policy with `Synchronous` set to `false`. Reset the allowance after a successful booking and at the end of each 24-hour quota period.

### Explanation

**Correct Answer**

**D. Configure a per-customer Apigee Quota policy with**`**Synchronous**`**set to**`**false**`**. Reset the allowance after a successful booking and at the end of each 24-hour quota period.**

**Exam Reasoning Explanation**

Apigee can enforce a separate search quota for each customer at the API gateway. With distributed counters and asynchronous updates, the policy avoids synchronizing the counter on every request. Some concurrent requests can pass before the latest count is synchronized, which fits the stated latency trade-off. 

**Key Exam Clues**

  * **“Each customer”** calls for a separate counter keyed by an authenticated customer ID.

  * **“After a successful booking”** means only a confirmed booking replenishes that customer’s allowance.

  * **“Every 24 hours”** calls for a time-based quota reset in addition to the booking-based reset.

  * **“Occasional requests above the target are acceptable”** permits asynchronous counter updates.

**Why This Is Correct**

Apigee’s Quota policy supports distributed per-customer counters and asynchronous counter updates through `<Distributed>true</Distributed>` and `<Synchronous>false</Synchronous>`. <https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/quota-policy>

Apply the policy to search requests with an allowance of 1,000, an interval of `24`, a time unit of `hour`, and an identifier derived from the authenticated customer. On the successful booking path, use `ResetQuota` to replenish that same customer’s allowance. The Quota policy handles the scheduled reset. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** The rolling search-to-booking ratio can accumulate allowance across multiple bookings. That differs from resetting the allowance after each successful booking. It also puts an analytical query on every search request. 

  * **Option B — Incorrect.** Each API instance tracks only the requests it handles. Requests from the same customer can reach different instances, and restarting an instance loses its counter.

  * **Option C — Technically Possible but Not Best.** Firestore can hold a shared counter, but a reliable check and increment adds a database transaction to each search. Concurrent updates to the same customer document can cause transaction retries. 

**Exam Trap**

A target of 1,000 requests and a hard ceiling of 1,000 requests are different requirements. Asynchronous quota updates fit this scenario because the business accepts occasional overruns. A hard ceiling would require synchronous distributed updates. 

**Foundation Concept**

The quota policy defines who gets a counter, how much usage is allowed, and when the period resets. `ResetQuota` adjusts a specific counter when a business event occurs, such as a confirmed booking.

**Real-World Connection**

A booking API can apply the Quota policy on the search route and run `ResetQuota` only after the booking backend confirms success. Both routes use the same authenticated customer identifier.

**Memory Hook**

Count searches by customer. Replenish on booking. Reset every 24 hours.

**30-Second Exam Takeaway**

Use a distributed Apigee Quota policy when several API instances must share a per-customer allowance. Choose asynchronous updates when latency takes priority and occasional overruns are acceptable. Use `ResetQuota` for the successful booking event.

**Official References**

  * [Google Cloud — Apigee Quota policy ](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/quota-policy)— Documents per-customer identifiers, quota intervals, and asynchronous distributed counters. 

  * [Google Cloud — Apigee ResetQuota policy ](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/reset-quota-policy)— Explains how to replenish the allowance for a specific quota identifier. 

  * [**Firebase — Firestore transactions and batched writes**](https://firebase.google.com/docs/firestore/manage-data/transactions) — Explains atomic read and write operations and retries after concurrent edits.

---

## Question 47

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your team wants to reduce compute costs on a GKE Autopilot cluster. The application’s manifests omit resource requests. The application is stateless, tolerates Pod interruptions and temporary reductions in capacity, and has no specialized hardware or memory requirements. You want to lower costs quickly while letting Autopilot provision capacity for the workload.

What should you do?

- [ ] A. Set both the CPU request and the CPU limit to 5 vCPUs in the Deployment manifest.
- [x] B. Run the workload as Spot Pods by adding `cloud.google.com/gke-spot: "true"` to the Pod template’s `nodeSelector`.
- [ ] C. Use Cloud Trace and Cloud Monitoring to find peak memory usage over the past 30 days, then set the Pod’s memory request to that value.
- [ ] D. Select the `Balanced` ComputeClass in the Deployment manifest.

### Explanation

**Correct Answer**

**B. Run the workload as Spot Pods by adding**`**cloud.google.com/gke-spot: "true"**`**to the Pod template’s**`**nodeSelector**`**.**

**Exam Reasoning Explanation**

The workload can tolerate the interruption risk that comes with lower-priced Spot capacity. A change to the Pod template lets Autopilot provision matching nodes when Spot capacity is available. Autopilot also supplies default resource requests where the manifest omits them.

**Key Exam Clues**

  * **“Stateless”** means replacement Pods can resume work without recovering local application state.

  * **“Tolerates Pod interruptions and temporary reductions in capacity”** makes Spot pricing a viable trade-off.

  * **“No specialized hardware or memory requirements”** gives no reason to select a larger compute class.

  * **“Lower costs quickly”** favors a manifest change that immediately makes the workload eligible for lower-priced compute.

**Why This Is Correct**

GKE Autopilot supports lower-priced Spot Pods for interruption-tolerant workloads and automatically provisions eligible nodes when you request them through the Pod’s `nodeSelector`. <https://docs.cloud.google.com/kubernetes-engine/docs/how-to/autopilot-spot-pods>

The selector changes the type of capacity the Pods use. Autopilot still uses resource requests to size that capacity and supplies defaults for omitted requests. Pods can remain pending when matching Spot capacity is unavailable. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Requesting 5 vCPUs reserves that amount per Pod for scheduling. The scenario provides no usage evidence to support that size, so the change could increase cost. 

  * **Option C — Technically Possible but Not Best.** Historical usage can inform rightsizing, but one peak memory value addresses only memory. This approach also leaves the workload on its existing pricing model. 

  * **Option D — Different Use Case.** The `Balanced` ComputeClass provides higher maximum CPU and memory capacity. It addresses larger resource requirements, which the workload does not have. 

**Exam Trap**

Missing resource requests can draw attention to rightsizing. The decisive clue is that the workload can tolerate disruption, which lets you change the price of the capacity it runs on.

**Foundation Concept**

Spot selection and resource sizing are separate decisions. The selector determines which capacity the Pod can use. Resource requests determine how much CPU and memory Autopilot needs to allocate for it.

**Real-World Connection**

A team can run retryable background workers as Spot Pods and keep workloads that need dependable capacity on standard Pods.

**Memory Hook**

Use Spot for workloads that can wait or restart.

**30-Second Exam Takeaway**

For stateless, interruption-tolerant workloads on GKE Autopilot, select Spot Pods in the Pod template to lower compute costs. Autopilot handles provisioning, and placement depends on available Spot capacity.

**Official References**

  * [Google Cloud — Run fault-tolerant workloads at lower costs in Spot Pods ](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/autopilot-spot-pods)— Documents the selector, lower pricing, and eviction behavior. 

  * [Google Cloud — Resource requests in Autopilot ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/autopilot-resource-requests)— Explains how Autopilot applies defaults and uses requests to provision resources. 

  * [Google Cloud — About Balanced and Scale-Out ComputeClasses in Autopilot clusters ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/balanced-scale-out-autopilot)— Explains when to use the `Balanced` class.

---

## Question 48

*Domain 3: Configuring Cloud-Native Applications for Deployment*

A Cloud Run service checks Cloud Storage bucket names against your organization’s naming policy. The service must receive each bucket creation event in the monitored project as soon as it is available. If a bucket name violates the policy, the service alerts the project owner.

How should you deliver these events to Cloud Run following Google-recommended practices?

- [x] A. Configure an Eventarc Cloud Audit Logs trigger for `storage.buckets.create` and route matching events to the Cloud Run service.
- [ ] B. Create a log-based metric for bucket creations and configure a metric alert to notify the Cloud Run service through a webhook.
- [ ] C. Create a log-based alert for audit entries matching `storage.buckets.create` and send notifications to a Cloud Run webhook.
- [ ] D. Create a log-based alert for audit entries matching `storage.buckets.create`. Send notifications to a Pub/Sub topic that pushes them to Cloud Run.

### Explanation

**Correct Answer**

**A. Configure an Eventarc Cloud Audit Logs trigger for**`**storage.buckets.create**`**and route matching events to the Cloud Run service.**

**Exam Reasoning Explanation**

Cloud Run needs to evaluate each bucket creation individually. Eventarc can route each matching audit log event directly to the validator. The application then decides whether the bucket name warrants notifying the project owner. 

**Key Exam Clues**

  * **“Each bucket creation event”** calls for individual event delivery.

  * **“Bucket creation”** identifies an administrative operation on a bucket, distinct from uploading an object.

  * **“If a bucket name violates the policy”** means the Cloud Run application needs the event details to decide whether to alert.

**Why This Is Correct**

Eventarc can invoke Cloud Run when Cloud Audit Logs writes an entry that matches the trigger’s filters. <https://docs.cloud.google.com/eventarc/standard/docs/run/route-trigger-cloud-audit-logs>

Use `type=google.cloud.audit.log.v1.written`, `serviceName=storage.googleapis.com`, and `methodName=storage.buckets.create`. These filters select the Cloud Storage bucket creation operation and deliver its event to the service for validation.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Different Use Case.** A log-based metric lets Monitoring evaluate a metric condition. The resulting alert does not carry each individual audit event to the validator. 

  * **Option C — Violates Requirement.** A log-based alert matches the right operation, but its notifications are governed by alerting and notification limits. A webhook delivers those notifications and can leave individual bucket creations unevaluated. 

  * **Option D — Violates Requirement.** Pub/Sub transports the alerts that Monitoring emits. Adding it after the alerting policy does not turn the notifications into a stream of individual audit events. 

**Exam Trap**

Bucket creation and object creation are different operations. Use the audit-log method `storage.buckets.create` to detect a new bucket. An object-finalization event applies to an object written inside a bucket. 

**Foundation Concept**

Event delivery gives an application the input it needs to make a decision. Alerting sends a notification when a condition is met. Here, the application must inspect the bucket name before that condition can be determined.

**Real-World Connection**

A compliance service can extract the bucket name from the incoming event, compare it with the organization’s naming convention, and notify the project owner only when the name fails validation.

**Memory Hook**

Route the creation event first. Alert after validation.

**30-Second Exam Takeaway**

When Cloud Run must process individual bucket creation events, use an Eventarc Cloud Audit Logs trigger filtered on `storage.buckets.create`. Keep the naming decision and owner notification in the service.

**Official References**

  * [Google Cloud — Route audit log events to Cloud Run ](https://docs.cloud.google.com/eventarc/standard/docs/run/route-trigger-cloud-audit-logs)— Explains how Eventarc delivers matching audit events directly to a Cloud Run service. 

  * [Google Cloud — Manage Eventarc triggers ](https://docs.cloud.google.com/eventarc/docs/managing-triggers)— Shows the exact event type, service name, and method name for bucket creation. 

  * [**Google Cloud — Configure notifications for log-based metrics**](https://docs.cloud.google.com/logging/docs/logs-based-metrics/charts-and-alerts) — Explains metric-based alert conditions and their log-entry limitations.

---

## Question 49

*Domain 2: Building and Testing Applications*

You are configuring a Compute Engine VM for development and need to choose between SSD Persistent Disk and Standard Persistent Disk. Your cloud architect is unavailable. You want a quick comparison of the trade-offs and the ability to ask follow-up questions while working in the Google Cloud console.

What should you do?

- [ ] A. Review reference architectures for similar workloads in the Cloud Architecture Center.
- [ ] B. Post a question about the two disk types on Reddit or Stack Overflow.
- [x] C. Open Gemini Cloud Assist and ask, “What is the difference between SSD and Standard Persistent Disks?”
- [ ] D. Read the Compute Engine documentation for Persistent Disk.

### Explanation

**Correct Answer**

**C. Open Gemini Cloud Assist and ask, “What is the difference between SSD and Standard Persistent Disks?”**

**Exam Reasoning Explanation**

The decision requires both an initial comparison and a way to refine it for your development workload. Gemini Cloud Assist can compare Google Cloud products in the console and use the previous messages in the conversation to answer follow-up questions. 

**Key Exam Clues**

  * **“Quick comparison”** calls for a focused explanation of the two options.

  * **“Ask follow-up questions”** calls for a conversational interface.

  * **“While working in the Google Cloud console”** points to the integrated Gemini Cloud Assist panel.

**Why This Is Correct**

Gemini Cloud Assist provides an in-console chat panel that can compare Google Cloud products and answer follow-up questions in the same conversation. <https://docs.cloud.google.com/cloud-assist/chat-panel>

Start with the two disk types, then describe the VM’s workload, such as whether it performs many small random reads or mostly sequential I/O. That information helps narrow the comparison to the performance characteristics that matter. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** The Cloud Architecture Center provides reference designs and guidance for broader workloads. Reviewing those designs adds work when the decision is a focused comparison of two disk types. 

  * **Option B — Technically Possible but Not Best.** A forum can offer useful community experience, but posting depends on when someone replies and takes the discussion outside the console.

  * **Option D — Technically Possible but Not Best.** The Compute Engine documentation provides the official disk comparison. Gemini Cloud Assist also meets the requirement to ask follow-up questions in the console. 

**Exam Trap**

The deciding clue is how you need to get the information. Reading the product documentation is a valid way to compare disk types. An interactive comparison in the console calls for Gemini Cloud Assist.

**Foundation Concept**

SSD Persistent Disk (`pd-ssd`) suits workloads that need lower latency and more IOPS. Standard Persistent Disk (`pd-standard`) is a lower-cost choice for workloads that primarily perform sequential I/O. 

**Real-World Connection**

A developer can ask for the initial comparison, then explain that the VM frequently builds projects with many small files and ask which disk characteristics matter if the build is storage-bound.

**Memory Hook**

Use console chat for a comparison you can refine.

**30-Second Exam Takeaway**

When you need an interactive comparison of Google Cloud options while configuring a resource, use Gemini Cloud Assist in the console. For Persistent Disk, describe the workload’s I/O pattern so the discussion addresses the relevant latency, IOPS, and cost trade-offs.

**Official References**

  * [**Google Cloud — Use Gemini Cloud Assist in the Google Cloud console**](https://docs.cloud.google.com/cloud-assist/chat-panel) — Covers product comparisons and contextual follow-up questions. 

  * [**Google Cloud — Persistent Disk**](https://docs.cloud.google.com/compute/docs/disks/persistent-disks) — Describes SSD and Standard Persistent Disk characteristics and use cases. 

  * [Google Cloud — Cloud Architecture Center ](https://docs.cloud.google.com/architecture)— Describes the scope of reference architectures and design guidance.

---

## Question 50

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your Google Cloud application makes Pub/Sub requests using the signed-in user’s Cloud Identity credentials. Each user has a dedicated topic and a pull subscription attached to that topic. All topics and subscriptions reside in the same project.

![Diagram: one app publishes to a Pub/Sub topic; the queued messages reach a second app through a subscription; an arrow labelled "User Identity" links the two apps](assets/img/gpcde/e6q50-pubsub-per-user.jpg)

You need IAM to restrict each user to publishing to their assigned topic and retrieving messages from their assigned subscription. What should you do?

- [ ] A. Grant each user a custom role containing `pubsub.topics.create` and `pubsub.subscriptions.create`.
- [x] B. Grant each user `roles/pubsub.publisher` on their assigned topic and `roles/pubsub.subscriber` on their assigned subscription.
- [ ] C. Grant each user `roles/pubsub.publisher` and `roles/pubsub.subscriber` at the project level.
- [ ] D. Run the application under a shared service account that has `roles/pubsub.publisher` and `roles/pubsub.subscriber`.

### Explanation

**Correct Answer**

**B. Grant each user**`**roles/pubsub.publisher**`**on their assigned topic and**`**roles/pubsub.subscriber**`**on their assigned subscription.**

**Exam Reasoning Explanation**

Pub/Sub checks publish permission on the destination topic and consume permission on the pull subscription. By binding each role to the corresponding resource, you authorize both operations for the signed-in user without extending the grants to other users’ resources. 

**Key Exam Clues**

  * **“Signed-in user’s Cloud Identity credentials”** identifies the principal that Pub/Sub authorizes.

  * **“Assigned topic”** sets the scope for the Publisher role.

  * **“Assigned subscription”** sets the scope for the Subscriber role.

  * **“Same project”** makes project-level grants too broad for per-user isolation.

**Why This Is Correct**

The Pub/Sub Publisher role supplies `pubsub.topics.publish` on the topic. The Pub/Sub Subscriber role supplies `pubsub.subscriptions.consume` on the subscription, which lets the user pull and acknowledge messages. <https://docs.cloud.google.com/pubsub/docs/access-control>

Binding the roles directly to the assigned topic and subscription gives each user the permissions required for those two resources.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** The listed permissions govern resource creation. Publishing to an existing topic and pulling from an existing subscription require separate permissions. 

  * **Option C — Violates Requirement.** Topics and subscriptions inherit applicable project-level grants. These bindings would let each user publish to other topics and consume from other subscriptions in the project. 

  * **Option D — Violates Requirement.** Pub/Sub would evaluate requests against the shared service account’s permissions. This approach leaves the application responsible for enforcing the user-by-user separation that IAM must provide here. 

**Exam Trap**

“Subscribe” can refer to creating a subscription or consuming messages from one. The subscription already exists in this scenario, so the required permission is `pubsub.subscriptions.consume`.

**Foundation Concept**

An IAM binding grants a role to a principal at a resource scope. For Pub/Sub, the scope follows the operation: publish on the topic and consume on the subscription. Project-level grants can apply across both resource types. 

**Real-World Connection**

When provisioning a user’s messaging resources, an administrator can create the topic and pull subscription, then bind Publisher on the topic and Subscriber on the subscription to that user’s Cloud Identity account.

**Memory Hook**

Publisher on the topic. Subscriber on the subscription.

**30-Second Exam Takeaway**

For per-user access to existing Pub/Sub resources, bind each role to the resource on which the operation occurs. Grant publishing on the assigned topic and message consumption on the assigned subscription.

**Official References**

  * [Google Cloud — Pub/Sub access control with IAM ](https://docs.cloud.google.com/pubsub/docs/access-control)— Lists predefined roles and the permissions required for publish, pull, acknowledge, and create operations. 

  * [**Google Cloud — Pull messages from Pub/Sub**](https://docs.cloud.google.com/pubsub/docs/pull-messages) — Confirms that Subscriber is granted on the pull subscription. 

  * [**Google Cloud — Using resource hierarchy for access control**](https://docs.cloud.google.com/iam/docs/resource-hierarchy-access-control) — Explains how project-level grants are inherited by child resources.

---

## Question 51

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are designing a Google Cloud system that receives a continuous stream of events from thousands of devices. The application tier needs to read and update current device records, and analysts need to query historical events using SQL.

![Diagram: devices send data to 1 (Ingest, next to Cloud Monitoring and Cloud Logging), then to 2 (pipeline). The pipeline feeds 3 (Transaction Databases) and 4 (Analytics), which serve GKE, App Engine and Compute Engine (Application and Presentation)](assets/img/gpcde/e6q51-streaming-pipeline.jpg)

The architecture has four steps.

  1. Ingest the device events into a messaging layer.

  2. Process and transform the events in a streaming pipeline.

  3. Store current device records in a database that supports application transactions.

  4. Store event history in a data warehouse for SQL analysis.

The pipeline writes to both storage destinations. Which services should you use for steps 1 through 4?

- [ ] A. 1) Dataflow, 2) Pub/Sub, 3) Firestore, 4) BigQuery.
- [x] B. 1) Pub/Sub, 2) Dataflow, 3) Firestore, 4) BigQuery.
- [ ] C. 1) Pub/Sub, 2) Dataflow, 3) BigQuery, 4) Firestore.
- [ ] D. 1) App Engine, 2) Pub/Sub, 3) BigQuery, 4) Firestore.

### Explanation

**Correct Answer**

**B. 1) Pub/Sub, 2) Dataflow, 3) Firestore, 4) BigQuery.**

**Exam Reasoning Explanation**

Pub/Sub receives events and makes them available to consumers. Dataflow processes the stream and sends its results to two destinations. Firestore serves the application’s current device records, while BigQuery holds historical events for SQL analysis. 

**Key Exam Clues**

  * **“Messaging layer”** points to Pub/Sub for event ingestion.

  * **“Process and transform”** points to Dataflow for stream processing.

  * **“Current device records”** and **“application transactions”** point to an operational database such as Firestore.

  * **“Historical events”** and **“SQL analysis”** point to BigQuery.

**Why This Is Correct**

Google documents the streaming pattern in which Pub/Sub ingests events and Dataflow processes them before writing to BigQuery. 

<https://docs.cloud.google.com/dataflow/docs/tutorials/dataflow-stream-to-bigquery>

A Dataflow pipeline can also write current device records to Firestore using the Apache Beam Firestore connector. Firestore supports transactions on operational data, and BigQuery lets analysts run SQL across the accumulated event history. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** It reverses ingestion and processing. Pub/Sub receives and distributes the events, and Dataflow runs the transformation pipeline. The two storage assignments are correct. 

  * **Option C — Incorrect.** It reverses the storage destinations. Firestore fits transactional reads and updates of current device records. BigQuery fits SQL analysis across historical events. 

  * **Option D — Incorrect.** App Engine can host application code, but Pub/Sub is the managed messaging layer for ingestion. Pub/Sub also does not run the requested transformation pipeline, and this option reverses the database and warehouse roles. 

**Exam Trap**

Steps 3 and 4 are parallel destinations. The pipeline sends current state to the operational database and historical events to the warehouse. The step numbers do not imply that historical events must pass through Firestore before reaching BigQuery.

**Foundation Concept**

Ingestion decouples event producers from consumers. Stream processing transforms events in transit. An operational database serves application reads and writes, while a warehouse supports analytical queries across many records.

**Real-World Connection**

A device dashboard can read the latest reported state from Firestore while analysts query the same fleet’s historical readings in BigQuery to identify recurring faults.

**Memory Hook**

Pub/Sub receives. Dataflow transforms. Firestore serves current state. BigQuery analyzes history.

**30-Second Exam Takeaway**

Assign a service to each architectural role. Use Pub/Sub for ingestion, Dataflow for stream processing, Firestore for transactional application records, and BigQuery for SQL analytics.

**Official References**

  * [**Google Cloud — Stream from Pub/Sub to BigQuery**](https://docs.cloud.google.com/dataflow/docs/tutorials/dataflow-stream-to-bigquery) — Demonstrates ingestion through Pub/Sub and processing through Dataflow before writing to BigQuery. 

  * [Google Cloud — Firestore overview ](https://docs.cloud.google.com/firestore/native/docs/overview)— Describes the document database and its transaction support. 

  * [**Google Cloud — BigQuery overview**](https://docs.cloud.google.com/bigquery/docs/introduction) — Describes serverless SQL analytics and continuous data ingestion.

---

## Question 52

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are exposing a PHP application as a public API on Google Cloud. Client requests first reach an existing Cloud Load Balancing frontend. Before requests reach the PHP backend, you need to authenticate callers, enforce API usage quotas, and collect metrics by API consumer.

![Diagram: a computer sends requests to Cloud Load Balancing, then to an empty box, then to a PHP app](assets/img/gpcde/e6q52-api-architecture.jpg)

Which component should you place between the load balancer and the PHP backend?

- [ ] A. Identity-Aware Proxy
- [ ] B. App Engine
- [ ] C. GKE Ingress for Application Load Balancers
- [x] D. Cloud Endpoints

### Explanation

**Correct Answer**

**D. Cloud Endpoints**

**Exam Reasoning Explanation**

The load balancer already handles traffic routing. The missing component must manage API requests by checking credentials, enforcing usage quotas, and reporting metrics about calls. Cloud Endpoints provides those capabilities through its Extensible Service Proxy V2 (ESPv2), which runs in front of the PHP backend. 

**Key Exam Clues**

  * **“Existing Cloud Load Balancing frontend”** means the traffic routing layer is already in place.

  * **“Authenticate callers”** requires checking the credentials configured for the API.

  * **“Enforce API usage quotas”** requires tracking usage against consumer limits.

  * **“Collect metrics by API consumer”** calls for API-level monitoring.

**Why This Is Correct**

Cloud Endpoints uses ESPv2 to apply API policies before forwarding requests to the backend and to report metrics after the backend responds. Google documents load balancing in front of ESPv2 as a supported architecture. <https://docs.cloud.google.com/endpoints/docs/openapi/architecture-overview>

For an OpenAPI-based deployment, ESPv2 can validate a caller’s JWT, enforce a quota associated with the consumer’s Google Cloud project, and report API activity to Cloud Monitoring. The API key identifies the consumer project for quota accounting. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** Identity-Aware Proxy authenticates users and applies IAM-based access controls to protected applications. Consumer quotas and API usage reporting require API management capabilities. 

  * **Option B — Different Use Case.** App Engine can host the PHP application. Hosting the application alone leaves the API authentication, quota, and reporting requirements to other components. 

  * **Option C — Different Use Case.** GKE Ingress provisions an Application Load Balancer and routes requests to Kubernetes services. The architecture already has a load balancer and needs a component that applies API policies. 

**Exam Trap**

Identity-Aware Proxy is tempting because the question mentions authentication. Read the full requirement: the same component must also enforce consumer quotas and report API usage.

**Foundation Concept**

The load balancer routes traffic. The API proxy applies policies and records API activity. The PHP backend handles the application’s business logic.

**Real-World Connection**

A company exposing a PHP inventory API to partners can use ESPv2 to validate caller tokens, apply quotas by consumer project, and monitor each partner’s request volume and errors.

**Memory Hook**

Cloud Endpoints checks who is calling, tracks how much they call, and reports how the API responds.

**30-Second Exam Takeaway**

When an existing load balancer fronts an API that needs authentication, consumer quotas, and usage metrics, place Cloud Endpoints with ESPv2 before the backend.

**Official References**

  * [Google Cloud — Architectural overview of Cloud Endpoints ](https://docs.cloud.google.com/endpoints/docs/openapi/architecture-overview)— Explains ESPv2 placement, authentication, and telemetry. 

  * [**Google Cloud — About Cloud Endpoints quotas**](https://docs.cloud.google.com/endpoints/docs/openapi/quotas-overview) — Explains how quotas are applied per consumer project. 

  * [Google Cloud — Monitoring your API ](https://docs.cloud.google.com/endpoints/docs/openapi/monitoring-your-api)— Describes API consumer activity and the metrics collected by Cloud Endpoints.

---

## Question 53

*Domain 4: Integrating Applications with Google Cloud Services*

Your ecommerce application runs on Google Kubernetes Engine (GKE) behind Cloud Load Balancing. To process customer requests, it calls third-party APIs for credit card processing, shipping, and inventory.

![Diagram: a computer sends requests to Cloud Load Balancing, then to an app on GKE, which calls three external APIs: Inventory, Shipping and Credit Card Processing](assets/img/gpcde/e6q53-ecommerce-apis.jpg)

Customers report intermittent slow responses. The application currently emits no application metrics. You need to determine whether slow requests spend most of their time in your code or waiting for a particular third-party API.

What should you do?

- [ ] A. Modify the application to read the `X-Cloud-Trace-Context` header and forward it in calls to downstream services.
- [ ] B. Install the Ops Agent inside the application container and configure it to collect application metrics.
- [ ] C. Enable Google Cloud Managed Service for Prometheus on the GKE cluster to collect application metrics.
- [x] D. Add the OpenTelemetry SDK for the application’s language and instrument its request handlers and outbound API calls.

### Explanation

**Correct Answer**

**D. Add the OpenTelemetry SDK for the application’s language and instrument its request handlers and outbound API calls.**

**Exam Reasoning Explanation**

Intermittent latency calls for visibility into individual slow requests. Instrument the incoming request and each outgoing API call so you can compare time spent in the application with time spent waiting for payment, shipping, or inventory. OpenTelemetry also lets the application emit metrics for tracking latency trends. 

**Key Exam Clues**

  * **“Intermittent slow responses”** calls for inspecting individual slow requests.

  * **“No application metrics”** means the application needs instrumentation to generate telemetry.

  * **“Waiting for a particular third-party API”** calls for a timing span around each outbound call.

**Why This Is Correct**

OpenTelemetry instrumentation generates trace spans and metrics for application behavior, including operations that standard infrastructure monitoring cannot observe. <https://docs.cloud.google.com/monitoring/custom-metrics/open-telemetry>

Create an inbound span for request handling and child spans for the third-party HTTP calls, then export the traces to Cloud Trace. An outbound span measures the time your application waits for the provider, even if you cannot see how the provider processes the request internally. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** Forwarding `X-Cloud-Trace-Context` passes correlation information. The application still needs instrumentation to create and export spans that record the duration of its operations. 

  * **Option B — Different Use Case.** The Ops Agent is designed to collect telemetry from Compute Engine instances. Installing it inside an application container leaves the request handlers and outbound calls uninstrumented. 

  * **Option C — Technically Possible but Not Best.** Managed Service for Prometheus can collect application metrics once the workload exposes them. Enabling collection alone leaves the application without the request-level traces needed to isolate a slow dependency. 

**Exam Trap**

A trace header carries identifiers so spans can be linked. It does not record how long an operation takes. The instrumentation around the operation records that timing.

**Foundation Concept**

Metrics show patterns across requests, such as whether latency rises during peak traffic. Traces show where an individual request spent time. For a service with several external dependencies, outbound spans help identify which call contributed to the slowdown.

**Real-World Connection**

A slow checkout trace might show that application processing and the shipping and inventory calls completed quickly, while the payment API accounted for most of the elapsed time. The team can then investigate the payment integration.

**Memory Hook**

Metrics show when latency rises. Spans show where the time went.

**30-Second Exam Takeaway**

When a GKE application lacks telemetry and you need to isolate intermittent latency, instrument the application with OpenTelemetry. Trace incoming requests and outbound dependency calls, then compare their durations in Cloud Trace.

**Official References**

  * [Google Cloud — Add custom traces and metrics with OpenTelemetry ](https://docs.cloud.google.com/monitoring/custom-metrics/open-telemetry)— Describes generating application spans and metrics with instrumentation. 

  * [Google Cloud — Trace context ](https://docs.cloud.google.com/trace/docs/trace-context)— Explains how headers propagate identifiers and correlate spans. 

  * [**Google Cloud — Collect specific Prometheus metrics from Kubernetes**](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/collect-specific-prometheus-metrics) — Describes configuring managed collection for metrics exposed by GKE workloads.

---

## Question 54

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are designing a Firestore-backed chat application with multiple rooms. Each room’s message history grows over time, and users load the history one room at a time.

How should you structure the data in Firestore?

- [ ] A. Create a `rooms` collection with one document per room. Store the room’s message contents in a list inside that document.
- [ ] B. Create a `rooms` collection and place a separate collection for each room directly under it. Store one document per message in each room collection.
- [ ] C. Create top-level `rooms` and `messages` collections. Store one document per message and maintain a list of message references in each room document.
- [x] D. Create a `rooms` collection with one document per room. Add a `messages` subcollection under each room document and store one document per message.

### Explanation

**Correct Answer**

**D. Create a**`**rooms**`**collection with one document per room. Add a**`**messages**`**subcollection under each room document and store one document per message.**

**Exam Reasoning Explanation**

A room has a one-to-many relationship with its messages. A subcollection represents that relationship directly and lets the application query a room’s history without loading the full history into the room document. As messages are added, the room document stays the same size. 

**Key Exam Clues**

  * **“Multiple rooms”** points to a `rooms` collection with a document for each room.

  * **“Message history grows over time”** favors individual message documents over a growing list in the room document.

  * **“One room at a time”** makes the room’s `messages` subcollection the natural query scope.

**Why This Is Correct**

Firebase documents this chat-room model using a `messages` subcollection under each room document. <https://firebase.google.com/docs/firestore/data-model>

Each message has its own path, `rooms/{roomId}/messages/{messageId}`. The application can query the selected room’s messages directly, and adding a message leaves the parent document’s size unchanged. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** Embedding message contents makes the room document grow with every message. A long conversation can eventually exceed Firestore’s document size limit. 

  * **Option B — Incorrect.** Firestore collections contain documents. A subcollection must be attached to a document, so a room collection cannot sit directly inside `rooms`. 

  * **Option C — Technically Possible but Not Best.** A top-level collection can store individual messages, but the reference list would still grow inside each room document. Each new message would also require maintaining that list. 

**Exam Trap**

Storing references instead of message text makes each list entry smaller, but the list still grows with the conversation. A subcollection keeps that growing history in separate documents.

**Foundation Concept**

Firestore paths alternate between collections and documents. A room is a document in `rooms`, and each message is a document in that room’s `messages` subcollection. 

**Real-World Connection**

When a user opens a room, the app can load the latest messages from that room’s subcollection and fetch older pages as the user scrolls.

**Memory Hook**

One room document. One message document per message.

**30-Second Exam Takeaway**

When a Firestore parent has a growing set of child records queried together, put those records in a subcollection. For chat history, use `rooms/{roomId}/messages/{messageId}`.

**Official References**

  * [Firebase — Firestore data model ](https://firebase.google.com/docs/firestore/data-model)— Shows the room and message subcollection pattern. 

  * [**Firebase — Choose a data structure**](https://firebase.google.com/docs/firestore/manage-data/structure-data) — Explains when to use embedded data, subcollections, or top-level collections. 

  * [**Firebase — Firestore usage and limits**](https://firebase.google.com/docs/firestore/quotas) — Documents maximum document sizes.

---

## Question 55

*Domain 4: Integrating Applications with Google Cloud Services*

You are containerizing a web application for deployment on Google Cloud behind a global external Application Load Balancer. Users must sign in before reaching the application, and your team has no time to build a sign-in flow. You want to terminate client HTTPS at the load balancer and use managed services wherever possible, including for certificate renewal.

What should you do?

- [ ] A. Deploy the container on Google Kubernetes Engine (GKE) and configure an NGINX Ingress Controller to authenticate users through an external identity provider.
- [ ] B. Deploy the container on Compute Engine and configure Cloud Endpoints to validate authentication tokens on requests to the application.
- [x] C. Deploy the container on GKE, enable Identity-Aware Proxy (IAP) on the load balancer’s backend service, and attach a Google-managed certificate to its HTTPS frontend.
- [ ] D. Deploy the container on GKE and configure cert-manager to obtain and renew TLS certificates for the application’s hostname.

### Explanation

**Correct Answer**

C. Deploy the container on GKE, enable Identity-Aware Proxy (IAP) on the load balancer’s backend service, and attach a Google-managed certificate to its HTTPS frontend.

**Exam Reasoning Explanation**

Follow a browser request through the architecture. The browser first establishes HTTPS with the load balancer using the application’s certificate. IAP then checks the user’s identity and access before the request reaches the protected backend. Google handles certificate renewal, so the application team can deploy the container without building a sign-in flow or managing the frontend certificate. 

**Key Exam Clues**

  * “Users must sign in before reaching the application” calls for an identity check in front of the backend.

  * “terminate client HTTPS at the load balancer” identifies where the server certificate belongs.

  * “managed services wherever possible, including for certificate renewal” favors a Google-managed certificate over a certificate controller operated by the team.

**Why This Is Correct**

On GKE, a Gateway can use a `GCPBackendPolicy` to enable IAP for the application’s backend service and enforce access for authenticated users with the appropriate IAM role. [https://docs.cloud.google.com/kubernetes-engine/docs/how-to/configure-gateway-resources ](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/configure-gateway-resources)

The HTTPS frontend handles a different part of the request. Configure it with a global Google-managed certificate covering the application’s hostname and point the hostname to the load balancer. The frontend terminates client TLS, and Google obtains and renews the certificate.

**Why the Other Options Are Not the Best Fit**

  * **A. Technically Possible but Not Best.** NGINX can integrate with an identity provider for sign-in. The team would operate the ingress controller, and this configuration still needs a certificate and TLS configuration on the global load balancer. 

  * **B. Different Use Case.** Cloud Endpoints can validate a token that a client presents to an API. The client still needs a way to sign the user in and obtain that token. The proposed configuration also leaves frontend certificate management unaddressed

  * **D. Different Use Case.** cert-manager can obtain and renew certificates in Kubernetes. It addresses the certificate lifecycle, but the application still needs a component that authenticates browser users.

**Exam Trap**

A browser can establish a valid HTTPS connection before the user signs in. The server certificate lets the browser verify the application’s hostname. A separate identity check determines whether the user may enter.

**Foundation Concept**

TLS termination occurs at the endpoint that presents the server certificate and handles the encrypted client connection. IAP protects the configured backend service. To preserve that access boundary on GKE, route user traffic through the protected load balancer and restrict direct access to the backend. 

**Real-World Connection**

For an employee support portal, an administrator can grant IAP access to the support team’s Google group. A signed-in employee outside that group can reach the HTTPS endpoint, but IAP denies access before the request reaches the portal.

**Memory Hook**

The frontend certificate identifies the site to the browser. IAP checks who may enter.

**30-Second Exam Takeaway**

When a GKE web application needs browser sign-in and managed HTTPS without an application login flow, enable IAP on the backend service and attach a Google-managed certificate to the load balancer’s HTTPS frontend.

**Official References**

  * [**Configure Gateway resources using Policies**](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/configure-gateway-resources) — Documents how to enable IAP for a GKE backend service. 

  * [Secure a Gateway ](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/secure-gateway)— Shows how to terminate HTTPS on a global external Application Load Balancer using a Google-managed certificate. 

  * [Identity-Aware Proxy overview ](https://docs.cloud.google.com/iap/docs/concepts-overview)— Explains how IAP authenticates users, evaluates IAM access, and protects the backend.

---

## Question 56

*Domain 4: Integrating Applications with Google Cloud Services*

Your ecommerce platform runs as microservices on Google Cloud. When a customer places an order, a microservice invokes a Cloud Run function over HTTP. The function sends the confirmation email through a third-party email provider.

After a marketing campaign launches, some customers report missing confirmations. The calling services are receiving HTTP `500` responses from the function. You need to minimize the loss of email requests when a send attempt fails.

What should you do?

- [ ] A. Store each email request in Memorystore and then invoke the Cloud Run function over HTTP. Have the function retrieve the stored details and send the email.
- [ ] B. Keep invoking the Cloud Run function over HTTP. Retry each failed invocation at one-second intervals from the calling service.
- [x] C. Publish each email request to a Pub/Sub topic. Configure an authenticated push subscription to invoke the Cloud Run function.
- [ ] D. Increase the Cloud Run function’s request timeout to nine minutes. Keep sending each email request directly to the function over HTTP.

### Explanation

**Correct Answer**

C. Publish each email request to a Pub/Sub topic. Configure an authenticated push subscription to invoke the Cloud Run function.

**Exam Reasoning Explanation**

The order service can hand off the email request once Pub/Sub accepts the publish. If the function fails, Pub/Sub can redeliver the message within the subscription’s retention window. This allows email processing to recover independently of the original order request. 

**Key Exam Clues**

  * “invokes a Cloud Run function over HTTP” identifies the direct dependency between the caller and the function.

  * “receiving HTTP `500` responses” indicates that some invocations fail and need a way to be retried.

  * “minimize the loss of email requests” calls for retaining pending work through failures.

**Why This Is Correct**

Pub/Sub treats an HTTP `500` from a push endpoint as a negative acknowledgment and redelivers the message [https://docs.cloud.google.com/pubsub/docs/push. ](https://docs.cloud.google.com/pubsub/docs/push.)

Grant the push subscription’s service account permission to invoke the function. Return HTTP `204` after the email provider accepts the send request, and return an error on a retryable failure so Pub/Sub keeps the message eligible for redelivery. 

**Why the Other Options Are Not the Best Fit**

  * **A. Technically Possible but Not Best.** Memorystore can hold the email data. If the HTTP invocation fails, the application needs separate logic to find pending records and trigger another attempt. A Pub/Sub push subscription provides that redelivery behavior. 

  * **B. Technically Possible but Not Best.** Caller-side retries can recover from brief failures, but retrying every second can add load during an outage. This setup leaves pending work dependent on the caller staying available. 

  * **D. Different Use Case.** A longer timeout gives a running invocation more time. Cloud Run reports its own request timeout as HTTP `504`, and an invocation that returns `500` still needs a new attempt. 

**Exam Trap**

Storing an email payload preserves the data. Recovery also needs a mechanism that detects a failed attempt and schedules another one.

**Foundation Concept**

Pub/Sub push uses at-least-once delivery. If the provider accepts an email and the acknowledgment is lost, another invocation can attempt the same send. Use a stable confirmation ID as an idempotency key when the provider supports one. 

**Real-World Connection**

If the email provider becomes temporarily unavailable during a flash sale, checkout can continue publishing confirmations. Pub/Sub can redeliver outstanding requests after the provider recovers, provided those messages are still within the retention window.

**Memory Hook**

Publish the work first. Acknowledge it after the provider accepts the send.

**30-Second Exam Takeaway**

When a failed HTTP invocation can lose background work, publish the work to Pub/Sub and use a push subscription to invoke the function. Have the function acknowledge successful processing and handle duplicate deliveries safely.

**Official References**

  * [**Push subscriptions**](https://docs.cloud.google.com/pubsub/docs/push) — Explains which HTTP responses acknowledge messages and when Pub/Sub redelivers them. 

  * [Create triggers from Pub/Sub events ](https://docs.cloud.google.com/run/docs/triggering/pubsub-triggers)— Shows how to invoke a Cloud Run function with an authenticated Pub/Sub push subscription. 

  * [Configure message retention for a subscription ](https://docs.cloud.google.com/pubsub/docs/subscription-message-retention)— Explains how long unacknowledged messages remain available.

---

## Question 57

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your application uses Memorystore for Redis Cluster to cache frequently accessed data. During brief network interruptions, Redis clients can lose their connections. The application should stay running, recover automatically, and continue serving previously retrieved data where slightly stale reads are acceptable.

What should you do?

- [x] A. Reconnect using exponential backoff with jitter, and serve eligible reads from an application-managed local cache during brief outages.
- [ ] B. Configure the Redis client to retry the connection after a fixed delay of 60 seconds.
- [ ] C. Rely on Memorystore automatic failover to promote a replica in another zone.
- [ ] D. Terminate the application instance when it loses its Redis connection and let the restart reestablish the connection.

### Explanation

**Correct Answer**

**A. Reconnect using exponential backoff with jitter, and serve eligible reads from an application-managed local cache during brief outages.**

**Exam Reasoning Explanation**

The application needs to recover its Redis connection while continuing to answer eligible requests. Exponential backoff reduces retry frequency during a prolonged interruption, and jitter spreads retries across clients. A local copy lets the application continue serving reads that can tolerate stale data while Redis is unreachable. 

**Key Exam Clues**

  * **“Redis clients can lose their connections”** calls for recovery logic in the client.

  * **“The application should stay running”** favors reconnecting within the existing process.

  * **“Slightly stale reads are acceptable”** makes a bounded local-cache fallback viable.

**Why This Is Correct**

Google recommends reconnecting to Memorystore for Redis Cluster with exponential backoff and jitter so that clients do not overwhelm the cluster by retrying together. <https://docs.cloud.google.com/memorystore/docs/cluster/general-best-practices>

Use an application-managed cache with an explicit freshness limit for data that can be served during the outage. Redis’s server-assisted client cache can flush entries when a connection drops, so the outage fallback needs its own local copies. 

**Why the Other Options Are Not the Best Fit**

  * **Option B — Technically Possible but Not Best.** A fixed delay can keep the application disconnected after a short outage has cleared. It can also cause clients that disconnected together to retry together. Jitter spreads those attempts.

  * **Option C — Different Use Case.** Automatic failover restores shard availability by promoting a replica. Existing client connections can still reset, so the application needs reconnect logic. 

  * **Option D — Violates Requirement.** Restarting the application interrupts requests the process could still serve and leaves recovery dependent on the startup timing.

**Exam Trap**

Server failover restores Redis availability. Client reconnect logic restores the application’s connection. The question targets the second problem, even when Redis is already configured for high availability.

**Foundation Concept**

Backoff increases the delay between repeated failures. Jitter adds randomness so that clients retry at different times. A local cache can serve entries the application already holds, subject to its freshness policy.

**Real-World Connection**

A storefront can serve recently cached product descriptions during a brief Redis interruption while the Redis client reconnects in the background. Requests that require current data use the application’s normal unavailable response until the connection recovers.

**Memory Hook**

Spread out retries and serve local data only while it is fresh enough.

**30-Second Exam Takeaway**

Recover Redis Cluster connections with exponential backoff and jitter. For reads that can tolerate briefly stale data, keep a bounded application-managed cache available during reconnection.

**Official References**

  * [Google Cloud — Best practices for Memorystore for Redis Cluster ](https://docs.cloud.google.com/memorystore/docs/cluster/general-best-practices)— Recommends exponential backoff with jitter for client reconnects. 

  * [Google Cloud — High availability and replicas ](https://docs.cloud.google.com/memorystore/docs/cluster/ha-and-replicas)— Describes automatic failover and its effect on client connections. 

  * [Redis — Client-side caching introduction ](https://redis.io/docs/latest/develop/clients/client-side-caching/)— Explains how Redis server-assisted caches handle disconnections.

---

## Question 58

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are building a web application that stores private images and videos in a Cloud Storage bucket. Visitors are anonymous and have no Google Accounts. Your application must apply its own access rules to each media request. Once approved, the visitor’s browser should retrieve the requested object directly from Cloud Storage.

How should you configure access?

- [ ] A. Grant Storage Object Viewer (`roles/storage.objectViewer`) on the bucket to `allUsers`. Show object links only to visitors who pass the application’s access checks.
- [x] B. Keep the bucket private. After the application approves a request, return a short-lived signed `GET` URL for the requested object.
- [ ] C. Protect the web application with Identity-Aware Proxy (IAP). After IAP authenticates a visitor, give the visitor a direct link to the private object.
- [ ] D. Collect approved visitors’ IP addresses. Use those addresses to build an allowlist in a Google Cloud Armor edge security policy attached to the backend bucket.

### Explanation

**Correct Answer**

B. Keep the bucket private. After the application approves a request, return a short-lived signed `GET` URL for the requested object.

**Exam Reasoning Explanation**

The application decides which object the visitor may read. A signed URL turns that decision into a time-limited Cloud Storage request that the browser can make without Google credentials. The bucket stays private. 

**Key Exam Clues**

  * “private images and videos” means public bucket access would violate the requirement.

  * “anonymous and have no Google Accounts” calls for access without the visitor’s own Google credentials.

  * “apply its own access rules to each media request” places the authorization check in the application before it issues the URL.

**Why This Is Correct**

A Cloud Storage signed URL allows whoever holds it to perform the signed operation on a specific resource for a limited time. [https://docs.cloud.google.com/storage/docs/access-control/signed-urls ](https://docs.cloud.google.com/storage/docs/access-control/signed-urls)

After approving the request, the backend signs a `GET` for the specific object using a service account with `storage.objects.get` permission. The browser uses the resulting URL to fetch the media from a Cloud Storage XML API endpoint. 

**Why the Other Options Are Not the Best Fit**

  * **A. Violates Requirement.** Granting Storage Object Viewer to `allUsers` makes the objects publicly readable. Anyone who knows an object’s URL can retrieve it without going through the application. 

  * **C. Different Use Case.** IAP can protect the application, including for users with supported external identities. Direct reads from a private Cloud Storage bucket still require separate authorization. 

  * **D. Different Use Case.** Cloud Armor can filter traffic to a backend bucket by source IP. Visitors who share a public IP address receive the same decision from that rule, even when the application authorizes them to view different objects. 

**Exam Trap**

Hiding a public object URL only limits where visitors discover it. Cloud Storage permissions determine whether someone can fetch the object directly.

**Foundation Concept**

A signed URL is a bearer credential. Anyone who obtains it can use it while it is valid, so scope it to the required object and operation and use a short expiration. 

**Real-World Connection**

A guest checkout application can validate a purchase token and issue a signed URL for the purchased video. The browser streams the video directly from Cloud Storage, and the application can verify the purchase again before issuing a fresh link.

**Memory Hook**

Approve the request, then sign the object read.

**30-Second Exam Takeaway**

When an application controls access to private Cloud Storage objects and visitors lack Google credentials, issue a short-lived signed `GET` URL for each approved object.

**Official References**

  * [Signed URLs ](https://docs.cloud.google.com/storage/docs/access-control/signed-urls)— Explains resource scope, supported operations, expiration, and access by anyone holding the URL. 

  * [**V4 signing process with Cloud Storage tools**](https://docs.cloud.google.com/storage/docs/access-control/signing-urls-with-helpers) — Documents the permissions and tools for creating signed object download URLs. 

  * [Make data public ](https://docs.cloud.google.com/storage/docs/access-control/making-data-public)— Documents how granting Storage Object Viewer to `allUsers` exposes objects publicly.

---

## Question 59

*Domain 2: Building and Testing Applications*

Your application uses Spanner as its primary datastore. Some feature changes have increased database latency. You want Cloud Build to run an automated performance test for each commit so the team can catch regressions before release.

Builds can overlap. Each test must start with the same data and produce results that are independent of other test runs. You want to keep setup and cleanup overhead low.

What should you do?

- [ ] A. Create a Google Cloud project with a unique ID for each build. Provision a Spanner instance, load the test data, and delete the project after the test.
- [x] B. Create a dedicated Spanner instance in an existing test project for each build. Load the test data and delete the instance after the test.
- [ ] C. Use the same Spanner instance and database for every build. Restore the original test data after each run.
- [ ] D. Start a separate Spanner emulator for each build. Load the test data and shut down the emulator after the test.

### Explanation

**Correct Answer**

B. Create a dedicated Spanner instance in an existing test project for each build. Load the test data and delete the instance after the test.

**Exam Reasoning Explanation**

Overlapping runs need independent test data and compute capacity. An instance per build provides both. Using one existing test project avoids repeating project setup for every commit. 

**Key Exam Clues**

  * “automated performance test for each commit” calls for repeatable measurements against the managed database.

  * “Builds can overlap” means one run’s traffic or data reset could affect another run.

  * “keep setup and cleanup overhead low” favors provisioning only the resources that need to be isolated.

**Why This Is Correct**

Cloud Build can provision and delete Spanner instances programmatically using the Google Cloud CLI or client libraries. [https://docs.cloud.google.com/spanner/docs/create-manage-instances ](https://docs.cloud.google.com/spanner/docs/create-manage-instances)

Derive a unique instance ID from $BUILD_ID, provision the same instance configuration and compute capacity for each run, and seed the database before measuring. Give the build service account the required permissions and arrange for cleanup after both passing and failing tests. 

**Why the Other Options Are Not the Best Fit**

  * **A. Technically Possible but Not Best.** A project per build provides isolation, but adds project provisioning and quota overhead. Soft-deleted projects continue to count toward the project quota until fully deleted. 

  * **C. Violates Requirement.** Restoring the data after a run only resets it after that run finishes. During overlap, tests can compete for compute, change each other’s data, or interrupt each other with a restore. 

  * **D. Different Use Case.** The emulator is suitable for functional tests of database interactions. Its performance and scalability differ from managed Spanner, so its timings are unsuitable as a production performance baseline. 

**Exam Trap**

Separate databases inside one Spanner instance can isolate test data. Their workloads can still compete for the instance’s compute capacity and skew latency measurements. 

**Foundation Concept**

A Spanner instance defines the geographic configuration and compute capacity available to its databases. For comparable benchmarks, keep those settings, the starting dataset, and the test workload consistent across builds. 

**Real-World Connection**

Two overlapping builds can each benchmark a catalog query against the same seeded dataset. If one build’s p95 latency exceeds the baseline, the team can investigate that commit without attributing the slowdown to traffic from the other build.

**Memory Hook**

For concurrent Spanner benchmarks, give each build its own instance.

**30-Second Exam Takeaway**

When Cloud Build runs Spanner performance tests concurrently, provision one managed instance per build in an existing test project. Seed it consistently, run the benchmark, and remove the instance afterward.

**Official References**

  * [Create and manage instances ](https://docs.cloud.google.com/spanner/docs/create-manage-instances)— Documents how to provision and delete Spanner instances. 

  * [Implement multi-tenancy in Spanner ](https://docs.cloud.google.com/spanner/docs/implement-multi-tenancy)— Explains compute contention among databases on a shared instance. 

  * [Emulate Spanner locally ](https://docs.cloud.google.com/spanner/docs/emulator)— Documents performance and scalability differences between the emulator and managed Spanner.

---

## Question 60

*Domain 2: Building and Testing Applications*

You are deploying an internet-facing microservices application on Google Kubernetes Engine (GKE). You want to use A/B testing to compare new features with the current release. Your rollout must meet two requirements.

  1. Keep the application available while deploying new container images.

  2. Verify the new release with a controlled share of production traffic while the current release continues serving the rest.

What should you do?

- [x] A.
    Configure Cloud Service Mesh and a mesh ingress gateway on GKE.
    Run the current and new versions in separate Deployments, with distinct version labels and a Service for each version.
    Configure weighted routing to send a small share of production requests to the new version and the remaining requests to the current version.
- [ ] B.
    Create a second GKE namespace for the new release.
    Define a Deployment in that namespace with the required replica count.
    Deploy the new container images in the second namespace.
    Switch production Ingress routing to the new release.
- [ ] C.
    Configure the CI/CD pipeline to update the container image version in the existing Deployment manifest.
    Apply the manifest using the `Recreate` strategy to replace the existing Pods.
    Compare the new release with the previous release and roll back if you find a regression.
- [ ] D.
    Use a `RollingUpdate` to replace the existing Pods gradually with Pods running the new images.
    Evaluate requests served by the updated Pods during the rollout and roll back if you find a regression.

### Explanation

**Correct Answer**

A.

  1. Configure Cloud Service Mesh and a mesh ingress gateway on GKE.

  2. Run the current and new versions in separate Deployments, with distinct version labels and a Service for each version.

  3. Configure weighted routing to send a small share of production requests to the new version and the remaining requests to the current version.

**Exam Reasoning Explanation**

Keep both releases running during verification. The current release continues serving users while the new Pods start. Once the new release is ready, weighted routing gives it a controlled share of real requests so you can compare the two versions under production conditions. 

**Key Exam Clues**

  * “Keep the application available” means the current release must continue serving while the new Pods become ready.

  * “a controlled share of production traffic” calls for an explicit routing policy.

  * “the current release continues serving the rest” requires both versions to serve traffic during verification.

**Why This Is Correct**

A Cloud Service Mesh ingress gateway supports weight-based traffic splitting for incoming requests. [https://docs.cloud.google.com/service-mesh/docs/service-routing/ingress-traffic ](https://docs.cloud.google.com/service-mesh/docs/service-routing/ingress-traffic)

Give each version its own Service with a selector that matches its Pods. Wait for the new Pods to pass readiness checks before assigning their Service a nonzero weight. If verification uncovers a regression, shift traffic back to the current release while it is still running. 

**Why the Other Options Are Not the Best Fit**

  * **B. Violates Requirement.** The second namespace lets you stage the release in parallel. The described Ingress switch moves production traffic to the new release in one cutover, skipping verification with a limited share of live traffic.

  * **C. Violates Requirement.** `Recreate` terminates the existing Pods before starting their replacements. That interrupts service and leaves the previous release unavailable for a concurrent comparison. 

  * **D. Technically Possible but Not Best.** A rolling update can preserve availability. It controls how Pods are replaced, so the two versions coexist temporarily and the traffic share can change as the rollout progresses. The described setup leaves that share uncontrolled. 

**Exam Trap**

A rollout setting such as `maxSurge` controls the number of Pods Kubernetes can create during an update. It cannot assign a fixed percentage of requests to the new release. 

**Foundation Concept**

Routing weights allocate requests. If an A/B experiment requires returning users to consistently see the same version, assign each user to a cohort and route on a stable identifier, such as a trusted cohort header. 

**Real-World Connection**

A checkout team can route 5% of production requests to a new release and compare its error rate and latency with the current version. If errors rise, the team can shift the 5% back before exposing more shoppers.

**Memory Hook**

Keep both versions ready and set the traffic split at the gateway.

**30-Second Exam Takeaway**

When a GKE release needs continuous availability and controlled exposure to live traffic, run both versions in parallel behind separate Services and use weighted routing during verification.

**Official References**

  * [Ingress traffic for your mesh ](https://docs.cloud.google.com/service-mesh/docs/service-routing/ingress-traffic)— Documents weight-based routing at a Cloud Service Mesh ingress gateway. 

  * [Scaling best practices for Cloud Service Mesh on GKE ](https://docs.cloud.google.com/service-mesh/docs/operate-and-maintain/scalability-best-practices)— Describes splitting traffic between distinct Kubernetes Services. 

  * [Update a Deployment Without Downtime ](https://kubernetes.io/docs/tasks/run-application/update-deployment-rolling/)— Explains the `RollingUpdate` and `Recreate` strategies.

---

## Question 61

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your team is building the backend for an interactive voice response (IVR) system that supports a payroll application. Each phone call has a unique IVR session. For each session, the IVR opens a dedicated gRPC connection to the backend and keeps a stream open for the duration of the call. If the connection drops, the IVR reconnects, adding a small delay.

Calls last between 1 and 30 minutes and occur mainly during business hours. Volume spikes around paydays and when major payroll changes occur. You want to minimize cost, deployment effort, and ongoing operations.

Where should you deploy the backend?

- [ ] A. Cloud Run functions
- [ ] B. Google Kubernetes Engine (GKE) in Standard mode
- [ ] C. Compute Engine
- [x] D. A Cloud Run service

### Explanation

**Correct Answer**

D. A Cloud Run service

**Exam Reasoning Explanation**

The backend needs to host a gRPC server, keep streams open for calls lasting up to 30 minutes, and scale as call volume changes. Cloud Run supports streaming gRPC and can scale out during spikes. With zero minimum instances, it can scale to zero once calls end.

**Key Exam Clues**

  * “keeps a stream open for the duration of the call” requires a runtime that supports native gRPC streaming.

  * “between 1 and 30 minutes” means the default request timeout needs adjustment.

  * “mainly during business hours” and “volume spikes around paydays” favor automatic scaling with little idle capacity.

  * “the IVR reconnects” shows that the client can tolerate occasional connection interruptions.

**Why This Is Correct**

Cloud Run services support streaming gRPC over HTTP/2. <https://docs.cloud.google.com/run/docs/triggering/grpc>

Deploy the gRPC server as a Cloud Run service and enable end-to-end HTTP/2. Set the request timeout above the longest expected call. Cloud Run defaults to five minutes and supports up to 60 minutes per request, so a 35-minute timeout covers the observed calls.

**Why the Other Options Are Not the Best Fit**

  * **A. Different Use Case.** Cloud Run functions use HTTP or CloudEvents handlers through the Functions Framework. This workload needs a native gRPC streaming server, which fits the Cloud Run service deployment model.

  * **B. Technically Possible but Not Best.** A GKE Standard cluster can host the server and autoscale. It also adds Kubernetes workload configuration, node pool management, and cluster operations.

  * **C. Technically Possible but Not Best.** Compute Engine can host the server and scale it with a managed instance group. The team would still manage VM images, operating system updates, and instance configuration.

**Exam Trap**

Cloud Run’s five-minute request timeout is the default. Configure the timeout during deployment so a routine 30-minute session can finish.

**Foundation Concept**

Each open gRPC stream counts as one concurrent request on a Cloud Run instance. Call duration therefore affects capacity. A spike in new calls can increase concurrent streams for several minutes even after the arrival rate comes back down.

**Real-World Connection**

If a payroll inquiry disconnects midway through a call, the IVR can reconnect using the same session ID. Keeping any required session state accessible across instances lets the conversation resume even if the new stream reaches a different instance.

**Memory Hook**

An open stream counts as an active request. Size the timeout for the longest call.

**30-Second Exam Takeaway**

For a bursty gRPC backend with calls lasting up to 30 minutes, deploy a Cloud Run service with HTTP/2 and a request timeout above the maximum expected call duration.

**Official References**

  * [Using gRPC ](https://docs.cloud.google.com/run/docs/triggering/grpc)— Covers streaming, HTTP/2 configuration, and how open streams count toward concurrency. 

  * [Configure request timeout for services ](https://docs.cloud.google.com/run/docs/configuring/request-timeout)— Documents the five-minute default, the 60-minute maximum, and reconnection guidance for long requests. 

  * [**What is Cloud Run**](https://docs.cloud.google.com/run/docs/overview/what-is-cloud-run) — Explains the service deployment model, automatic scaling, and scale-to-zero behavior.

---

## Question 62

*Domain 4: Integrating Applications with Google Cloud Services*

You are developing an online gaming platform that runs as microservices on Google Kubernetes Engine (GKE). Players report on social media that some parts of the game take a long time to load. You need to investigate individual slow HTTP requests and identify which operations across services contribute most to each request’s latency.

What should you do?

- [ ] A. Use `kubectl` to configure workload metrics collection for all Pods. Send the metrics to Cloud Monitoring and build a custom dashboard to investigate performance bottlenecks.
- [x] B. Instrument the microservices with OpenTelemetry, export their traces to Cloud Trace, and use Trace Explorer to inspect slow requests.
- [ ] C. Write HTTP methods, paths, and request durations to standard output. Route the container logs to a Cloud Logging bucket and filter the entries by method and path.
- [ ] D. Install `tcpdump` on the GKE nodes and capture network traffic over an extended period. Inspect the capture files in Wireshark to investigate the delays.

### Explanation

**Correct Answer**

B. Instrument the microservices with OpenTelemetry, export their traces to Cloud Trace, and use Trace Explorer to inspect slow requests.

**Exam Reasoning Explanation**

The requirement is to explain the latency of a specific request as it crosses service boundaries. Distributed tracing links the timed operations for that request so you can see where it spent time.

**Key Exam Clues**

  * “runs as microservices” means a single request can cross several service boundaries.

  * “individual slow HTTP requests” calls for examining specific requests.

  * “which operations across services contribute most” calls for timing and correlation at the operation level.

**Why This Is Correct**

Trace Explorer lets you sort spans by duration and inspect each span in the context of its trace <https://docs.cloud.google.com/trace/docs/finding-traces>

Instrument incoming HTTP handlers and outbound service calls with OpenTelemetry, propagate trace context across service boundaries, and configure an authenticated exporter. Cloud Trace can then display the spans that were recorded and exported for a sampled request. 

**Why the Other Options Are Not the Best Fit**

  * **A. Technically Possible but Not Best.** A Cloud Monitoring dashboard can show latency percentiles and workload trends. Those aggregate measurements omit the sequence of operations within an individual request. 

  * **C. Technically Possible but Not Best.** Method, path, and duration let you find slow log entries. The listed fields lack the shared trace and span identifiers needed to link operations across services. 

  * **D. Different Use Case.** Wireshark can analyze packet timing and retransmissions. Packet captures alone leave internal service operations, such as time spent in a request handler, unmeasured. 

**Exam Trap**

A high latency percentile can identify an affected endpoint. The clue is that you must explain where time went within one request.

**Foundation Concept**

A trace groups related operations under one trace ID. Each span records the timing of one operation. Parent-child relationships show which operations ran inside others, so adding all span durations can double-count time.

**Real-World Connection**

A slow lobby-load trace might show that the lobby service spent most of the request waiting for matchmaking. The matchmaking span gives the team a specific service to investigate.

**Memory Hook**

For one slow request across several services, follow its spans.

**30-Second Exam Takeaway**

When a question asks where an individual request spends time across microservices, use distributed tracing. Instrument with OpenTelemetry and inspect span durations in Cloud Trace.

**Official References**

  * [Find and explore traces ](https://docs.cloud.google.com/trace/docs/finding-traces)— Shows how to sort spans by duration and inspect them in the context of a trace. 

  * [**Instrument for Cloud Trace**](https://docs.cloud.google.com/trace/docs/setup) — Describes OpenTelemetry instrumentation, trace export, and sampling. 

  * [**Observability for application developers**](https://docs.cloud.google.com/stackdriver/docs/opentelemetry/application-developers) — Explains what metrics, logs, and distributed traces reveal about application behavior.

---

## Question 63

*Domain 3: Configuring Cloud-Native Applications for Deployment*

An uploader regularly replaces `daily-report.csv` in a Cloud Storage bucket that contains other files. Your application must receive write events for that exact object and process the file only after a successful write. Cloud Storage Data Access audit logging for data writes is already enabled.

Your team wants to manage the trigger separately from the application and use other supported event types as requirements change.

What should you do?

- [ ] A. Deploy the application as a Cloud Function for Firebase. Use an object finalization trigger on the bucket to invoke the function.
- [ ] B. Deploy the application as a Cloud Run function. Configure a direct Cloud Storage trigger for object finalization in the bucket.
- [x] C. Create an Eventarc Standard trigger that matches Cloud Storage write audit events for the exact object resource name. Route those events to a Cloud Run service.
- [ ] D. Send Cloud Storage object finalization notifications to Pub/Sub. Use a Pub/Sub trigger to run the application as a Cloud Build job.

### Explanation

**Correct Answer**

C. Create an Eventarc Standard trigger that matches Cloud Storage write audit events for the exact object resource name. Route those events to a Cloud Run service.

**Exam Reasoning Explanation**

The bucket contains several objects, so the trigger needs to match the exact file before delivering an event. An Eventarc audit-log trigger can match both the write method and the full resource name. The team manages that routing configuration separately from the Cloud Run service.

**Key Exam Clues**

  * “that exact object” requires a filter that distinguishes `daily-report.csv` from the other files in the bucket.

  * “Data Access audit logging for data writes is already enabled” supplies the audit events that Eventarc can route.

  * “manage the trigger separately from the application” favors configuring the match in Eventarc.

**Why This Is Correct**

Eventarc Standard can route audit-log events to Cloud Run using an exact match on the audited resource name. <https://docs.cloud.google.com/eventarc/standard/docs/run/route-trigger-cloud-audit-logs>

Configure the trigger for `google.cloud.audit.log.v1.written`, with `serviceName` set to `storage.googleapis.com` and `methodName` set to `storage.objects.create`. Use the full `resourceName` from a sample write audit entry for `daily-report.csv`. The Cloud Run handler checks the operation status before processing the file.

**Why the Other Options Are Not the Best Fit**

  * **A. Violates Requirement.** The Firebase finalization trigger is scoped to the bucket. The function would also receive finalization events for other objects and would have to filter them after invocation.

  * **B. Violates Requirement.** The direct Cloud Storage trigger in this option matches a bucket and event type. A write to another object in the same bucket can therefore invoke the function.

  * **D. Technically Possible but Not Best.** Cloud Build can filter a Pub/Sub trigger by object ID when configured to do so. The proposed setup lacks that filter and adds a build pipeline to run the application.

**Exam Trap**

Object finalization identifies an event type. It occurs when Cloud Storage creates a new object or a new generation of an existing object. An exact `resourceName` match identifies which file the event concerns.

**Foundation Concept**

A direct Cloud Storage trigger can select a bucket and an event type. An Eventarc audit-log trigger can also select the full name of the audited resource. When the source filters change, create a replacement trigger.

**Real-World Connection**

A reporting team can route writes to `daily-report.csv` to its import service even when the bucket also holds archived reports and supporting files. If the upstream team changes the filename, the reporting team can point a replacement trigger at the new object.

**Memory Hook**

Match the method for the operation and the resource name for the file.

**30-Second Exam Takeaway**

When Eventarc must route Cloud Storage writes for one exact object, use a Data Access audit-log trigger filtered by write method and full resource name. Check the operation status before processing the file.

**Official References**

  * [**Route audit log events to Cloud Run**](https://docs.cloud.google.com/eventarc/standard/docs/run/route-trigger-cloud-audit-logs) — Covers exact resource matching, audit-log filters, and trigger replacement. 

  * [**Route Cloud Storage events to Cloud Run**](https://docs.cloud.google.com/eventarc/standard/docs/run/route-trigger-cloud-storage) — Documents bucket-level filters and object finalization semantics for direct events. 

  * [Automate builds in response to Pub/Sub events ](https://docs.cloud.google.com/build/docs/automate-builds-pubsub-events)— Shows how Cloud Build can filter Cloud Storage notifications by object ID.

---

## Question 64

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are building a Java web application whose backend calls the Cloud Storage API on behalf of its users. Users sign in with their Google Accounts and authorize the application to access Cloud Storage using their individual identities.

Which workflow should you implement?

- [ ] A.
    Redirect the user to Google’s OAuth 2.0 authorization page and request the required Cloud Storage permissions.
    Receive an authorization code after the user signs in and grants consent.
    Store the authorization code in a browser cookie.
    Have the browser present the cookie as the credential for Cloud Storage API requests.
- [ ] B.
    Prompt the user for their Google username and password in your application.
    Send those credentials over HTTPS to Google’s authorization server to request an access token.
    Receive an access token after Google validates the credentials.
    Use the access token to call the Cloud Storage API.
- [x] C.
    Redirect the browser to Google’s OAuth 2.0 authorization endpoint and request the required Cloud Storage scope.
    After Google handles sign-in and the user grants access, receive the authorization code at the application’s registered redirect URI.
    Exchange the authorization code for an access token from the Java backend.
    Use the access token to call the Cloud Storage API on the user’s behalf.
- [ ] D.
    Prompt the user for their Google username and password in your application.
    Store the username and an SHA hash of the password in the application database.
    Send the username and hash in the `Authorization` header of HTTPS requests to Cloud Storage.

### Explanation

**Correct Answer**

C.

  1. Redirect the browser to Google’s OAuth 2.0 authorization endpoint and request the required Cloud Storage scope.

  2. After Google handles sign-in and the user grants access, receive the authorization code at the application’s registered redirect URI.

  3. Exchange the authorization code for an access token from the Java backend.

  4. Use the access token to call the Cloud Storage API on the user’s behalf.

**Exam Reasoning Explanation**

The Java backend needs delegated access under each user’s identity. Google handles sign-in and consent, then returns an authorization code. The backend exchanges that code for the credential Cloud Storage accepts for API calls.

**Key Exam Clues**

  * “on behalf of its users” calls for delegated access under the user’s identity.

  * “their Google Accounts” points to Google-hosted sign-in.

  * “whose backend calls the Cloud Storage API” places the code exchange and API calls on the Java server.

**Why This Is Correct**

Google’s OAuth 2.0 web server flow lets a backend exchange an authorization code for an access token and use that token to call Google APIs on a user’s behalf. <https://developers.google.com/identity/protocols/oauth2/web-server>

Register an OAuth client and its redirect URI. Validate the returned `state` value against the one associated with the user’s session, then submit the code to Google’s token endpoint from the server. Send the resulting token in the `Authorization: Bearer <access_token>` header when calling Cloud Storage.

**Why the Other Options Are Not the Best Fit**

  * **A. Incorrect.** The redirect returns an authorization code for the backend to exchange at the token endpoint. Cloud Storage expects the resulting access token for this workflow. Storing the code in a cookie skips the exchange.

  * **B. Incorrect.** Google’s web server flow has the user sign in on Google’s authorization page. Forwarding the user’s password from the application attempts a password grant, which current OAuth security guidance prohibits.

  * **D. Incorrect.** A stored SHA password hash is a local password verifier. Cloud Storage requires a valid OAuth access token for the delegated request described here.

**Exam Trap**

Receiving a code at the callback means the browser portion of the flow is complete. The backend still needs to exchange that code before making the API call.

**Foundation Concept**

The OAuth scope limits what the application can request on the user’s behalf. The user’s Cloud Storage permissions determine which buckets and objects they can access. A request must satisfy both.

**Real-World Connection**

A reports portal can request read-only Cloud Storage access. After a user grants consent, the Java backend can download reports from buckets that user already has permission to read.

**Memory Hook**

Google returns the code. The backend trades it for the token. Cloud Storage receives the token.

**30-Second Exam Takeaway**

For a server-side application calling Cloud Storage on behalf of a Google user, use the OAuth 2.0 authorization code flow. Exchange the code on the backend and send the access token as a bearer credential.

**Official References**

  * [**Using OAuth 2.0 for Web Server Applications**](https://developers.google.com/identity/protocols/oauth2/web-server) — Documents consent, the redirect callback, code exchange, and bearer-token API calls.

  * [**Accessing data on a user’s behalf**](https://docs.cloud.google.com/storage/docs/user-accounts) — Explains delegated Cloud Storage access and how the user’s permissions limit the token. 

  * [**RFC 9700 — Best Current Practice for OAuth 2.0 Security**](https://www.rfc-editor.org/rfc/rfc9700.html) — Documents why applications must avoid the resource owner password credentials grant.

---

## Question 65

*Domain 4: Integrating Applications with Google Cloud Services*

Your application runs on Google Kubernetes Engine (GKE) and writes logs to standard output using its existing logging library. GKE workload logging is enabled. You need the logs in Cloud Logging, with request metadata such as request IDs available as fields you can filter in Logs Explorer.

What should you do with the least configuration effort?

- [ ] A. Deploy a separate Fluent Bit agent on each GKE node. Configure it to collect logs under `/var/log` and forward them to Cloud Logging.
- [ ] B. Replace the existing logger with the Cloud Logging client library. Send structured log entries with request metadata directly to Cloud Logging.
- [ ] C. Configure the existing logger to write CSV records to standard output. Add a column for each request attribute.
- [x] D. Configure the existing logger to write one JSON object per line to standard output. Include request metadata as fields in each object.

### Explanation

**Correct Answer**

D. Configure the existing logger to write one JSON object per line to standard output. Include request metadata as fields in each object.

**Exam Reasoning Explanation**

GKE already collects the application’s standard output. Switching the log format to single-line JSON lets the built-in agent preserve the request metadata as structured fields in Cloud Logging.

**Key Exam Clues**

  * “writes logs to standard output” means the application already uses an input that the GKE logging agent collects.

  * “GKE workload logging is enabled” means the collection and delivery path is in place.

  * “fields you can filter in Logs Explorer” calls for structured logging.

**Why This Is Correct**

GKE’s built-in logging agent reads single-line JSON from container standard output and sends it to Cloud Logging as structured log entries. 

<https://docs.cloud.google.com/kubernetes-engine/docs/concepts/about-logs>

Add request fields such as `requestId` to the JSON. Custom fields are available under `jsonPayload`, while recognized top-level fields such as `httpRequest` map to the corresponding `LogEntry` fields.

**Why the Other Options Are Not the Best Fit**

  * **A. Technically Possible but Not Best.** A separate agent adds deployment and maintenance work. If both agents collect the same workload logs, Cloud Logging receives duplicate entries. The application still needs to emit the request metadata.

  * **B. Technically Possible but Not Best.** The Cloud Logging client library can send structured entries directly. That adds an application-side integration when the existing GKE agent already handles delivery.

  * **C. Violates Requirement.** The built-in agent ingests CSV lines as text. You can search the line, but querying individual columns as structured fields requires a separate parsing step.

**Exam Trap**

GKE’s agent adds infrastructure metadata such as the cluster and Pod. The application supplies request-specific values such as a request ID.

**Foundation Concept**

Cloud Logging stores unstructured messages in `textPayload` and custom structured fields in `jsonPayload`. Structured fields let you filter by a specific value without matching text across the whole message.

**Real-World Connection**

If several services log the same request ID, an operator can filter on `jsonPayload.requestId="req-123"` to find the entries for that request across Pods.

**Memory Hook**

One JSON object per log line gives Logs Explorer fields to query.

**30-Second Exam Takeaway**

When GKE workload logging is enabled and the application already writes to standard output, emit single-line JSON with request metadata. GKE handles collection, and Cloud Logging makes the fields queryable.

**Official References**

  * [About GKE logs ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/about-logs)— Documents built-in workload log collection, structured JSON ingestion, and duplicate collection with overlapping agents. 

  * [Structured logging ](https://docs.cloud.google.com/logging/docs/structured-logging)— Explains `jsonPayload`, `textPayload`, direct client-library logging, and special fields such as 

  * [Logging query language ](https://docs.cloud.google.com/logging/docs/view/logging-query-language)— Shows how to filter structured log fields in Logs Explorer.

---

## Question 66

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You work at a financial institution and use Cloud Shell scripts to write and read sensitive user data as complete files. The scripts currently save those files to the session’s ephemeral disk. A new company policy prohibits storing sensitive data on ephemeral disks.

The files must remain available to authorized team members even if you stop using Cloud Shell. You need to preserve the existing file format and minimize changes to the scripts and infrastructure.

Where should you store the user data?

- [ ] A. Attach a Persistent Disk volume to a Compute Engine VM and store the files on that volume.
- [ ] B. Store the files in your Cloud Shell home directory and start a Cloud Shell session at least once every 120 days.
- [ ] C. Load the user records into BigQuery tables and retrieve them with queries.
- [x] D. Store the files as objects in a private Cloud Storage bucket in a company project.

### Explanation

**Correct Answer**

D. Store the files as objects in a private Cloud Storage bucket in a company project.

**Exam Reasoning Explanation**

The team needs durable storage for complete files that remains available independently of a developer’s Cloud Shell account. A project-owned Cloud Storage bucket meets that requirement. The scripts can continue working with the same file contents by changing how they write and read them.

**Key Exam Clues**

  * “write and read sensitive user data as complete files” points to object storage.

  * “available to authorized team members even if you stop using Cloud Shell” requires storage independent of your personal home directory.

  * “minimize changes to the scripts and infrastructure” favors managed storage that the scripts can access with the Google Cloud CLI.

**Why This Is Correct**

Cloud Storage is a managed service that stores files as durable objects in project-owned buckets and lets you grant access to specified principals. <https://docs.cloud.google.com/storage/docs/introduction>

Use bucket IAM to authorize the team. From Cloud Shell, the scripts can pipe generated data into `gcloud storage cp` and stream objects back to the consuming process, keeping sensitive file contents off the ephemeral disk.

**Why the Other Options Are Not the Best Fit**

  * **A. Technically Possible but Not Best.** Persistent Disk provides durable block storage. This option adds a VM and requires the team to manage how the disk is mounted and accessed.

  * **B. Violates Requirement.** Cloud Shell’s home directory persists between sessions, but it belongs to one user. Cloud Shell automatically deletes it after 120 days without access.

  * **C. Different Use Case.** BigQuery stores data in tables for analytics. Loading the records into tables would change the current file-based workflow and require a schema and query logic.

**Exam Trap**

Cloud Shell has two storage lifecycles. The session disk is ephemeral, and the home directory persists between sessions. The home directory still has a 120-day inactivity limit and is private to its user.

**Foundation Concept**

Object storage lets applications read and write whole files by object name. A project-owned bucket makes access an IAM decision and gives authorized team members a shared place to retrieve those files.

**Real-World Connection**

A script that generates a daily customer export can stream it directly to a restricted bucket. An authorized teammate can retrieve it later from their own Cloud Shell session.

**Memory Hook**

For durable shared files, choose a project bucket with IAM.

**30-Second Exam Takeaway**

When Cloud Shell scripts handle complete files that must outlive a developer’s session, store them in a private Cloud Storage bucket. Stream reads and writes when policy prohibits saving local copies to an ephemeral disk.

**Official References**

  * [**Cloud Storage overview**](https://docs.cloud.google.com/storage/docs/introduction) — Describes durable, project-owned buckets, object storage, and access grants. 

  * [**Streaming uploads**](https://docs.cloud.google.com/storage/docs/streaming-uploads) — Shows how to send generated data directly to a bucket without saving it to a local file first. 

  * [How Cloud Shell works ](https://docs.cloud.google.com/shell/docs/how-cloud-shell-works)— Documents per-user home storage and its 120-day inactivity limit.

**⚠️ Note:** The classic version of this scenario, where the application needs ordinary filesystem access and nothing is said about sharing with the team, keys a Persistent Disk on a Compute Engine VM; see (Exam 4 · Q29). Here the deciding cues are complete files, scripts running in Cloud Shell (which can't mount a VM's disk) and access for other team members, which favor a project-owned bucket.

---

## Question 67

*Domain 2: Building and Testing Applications*

Your team develops a Cloud Run function whose source code is stored in an existing Cloud Source Repositories repository. You are responsible for implementing its unit tests. A designated service account is the only identity with permission to deploy the function.

You need to ensure that each source revision passes its unit tests before it can be deployed. How should you configure the process?

- [ ] A. Configure a Cloud Build deployment trigger with manual approval. Send the approver a request after a separate test build passes.
- [x] B. Run the Cloud Build trigger as the authorized service account. Configure the build to run the unit tests first and deploy the same source revision only if the tests pass.
- [ ] C. Run the Cloud Build trigger as the authorized service account. Deploy the function first and run the unit tests after deployment succeeds.
- [ ] D. Run the unit tests in Cloud Build. Have a developer deploy the function manually after the tests pass.

### Explanation

**Correct Answer**

B. Run the Cloud Build trigger as the authorized service account. Configure the build to run the unit tests first and deploy the same source revision only if the tests pass.

**Exam Reasoning Explanation**

The solution must enforce both deployment permission and test order. The trigger runs under the identity allowed to deploy, and the deployment step depends on the unit-test step succeeding for the same revision.

**Key Exam Clues**

  * “the only identity with permission to deploy” identifies the service account the build trigger must use.

  * “each source revision” means the build must test the code it is about to deploy.

  * “passes its unit tests before it can be deployed” makes successful testing a prerequisite for deployment.

**Why This Is Correct**

Cloud Build starts a dependent step only after the steps listed in its `waitFor` field complete successfully. <https://docs.cloud.google.com/build/docs/configuring-builds/configure-build-step-order>

Select the authorized service account on the build trigger. In the build configuration, give the unit-test step an ID and reference that ID in the deploy step’s `waitFor` field. Configure the test runner to return a nonzero exit code on failure so a failed test prevents deployment.

**Why the Other Options Are Not the Best Fit**

  * **A. Technically Possible but Not Best.** Manual approval controls when a pending build can start. An approval request sent after a separate test build does not establish a dependency between deployment and a passing test for that revision.

  * **C. Violates Requirement.** The service account has deployment permission, but the function is already deployed by the time the tests run.

  * **D. Violates Requirement.** Cloud Build runs the tests first, but the developer lacks permission to perform the deployment.

**Exam Trap**

Cloud Build evaluates the test step’s exit status. A test command that reports failures but exits with status `0` allows the dependent step to run. Make failed tests fail the build step.

**Foundation Concept**

IAM determines who can deploy. Build dependencies determine when deployment can start. Protect the production trigger and build configuration, and restrict who can run builds as the deployment service account.

**Real-World Connection**

If a commit changes how a function validates input and breaks a unit test, the build fails before the deployment command runs. The currently deployed function continues serving requests.

**Memory Hook**

The service account authorizes deployment. A passing test step lets it proceed.

**30-Second Exam Takeaway**

Use the authorized service account on the Cloud Build trigger and make deployment depend on successful unit tests for the same revision.

**Official References**

  * [Configuring the order of build steps ](https://docs.cloud.google.com/build/docs/configuring-builds/configure-build-step-order)— Explains how `waitFor` enforces successful completion of prerequisite steps. 

  * [Create and manage build triggers —](https://docs.cloud.google.com/build/docs/automating-builds/create-manage-triggers) Documents the trigger service account, Cloud Source Repositories integration, and manual approval settings.

  * [**Deploying to Cloud Run functions**](https://docs.cloud.google.com/build/docs/deploying-builds/deploy-functions) — Describes deploying a function from Cloud Build and the permissions required by the build service account.

---

## Question 68

*Domain 2: Building and Testing Applications*

You are deploying a Python application to Cloud Run with Cloud Build. The pipeline builds a commit-tagged image, pushes it to Artifact Registry, and deploys it to Cloud Run in `us-central1`.
    
          1. steps:
      2.   - name: python
      3.     entrypoint: pip
      4.     args: ["install", "-r", "requirements.txt", "--user"]
      5.  
      6.   - name: 'gcr.io/cloud-builders/docker'
      7.     args: ['build', '-t',
      8.            'us-central1-docker.pkg.dev/${PROJECT_ID}/${_REPO_NAME}/myimage:${SHORT_SHA}', '.']
      9.  
      10.   - name: 'gcr.io/cloud-builders/docker'
      11.     args: ['push',
      12.            'us-central1-docker.pkg.dev/${PROJECT_ID}/${_REPO_NAME}/myimage:${SHORT_SHA}']
      13.  
      14.   - name: google/cloud-sdk
      15.     args: ['gcloud', 'run', 'deploy', 'helloworld-${SHORT_SHA}',
      16.            '--image=us-central1-docker.pkg.dev/${PROJECT_ID}/${_REPO_NAME}/myimage:${SHORT_SHA}',
      17.            '--region', 'us-central1', '--platform', 'managed',
      18.            '--allow-unauthenticated']

The Dockerfile already installs the packages in `requirements.txt` before copying the application source. A previous image with reusable cache metadata is available in Artifact Registry.

You want to shorten the pipeline and eliminate unnecessary work. What should you do?

- [ ] A. Remove the `docker push` step and pass the new image tag to `gcloud run deploy` immediately after the Docker build.
- [ ] B. Set up a Docker registry in a VPC and run the pipeline in a Cloud Build private pool connected to that VPC.
- [ ] C. Upload the built image to a Cloud Storage bucket in `us-central1` and use it as the Cloud Run deployment artifact.
- [x] D. Remove the standalone `pip install` step. Pull the previous image and reference it with `--cache-from` in the Docker build. Push the new image before deploying it.

### Explanation

**Correct Answer**

D. Remove the standalone `pip install` step. Pull the previous image and reference it with `--cache-from` in the Docker build. Push the new image before deploying it.

**Exam Reasoning Explanation**

The Dockerfile already installs the runtime dependencies, so the separate `pip install` step does redundant work. Docker can reuse unchanged layers from the previous image. The new commit-tagged image still needs to be in Artifact Registry when the deploy step runs.

**Key Exam Clues**

  * “already installs the packages” makes the standalone dependency installation redundant.

  * “previous image with reusable cache metadata” identifies a cache source for the Docker build.

  * The `--image` argument points to the new commit tag in Artifact Registry, so publishing the image must precede deployment.

**Why This Is Correct**

Cloud Build documents pulling a previous image from Artifact Registry and passing it to Docker with `--cache-from` to reuse matching layers. <https://docs.cloud.google.com/build/docs/optimize-builds/speeding-up-builds>

Build the new image with the existing `${SHORT_SHA}` tag. When `requirements.txt` and the inputs to its installation layer are unchanged, Docker can reuse that layer. Push the newly tagged image, then deploy it by its registry reference.

**Why the Other Options Are Not the Best Fit**

  * **A. Violates Requirement.** The Docker build leaves the new image on the build worker. The shown deploy command needs that image at the Artifact Registry reference before it can deploy it.

  * **B. Technically Possible but Not Best.** A VPC-connected private pool can reach a private registry, but this adds infrastructure and leaves the redundant installation and layer reuse unaddressed.

  * **C. Different Use Case.** Cloud Storage can hold an image archive. The Cloud Run image deployment shown here requires an image reference in a supported container registry.

**Exam Trap**

The top-level Cloud Build `images` field publishes images after the build steps finish. A deploy step inside the same build needs the image published earlier, so the explicit push in this pipeline is necessary.

**Foundation Concept**

Docker evaluates a layer’s instruction and its inputs when checking for a cache hit. Installing dependencies before copying frequently changed application files lets a source-only change reuse the dependency layer.

**Real-World Connection**

A developer changes a Python request handler while leaving `requirements.txt` unchanged. The build can reuse the dependency layer, rebuild the layer containing the application code, and deploy the image tagged for that commit.

**Memory Hook**

Reuse layers during the build. Publish the new tag before deployment.

**30-Second Exam Takeaway**

For a Cloud Build pipeline that deploys by image tag, remove duplicate work and reuse a compatible Docker cache. Push the newly built image before the Cloud Run deploy step.

**Official References**

  * [**Best practices for speeding up builds**](https://docs.cloud.google.com/build/docs/optimize-builds/speeding-up-builds) — Describes pulling a prior image and using `--cache-from` in Cloud Build. 

  * [Deploying to Cloud Run using Cloud Build —](https://docs.cloud.google.com/build/docs/deploying-builds/deploy-cloud-run) Shows the build, push, and deploy sequence. 

  * [**Optimize cache usage in builds**](https://docs.docker.com/build/cache/optimize/) — Explains layer ordering, cache invalidation, and external caches.

---

## Question 69

*Domain 2: Building and Testing Applications*

You are adding automated tests for an application that publishes and consumes Pub/Sub messages. You need a repeatable test that runs the publisher and subscriber together and verifies that the subscriber processes messages with the same ordering key in publish order.

You want to keep the cost and setup effort low for frequent test runs. What should you do?

- [ ] A. Provision a dedicated Pub/Sub topic and an ordering-enabled subscription in Google Cloud for each tester.
- [ ] B. Use a mocking framework to return messages to the subscriber in the expected sequence.
- [ ] C. Configure a Pub/Sub subscription filter that matches the tester ID in each message’s attributes.
- [x] D. Run the publisher and subscriber against the local Pub/Sub emulator with message ordering enabled.

### Explanation

**Correct Answer**

D. Run the publisher and subscriber against the local Pub/Sub emulator with message ordering enabled.

**Exam Reasoning Explanation**

The test needs to exercise the publisher, broker, and subscriber together. The emulator supports ordered delivery, so the test can verify their interaction locally without provisioning hosted Pub/Sub resources for each tester.

**Key Exam Clues**

  * “runs the publisher and subscriber together” calls for testing the messaging interaction.

  * “messages with the same ordering key” defines which messages must retain their order.

  * “keep the cost and setup effort low” favors a local emulator for frequent runs.

**Why This Is Correct**

The Pub/Sub emulator supports message ordering and lets applications publish and subscribe through a local endpoint. <https://docs.cloud.google.com/pubsub/docs/emulator>

Point both clients at the emulator. Create a test topic and enable ordering on its subscription. Publish numbered messages sequentially with the same nonempty ordering key, then assert the sequence recorded after the subscriber processes them.

**Why the Other Options Are Not the Best Fit**

  * **A. Technically Possible but Not Best.** A hosted topic and ordered subscription can exercise real Pub/Sub delivery. Setting them up for each tester adds provisioning, cleanup, and potential usage charges.

  * **B. Different Use Case.** A mock can test how the subscriber handles a sequence supplied by the test. The mocked response determines the delivery order, so the test leaves the publisher-to-subscriber interaction unverified.

  * **C. Incorrect.** A subscription filter selects messages by attribute. Delivery order requires an ordering-enabled subscription and messages published with the same ordering key.

**Exam Trap**

Delivery order and processing completion order can differ. If the subscriber hands messages off to parallel workers, those workers can finish out of order. Assert the completed processing sequence when that is the behavior you need to verify.

**Foundation Concept**

Pub/Sub ordering applies per ordering key. In hosted Pub/Sub, messages for a given key must be published in the same region to receive the ordering guarantee.

**Real-World Connection**

An order-processing test can publish `Created`, `Paid`, and `Shipped` under one order ID. The test passes when the subscriber records those state transitions in that sequence.

**Memory Hook**

Same key, ordering enabled, assert the processed sequence.

**30-Second Exam Takeaway**

Use the Pub/Sub emulator for a low-cost integration test of ordered delivery. Enable subscription ordering, publish a known sequence with one ordering key, and check the order in which the subscriber processes it.

**Official References**

  * [**Testing apps locally with the emulator**](https://docs.cloud.google.com/pubsub/docs/emulator) — Documents local client setup and support for message ordering. 

  * [**Order messages**](https://docs.cloud.google.com/pubsub/docs/ordering) — Explains ordering keys, regional publishing requirements, and subscriber processing behavior. 

  * [**Filter messages from a subscription**](https://docs.cloud.google.com/pubsub/docs/subscription-message-filter) — Explains how subscription filters select messages based on attributes.

---

## Question 70

*Domain 3: Configuring Cloud-Native Applications for Deployment*

You are publishing an API at `https://yourcompany.com`. It must expose three paths: `/students`, `/teachers`, and `/classes`.

Each path must invoke a different, independently deployed HTTP function. The routing layer must select the function before the request reaches the application code.

What should you do?

- [ ] A. Deploy one Cloud Run function behind an external HTTPS Application Load Balancer. Route all three paths to that function’s backend service.
- [ ] B. Deploy one Cloud Run function and expose its HTTPS endpoint directly.
- [x] C. Deploy three Cloud Run functions behind one external HTTPS Application Load Balancer. Configure a separate backend service for each function and map each path to its corresponding backend.
- [ ] D. Deploy three Cloud Run functions and expose each function’s HTTPS endpoint directly.

### Explanation

**Correct Answer**

C. Deploy three Cloud Run functions behind one external HTTPS Application Load Balancer. Configure a separate backend service for each function and map each path to its corresponding backend.

**Exam Reasoning Explanation**

The API needs one public hostname and three independently deployed targets. The load balancer inspects the path and selects the backend that invokes the corresponding function.

**Key Exam Clues**

  * `https://yourcompany.com` is the single HTTPS entry point for the API.

  * “independently deployed HTTP function” requires three deployments.

  * “select the function before the request reaches the application code” places path matching at the load balancer.

**Why This Is Correct**

An external Application Load Balancer can use a URL map to route different request paths to different backend services that point to serverless applications.

<https://docs.cloud.google.com/load-balancing/docs/https/setup-global-ext-https-serverless>

Create a serverless network endpoint group (NEG) for each function in its region and attach each NEG to its own backend service. Configure a host rule for `yourcompany.com` and path rules that map `/students`, `/teachers`, and `/classes` to their respective backends.

**Why the Other Options Are Not the Best Fit**

  * **A. Violates Requirement.** All three paths reach the same deployed function. Handling them separately would require that function’s code to dispatch the requests.

  * **B. Violates Requirement.** A single directly exposed function provides one deployed entry point. It leaves all three paths dependent on that one function.

  * **D. Violates Requirement.** Three directly exposed functions provide separate endpoints. The proposed setup lacks a shared HTTPS frontend that maps the three paths on `yourcompany.com`.

**Exam Trap**

A source file can contain several function entry points. Each Cloud Run function deployment selects one entry point, so deploying the source once gives the load balancer one function target.

**Foundation Concept**

A URL map matches the hostname and path to a backend service. The backend service’s serverless NEG points to the deployed function.

**Real-World Connection**

A school can release a new version of its teachers function independently. Clients continue calling `https://yourcompany.com/teachers`, and the students and classes functions keep serving their own paths.

**Memory Hook**

The URL map picks the backend. The serverless NEG points to the function.

**30-Second Exam Takeaway**

When several paths on one HTTPS hostname must invoke independently deployed functions, deploy the functions separately and use an Application Load Balancer URL map to route each path to its backend.

**Official References**

  * [**Set up a global external Application Load Balancer with Cloud Run, App Engine, or Cloud Run functions**](https://docs.cloud.google.com/load-balancing/docs/https/setup-global-ext-https-serverless) — Shows how to connect serverless NEGs to backend services and route requests by path. 

  * [URL maps overview ](https://docs.cloud.google.com/load-balancing/docs/url-map-concepts)— Explains host rules, path matchers, and backend selection. 

  * [**Write Cloud Run functions**](https://docs.cloud.google.com/run/docs/write-functions) — Documents function entry points and separate deployments from shared source code.

---

## Question 71

*Domain 3: Configuring Cloud-Native Applications for Deployment*

Your event-driven application receives messages on an existing Pub/Sub topic. Each message should start processing as soon as it arrives. You want the simplest managed setup and want to avoid paying for idle application compute between messages.

What should you do?

- [ ] A. Deploy the application on Google Kubernetes Engine (GKE). Run a subscriber that reads messages through a Pub/Sub pull subscription.
- [ ] B. Deploy the application as a Cloud Run function with a Pub/Sub trigger. Have the function retrieve messages through a separate pull subscription to the same topic.
- [ ] C. Deploy the application on Compute Engine. Configure a Pub/Sub push subscription to send messages to the application’s HTTPS endpoint.
- [x] D. Deploy the application as a Cloud Run function. Configure a direct Pub/Sub trigger on the existing topic and process the message delivered with each invocation.

### Explanation

**Correct Answer**

D. Deploy the application as a Cloud Run function. Configure a direct Pub/Sub trigger on the existing topic and process the message delivered with each invocation.

**Exam Reasoning Explanation**

Pub/Sub delivers the message to the function and starts an invocation. The same request supplies the data the function needs to process, so the application can handle incoming events without keeping a subscriber process running.

**Key Exam Clues**

  * “existing Pub/Sub topic” supplies the source for the trigger.

  * “start processing as soon as it arrives” favors delivery initiated by Pub/Sub.

  * “avoid paying for idle application compute” favors a function that can scale to zero.

**Why This Is Correct**

A direct Pub/Sub trigger uses a push subscription to deliver messages from the selected topic to a Cloud Run function. <https://docs.cloud.google.com/run/docs/triggering/pubsub-triggers>

Configure the subscription to invoke the function with an authorized service account. Use request-based billing and zero minimum instances so the function can scale to zero when idle. Compute billing covers request handling and associated instance startup and shutdown.

**Why the Other Options Are Not the Best Fit**

  * **A. Technically Possible but Not Best.** A GKE subscriber can process messages promptly with StreamingPull. You still need to run and scale the consumer workload.

  * **B. Technically Possible but Not Best.** The trigger already delivers the message. A second subscription creates a separate delivery stream and can cause the application to process the same publication through both paths.

  * **C. Technically Possible but Not Best.** Push delivery works with Compute Engine, but the VM endpoint must be available to receive requests. A running VM incurs compute charges between messages.

**Exam Trap**

A Pub/Sub trigger delivers the message payload along with the invocation. The handler can process that payload directly.

**Foundation Concept**

With push delivery, Pub/Sub initiates the request, which can start a Cloud Run instance from zero. With pull delivery, a subscriber client initiates the request and must be running to fetch messages.

**Real-World Connection**

An application can publish an event whenever a customer uploads a document. Pub/Sub invokes a validation function for each delivery, and function instances can scale down when upload activity stops.

**Memory Hook**

Pub/Sub pushes the message. Cloud Run starts the handler.

**30-Second Exam Takeaway**

For prompt Pub/Sub processing without an always-running consumer, trigger a Cloud Run function directly from the topic. Process the delivered message and use zero minimum instances with request-based billing.

**Official References**

  * [Create triggers from Pub/Sub events ](https://docs.cloud.google.com/run/docs/triggering/pubsub-triggers)— Documents direct push delivery to Cloud Run functions and the subscription’s invocation identity. 

  * [Billing settings for services ](https://docs.cloud.google.com/run/docs/configuring/billing-settings)— Explains request-based compute charges and their relationship to instance activity. 

  * [**Choose a subscription type**](https://docs.cloud.google.com/pubsub/docs/subscriber) — Explains which side initiates message delivery in push and pull subscriptions

---

## Question 72

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

A Go application runs in your organization’s production Google Kubernetes Engine (GKE) cluster. A new feature requires the application to call BigQuery. You want to grant the required permissions to this workload and follow Google’s recommended authentication practices.

What should you do?

- [x] A. Enable Workload Identity Federation for GKE. Link a dedicated Kubernetes ServiceAccount to an IAM service account with the required BigQuery permissions, and reference the Kubernetes ServiceAccount in the application’s Deployment.
- [ ] B. Grant BigQuery access to an IAM service account and store its JSON key in Secret Manager. Use an init container to retrieve the key for the application.
- [ ] C. Grant BigQuery access to an IAM service account and store its JSON key in Secret Manager. Use the Go Secret Manager client to retrieve the key when the application starts.
- [ ] D. Grant BigQuery access to an IAM service account and store its JSON key in a Kubernetes Secret. Mount the Secret in the application’s Pods.

### Explanation

**Correct Answer**

A. Enable Workload Identity Federation for GKE. Link a dedicated Kubernetes ServiceAccount to an IAM service account with the required BigQuery permissions, and reference the Kubernetes ServiceAccount in the application’s Deployment.

**Exam Reasoning Explanation**

The application’s Pods need their own identity for Google Cloud API calls. Workload Identity Federation for GKE gives them short-lived credentials. BigQuery IAM then determines what that identity can do.

**Key Exam Clues**

  * “production Google Kubernetes Engine (GKE) cluster” points to the workload identity integration built into GKE.

  * “grant the required permissions to this workload” calls for a dedicated Kubernetes ServiceAccount and narrowly scoped BigQuery roles.

  * “recommended authentication practices” favors short-lived credentials over distributing JSON keys.

**Why This Is Correct**

Workload Identity Federation for GKE supports linking a Kubernetes ServiceAccount to an IAM service account so the workload can impersonate it.

<https://docs.cloud.google.com/kubernetes-engine/docs/how-to/workload-identity>

Grant the Kubernetes ServiceAccount `roles/iam.workloadIdentityUser` on the IAM service account and add the `iam.gke.io/gcp-service-account` annotation to the Kubernetes ServiceAccount. Set `spec.template.spec.serviceAccountName` in the Deployment. The Go BigQuery client can then use Application Default Credentials to obtain short-lived tokens from the GKE metadata server. On Standard GKE, enable federation on the cluster and the node pool where the Pods run.

**Why the Other Options Are Not the Best Fit**

  * **B. Technically Possible but Not Best.** The init container changes when the key is retrieved. The application still receives a reusable private key, and the init container needs credentials to call Secret Manager.

  * **C. Technically Possible but Not Best.** The Go application needs a trusted identity before it can fetch the key from Secret Manager. That identity can be authorized to call BigQuery through federation, removing the extra credential lookup.

  * **D. Technically Possible but Not Best.** A Kubernetes Secret can mount the key in a Pod. The mounted file remains a long-lived credential that needs protection and rotation.

**Exam Trap**

Secret Manager protects stored secrets. Once a workload retrieves a service-account JSON key, that key can still be copied and reused. Federation supplies short-lived access tokens.

**Foundation Concept**

Workload Identity Federation supports direct IAM grants to the Kubernetes ServiceAccount’s federated principal. Google recommends direct grants where the API supports them. The linked-account configuration in this question uses the supported impersonation approach.

**Real-World Connection**

A reporting service that runs read-only queries can receive BigQuery Job User on the project that runs its queries and BigQuery Data Viewer on the dataset it needs to read. This scopes access to the feature’s actual operations.

**Memory Hook**

Assign the Pod an identity and let the client library obtain the token.

**30-Second Exam Takeaway**

For a GKE workload calling BigQuery, use Workload Identity Federation for GKE and Application Default Credentials. Scope BigQuery roles to the workload’s required resources and operations.

**Official References**

  * [Authenticate to Google Cloud APIs from GKE workloads ](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/workload-identity)— Documents direct grants, service account impersonation, and credential retrieval from the GKE metadata server.

  * [Best practices for managing service account keys ](https://docs.cloud.google.com/iam/docs/best-practices-for-managing-service-account-keys)— Explains the risks of reusable keys and why storing them in Secret Manager is discouraged. 

  * [Run a query ](https://docs.cloud.google.com/bigquery/docs/running-queries)— Documents the BigQuery roles and permissions required to run queries and read the referenced data.

---

## Question 73

*Domain 3: Configuring Cloud-Native Applications for Deployment*

Your application runs in one Google Kubernetes Engine (GKE) cluster. It has two Deployments, each exposed by its own Kubernetes Service and reached through a different HTTP path.

A legacy on-premises client connects to the cluster’s VPC through Cloud Interconnect. The VLAN attachment and Cloud Router are in the same region as the cluster. The client must use one private IP address for both HTTP paths.

How should you expose the application? (Choose two.)

- [ ] A. Create a `LoadBalancer` Service with the `networking.gke.io/load-balancer-type: "Internal"` annotation.
- [ ] B. Create a Service of type `LoadBalancer` with the default GKE settings.
- [ ] C. Create one Service with a selector that matches Pods from both Deployments.
- [ ] D. Create a Service of type `NodePort` to expose the application on cluster node addresses.
- [x] E. Create an `HTTPRoute` attached to the Gateway, with a separate path rule for each Service.
- [x] F. Create a Gateway with an HTTP listener and `gatewayClassName: gke-l7-rilb`.

### Explanation

**Correct Answer**

E. Create an `HTTPRoute` attached to the Gateway, with a separate path rule for each Service.

F. Create a Gateway with an HTTP listener and `gatewayClassName: gke-l7-rilb`.

**Exam Reasoning Explanation**

The client needs one private frontend, and the request path must determine which Service handles the request. The Gateway provisions the internal Layer 7 load balancer. The `HTTPRoute` supplies the two path-to-Service mappings.

**Key Exam Clues**

  * “one private IP address” calls for a shared internal frontend.

  * “a different HTTP path” requires Layer 7 routing.

  * “the same region as the cluster” allows the on-premises client to reach the regional internal load balancer through the Cloud Interconnect attachment, assuming the required routes are in place.

**Why This Is Correct**

GKE’s `gke-l7-rilb` GatewayClass provisions a regional internal Application Load Balancer, and an attached `HTTPRoute` routes HTTP requests to Kubernetes Services. <https://docs.cloud.google.com/kubernetes-engine/docs/how-to/deploying-gateways>

Reference the Gateway in the route’s `parentRefs`. Define one path match per Service and point each rule’s `backendRefs` to the corresponding Service. The client sends both paths to the Gateway’s private IP.

**Why the Other Options Are Not the Best Fit**

  * **A. Different Use Case.** The annotation provisions an internal passthrough Network Load Balancer for a `LoadBalancer` Service. It handles Layer 4 traffic and leaves HTTP path selection unaddressed.

  * **B. Different Use Case.** A default GKE `LoadBalancer` Service provisions an external passthrough Network Load Balancer. The scenario requires a private frontend and HTTP path routing.

  * **C. Incorrect.** A Service selector groups Pods by label. Matching both Deployments puts their Pods in one backend pool without assigning paths to the appropriate Deployment.

  * **D. Different Use Case.** `NodePort` exposes a port on the cluster nodes. It does not provide a single private frontend with HTTP path rules.

**Exam Trap**

An internal address satisfies the connectivity requirement. The load balancer must also understand HTTP to select a backend by path.

**Foundation Concept**

The `GatewayClass` selects the load balancer implementation. The `Gateway` defines the listener and frontend. The `HTTPRoute` maps matching requests to backend Services.

**Real-World Connection**

A legacy billing client can call `/invoices` and `/payments` over Cloud Interconnect using the same private IP. The Gateway routes each request to the Service that owns its path.

**Memory Hook**

The Gateway provides the private IP. The `HTTPRoute` maps each path to its Service.

**30-Second Exam Takeaway**

For one private IP serving multiple HTTP paths in a single GKE cluster, use a `gke-l7-rilb` Gateway and attach an `HTTPRoute` with one path-to-Service rule per backend.

**Official References**

  * [**Deploying Gateways**](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/deploying-gateways) — Documents `gke-l7-rilb` and how to attach an `HTTPRoute` with path rules. 

  * [Internal Application Load Balancers and connected networks ](https://docs.cloud.google.com/load-balancing/docs/l7-internal/internal-https-lb-and-other-networks)— Explains on-premises access over Cloud Interconnect and the regional requirements. 

  * [**LoadBalancer Service parameters**](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/service-load-balancer-parameters) — Describes the internal and external passthrough load balancers created by GKE Services.

---

## Question 74

*Domain 3: Configuring Cloud-Native Applications for Deployment*

You are deploying several microservices to Google Kubernetes Engine (GKE). Each microservice must be reachable only within the cluster and must have its own configurable replica count. Other microservices must be able to call it using the same network name as its Pods scale or are replaced.

What should you do?

- [ ] A. Run each microservice as a Deployment. Expose it through an internal GKE Ingress and have other microservices call the Ingress IP address.
- [ ] B. Run each microservice as a standalone Pod. Expose it through an internal GKE Ingress and have other microservices call the Ingress IP address.
- [ ] C. Run each microservice as a standalone Pod. Expose it through a `ClusterIP` Service and have other microservices use the Service’s DNS name.
- [x] D. Run each microservice as a Deployment. Expose its Pods through a `ClusterIP` Service and have other microservices use the Service’s DNS name.

### Explanation

**Correct Answer**

D. Run each microservice as a Deployment. Expose its Pods through a `ClusterIP` Service and have other microservices use the Service’s DNS name.

**Exam Reasoning Explanation**

The Deployment maintains the desired number of Pods for each microservice. The `ClusterIP` Service provides a stable in-cluster address and tracks the matching Pods as the Deployment scales or replaces them.

**Key Exam Clues**

  * “reachable only within the cluster” points to a `ClusterIP` Service.

  * “its own configurable replica count” calls for a separate Deployment per microservice.

  * “the same network name as its Pods scale or are replaced” calls for Service DNS.

**Why This Is Correct**

GKE Service networking provides a stable `ClusterIP` and a DNS record that clients can use to reach a changing set of backend Pods. <https://docs.cloud.google.com/kubernetes-engine/docs/learn/learn-gke-net-architecture>

Set `spec.replicas` independently on each Deployment. Configure each Service’s selector to match the labels on that Deployment’s Pods. Callers in the same namespace can use the Service’s short name. Callers in other namespaces can use a namespace-qualified name.

**Why the Other Options Are Not the Best Fit**

  * **A. Violates Requirement.** The Deployment manages replicas. An internal GKE Ingress provisions an internal Application Load Balancer reachable at the VPC level, which is broader than the requested cluster-only exposure.

  * **B. Violates Requirement.** A standalone Pod lacks a controller that maintains a desired replica count. GKE Ingress also needs a Service as its backend.

  * **C. Violates Requirement.** A `ClusterIP` Service provides stable DNS for the Pod. A standalone Pod still lacks a controller that creates and maintains the requested number of replicas.

**Exam Trap**

A Service selector discovers matching Pods. Creating a Service does not start more Pods when the workload needs to scale.

**Foundation Concept**

A Deployment controls how many replicas run. A Service gives clients a stable address for those replicas and updates its endpoints as matching Pods come and go.

**Real-World Connection**

If the inventory Deployment scales from two to five replicas, the checkout microservice can keep calling the same `inventory` Service name.

**Memory Hook**

Set the replica count on the Deployment. Put the client-facing name on the Service.

**30-Second Exam Takeaway**

For independently scalable microservices that stay within GKE, create one Deployment and one `ClusterIP` Service per microservice. Use Service DNS for calls between them.

**Official References**

  * [**Learn GKE networking architecture**](https://docs.cloud.google.com/kubernetes-engine/docs/learn/learn-gke-net-architecture) — Explains Service DNS, stable cluster IPs, and routing to changing backend Pods. **Deployments** — Documents desired Pod counts and the `spec.replicas` field. 

  * [**GKE Ingress for Application Load Balancers**](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/ingress) — Describes Service backends and the VPC scope of internal GKE Ingress.

---

## Question 75

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your application runs in a container on Google Kubernetes Engine (GKE) and needs to retrieve a new secret at runtime. The secret value must remain inaccessible through Kubernetes API resource reads, including reads by users authorized to view Kubernetes Secret objects.

What should you do?

- [x] A. Store the value in Secret Manager. Use Workload Identity Federation for GKE to let the Pod’s Kubernetes ServiceAccount impersonate an authorized IAM service account, and have the application read the value through the Secret Manager API.
- [ ] B. Store the value in a Kubernetes Secret. Enable GKE application-layer Secrets encryption with a Cloud Key Management Service (Cloud KMS) key.
- [ ] C. Store the value in a Kubernetes Secret and pass it to the container through an environment variable.
- [ ] D. Store the value in Cloud KMS. Mount a service account’s JSON key from a ConfigMap and use that credential to retrieve the value.

### Explanation

**Correct Answer**

A. Store the value in Secret Manager. Use Workload Identity Federation for GKE to let the Pod’s Kubernetes ServiceAccount impersonate an authorized IAM service account, and have the application read the value through the Secret Manager API.

**Exam Reasoning Explanation**

The requirement concerns which API can return the secret value. Keeping the payload in Secret Manager puts retrieval behind Google Cloud IAM. The Pod uses short-lived credentials to fetch it at runtime.

**Key Exam Clues**

  * “retrieve a new secret at runtime” calls for giving the workload access to the secret.

  * “inaccessible through Kubernetes API resource reads” means the payload must stay outside Kubernetes objects.

  * “users authorized to view Kubernetes Secret objects” rules out relying on encryption at rest to control API reads.

**Why This Is Correct**

Google recommends that GKE workloads access Secret Manager through a client library authenticated with Workload Identity Federation for GKE. <https://docs.cloud.google.com/secret-manager/docs/using-other-products>

Grant the IAM service account `roles/secretmanager.secretAccessor` on the specific secret. Link the Pod’s Kubernetes ServiceAccount to that IAM service account and configure the Pod to use it. The application can then retrieve the secret version directly with Application Default Credentials.

**Why the Other Options Are Not the Best Fit**

  * **B. Violates Requirement.** Application-layer encryption protects the persisted copy of the Kubernetes Secret. An authorized Kubernetes API read can still return the Secret’s data.

  * **C. Violates Requirement.** Passing the value through an environment variable changes how the container receives it. The value is still available in the underlying Kubernetes Secret to authorized API readers.

  * **D. Incorrect.** Cloud KMS manages cryptographic keys and performs operations such as encryption and decryption. Secret Manager stores application secret values. A ConfigMap would also expose the reusable JSON credential to callers authorized to read that object.

**Exam Trap**

Encryption at rest protects the stored representation. The Kubernetes API can still return the usable value to a caller with permission to read the Secret.

**Foundation Concept**

Kubernetes permissions govern reads of Kubernetes Secret objects. Google Cloud IAM governs access to Secret Manager payloads. The storage location determines which access policy applies.

**Real-World Connection**

An operations team can inspect a Deployment during troubleshooting. Its configuration can contain the Secret Manager resource name, while the application’s workload identity has permission to fetch the database password.

**Memory Hook**

Keep the payload in Secret Manager and give the Pod an identity to retrieve it.

**30-Second Exam Takeaway**

When a secret must stay out of Kubernetes API resource reads, fetch it directly from Secret Manager using Workload Identity Federation for GKE. Grant access only to the secret the application needs.

**Official References**

  * [Use Secret Manager with other products ](https://docs.cloud.google.com/secret-manager/docs/using-other-products)— Documents the recommended GKE client-library and workload identity integration. 

  * [**Authenticate to Google Cloud APIs from GKE workloads**](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/workload-identity) — Explains how to link a Kubernetes ServiceAccount to an IAM service account.

  * [Encrypt secrets at the application layer ](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/encrypting-secrets)— Describes GKE’s encryption-at-rest protection for Kubernetes Secrets.

---

## Question 76

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You want to validate a new release with live production users before promoting it to everyone. Both releases must use the same public URL. The routing layer must send requests from selected operating systems to the new release and send all other requests to the stable release. Clients report a recognizable operating system identifier in the HTTP `User-Agent` header.

If the new release shows a regression, you need to return production traffic to the stable release as quickly as possible. What should you do?

- [ ] A. Deploy both versions as Cloud Run revisions. Assign a revision tag to the candidate and use the tagged URL for production testing.
- [ ] B. Deploy both versions on Compute Engine. Use Cloud Service Mesh with Google Cloud APIs to distribute requests between them using predefined traffic weights.
- [ ] C. Deploy both versions as Cloud Run revisions. Assign traffic percentages to the stable and candidate revisions using Cloud Run traffic splitting.
- [x] D. Deploy both versions on GKE with Cloud Service Mesh. Configure the ingress gateway to route matching `User-Agent` values to the candidate and use the stable release as the default.

### Explanation

**Correct Answer**

D. Deploy both versions on GKE with Cloud Service Mesh. Configure the ingress gateway to route matching `User-Agent` values to the candidate and use the stable release as the default.

**Exam Reasoning Explanation**

The rollout depends on a request attribute. A mesh ingress rule identifies requests from the selected operating systems at the existing public URL. Keeping the stable release running lets you restore it as the destination for all new requests by updating the route.

**Key Exam Clues**

  * “the same public URL” calls for routing at the shared entry point.

  * “selected operating systems” requires a match on the request’s `User-Agent` value.

  * “as quickly as possible” favors retaining a ready stable release so rollback is a routing change.

**Why This Is Correct**

A Cloud Service Mesh ingress gateway can route incoming requests using regular-expression matches on HTTP headers. <https://docs.cloud.google.com/service-mesh/docs/service-routing/ingress-traffic>

Place each release behind its own Kubernetes Service. Configure a `VirtualService` at the ingress gateway with the `user-agent` match first and a catch-all route to the stable Service last. If a regression appears, remove or retarget the candidate rule so new requests go to the stable Service.

**Why the Other Options Are Not the Best Fit**

  * **A. Violates Requirement.** A Cloud Run revision tag exposes a dedicated URL for that revision. Visitors using the shared production URL still need a routing rule that evaluates their operating system.

  * **B. Violates Requirement.** The proposed weights allocate a share of traffic to each version. The configuration leaves operating system matching unaddressed.

  * **C. Violates Requirement.** Native Cloud Run revision percentages control how much traffic each revision receives. The percentage split does not select requests by `User-Agent`.

**Exam Trap**

A 10% split can limit exposure, but it can still send requests from any operating system to the candidate. The requirement specifies **which requests** are eligible.

**Foundation Concept**

Header rules define which requests match a route. Weights divide the traffic that matches. You can combine them to expose a candidate to a fraction of requests from one operating system.

**Real-World Connection**

A team testing a browser rendering fix can send requests whose `User-Agent` contains `Windows NT` to the candidate. If the candidate’s error rate rises, the team can return that traffic to the stable release by changing the ingress rule.

**Memory Hook**

Match the header to choose the cohort. Keep the stable route ready for rollback.

**30-Second Exam Takeaway**

When a production canary must select users by operating system at a shared URL, use header-based ingress routing. Keep the stable release running as the default so you can roll back through a routing update.

**Official References**

  * [Ingress traffic for your mesh ](https://docs.cloud.google.com/service-mesh/docs/service-routing/ingress-traffic)— Documents Cloud Service Mesh ingress gateways and HTTP header matching. 

  * [Istio traffic management ](https://istio.io/latest/docs/concepts/traffic-management/)— Explains `VirtualService` rule order, header matches, and default destinations. 

  * [**Rollbacks, gradual rollouts, and traffic migration**](https://docs.cloud.google.com/run/docs/rollouts-rollbacks-traffic-migration) — Documents Cloud Run revision tags and percentage-based traffic splits.

---

## Question 77

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are deploying a microservices application to a Google Kubernetes Engine (GKE) Standard cluster. Several microservices call different Google Cloud APIs. Each microservice must use its designated IAM service account because some required API operations need that identity. Each account already has the permissions its microservice needs.

How should you configure authentication without distributing service account keys? (Choose two.)

- [x] A. Enable Workload Identity Federation for GKE on the cluster and configure the node pools that run the microservices to use the GKE metadata server.
- [ ] B. Grant the required API permissions to the service account attached to the GKE nodes and use that identity from the Pods.
- [x] C. Use `gcloud` to grant each Kubernetes ServiceAccount `roles/iam.workloadIdentityUser` on its corresponding IAM service account. Annotate the Kubernetes ServiceAccount with the IAM service account’s email.
- [ ] D. Configure each microservice to retrieve its IAM service account’s JSON key from Secret Manager at startup.
- [ ] E. Create a JSON key for each IAM service account and store the keys in Secret Manager.

### Explanation

**Correct Answer**

A. Enable Workload Identity Federation for GKE on the cluster and configure the node pools that run the microservices to use the GKE metadata server.

C. Use `gcloud` to grant each Kubernetes ServiceAccount `roles/iam.workloadIdentityUser` on its corresponding IAM service account. Annotate the Kubernetes ServiceAccount with the IAM service account’s email.

**Exam Reasoning Explanation**

Workload Identity Federation gives Pods a way to obtain short-lived credentials. The IAM binding and annotation let each microservice impersonate the specific IAM service account that already holds its API permissions.

**Key Exam Clues**

  * “GKE Standard cluster” means federation must be enabled on the cluster and configured for the relevant node pools.

  * “its designated IAM service account” calls for a separate Kubernetes-to-IAM service account link for each microservice.

  * “without distributing service account keys” calls for short-lived credentials.

**Why This Is Correct**

Workload Identity Federation for GKE supports linking Kubernetes ServiceAccounts to IAM service accounts for impersonation, using both an IAM role binding and a Kubernetes annotation. <https://docs.cloud.google.com/kubernetes-engine/docs/how-to/workload-identity>

Set `iam.gke.io/gcp-service-account` to the intended IAM service account’s email. Reference the corresponding Kubernetes ServiceAccount in the Deployment’s `spec.template.spec.serviceAccountName`. Google Cloud client libraries can then use Application Default Credentials to obtain credentials through the GKE metadata server.

**Why the Other Options Are Not the Best Fit**

  * **B. Violates Requirement.** Workloads using the node service account share its Google Cloud permissions. This setup loses the per-microservice identity boundary.

  * **D. Violates Requirement.** Fetching a JSON key at startup still delivers a reusable credential to the application. The workload also needs an identity to make the initial Secret Manager call.

  * **E. Violates Requirement.** Secret Manager protects stored values, but creating long-lived service account keys adds exposure and rotation work that federation avoids.

**Exam Trap**

Enabling federation provides the authentication mechanism. For IAM service account impersonation, the workload still needs the correct ServiceAccount assignment, IAM binding, and annotation.

**Foundation Concept**

`roles/iam.workloadIdentityUser` authorizes impersonation of an IAM service account. The roles granted to that IAM service account determine which Google Cloud API operations the workload can perform.

**Real-World Connection**

An image-processing service can impersonate an account authorized to read a Cloud Storage bucket, while a reporting service impersonates a different account authorized to query BigQuery. Each Deployment uses its own Kubernetes ServiceAccount.

**Memory Hook**

Enable federation on the cluster. Link each workload to its own IAM identity.

**30-Second Exam Takeaway**

On GKE Standard, enable Workload Identity Federation for the cluster and relevant node pools. When the workload must use a specific IAM service account, grant `roles/iam.workloadIdentityUser`, add the account annotation, and assign the Kubernetes ServiceAccount to the Pods.

**Official References**

  * [Authenticate to Google Cloud APIs from GKE workloads ](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/workload-identity)— Documents federation setup on Standard clusters and node pools, plus the role binding and annotation required for impersonation. 

  * [**About Workload Identity Federation for GKE**](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/workload-identity) — Explains workload-specific IAM access and the permission-sharing risks of using the node service account. 

  * [Best practices for managing service account keys ](https://docs.cloud.google.com/iam/docs/best-practices-for-managing-service-account-keys)— Explains why Google discourages storing service account keys in Secret Manager when a workload already has a usable identity.

---

## Question 78

*Domain 3: Configuring Cloud-Native Applications for Deployment*

Your product team wants a stateless, distributed service on Google Kubernetes Engine (GKE) to add or remove replicas automatically as customer demand changes. The feature goes live in two weeks, so you want to minimize implementation changes.

Load tests show that CPU utilization rises as demand increases. The containers already have CPU requests configured, and the application exports no custom metrics.

What should you do?

- [ ] A. Configure a Vertical Pod Autoscaler to adjust resource requests based on a custom application metric.
- [ ] B. Configure a Horizontal Pod Autoscaler to adjust the Deployment’s replica count based on a custom application metric.
- [ ] C. Configure a Vertical Pod Autoscaler to adjust resource requests based on observed CPU usage.
- [x] D. Configure a Horizontal Pod Autoscaler to adjust the Deployment’s replica count based on average CPU utilization.

### Explanation

**Correct Answer**

D. Configure a Horizontal Pod Autoscaler to adjust the Deployment’s replica count based on average CPU utilization.

**Exam Reasoning Explanation**

The service needs more or fewer replicas as demand changes. The Horizontal Pod Autoscaler (HPA) changes the replica count. CPU utilization already tracks demand for this workload, so the team can use the built-in metric and avoid adding instrumentation before launch.

**Key Exam Clues**

  * “add or remove replicas” calls for horizontal scaling.

  * “CPU utilization rises as demand increases” identifies a suitable scaling signal.

  * “already have CPU requests configured” provides the baseline that HPA uses to calculate CPU utilization.

  * “exports no custom metrics” makes custom-metric scaling additional work.

**Why This Is Correct**

GKE supports autoscaling a Deployment with an HPA that targets average CPU utilization. <https://docs.cloud.google.com/kubernetes-engine/docs/how-to/scaling-apps>

Point the HPA at the Deployment and set the minimum replicas, maximum replicas, and target average CPU utilization. The autoscaler evaluates CPU usage relative to the containers’ CPU requests and adjusts the desired replica count within those bounds.

**Why the Other Options Are Not the Best Fit**

  * **A. Incorrect.** GKE’s Vertical Pod Autoscaler (VPA) recommends or adjusts container CPU and memory resources. A custom application metric is outside its standard scaling model, and it does not change replica count.

  * **B. Technically Possible but Not Best.** HPA can scale on a custom metric. This workload would need to expose that metric and make it available to the autoscaler, adding setup before launch.

  * **C. Different Use Case.** VPA can use observed CPU usage to right-size container resources. The requirement is to increase or decrease the number of replicas.

**Exam Trap**

An HPA CPU target of 60% means average usage relative to the containers’ CPU **requests**. It is independent of the nodes’ overall CPU utilization.

**Foundation Concept**

Horizontal scaling changes the number of Pods. Vertical scaling changes the resources allocated to each Pod. A stateless service can add replicas to share incoming work without moving session state between them.

**Real-World Connection**

A catalog service can keep two replicas during quiet periods and allow its HPA to scale up to six during sustained peaks. The same Deployment and application serve both traffic levels.

**Memory Hook**

HPA changes how many Pods run. VPA changes how much each Pod gets.

**30-Second Exam Takeaway**

When GKE must scale replica count and CPU already tracks demand, use a CPU-based HPA. Set a utilization target and replica bounds using the workload’s existing CPU requests.

**Official References**

  * [Scaling an application ](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/scaling-apps)— Shows how to configure replica bounds and a CPU utilization target for a GKE Deployment. 

  * [Vertical Pod autoscaling ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/verticalpodautoscaler)— Explains how VPA recommends and updates CPU and memory resources. 

  * [Autoscale Pods by using custom or external metrics ](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/autoscale-using-metrics)— Documents how to make custom metrics available to HPA.

---

## Question 79

*Domain 3: Configuring Cloud-Native Applications for Deployment*

Your team is building an ecommerce website where signed-in users can add items to a shopping cart. The website must sign users out after 30 minutes of inactivity. When users sign in again, their carts must still contain the items they added.

How should you store session and cart information following Google Cloud recommended practices?

- [x] A. Store session records in Memorystore for Redis with a 30-minute idle timeout. Store each user’s cart in Firestore under their account ID.
- [ ] B. Store each cart in a Cloud Storage object named after the current session ID.
- [ ] C. Store session records and shopping carts in BigQuery tables.
- [ ] D. Store session records and shopping carts in the application server’s local memory. Enable cookie-based session affinity on a global external Application Load Balancer.

### Explanation

**Correct Answer**

A. Store session records in Memorystore for Redis with a 30-minute idle timeout. Store each user’s cart in Firestore under their account ID.

**Exam Reasoning Explanation**

The login session and the cart have different lifetimes. The application must expire the session after 30 idle minutes and retrieve the same cart when the user signs in again. That requires a session record with an inactivity timer and a cart record tied to the user’s account.

**Key Exam Clues**

  * “after 30 minutes of inactivity” means the timeout resets when the user is active.

  * “When users sign in again” means the application must retrieve the cart across separate login sessions.

  * “their carts must still contain the items they added” calls for persistent cart storage.

**Why This Is Correct**

Memorystore for Redis supports a sliding expiration by letting the application refresh the session key’s 30-minute time to live (TTL) on authenticated activity. <https://redis.io/docs/latest/develop/use-cases/session-store/>

After 30 minutes without activity, the Redis key expires and the application requires the user to sign in again. Firestore keeps the cart under the account ID, so the application can load the same cart after issuing a new session ID.

**Why the Other Options Are Not the Best Fit**

  * **B. Violates Requirement.** A Cloud Storage object can outlast the session, but the new session ID points to a different object name. This design provides no account-based way to find the previous cart.

  * **C. Different Use Case.** BigQuery is designed for analytics. Session checks and cart updates require frequent lookups and updates to individual records.

  * **D. Violates Requirement.** Cookie-based affinity helps route requests to the same backend. If that backend restarts, its in-memory cart data is lost.

**Exam Trap**

A 30-minute TTL set only at sign-in counts from the time the user logged in. Refresh it on authenticated activity to measure idle time.

**Foundation Concept**

A session ID identifies one login session. An account ID identifies the same user across sessions and provides a stable key for retrieving their cart.

**Real-World Connection**

A shopper adds a pair of shoes, leaves for 45 minutes, and returns. The website prompts them to sign in again and then loads the cart with the shoes still in it.

**Memory Hook**

Expire the session. Keep the cart with the account.

**30-Second Exam Takeaway**

Refresh the Redis session TTL on activity to enforce the 30-minute idle timeout. Retrieve the Firestore cart by account ID so it survives a new sign-in.

**Official References**

  * [**Redis session store**](https://redis.io/docs/latest/develop/use-cases/session-store/) — Explains how sliding TTLs expire inactive sessions. 

  * [Firestore data model ](https://docs.cloud.google.com/firestore/native/docs/data-model)— Shows how to use an account identifier as a document key. 

  * [**BigQuery query optimization**](https://docs.cloud.google.com/bigquery/docs/best-practices-performance-compute) — Explains why frequent point updates are a poor fit for an analytical database.

---

## Question 80

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

A web application uploads logs to a Cloud Storage bucket every day. Authenticated users regularly review logs from the most recent 14 days for critical events. An external auditor reviews older logs once a year. Each log must be retained for at least seven years.

Which two actions should you take to meet the retention requirement and minimize storage costs? **(Choose two.)**

- [ ] A. Issue a JSON Web Token (JWT) to each user who needs to read log objects in Coldline storage.
- [x] B. Set a bucket retention period of at least seven years and lock the policy with Bucket Lock.
- [ ] C. Configure an Object Lifecycle Management rule to transition log objects to Nearline storage when they reach 14 days of age.
- [ ] D. Run a scheduled job to change the storage class of log objects to Coldline when they reach 14 days of age.
- [x] E. Configure an Object Lifecycle Management rule to transition log objects to Coldline storage when they reach 14 days of age.

### Explanation

**Correct Answer**

B. Set a bucket retention period of at least seven years and lock the policy with Bucket Lock.

E. Configure an Object Lifecycle Management rule to transition log objects to Coldline storage when they reach 14 days of age.

**Exam Reasoning Explanation**

The seven-year requirement determines when logs may be deleted or replaced. The 14-day window determines when they become eligible for cheaper storage. Bucket Lock enforces retention, and Object Lifecycle Management transitions older logs to Coldline for annual access.

**Key Exam Clues**

  * “the most recent 14 days” identifies the period of frequent access and sets the lifecycle age threshold.

  * “once a year” favors Coldline over Nearline among the choices provided.

  * “at least seven years” calls for a retention policy that prevents early deletion or replacement.

**Why This Is Correct**

Bucket Lock prevents the retention policy from being shortened or removed, and Cloud Storage blocks deletion or replacement until each log object meets the retention period. <https://docs.cloud.google.com/storage/docs/bucket-lock>

An Object Lifecycle Management rule with `age: 14` and a `SetStorageClass` action makes each log eligible for a background transition to Coldline. The transition preserves the object and its retention period. Coldline’s lower at-rest storage cost fits logs that are read annually and kept for years.

**Why the Other Options Are Not the Best Fit**

  * **A. Different Use Case.** A JWT addresses authentication. It leaves both the retention period and the storage class unchanged.

  * **C. Technically Possible but Not Best.** Nearline supports infrequent access, but its higher at-rest storage cost makes it less suitable than Coldline for logs kept for years and read annually.

  * **D. Technically Possible but Not Best.** A scheduled job adds compute and maintenance. A direct, in-place storage-class change rewrites the object, which the retention policy prevents while the object is protected. The managed lifecycle action changes the class without a rewrite.

**Exam Trap**

Coldline’s 90-day minimum storage duration is a billing rule. The locked bucket retention policy is what prevents deletion for seven years.

**Foundation Concept**

A bucket retention policy controls when an object may be deleted or replaced. A lifecycle rule can change the same object’s storage class while it remains protected.

**Real-World Connection**

An operations team checks last week’s logs while investigating an incident. Months later, an auditor reads those same logs from Coldline, and the objects remain protected by the seven-year retention policy.

**Memory Hook**

Lock for seven years. Transition after two weeks.

**30-Second Exam Takeaway**

Use Bucket Lock to enforce the seven-year minimum. Use an age-based lifecycle rule to move logs to Coldline after the two-week review window.

**Official References**

  * [**Bucket Lock**](https://docs.cloud.google.com/storage/docs/bucket-lock) — Explains retention enforcement and what happens when a policy is locked. 

  * [Object Lifecycle Management ](https://docs.cloud.google.com/storage/docs/lifecycle)— Documents age-based transitions and how `SetStorageClass` changes the class without rewriting the object. 

  * [**Cloud Storage classes**](https://docs.cloud.google.com/storage/docs/storage-classes) — Compares Nearline and Coldline by access frequency, storage cost, and minimum storage duration.

---

## Question 81

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your application stores and retrieves objects in a Cloud Storage bucket. To meet a regulatory requirement, each object must remain available for at least seven years from its creation. After an object reaches three years of age, it is accessed less than once a year.

Which actions meet the retention requirement and optimize storage costs? **(Choose two.)**

- [ ] A. Use Cloud Scheduler to invoke a Cloud Run function daily that moves objects older than three years to a separate Archive storage bucket.
- [ ] B. Include each object’s creation time in its name prefix and use IAM Conditions to grant read access for seven years.
- [x] C. Set a seven-year retention policy on the Cloud Storage bucket.
- [ ] D. Enable Object Versioning on the bucket to protect objects from accidental deletion for seven years.
- [x] E. Configure an Object Lifecycle Management rule to transition objects from Standard storage to Archive storage after three years.

### Explanation

**Correct Answer**

C. Set a seven-year retention policy on the Cloud Storage bucket.

E. Configure an Object Lifecycle Management rule to transition objects from Standard storage to Archive storage after three years.

These correspond to **A and D** in the original question.

**Exam Reasoning Explanation**

The seven-year requirement determines how long Cloud Storage must protect each object. The three-year access threshold determines when it makes sense to change the storage class. A bucket retention policy enforces the first requirement, and an age-based lifecycle rule handles the second.

**Key Exam Clues**

  * “at least seven years from its creation” calls for a retention period measured from each object’s creation.

  * “three years of age” gives the lifecycle rule its transition threshold.

  * “less than once a year” matches Archive storage’s intended access pattern.

**Why This Is Correct**

A seven-year bucket retention policy prevents Cloud Storage from deleting or replacing each object before it meets the required retention period. <https://docs.cloud.google.com/storage/docs/bucket-lock>

Object Lifecycle Management can transition Standard objects to Archive in the same bucket without rewriting them. The transition preserves each object’s creation time and retention period. Archive lowers at-rest storage costs for rarely accessed data, with retrieval charges when the application reads it.

**Why the Other Options Are Not the Best Fit**

  * **A. Technically Possible but Not Best.** A scheduled cross-bucket move adds compute and copy operations. Completing the move requires deleting the source object, which the seven-year retention policy prevents at year three.

  * **B. Different Use Case.** IAM Conditions govern when a principal can read an object. A time-limited read grant leaves objects subject to deletion by principals with delete permission.

  * **D. Violates Requirement.** Object Versioning can preserve a noncurrent version after a live object is deleted. That version can still be deleted before seven years unless a retention policy protects it.

**Exam Trap**

A recoverable version can still be deleted. When the scenario specifies a minimum retention period, look for a control that enforces the object’s age before deletion.

**Foundation Concept**

Object age can drive both controls. A lifecycle rule uses it to determine eligibility for a storage class transition. A retention policy uses it to determine eligibility for deletion or replacement.

**Real-World Connection**

An audit file moves to Archive after year three. An auditor can still retrieve it in year five, and the bucket retention policy continues to protect it through year seven.

**Memory Hook**

Retain for seven years. Archive after three.

**30-Second Exam Takeaway**

Set a seven-year bucket retention policy and use Object Lifecycle Management to transition Standard objects to Archive at year three. The objects stay in the same bucket and remain protected for the required period.

**Official References**

  * [Bucket Lock ](https://docs.cloud.google.com/storage/docs/bucket-lock)— Explains how bucket retention protects objects from early deletion and replacement. 

  * **Object Lifecycle Management** — Documents Standard-to-Archive transitions, `SetStorageClass` behavior, and how lifecycle actions apply to versioned objects. <https://docs.cloud.google.com/storage/docs/lifecycle>

  * [Cloud Storage classes ](https://docs.cloud.google.com/storage/docs/storage-classes)— Describes Archive storage for data accessed less than once a year and its storage and access cost trade-offs.

---

## Question 82

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are deploying a web application on Google Cloud. On most days, the application receives no requests. On other days, it experiences large, unpredictable traffic spikes. The application must automatically scale up and down while keeping operating costs low.

What should you do?

- [ ] A. Use Firestore as the database and deploy the application to a GKE Standard cluster.
- [ ] B. Use Cloud SQL as the database and deploy the application to a GKE Autopilot cluster.
- [x] C. Use Firestore as the database and deploy the application to Cloud Run.
- [ ] D. Use Firestore as the database and deploy the application to a Compute Engine managed instance group with autoscaling.

### Explanation

**Correct Answer**

C. Use Firestore as the database and deploy the application to Cloud Run.

**Exam Reasoning Explanation**

The long idle periods make the minimum amount of running infrastructure an important cost factor. Cloud Run can start serving again when a request arrives and add instances as traffic rises. Firestore charges for database operations and stored data without requiring a provisioned database instance.

**Key Exam Clues**

  * “receives no requests” favors a service that can scale to zero during idle periods.

  * “large, unpredictable traffic spikes” calls for scaling in response to actual demand.

  * “keeping operating costs low” applies to both application compute and the database.

**Why This Is Correct**

With the minimum instance count set to zero, Cloud Run can start instances on incoming requests, add instances as demand rises, and scale back to zero when idle. <https://docs.cloud.google.com/run/docs/about-instance-autoscaling>

With request-based billing and zero minimum instances, idle Cloud Run instances incur no compute charge. Firestore charges for operations and stored data, so database storage costs can continue on idle days without a running database instance to pay for.

**Why the Other Options Are Not the Best Fit**

  * **A. Technically Possible but Not Best.** GKE Standard bills for the VMs behind running nodes. An idle web application can still have Pods scheduled on those nodes, so zero requests can still leave billable capacity.

  * **B. Technically Possible but Not Best.** GKE Autopilot can scale the application Pods, but a running Cloud SQL instance still accrues compute charges when the application is idle.

  * **D. Technically Possible but Not Best.** A managed instance group can scale VMs, but CPU-based autoscaling requires a running VM to report utilization. Scaling from zero in response to unpredictable demand requires a signal available while all VMs are stopped.

**Exam Trap**

Autoscaling and scaling to zero are separate capabilities. Check what happens at zero traffic and what starts the first instance when traffic returns.

**Foundation Concept**

Cloud Run can start a container in response to the first request after an idle period. That request may take longer because the container must initialize before serving it.

**Real-World Connection**

An event registration site might sit idle for days and then receive a surge when tickets go on sale. Cloud Run starts instances as requests arrive, while Firestore keeps registrations available between sales windows.

**Memory Hook**

Scale the app to zero. Keep the data in Firestore.

**30-Second Exam Takeaway**

For a web application with long idle periods and unpredictable spikes, choose Cloud Run with zero minimum instances and Firestore. Application compute follows demand, and the database charges for usage and storage.

**Official References**

  * [**Cloud Run instance autoscaling**](https://docs.cloud.google.com/run/docs/about-instance-autoscaling) — Explains request-driven scaling and how services scale to zero when idle. 

  * [**Firestore pricing**](https://cloud.google.com/firestore/pricing) — Lists charges for database operations, storage, and network usage. 

  * [**Cloud SQL pricing**](https://cloud.google.com/sql/pricing) — Describes instance charges that apply while a database instance is running.

---

## Question 83

*Domain 2: Building and Testing Applications*

You are configuring a Cloud Build continuous integration pipeline. It builds an application from source, runs unit and integration tests in separate steps, and pushes the container image to Artifact Registry.

The pipeline uses this Dockerfile:
    
          1. FROM python:3.7-alpine
      2. COPY . /app
      3. WORKDIR /app
      4. RUN pip install -r requirements.txt
      5. CMD [ "gunicorn", "-w 4", "main:app" ]

Builds are taking longer than expected. Assume that the test steps are CPU-bound and can use multiple cores. The pipeline also frequently rebuilds with the same source files and Docker build inputs.

What should you do to decrease build time? (choose two)

- [x] A. Configure Cloud Build to run on a VM with more vCPUs.
- [ ] B. Change the base image to `ubuntu:latest` and install Python 3.7 with a package manager.
- [ ] C. Run a self-managed container registry on a Compute Engine VM in your VPC and push the finished images to it.
- [x] D. Pull a previously built image from Artifact Registry and use it with `--cache-from` in the Docker build step.
- [ ] E. Store the application source in Cloud Storage and use `gsutil` to download it during each build.

### Explanation

**Correct Answer**

A. Configure Cloud Build to run on a VM with more vCPUs.

D. Pull a previously built image from Artifact Registry and use it with `--cache-from` in the Docker build step.

**Exam Reasoning Explanation**

The pipeline spends time executing CPU-bound tests and rebuilding image layers it can sometimes reuse. More vCPUs can shorten the parallel test work. A Docker layer cache can skip repeated image-build steps when their inputs match a previous build.

**Key Exam Clues**

  * “CPU-bound and can use multiple cores” means the tests can benefit from a higher-vCPU worker.

  * “rebuilds with the same source files and Docker build inputs” makes layer reuse possible with the Dockerfile shown.

  * “pushes the container image to Artifact Registry” identifies where later builds can retrieve a prior image.

**Why This Is Correct**

Cloud Build supports higher-vCPU workers, which can shorten CPU-bound steps that use multiple cores. <https://docs.cloud.google.com/build/docs/optimize-builds/increase-vcpu-for-builds>

For the image build, pull an available prior image and pass it to `--cache-from`. Docker can reuse matching layers, including the `pip install` layer when the preceding layers and relevant inputs still match. The separate test steps still execute.

**Why the Other Options Are Not the Best Fit**

  * **B. Different Use Case.** The existing base image already includes Python 3.7. Switching to Ubuntu adds a Python installation step and addresses neither the CPU-bound tests nor layer reuse.

  * **C. Technically Possible but Not Best.** A self-managed registry adds infrastructure to operate. Artifact Registry already stores the images, and the build must import a cache to reuse their layers.

  * **E. Different Use Case.** Downloading source from Cloud Storage changes how Cloud Build receives its input. It leaves the test capacity and Docker layer cache unchanged.

**Exam Trap**

The Dockerfile runs `COPY . /app` **before** `pip install`. A change to a file included in that copy can invalidate the dependency layer even when `requirements.txt` is unchanged. The cache helps most on rebuilds with matching inputs.

**Foundation Concept**

Docker checks cache matches in instruction order. To preserve dependency caching across source-code changes, copy `requirements.txt` and install dependencies before copying the rest of the application.

**Real-World Connection**

A team reruns a previously successful release build for the same commit. The build can reuse layers from the published image while rerunning the unit and integration tests on a higher-vCPU worker.

**Memory Hook**

Add CPU for parallel work. Reuse layers when inputs match.

**30-Second Exam Takeaway**

Use more vCPUs for CPU-bound work that can run in parallel. Use `--cache-from` to reuse matching Docker layers, and check the Dockerfile order to see whether a source change also invalidates dependency installation.

**Official References**

  * [**Increase vCPU for builds**](https://docs.cloud.google.com/build/docs/optimize-builds/increase-vcpu-) — Explains how to select higher-vCPU Cloud Build workers. `for-builds`

  * [Best practices for speeding up builds ](https://docs.cloud.google.com/build/docs/optimize-builds/speeding-up-builds)— Shows how to pull a prior image from Artifact Registry and use it with 

  * [Docker build cache invalidation ](https://docs.docker.com/build/cache/invalidation/)— Explains how changes to copied files invalidate later Dockerfile steps.

---

## Question 84

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your microservices run on Google Kubernetes Engine (GKE) with Istio sidecar proxies. You use Istio `AuthorizationPolicy`, Kubernetes `NetworkPolicy`, and mutual TLS (mTLS) to secure communication between workloads.

A client Pod sends HTTP requests to the same destination Pod on the same TCP port. Requests to some paths succeed, while the destination’s sidecar returns HTTP `403` for other paths. The HTTP method is the same in both cases.

What is the most likely cause?

- [x] A. An Istio `AuthorizationPolicy` denies requests to specific HTTP paths on the destination workload.
- [ ] B. A Kubernetes `NetworkPolicy` denies network traffic between the two Pods.
- [ ] C. The client Pod sends its HTTP requests to the wrong destination TCP port.
- [ ] D. The client sidecar sends plaintext traffic to a destination configured with Istio’s `PERMISSIVE` mTLS mode.

### Explanation

**Correct Answer**

A. An Istio `AuthorizationPolicy` denies requests to specific HTTP paths on the destination workload.

**Exam Reasoning Explanation**

The source, destination, method, and port stay the same. The result changes with the HTTP path, and the sidecar returns an authorization error. Istio’s `AuthorizationPolicy` can make that decision for each request.

**Key Exam Clues**

  * “the same destination Pod on the same TCP port” rules out a different network path or port for the failed requests.

  * “some paths succeed” points to a rule that evaluates the HTTP path.

  * “the destination’s sidecar returns HTTP `403`” points to an authorization decision made by the proxy.

**Why This Is Correct**

Istio’s `AuthorizationPolicy` supports matching HTTP paths in `rules[].to[].operation.paths`. <https://istio.io/latest/docs/reference/config/security/authorization-policy/>

A matching `DENY` rule can reject requests to particular paths. If an `ALLOW` policy applies to the workload, a request can also be denied when it matches none of the applicable allow rules.

**Why the Other Options Are Not the Best Fit**

  * **B. Incorrect.** Kubernetes `NetworkPolicy` controls network traffic by characteristics such as source, destination, protocol, and port. Requests that differ only in HTTP path receive the same network-policy treatment.

  * **C. Incorrect.** A wrong destination port would direct the requests away from the intended listener. Here, the same listener handles successful requests and the sidecar returns `403` for selected paths.

  * **D. Incorrect.** Istio `PERMISSIVE` mode accepts both plaintext and mTLS connections. The connection mode cannot explain why the sidecar denies only certain HTTP paths.

**Exam Trap**

An HTTP `403` from the sidecar shows that the request reached a proxy capable of evaluating HTTP. A path-specific denial points to request authorization.

**Foundation Concept**

mTLS authenticates peers and encrypts the connection. Kubernetes `NetworkPolicy` controls network reachability. Istio `AuthorizationPolicy` can authorize individual HTTP operations by path or method.

**Real-World Connection**

A storefront workload can be allowed to read `/catalog` while the destination sidecar denies its requests to `/admin/config`. Both paths can be served on the same port.

**Memory Hook**

Same Pods, same port, different path? Check Istio authorization rules.

**30-Second Exam Takeaway**

When Istio allows some HTTP paths and returns `403` for others on the same connection target, inspect the destination’s `AuthorizationPolicy` for path-based allow or deny rules.

**Official References**

  * [**Istio Authorization Policy**](https://istio.io/latest/docs/reference/config/security/authorization-policy/) — Documents HTTP path matching and policy evaluation.

  * [Kubernetes Network Policies ](https://kubernetes.io/docs/concepts/services-networking/network-policies/)— Explains network-policy enforcement by network endpoint, protocol, and port.

  * [Istio PeerAuthentication ](https://istio.io/latest/docs/reference/config/security/peer_authentication/)— Documents mTLS modes, including `PERMISSIVE`.

---

## Question 85

*Domain 4: Integrating Applications with Google Cloud Services*

You are preparing to deploy an application to Cloud Run. It currently writes plain-text log records to local files in its application directory. You want the records to appear in Cloud Logging while minimizing the amount of logging code you maintain.

What should you do?

- [ ] A. Serve the log files at `www.mycompany.com/logs`, then manually download them and upload them to Cloud Storage.
- [ ] B. Schedule a daily `cron` job to copy the local log files to Cloud Storage.
- [x] C. Configure the existing application logger to write to standard output (`stdout`) and standard error (`stderr`).
- [ ] D. Add a Cloud Logging client library and use it to write log entries directly to Cloud Logging.

### Explanation

**Correct Answer**

C. Configure the existing application logger to write to standard output (`stdout`) and standard error (`stderr`).

**Exam Reasoning Explanation**

Cloud Run already collects container output. Changing the existing logger’s destination from local files to the standard streams lets the application keep its logging calls and use Cloud Run’s built-in collection.

**Key Exam Clues**

  * “deploy an application to Cloud Run” points to the platform’s integrated container logging.

  * “plain-text log records” means the application can keep emitting text.

  * “minimizing the amount of logging code you maintain” favors configuring the existing logger over adding a direct API integration.

**Why This Is Correct**

Cloud Run automatically collects records written to `stdout` and `stderr` and sends them to Cloud Logging. <https://docs.cloud.google.com/run/docs/logging>

The application can keep its plain-text format. Cloud Logging stores the message in `textPayload` and associates it with the Cloud Run service and revision.

**Why the Other Options Are Not the Best Fit**

  * **A. Violates Requirement.** This adds a download endpoint and a manual workflow. The uploaded files are stored as Cloud Storage objects, so this workflow leaves them outside Cloud Logging.

  * **B. Violates Requirement.** The scheduled job copies files to Cloud Storage. It can also miss logs if the Cloud Run instance stops before the next copy, because its local filesystem is temporary.

  * **D. Technically Possible but Not Best.** A client library can write directly to Cloud Logging, but it adds a dependency and API integration to maintain. The existing logger can use Cloud Run’s built-in collection.

**Exam Trap**

Cloud Run collects logs from supported sources, including the standard streams and files under `/var/log`. Writing to an arbitrary application directory leaves the records local unless another mechanism collects them.

**Foundation Concept**

A container can emit log records through standard streams while the platform handles collection and adds deployment metadata. That lets the same application logger work across environments.

**Real-World Connection**

When an error occurs after a deployment, an operator can filter Logs Explorer by the affected Cloud Run revision and inspect the application’s error message without retrieving files from individual instances.

**Memory Hook**

Write to the standard streams. Cloud Run collects the logs.

**30-Second Exam Takeaway**

For routine Cloud Run application logs, configure the existing logger to use `stdout` and `stderr`. Cloud Run forwards the output to Cloud Logging, and plain-text messages appear in `textPayload`.

**Official References**

  * [**Logging and viewing logs in Cloud Run**](https://docs.cloud.google.com/run/docs/logging) — Documents automatic stream collection, plain-text payloads, and direct client-library logging. 

  * [**Cloud Run container runtime contract**](https://docs.cloud.google.com/run/docs/container-contract) — Explains why local files disappear when a container instance stops.

  * [**View logs routed to Cloud Storage**](https://docs.cloud.google.com/logging/docs/export/storage) — Describes Cloud Storage as a destination for log files routed from Cloud Logging.

---

## Question 86

*Domain 4: Integrating Applications with Google Cloud Services*

Your application runs on a Compute Engine VM that has only an internal IP address. It needs to call the Cloud Storage API without assigning an external IP address to the VM.

What should you do?

- [ ] A. Use VPC Network Peering to connect the VM’s VPC network to another VPC network.
- [x] B. Enable Private Google Access on the subnet that contains the VM.
- [ ] C. Use Shared VPC to place the VM on a subnet in a host project.
- [ ] D. Configure Carrier Peering through a network service provider.

### Explanation

**Correct Answer**

B. Enable Private Google Access on the subnet that contains the VM.

This corresponds to **D** in the original question.

**Exam Reasoning Explanation**

The VM needs to reach a Google API from its internal IP address. Private Google Access provides that connectivity through a setting on the VM’s subnet.

**Key Exam Clues**

  * “only an internal IP address” identifies the VM configuration that Private Google Access supports.

  * “call the Cloud Storage API” identifies a supported Google API as the destination.

**Why This Is Correct**

Private Google Access lets eligible VMs reach supported Google APIs, including Cloud Storage, when enabled on their subnet. <https://docs.cloud.google.com/vpc/docs/configure-private-google-access>

The VM can use its internal IP as the source address. The VPC’s DNS, routes, and egress firewall rules must allow traffic to the chosen API endpoint. The application’s identity still needs permission to perform its Cloud Storage operations.

**Why the Other Options Are Not the Best Fit**

  * **A. Different Use Case.** VPC Network Peering connects two VPC networks so resources can communicate using internal IP addresses. The destination here is the Cloud Storage API.

  * **C. Different Use Case.** Shared VPC lets resources in service projects use subnets in a host project. A VM on a shared subnet can use Private Google Access when that setting is enabled on the subnet.

  * **D. Different Use Case.** Carrier Peering connects an external network to Google through a service provider. The application already runs inside a Google Cloud VPC.

**Exam Trap**

Private Google Access is enabled on the **subnet**. If a VPC has multiple subnets, check the setting on the subnet that actually contains the VM’s network interface.

**Foundation Concept**

The VM’s source IP and the API endpoint’s destination IP serve different purposes. A VM can use an internal source IP to reach a default Google API endpoint over Google’s network even when that endpoint resolves to a publicly routable address.

**Real-World Connection**

A batch-processing VM with only an internal IP can read input objects from Cloud Storage. Private Google Access provides the network path, and the VM’s service account provides the permissions to read the objects.

**Memory Hook**

Internal-only VM calling a Google API? Enable Private Google Access on its subnet.

**30-Second Exam Takeaway**

When a Compute Engine VM with only an internal IP needs to call the Cloud Storage API, enable Private Google Access on its subnet. Confirm endpoint connectivity and grant the application the permissions it needs.

**Official References**

  * [Configure Private Google Access ](https://docs.cloud.google.com/vpc/docs/configure-private-google-access)— Documents subnet configuration and Cloud Storage endpoint connectivity requirements. 

  * [VPC networks ](https://docs.cloud.google.com/vpc/docs/vpc)— Explains how VPC Network Peering connects separate networks and how Shared VPC shares subnets across projects. 

  * [Carrier Peering overview ](https://docs.cloud.google.com/network-connectivity/docs/carrier-peering)— Describes provider-based connectivity from external networks to Google.

---

## Question 87

*Domain 4: Integrating Applications with Google Cloud Services*

A Java application performs well in local tests but runs significantly slower after deployment to a Linux Compute Engine VM. You need to identify where the running application spends its time while making as few changes as possible.

What should you do?

- [ ] A. Open a Cloud Support case describing the performance difference between the local and deployed environments.
- [ ] B. Add timing log statements around selected parts of the application and analyze the entries in Cloud Logging.
- [ ] C. Use Cloud Debugger snapshots to inspect the application’s state at a specific point in execution.
- [x] D. Enable Cloud Profiler for the application and examine its function-level time profiles.

### Explanation

**Correct Answer**

D. Enable Cloud Profiler for the application and examine its function-level time profiles.

**Exam Reasoning Explanation**

The slowdown occurs in the deployed environment. Profiling the application on Compute Engine shows which code paths account for the most execution time under that workload. For Java, the profiler can be enabled through the JVM startup configuration.

**Key Exam Clues**

  * “runs significantly slower after deployment” means the application should be measured where the slowdown occurs.

  * “where the running application spends its time” calls for function-level performance data.

  * “making as few changes as possible” favors a profiler agent over adding timing statements throughout the code.

**Why This Is Correct**

Cloud Profiler’s Java agent can collect CPU and wall-clock profiles from a Compute Engine application when loaded at JVM startup. <https://docs.cloud.google.com/profiler/docs/profiling-java>

Enable the Cloud Profiler API and ensure the agent’s service account can submit profiles. Compare CPU time with wall-clock time to see whether expensive code paths are actively computing or spending much of their time waiting.

**Why the Other Options Are Not the Best Fit**

  * **A. Different Use Case.** A support case can help investigate a suspected platform issue. The local-versus-deployed comparison alone provides no function-level measurements.

  * **B. Technically Possible but Not Best.** Timing logs can measure selected code paths, but they require code changes and cover only the places you instrument.

  * **C. Outdated.** Google shut down Cloud Debugger on May 31, 2023. Its snapshots captured execution state at one point in time, while this diagnosis requires timing data collected over an interval.

**Exam Trap**

A function can have high wall-clock time while consuming little CPU. Check both profiles before treating a slow code path as CPU-bound.

**Foundation Concept**

A sampling profiler estimates where time accumulates across many executions. A function may account for a large share because it runs frequently, because each invocation is costly, or both.

**Real-World Connection**

A profile shows that a cache lookup path accounts for substantial wall-clock time but little CPU time. The team investigates whether requests are waiting on a lock around the cache.

**Memory Hook**

Find where time accumulates with a profile. Check whether the code is computing or waiting.

**30-Second Exam Takeaway**

For a deployed Java application with a slowdown and a minimal-change requirement, load Cloud Profiler at startup. Use CPU and wall-clock profiles to identify the code paths worth investigating first.

**Official References**

  * [**Profiling Java applications**](https://docs.cloud.google.com/profiler/docs/profiling-java) — Documents the Java agent, Compute Engine startup configuration, permissions, and supported profile types. 

  * [Profiling concepts ](https://docs.cloud.google.com/profiler/docs/concepts-profiling)— Explains CPU time, wall-clock time, and how to interpret the difference. 

  * [**Cloud Debugger deprecation**](https://docs.cloud.google.com/stackdriver/docs/deprecations/debugger-deprecation) — Confirms the service shutdown date.

---

## Question 88

*Domain 4: Integrating Applications with Google Cloud Services*

Your ecommerce application runs on Cloud Run and uses Memorystore for Redis to cache session and customer information for checkout. The deployed revision previously connected to Redis through a Serverless VPC Access connector. The VPC denies connector egress to application destinations unless a higher-priority rule allows it.

During a browser sign-in test, the application returns a `502 Bad Gateway` response. The application logs show that its TCP connection to the Redis endpoint timed out.

What caused the Redis connection failure?

- [x] A. An infrastructure update removed the firewall rule allowing connector egress to the Redis IP address and port.
- [ ] B. The connector uses a dedicated subnet with an IP range separate from the Redis endpoint.
- [ ] C. The attached Serverless VPC Access connector is in a different region from the Cloud Run service.
- [ ] D. The Memorystore for Redis instance has only a private IP address.

### Explanation

**Correct Answer**

A. An infrastructure update removed the firewall rule allowing connector egress to the Redis IP address and port.

This corresponds to **C** in the original question. The revised scenario states the egress-deny rule explicitly because it makes the removed exception decisive.

**Exam Reasoning Explanation**

The deployed revision already had a working connector. Once the Redis-specific allow rule was removed, traffic to Redis matched the remaining deny rule. The application could still receive the browser request, but its connection to Redis timed out.

**Key Exam Clues**

  * “previously connected to Redis through a Serverless VPC Access connector” establishes that the deployed revision had a working network path.

  * “unless a higher-priority rule allows it” identifies the firewall exception that made Redis reachable.

  * “its TCP connection to the Redis endpoint timed out” identifies the failing connection behind the browser error.

**Why This Is Correct**

An egress firewall rule that blocks a Memorystore instance’s IP address or port can prevent clients from connecting. <https://docs.cloud.google.com/memorystore/docs/redis/troubleshoot-issues>

The higher-priority allow rule previously let the connector reach the Redis endpoint. Removing that exception leaves the deny rule in effect for new connections to that destination.

**Why the Other Options Are Not the Best Fit**

  * **B. Incorrect.** A Serverless VPC Access connector uses a dedicated subnet. Its address range can differ from the Redis endpoint’s range when the VPC has a route between them.

  * **C. Incorrect.** A Serverless VPC Access connector must be in the same region as the Cloud Run service it serves. A region mismatch would prevent that connector from being attached to the serving revision.

  * **D. Incorrect.** A private IP address is expected for Memorystore for Redis. Cloud Run reaches it through the configured VPC path.

**Exam Trap**

A browser’s `502` response identifies a failed HTTP request. Here, the Redis connection timeout in the application logs is the evidence that points to the dependency’s network path.

**Foundation Concept**

A connector provides a path into the VPC. Firewall rules govern whether traffic can use that path. For VPC firewall rules, a lower numeric priority takes precedence, so a specific allow rule can override a broader deny rule.

**Real-World Connection**

A firewall cleanup removes the exception for the Redis endpoint. Sign-in requests still reach Cloud Run, but session caching fails until the targeted egress rule is restored.

**Memory Hook**

A working connector still needs firewall permission to reach Redis.

**30-Second Exam Takeaway**

When a deployed Cloud Run revision previously reached Redis and new connections now time out, check the connector’s egress rules. In a deny-by-default configuration, removing the Redis-specific allow rule can block the connection.

**Official References**

  * [Troubleshoot Memorystore for Redis issues ](https://docs.cloud.google.com/memorystore/docs/redis/troubleshoot-issues)— Identifies egress firewall rules blocking the Redis IP address or port as a cause of connectivity failures. 

  * [Connect Cloud Run to a VPC with connectors ](https://docs.cloud.google.com/run/docs/configuring/vpc-connectors)— Documents the same-region requirement and dedicated connector subnets. 

  * [**VPC firewall rules**](https://docs.cloud.google.com/firewall/docs/firewalls) — Explains egress rules and how priority determines which rule applies.

---

## Question 89

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your organization is moving a legacy monolithic application to GKE and splitting it into microservices. Application instances on different GKE nodes must read and update the same configuration file. The application uses file locks to coordinate writes.

You want to minimize migration effort and preserve the application’s existing file-access code. What should you do?

- [ ] A. Store the configuration in a ConfigMap and mount it as a file in each Pod.
- [x] B. Provision a Filestore instance and mount its NFS share through a `ReadWriteMany` PersistentVolume.
- [ ] C. Provision a Compute Engine Persistent Disk and mount it as a shared PersistentVolume.
- [ ] D. Create a Cloud Storage bucket and mount it in each container using Cloud Storage FUSE.

### Explanation

**Correct Answer**

B. Provision a Filestore instance and mount its NFS share through a `ReadWriteMany` PersistentVolume.

**Exam Reasoning Explanation**

The application needs a shared, writable filesystem across GKE nodes. Filestore provides a managed NFS share that each instance can mount at the path its existing code uses.

**Key Exam Clues**

  * “on different GKE nodes” means the volume must support read-write mounts from multiple nodes.

  * “read and update the same configuration file” calls for one shared writable file.

  * “uses file locks to coordinate writes” makes filesystem locking a requirement.

**Why This Is Correct**

Filestore provides managed NFS storage that GKE nodes can mount concurrently using a `ReadWriteMany` PersistentVolume. <https://docs.cloud.google.com/kubernetes-engine/docs/concepts/filestore-for-gke>

Use the Filestore CSI driver and mount the share at the application’s existing configuration path. An NFS configuration that supports the application’s file locks lets the instances continue coordinating updates through their existing code.

**Why the Other Options Are Not the Best Fit**

  * **A. Violates Requirement.** Kubernetes mounts ConfigMap contents as read-only files. The application instances need to update the file through the mount.

  * **C. Violates Requirement.** A standard Persistent Disk volume mounted read-write is limited to one node. The application needs writable file access from multiple nodes.

  * **D. Violates Requirement.** Cloud Storage FUSE presents bucket objects through a filesystem mount, but it does not support the file locking this application uses.

**Exam Trap**

`ReadWriteOnce` refers to a single **node**. Multiple Pods on that node can use the volume, but Pods on different nodes need a volume that supports `ReadWriteMany`.

**Foundation Concept**

`ReadWriteMany` allows multiple nodes to mount the same volume for writing. The application’s file locks coordinate updates when multiple instances access the same file.

**Real-World Connection**

During migration, two service instances on different nodes mount the same Filestore share at their existing configuration path. When one instance updates the file, it uses the same locking logic it used before the migration.

**Memory Hook**

Shared writable files across GKE nodes call for Filestore with `ReadWriteMany`.

**30-Second Exam Takeaway**

When a legacy application needs writable access to the same file from Pods on different GKE nodes, use a Filestore NFS share backed by a `ReadWriteMany` PersistentVolume. Mount it at the path the application already expects.

**Official References**

  * [Filestore support for GKE ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/filestore-for-gke)— Explains managed NFS access, `ReadWriteMany` mounts, and the difference from standard Persistent Disk access. 

  * [**Kubernetes volumes**](https://kubernetes.io/docs/concepts/storage/volumes/) — Documents that ConfigMap volumes mount their contents read-only. 

  * [**Cloud Storage FUSE overview**](https://docs.cloud.google.com/storage/docs/cloud-storage-fuse/overview) — Describes filesystem limitations, including the lack of file locking.

---

## Question 90

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your development teams want to build container images using a variety of open source operating systems. You need to check the images for known Common Vulnerabilities and Exposures (CVEs) when they are published. Teams should be able to keep their existing development and publishing workflows. Use managed services where possible.

What should you do?

- [ ] A. Review Cloud Build output in Cloud Monitoring to identify vulnerable package versions.
- [ ] B. Run a custom CVE scan of the application source code in Cloud Run after each code check-in.
- [ ] C. Allow only commercially supported base images in the development environment.
- [x] D. Enable the Container Scanning API to automatically scan images when they are pushed to Artifact Registry.

### Explanation

**Correct Answer**

D. Enable the Container Scanning API to automatically scan images when they are pushed to Artifact Registry.

**Exam Reasoning Explanation**

The requirement is to inspect the published image, including packages inherited from its base operating system. Artifact Analysis scans the built image after it reaches Artifact Registry, so teams can keep publishing through their existing pipelines.

**Key Exam Clues**

  * “a variety of open source operating systems” calls for scanning the OS packages in each supported image.

  * “when they are published” identifies the image push as the trigger.

  * “existing development and publishing workflows” favors scanning in the registry over building a separate scanner triggered by code check-ins.

**Why This Is Correct**

Enabling the Container Scanning API lets Artifact Analysis automatically scan newly pushed images in Artifact Registry Docker repositories where scanning is enabled.

<https://docs.cloud.google.com/artifact-analysis/docs/enable-automatic-scanning>

The service inspects supported packages in the finished image and records findings against that image. Developers can review the results after publishing without adding a scan step to each build.

**Why the Other Options Are Not the Best Fit**

  * **A. Different Use Case.** Monitoring build output can surface information the build already reports. Identifying CVEs in the finished image requires a scanner that inspects the installed packages.

  * **B. Violates Requirement.** A source-code scan runs at check-in and examines a different artifact. It can miss vulnerable OS packages introduced later by the base image or build steps.

  * **C. Violates Requirement.** Requiring commercial support restricts base-image choices. Supported images can still contain vulnerable packages and need to be scanned.

**Exam Trap**

The **Container Scanning API** enables automatic scans. Enabling it also enables the **Container Analysis API** , which stores and retrieves the vulnerability metadata.

**Foundation Concept**

Artifact Analysis identifies an image by its digest, which represents its contents. Adding a tag to an existing digest leaves the contents unchanged and does not trigger a new scan.

**Real-World Connection**

A team pushes an updated Debian-based image. Artifact Analysis flags a known CVE in a package inherited from the base image, giving the team a specific dependency to update.

**Memory Hook**

Push the image. Scan its packages.

**30-Second Exam Takeaway**

For managed CVE scanning at publication, enable the Container Scanning API and publish container images to an Artifact Registry repository with scanning enabled. The scan checks packages in the finished image, including supported OS packages.

**Official References**

  * [Enable or disable automatic scanning ](https://docs.cloud.google.com/artifact-analysis/docs/enable-automatic-scanning)— Explains the Container Scanning API, repository settings, and the metadata API it enables. 

  * [Container scanning overview ](https://docs.cloud.google.com/artifact-analysis/docs/container-scanning-overview)— Describes automatic package scanning, digest-based detection, and vulnerability findings. 

  * [**View build security insights**](https://docs.cloud.google.com/build/docs/view-build-security-insights) — Explains how Cloud Build displays vulnerability findings generated by Artifact Analysis.

---

## Question 91

*Domain 4: Integrating Applications with Google Cloud Services*

Your authentication and audit services currently run on the same Compute Engine VM. To handle a large increase in audit traffic, you plan to move them into separate VM pools and use Pub/Sub to deliver audit events from the authentication service to the audit service.

All audit workers perform the same processing. Each worker must initiate message retrieval and cap the number of unacknowledged messages it holds during a burst.

How should you configure Pub/Sub so the system scales efficiently?

- [ ] A. Create one topic per authentication VM and one push subscription per topic.
- [x] B. Create one shared topic and one pull subscription for the audit VM pool.
- [ ] C. Create one shared topic and one push subscription for the audit VM pool.
- [ ] D. Create one shared topic and a separate pull subscription for each audit VM.
- [ ] E. Create one topic per authentication VM and one pull subscription per topic.

### Explanation

**Correct Answer**

B. Create one shared topic and one pull subscription for the audit VM pool.

**Exam Reasoning Explanation**

All authentication VMs can publish to the same topic. The audit VMs share one subscription, so adding workers increases the pool’s ability to drain the same backlog. Pull delivery lets each worker manage how much work it accepts at a time.

**Key Exam Clues**

  * “All audit workers perform the same processing” favors one shared subscription that distributes work across the pool.

  * “Each worker must initiate message retrieval” calls for a pull subscription.

  * “cap the number of unacknowledged messages” calls for subscriber-side flow control.

**Why This Is Correct**

Pub/Sub distributes messages across subscribers that share one subscription, so additional audit VMs can process more messages from the same backlog. <https://docs.cloud.google.com/pubsub/docs/pubsub-basics>

Each VM can use a high-level Pub/Sub client with StreamingPull and set a limit on outstanding messages. The worker stops accepting more work when it reaches its configured limit and resumes as it acknowledges completed messages.

**Why the Other Options Are Not the Best Fit**

  * **A. Violates Requirement.** Push delivery is initiated by Pub/Sub. A topic and subscription per authentication VM also tie messaging configuration to the publisher pool’s size.

  * **C. Violates Requirement.** One push subscription can deliver through a load-balanced HTTPS endpoint, but Pub/Sub initiates delivery and manages the delivery rate. The audit workers need to initiate retrieval themselves.

  * **D. Technically Possible but Not Best.** Each subscription receives its own copy of the events. Adding an audit VM would add another copy of the workload instead of sharing the existing backlog.

  * **E. Technically Possible but Not Best.** Pull supports worker-controlled retrieval, but one topic and subscription per authentication VM create separate backlogs for events that all require the same processing.

**Exam Trap**

Adding workers to one subscription distributes work. Adding subscriptions to one topic gives each subscription its own copy of the events.

**Foundation Concept**

Work sharing across subscribers still uses at-least-once delivery by default. An audit worker can use a stable event ID to handle redelivery without creating a second audit record.

**Real-World Connection**

A spike in sign-ins grows the audit backlog. The team adds audit VMs that connect to the existing pull subscription. The authentication VMs keep publishing to the same topic.

**Memory Hook**

One event stream, one shared pull subscription, many workers.

**30-Second Exam Takeaway**

Use one topic for the authentication publishers and one pull subscription for the audit pool. Scale consumption by adding workers to that subscription, and use client-side flow control to limit each worker’s outstanding messages.

**Official References**

  * [Overview of the Pub/Sub service ](https://docs.cloud.google.com/pubsub/docs/pubsub-basics)— Explains how a shared subscription distributes messages and how separate subscriptions receive copies. 

  * [Choose a subscription type ](https://docs.cloud.google.com/pubsub/docs/subscriber)— Compares pull and push delivery, throughput, and flow control. 

  * [**Best practices to subscribe to a Pub/Sub topic**](https://docs.cloud.google.com/pubsub/docs/subscribe-best-practices) — Documents outstanding-message limits and handling of redeliveries.

---

## Question 92

*Domain 4: Integrating Applications with Google Cloud Services*

Your application runs on Cloud Run with a service account attached. It is written in a language that lacks Google Cloud Client Libraries, so it calls Google Cloud APIs directly over REST. The APIs require OAuth 2.0 access tokens, and the requests must use the attached service account’s identity.

What should you do?

- [ ] A. Set `GOOGLE_APPLICATION_CREDENTIALS` to an API key associated with the service account.
- [ ] B. Bundle a standard API key with the application and send it in the `Authorization` header.
- [x] C. Retrieve an OAuth 2.0 access token from the metadata server and send it as a bearer token in the `Authorization` header.
- [ ] D. Run `gcloud auth application-default print-access-token` at startup, save its output to a file, and set `GOOGLE_APPLICATION_CREDENTIALS` to that file’s path.

### Explanation

**Correct Answer**

C. Retrieve an OAuth 2.0 access token from the metadata server and send it as a bearer token in the `Authorization` header.

**Exam Reasoning Explanation**

Cloud Run already has the service identity the application needs. Because the application makes its own REST requests, it must retrieve an access token for that identity and attach the token to its API calls.

**Key Exam Clues**

  * “lacks Google Cloud Client Libraries” means the application must handle token retrieval and request headers itself.

  * “with a service account attached” identifies the identity available through the metadata server.

  * “require OAuth 2.0 access tokens” identifies the credential the REST APIs expect.

**Why This Is Correct**

The Cloud Run metadata server issues OAuth 2.0 access tokens for the service account attached to the running service. <https://docs.cloud.google.com/run/docs/securing/service-identity>

Request a token from the default service account’s metadata endpoint with the `Metadata-Flavor: Google` header. Read the returned `access_token` and send it to the Google Cloud API as `Authorization: Bearer ACCESS_TOKEN`.

**Why the Other Options Are Not the Best Fit**

  * **A. Incorrect.** `GOOGLE_APPLICATION_CREDENTIALS` expects the path to a supported credential JSON file. An API key string is invalid as its value.

  * **B. Incorrect.** A standard API key associates a request with a project for billing and quota. The REST calls in this scenario require a bearer token that identifies the service account.

  * **D. Incorrect.** The command prints an access token. Saving that output creates a file containing a token string, while Application Default Credentials expects a supported credential JSON file.

**Exam Trap**

An access token is short-lived. A REST client that fetches its own token also needs to obtain a fresh one before the cached token expires.

**Foundation Concept**

The access token identifies the attached service account. IAM then evaluates whether that account has permission to perform the requested API operation.

**Real-World Connection**

A Cloud Run service written in a language without a Pub/Sub client library can publish over REST. It gets a token from the metadata server and sends it with the publish request. The attached service account needs permission to publish to the topic.

**Memory Hook**

Get the token from metadata. Send it as a bearer token.

**30-Second Exam Takeaway**

For direct Google Cloud REST calls from Cloud Run, retrieve an OAuth 2.0 access token for the attached service account from the metadata server. Send it in the `Authorization` header and refresh it before expiry.

**Official References**

  * [**Cloud Run service identity**](https://docs.cloud.google.com/run/docs/securing/service-identity) — Shows how to fetch an access token from the metadata server and authenticate a REST request with it. 

  * [How Application Default Credentials works ](https://docs.cloud.google.com/docs/authentication/application-default-credentials)— Explains what `GOOGLE_APPLICATION_CREDENTIALS` points to and how ADC uses attached service accounts. 

  * [Manage API keys ](https://docs.cloud.google.com/docs/authentication/api-keys)— Describes what standard API keys identify and how they differ from service-account-bound authorization keys.

---

## Question 93

*Domain 4: Integrating Applications with Google Cloud Services*

You are building a web application on Cloud Run that creates a file in the signed-in user’s Google Drive. The application must support personal Google Accounts and Google Workspace accounts from different organizations.

How should the application obtain authorization to call the Google Drive API?

- [ ] A. Use a service account to generate a signed JSON Web Token (JWT) with the `https://www.googleapis.com/auth/drive.file` scope.
- [x] B. Use a web application OAuth client ID and request the `https://www.googleapis.com/auth/drive.file` scope to obtain an access token for each consenting user.
- [ ] C. Configure an OAuth client ID with domain-wide delegated authority for a Google Workspace organization.
- [ ] D. Use a service account with domain-wide delegation to impersonate the application’s users.

### Explanation

**Correct Answer**

B. Use a web application OAuth client ID and request the `https://www.googleapis.com/auth/drive.file` scope to obtain an access token for each consenting user.

**Exam Reasoning Explanation**

The application acts on behalf of the person whose Drive will receive the file. The web-server OAuth flow lets each user grant that access. The `drive.file` scope gives the application the permission it needs to create a file.

**Key Exam Clues**

  * “the signed-in user’s Google Drive” means the API request must act on behalf of that user.

  * “personal Google Accounts and Google Workspace accounts from different organizations” calls for user authorization across domains.

  * “creates a file” makes the narrower `drive.file` scope sufficient.

**Why This Is Correct**

Google’s web-server OAuth flow lets the Cloud Run backend exchange an authorization code for an access token after the user grants consent. <https://developers.google.com/identity/protocols/oauth2/web-server>

  * Configure the OAuth app for an External audience and request the <https://www.googleapis.com/auth/drive.file> scope. Use the resulting user access token to call the Drive API and create the file. This scope also allows access to files that the app created or that the user explicitly opens or shares with it.

**Why the Other Options Are Not the Best Fit**

  * **A. Incorrect.** That JWT requests credentials for the service account itself. The `drive.file` scope limits what those credentials can do as that identity. It does not authorize access on behalf of the signed-in user.

  * **C. Different Use Case.** A domain-wide grant for an OAuth client is scoped to the Workspace organization whose administrator authorized it. The application serves users beyond any one organization.

  * **D. Different Use Case.** Service-account impersonation requires an administrator grant for each participating Workspace organization. Personal Google Accounts have no Workspace administrator to make that grant.

**Exam Trap**

An OAuth app configured for an Internal audience is limited to its organization. Choose an External audience for users across domains. Workspace administrators can still restrict which apps their users can authorize.

**Foundation Concept**

The OAuth client ID identifies the application. The user’s access token represents their authorization, and the scope limits which Drive operations and files the application can access.

**Real-World Connection**

A report generator lets a personal Gmail user and a Workspace user each save a report to their own Drive. Each person authorizes the app, and the backend creates the file using that person’s token.

**Memory Hook**

For a file in the user’s Drive, use the user’s token with `drive.file`.

**30-Second Exam Takeaway**

Use a web application OAuth client and the authorization code flow for access across personal and Workspace accounts. Request `drive.file`, then use each consenting user’s access token to create the file in their Drive.

**Official References**

  * [OAuth 2.0 for web server applications ](https://developers.google.com/identity/protocols/oauth2/web-server)— Explains user authorization, authorization-code exchange, and organization-specific audience restrictions. 

  * [**Choose Google Drive API scopes**](https://developers.google.com/workspace/drive/api/guides/api-specific-auth) — Documents what `drive.file` permits and how it limits access to individual files. 

  * [OAuth 2.0 for server-to-server applications ](https://developers.google.com/identity/protocols/oauth2/service-account)— Explains service-account credentials, JWTs, and the Workspace administrator grant required for domain-wide delegation.

---

## Question 94

*Domain 4: Integrating Applications with Google Cloud Services*

Your team runs a mobile web application where users worldwide vote on popular topics. Each topic can receive a very high number of votes during a 30-minute voting window. You need to capture votes as they arrive, count them separately for each topic and window, and retain the individual votes for future analysis and reporting.

What should you do?

- [x] A. Publish votes to Pub/Sub. Use Dataflow to write individual votes and window totals to BigQuery, and report the results in Data Studio.
- [ ] B. Store votes in Memorystore. Use Cloud Run functions to write vote totals to BigQuery, and report the results in Data Studio.
- [ ] C. Publish votes to Pub/Sub. Use Cloud Run functions to write individual votes and totals to Cloud Storage, and report the results in Data Studio.
- [ ] D. Authenticate users with Firebase and write votes to Firestore. Export the votes to CSV and import them into Google Sheets for reporting.

### Explanation

**Correct Answer**

A. Publish votes to Pub/Sub. Use Dataflow to write individual votes and window totals to BigQuery, and report the results in Data Studio.

**Exam Reasoning Explanation**

Pub/Sub absorbs bursts of incoming votes while Dataflow processes the stream and calculates counts by topic and window. BigQuery keeps both the individual votes for future analysis and the totals for reporting.

**Key Exam Clues**

  * “a very high number of votes” calls for decoupling ingestion from processing so the pipeline can handle bursts.

  * “separately for each topic and window” requires grouping by topic and applying 30-minute time windows.

  * “retain the individual votes” means the pipeline must preserve the raw events as well as the counts.

**Why This Is Correct**

Dataflow can read events from Pub/Sub, aggregate them by key in fixed time windows, and write the results to BigQuery. <https://docs.cloud.google.com/dataflow/docs/guides/pubsub-bigquery-performance>

Use each vote’s event timestamp to assign it to a 30-minute window and its topic ID to group it. Write the individual votes to one BigQuery table and the window totals to another. Data Studio can query the totals for dashboards while analysts retain access to the underlying votes.

**Why the Other Options Are Not the Best Fit**

  * **B. Violates Requirement.** The pipeline writes only totals to BigQuery. It leaves the individual votes in Memorystore, with no durable analytical record of those votes in the proposed design.

  * **C. Technically Possible but Not Best.** Cloud Run functions can consume Pub/Sub events and write files, but this approach requires custom state and coordination to produce correct window totals across concurrent invocations.

  * **D. Technically Possible but Not Best.** Firestore can store individual votes, but the CSV export and Sheets import form a batch reporting workflow. The proposed design leaves per-topic window aggregation to a separate step.

**Exam Trap**

During a burst, a vote can arrive at the processor after its voting window closes. Use the vote’s event timestamp to assign it to the correct window.

**Foundation Concept**

Fixed windows divide a stream into nonoverlapping intervals. A watermark estimates when the events for a window have arrived. An allowed-lateness policy determines how long the pipeline can accept delayed events into that window.

**Real-World Connection**

A vote cast two seconds before the window closes is processed a few seconds later. With an appropriate late-data policy, Dataflow can count it in the window in which it was cast. Analysts can later verify the total against individual votes in BigQuery.

**Memory Hook**

Pub/Sub receives the votes. Dataflow counts by window. BigQuery keeps both.

**30-Second Exam Takeaway**

For high-volume voting with time-based totals, ingest through Pub/Sub and aggregate by topic in 30-minute Dataflow windows. Store individual votes and totals in BigQuery, then use Data Studio for reporting.

**Official References**

  * [**Pub/Sub to BigQuery pipelines**](https://docs.cloud.google.com/dataflow/docs/guides/pubsub-bigquery-performance) — Documents Dataflow streaming pipelines that group events by key and time window before writing to BigQuery. 

  * [Dataflow streaming pipelines ](https://docs.cloud.google.com/dataflow/docs/concepts/streaming-pipelines)— Explains fixed windows, watermarks, and late data. 

  * [Analyze BigQuery data with Data Studio ](https://docs.cloud.google.com/bigquery/docs/visualize-looker-studio)— Shows how to use BigQuery data for dashboards and reports.

---

## Question 95

*Domain 2: Building and Testing Applications*

A Cloud Build trigger tests changes pushed to the Git repository for your Node.js Cloud Run function. Each build deploys a uniquely named test function, invokes it to check the response, and then deletes it.

When the invocation test fails, Cloud Build skips the deletion step. You need cleanup to run even when the test fails, while still reporting the build as failed.

What should you do?

- [x] A. Save the invocation status and response to a file in `/workspace` and exit the test step with code `0`. Delete the test function, then validate the saved result in a final step that fails the build if the test did not pass.
- [ ] B. Move the deletion step before the step that invokes the test function.
- [ ] C. Export the test outcome as an environment variable named `result` and exit the test step with code `0`. Delete the test function, then read `result` in the final step.
- [ ] D. Set `waitFor` on the deletion step to make the invocation test an explicit prerequisite.

### Explanation

**Correct Answer**

A. Save the invocation status and response to a file in `/workspace` and exit the test step with code `0`. Delete the test function, then validate the saved result in a final step that fails the build if the test did not pass.

**Exam Reasoning Explanation**

The build needs to preserve the test outcome and report it after cleanup. Save the outcome in the shared workspace, let the deletion step run, and use the final step to report success or failure.

**Key Exam Clues**

  * “uniquely named test function” identifies the temporary resource each build needs to remove.

  * “When the invocation test fails, Cloud Build skips the deletion step” points to the default behavior of sequential build steps.

  * “still reporting the build as failed” requires a final check of the saved test outcome.

**Why This Is Correct**

Cloud Build mounts `/workspace` in each build step, allowing a later step to read a result file written by an earlier one. <https://docs.cloud.google.com/build/docs/configuring-builds/pass-data-between-steps>

Capture both the invocation status and response, then return `0` after saving them so the deletion step can run. After cleanup, the final step exits with a nonzero code if the invocation failed, the response was unexpected, or the result file is missing.

**Why the Other Options Are Not the Best Fit**

  * **B. Violates Requirement.** Deleting the function first removes the endpoint the test needs to invoke.

  * **C. Incorrect.** Each build step runs in its own container. An environment variable exported inside the test step is unavailable to the final step.

  * **D. Incorrect.** `waitFor` specifies build dependencies. Making the test an explicit prerequisite still leaves cleanup dependent on the test step’s success.

**Exam Trap**

Returning `0` from the invocation step lets the build proceed to cleanup. The final validation step must still turn a saved test failure into a failed build.

**Foundation Concept**

Cloud Build steps have isolated process environments. Files in the shared `/workspace` volume persist across steps in the same build, making it suitable for passing test outcomes.

**Real-World Connection**

A test function returns an incorrect response during a commit build. The pipeline saves the response, deletes the temporary function, and marks the build failed during final validation.

**Memory Hook**

Save the result. Clean up. Then report the failure.

**30-Second Exam Takeaway**

When a test failure would skip Cloud Build cleanup, save the result in `/workspace` and let the test step exit successfully. Delete the temporary resource, then validate the saved result and set the final build status.

**Official References**

  * [**Passing data between build steps**](https://docs.cloud.google.com/build/docs/configuring-builds/pass-data-between-steps) — Explains container isolation and how `/workspace` preserves files across steps. 

  * [**Configuring the order of build steps**](https://docs.cloud.google.com/build/docs/configuring-builds/configure-build-step-order) — Describes `waitFor` and how sequential steps depend on earlier steps completing successfully. 

  * [**View build results**](https://docs.cloud.google.com/build/docs/view-build-results) — Explains how step failures affect the overall Cloud Build status.

---

## Question 96

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are exposing a PHP application as a public API on Google Cloud. Requests from API clients arrive at an existing Cloud Load Balancing frontend. Before forwarding requests to the PHP application, you need to authenticate callers, enforce usage quotas, and report metrics by API consumer.

![Diagram: a computer sends requests to Cloud Load Balancing, then to an empty box, then to a PHP application](assets/img/gpcde/e6q96-api-architecture.jpg)

Which service should you place between the load balancer and the PHP application?

- [ ] A. Cloud Run
- [ ] B. GKE Ingress for Application Load Balancers
- [x] C. Cloud Endpoints
- [ ] D. Identity-Aware Proxy

### Explanation

**Correct Answer**

**C. Cloud Endpoints**

**Exam Reasoning Explanation**

The load balancer already routes inbound traffic. The missing service must apply API policies before requests reach the PHP application and report usage by consumer. Cloud Endpoints supplies these capabilities through its Extensible Service Proxy V2 (ESPv2). 

**Key Exam Clues**

  * **“Existing Cloud Load Balancing frontend”** establishes that traffic routing is already in place.

  * **“Authenticate callers”** requires the component to validate the credentials configured for the API.

  * **“Enforce usage quotas”** and **“report metrics by API consumer”** point to API management.

**Why This Is Correct**

Cloud Endpoints uses ESPv2 to authenticate API requests, enforce configured policies, and report telemetry. Google documents placing a load balancer in front of ESPv2. <https://docs.cloud.google.com/endpoints/docs/openapi/architecture-overview>

For an OpenAPI service, ESPv2 can validate a caller’s JWT. An API key identifies the caller’s Google Cloud consumer project for quota accounting and usage reporting. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** Cloud Run can host the PHP application or an ESPv2 proxy. The quota policies and consumer-level reporting come from Cloud Endpoints.

  * **Option B — Different Use Case.** GKE Ingress provisions an Application Load Balancer and configures routing to Kubernetes services. It addresses traffic routing, which the existing frontend already provides. 

  * **Option D — Different Use Case.** Identity-Aware Proxy authenticates users and applies IAM-based access controls. Consumer quotas and API usage reporting call for an API management service. 

**Exam Trap**

Cloud Run can host ESPv2, and Identity-Aware Proxy can authenticate callers. The deciding requirement is that a single component must handle authentication, consumer quotas, and usage reporting.

**Foundation Concept**

The load balancer routes traffic. The API proxy applies policies and records usage. The PHP application handles business logic.

**Real-World Connection**

A company exposing a PHP order API to partners can validate their JWTs at ESPv2, apply quotas using their consumer project API keys, and review traffic and errors by partner project.

**Memory Hook**

Route with the load balancer. Apply API policies with Cloud Endpoints.

**30-Second Exam Takeaway**

When a public API already has a load balancer and needs caller authentication, consumer quotas, and usage metrics, place Cloud Endpoints with ESPv2 between the frontend and the backend.

**Official References**

  * [**Google Cloud — Architectural overview of Cloud Endpoints**](https://docs.cloud.google.com/endpoints/docs/openapi/architecture-overview) — Covers ESPv2 placement, authentication, and telemetry.

  * [**Google Cloud — About Cloud Endpoints quotas**](https://docs.cloud.google.com/endpoints/docs/openapi/quotas-overview) — Describes quota enforcement by consumer project. 

  * [Google Cloud — Monitoring your API —](https://docs.cloud.google.com/endpoints/docs/openapi/monitoring-your-api) Explains how to view usage metrics and filter them by consumer project.

---

## Question 97

*Domain 3: Configuring Cloud-Native Applications for Deployment*

You run a web application on a GKE Standard cluster. Cloud Monitoring shows that the workload’s CPU utilization rises and falls with demand throughout the day. The application containers already have CPU requests configured.

You want to use the existing CPU utilization metric to adjust the number of application Pods automatically and have GKE adjust node capacity as needed. What should you do?

- [x] A. Enable GKE Cluster Autoscaler on the node pool and configure a Horizontal Pod Autoscaler (HPA) that targets the workload’s CPU utilization.
- [ ] B. Enable CPU-based autoscaling directly on the node pool’s managed instance group (MIG) and use a Vertical Pod Autoscaler (VPA) to adjust the workload’s CPU requests.
- [ ] C. Enable GKE Cluster Autoscaler on the node pool and configure an HPA that targets a custom workload metric.
- [ ] D. Enable CPU-based autoscaling directly on the node pool’s MIG and specify minimum and maximum node counts.

### Explanation

**Correct Answer**

A. Enable GKE Cluster Autoscaler on the node pool and configure a Horizontal Pod Autoscaler (HPA) that targets the workload’s CPU utilization.

**Exam Reasoning Explanation**

The HPA adjusts how many Pods the application needs as CPU utilization changes. GKE Cluster Autoscaler adjusts the number of nodes available to run those Pods.

**Key Exam Clues**

  * “CPU utilization rises and falls with demand” identifies the workload metric to use for replica scaling.

  * “CPU requests configured” gives the HPA the baseline for calculating percentage utilization.

  * “adjust node capacity as needed” calls for GKE Cluster Autoscaler on the node pool.

**Why This Is Correct**

The HPA can adjust a Deployment’s replica count to maintain a target average CPU utilization across its Pods. <https://docs.cloud.google.com/kubernetes-engine/docs/how-to/horizontal-pod-autoscaling>

If the additional Pods cannot fit on existing nodes, GKE Cluster Autoscaler can add nodes up to the node pool’s maximum. When demand falls and the remaining Pods can fit on fewer nodes, it can remove nodes down to the configured minimum.

**Why the Other Options Are Not the Best Fit**

  * **B. Violates Requirement.** A VPA adjusts CPU and memory requests for individual Pods. The workload needs its **replica count** to change. GKE also recommends letting its Cluster Autoscaler manage the node pool’s underlying MIG.

  * **C. Technically Possible but Not Best.** A custom metric can drive an HPA when another signal better reflects demand. Here, the existing CPU utilization metric already provides the desired signal.

  * **D. Violates Requirement.** Direct MIG autoscaling changes the number of VMs. The application still needs an HPA to change its replica count, and GKE recommends managing node scaling through Cluster Autoscaler.

**Exam Trap**

A spike on the cluster CPU chart is not the direct trigger for GKE Cluster Autoscaler. For scale-up, it checks for Pods that are pending because their resource requests cannot fit on existing nodes.

**Foundation Concept**

CPU utilization for an HPA percentage target is measured against the Pod’s CPU request. For example, a Pod using `350m` against a `500m` request is at 70% utilization.

**Real-World Connection**

During an afternoon traffic spike, the HPA adds web Pods. If the new replicas exceed available capacity, GKE adds a node. After traffic subsides, the HPA reduces replicas and GKE can remove the spare node if the remaining Pods fit elsewhere.

**Memory Hook**

HPA scales replicas. Cluster Autoscaler scales nodes.

**30-Second Exam Takeaway**

Use a CPU-based HPA to adjust the web workload’s replica count. Enable GKE Cluster Autoscaler on its node pool so node capacity follows the Pods’ scheduling needs.

**Official References**

  * [**Configuring horizontal Pod autoscaling**](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/horizontal-pod-autoscaling) — Documents CPU utilization targets, CPU requests, and replica bounds. 

  * [About GKE cluster autoscaling ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/cluster-autoscaler)— Explains node scale-up, scale-down, and why GKE recommends against enabling Compute Engine autoscaling on the underlying MIG. 

  * [**Vertical Pod autoscaling**](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/verticalpodautoscaler) — Describes how VPA recommends or adjusts container CPU and memory requests.

---

## Question 98

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your organization is almost finished migrating its on-premises data center to Google Cloud. The deadline is approaching, and you discover a web API on a server scheduled for decommissioning. You need to modernize and migrate the API.

The modernized service must meet these requirements:

  * Scale automatically during traffic spikes at the end of each month.

  * Continue to run on Python 3.x.

  * Let developers deploy new versions quickly as the code changes.

You want to minimize migration effort, hosting costs, and ongoing operations. What should you do?

- [ ] A. Deploy the modernized API on a single `n1-standard-1` Compute Engine VM.
- [ ] B. Modernize the API and deploy it to the App Engine flexible environment.
- [x] C. Modernize the API and deploy it as a Cloud Run service.
- [ ] D. Rewrite the API to run in a container and deploy it to GKE.

### Explanation

**Correct Answer**

C. Modernize the API and deploy it as a Cloud Run service.

**Exam Reasoning Explanation**

Cloud Run handles both sides of the requirement. It adds instances when month-end traffic rises, and it gives developers a direct path from Python source code to a deployed revision. The team can make the migration deadline with fewer infrastructure components to manage.

**Key Exam Clues**

  * “traffic spikes at the end of each month” calls for automatic scaling as request volume changes.

  * “Python 3.x” fits a supported Python runtime for Cloud Run source deployment.

  * “deploy new versions quickly” favors a repeatable source-to-deployment workflow.

  * “minimize migration effort, hosting costs, and ongoing operations” favors managed compute that can release idle capacity.

**Why This Is Correct**

Cloud Run adjusts the number of container instances as demand changes and can scale to zero when idle if the service’s minimum instance count is zero.

<https://docs.cloud.google.com/run/docs/about-instance-autoscaling>

Developers can deploy supported Python source using Google Cloud buildpacks and Cloud Build. Cloud Run creates a new revision on deployment, so code releases and scaling are handled independently.

**Why the Other Options Are Not the Best Fit**

  * **A. Violates Requirement.** The single VM has fixed capacity. Compute Engine autoscaling requires a managed instance group, which this option does not configure.

  * **B. Technically Possible but Not Best.** App Engine flexible supports Python and automatic scaling, but its configured autoscaling minimum is at least one instance. That adds a baseline compute cost between peaks.

  * **D. Technically Possible but Not Best.** GKE can autoscale the workload, but the proposed rewrite and Kubernetes deployment and scaling configuration add work under a tight deadline.

**Exam Trap**

Several platforms offer autoscaling. Check how far each can scale down between peaks and what the team must configure to deploy a new version.

**Foundation Concept**

Cloud Run deploys code as an immutable revision. Autoscaling changes the number of running instances of a revision as traffic changes. Deploying a code update creates a new revision.

**Real-World Connection**

A team deploys a Python API fix just before monthly close. Cloud Run serves the new revision and adds capacity as requests increase during the close.

**Memory Hook**

Cloud Run revisions handle releases. Autoscaling handles traffic peaks.

**30-Second Exam Takeaway**

For a Python web API with a tight migration deadline, frequent releases, and periodic traffic spikes, use Cloud Run. Deploy from source and let the service scale with incoming requests.

**Official References**

  * [Cloud Run instance autoscaling ](https://docs.cloud.google.com/run/docs/about-instance-autoscaling)— Explains how Cloud Run handles traffic spikes and scales to zero when idle. 

  * [Deploy Cloud Run services from source code ](https://docs.cloud.google.com/run/docs/deploying-source-code)— Describes how buildpacks and Cloud Build build and deploy a service revision from source.

  * [App Engine flexible configuration ](https://docs.cloud.google.com/appengine/docs/flexible/reference/app-yaml)— Documents automatic scaling and the minimum instance setting.

---

## Question 99

*Domain 4: Integrating Applications with Google Cloud Services*

Your Java application runs on Cloud Run. Its exception messages appear in Cloud Logging as single-line text containing the exception type and message. The corresponding exceptions do not appear in Error Reporting.

What should you do to have Error Reporting detect and group these exceptions automatically?

- [x] A. Configure the application logger to write each exception’s full Java stack trace to `stderr` in a single log entry.
- [ ] B. Verify that the logs are routed to a Cloud Logging bucket in the same region as the Cloud Run service.
- [ ] C. Print each exception object to standard output with `System.out.println(exception)`.
- [ ] D. Bundle the Cloud Monitoring client library with the Java application.

### Explanation

**Correct Answer**

A. Configure the application logger to write each exception’s full Java stack trace to `stderr` in a single log entry.

This refines original option **C** by specifying what the application must write to `stderr`.

**Exam Reasoning Explanation**

The application’s logs already reach Cloud Logging. The missing information is the stack trace, which Error Reporting can recognize and use to group repeated exceptions.

**Key Exam Clues**

  * “appear in Cloud Logging” confirms the logs are being collected.

  * “single-line text containing the exception type and message” indicates that the current entries lack stack frames.

  * “detect and group these exceptions automatically” points to emitting a supported error log format.

**Why This Is Correct**

On Cloud Run, Error Reporting can automatically detect supported stack traces written to either `stdout` or `stderr`. <https://docs.cloud.google.com/error-reporting/docs/setup/cloud-run>

One way to preserve the full trace is to emit a single JSON log record to `stderr` with the Java stack trace in its `message` field. Cloud Run collects the record, and Error Reporting can recognize the trace as an error event.

**Why the Other Options Are Not the Best Fit**

  * **B. Different Use Case.** Checking the bucket region addresses log routing. These entries already reach Cloud Logging, and their content lacks the stack frames needed for this approach.

  * **C. Incorrect.** `System.out.println(exception)` normally prints the exception’s short description. Standard output supports automatic detection when the log entry contains a recognizable stack trace.

  * **D. Different Use Case.** The Cloud Monitoring client library is for working with metrics. Bundling it leaves the application’s exception log format unchanged.

**Exam Trap**

Either standard stream can carry an error that Error Reporting recognizes. Check the content of the log entry, especially whether it contains a complete stack trace.

**Foundation Concept**

Each logged exception is an occurrence. Error Reporting groups similar occurrences so you can investigate a recurring failure as one issue.

**Real-World Connection**

A checkout service starts logging full stack traces for a recurring Java exception. Error Reporting groups the failures, and the team can inspect the call path from the error group.

**Memory Hook**

Log the stack trace so Error Reporting can group the failure.

**30-Second Exam Takeaway**

If Java exception messages reach Cloud Logging but are missing from Error Reporting, emit each complete stack trace in a supported log entry. Cloud Run collects stack traces from both `stdout` and `stderr`.

**Official References**

  * [Setting up Error Reporting on Cloud Run ](https://docs.cloud.google.com/error-reporting/docs/setup/cloud-run)— Confirms automatic stack-trace detection from both standard streams. 

  * [Format a log entry to report error events ](https://docs.cloud.google.com/error-reporting/docs/formatting-error-messages)— Documents supported stack-trace fields and error-event formats. 

  * [Java Throwable API ](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/Throwable.html)— Explains what the exception’s short description contains and what `printStackTrace()` emits.

---

## Question 100

*Domain 4: Integrating Applications with Google Cloud Services*

Your team captures audit activity in Cloud Logging. Several independent processes need to analyze new audit entries in near real time. Each process performs a different analysis and must receive its own copy of every matching entry.

What should you do?

- [ ] A. Build an application that repeatedly calls the Cloud Logging API to retrieve new audit entries for each analysis process.
- [ ] B. Create a Cloud Logging sink to Cloud Storage and have each analysis process read the exported log files.
- [x] C. Create a Cloud Logging sink to one Pub/Sub topic and give each analysis process its own subscription to that topic.
- [ ] D. Deploy a Cloud Run function that reads audit entries from the Cloud Logging API and forwards them to Managed Service for Apache Spark (Dataproc).

### Explanation

**Correct Answer**

C. Create a Cloud Logging sink to one Pub/Sub topic and give each analysis process its own subscription to that topic.

**Exam Reasoning Explanation**

Cloud Logging can route new audit entries to Pub/Sub in near real time. Each subscription receives its own copy of the published entries, so every analysis process can consume the same stream independently.

**Key Exam Clues**

  * “new audit entries in near real time” calls for continuous routing as logs arrive.

  * “each process performs a different analysis” means the processes need separate delivery state.

  * “its own copy of every matching entry” requires a subscription per analysis process.

**Why This Is Correct**

Google recommends routing logs to Pub/Sub for continuous retrieval and processing. <https://docs.cloud.google.com/logging/docs/reference/api-overview>

Configure the sink to match the audit entries you need and grant its writer identity permission to publish to the topic. Each analysis process consumes and acknowledges messages independently on its own subscription.

**Why the Other Options Are Not the Best Fit**

  * **A. Technically Possible but Not Best.** Polling the Logging API requires tracking read progress and handling entries that arrive out of order. Frequent retrieval can also consume the Logging API’s read quota.

  * **B. Violates Requirement.** Cloud Storage sinks export log entries in hourly batches. That delay makes the design unsuitable for near-real-time analysis.

  * **D. Technically Possible but Not Best.** A function adds a custom retrieval and forwarding step. The analysis pipeline remains dependent on code that reads from the Logging API.

**Exam Trap**

Multiple consumers sharing one subscription divide the work. Separate subscriptions give each analysis process its own copy of the stream.

**Foundation Concept**

Pub/Sub tracks acknowledgments and backlog per subscription. If one analysis process falls behind, the others can continue consuming and acknowledging messages on their own subscriptions.

**Real-World Connection**

A security detector examines audit entries for unusual IAM changes while a compliance process records the same entries for review. Each consumes the shared topic through its own subscription.

**Memory Hook**

One log sink, one topic, one subscription per independent analysis.

**30-Second Exam Takeaway**

Route matching audit entries from Cloud Logging to Pub/Sub for near-real-time processing. Give each analysis process its own subscription so every process receives the full set of matching entries.

**Official References**

  * [Cloud Logging API overview ](https://docs.cloud.google.com/logging/docs/reference/api-overview)— Recommends Pub/Sub sinks for continuous retrieval and explains the limitations of polling the Logging API.

  * [Overview of the Pub/Sub service —](https://docs.cloud.google.com/pubsub/docs/pubsub-basics) Explains how separate subscriptions receive copies of the same events. 

  * [Route logs to supported destinations ](https://docs.cloud.google.com/logging/docs/export/configure_export_v2)— Documents sink filters, writer permissions, and the hourly processing of Cloud Storage exports.

---

## Question 101

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your flower-ordering application runs on GKE behind Cloud Load Balancing. The **Order Service** accepts customer orders, the **Order Fulfillment Service** processes them, and the **Notification Service** tells customers when their orders are fulfilled.

The Order Service must respond promptly after accepting an order. The services must process work asynchronously, retain order information, and be able to retry a handoff if the receiving service is temporarily unavailable.

How should you design the request flow?

- [ ] A. Have Order Service call Order Fulfillment Service directly. After processing an order, have Order Fulfillment Service call Notification Service directly.
- [x] B. Publish new orders to a Pub/Sub topic for Order Fulfillment Service. Have that service save fulfillment results in Firestore and publish completion events to a separate Pub/Sub topic for Notification Service.
- [ ] C. Have Order Service write new orders to a Cloud Storage bucket for Order Fulfillment Service. Have fulfillment write results to Cloud Storage for Notification Service.
- [ ] D. Have Order Service store new orders in Firestore for Order Fulfillment Service. Have fulfillment store results in Firestore for Notification Service.

### Explanation

**Correct Answer**

**B. Publish new orders to a Pub/Sub topic for Order Fulfillment Service. Have that service save fulfillment results in Firestore and publish completion events to a separate Pub/Sub topic for Notification Service.**

**Exam Reasoning Explanation**

Order Service can return an acceptance response after Pub/Sub confirms publication. Order Fulfillment Service processes the message independently, saves the result in Firestore, and publishes a completion event. Notification Service consumes that event when it is ready. Each handoff has its own subscription, so a temporary outage in one service need not block the others. 

**Key Exam Clues**

  * **“Respond promptly after accepting an order”** means downstream processing can continue after the customer receives a response.

  * **“Process work asynchronously”** points to a messaging layer between the services.

  * **“Retry a handoff”** calls for message acknowledgment and redelivery.

  * **“Retain order information”** calls for a database that keeps order state after messages are processed.

**Why This Is Correct**

Pub/Sub stores published messages and uses subscriber acknowledgments to track processing. It can redeliver unacknowledged messages within the configured retention period. <https://docs.cloud.google.com/pubsub/docs/pubsub-basics>

Use one topic and subscription for orders awaiting fulfillment and another pair for fulfillment completion events. Firestore holds the durable order state. Pub/Sub delivers messages at least once by default, so handlers should use the order ID to avoid repeating fulfillment or sending duplicate notifications when a message is redelivered. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** Direct calls make each handoff depend on the next service being reachable. The design provides no durable backlog for work that must be retried.

  * **Option C — Different Use Case.** Cloud Storage can retain order files and emit object notifications, but the buckets alone do not provide a worker’s message acknowledgment and redelivery flow. 

  * **Option D — Different Use Case.** Firestore can persist order state, but using documents alone for both handoffs leaves the services responsible for detecting pending work, coordinating workers, and implementing retries.

**Exam Trap**

Saving an order and delivering that order to a worker solve different problems. The database preserves state. The messaging service tracks delivery and retries.

**Foundation Concept**

A Pub/Sub topic represents a stream of events, and a subscription tracks delivery to a consumer. Separate topics let fulfillment and notification process their own events at different rates.

**Real-World Connection**

When a florist completes an order, the fulfillment service can save the new status and a pending notification event in the same Firestore transaction. A retrying publisher can then deliver that event even if the service restarts between saving the status and publishing.

**Memory Hook**

Use Pub/Sub to hand off work. Use Firestore to keep order state.

**30-Second Exam Takeaway**

For a fast order API with asynchronous, retryable downstream work, publish separate order-created and fulfillment-completed events through Pub/Sub. Persist order state in Firestore and make consumers safe to retry.

**Official References**

  * [**Google Cloud — Overview of the Pub/Sub service**](https://docs.cloud.google.com/pubsub/docs/pubsub-basics) — Explains message storage, acknowledgments, and redelivery. 

  * [Google Cloud — Pub/Sub subscription overview ](https://docs.cloud.google.com/pubsub/docs/subscription-overview)— Describes subscription behavior and at-least-once delivery. 

  * [**Google Cloud — Firestore overview**](https://docs.cloud.google.com/firestore/native/docs/overview) — Describes persistent document storage and transaction support.

---

## Question 102

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your multiplayer game is popular in the United States, and your company plans to expand it to other regions. A new feature will let players trade points across regions. The game’s MySQL database runs on a single Compute Engine VM that is approaching its capacity limits.

You need a database that can update both players’ balances in one transaction, keep committed balances consistent across regions, and provide high availability across those regions. Which database should you choose?

- [ ] A. BigQuery
- [ ] B. Cloud SQL for MySQL
- [ ] C. Bigtable
- [x] D. Spanner

### Explanation

**Correct Answer**

D. Spanner

This corresponds to **C** in the original question.

**Exam Reasoning Explanation**

A point trade must debit one player and credit the other as one operation. Because players can trade across regions, the database also needs to provide a consistent view of committed balances wherever the players connect. A multi-region Spanner configuration meets both requirements.

**Key Exam Clues**

  * “trade points across regions” identifies a transactional workload with geographically distributed users.

  * “update both players’ balances in one transaction” requires atomic updates across account records.

  * “keep committed balances consistent across regions” calls for strong consistency across regional replicas.

  * “high availability across those regions” calls for a multi-region database configuration.

**Why This Is Correct**

A multi-region Spanner configuration replicates data across regions and provides externally consistent transactions. <https://docs.cloud.google.com/spanner/docs/instance-configurations>

Use a single read-write transaction to check the sender’s balance, debit the sender, and credit the recipient. Both updates commit together. The multi-region configuration provides cross-region redundancy while preserving the consistency guarantee.

**Why the Other Options Are Not the Best Fit**

  * **A. Different Use Case.** BigQuery is designed for analytics. The game needs an operational database that checks and updates account balances on every trade.

  * **B. Violates Requirement.** Cloud SQL for MySQL supports transactions and synchronous high availability across zones within one region. Its cross-region replicas can lag the primary.

  * **C. Violates Requirement.** Bigtable mutations are atomic within a single row. A point trade must atomically update two players’ account records.

**Exam Trap**

A replica in another region can improve availability while still lagging the primary. Check the consistency guarantee and the failover design separately.

**Foundation Concept**

Atomicity makes the debit and credit succeed or fail together. External consistency also preserves the real-time order of committed transactions as observed by clients.

**Real-World Connection**

A player in the United States sends 100 points to a player in another region. Once the trade commits, a strong read of either account reflects the completed transfer.

**Memory Hook**

Global point trades need atomic transfers and consistent balances.

**30-Second Exam Takeaway**

Choose multi-region Spanner when an operational workload needs atomic updates across records, strong consistency across regions, and regional redundancy. Put both sides of each point trade in one read-write transaction.

**Official References**

  * [Spanner instance configurations ](https://docs.cloud.google.com/spanner/docs/instance-configurations)— Documents multi-region replication, availability, and external consistency. 

  * [Cloud SQL disaster recovery ](https://docs.cloud.google.com/sql/docs/mysql/intro-to-cloud-sql-disaster-recovery)— Explains cross-region replica promotion and the implications of replication lag. 

  * [Bigtable routing and transactions ](https://docs.cloud.google.com/bigtable/docs/routing)— Documents the single-row boundary for atomic updates.

---

## Question 103

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your Cloud Run application handles a high volume of production traffic. You want to release new features quickly while limiting how many requests are affected if a release introduces a regression. Full-scale load testing for every release is too expensive.

Which approach should you take?

- [ ] A. Load-test the application in the local development environment before deploying the new revision.
- [x] B. Use Cloud Run traffic splitting to send a small share of production requests to the new revision. Gradually increase its share as it proves healthy.
- [ ] C. Deploy and smoke-test the new revision, then route all production traffic to it at once.
- [ ] D. Schedule weekly load tests against the production application.

### Explanation

**Correct Answer**

B. Use Cloud Run traffic splitting to send a small share of production requests to the new revision. Gradually increase its share as it proves healthy.

**Exam Reasoning Explanation**

A canary rollout lets the team evaluate the new revision with real production traffic while the stable revision continues serving most requests. The team can advance the rollout as soon as the new revision’s metrics support it.

**Key Exam Clues**

  * “a high volume of production traffic” makes a small traffic share useful for early validation.

  * “limiting how many requests are affected” calls for controlling the initial production exposure.

  * “too expensive” favors using a small share of existing traffic over generating a full-scale test workload for every release.

**Why This Is Correct**

Cloud Run can split traffic by percentage between revisions and increase the new revision’s share once its performance is satisfactory. <https://docs.cloud.google.com/run/docs/rollouts-rollbacks-traffic-migration>

Start with a small percentage and compare error rates and request latency with the stable revision. Increase the percentage if the new revision remains healthy. If a regression appears, route traffic back to the stable revision.

**Why the Other Options Are Not the Best Fit**

  * **A. Technically Possible but Not Best.** Local load testing can reveal code-level bottlenecks, but it uses a different runtime environment and leaves the initial production exposure unmanaged.

  * **C. Technically Possible but Not Best.** Smoke tests verify basic functionality. The subsequent cutover still exposes all production requests to the new revision at once.

  * **D. Violates Requirement.** Recurring production load tests add the testing cost the team wants to avoid. A weekly schedule also leaves individual releases without a staged rollout.

**Exam Trap**

A successful smoke test shows that critical paths work under the test conditions. The initial traffic allocation determines how many production requests are exposed if a regression appears after release.

**Foundation Concept**

Deploying a Cloud Run revision and assigning traffic to it are separate actions. You can update the traffic allocation between existing revisions to advance or roll back a release.

**Real-World Connection**

A team routes 5% of requests to a new checkout revision. When its error rate and latency stay within expectations, the team increases the share to 25% before completing the rollout.

**Memory Hook**

Start with a small traffic share. Promote when the revision is healthy.

**30-Second Exam Takeaway**

For a high-traffic Cloud Run service, use a canary rollout to limit initial exposure. Monitor the new revision, increase its share in stages, and return traffic to the stable revision if a regression appears.

**Official References**

  * [**Cloud Run rollbacks, gradual rollouts, and traffic migration**](https://docs.cloud.google.com/run/docs/rollouts-rollbacks-traffic-migration) — Shows how to assign a small share of traffic to a revision and increase it after validation. 

  * [**Cloud Run monitoring**](https://docs.cloud.google.com/run/docs/monitoring) — Lists service metrics, including request count and latency, for evaluating a rollout. 

  * [Canary deployments to Cloud Run ](https://docs.cloud.google.com/deploy/docs/deployment-strategies/canary/cloud-run)— Describes staged traffic allocation between a stable revision and a new revision.

---

## Question 104

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your website currently runs on Compute Engine. The marketing team wants to compare conversion rates for three landing-page designs. Each design is available as a deployable container image, and your existing analytics can attribute conversions to the design shown.

You need to serve all three designs through one website endpoint without changing the application code. What should you do?

- [ ] A. Deploy each design as a separate HTTP Cloud Run function.
- [ ] B. Deploy the designs as three revisions of one Cloud Run service and route all traffic to the latest revision.
- [x] C. Deploy the designs as three revisions of one Cloud Run service and configure a traffic split across the revisions.
- [ ] D. Deploy the website as a Cloud Run function and add code to select a design for each request.

### Explanation

**Correct Answer**

C. Deploy the designs as three revisions of one Cloud Run service and configure a traffic split across the revisions.

**Exam Reasoning Explanation**

Each existing build can run as a separate revision of the same service. Cloud Run’s traffic configuration determines which revision serves an incoming request, so the website code does not need to select a design.

**Key Exam Clues**

  * “compare conversion rates for three landing-page designs” requires all three designs to receive traffic during the experiment.

  * “through one website endpoint” favors revisions of a single Cloud Run service.

  * “without changing the application code” calls for traffic routing at the service level.

**Why This Is Correct**

Cloud Run lets you assign traffic percentages to multiple revisions of the same service, with the percentages adding up to 100%. <https://docs.cloud.google.com/run/docs/rollouts-rollbacks-traffic-migration>

Deploy one image per revision and configure an initial split such as 34%, 33%, and 33%. The existing analytics can then compare conversions per visit for each design.

**Why the Other Options Are Not the Best Fit**

  * **A. Technically Possible but Not Best.** Three separately deployed functions have separate endpoints. This option would still need a shared router to distribute visitors among them.

  * **B. Violates Requirement.** All traffic goes to the latest revision, leaving the other two designs without production visits for the comparison.

  * **D. Violates Requirement.** Selecting designs in the function requires adding application code.

**Exam Trap**

Creating three revisions makes all three available for routing. Each revision needs a nonzero traffic allocation to participate in the experiment through the shared service endpoint.

**Foundation Concept**

Traffic weights control exposure. Conversion rates measure outcomes relative to exposure, so compare conversions per visit for each design rather than raw conversion totals.

**Real-World Connection**

Marketing runs three signup pages at the same time. Each page receives a share of incoming traffic, and the analytics report shows the percentage of visitors who signed up after seeing each design.

**Memory Hook**

One Cloud Run service, three revisions, one traffic split.

**30-Second Exam Takeaway**

When three existing designs need to share one endpoint, deploy them as revisions of the same Cloud Run service. Set traffic weights in Cloud Run and use existing analytics to compare conversion rates by design.

**Official References**

  * [Cloud Run traffic migration ](https://docs.cloud.google.com/run/docs/rollouts-rollbacks-traffic-migration)— Shows how to assign traffic percentages across three revisions of one service. 

  * [**Manage Cloud Run revisions**](https://docs.cloud.google.com/run/docs/managing-revisions) — Explains how deployments create revisions and how each revision can receive all, some, or none of the service traffic.

---

## Question 105

*Domain 4: Integrating Applications with Google Cloud Services*

Your team uses Cloud Run to process events from Pub/Sub. Every message must be written to a Cloud Storage object and recorded in a BigQuery table. Cloud Run must perform both writes, and you want to minimize the number of resources your team operates.

Which architecture should you implement?

- [ ] A. Use one topic and one push subscription that delivers each message directly to two Cloud Run services, one for each destination.
- [ ] B. Use two topics, one per destination. Give each topic a push subscription and a Cloud Run service that writes to its destination.
- [ ] C. Use one topic with two push subscriptions. Have each subscription invoke a separate Cloud Run service that writes to one destination.
- [x] D. Use one topic and one push subscription to invoke one Cloud Run service. Have the service write each message to BigQuery and then to Cloud Storage.

### Explanation

**Correct Answer**

D. Use one topic and one push subscription to invoke one Cloud Run service. Have the service write each message to BigQuery and then to Cloud Storage.

**Exam Reasoning Explanation**

One Cloud Run handler can complete both writes for each Pub/Sub delivery. This meets the two-destination requirement with one topic, one subscription, and one service to operate.

**Key Exam Clues**

  * “Every message must be written” means the handler must complete both destination writes for each event.

  * “Cloud Run must perform both writes” keeps the processing in a Cloud Run handler.

  * “minimize the number of resources” favors a single service and subscription.

**Why This Is Correct**

A Pub/Sub push subscription delivers each message as an HTTPS request to its configured endpoint and treats a successful HTTP response as acknowledgment. <https://docs.cloud.google.com/pubsub/docs/push>

Point the subscription at one Cloud Run service. Have the service write to BigQuery and Cloud Storage, then return a success response such as `204` only after both writes succeed.

**Why the Other Options Are Not the Best Fit**

  * **A. Incorrect.** A push subscription has one configured endpoint. Direct delivery of every message to two service endpoints requires separate subscriptions.

  * **B. Technically Possible but Not Best.** Publishing the same event to two topics adds a publishing path, a subscription, and a service to manage.

  * **C. Technically Possible but Not Best.** Pub/Sub can fan out the message to two subscriptions, giving each destination its own delivery and retry path. That design uses an extra subscription and service.

**Exam Trap**

One push subscription delivers to one endpoint. If that endpoint needs to write to two destinations, the handler can perform both writes before acknowledging delivery.

**Foundation Concept**

A push acknowledgment covers the whole message. If the first write succeeds and the second fails, Pub/Sub can redeliver the message. Make both writes idempotent so repeating the handler does not create duplicates.

**Real-World Connection**

BigQuery accepts a record, but the Cloud Storage write times out. The service returns an error so Pub/Sub can retry. On redelivery, the handler can safely repeat the BigQuery operation and complete the Cloud Storage write.

**Memory Hook**

One push endpoint, two writes, then acknowledge.

**30-Second Exam Takeaway**

When one Cloud Run service can handle both destinations, use one topic and one push subscription. Acknowledge only after both writes succeed, and make the writes safe to retry.

**Official References**

  * [**Pub/Sub push subscriptions**](https://docs.cloud.google.com/pubsub/docs/push) — Describes endpoint delivery, acknowledgment, and redelivery. 

  * [**Overview of the Pub/Sub service**](https://docs.cloud.google.com/pubsub/docs/pubsub-basics) — Explains how multiple subscriptions provide independent copies of each message. 

  * [Use Pub/Sub with Cloud Run ](https://docs.cloud.google.com/run/docs/tutorials/pubsub)— Shows how to configure an authenticated push subscription for a Cloud Run service.

---
