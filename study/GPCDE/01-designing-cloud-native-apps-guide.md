# Domain 1 Study Guide — Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications

> Condensed from the 168-question bank in [`01-designing-cloud-native-apps.md`](01-designing-cloud-native-apps.md). This domain is about 32% of the exam and covers exam guide sections 1.1 (high-performing applications and APIs), 1.2 (secure applications) and 1.3 (storing and accessing data). Citations look like (Exam N · QM). Many scenarios repeat across exams with new wording, so look for the paired citations.

---

## 1. Choosing a compute platform and packaging containers

### Key facts
- **Cloud Run** is the default answer for a **stateless HTTP or gRPC service** with bursty or unpredictable traffic. It adds instances as requests arrive, **scales to zero** when idle, and with request-based billing you pay only while requests are handled (Exam 3 · Q13).
- Days without traffic, then sudden spikes, low cost → **Cloud Run + Firestore**. Firestore bills per operation and storage, with no database instance running all day (Exam 2 · Q23), (Exam 6 · Q82). Cloud SQL loses here because its instance bills around the clock; an autoscaling MIG or GKE cluster keeps paying for idle nodes.
- Cloud Run runs **any container**, so a C++ service with custom libraries is built with **Cloud Build** from a Dockerfile and deployed as a **Cloud Run service**. The managed Cloud Run functions runtimes don't take arbitrary native libraries, and GKE Standard or a Container-Optimized OS VM means more infrastructure to maintain (Exam 6 · Q43).
- An app already containerized, with no dependency on the VM's operating system → **Cloud Run** is the least operational work; GKE Autopilot still means running Kubernetes objects (Exam 5 · Q43).
- **Cloud Run is built on Knative.** Moving an on-prem Knative Serving app to a fully managed runtime while keeping revisions and gradual traffic shifting → **Cloud Run** (Exam 3 · Q31).
- The same stateless services must autoscale **both in Google Cloud and on-premises VMware** → GKE clusters in both places as a **GKE Enterprise fleet** with **Knative serving** (formerly Cloud Run for Anthos) for request-driven autoscaling. Plain Deployments don't autoscale on requests, and self-run Istio adds work (Exam 3 · Q20).
- **Long-lived gRPC streams** (an IVR backend, 1–30 minute calls, spikes on paydays) → a **Cloud Run service** with the request timeout raised above the 5-minute default (maximum 60 minutes). Cloud Run functions are request/response functions, not gRPC servers (Exam 4 · Q22), (Exam 6 · Q61).
- A gRPC API that hands work to downstream services asynchronously → **Cloud Run + Pub/Sub**, not VMs or GKE with self-managed Kafka (Exam 5 · Q49).
- Modernizing a **Python 3** web API before a data-center exit, with month-end spikes and frequent releases: if Cloud Run is offered, pick **Cloud Run** (source deploy, scale to zero) (Exam 6 · Q98). If it isn't, **App Engine standard** gives the same benefits; App Engine flexible keeps at least one instance running and costs money while idle (Exam 3 · Q33).
- **Static website** (HTML, CSS, JS, images) with minimal setup → upload it to a **Cloud Storage bucket** and serve it from there. No VM, App Engine app or Pod needed (Exam 1 · Q20).
- **Faster Cloud Run scale-out:** cold starts slow down when each new instance queries a database at startup. Data that is fixed for the life of a release (non-sensitive config, small reference data) belongs **in the container image** (Exam 3 · Q17).
- **Containerizing a Java app** that already builds with Maven → add **Jib** to the build. It builds the image without a Dockerfile and pushes it to **Artifact Registry**, and the same build is reused for every release. Migrate to Containers is for lifting a VM when you don't have a clean build (Exam 3 · Q34).
- **Versioned, auditable infrastructure + Google-managed pipeline + serverless app** → keep app code and **Terraform** in Git, have **Cloud Build** apply Terraform and then deploy to a serverless target (here Cloud Run functions). `gcloud` scripts aren't versioned IaC, self-run Jenkins isn't Google-managed, and a container on a VM isn't serverless (Exam 2 · Q43).

### Comparison

| Platform | Scales to zero | Ops work | Pick it when | Source |
|---|---|---|---|---|
| Cloud Run service | Yes | Lowest | Stateless HTTP/gRPC container, bursty traffic, Knative migration, long gRPC streams | (Exam 3 · Q13), (Exam 3 · Q31), (Exam 4 · Q22) |
| Cloud Run functions | Yes | Lowest | Small event or HTTP handlers in a supported language runtime | (Exam 2 · Q43) |
| App Engine standard | Yes | Low | Supported language runtime, no OS changes, Cloud Run not offered | (Exam 3 · Q33) |
| App Engine flexible | No | Medium | Rarely best: always keeps instances running | (Exam 3 · Q33), (Exam 6 · Q98) |
| GKE Autopilot / Standard | No (nodes) | Medium–high | You need Kubernetes features, multi-tenant clusters, a mesh, hybrid fleets | (Exam 3 · Q20), (Exam 5 · Q43) |
| Compute Engine / MIG | No | Highest | OS-level control, legacy VM software | (Exam 3 · Q13) |
| Cloud Storage bucket | n/a | None | Purely static websites | (Exam 1 · Q20) |

### Decision rules
- "Stateless" + "unpredictable" or "idle for days" + "minimize cost" → **Cloud Run** (with **Firestore** if a database is in the option) (Exam 2 · Q23), (Exam 6 · Q82), (Exam 3 · Q13).
- "Knative" in the stem → **Cloud Run**; "Knative + on-prem VMware" → **GKE Enterprise fleet + Knative serving** (Exam 3 · Q31), (Exam 3 · Q20).
- Custom native libraries in the container → **Cloud Build + Cloud Run service**, not functions (Exam 6 · Q43).
- Maven/Gradle Java project → **Jib** (Exam 3 · Q34).
- Slow cold starts that load fixed data → **bake it into the image** (Exam 3 · Q17).

### Traps
- "Return the response, then keep working in the background" is an anti-pattern on Cloud Run with request-based billing: CPU is throttled after the response. Killing instances on errors doesn't speed up scale-out either (Exam 3 · Q17).
- Fetching the startup data and caching it still pays the database round trip on every cold start (Exam 3 · Q17).
- A single `n1-standard-1` VM can't autoscale; rewriting for GKE is the most effort (Exam 3 · Q33), (Exam 6 · Q98).
- GKE cluster autoscaling or an autoscaling MIG still pays for idle nodes or VMs (Exam 3 · Q13).

---

## 2. Geography, high availability and data replication

### Key facts
- **Zonal** resources (a VM, a zonal persistent disk, a zonal GKE control plane) fail with their zone. **Regional** resources replicate across zones in one region. **Multi-region** resources span regions.
- A zone outage took the **Kubernetes API** down → use a **regional GKE cluster**: the control plane is replicated across zones, and nodes are spread across zones. A zonal cluster with nodes in several zones still has a single-zone control plane (Exam 3 · Q22).
- **Data residency per market**: deploy a Cloud Run service **and** a regional bucket **in each market** and keep reads in-region. A bucket in the `ASIA` multi-region doesn't keep data in one market, and reading a remote bucket from Singapore pays cross-region transfer (Exam 4 · Q5).
- **Spanner 99.999% + low read latency worldwide** → a **multi-region instance configuration that spans continents** (`nam-eur-asia1`). `nam3` is multi-region but North America only. Replication comes from the **instance configuration**, not from node count (Exam 1 · Q8).
- **Cross-region transactions with consistent balances** (players trading points between regions) → **Spanner** with a multi-region configuration. Cloud SQL is regional, Bigtable has no multi-row transactions, BigQuery is analytics (Exam 6 · Q102).
- **Bigtable**: an app profile with **single-cluster routing** needs manual failover. Switch the app profile to **multi-cluster routing** for automatic failover between clusters (Exam 5 · Q52). Bigtable replication between clusters is **eventually consistent**.
- **Globally served static content that survives a regional outage** → a **multi-region Standard bucket** as a **Cloud CDN-enabled backend bucket** behind a global external Application Load Balancer (Exam 3 · Q46).
- **Memorystore for Redis Standard Tier** with **read replicas** spreads reads and can promote a replica automatically if the primary fails. Replication is asynchronous, so replica reads can be slightly stale (Exam 6 · Q31).
- **BigQuery residency**: the **dataset location** decides where table data lives, so create a dataset in the required EU region (Exam 1 · Q57).
- **Failover models you should know** (from Google docs): Cloud SQL **HA** = a standby in another zone of the same region with synchronous replication; **cross-region read replicas** are asynchronous and can be promoted for disaster recovery. AlloyDB has a regional primary with a standby, and **secondary clusters** in other regions. Cloud Storage dual-region and multi-region buckets replicate asynchronously by default; **turbo replication** gives a 15-minute RPO for dual-region buckets.

### Decision rules
- "Kubernetes API unavailable after a zone failure" → **regional cluster** (Exam 3 · Q22).
- "Data must stay in each country" → **regional resources in each country**, compute next to data (Exam 4 · Q5).
- "Five nines" + "users worldwide" + relational → **multi-continent Spanner configuration** (Exam 1 · Q8), (Exam 6 · Q102).
- "Bigtable, no manual failover" → **multi-cluster routing** (Exam 5 · Q52).
- "Static content survives a regional outage" → **multi-region bucket + CDN** (Exam 3 · Q46).

### Traps
- Two independent Spanner instances, or Dataflow copying between databases, don't give one consistent five-nines database (Exam 1 · Q8).
- Spanner nodes add capacity, not replicas. Don't memorize "at least three nodes" (Exam 1 · Q8).
- A Memcached layer or a bigger connection pool doesn't add Bigtable failover (Exam 5 · Q52).
- A regional bucket behind the CDN is a single-region origin (Exam 3 · Q46).
- Private services access, Serverless VPC Access or an engine upgrade don't make Memorystore highly available (Exam 6 · Q31).

---

## 3. Load balancing, network exposure and service discovery

### Key facts
- **Application Load Balancers** (Layer 7) handle HTTP(S): URL maps, host and path rules, weighted backends, Cloud CDN, Cloud Armor, IAP, Google-managed certificates. **Network Load Balancers** (Layer 4) handle TCP/UDP; passthrough NLBs don't terminate connections.
- **Health checks come from Google probers** in `130.211.0.0/22` and `35.191.0.0/16`. A backend that fails health checks usually lacks an **INGRESS firewall rule allowing those source ranges** (Exam 1 · Q4).
- Expose a GKE app through an external Application Load Balancer → create an **external GKE Ingress** that points to the app's Service. A Service of type `LoadBalancer` creates a passthrough Network Load Balancer, and Ingress has no `spec.type` (Exam 2 · Q9).
- A second domain on the **same load balancer and IP** → add a **host rule to the existing Ingress**. A second Ingress creates a second load balancer (Exam 3 · Q8).
- **Lowest time to first byte** for many short HTTP requests to a single-region backend → a **Premium Tier global external Application Load Balancer** in front of a MIG. Connections terminate at a nearby Google Front End and are reused to the backend. DNS round-robin and passthrough NLBs don't do that (Exam 5 · Q48).
- **Custom domain for Cloud Run** (`register.example.com` or `example.com/register`) → put a **global external Application Load Balancer** (serverless NEG) in front and point DNS at its IP. A CNAME to the `run.app` hostname doesn't work, and a self-run HAProxy is extra work (Exam 6 · Q44).
- **Public, no sign-in, encrypted** dashboard on Compute Engine → **external Application Load Balancer with a Google-managed SSL certificate**. IAP would force a sign-in (Exam 3 · Q55).
- **Web servers with no public IPs** → put them behind an **external Application Load Balancer**, and use **IAP TCP forwarding** for admin SSH instead of a bastion or external IPs (Exam 2 · Q30).
- **Finding a VM inside the VPC** → Compute Engine **internal DNS**: `INSTANCE_NAME.ZONE.c.PROJECT_ID.internal`. No load balancer or hand-made DNS record needed (Exam 1 · Q30).
- **Per-VM configuration at launch** (which backend version to call) → **custom instance metadata**, read at runtime from the metadata server. Labels are for organizing resources, and env vars in the guest OS need a startup script or a rebuilt image (Exam 3 · Q12).
- **Discovering many Cloud Run services and functions at runtime** → register them in **Service Directory** during deployment and resolve them by name. Hand-maintained env vars, naming conventions and a single Consul VM don't scale or aren't managed (Exam 4 · Q52).
- **Session affinity** (from Google docs): Application Load Balancers support client IP, generated cookie, header and HTTP cookie affinity; Cloud Run has a **session affinity** setting that sends a client's requests to the same instance on a best-effort basis. Use it for performance (warm in-memory caches), never for correctness: keep session state in Memorystore or a database (see lesson 4).

### Decision rules
- "Backend fails health checks" → **ingress firewall from `130.211.0.0/22` and `35.191.0.0/16`** (Exam 1 · Q4).
- "HTTP(S) load balancer for GKE" → **Ingress**; "add a domain on the same IP" → **host rule on the same Ingress** (Exam 2 · Q9), (Exam 3 · Q8).
- "Reduce TTFB / latency for HTTP clients" → **global external Application Load Balancer on Premium Tier** (Exam 5 · Q48).
- "Custom domain for Cloud Run" → **global external Application Load Balancer** (Exam 6 · Q44).
- "Public without sign-in, encrypted" → **Google-managed certificate**, not IAP (Exam 3 · Q55).

### Traps
- An EGRESS rule with destination ranges is the wrong direction; probes arrive at the backend (Exam 1 · Q4).
- Adding an external IP or an `http-server` tag doesn't open the probe ranges (Exam 1 · Q4).
- A `LoadBalancer` Service with the old IP doesn't add a host rule to an existing Application Load Balancer (Exam 3 · Q8).
- A service account key can't encrypt web traffic, and an hourly export to a bucket isn't live (Exam 3 · Q55).
- Cloud Armor rules don't give a branded hostname (Exam 6 · Q44).

---

## 4. Caching, sessions and responsive design

### Key facts
- **Memorystore** (Redis, Valkey, Memcached) is the managed in-memory store. Use it for **sessions with an idle timeout** (a key with a TTL that resets on activity) and **hot data**. Data that must survive sign-out, such as a shopping cart, goes in a durable database such as **Firestore** (Exam 2 · Q40).
- **Cache-aside**: check Redis first, read the database on a miss or expired entry, then store the result with a TTL. It suits a small set of hot keys (popular stock quotes) and a defined staleness window (Exam 6 · Q6).
- **Overloaded Cloud SQL behind an API** → cache frequently read data in **Memorystore for Redis**, expose the API through **Apigee**, and retry transient failures with **exponential backoff** (Exam 5 · Q37).
- **Leaderboards** → a Redis **sorted set** returns the top N in memory while scores keep changing. Tuning SQL or moving to AlloyDB still runs a ranking query (Exam 6 · Q41).
- **Cache resilience**: when Redis connections drop briefly, reconnect with **exponential backoff and jitter** and serve eligible reads from a **local in-process cache**. Fixed 60-second retries are slow, and killing the instance loses work (Exam 6 · Q57).
- **High read volume and HA for Redis** → **read replicas** (Exam 6 · Q31).
- **Images or other static objects** → **Cloud Storage + Cloud CDN** (backend bucket on an external Application Load Balancer). Cheap storage and edge caching (Exam 1 · Q36). Cloud CDN caches cacheable HTTP responses at the edge; it isn't a fix for database load from personalized API calls.
- **Responsive front ends**: call optional third-party content **asynchronously** and **hide the widget** when it fails or times out. Synchronous requests block rendering; retrying until success keeps the user waiting (Exam 1 · Q22).
- **Pick the right data structure**: summing amounts per account → a **hash table** keyed by account (Exam 1 · Q27).

### Comparison

| Need | Use | Not | Source |
|---|---|---|---|
| Session that expires after 30 idle minutes | Memorystore key with TTL | Pub/Sub, Cloud Storage objects | (Exam 2 · Q40) |
| Cart that survives sign-out | Firestore | Memorystore alone | (Exam 2 · Q40) |
| Hot keys, brief staleness OK | Cache-aside in Redis | Whole dataset in Redis, BigQuery per request | (Exam 6 · Q6) |
| Top-N ranking | Redis sorted set | SQL tuning, AlloyDB | (Exam 6 · Q41) |
| Static images worldwide | Cloud Storage + Cloud CDN | VMs with persistent disks | (Exam 1 · Q36) |

### Decision rules
- "Database slow under repeated reads" → **in-memory cache in front of it** (Exam 5 · Q37), (Exam 6 · Q6).
- "Session timeout" → **Memorystore**; "persist across sign-ins" → **Firestore** (Exam 2 · Q40).
- "Highest scores" + "as fast as possible" → **Redis sorted set** (Exam 6 · Q41).
- "Optional content must not delay the page" → **async request + omit the widget on failure** (Exam 1 · Q22).

### Traps
- Putting the entire dataset in Redis costs more and needs a sync process; cache only the hot part (Exam 6 · Q6).
- Queuing synchronous API requests through Pub/Sub doesn't make responses faster (Exam 5 · Q37), (Exam 6 · Q6).
- Cloud CDN on the load balancer doesn't relieve Cloud SQL for dynamic API calls (Exam 5 · Q37).
- Relying only on Memorystore failover doesn't keep the app serving during a network blip (Exam 6 · Q57).
- Displaying raw error responses in the widget hurts the page (Exam 1 · Q22).

---

## 5. Microservices and API design and management

### Key facts
- **Monolith → microservices** should be **incremental**: replace features one at a time (the **strangler fig pattern**). A big-bang rewrite or a parallel new system carries the most risk (Exam 1 · Q35).
- **Which feature first?** The one with the **fewest dependencies and lowest business risk**, such as the product catalog. Not payments, the cart or fulfillment, which touch revenue and many systems (Exam 2 · Q46).
- Composable microservices need an **API contract** that callers rely on, and **enough instances** to meet each service's performance targets. Same language everywhere or "always async" aren't requirements (Exam 2 · Q49). Plan a **versioning scheme** (for example `/v1/`, `/v2/`) for incompatible changes.
- **gRPC** uses HTTP/2 and compact **Protocol Buffers**, generates client code (including Android and iOS) and supports **streaming**. It wins on bandwidth and latency: mobile APIs that must save bandwidth (Exam 1 · Q24), and high-volume service-to-service calls on Cloud Run with **end-to-end HTTP/2** and **streaming RPCs** for large result sets (Exam 6 · Q1). REST/JSON is simpler for public browser clients; SOAP is verbose XML; MQTT is IoT pub/sub.
- **Apigee** is the full API management platform: API keys, OAuth 2.0 token and scope checks, quotas, spike arrest, caching, analytics and monetization.
  - **Subscription tiers with daily allowances** per client app → an Apigee proxy, **API keys** per app and a **Quota** policy per tier. **SpikeArrest** smooths bursts and isn't a daily quota (Exam 5 · Q40).
  - **Approximate per-customer quota with low latency** → Quota policy with **`Synchronous` set to `false`** (distributed, asynchronously synchronized counters). Reset the allowance with **ResetQuota** after a booking (Exam 6 · Q46).
  - **Read-only traffic review** → grant the **Apigee Analytics Viewer** role on the environments and use **Apigee API Analytics**. API Reader covers proxies and configuration, and Cloud Monitoring isn't API-level analytics (Exam 5 · Q27).
  - **Public API on GKE with OAuth scopes, DDoS and SQLi/XSS filtering** → an external Application Load Balancer with **Cloud Armor** in front of **Apigee**, which validates tokens and returns `403` when a scope is missing (Exam 6 · Q18).
- **Cloud Endpoints** (ESPv2 proxy) authenticates callers with API keys or JWTs, enforces **quotas** and reports **metrics per consumer**. It sits between the load balancer and the backend (Exam 6 · Q52), (Exam 6 · Q96). **API Gateway** is Google's managed gateway for serverless backends with the same kind of features. When all three are offered, Apigee is the enterprise choice.

### API tools compared

| Need | Use | Not | Source |
|---|---|---|---|
| Auth + quotas + per-consumer metrics in front of an app | Cloud Endpoints / API Gateway / Apigee | IAP (users), GKE Ingress (routing), App Engine or Cloud Run (runtimes) | (Exam 6 · Q52), (Exam 6 · Q96) |
| Daily request allowance per client tier | Apigee **Quota** + API keys | SpikeArrest, one cluster per tier | (Exam 5 · Q40) |
| Low-latency approximate quota | Quota with `Synchronous=false` | In-memory counters per instance, BigQuery counts | (Exam 6 · Q46) |
| OAuth scopes + DDoS + WAF | Cloud Armor + Apigee | reCAPTCHA alone, a reverse proxy on Cloud Run | (Exam 6 · Q18) |
| View API traffic trends | Apigee Analytics Viewer + API Analytics | API Reader, Cloud Monitoring | (Exam 5 · Q27) |

### Decision rules
- "Minimize business disruption" → **phased migration**, starting with the **least coupled** feature (Exam 1 · Q35), (Exam 2 · Q46).
- "Minimize bandwidth" or "low latency between services" or "stream results" → **gRPC** (Exam 1 · Q24), (Exam 6 · Q1).
- "Authenticate callers, enforce quotas, collect metrics" → **API management**, not IAP or a runtime (Exam 6 · Q52), (Exam 6 · Q96).
- "Per day" limit → **Quota**; "smooth bursts" → **SpikeArrest** (Exam 5 · Q40).

### Traps
- In-memory counters on each API instance don't share counts across instances; a Firestore counter adds a write per request (Exam 6 · Q46).
- Separate clusters, projects or load balancers per subscription tier duplicate infrastructure (Exam 5 · Q40).
- Cloud Service Mesh with an Istio ingress gateway and VPC firewall rules doesn't give DDoS protection or WAF rules (Exam 6 · Q18).
- Rate limits alone don't cut latency between services; paginated REST isn't streaming (Exam 6 · Q1).

---

## 6. Event-driven integration and orchestration

### Key facts
- **Synchronous vs asynchronous**: when the user must see the outcome **in the same response** (was the seat reserved?), use a **synchronous HTTP request** through an Application Load Balancer to the backend. Pub/Sub, Cloud Tasks and Cloud Storage events only confirm receipt (Exam 5 · Q55), (Exam 6 · Q45).
- **Pub/Sub** decouples producers from consumers, buffers spikes and retries delivery. **One topic, one subscription per consumer** lets each team own its processing and retries, and new consumers subscribe without changing the publisher (Exam 3 · Q19).
- A **pull subscription** lets a slow backend fetch work at its own pace. Keep the business sequence in a data store (or use **ordering keys**) when the order of operations matters (Exam 3 · Q1).
- A multi-service order flow that must respond fast, keep data and retry handoffs → **Pub/Sub topic per handoff**, results saved in Firestore. Direct calls fail when a receiver is down (Exam 6 · Q101).
- gRPC API → asynchronous processing → **publish to Pub/Sub** (Exam 5 · Q49).
- **Cloud Storage → Pub/Sub with no code**: configure **bucket notifications** for `OBJECT_FINALIZE` (Exam 2 · Q2).
- **Eventarc** routes events from Google Cloud sources (Cloud Storage, **Cloud Audit Logs**, Pub/Sub, 100+ services) to Cloud Run, Cloud Run functions, GKE or Workflows.
  - Auto-label new VMs however they were created → **Eventarc trigger on the Compute Engine audit log** → function that adds missing labels. A scheduled scan leaves gaps; `terraform vet` only covers Terraform (Exam 5 · Q50).
  - Org-wide VM state changes (stop, suspend, start) → an **organization-level log sink to Pub/Sub** for lifecycle audit logs, with Eventarc delivering to the updater. Asset Inventory insert/delete feeds miss power-state changes (Exam 6 · Q37).
- **Workflows** orchestrates HTTP calls and Google APIs in order, with `switch` conditions, retries and error handling.
  - Each function's result picks the next step, minimal latency → **Workflows with `switch`**. Managed Service for Apache Airflow (formerly Cloud Composer) is for batch DAGs and adds latency. Callbacks are for waiting on external events (Exam 5 · Q23).
  - Easy-to-change processing pipeline on upload (moderation now, watermarking later) → **Eventarc starts a workflow** whose steps call functions (Exam 6 · Q15).
  - Run a **Cloud Run job and wait** for it → the **Cloud Run Admin API connector** in Workflows (Exam 6 · Q35).
- **Streaming reference pipeline**: **Pub/Sub** ingests → **Dataflow** transforms → **Firestore** (current records for the app) and **BigQuery** (history for SQL) (Exam 6 · Q51).
- From Google docs: **Cloud Tasks** queues individual tasks to one target with explicit rate limits, retries and scheduled delivery (the publisher picks the handler). **Cloud Scheduler** runs cron jobs that call HTTP targets, Pub/Sub or Workflows. Pub/Sub is for fan-out to any number of subscribers.

### Orchestration and messaging selector

| Need | Service | Source |
|---|---|---|
| Answer needed in the same request | Synchronous HTTP via load balancer | (Exam 5 · Q55), (Exam 6 · Q45) |
| Fan out one event to independent consumers | Pub/Sub topic + subscription per consumer | (Exam 3 · Q19) |
| Backend controls its pace | Pull subscription | (Exam 3 · Q1) |
| Bucket upload → message | Cloud Storage Pub/Sub notifications | (Exam 2 · Q2) |
| React to audit-log events | Eventarc | (Exam 5 · Q50), (Exam 6 · Q37) |
| Ordered steps, branching on results | Workflows | (Exam 5 · Q23), (Exam 6 · Q15) |
| Run a Cloud Run job and wait | Workflows connector | (Exam 6 · Q35) |
| Stream processing to two stores | Pub/Sub → Dataflow → Firestore + BigQuery | (Exam 6 · Q51) |
| Rate-limited dispatch to one handler | Cloud Tasks | Google docs |
| Time-based trigger | Cloud Scheduler | Google docs |

### Decision rules
- "Immediately confirm", "in the same response" → **synchronous** (Exam 5 · Q55), (Exam 6 · Q45).
- "Teams add steps without changing the publisher" → **shared topic, separate subscriptions** (Exam 3 · Q19).
- "Least effort" + "bucket → topic" → **bucket notification** (Exam 2 · Q2).
- "Result decides next step" → **Workflows `switch`** (Exam 5 · Q23).
- "Without changing how resources are created" → **audit-log event trigger** (Exam 5 · Q50).

### Traps
- One topic per consumer forces the publisher to know every consumer (Exam 3 · Q19).
- A push subscription doesn't let the backend control when it fetches work; WebSockets or REST straight to the backend can't absorb spikes (Exam 3 · Q1).
- A function that publishes to Pub/Sub after an upload is code you don't need (Exam 2 · Q2).
- A function that coordinates other services is hand-written orchestration (Exam 6 · Q15).
- Sending an HTTP request to a job's container entry point doesn't work: jobs have no HTTP endpoint (Exam 6 · Q35).
- Dataflow before Pub/Sub reverses the pipeline; BigQuery isn't the transactional store (Exam 6 · Q51).

---

## 7. Resource requirements, autoscaling and cost

### Key facts
- **Requests** tell the Kubernetes scheduler how much CPU and memory a Pod needs; **limits** cap usage. A **ResourceQuota** caps a namespace's total. Together: requests and limits per workload + a namespace and quota per team (Exam 2 · Q42).
- Onboarding teams on one cluster, cheaply → a **namespace per team** with **RBAC** and **resource quotas**. A cluster per team costs more; one shared namespace can't separate access (Exam 4 · Q36).
- **GKE Autopilot** sets default requests when manifests omit them. Stateless, interruption-tolerant work → **Spot Pods** via `nodeSelector: cloud.google.com/gke-spot: "true"` (Exam 6 · Q47).
- **MIG autoscaler latency during scale-out** → **lower the target CPU utilization** (scale out earlier) and set the **initialization period** to the real startup time so new VMs' metrics count sooner (Exam 1 · Q56).
- **Spanner right-sizing** → watch **CPU utilization and latency in Cloud Monitoring** over a full workload cycle, then reduce processing units in small steps (Exam 4 · Q9).
- **BigQuery** non-urgent queries → **batch priority**: queued and run when slots are free, so they don't disrupt interactive work (Exam 1 · Q25). Batch doesn't lower the on-demand price.
- **Spot and preemptible VMs** get about 30 seconds' notice. A **shutdown script** should **signal the process** so it can finish its in-flight work and close connections (Exam 2 · Q13).
- **Shared read-only data for a MIG** → one persistent disk attached **read-only** to many VMs: no copy per VM, no download at boot (Exam 1 · Q32).
- **Cloud Run settings** (from Google docs): CPU and memory per instance, **concurrency** (requests per instance, default 80), **min instances** (warm instances against cold starts, billed), **max instances** (a ceiling that protects downstream systems), and **startup CPU boost**.

### Decision rules
- "Different needs per workload" → **requests and limits**; "no team takes more than its share" → **namespace + ResourceQuota** (Exam 2 · Q42), (Exam 4 · Q36).
- "Tolerates interruptions" + "cut cost" → **Spot** (Exam 6 · Q47), (Exam 2 · Q13).
- "Latency spikes while the MIG scales" → **lower target + accurate initialization period** (Exam 1 · Q56).
- "Willing to wait" BigQuery queries → **batch priority** (Exam 1 · Q25).

### Traps
- A `LimitRange` only sets defaults per Pod; it doesn't cap a team's total (Exam 2 · Q42).
- Setting 5 vCPU requests to "help Autopilot" raises cost (Exam 6 · Q47).
- Raising the CPU target delays scale-out; removing health checks or adding an `autoscale` label does nothing useful (Exam 1 · Q56).
- Error logs, Error Reporting or Trace request counts don't measure Spanner capacity (Exam 4 · Q9).
- A marker file checked every five minutes, or a Pub/Sub notice, is too slow for a 30-second shutdown (Exam 2 · Q13).
- Cloud Storage FUSE adds latency; copying at boot slows startup; per-VM disks from a snapshot cost more (Exam 1 · Q32).

---

## 8. Rollout strategies and traffic splitting

### Key facts
- **Canary**: send a **small share of real traffic** to the new version, watch it, then increase. It limits how many users a production-only bug can reach (Exam 1 · Q12). In a CD pipeline, **automated canary phases gated by Cloud Monitoring checks** handle load you couldn't reproduce in testing (Exam 3 · Q16).
- **Blue/green**: both versions stay deployed and **one routing change** switches everyone; rollback is switching back (Exam 2 · Q11).
- **Traffic mirroring (shadowing)**: copy **all** production requests to the new version while the old one still answers users, to compare performance before release (Exam 2 · Q17).
- **A/B test** for a business metric: send **predetermined shares of live traffic** to each variant **in the same period** and compare for statistical significance (Exam 4 · Q51). A randomized test behind a global external Application Load Balancer uses **weighted backend services** (Exam 4 · Q24).
- **Feature flags** target **named users** (customers who opted into early access). Percentage splitting picks requests at random (Exam 5 · Q36).
- **Cloud Run** has built-in revision traffic splitting. For a gradual rollout, deploy with **"Serve this revision immediately" unchecked**, give the new revision a small percentage, then increase (Exam 5 · Q38), (Exam 6 · Q103). Three designs on one endpoint → **three revisions of one service with a traffic split** (Exam 6 · Q104). **Revision tags** give a revision its own URL for testing without production traffic.
- **App Engine** also splits traffic between **versions of one service**; separate services don't split (Exam 1 · Q2).
- **GKE with Cloud Service Mesh**: stable and new versions as separate Deployments with **version labels**, and an Istio routing rule sends a percentage to the new one (Exam 4 · Q42). Mesh rules can also match **headers** such as `User-Agent` to route selected operating systems, and rollback is one route change (Exam 6 · Q76).
- **Rolling update** replaces instances in batches with no traffic control; **recreate** has downtime (Exam 1 · Q12).

### Strategy selector

| Requirement in the stem | Strategy | Source |
|---|---|---|
| Bugs only show with real users; limit how many are hit | Canary | (Exam 1 · Q12), (Exam 6 · Q103) |
| Advance automatically while metrics are healthy | CD pipeline + canary + Monitoring checks | (Exam 3 · Q16) |
| Single cutover, old version kept for rollback | Blue/green | (Exam 2 · Q11) |
| Full production load, no user impact | Mirroring | (Exam 2 · Q17) |
| Does variant X increase sales? | A/B split with weights | (Exam 4 · Q24), (Exam 4 · Q51) |
| Only opted-in customers | Feature flag | (Exam 5 · Q36) |
| Cloud Run, minimal configuration | No-traffic revision + percentage split | (Exam 5 · Q38) |
| Several designs, one endpoint, no code change | Revisions + traffic split | (Exam 6 · Q104), (Exam 1 · Q2) |
| Route by header / OS on GKE | Cloud Service Mesh routing rule | (Exam 6 · Q76), (Exam 4 · Q42) |

### Decision rules
- **Random share** → traffic split; **named group** → feature flag (Exam 4 · Q24), (Exam 5 · Q36).
- "Minimal configuration" on Cloud Run → **built-in traffic splitting**, not a load balancer or app code (Exam 5 · Q38).
- "Request attribute decides the version" → **mesh header routing** (Exam 6 · Q76).

### Traps
- Mirroring shows users nothing, so it can't measure sales (Exam 4 · Q51), (Exam 4 · Q24).
- Before/after comparisons mix in seasonal effects; a flag shown to half of users without a control group isn't a clean study (Exam 4 · Q51).
- Session affinity doesn't select customers (Exam 5 · Q36).
- Blue/green switches everyone at once; canary isn't a single cutover (Exam 2 · Q11), (Exam 1 · Q12).
- Manual operator steps don't meet "increase automatically" (Exam 3 · Q16).
- A tagged revision URL isn't "the same public URL", and Cloud Run percentages can't match on `User-Agent` (Exam 6 · Q76).
- Local or weekly load tests don't limit the blast radius of a release (Exam 6 · Q103).
- Rolling updates and a second namespace give no percentage control (Exam 4 · Q42).

---

## 9. Service accounts, IAM and least privilege

### Key facts
- **Code runs as its runtime service account.** A `403` saying the caller lacks `storage.objects.create` → grant **`roles/storage.objectCreator` on the bucket** to the **runtime service account**, even across projects. Not your user account, not the Cloud Functions service agent, and enabling an API doesn't fix permissions (Exam 1 · Q38).
- **Cross-project access** = a dedicated service account **in the workload's project**, granted a role **on the resource in the other project** (Exam 4 · Q38), (Exam 2 · Q6). Default App Engine or Compute Engine service accounts are too broad.
- Grant at the **narrowest resource**: Publisher on one topic, Subscriber on one subscription, per user (Exam 6 · Q50).
- **Credentials on VMs** → attach a service account and use **Application Default Credentials (ADC)**, which fetch short-lived tokens from the metadata server. Never copy P12/JSON keys or commit them (Exam 2 · Q10).
- **Least privilege for a function and its deployer**: runtime service account with a **custom role** holding only the needed permissions; the deployer gets **`iam.serviceAccounts.actAs`** (Service Account User) on that account, not token-creation rights or Editor (Exam 2 · Q24).
- Cloud Run reading and writing one bucket → a **new user-managed service account** with a **custom role**, not Storage Admin, Editor or the default account (Exam 4 · Q14).
- **Developers across teams** → a **Google group per team** granted roles on its projects; share **project IDs** (what `gcloud config set project` takes) (Exam 3 · Q11).
- **Invoking Cloud Run**: grant the group **Cloud Run Invoker** (`roles/run.invoker`) on the service. Developer and Admin can deploy; Viewer can't invoke (Exam 3 · Q40).
- **Cloud SQL Auth Proxy** needs `cloudsql.instances.connect` and `cloudsql.instances.get` (the **Cloud SQL Client** role contains them). On **Windows**, connect through a **local TCP** port rather than `--unix-socket` (Exam 5 · Q45). The **AlloyDB Auth Proxy** works the same way with the **AlloyDB Client** role.
- **External CI/CD** (HCP Terraform, GitHub Actions) → **Workload Identity Federation**: the platform's OIDC tokens are exchanged for short-lived Google credentials, so no service account key is stored (Exam 5 · Q54).
- **Separation of duties for CMEK**: keys in a **dedicated key project**, administered by a **security team** with `roles/cloudkms.admin`; app projects only get `cloudkms.cryptoKeyEncrypterDecrypter` for their service agents (Exam 3 · Q38).
- Organization policies (from Google docs) set guardrails across projects, for example `iam.disableServiceAccountKeyCreation`, `constraints/gcp.resourceLocations` and domain-restricted sharing.

### Role picker

| Scenario | Grant | Reject | Source |
|---|---|---|---|
| Function writes new objects to another project's bucket | `roles/storage.objectCreator` on the bucket, to the runtime SA from the function's project | Default App Engine SA, SA from the bucket's project | (Exam 4 · Q38), (Exam 1 · Q38) |
| VM publishes to another project's topic | Publisher on the topic, to the VM's SA | Project-level grants, key files | (Exam 2 · Q6) |
| Users publish/pull their own topic/subscription | Publisher on topic + Subscriber on subscription | Project-level roles, shared SA | (Exam 6 · Q50) |
| Group may only call a Cloud Run service | `roles/run.invoker` on the service | `run.developer`, `run.admin`, `run.viewer` | (Exam 3 · Q40) |
| Auth Proxy only | `cloudsql.instances.connect` + `get` (Cloud SQL Client) | `cloudsql.editor`, `cloudsql.viewer` | (Exam 5 · Q45) |
| Deployer attaches the runtime SA | `iam.serviceAccounts.actAs` | Token Creator, Editor | (Exam 2 · Q24) |
| CMEK administration | `cloudkms.admin` for security team in key project | Admin for app owners, keys in app projects | (Exam 3 · Q38) |

### Decision rules
- `403` from code → find the **runtime identity**, grant the **narrowest role on the target resource** (Exam 1 · Q38).
- "Securely give credentials to VMs" → **don't**; attached SA + ADC (Exam 2 · Q10).
- "External pipeline needs Google Cloud access" → **Workload Identity Federation** (Exam 5 · Q54).
- People change often → **groups** (Exam 3 · Q11).

### Traps
- Basic roles (Owner, Editor) are never least privilege (Exam 2 · Q24), (Exam 4 · Q14).
- `iam.serviceAccountUser` on the service agent changes nothing about what the code can do (Exam 1 · Q38).
- "ADC with a private key file" is still a key (Exam 2 · Q6).
- Project numbers aren't what you pass to `gcloud config set project` (Exam 3 · Q11).
- Leaving a project without an Owner isn't a separation-of-duties control (Exam 3 · Q38).

---

## 10. Workload Identity Federation for GKE, secrets and keys

### Key facts
- **Workload Identity Federation for GKE** gives each Pod short-lived credentials tied to its **Kubernetes ServiceAccount (KSA)**. It is Google's recommended way for GKE workloads to call Google Cloud APIs, in any project (Exam 2 · Q44).
- **Reusing an existing IAM service account**: enable the feature on the cluster and run the node pools with the **GKE metadata server**; grant the KSA **`roles/iam.workloadIdentityUser`** on the IAM service account and **annotate** the KSA with its email (Exam 3 · Q14), (Exam 6 · Q77). If already enabled, just create the KSA, allow impersonation, annotate it and set it on the Pods (Exam 6 · Q13).
- New feature calling BigQuery → IAM service account with BigQuery roles + KSA linked by Workload Identity Federation, referenced in the Deployment (Exam 4 · Q7), (Exam 6 · Q72). (Newer setups can also grant IAM roles directly to the KSA principal without an IAM service account.)
- **Secrets**: store them in **Secret Manager** and read them at runtime with an identity that has `secretmanager.secretAccessor`. A Kubernetes Secret, even with application-layer encryption, is still returned to anyone allowed to read Secrets through the Kubernetes API (Exam 6 · Q75).
- When Secret Manager isn't offered and the team wants **Kubernetes-native** config: **Kubernetes Secret + GKE application-layer secrets encryption** with a Cloud KMS key the team manages; rotation doesn't need an image rebuild (Exam 3 · Q39).
- **Rotating database credentials with cached secrets**: create a **second database account**, publish it as a new secret version, let instances pick up `latest` when their cache expires, then retire the old account. Changing the one password breaks instances still holding the old one (Exam 6 · Q11).
- **Cloud KMS** manages encryption keys (CMEK, rotation schedules, separation of duties); **Secret Manager** stores secret values with versions and rotation notifications. Keep keys in a separate project (Exam 3 · Q38).

### Option comparison

| Option | Verdict | Source |
|---|---|---|
| Workload Identity Federation for GKE | Best: no keys, short-lived tokens, per-workload identity | (Exam 2 · Q44), (Exam 4 · Q7) |
| Node service account | Every Pod on the node shares it | (Exam 3 · Q14), (Exam 6 · Q13) |
| SA key in a Kubernetes Secret or Secret Manager | Still a long-lived key to rotate | (Exam 6 · Q72), (Exam 6 · Q77) |
| Kubernetes RBAC binding to an IAM SA | RBAC controls Kubernetes API access, not Google APIs | (Exam 2 · Q44) |
| Secret value in Secret Manager via WIF | Not readable through the Kubernetes API | (Exam 6 · Q75) |

### Decision rules
- "GKE + Google API + best practice" → **Workload Identity Federation for GKE**; "choose two" → **enable on cluster/node pools + bind and annotate KSA** (Exam 3 · Q14), (Exam 6 · Q77).
- "Secret hidden from Kubernetes API readers" → **Secret Manager** (Exam 6 · Q75).
- "One password at a time" + cached credentials → **two accounts, switch, retire** (Exam 6 · Q11).

### Traps
- Any option that creates or downloads a service account key is a distractor, however it's stored (Exam 4 · Q7), (Exam 6 · Q13).
- Application-layer secrets encryption protects etcd at rest, not API reads (Exam 6 · Q75).
- A service mesh policy, an encrypted volume or a sidecar holding the password doesn't manage credentials (Exam 3 · Q39).
- Pinning a version and deploying in a maintenance window interrupts service (Exam 6 · Q11).

---

## 11. Authenticating users: OAuth 2.0, IAP and identity federation

### Key facts
- **Acting on a user's own data** (their Drive, their Cloud Storage access) → an **OAuth 2.0 client ID** and the user's consent. Request the **narrowest scope**, such as `drive.file` (Exam 1 · Q33). A browser JavaScript app uses a **Web application** client ID (Exam 3 · Q5).
- **Authorization code flow**: redirect to Google → user signs in and consents → the **authorization code** comes back to the registered redirect URI → the **backend exchanges the code for an access token** → it calls the API with the token. The app never sees the password (Exam 6 · Q64).
- **Domain-wide delegation** is for Workspace admins acting across a domain; it doesn't fit arbitrary Google users (Exam 1 · Q33). API keys identify a project, not a user; service accounts aren't the user.
- **Identity-Aware Proxy (IAP)** authenticates users with Google identities and checks IAM before requests reach the backend (behind an Application Load Balancer, or on Cloud Run). Grant access to a **Google Group**; users need `roles/iap.httpsResourceAccessor`.
  - Employees only, including travelers, minimal app changes → **IAP behind an external Application Load Balancer** (Exam 2 · Q54).
  - Only one department → IAP + **finance Google Group**, and the app **validates the IAP-signed JWT** (`x-goog-iap-jwt-assertion`) so requests that bypass IAP are rejected (Exam 2 · Q19).
  - Sign-in without writing auth code or managing certificates → GKE behind a global external Application Load Balancer with **IAP** and **Google-managed certificates** (Exam 5 · Q4).
  - Some Cloud Run services public, others signed-in only → separate services: public ones allow unauthenticated access; restricted ones use **IAP**, ingress `internal-and-cloud-load-balancing` and an external Application Load Balancer (Exam 5 · Q34).
  - **IAP TCP forwarding** for SSH without public IPs (Exam 2 · Q30).
- **Workforce Identity Federation** lets **employees** from an external IdP sign in to the Google Cloud console, with attribute mapping for name and photo. **Workload** Identity Federation is for **workloads** (Exam 5 · Q42).
- From Google docs: **Identity Platform** (Firebase Authentication with enterprise features) adds sign-in for your **app's own customers** (email/password, social, SAML/OIDC, MFA). Backends verify the **ID token (a JWT)**: signature, issuer, audience and expiry. Use IAP for workforce access to internal apps, Identity Platform for customer sign-up.

### Who should authenticate where

| Requirement | Use | Source |
|---|---|---|
| App acts on a user's Google data | OAuth client ID, narrow scope, code flow | (Exam 1 · Q33), (Exam 3 · Q5), (Exam 6 · Q64) |
| Employees only, from anywhere | IAP + load balancer | (Exam 2 · Q54) |
| One department only | IAP + Google Group + validate IAP JWT | (Exam 2 · Q19) |
| Mix of public and restricted Cloud Run services | Separate services, IAP on restricted ones | (Exam 5 · Q34) |
| Employees from an external IdP into the console | Workforce Identity Federation | (Exam 5 · Q42) |
| Customers sign up to your app | Identity Platform | Google docs |

### Decision rules
- "On behalf of the user" → **OAuth client ID**, never a service account (Exam 1 · Q33), (Exam 3 · Q5).
- "Employees", "Google Workspace", "minimize app changes" → **IAP** (Exam 2 · Q54), (Exam 5 · Q4).
- "External IdP" + "people" → **Workforce**; "external IdP" + "pipelines/workloads" → **Workload** Identity Federation (Exam 5 · Q42).

### Traps
- Storing the authorization code in a cookie skips the token exchange (Exam 6 · Q64).
- Asking for the user's Google password, hashed or not, is always wrong (Exam 6 · Q64).
- Cloud Armor IP allowlists and client certificates don't identify users (Exam 2 · Q19).
- A home-made sign-in proxy that redirects to a public backend IP exposes the backend (Exam 2 · Q54).
- `allAuthenticatedUsers` isn't public: it still requires a Google sign-in (Exam 5 · Q34).
- NGINX auth, cert-manager or Cloud Endpoints don't replace IAP for user sign-in (Exam 5 · Q4).

---

## 12. Secure service-to-service communication

### Key facts
- **Kubernetes NetworkPolicies** restrict which Pods can talk; with **namespaces per tenant** they isolate tenants on a shared cluster (Exam 2 · Q25). They don't encrypt traffic.
- **Encrypt in-cluster traffic with minimal code changes** → **Cloud Service Mesh** (managed control plane), sidecars injected, **strict mTLS**. Proxies handle certificates; workloads reject plaintext (Exam 2 · Q58), (Exam 3 · Q51).
- **403 on some paths only**, same host, port and method → an **Istio `AuthorizationPolicy`** denying those paths. NetworkPolicy and mTLS failures block the whole connection (Exam 3 · Q36), (Exam 6 · Q84).
- **Header-based routing** with one service name across regional MIGs of VMs → **Cloud Service Mesh with Google Cloud service routing APIs** (formerly Traffic Director). Istio APIs are for GKE; a regional internal Application LB can't reach backends in other regions (Exam 2 · Q35).
- **Legacy REST service in two GKE clusters in different regions** → client uses an **Envoy sidecar configured by Cloud Service Mesh** (proxyless gRPC needs gRPC clients), and a firewall rule lets **Google health-check probers** reach the separate health-check port (Exam 4 · Q41), (Exam 5 · Q9), (Exam 5 · Q57).
- **Private connectivity from Cloud Run** → Cloud SQL with **private IP** through **private services access**, reached through a Serverless VPC Access connector or **Direct VPC egress** (Google's current recommendation, no connector VMs) (Exam 2 · Q47).
- **Exfiltration through Google APIs** → **VPC Service Controls**: put the frontend, Cloud SQL and Cloud Storage projects in **one perimeter** and restrict those APIs, plus private IP for Cloud SQL (Exam 3 · Q44).
- From Google docs: **Private Service Connect** exposes a service (yours, a partner's, or Google APIs) through an internal endpoint in your VPC, across projects and organizations without peering. **Private Google Access** lets VMs without external IPs reach Google APIs. Cloud Run **ingress** settings (`internal`, `internal-and-cloud-load-balancing`, `all`) control who can reach a service.

### Decision rules
- "Tenants on a shared cluster can't interfere" → **namespaces + NetworkPolicies** (Exam 2 · Q25).
- "Encrypt service traffic", "Google-managed control plane" → **managed Cloud Service Mesh + strict mTLS** (Exam 2 · Q58), (Exam 3 · Q51).
- Path-dependent `403` → **AuthorizationPolicy** (Exam 3 · Q36), (Exam 6 · Q84).
- REST client across regions → **Envoy sidecar**; gRPC client → proxyless gRPC is possible (Exam 4 · Q41), (Exam 5 · Q57).
- "PII", "exfiltration", several services → **one VPC-SC perimeter** (Exam 3 · Q44).

### Traps
- Audit logs, Binary Authorization or Secrets encryption don't isolate tenants (Exam 2 · Q25).
- NetworkPolicies, IP allowlists or per-app Let's Encrypt certs don't give managed encryption (Exam 2 · Q58), (Exam 3 · Q51).
- Health checks don't come from client Pods, Envoy proxies, the control plane or Service ranges (Exam 5 · Q9), (Exam 5 · Q57), (Exam 4 · Q41).
- Separate VPC-SC perimeters for each service block the app's own data path; firewall rules and Private Google Access don't stop exfiltration (Exam 3 · Q44).
- Cloud VPN between projects or a self-run PostgreSQL VM adds complexity (Exam 2 · Q47).

---

## 13. Supply-chain security: scanning and Binary Authorization

### Key facts
- **Artifact Analysis** (formerly Container Analysis) scans images when they are **pushed to Artifact Registry** once the **Container Scanning API** is enabled. It finds **OS and language package CVEs**, and keeps findings updated while the image is pulled at least once every **30 days** (Exam 6 · Q90), (Exam 4 · Q47).
- Daily releases, many images, "any known OS vulnerabilities" → **automatic scanning**, review **all** findings, not only critical ones (Exam 4 · Q13).
- The deployment pipeline reads findings through the **Container Analysis API**; existing build workflows don't change (Exam 4 · Q47).
- Stale findings after 30 days without pulls → **pull or push the image again**, then read the refreshed results (Exam 6 · Q19).
- **Web Security Scanner** crawls a **running public web app** for XSS, mixed content and outdated JavaScript libraries. It doesn't scan images (Exam 3 · Q42). Findings from it and from Artifact Analysis show up in **Security Command Center**, which you use to triage and fix vulnerabilities.
- **Binary Authorization** admits only images with the required **attestations**, on GKE and Cloud Run.
  - Only pipeline-built images → **Cloud Build + Artifact Registry + Binary Authorization** (Exam 4 · Q30).
  - Block critical CVEs automatically → pipeline checks findings, **attests only clean images**, policy requires the attestation (Exam 3 · Q21).
  - Cloud Build → Cloud Deploy → Cloud Run → policy requiring an attestation signed with a **trusted key** (Exam 5 · Q35).
  - Only production → a **`clusterAdmissionRules`** entry for the prod cluster (Exam 6 · Q14).
  - Emergency fix without an attestation → **breakglass** deployment, which is allowed and audited (Exam 6 · Q21).

### Decision rules
- "Scan images on publish, keep workflows" → **Container Scanning API + Artifact Registry** (Exam 6 · Q90).
- "Scan the running site for XSS" → **Web Security Scanner** (Exam 3 · Q42).
- "Block unapproved images at deploy" → **Binary Authorization**; "only in one cluster" → **cluster-specific rule** (Exam 4 · Q30), (Exam 6 · Q14).
- "Urgent deploy, approved exception" → **breakglass** (Exam 6 · Q21).

### Traps
- Web Security Scanner doesn't scan container CVEs; manual review doesn't scale (Exam 3 · Q21).
- Cloud Armor and Cloud Deploy don't decide which images may run (Exam 4 · Q30), (Exam 5 · Q35).
- Encrypting images with KMS or storing them in Secret Manager isn't image verification (Exam 5 · Q35).
- Binary Authorization alone doesn't scan anything (Exam 4 · Q47).
- Disabling the org policy or swapping the attestor's key bypasses controls without an audit trail (Exam 6 · Q21).
- Trace, Cloud Storage or a new Pub/Sub subscription don't refresh stale findings (Exam 6 · Q19).
- Cloud Debugger was shut down in 2023; Error Reporting groups exceptions (Exam 3 · Q42).

---

## 14. Choosing storage and databases, and consistency

### Key facts
- **Cloud SQL**: managed MySQL, PostgreSQL, SQL Server. Existing MySQL schema, heavy reads and writes, little DBA time → **Cloud SQL for MySQL** (Exam 4 · Q23). **AlloyDB**: PostgreSQL-compatible, faster for mixed transactional and analytical work.
- **Firestore**: documents with **flexible fields**, **strong consistency**, indexed queries and sorting (Exam 1 · Q39), (Exam 3 · Q4). Native mode has **offline persistence**, **real-time listeners**, ACID transactions and multi-zone replication, with direct mobile access through the Firebase SDK (Exam 5 · Q18), (Exam 5 · Q21). A game with offline mobile content stores leaderboard, profiles, chat and news feed in **Firestore** and clickstream in **BigQuery** (Exam 6 · Q40).
- **Spanner**: relational, horizontally scalable, **strongly consistent** worldwide, 99.999% multi-region (Exam 6 · Q102). **Stale reads** trade freshness for lower latency; single-read methods fit one-off reads (Exam 1 · Q17). **Row deletion (TTL) policies** clean up old rows in the background with **strong reads** for current data (Exam 6 · Q25).
- **Bigtable**: wide-column, huge throughput, single-row transactions only, eventually consistent across clusters.
- **BigQuery**: analytics warehouse. Submissions that must be **queryable immediately** by many analysts → stream rows (Storage Write API) into BigQuery (Exam 2 · Q57). Row-level separation by department → **authorized views** in per-department datasets (Exam 1 · Q28). EU residency → regional dataset; deletion requests → **DML `DELETE`** (Exam 1 · Q57). For ML, BigQuery ML trains models with SQL on the same tables.
- **Hadoop with minimal changes** → **Managed Service for Apache Spark** (formerly Dataproc) runs the jobs; HDFS data moves to **Cloud Storage** through the Cloud Storage connector (Exam 2 · Q8).
- **File storage**: shared, writable files across GKE nodes with file locks → **Filestore** NFS as a `ReadWriteMany` PersistentVolume (Exam 3 · Q35), (Exam 6 · Q89). Read-only shared data for many VMs → one PD in read-only mode (Exam 1 · Q32).
- **Cloud Shell's session disk is ephemeral**, and its home directory is deleted after 120 days of inactivity. App needs ordinary filesystem access → **Persistent Disk** on a VM (Exam 4 · Q29). Scripts handle complete files that the team must reach → a private **Cloud Storage bucket** (Exam 6 · Q66).
- **Consistency summary** (Google docs): Spanner, Cloud SQL and AlloyDB primaries, Firestore and Cloud Storage object reads and listings are **strongly consistent**. Cloud SQL and AlloyDB **read replicas**, Bigtable replication across clusters and Memorystore replicas are **eventually consistent**.

### Database selector

| Need in the stem | Pick | Not | Source |
|---|---|---|---|
| Existing MySQL, little DBA time | Cloud SQL | Spanner, self-run MySQL | (Exam 4 · Q23) |
| Fields vary per user | Firestore | Cloud SQL, Spanner | (Exam 1 · Q39) |
| Read-after-write + sort + varied fields | Firestore Native | Datastore mode with `EVENTUAL` | (Exam 3 · Q4) |
| Offline mobile + sync + real time | Firestore Native + SDK | Cloud SQL, Bigtable, SQLite sync | (Exam 5 · Q18), (Exam 5 · Q21), (Exam 6 · Q40) |
| Global transactions, consistent | Spanner | Cloud SQL, Bigtable | (Exam 6 · Q102) |
| Analysts query new rows at once | BigQuery streaming | Cloud SQL, Datastore | (Exam 2 · Q57) |
| Shared writable files on GKE | Filestore | PD, Cloud Storage FUSE, ConfigMap | (Exam 3 · Q35), (Exam 6 · Q89) |

### Decision rules
- "Speed over freshness" on Spanner → **stale reads** (Exam 1 · Q17).
- "Atomic transaction + latest data + auto-delete after N days" → **Spanner strong reads + TTL** (Exam 6 · Q25).
- "Run Hadoop jobs unchanged" → **Managed Service for Apache Spark + Cloud Storage** (Exam 2 · Q8).
- "Each department sees only its rows" → **authorized views** (Exam 1 · Q28).

### Traps
- Read-only or read-write transactions for a single fast read add overhead (Exam 1 · Q17).
- Bigtable TTL/garbage collection doesn't give multi-row transactions; Knowledge Catalog (formerly Dataplex) doesn't delete rows (Exam 6 · Q25).
- Views inside the source dataset can't be authorized views; copying data per department needs pipelines (Exam 1 · Q28).
- Loading Hadoop data into BigQuery means rewriting jobs (Exam 2 · Q8).
- Memorystore isn't the offline-capable store for player data (Exam 6 · Q40).
- Persistent Disk can't be shared read-write across nodes; Cloud Storage FUSE lacks full file locking (Exam 6 · Q89).

---

## 15. Schema design for Spanner, Bigtable and Firestore

### Key facts
- **Spanner one-to-many with lookup by the child value**: an **interleaved child table** (`Phones` under `Customers`, one number per row) plus a **global secondary index** on `PhoneNumber`. Secondary indexes can't use array columns as keys (Exam 1 · Q46).
- **Spanner keys**: avoid monotonically increasing keys (timestamps, sequences, UUIDv1), which create hotspots; use UUIDv4 or bit-reversed sequences.
- **Bigtable row keys**: the key must be unique per row and is sorted lexicographically. For MySQL key `(Account_id, Event_timestamp)` use **`Account_id` then `Event_timestamp`**: unique, writes spread across accounts, one account's events contiguous (Exam 1 · Q49).
- **Firestore hierarchy**: put unbounded child items in a **subcollection** under the parent document: `users/{id}/posts` (Exam 5 · Q3), `rooms/{id}/messages` (Exam 6 · Q54). A document is limited to 1 MiB, so arrays of children don't scale.
- From Google docs: **AlloyDB** and **Cloud SQL** use normal relational design (normalized tables, foreign keys, indexes). Firestore needs **composite indexes** for multi-field queries.

### Hotspot table

| Database | Bad | Good | Source |
|---|---|---|---|
| Bigtable | Timestamp first, timestamp alone | `Account_id#Event_timestamp` | (Exam 1 · Q49) |
| Bigtable | `Account_id` alone (not unique) | Add the timestamp | (Exam 1 · Q49) |
| Spanner | Array column + secondary index | Interleaved child table + index | (Exam 1 · Q46) |
| Firestore | All children in one document's array | Subcollection | (Exam 5 · Q3), (Exam 6 · Q54) |

### Decision rules
- "Find the parent by a child value" → **child table + secondary index** (Exam 1 · Q46).
- "Bigtable key from a composite primary key" → **high-cardinality ID first, then timestamp** (Exam 1 · Q49).
- "History grows, load one parent at a time" → **subcollection** (Exam 5 · Q3), (Exam 6 · Q54).

### Traps
- A separate table with a `CustomerId` column but no index still scans for phone lookups (Exam 1 · Q46).
- Root-level collections linked by IDs or reference lists need extra reads; a collection directly under a collection isn't a valid Firestore path (collections and documents must alternate) (Exam 6 · Q54).
- Posts at the root with the author's profile as a subcollection of each post inverts the ownership (Exam 5 · Q3).

---

## 16. Cloud Storage: retention, lifecycle, signed URLs and encryption

### Key facts
- **Retention policy** on a bucket stops deletion or replacement until each object reaches the retention age; **Bucket Lock** makes the policy permanent (compliance) at no extra charge (Exam 4 · Q25), (Exam 6 · Q80), (Exam 3 · Q52), (Exam 6 · Q81).
- **Object Lifecycle Management** changes storage class or deletes objects by age, declaratively. Reviewed 14 days then yearly → **Coldline** at 14 days (Exam 4 · Q25), (Exam 6 · Q80). Rare after 3 years → **Archive** at 3 years (Exam 3 · Q52), (Exam 6 · Q81). Delete after 10 days → a lifecycle **`Delete`** rule with `age: 10`, on **Standard** (no minimum storage duration) (Exam 6 · Q12).
- Minimum storage durations: Nearline 30 days, Coldline 90, Archive 365. Soft delete keeps deleted objects for 7 days by default; disable it when recovery isn't needed.
- **Deleting millions of objects quickly and reusing the bucket** → **batched JSON API deletions** from the job, checking each result. `gcloud storage rm --recursive gs://BUCKET/` also removes the bucket; lifecycle rules run asynchronously (Exam 6 · Q20).
- **Signed URLs** give **time-limited access to one object for one operation**, to anyone holding the URL, **without a Google account**. The app checks its own rules first, then issues the URL (V4, up to 7 days).
  - Download for a limited period (Exam 2 · Q41); shares with outsiders that expire (Exam 5 · Q47); 2-hour transcript links (Exam 6 · Q5); anonymous visitors approved by the app (Exam 6 · Q58).
  - Read, write or delete for 24 hours, some users without Google accounts (Exam 5 · Q53).
  - **Large uploads**: App Engine requests are capped at 32 MB, so a 500-MB upload goes **straight to Cloud Storage with a signed URL** (Exam 1 · Q13).
- **Customer-supplied encryption keys (CSEK)**: every request must send the algorithm (`AES256`), the **base64 key** and the **base64 SHA-256 hash of the key**. A 4xx on download most likely means the hash was missing (Exam 4 · Q31). **CMEK** keeps keys in Cloud KMS instead.

### Feature comparison

| Feature | Solves | Doesn't solve | Source |
|---|---|---|---|
| Retention policy / Bucket Lock | "Keep N years", no deletion | Cost | (Exam 3 · Q52), (Exam 4 · Q25) |
| Lifecycle `SetStorageClass` | Cost of aging data | Retention | (Exam 6 · Q80), (Exam 6 · Q81) |
| Lifecycle `Delete` | Automatic cleanup | Immediate deletion | (Exam 6 · Q12) |
| Object Versioning | Accidental overwrite | Retention, cost | (Exam 3 · Q52) |
| IAM Conditions | Who can access, until when | Retention | (Exam 6 · Q81) |
| Signed URL | Temporary per-object access without a Google account | Ongoing service access | (Exam 6 · Q58), (Exam 5 · Q53) |

### Decision rules
- "Keep 7 years" + "rarely read later" → **retention policy + lifecycle transition** (Exam 3 · Q52), (Exam 6 · Q81).
- A lifecycle rule and a script doing the same thing → **pick the lifecycle rule** (Exam 4 · Q25), (Exam 6 · Q80).
- "No Google account", "expires", "single object" → **signed URL** (Exam 5 · Q47), (Exam 6 · Q5).
- "Large upload through App Engine" → **signed URL upload** (Exam 1 · Q13).

### Traps
- Nearline costs more than Coldline for yearly access (Exam 4 · Q25).
- JWTs for users have nothing to do with storage class or retention (Exam 6 · Q80).
- A Cloud Scheduler job moving objects to another bucket is custom code that lifecycle already does (Exam 6 · Q81).
- `allUsers`, `allAuthenticatedUsers` or ACLs make objects public or don't expire (Exam 6 · Q58), (Exam 5 · Q47).
- Signed policy documents are for HTML form uploads (Exam 5 · Q47).
- Handing out service account keys or Token Creator rights instead of URLs leaks credentials (Exam 5 · Q53).
- IAP needs Google identities; Cloud Armor IP allowlists don't identify visitors (Exam 6 · Q58).
- A temporary bucket, an email attachment or an expiring cookie aren't download links that expire on their own (Exam 2 · Q41).
- Multipart uploads still pass through App Engine's 32-MB limit (Exam 1 · Q13).
- Sending the base64 key or the hash is required, not the cause of a CSEK error (Exam 4 · Q31).

---

## ⚠️ Questionable answers

| Item | Issue |
|---|---|
| **(Exam 1 · Q8)** | The key pairs `nam-eur-asia1` with "at least one node", but "at least three nodes" is equally valid: node count adds capacity, not replicas. The explanation says so. Pick the multi-continent configuration with confidence; the capacity pick is a coin toss. |
| **(Exam 4 · Q29)** / **(Exam 6 · Q66)** | Same Cloud Shell scenario, different keys. Google's classic version keys the Persistent Disk on a VM, which (Exam 4 · Q29) follows (filesystem access). (Exam 6 · Q66) keys a Cloud Storage bucket because the scripts write complete files and team members need access. Read the cue. |
| **(Exam 3 · Q20)** | Knative serving on GKE Enterprise (formerly Cloud Run for Anthos) is still documented, but Google's docs also describe migrating those workloads to Cloud Run, so expect this option to age. Learn the key for hybrid questions. |
| **(Exam 2 · Q47)** | Keyed with a Serverless VPC Access connector. Google now recommends Direct VPC egress for Cloud Run; if both are offered, prefer Direct VPC egress. |

---

## Last-minute cheat sheet

- Stateless + bursty + cheap → **Cloud Run (+ Firestore)** (Exam 2 · Q23), (Exam 6 · Q82). Knative → **Cloud Run** (Exam 3 · Q31). Long gRPC streams → **Cloud Run service** with a longer timeout (Exam 4 · Q22).
- Static site → **Cloud Storage bucket** (Exam 1 · Q20). Fixed startup data → **bake into the image** (Exam 3 · Q17). Maven → **Jib** (Exam 3 · Q34).
- Zone-proof GKE → **regional cluster** (Exam 3 · Q22). Five nines worldwide → **multi-continent Spanner** (Exam 1 · Q8). Bigtable failover → **multi-cluster routing** (Exam 5 · Q52).
- Health checks fail → **ingress from `130.211.0.0/22`, `35.191.0.0/16`** (Exam 1 · Q4). GKE HTTP(S) LB → **Ingress**, new domain → **host rule** (Exam 2 · Q9), (Exam 3 · Q8).
- Cloud Run custom domain → **global external ALB** (Exam 6 · Q44). Lower TTFB → **Premium Tier global ALB** (Exam 5 · Q48).
- Sessions → **Memorystore**; carts → **Firestore** (Exam 2 · Q40). Hot reads → **cache-aside in Redis** (Exam 6 · Q6). Leaderboard → **sorted set** (Exam 6 · Q41).
- Monolith → **strangler fig**, start with the **least coupled feature** (Exam 1 · Q35), (Exam 2 · Q46). Low bandwidth or streaming → **gRPC** (Exam 1 · Q24), (Exam 6 · Q1).
- Daily quota per tier → **Apigee Quota + API keys** (Exam 5 · Q40). Auth + quotas + metrics → **Cloud Endpoints / API management** (Exam 6 · Q52).
- Same-response confirmation → **synchronous HTTP** (Exam 6 · Q45). Fan-out → **one topic, a subscription per consumer** (Exam 3 · Q19). Branching steps → **Workflows `switch`** (Exam 5 · Q23).
- Team limits on GKE → **namespace + ResourceQuota + requests/limits** (Exam 2 · Q42). Interruptible → **Spot Pods** (Exam 6 · Q47).
- Limit blast radius → **canary**; single cutover → **blue/green**; full load, no impact → **mirroring**; sales impact → **A/B weights**; named users → **feature flag** (Exam 1 · Q12), (Exam 2 · Q11), (Exam 2 · Q17), (Exam 4 · Q24), (Exam 5 · Q36).
- `403` from code → role on the **resource** for the **runtime SA** (Exam 1 · Q38). Deployer → **actAs** (Exam 2 · Q24). External CI → **Workload Identity Federation** (Exam 5 · Q54).
- GKE → Google APIs → **Workload Identity Federation for GKE**, no keys (Exam 2 · Q44), (Exam 6 · Q77). Secrets hidden from Kubernetes → **Secret Manager** (Exam 6 · Q75).
- User's own data → **OAuth client ID + code flow** (Exam 6 · Q64). Employees only → **IAP + group + validate JWT** (Exam 2 · Q19). External IdP for people → **Workforce IF** (Exam 5 · Q42).
- Encrypt pod traffic → **Cloud Service Mesh strict mTLS** (Exam 2 · Q58). Path-based `403` → **AuthorizationPolicy** (Exam 6 · Q84). Exfiltration → **one VPC-SC perimeter** (Exam 3 · Q44).
- Scan images → **Container Scanning API** (Exam 6 · Q90). Scan the live site → **Web Security Scanner** (Exam 3 · Q42). Only approved images → **Binary Authorization** (Exam 4 · Q30); emergency → **breakglass** (Exam 6 · Q21).
- Existing MySQL → **Cloud SQL** (Exam 4 · Q23). Flexible fields / offline mobile → **Firestore** (Exam 1 · Q39), (Exam 5 · Q21). Global transactions → **Spanner** (Exam 6 · Q102). Analytics now → **stream into BigQuery** (Exam 2 · Q57).
- Schema: **interleave + index** (Exam 1 · Q46), **ID then timestamp** in Bigtable (Exam 1 · Q49), **subcollections** in Firestore (Exam 6 · Q54).
- Keep N years → **retention policy / Bucket Lock**; cut cost → **lifecycle rule** (Exam 3 · Q52), (Exam 4 · Q25). Temporary access without a Google account → **signed URL** (Exam 6 · Q58).
