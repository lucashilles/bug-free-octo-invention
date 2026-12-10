# Domain 1 — Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications

168 questions. Answers are collapsed — try each question before expanding it.

## Quick-review: memory hooks

- **One website, alternative designs: versions plus traffic splitting.** *(Q1.2)*
- **Probe → backend VM: ingress rule, probe source ranges.** *(Q1.4)*
- **Configuration sets geography; nodes supply capacity.** *(Q1.8)*
- **Canary: expose a few, observe, then expand.** *(Q1.12)*
- **App Engine authorizes; Cloud Storage receives.** *(Q1.13)*
- Freshness can wait → stale read. One retrieval call → single-read method. *(Q1.17)*
- Static files + minimal setup → Cloud Storage. *(Q1.20)*
- Optional dependency → asynchronous request → graceful fallback. *(Q1.22)*
- Mobile clients + compact messages + generated stubs → gRPC. *(Q1.24)*
- Can wait → batch priority. Must isolate → separate capacity. *(Q1.25)*
- Group by a key → hash table of running totals. *(Q1.27)*
- **Filter the rows, authorize the view, share the results.** *(Q1.28)*
- **VM discovery: instance, zone, project,**`**.internal**`**.** *(Q1.30)*
- **One prepared disk, many readers, no startup dataset copy.** *(Q1.32)*
- A user’s private Drive requires that user’s authorization. *(Q1.33)*
- **Extract, validate, replace, repeat.** *(Q1.35)*
- **Cloud Storage is the image origin. Cloud CDN serves cached copies.** *(Q1.36)*
- **Grant the role to the identity making the request, on the resource it calls.** *(Q1.38)*
- **One user ID, one document, optional fields as needed.** *(Q1.39)*
- Interleave by customer. Index by phone number. *(Q1.46)*
- **The account prefix groups events. The timestamp suffix orders them.** *(Q1.49)*
- Lower the CPU target for headroom. Match the initialization period to measured startup. *(Q1.56)*
- Dataset location controls placement. DML controls which rows remain active. *(Q1.57)*
- Upload complete → `OBJECT_FINALIZE` → Pub/Sub. *(Q2.2)*
- Attach the identity where the code runs. Grant access where the topic lives. *(Q2.6)*
- Keep the Hadoop jobs. Move durable data to Cloud Storage. *(Q2.8)*
- GKE Ingress for HTTP routing. `LoadBalancer` Service for network passthrough. *(Q2.9)*
- Attach the identity. Let ADC obtain the token. *(Q2.10)*
- Deploy both versions. Switch traffic. Keep the previous version ready for rollback. *(Q2.11)*
- The VM signals. The worker cleans up. *(Q2.13)*
- For full-load testing before cutover, copy every request and keep the current backend answering. *(Q2.17)*
- IAP checks the group. The backend checks the signature. *(Q2.19)*
- For intermittent traffic, check what keeps running when requests stop. *(Q2.23)*
- `actAs` attaches the identity. The runtime role governs what it can access. *(Q2.24)*
- Use the namespace to scope the tenant. Use NetworkPolicies to control who can connect. *(Q2.25)*
- Web traffic through the load balancer. SSH through IAP. *(Q2.30)*
- The service name identifies what to call. The header selects which implementation handles it. *(Q2.35)*
- Expire the session by session ID. Restore the cart by user ID. *(Q2.40)*
- One file, one download link, one expiration. *(Q2.41)*
- Size each workload with requests and limits. Cap each team with a namespace quota. *(Q2.42)*
- Version infrastructure in Git, deploy it with Cloud Build, and run the application on serverless compute. *(Q2.43)*
- The Pod uses a Kubernetes ServiceAccount. Google Cloud IAM grants access to the resource. *(Q2.44)*
- Start with fewer dependencies and a smaller business impact if the cutover fails. *(Q2.46)*
- Cloud Run needs an egress path to the VPC. Cloud SQL needs a private IP reachable from that VPC. *(Q2.47)*
- Define the contract for callers. Scale the service for demand. *(Q2.49)*
- Public endpoint, employee-only access through IAP. *(Q2.54)*
- Stream the row, confirm the write, then respond. *(Q2.57)*
- Inject the proxies. Enforce `STRICT` to reject plaintext. *(Q2.58)*
- Pull when ready. Apply by sequence. *(Q3.1)*
- Flexible documents, indexed sorts, strongly consistent reads. *(Q3.4)*
- Client ID identifies the app. Consent and scope authorize the action. *(Q3.5)*
- One frontend IP, one Ingress, one host rule per domain. *(Q3.8)*
- Group for access. Project ID for the CLI target. *(Q3.11)*
- Set the endpoint at launch. Read it from metadata at runtime. *(Q3.12)*
- Bursty HTTP traffic and quiet idle periods point to Cloud Run. *(Q3.13)*
- Enable federation, link the accounts, and run each Pod as its own identity. *(Q3.14)*
- Start small. Measure the canary. Advance on a pass. *(Q3.16)*
- Fixed at release time? Package it at build time. *(Q3.17)*
- One event, one topic, one subscription per independent action. *(Q3.19)*
- The fleet spans environments. Knative serving scales replicas with requests. *(Q3.20)*
- Scan the image. Attest the digest. Enforce at admission. *(Q3.21)*
- Regional control plane for the API. Multi-zone replicas for users. *(Q3.22)*
- Keep the container and revision workflow. Move serving to Cloud Run. *(Q3.31)*
- Supported Python, bursty traffic, frequent releases → App Engine standard. *(Q3.33)*
- Maven builds the app. Jib builds the image. GKE runs it. *(Q3.34)*
- Shared writable files across GKE nodes point to Filestore and `ReadWriteMany`. *(Q3.35)*
- Same caller, same port, different path result? Check Istio authorization. *(Q3.36)*
- Separate the projects. Separate the principals. Scope key use to the service. *(Q3.38)*
- Kubernetes Secret delivers the credential. Cloud KMS protects it at rest. *(Q3.39)*
- Sign-In identifies the caller. Invoker grants the call. *(Q3.40)*
- Web Security Scanner finds web vulnerabilities. Cloud Armor filters incoming traffic. *(Q3.42)*
- Private IP for SQL connections. A shared perimeter for managed APIs. *(Q3.44)*
- Cache at the edge. Replicate at the origin. *(Q3.46)*
- Managed Cloud Service Mesh operates the mesh. Strict mTLS protects the calls. *(Q3.51)*
- Retain for seven years. Transition to Archive after three. *(Q3.52)*
- HTTPS protects the connection. IAP checks who’s connecting. *(Q3.55)*
- Choose the bucket region for residency. Match the compute region for transfer cost. *(Q4.5)*
- The Pod selects the identity, IAM grants access, and ADC supplies the credentials. *(Q4.7)*
- Size for peak CPU. Verify with latency. *(Q4.9)*
- Push to Artifact Registry, scan with Artifact Analysis, and review by digest. *(Q4.13)*
- Check three things in every IAM grant: the identity, the permissions, and the resource. *(Q4.14)*
- For long gRPC calls on Cloud Run, check HTTP/2, timeout, and concurrency. *(Q4.22)*
- Match the database engine first. Size it for the workload second. *(Q4.23)*
- Weights divide live traffic. Mirroring copies it. *(Q4.24)*
- Lifecycle rules move objects between classes. Retention policies keep them. *(Q4.25)*
- Keep the file operations. Change the disk lifecycle. *(Q4.29)*
- Cloud Build builds it. Artifact Registry stores it. Binary Authorization decides if it can run. *(Q4.30)*
- CSEK download headers carry the algorithm, the key, and the key’s hash. *(Q4.31)*
- One namespace per team. Scope access and quota to that namespace. *(Q4.36)*
- Attach the identity in Project A. Grant object creation on the bucket in Project B. *(Q4.38)*
- Envoy routes REST traffic. Google’s probers check GKE backend health. *(Q4.41)*
- Keep both versions running. Use routing weights to control exposure. *(Q4.42)*
- Push the image. Check the scan. Read findings by digest. *(Q4.47)*
- Same period, stable groups, one sales metric. *(Q4.51)*
- Register at deploy time. Resolve at runtime. *(Q4.52)*
- One profile document. One post document per post. *(Q5.3)*
- The load balancer handles TLS. IAP handles user access. *(Q5.4)*
- Envoy routes. Google Cloud probes. *(Q5.9)*
- Firestore replicates across zones. The mobile SDK caches across disconnects. *(Q5.18)*
- Cache offline. Sync on reconnect. Listen for changes. *(Q5.21)*
- Capture the response. Switch to the next step. *(Q5.23)*
- Grant by environment. Review by proxy. *(Q5.27)*
- Public service, anonymous access. Restricted service, IAP. *(Q5.34)*
- Scan for findings. Sign the approval. Enforce at deployment. *(Q5.35)*
- Split by traffic share. Flag by customer identity. *(Q5.36)*
- Cache hits save queries. Backoff spaces retries. *(Q5.37)*
- Deploy at zero. Start small. Increase when healthy. *(Q5.38)*
- Quota counts daily usage. SpikeArrest limits bursts. *(Q5.40)*
- Workforce for people. Workload for software. *(Q5.42)*
- Already containerized and no cluster requirement? Think Cloud Run. *(Q5.43)*
- Get and connect. On Windows, use TCP. *(Q5.45)*
- One document, one signed link, one expiration. *(Q5.47)*
- DNS selects an address. Passthrough forwards packets. A global Application Load Balancer terminates connections at the edge. *(Q5.48)*
- Cloud Run serves gRPC. Pub/Sub hands off the work. *(Q5.49)*
- A VM creation event triggers a check of that VM. *(Q5.50)*
- Replication copies data. Multi-cluster routing switches traffic. *(Q5.52)*
- Sign one object, one operation, and one expiration. *(Q5.53)*
- Keep the workspace. Federate the run identity. *(Q5.54)*
- Confirm the seat when the reservation commits. *(Q5.55)*
- REST requests use sidecars. Health checks use prober IPs. *(Q5.57)*
- Cloud Run gRPC runs over HTTP/2. Stream when the receiver can use messages as they arrive. *(Q6.1)*
- One private object, one download operation, one expiration time: use a signed URL. *(Q6.5)*
- Frequent reads and a freshness window: cache the popular records and fetch misses from the source. *(Q6.6)*
- Keep both credentials valid until every consumer switches. *(Q6.11)*
- Short-lived files: Standard storage plus an age-based delete rule. *(Q6.12)*
- Bind the IAM account, annotate the Kubernetes account, and assign it to the Pod. *(Q6.13)*
- Production-only trust: require the attestation on the production cluster’s admission rule. *(Q6.14)*
- Eventarc starts it. Workflows sequences it. Functions process it. *(Q6.15)*
- Cloud Armor filters traffic. Apigee checks API permissions. *(Q6.18)*
- Stale image findings? Pull the digest, then query the occurrences. *(Q6.19)*
- Batch the deletes, check each result, keep the bucket. *(Q6.20)*
- Approved emergency deployment: use breakglass and record the reason. *(Q6.21)*
- Atomic updates across rows and automatic expiry: Spanner with TTL. *(Q6.25)*
- Send writes to the primary and lag-tolerant reads to replicas. *(Q6.31)*
- To run a job and wait for it, use the job’s `run` connector. *(Q6.35)*
- Lifecycle events tell you when to check. VM status tells you what to cache. *(Q6.37)*
- Firestore keeps previously loaded game screens available offline. BigQuery supports analysis of player behavior. *(Q6.40)*
- Player ID is the member. Score is the sort value. *(Q6.41)*
- Cloud Build packages the service. Cloud Run runs it. *(Q6.43)*
- DNS finds the frontend. The URL map finds the backend. *(Q6.44)*
- Confirm the seat after the reservation commits. *(Q6.45)*
- Count searches by customer. Replenish on booking. Reset every 24 hours. *(Q6.46)*
- Use Spot for workloads that can wait or restart. *(Q6.47)*
- Publisher on the topic. Subscriber on the subscription. *(Q6.50)*
- Pub/Sub receives. Dataflow transforms. Firestore serves current state. BigQuery analyzes history. *(Q6.51)*
- Cloud Endpoints checks who is calling, tracks how much they call, and reports how the API responds. *(Q6.52)*
- One room document. One message document per message. *(Q6.54)*
- Spread out retries and serve local data only while it is fresh enough. *(Q6.57)*
- Approve the request, then sign the object read. *(Q6.58)*
- An open stream counts as an active request. Size the timeout for the longest call. *(Q6.61)*
- Google returns the code. The backend trades it for the token. Cloud Storage receives the token. *(Q6.64)*
- For durable shared files, choose a project bucket with IAM. *(Q6.66)*
- Assign the Pod an identity and let the client library obtain the token. *(Q6.72)*
- Keep the payload in Secret Manager and give the Pod an identity to retrieve it. *(Q6.75)*
- Match the header to choose the cohort. Keep the stable route ready for rollback. *(Q6.76)*
- Enable federation on the cluster. Link each workload to its own IAM identity. *(Q6.77)*
- Lock for seven years. Transition after two weeks. *(Q6.80)*
- Retain for seven years. Archive after three. *(Q6.81)*
- Scale the app to zero. Keep the data in Firestore. *(Q6.82)*
- Same Pods, same port, different path? Check Istio authorization rules. *(Q6.84)*
- Shared writable files across GKE nodes call for Filestore with `ReadWriteMany`. *(Q6.89)*
- Push the image. Scan its packages. *(Q6.90)*
- Route with the load balancer. Apply API policies with Cloud Endpoints. *(Q6.96)*
- Cloud Run revisions handle releases. Autoscaling handles traffic peaks. *(Q6.98)*
- Use Pub/Sub to hand off work. Use Firestore to keep order state. *(Q6.101)*
- Global point trades need atomic transfers and consistent balances. *(Q6.102)*
- Start with a small traffic share. Promote when the revision is healthy. *(Q6.103)*
- One Cloud Run service, three revisions, one traffic split. *(Q6.104)*

## Questions

### Exam 1 · Q2

Your website currently runs on Compute Engine. The marketing team wants to compare conversion rates across three alternative website designs.

Which approach is the best fit?

- A. Move the website to App Engine and distribute traffic among its versions.
- B. Publish the three website designs as separate App Engine services.
- C. Move the website to Cloud Run functions and configure traffic splitting.
- D. Publish the three website designs as separate Cloud Run functions.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Move the website to App Engine and distribute traffic among its versions.

**Correct Answer**

**A. Move the website to App Engine and distribute traffic among its versions.**

**Exam Reasoning Explanation**

The designs represent alternatives for the same website. App Engine supports deploying them as versions of one service and assigning a percentage of incoming traffic to each version.

This directly supports the experiment. Creating separate services or functions alone does not configure how visitors are assigned to the designs.

**Key Exam Clues**

  * **“Three alternative website designs”** — Deploy alternatives that visitors can experience concurrently.

  * **“Compare conversion rates”** — Distribute visitors across variants and record outcomes for each.

  * **“Distribute traffic among its versions”** — Provides the routing mechanism needed for the experiment.

**Why This Is Correct**

App Engine explicitly supports traffic splitting across two or more versions within a service for A/B testing. Deploy each design as a version, then configure the desired allocation.

Cookie-based splitting helps a returning browser receive a consistent version while its assignment and the allocation remain unchanged. Analytics must separately measure conversion rates; traffic splitting does not calculate them.

**Why the Other Options Are Not the Best Fit**

**Option B — Technically Possible but Not Best:** Separate services can host the designs, but their creation does not distribute visitors among them. Additional routing or experiment-assignment logic would be needed.

**Option C — Technically Possible but Not Best:** Modern Cloud Run functions **do support traffic splitting** through their underlying Cloud Run services. This is a feasible alternative, particularly for an existing function-based application. App Engine’s website versions and cookie-based allocation provide the more direct fit for the experiment described. C must not be rejected as technically unsupported.

**Option D — Technically Possible but Not Best:** Separate HTTP functions could serve the designs, but creating them does not establish a shared traffic allocation or consistent visitor assignment.

**Exam Trap**

Do not rely on the historical claim that functions cannot split traffic. **Cloud Run functions support it; first-generation functions do not.**

Consequently, A is the strongest conventional answer, but the generation-unspecified legacy wording does not establish that C is impossible. The distinction is architectural fit, rather than exclusive feature availability.

**Foundation Concept**

For website experiments, separate **variant hosting** , **visitor assignment** , and **outcome measurement**. App Engine versions host the alternatives, traffic splitting assigns visitors, and analytics measures conversions.

**Real-World Connection**

A retailer deploys three checkout designs as versions of one App Engine service. It configures cookie-based allocation and records the displayed design alongside completed purchases to compare conversion rates.

**Memory Hook**

**One website, alternative designs: versions plus traffic splitting.**

**30-Second Exam Takeaway**

Choose App Engine versions with traffic splitting for this website experiment. Distinguish versions from separate services, and remember that modern Cloud Run functions also offer traffic splitting.

**Official References**

  * [**App Engine — Splitting traffic**](https://docs.cloud.google.com/appengine/docs/standard/splitting-traffic) — Documents testing across versions, percentage allocation, and cookie-based assignment. 

  * [**App Engine — How requests are routed**](https://docs.cloud.google.com/appengine/docs/standard/how-requests-are-routedm) — Explains routing to services and versions. 

  * [**Cloud Run — Compare Cloud Run functions**](https://docs.cloud.google.com/run/docs/functions/comparison) — Confirms traffic splitting support for current functions and its absence in first-generation functions. 

  * [**Cloud Run — Rollbacks, gradual rollouts, and traffic migration**](https://docs.cloud.google.com/run/docs/rollouts-rollbacks-traffic-migration) — Documents percentage-based routing across revisions.

</details>

---

### Exam 1 · Q4

An HTTP Application Load Balancer has been deployed using the following command listing:
    
          1. export NAME=load-balancer
      2.  
      3. # Provision the network
      4. gcloud compute networks create ${NAME}
      5.  
      6. # Provision the backend VM
      7. gcloud compute instances create ${NAME}-backend-instance-1 --subnet ${NAME} --no-address
      8.  
      9. # Configure the unmanaged instance group
      10. gcloud compute instance-groups unmanaged create ${NAME}-i
      11. gcloud compute instance-groups unmanaged set-named-ports ${NAME}-i --named-ports http:80
      12. gcloud compute instance-groups unmanaged add-instances ${NAME}-i --instances ${NAME}-backend-instance-1
      13.  
      14. # Configure the HTTP health check
      15. gcloud compute health-checks create http ${NAME}-http-hc --port 80
      16.  
      17. # Configure the global backend service
      18. gcloud compute backend-services create ${NAME}-http-bes --health-checks ${NAME}-http-hc --protocol HTTP --port-name http --global
      19. gcloud compute backend-services add-backend ${NAME}-http-bes --instance-group ${NAME}-i --balancing-mode RATE --max-rate 10000 --capacity-scaler 1.0 --global --instance-group-zone us-east1-d
      20.  
      21. # Configure request routing and the frontend
      22. gcloud compute url-maps create ${NAME}-http-urlmap --default-service ${NAME}-http-bes
      23. gcloud compute target-http-proxies create ${NAME}-http-proxy --url-map ${NAME}-http-urlmap
      24. gcloud compute forwarding-rules create ${NAME}-http-fw --global --ip-protocol TCP --target-http-proxy ${NAME}-http-proxy --ports 80

The backend VM fails its health checks on port 80, and the load balancer does not forward application requests to it. Which command best addresses the missing network access configuration?

- A. `gcloud compute instances add-access-config ${NAME}-backend-instance-1`
- B. `gcloud compute instances add-tags ${NAME}-backend-instance-1 --tags http-server`
- C. `gcloud compute firewall-rules create allow-lb --network load-balancer --allow tcp --source-ranges 130.211.0.0/22,35.191.0.0/16 --direction INGRESS`
- D. `gcloud compute firewall-rules create allow-lb --network load-balancer --allow tcp --destination-ranges 130.211.0.0/22,35.191.0.0/16 --direction EGRESS`

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. `gcloud compute firewall-rules create allow-lb --network load-balancer --allow tcp --source-ranges 130.211.0.0/22,35.191.0.0/16 --direction INGRESS`

**Correct Answer**

**C.**`**gcloud compute firewall-rules create allow-lb --network load-balancer --allow tcp --source-ranges 130.211.0.0/22,35.191.0.0/16 --direction INGRESS**`

**Exam Reasoning Explanation**

Health checks initiate connections **to the backend VM** , so the necessary permission is an ingress allow rule. The deployment listing does not create that rule.

Option C permits incoming TCP connections from Google’s relevant source ranges. It includes port 80 because `--allow tcp`, without a port restriction, permits all TCP destination ports.

**Key Exam Clues**

  * **“Fails its health checks on port 80”** — The probes must reach the backend’s HTTP listener.

  * **No firewall creation command appears** — Configuring a health check does not automatically authorize its traffic.

  * `**--source-ranges**`**and**`**--direction INGRESS**` — The rule must match connections arriving from Google’s infrastructure.

**Why This Is Correct**

Option C creates the required ingress rule in the `load-balancer` network. Current documentation identifies `35.191.0.0/16` for IPv4 health-check probes and both listed ranges for GFE proxy traffic to instance-group backends.

Because the command specifies neither target tags nor target service accounts, it applies to all instances in that network, including the backend VM.

**Why the Other Options Are Not the Best Fit**

**Option A — Different Use Case:** `add-access-config` assigns an external IP address to the VM. It does not create the ingress firewall permission required by the health checks. These backends do not need individual external IP addresses.

**Option B — Incorrect:** Adding the `http-server` tag only makes the VM eligible for rules targeting that tag. It does not create a firewall rule, and no corresponding ingress rule is shown.

**Option D — Incorrect:** This permits outbound traffic **to** the listed destination ranges. The missing permission concerns inbound connections **from** those ranges.

**Exam Trap**

Recognize the direction from the backend VM’s perspective: probes arrive, so use **INGRESS with source ranges**.

The listing creates no firewall rule, so nothing allows the probes in. C addresses that missing configuration.

**Foundation Concept**

A health check defines how backend health is evaluated. A firewall rule determines whether the probes can reach that backend. Both must be configured correctly.

**Real-World Connection**

An application team deploys backend VMs without external IP addresses. It permits Google’s probes and proxies through an ingress rule, restricted to the backend instances and required application ports.

**Memory Hook**

**Probe → backend VM: ingress rule, probe source ranges.**

**30-Second Exam Takeaway**

When load balancer backends fail health checks, inspect ingress permissions for the applicable probe ranges and health-check port. C is the best listed answer, although a production rule should normally restrict access to TCP port 80 and the intended backend targets.

**Official References**

  * [**Cloud Load Balancing — Firewall rules**](https://docs.cloud.google.com/load-balancing/docs/firewall-rules) — Documents required ingress permissions and probe/proxy source ranges. 

  * [**Google Cloud CLI — Create firewall rules**](https://docs.cloud.google.com/sdk/gcloud/reference/compute/firewall-rules/create) — Explains source ranges, direction, unrestricted TCP ports, and default targets. 

  * [**VPC — Add network tags**](https://docs.cloud.google.com/vpc/docs/add-remove-network-tags) — Explains how tags select the VMs to which existing firewall rules apply. 

  * [**Google Cloud CLI — Add an access configuration**](https://docs.cloud.google.com/sdk/gcloud/reference/compute/instances/add-access-config) — Documents the external-IP operation in option A.

</details>

---

### Exam 1 · Q8

Your company is expanding a popular application beyond its current United States user base. The database must support 99.999% availability while minimizing read latency for users around the world.

Which two actions should you take? (Choose two.)

- A. Deploy a multi-region Spanner instance using the `nam-eur-asia1` configuration.
- B. Deploy a multi-region Spanner instance using the `nam3` configuration.
- C. Provision the Spanner instance with at least three nodes.
- D. Provision the Spanner instance with at least one node.
- E. Deploy at least two independent Spanner instances in separate regions, each with at least one node.
- F. Configure a Dataflow pipeline to replicate data between separate databases.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Deploy a multi-region Spanner instance using the `nam-eur-asia1` configuration. **|** D. Provision the Spanner instance with at least one node.

**Correct Answer**

**A. Deploy a multi-region Spanner instance using the**`**nam-eur-asia1**`**configuration.**

**D. Provision the Spanner instance with at least one node.**

**Exam Reasoning Explanation**

A supplies the appropriate geographic distribution: `nam-eur-asia1` places replicas across North America, Europe, and Asia. Multi-region Spanner instances have a 99.999% availability SLA.

D provides a valid capacity allocation without assuming that three compute nodes are required for availability. However, **the capacity choices overlap** : C is also technically valid, and the stated workload does not establish the required node count. A and D are the conventional best-fit pair after correcting the configuration identifier.

**Key Exam Clues**

  * **“99.999% availability”** — Select a configuration covered by Spanner’s multi-region availability SLA.

  * **“Users around the world”** — Replica geography matters; a multi-region configuration confined to the US does not provide equivalent global proximity.

  * **No quantified workload requirements** — Do not infer a three-node capacity requirement from popularity alone.

**Why This Is Correct**

**Option A:** The documented configuration is `nam-eur-asia1`. It includes US read-write regions and read-only replicas in Belgium and Taiwan. Multi-region configurations currently require Spanner Enterprise Plus.

**Option D:** A Spanner node is a logical compute-capacity unit, not one physical server or one replica. A one-node instance still receives the replication topology associated with its configuration. Actual capacity must be sized for workload and storage requirements.

**Why the Other Options Are Not the Best Fit**

**Option B — Technically Possible but Not Best:** Base configuration `nam3` provides multi-region availability, but its predefined replicas are in the United States. Adding overseas replicas would require additional configuration not specified here.

**Option C — Technically Possible but Not Best:** Three nodes can be an appropriate production allocation, but they are not a prerequisite for the multi-region SLA. Without workload or cost constraints, this option cannot be categorically excluded in favor of D.

**Option E — Incorrect:** Independent instances do not automatically replicate the same database or form one managed multi-region database. Their creation alone does not establish the required architecture.

**Option F — Different Use Case:** Dataflow supports data movement and replication pipelines. Such a pipeline does not itself provide Spanner’s native multi-region replication and database availability SLA.

**Exam Trap**

The configuration identifier in the supplied choice is misspelled; the revised option uses the documented `**nam-eur-asia1**`.

Also, **compute nodes are not replicas**. Neither a three-node minimum nor a universal one-node minimum should be memorized: fractional-node capacity is supported. Because C and D overlap, this item does not establish a fully exclusive answer pair.

**Foundation Concept**

Spanner’s **instance configuration determines replica geography** , while **compute capacity determines available processing resources**. Increasing node count does not increase the replica count for a fixed configuration.

**Real-World Connection**

A company selects a configuration spanning the US, Europe, and Asia, then load-tests its workload to determine capacity. It also places application resources near its users; replica placement alone does not guarantee the lowest latency for every read pattern.

**Memory Hook**

**Configuration sets geography; nodes supply capacity.**

**30-Second Exam Takeaway**

Choose the documented global Spanner configuration for geographic distribution and five-nines availability. Select A and D as the conventional pair, while recognizing that the question does not justify excluding a larger capacity allocation.

**Official References**

  * [**Spanner — Instance configurations**](https://docs.cloud.google.com/spanner/docs/instance-configurations) — Documents `nam-eur-asia1`, `nam3`, replica locations, and edition requirements. 

  * [**Spanner — Service Level Agreement**](https://cloud.google.com/spanner/sla) — Specifies the 99.999% multi-region availability objective. 

  * [**Spanner — Compute capacity, nodes, and processing units**](https://docs.cloud.google.com/spanner/docs/compute-capacity) — Distinguishes compute capacity from replication and describes fractional-node instances. 

  * [**Dataflow — Overview**](https://docs.cloud.google.com/dataflow/docs/overview) — Describes pipeline processing and data-replication use cases.

</details>

---

### Exam 1 · Q12

Some defects in your production application become apparent only after a new release starts serving real users. You need to reduce the impact of these defects and limit how many users encounter them.

Which deployment strategy should you choose?

- A. Use a blue/green deployment.
- B. Use a canary deployment.
- C. Use a rolling deployment.
- D. Use a recreate deployment.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Use a canary deployment.

**Correct Answer**

**B. Use a canary deployment.**

**Exam Reasoning Explanation**

The new release needs validation with real production traffic, while limiting initial exposure. A canary deployment sends a small portion of traffic to the new version and keeps the stable version serving the remainder.

Evaluate the canary before expanding its traffic allocation. If problems appear, stop the rollout and return traffic to the stable version.

**Key Exam Clues**

  * **“Only after … serving real users”** — Validation must include production traffic.

  * **“Reduce the impact”** — Detect regressions before expanding the release.

  * **“Limit how many users encounter them”** — Begin with limited exposure.

**Why This Is Correct**

Canary deployment explicitly supports releasing a new version to a subset of production traffic before completing the rollout. Monitoring errors, latency, and relevant application outcomes provides evidence for advancing or stopping the release.

This directly addresses defects that preproduction testing does not reveal.

**Why the Other Options Are Not the Best Fit**

**Option A — Technically Possible but Not Best:** Blue/green deployment maintains separate old and new environments and typically switches traffic between them. It supports rapid rollback, but a conventional full cutover exposes the production audience before traffic-dependent defects are discovered.

**Option C — Technically Possible but Not Best:** Rolling deployment gradually replaces application instances and can reduce disruption. However, gradual instance replacement alone does not establish an observation stage for a deliberately limited production audience. Canary deployment more directly targets that requirement.

**Option D — Different Use Case:** Recreate deployment stops the old application before starting the replacement. It provides no initial production subset for validation and can interrupt service.

**Exam Trap**

**Both rolling and canary deployments can be gradual.** The deciding distinction is controlled production exposure with evaluation before broader release, rather than gradual instance replacement alone.

**Foundation Concept**

Deployment risk depends partly on how much production traffic encounters an unproven version before problems are detected. Canary releases combine limited exposure, observation, and progressive expansion.

**Real-World Connection**

A team directs 5% of production requests to a new checkout version. If its error rate increases, the team returns that traffic to the stable version; otherwise, it progressively increases exposure.

**Memory Hook**

**Canary: expose a few, observe, then expand.**

**30-Second Exam Takeaway**

When defects require real production traffic to surface and user impact must be limited, choose canary deployment. Include monitoring and a clear decision to advance, pause, or roll back.

**Official References**

  * [**Cloud Deploy — Use a canary deployment strategy**](https://docs.cloud.google.com/deploy/docs/deployment-strategies/canary?) — Explains partial production releases and analysis before advancing rollout phases. 

  * [**Google Cloud — Deploying .NET apps: Deployment strategies**](https://docs.cloud.google.com/dotnet/docs/deploy-dotnet-applications) — Describes blue/green cutover, rolling replacement, and recreate behavior. 

  * [**Kubernetes — Deployments**](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) — Documents rolling updates and termination-before-replacement behavior for recreate deployments.

</details>

---

### Exam 1 · Q13

An internal file-upload API enforces a maximum file size of 500 MB. You need to migrate the API to App Engine while preserving support for uploads up to that limit.

Which approach should you use?

- A. Transfer the files using FTP.
- B. Transfer the files using cPanel.
- C. Use signed URLs for file uploads.
- D. Modify the API to accept multipart file uploads.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Use signed URLs for file uploads.

**Correct Answer**

**C. Use signed URLs for file uploads.**

**Exam Reasoning Explanation**

Keep upload authorization in App Engine, but let clients send file contents directly to Cloud Storage using signed URLs. This avoids passing a 500-MB payload through an App Engine request handler.

App Engine standard has a 32-MB incoming request limit. Direct uploads separate that platform limit from the API’s 500-MB business limit.

**Key Exam Clues**

  * **“500 MB”** — The API must accommodate files larger than App Engine standard’s request limit.

  * **“Internal … API”** — Authenticate and authorize callers before issuing upload permission.

  * **“Preserving … that limit”** — The direct-upload design must still enforce the maximum size.

**Why This Is Correct**

The App Engine API can issue a short-lived signed `PUT` URL for a specific Cloud Storage object. The client uploads directly to that destination.

To preserve the enforced size limit, include `x-goog-content-length-range` among the signed request headers, setting its upper bound to the existing API’s 500-MB limit in bytes. Cloud Storage rejects `PUT` requests outside that range, and signing the header binds the restriction to the authorized request.

**Why the Other Options Are Not the Best Fit**

**Option A — Different Use Case:** FTP transfers files through an FTP service. It does not provide the appropriate App Engine API upload architecture or address the request-handler limitation.

**Option B — Different Use Case:** cPanel provides hosting-account file-management tools. It does not supply an App Engine application upload mechanism that preserves this API’s requirements.

**Option D — Incorrect:** A single multipart HTTP request still contains the uploaded file in its request body. Changing the encoding alone does not bypass App Engine’s incoming request-size limit. Multipart form encoding is different from implementing a separate chunked-upload protocol.

**Exam Trap**

**A signed URL does not automatically enforce a 500-MB maximum.** Configure and sign the size restriction; checking only the size reported by the client is insufficient.

**Foundation Concept**

The application controls **who may upload and under what conditions** , while Cloud Storage receives the file bytes. This keeps large payloads outside application request handlers without making the bucket public.

**Real-World Connection**

An employee requests permission to upload an archive. The internal App Engine API authenticates the employee and returns a size-constrained signed URL. The employee’s client sends the archive directly to Cloud Storage.

**Memory Hook**

**App Engine authorizes; Cloud Storage receives.**

**30-Second Exam Takeaway**

For large uploads, choose signed URLs that send file contents directly to Cloud Storage. Preserve business limits through enforceable upload restrictions rather than relying on client-side checks.

**Official References**

  * [**App Engine standard — How requests are handled**](https://docs.cloud.google.com/appengine/docs/standard/how-requests-are-handled) — Documents the 32-MB request-size limit. 

  * [**Cloud Storage — Signed URLs**](https://docs.cloud.google.com/storage/docs/access-control/signed-urls) — Explains time-limited upload authorization and signed request headers. 

  * [**Cloud Storage — XML API headers**](https://docs.cloud.google.com/storage/docs/xml-api/reference-headers) — Defines `x-goog-content-length-range` and its enforcement for `PUT` requests. 

  * [**cPanel — File Manager**](https://docs.cpanel.net/cpanel/files/file-manager/) — Describes its hosting-account file-management role.

</details>

---

### Exam 1 · Q17

An application stores user-submitted content in a Spanner table and shares that content with the user’s contacts. Fast read responses are more important than immediately reflecting the latest committed updates.

Which read approach should you choose?

- A. Execute reads within read-only transactions.
- B. Execute stale reads through single-read methods.
- C. Execute strong reads through single-read methods.
- D. Execute stale reads within read-write transactions.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Execute stale reads through single-read methods.

**Correct Answer**

**B. Execute stale reads through single-read methods.**

**Exam Reasoning Explanation**

The application can tolerate older data to prioritize responsiveness. Spanner’s stale reads explicitly support that trade-off. A single-read method provides the appropriate access pattern when the retrieval does not require multiple calls sharing one snapshot.

**Key Exam Clues**

  * **“Fast read responses”** — prioritizes read latency.

  * **“More important than immediately reflecting the latest committed updates”** — permits reading a historical snapshot.

**Why This Is Correct**

A stale read uses a timestamp bound to select an earlier database snapshot. Depending on the timestamp and replica state, a nearby replica can serve the request without additional communication with the leader.

Single-read methods support both exact and bounded staleness. They can retrieve multiple rows; “single read” does not mean “single row.”

Latency benefits depend on topology and the selected timestamp bound, particularly in geographically distributed deployments.

**Why the Other Options Are Not the Best Fit**

**Option A — Technically Possible but Not Best.** Read-only transactions can also perform stale reads. However, this option does not specify the freshness setting. They are particularly useful when multiple read calls must observe the same snapshot. B explicitly selects stale reads through the appropriate single-read interface.

**Option C — Technically Possible but Not Best.** Strong reads guarantee visibility of transactions committed before the read begins. That additional freshness is unnecessary here and can require extra coordination, particularly across regions.

**Option D — Incorrect.** Configurable stale-read timestamp bounds apply to single-read operations and read-only transactions. Read-write transactions serve workflows that modify data, including updates dependent on preceding reads; they are not the interface for requesting historical stale reads.

**Exam Trap**

Stale reads relax **freshness** , while preserving a consistent historical snapshot. They do not return arbitrary combinations of partially committed data.

Also, stale reads are not universally faster: Google’s guidance generally recommends strong reads for regional configurations.

**Foundation Concept**

Choose freshness and operation scope separately. A read can be **strong or stale** ; its scope can be a **single call or multiple calls sharing a read-only transaction**. Read-write transactions address a different requirement: transactional modification.

**Real-World Connection**

A contacts feed can tolerate a brief delay before displaying new posts. Its retrieval path uses a single read with an acceptable staleness bound, while the application continues committing new posts normally.

**Memory Hook**

Freshness can wait → stale read. One retrieval call → single-read method.

**30-Second Exam Takeaway**

Choose stale single reads when the application prioritizes latency and tolerates older results. Use read-only transactions when several reads must share one snapshot, and strong reads when current committed data is required.

**Official References**

  * [Spanner — Reads outside of transactions](https://docs.cloud.google.com/spanner/docs/reads): Explains strong and stale reads and supported single-read methods. 

  * [Spanner — Timestamp bounds](https://docs.cloud.google.com/spanner/docs/timestamp-bounds): Documents exact and bounded staleness and consistent historical snapshots. 

  * [Spanner — Transactions overview](https://docs.cloud.google.com/spanner/docs/transactions): Explains when to use read-only transactions and single-read methods. 

  * [Spanner — Read statistics and performance guidance](https://docs.cloud.google.com/spanner/docs/introspection/read-statistics): Describes stale-read latency benefits and the regional-configuration caveat.

</details>

---

### Exam 1 · Q20

You need to publish a public FAQ website for your application. The site consists entirely of HTML, CSS, JavaScript, and images. Your priority is to make it accessible on the internet with minimal setup.

Which approach should you choose?

- A. Upload the website files to Cloud Storage.
- B. Deploy the website to an App Engine environment.
- C. Provision a Compute Engine VM, install Apache HTTP Server, and configure it to serve the website.
- D. Package the website in a container, deploy it to GKE, and assign an external IP address directly to the hosting Pod.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Upload the website files to Cloud Storage.

**Correct Answer**

**A. Upload the website files to Cloud Storage.**

**Exam Reasoning Explanation**

The website requires only static file delivery. Cloud Storage can serve these files directly, avoiding the application deployment, web-server installation, or container orchestration required by the other options.

**Key Exam Clues**

  * **“Entirely … HTML, CSS, JavaScript, and images”** — identifies a static website.

  * **“Public FAQ website”** — requires publicly accessible content.

  * **“Minimal setup”** — favors hosting files without provisioning application compute.

**Why This Is Correct**

Create a Cloud Storage bucket, upload the website assets, and configure public read access where permitted by organization policies. For example, granting `allUsers` the Storage Object Viewer role makes the bucket’s objects publicly readable.

The files can then be accessed through Cloud Storage URLs. When using website-serving endpoints, configure an index page and an optional error page as appropriate.

**Why the Other Options Are Not the Best Fit**

**Option B — Technically Possible but Not Best.** App Engine supports static websites. However, it requires application configuration, such as `app.yaml` static-file handlers, and deployment steps that are unnecessary for this simple file-hosting requirement.

**Option C — Technically Possible but Not Best.** Apache on Compute Engine can serve the website, but requires VM provisioning, server configuration, network access configuration, and ongoing maintenance. These steps exceed the stated needs.

**Option D — Incorrect.** The proposed direct Pod external-IP assignment is not the standard GKE exposure mechanism; a `LoadBalancer` Service can provide an external IP for the application. Even with appropriate networking, containerization and Kubernetes deployment introduce unnecessary setup here.

**Exam Trap**

Uploading files alone does not make them publicly accessible; permissions must allow public reads.

Also, Cloud Storage supports HTTPS through its direct object URLs. Serving a **custom domain over HTTPS** requires additional configuration, such as an external Application Load Balancer.

**Foundation Concept**

Static hosting delivers files to the browser. The browser renders HTML, applies CSS, and executes client-side JavaScript. The presence of JavaScript does not by itself require a server-side application runtime.

**Real-World Connection**

A support team publishes FAQ pages, screenshots, stylesheets, and a browser-based search script to a bucket. Updating the website involves replacing the relevant assets rather than administering a web server.

**Memory Hook**

Static files + minimal setup → Cloud Storage.

**30-Second Exam Takeaway**

Choose Cloud Storage for straightforward public hosting of static assets among these options. Ensure the content is publicly readable, and distinguish direct HTTPS object access from custom-domain HTTPS hosting.

**Official References**

  * [Google Cloud — Website hosting options](https://docs.cloud.google.com/architecture/web-serving-overview): Compares static hosting with VM-based hosting and explains Cloud Storage HTTPS behavior. 

  * [Cloud Storage — Host a static website](https://docs.cloud.google.com/storage/docs/hosting-static-website): Documents uploading files, public access, website configuration, and custom-domain HTTPS. 

  * [App Engine — Hosting a static website](https://docs.cloud.google.com/appengine/docs/standard/hosting-a-static-website): Shows the configuration and deployment required for static hosting.

  * [GKE — Exposing applications using Services](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/exposing-apps): Explains external exposure through a `LoadBalancer` Service.

</details>

---

### Exam 1 · Q22

You are developing a single-page application that retrieves supplementary content from a third-party API using `XMLHttpRequest`. This content is less important than the page’s other information, so omitting its widget when retrieval fails is acceptable. Requests to the API must not delay rendering the rest of the interface.

Which approach best preserves responsiveness when the API returns errors or times out?

- A. Set the requests’ asynchronous option to `false` and omit the widget when an error or timeout occurs.
- B. Set the requests’ asynchronous option to `true` and omit the widget when an error or timeout occurs.
- C. Catch timeout or error exceptions and retry with exponential backoff until a request succeeds.
- D. Catch timeout or error exceptions and display the error response in the widget.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Set the requests’ asynchronous option to `true` and omit the widget when an error or timeout occurs.

**Correct Answer**

**B. Set the requests’ asynchronous option to**`**true**`**and omit the widget when an error or timeout occurs.**

**Exam Reasoning Explanation**

The application needs nonblocking network requests and a fallback for optional content. Asynchronous requests allow the interface to continue working while retrieval proceeds. Omitting the failed widget keeps the remaining page useful.

**Key Exam Clues**

  * **“Supplementary content”** — the API is an optional dependency.

  * **“Omitting its widget … is acceptable”** — graceful degradation satisfies the requirement.

  * **“Must not delay rendering”** — requires asynchronous requests and independent rendering of essential content.

**Why This Is Correct**

Use the asynchronous argument in `xhr.open(method, url, true)`. Render the essential interface independently of the API result.

Configure an appropriate request timeout and handle failures by omitting the optional widget. Successful responses can populate the widget afterward.

**Why the Other Options Are Not the Best Fit**

**Option A — Violates Requirement.** Setting the asynchronous option to `false` makes the request synchronous. On the browser’s main thread, waiting for the response can block interface updates. Hiding the widget afterward does not prevent that delay.

**Option C — Technically Possible but Not Best.** Bounded retries with exponential backoff can help with transient failures. However, retrying until success has no defined stopping point and creates unnecessary work for optional content. It also does not explicitly ensure asynchronous execution.

**Option D — Technically Possible but Not Best.** A nonblocking error indicator can be a valid interface choice, but this option does not establish asynchronous requests. Displaying an error response alone does not protect rendering of the rest of the page.

**Exam Trap**

Asynchronous XHR network failures and timeouts arrive through events; a `try/catch` around `send()` does not catch those later events. Use `onerror` and `ontimeout`.

Also inspect `xhr.status` in `onload`: an HTTP error response can still trigger the `load` event.

**Foundation Concept**

Graceful degradation preserves essential functionality when an optional dependency fails. Nonblocking execution protects responsiveness, while a timeout bounds how long the optional operation remains pending.

**Real-World Connection**

A product page displays its main details immediately while requesting third-party recommendations asynchronously. If recommendations fail or time out, their widget remains hidden and customers can continue using the page.

**Memory Hook**

Optional dependency → asynchronous request → graceful fallback.

**30-Second Exam Takeaway**

Use asynchronous requests when network activity must not block the interface. For dispensable content, handle failure locally and preserve the rest of the page instead of retrying indefinitely.

**Official References**

  * [WHATWG — XMLHttpRequest Standard](https://xhr.spec.whatwg.org/): Defines asynchronous requests, timeout handling, response status, and completion/error events. 

  * [WHATWG — HTML event loops and rendering](https://html.spec.whatwg.org/multipage/webappapis.html): Defines browser task processing and rendering opportunities. 

  * [Google SRE — Handling Overload](https://sre.google/sre-book/handling-overload/): Explains graceful degradation through reduced-content responses. 

  * [Google SRE — Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/): Discusses retry budgets and avoiding unnecessary retries.

</details>

---

### Exam 1 · Q24

You are designing an API for Android and iOS applications. The API must support HTTPS, minimize bandwidth costs, and provide straightforward integration with both mobile platforms.

Which API architecture best meets these requirements?

- A. Implement a RESTful API.
- B. Implement an API using MQTT.
- C. Implement a gRPC-based API.
- D. Implement a SOAP-based API.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Implement a gRPC-based API.

**Correct Answer**

**C. Implement a gRPC-based API.**

**Exam Reasoning Explanation**

gRPC combines efficient message serialization, HTTP/2 transport, and generated mobile client code. With TLS configured, it also satisfies the HTTPS requirement. Together, these capabilities make it the strongest fit for the stated priorities.

**Key Exam Clues**

  * **“Android and iOS”** — favors supported mobile clients and generated integration code.

  * **“Minimize bandwidth costs”** — favors compact messages and efficient connections.

  * **“Support HTTPS”** — requires encrypted HTTP transport.

**Why This Is Correct**

  * **HTTPS:** gRPC supports HTTP/2 secured with TLS, providing encryption and server authentication.

  * **Bandwidth efficiency:** Its usual Protocol Buffers serialization produces compact binary messages. HTTP/2 supports multiplexing calls over shared connections.

  * **Mobile integration:** Service definitions generate client stubs and message-handling code for Android and iOS, reducing manual request construction and response parsing.

**Why the Other Options Are Not the Best Fit**

**Option A — Technically Possible but Not Best.** REST supports HTTPS and integrates well with mobile applications. However, gRPC provides a more direct combination of compact serialization and generated clients for these priorities. REST can also be optimized; it is not inherently restricted to JSON or HTTP/1.1.

**Option B — Different Use Case.** MQTT is lightweight and bandwidth-efficient, but primarily provides broker-based publish/subscribe messaging. Although it supports TLS, MQTT over TLS is not itself an HTTPS API. Its messaging model is a weaker fit for the API requirements presented here.

**Option D — Technically Possible but Not Best.** SOAP can support secure communication and generated clients. However, its XML envelope model generally introduces more message overhead than compact Protobuf encoding, making it less attractive for bandwidth-sensitive mobile communication.

**Exam Trap**

HTTPS alone does not distinguish gRPC from REST or SOAP. The deciding combination is efficient data exchange plus generated mobile clients. Actual bandwidth savings depend on payloads, compression, and usage patterns.

**Foundation Concept**

The components serve different purposes: **gRPC** defines remote calls, **Protocol Buffers** describes and serializes messages, **HTTP/2** carries requests, and **TLS** secures the connection.

**Real-World Connection**

A mobile team defines a shopping service in a `.proto` file and generates Android and iOS clients. Both applications call the backend through TLS-secured channels using the same service contract.

**Memory Hook**

Mobile clients + compact messages + generated stubs → gRPC.

**30-Second Exam Takeaway**

Choose gRPC when mobile integration and bandwidth efficiency are central requirements. Configure TLS to satisfy HTTPS; gRPC can also operate without encryption when explicitly configured that way.

**Official References**

  * [gRPC FAQ — Mobile development and REST comparison](https://grpc.io/docs/what-is-grpc/faq/): Explains generated Android and iOS clients, bandwidth benefits, and HTTP/2 behavior. 

  * [gRPC — Authentication](https://grpc.io/docs/guides/auth/): Documents TLS encryption and server authentication. 

  * [MQTT — Protocol overview](https://mqtt.org/): Describes lightweight publish/subscribe messaging and TLS support. [ ](https://mqtt.org/?utm_source=chatgpt.com)

  * [W3C — SOAP 1.2 Messaging Framework](https://www.w3.org/TR/soap12-part1/): Defines SOAP’s XML messaging and envelope model.

</details>

---

### Exam 1 · Q25

Your company’s BigQuery data mart supports analytics for hundreds of employees. One employee needs to run additional query jobs without disrupting important workloads and is willing to wait for results. You want to accommodate this request while minimizing company costs and administrative effort.

Which approach should you choose?

- A. Have the employee submit the query jobs with batch priority.
- B. Create a separate Google Cloud project for the employee’s query jobs.
- C. Grant the employee the BigQuery Job User role in the existing project.
- D. Permit the employee to submit jobs only when important workloads are not running.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Have the employee submit the query jobs with batch priority.

**Correct Answer**

**A. Have the employee submit the query jobs with batch priority.**

**Exam Reasoning Explanation**

The employee’s queries are not time-sensitive. Batch priority gives these queries lower scheduling priority than interactive queries, making them more likely to wait when compute resources are constrained. It is the best fit among the choices for handling nonurgent work with minimal configuration.

**Key Exam Clues**

  * **“Willing to wait for results”** — permits lower-priority scheduling.

  * **“Important workloads”** — favors deferring nonurgent queries during contention.

  * **“Minimizing … administrative effort”** — favors a query setting over additional projects or manual coordination.

**Why This Is Correct**

Configure the query job’s `configuration.query.priority` property as `BATCH`, or select **Batch** in the query settings.

BigQuery handles queuing automatically. Selecting this priority requires neither a separate project nor a dedicated capacity setup solely for this user.

**Why the Other Options Are Not the Best Fit**

**Option B — Technically Possible but Not Best.** A separate project can help separate billing and quotas, but introduces project and access administration. It does not, by itself, configure an isolated reservation when workloads share reserved capacity.

**Option C — Different Use Case.** BigQuery Job User (`roles/bigquery.jobUser`) permits submitting jobs. It does not assign lower scheduling priority or prevent resource contention.

**Option D — Technically Possible but Not Best.** Restricting execution to quiet periods can reduce overlap, but requires identifying and maintaining suitable execution windows. Batch priority provides automatic scheduling without this coordination.

**Exam Trap**

Batch priority provides **lower scheduling priority, not guaranteed execution isolation**. Once a batch query starts, it runs like an interactive query and can share resources. A strict isolation requirement calls for appropriately configured separate reservations.

Batch queries also receive **no automatic pricing discount** merely because they use batch priority.

**Foundation Concept**

Keep three controls separate: **IAM** determines who can submit jobs, **priority** influences scheduling, and **reservations** manage compute capacity and workload isolation.

**Real-World Connection**

An analyst submits exploratory queries with batch priority while business dashboards continue using interactive queries. BigQuery can defer the exploratory work during resource contention without an administrator coordinating submission times.

**Memory Hook**

Can wait → batch priority. Must isolate → separate capacity.

**30-Second Exam Takeaway**

Choose batch priority for nonurgent BigQuery queries when minimizing setup and administration. Treat it as scheduling preference; normal query charges still apply, and hard workload isolation requires additional controls.

**Official References**

  * [BigQuery — Run a query](https://docs.cloud.google.com/bigquery/docs/running-queries): Documents batch priority, queuing behavior, and execution after admission. 

  * [BigQuery — IAM roles and permissions](https://docs.cloud.google.com/bigquery/docs/access-control): Defines the BigQuery Job User role. 

  * [BigQuery — Understand reservations](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management): Explains isolated capacity pools and workload separation. 

  * [BigQuery pricing](https://cloud.google.com/bigquery/pricing): Explains billing based on data processed or compute capacity.

</details>

---

### Exam 1 · Q27

Each record in a log contains three fields: a timestamp, an account number represented as a string, and a numeric transaction amount. You need to efficiently aggregate the transaction amounts into one total for each distinct account.

Which data structure is the best fit?

- A. A linked list.
- B. A hash table.
- C. A two-dimensional array.
- D. A comma-delimited string.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. A hash table.

**Correct Answer**

**B. A hash table.**

**Exam Reasoning Explanation**

The operation repeatedly looks up an account and updates its running total. A hash table directly associates each account number with its accumulated amount.

**Key Exam Clues**

  * **“Each distinct account”** — identifies the grouping key.

  * **“Account number represented as a string”** — suits key-based lookup.

  * **“Efficiently aggregate”** — favors fast lookup and updates.

**Why This Is Correct**

Use account numbers as keys and running totals as values:
    
          1. totals = empty hash table
      2. for each (timestamp, account, amount) in log:
      3.     totals[account] = totals.get(account, 0) + amount

With suitable hashing, lookup and update take expected constant time. For **n records** and **k distinct accounts** , aggregation takes expected **O(n) time** and **O(k) space** , under ordinary hashing assumptions.

**Why the Other Options Are Not the Best Fit**

**Option A — Technically Possible but Not Best.** A linked list can store account totals, but finding an existing account generally requires traversal. Repeated searches can make aggregation substantially slower.

**Option C — Technically Possible but Not Best.** A two-dimensional array can represent the records, but does not directly index arbitrary string account numbers. Grouping requires additional searching, sorting, or an auxiliary index.

**Option D — Different Use Case.** A comma-delimited string represents serialized data. It does not provide efficient keyed lookup or numeric accumulation and requires parsing before processing.

**Exam Trap**

Choose the structure for the required operation, rather than the input’s three-column shape. Also, constant-time hash lookup is an expected performance property, not an unconditional worst-case guarantee.

**Foundation Concept**

Key-based aggregation maintains one accumulator per distinct key. Here, the account number is the key and the transaction total is the accumulator.

**Real-World Connection**

A log processor reads transactions sequentially and updates account totals in memory. It retains the aggregates rather than storing every processed record.

**Memory Hook**

Group by a key → hash table of running totals.

**30-Second Exam Takeaway**

For repeated aggregation by an identifier, choose a hash table. Store the identifier as the key and update its accumulated value as each record arrives.

**Official References**

  * [Oracle — HashMap](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashMap.html): Documents a hash-table implementation and expected lookup/update performance. 

  * [Oracle — LinkedList](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/LinkedList.html): Describes linked-list storage and traversal. 

  * [Java Language Specification — Arrays](https://docs.oracle.com/javase/specs/jls/se25/html/jls-10.html): Defines array access through integer indices. 

  * [RFC Editor — CSV format](https://www.rfc-editor.org/info/rfc4180/): Documents comma-separated values as a textual representation.

</details>

---

### Exam 1 · Q28

A company stores employee travel and expense records in a BigQuery dataset named `Master`. Each record identifies the employee’s department. Employees must be able to query records belonging only to their own department.

Which approach should you choose to enforce this restriction with the least implementation effort?

- A. Create a dataset for each department containing a view that filters the relevant records from `Master` using a `WHERE` clause. Authorize each view to access `Master`, and grant employees access to their department’s dataset.
- B. Create a dataset for each department and build a pipeline that copies the department’s records from `Master` into it. Grant employees access to their department’s dataset.
- C. Create department-specific filtered views within `Master`, and grant employees access to their respective views.
- D. Store each department’s records in a separate table within `Master`, and grant employees access to their respective tables.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Create a dataset for each department containing a view that filters the relevant records from `Master` using a `WHERE` clause. Authorize each view to access `Master`, and grant employees access to their department’s dataset.

**Correct Answer**

**A. Create a dataset for each department containing a view that filters the relevant records from**`**Master**`**using a**`**WHERE**`**clause. Authorize each view to access**`**Master**`**, and grant employees access to their department’s dataset.**

**Exam Reasoning Explanation**

The requirement is to expose department-specific subsets of existing data. An **authorized view** combines SQL filtering with access to the underlying source on behalf of users who lack direct source access. This avoids building departmental data-copy pipelines.

A is the best fit among the listed choices because it explicitly includes both filtering and the authorization needed to query the protected source.

**Key Exam Clues**

  * **Department-specific visibility:** Filter records according to their department.

  * **Existing**`**Master**`**dataset:** Share restricted results from the existing source.

  * **Minimum implementation effort:** Prefer filtered views over additional data-copy infrastructure.

**Why This Is Correct**

Configure each departmental view to return only that department’s records. Authorize the view on the `Master` dataset, then grant the department’s employees BigQuery Data Viewer access to their departmental dataset.

The source and view datasets must use the same BigQuery location. Employees also need permission to create query jobs in the project where their queries execute, such as through `roles/bigquery.jobUser`.

Employees receive access to the filtered results without receiving direct read access to `Master`.

**Why the Other Options Are Not the Best Fit**

**B — Technically Possible but Not Best:** Separate datasets and filtered copying can enforce departmental isolation. However, this introduces pipelines, duplicated data, and refresh management that authorized logical views avoid.

**C — Incorrect:** Granting access to an ordinary view does not automatically authorize access to its underlying tables. This option omits source authorization. Granting employees direct access to the source tables to resolve that problem could let them bypass the departmental filters.

**D — Technically Possible but Not Best:** BigQuery supports table-level IAM, so department-specific tables can provide isolation. However, the existing records must be distributed into those tables and maintained appropriately. This adds data-management work compared with filtering the existing source through authorized views.

**Exam Trap**

A filtered view becomes a secure sharing mechanism only when its access configuration is correct; a `WHERE` clause alone is insufficient.

Also, modern BigQuery supports **row-level access policies** directly on tables. These can simplify departmental restrictions, but they are absent from the choices. Therefore, A is the best listed answer rather than a claim that separate departmental datasets always require the fewest steps.

**Foundation Concept**

Authorized views separate two permissions: employees may query the view, while the view is authorized to access the protected source. The view’s SQL determines which records employees can retrieve.

**Real-World Connection**

A finance team can retain centralized expense data while publishing separate departmental views. Granting each department’s Google group read access to its view dataset keeps employee membership management straightforward.

**Memory Hook**

**Filter the rows, authorize the view, share the results.**

**30-Second Exam Takeaway**

Choose **A** : authorized views expose departmental subsets without granting direct source access or requiring departmental replication pipelines.

**Official References**

  * [Authorized views](https://docs.cloud.google.com/bigquery/docs/authorized-views): Explains protected data sharing, source authorization, and user permissions. 

  * [Create an authorized view](https://docs.cloud.google.com/bigquery/docs/create-authorized-views): Documents separate view datasets, matching locations, and query permissions. 

  * [Control access to resources with IAM](https://docs.cloud.google.com/bigquery/docs/control-access-to-resources-iam): Confirms access can be granted to individual tables and views. 

  * [Introduction to row-level security](https://docs.cloud.google.com/bigquery/docs/row-level-security-intro): Compares row-level policies, authorized views, and separate tables.

</details>

---

### Exam 1 · Q30

You are building an HTTP API that runs on a Compute Engine VM. Multiple clients in the same VPC network need to determine the API endpoint’s IP address so they can invoke it.

Which approach should you use?

- A. Reserve a static external IP address for an external Application Load Balancer’s forwarding rule. Have clients connect using that IP address.
- B. Reserve a static external IP address for an external Application Load Balancer’s forwarding rule and create a Cloud DNS A record pointing to it. Have clients connect using that DNS name.
- C. Have clients use Compute Engine internal DNS and connect through `https://[INSTANCE_NAME].[ZONE].c.[PROJECT_ID].internal/`.
- D. Have clients use Compute Engine internal DNS and connect through `https://[API_NAME]/[API_VERSION]/`.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Have clients use Compute Engine internal DNS and connect through `https://[INSTANCE_NAME].[ZONE].c.[PROJECT_ID].internal/`.

**Correct Answer**

**C. Have clients use Compute Engine internal DNS and connect through**`**https://[INSTANCE_NAME].[ZONE].c.[PROJECT_ID].internal/**`**.**

**Exam Reasoning Explanation**

The API already runs on a VM, and its clients are within the same VPC. Compute Engine provides automatic internal DNS records that let clients resolve the VM’s internal IP address.

C uses the documented zonal DNS naming format. It provides direct VM address discovery without introducing a load balancer or a manually maintained DNS record.

**Key Exam Clues**

  * **“Compute Engine VM”** identifies a resource with an automatically generated internal DNS name.

  * **“Same VPC network”** supports internal name resolution and connectivity.

  * **“Determine … the IP address”** points to DNS-based address discovery.

**Why This Is Correct**

For a VM using zonal DNS, the hostname follows this structure:
    
          1. [INSTANCE_NAME].[ZONE].c.[PROJECT_ID].internal

Compute Engine automatically maintains the corresponding A record for the primary internal IPv4 address of the VM’s `nic0` interface.

Clients using the appropriate internal DNS resolver can resolve this name and connect to the API. The VM’s zone and project ID identify the hosting instance; they are not API names or version identifiers.

**Why the Other Options Are Not the Best Fit**

**Option A — Technically Possible but Not Best:** An external Application Load Balancer can expose the API through a reserved IP address. However, it introduces an external frontend and load balancing infrastructure when internal DNS already addresses the stated VM-discovery requirement.

**Option B — Technically Possible but Not Best:** A Cloud DNS record pointing to an external load balancer is a valid design. It can be useful for a separately managed service endpoint, but adds infrastructure and DNS configuration beyond what this scenario requires.

**Option D — Incorrect:** Compute Engine does not automatically register an API’s name as a DNS hostname. The API version is a URL path component and does not help resolve the server’s IP address. This address would require additional hostname configuration.

**Exam Trap**

A valid API URL structure does not automatically make its hostname resolvable.

Also, DNS resolution does not configure HTTPS. The VM must serve TLS, and clients must trust a certificate valid for the hostname. C uses the zonal DNS format; older configurations can use global internal DNS names instead.

**Foundation Concept**

DNS resolves the hostname to an IP address. The URL’s scheme selects the protocol, and its path identifies an application resource. Each serves a separate purpose.

**Real-World Connection**

A reporting VM can call an inventory API VM using the inventory VM’s internal fully qualified DNS name. This avoids distributing a hardcoded internal IP address among client configurations.

**Memory Hook**

**VM discovery: instance, zone, project,**`**.internal**`**.**

**30-Second Exam Takeaway**

For direct access to a Compute Engine VM within a VPC, consider its automatically generated internal DNS name. Choose C here; API names and version paths do not create DNS records.

**Official References**

  * [Compute Engine — Internal DNS overview](https://docs.cloud.google.com/compute/docs/internal-dns): Documents zonal hostname syntax, automatic records, resolution scope, and global DNS differences. 

  * [Compute Engine — Networking overview](https://docs.cloud.google.com/compute/docs/networking/network-overview): Explains using VM DNS names for internal communication. 

  * [Cloud Load Balancing — External Application Load Balancer overview](https://docs.cloud.google.com/load-balancing/docs/https): Describes external IP addresses, forwarding rules, and DNS integration. 

  * [IETF — Service Identity in TLS](https://www.rfc-editor.org/rfc/rfc9525.html): Defines certificate-based service identity verification for TLS connections.

</details>

---

### Exam 1 · Q32

An application runs on Compute Engine VMs in a managed instance group. Every VM needs filesystem access to the same large, read-only dataset. New instances must start quickly, and dataset reads must have very low latency.

Which storage design best satisfies these requirements while minimizing total cost?

- A. Store the dataset in Cloud Storage and mount the bucket on each VM using Cloud Storage FUSE.
- B. Store the dataset in Cloud Storage and use a startup script to download it to each VM’s boot disk.
- C. Store the dataset on a Compute Engine Persistent Disk and attach that same disk to multiple VMs in read-only mode.
- D. Store the dataset on a Compute Engine Persistent Disk, take a snapshot, and create a separate disk from that snapshot for each VM.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Store the dataset on a Compute Engine Persistent Disk and attach that same disk to multiple VMs in read-only mode.

**Correct Answer**

**C. Store the dataset on a Compute Engine Persistent Disk and attach that same disk to multiple VMs in read-only mode.**

**Exam Reasoning Explanation**

The requirements favor sharing an already populated disk: instances avoid downloading the large dataset during startup, access files through a mounted filesystem, and share one data disk rather than paying for a separate copy per VM.

Read-only access makes simultaneous attachment practical without coordinating concurrent filesystem writes.

**Key Exam Clues**

  * **“Same large, read-only dataset”** supports sharing one disk among multiple readers.

  * **“Start quickly”** discourages copying the dataset during instance initialization.

  * **“Very low latency” and “minimizing total cost”** favor appropriately provisioned block storage without per-instance data copies.

**Why This Is Correct**

Compute Engine supports attaching compatible Persistent Disk volumes to multiple VMs simultaneously in read-only mode. Google explicitly documents that sharing a disk costs less than maintaining copies on multiple disks.

Configure the MIG’s instance template to attach the existing data disk read-only, then mount its filesystem within each VM. Choose a supported disk type and size that meet the workload’s performance needs.

An existing shared read-only disk does **not** require configuring the MIG as stateful; the MIG already preserves that disk.

**Why the Other Options Are Not the Best Fit**

**Option A — Technically Possible but Not Best:** Cloud Storage FUSE provides filesystem access without downloading the entire dataset first. However, uncached reads still retrieve objects from Cloud Storage. File caching improves subsequent reads, but introduces local cache storage and does not establish consistently low first-read latency on newly created VMs.

**Option B — Violates Requirement:** Downloading a large dataset during startup delays application readiness. It also stores another dataset copy on every VM’s boot disk.

**Option D — Technically Possible but Not Best:** Separate disks restored from a snapshot can provide filesystem access and good performance. However, each VM receives its own data disk, increasing storage cost compared with sharing one read-only disk. Cost is the deciding disadvantage.

**Exam Trap**

A shared disk does not require a separate disk copy for every reader. Conversely, read-only sharing has placement and attachment restrictions: a zonal disk must be in the same zone as its attached VMs, and supported VM types and attachment limits must be respected.

**Foundation Concept**

Attaching a disk exposes block storage to the VM. Mounting its filesystem exposes files to the application. Read-only attachment prevents participating VMs from modifying the shared dataset.

**Real-World Connection**

A zonal group of search servers can mount a prepared reference index from one shared read-only disk. Replacement instances attach and mount the existing data instead of downloading the index during startup.

**Memory Hook**

**One prepared disk, many readers, no startup dataset copy.**

**30-Second Exam Takeaway**

Choose **C** when multiple compatible VMs need fast filesystem access to identical read-only data. Sharing an existing disk avoids startup downloads and per-VM storage duplication.

**Official References**

  * [Compute Engine — Share disks between instances](https://docs.cloud.google.com/compute/docs/disks/sharing-disks-between-vms): Documents read-only sharing, cost benefits, supported disk types, and placement restrictions. 

  * [Compute Engine — Configure stateful disks in MIGs](https://docs.cloud.google.com/compute/docs/instance-groups/configuring-stateful-disks-in-migs): Explains how MIGs preserve existing read-only disks without stateful configuration. 

  * [Cloud Storage FUSE — File caching](https://docs.cloud.google.com/storage/docs/cloud-storage-fuse/file-caching): Explains local caching and improved latency for subsequent reads. 

  * [Compute Engine — Restore from a snapshot](https://docs.cloud.google.com/compute/docs/disks/restore-snapshot): Confirms that snapshots create separate disks that can be attached to VMs.

</details>

---

### Exam 1 · Q33

You are developing a web application hosted on a Compute Engine VM. The application must create a file in each user’s Google Drive and support arbitrary Google users.

How should the application obtain authorization to call the Google Drive API?

- A. Use an OAuth client ID to request the `https://www.googleapis.com/auth/drive.file` scope and obtain an access token for each user.
- B. Use an OAuth client ID configured with domain-wide delegation.
- C. Use the App Engine service account with the `https://www.googleapis.com/auth/drive.file` scope to generate a signed JSON Web Token (JWT).
- D. Authenticate using the App Engine service account after granting it domain-wide delegation.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Use an OAuth client ID to request the `https://www.googleapis.com/auth/drive.file` scope and obtain an access token for each user.

**Correct Answer**

**A. Use an OAuth client ID to request the**`**https://www.googleapis.com/auth/drive.file**`**scope and obtain an access token for each user.**

**Exam Reasoning Explanation**

The application needs authority to access individual users’ Drive data. Per-user OAuth authorization provides that authority through user consent. The `drive.file` scope supports creating files without requesting access to every file in a user’s Drive.

**Key Exam Clues**

  * **“Each user’s Google Drive”** — requires authorization associated with the relevant user.

  * **“Arbitrary Google users”** — does not establish a shared, administrator-controlled Workspace domain.

  * **“Create a file”** — can be satisfied with the narrower `drive.file` scope.

**Why This Is Correct**

Configure an OAuth client for a web application and register its redirect URI. Request the required scope through Google’s authorization flow.

After the user authorizes access, exchange the authorization code for an access token. Use that user’s token when calling the Drive API.

The scope supports creating new files and accessing files specifically authorized for the application; it does not grant unrestricted access to the entire Drive.

**Why the Other Options Are Not the Best Fit**

**Option B — Different Use Case.** Workspace administrators can authorize OAuth client applications through domain-wide delegation. However, this authorization applies to their organization’s users. It does not provide access for arbitrary Google users, including personal accounts.

**Option C — Incorrect.** Signing a JWT authenticates or supports obtaining credentials for the service account. Adding a Drive scope does not automatically grant that account access to another user’s private Drive. User authorization or an applicable delegation arrangement is still required.

**Option D — Different Use Case.** A service account with administrator-approved domain-wide delegation can impersonate authorized Workspace users. This is useful for organizational automation, but does not satisfy general access across arbitrary Google users.

**Exam Trap**

Running on Compute Engine does not make the VM’s application identity the correct identity for accessing users’ personal data. Choose credentials based on whose data the application accesses.

Also, “any user” means any appropriately authorized user—not unrestricted access without consent.

**Foundation Concept**

The OAuth client ID identifies the application. The user’s authorization establishes permission, the scope limits that permission, and the access token authorizes API requests.

**Real-World Connection**

A customer selects **Save invoice to Google Drive**. The application requests Drive authorization, then uses that customer’s access token to create the invoice file in their Drive.

**Memory Hook**

A user’s private Drive requires that user’s authorization.

**30-Second Exam Takeaway**

Choose per-user OAuth for applications accessing arbitrary users’ Google Drive data. Use `drive.file` for creating application files; reserve domain-wide delegation for administrator-authorized Workspace scenarios.

**Official References**

  * [Google — OAuth 2.0 for web server applications](https://developers.google.com/identity/protocols/oauth2/web-server): Documents user consent, authorization-code exchange, and access tokens.

  * [Google Drive — Choose API scopes](https://developers.google.com/workspace/drive/api/guides/api-specific-auth): Defines the capabilities and limited access of `drive.file`. 

  * [Google — OAuth 2.0 for service accounts](https://developers.google.com/identity/protocols/oauth2/service-account): Explains service-account JWTs and delegated user access. 

  * [Google Workspace — Domain-wide delegation](https://knowledge.workspace.google.com/admin/apps/control-api-access-with-domain-wide-delegation): Explains administrator authorization for service accounts and OAuth clients.

</details>

---

### Exam 1 · Q35

Your organization plans to transform an existing monolithic application into a microservices architecture. You need an efficient migration approach that minimizes disruption to business operations.

Which approach should you choose?

- A. Develop a separate microservices application and replace the monolith after the new application is complete.
- B. Move the application to Compute Engine and enable autoscaling.
- C. Refactor the monolith into microservices in one effort, then deploy the refactored application.
- D. Replace the monolith’s features with suitable microservices through a phased migration.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Replace the monolith’s features with suitable microservices through a phased migration.

**Correct Answer**

**D. Replace the monolith’s features with suitable microservices through a phased migration.**

**Exam Reasoning Explanation**

The requirement to minimize business disruption favors incremental replacement. Migrating individual capabilities lets the business continue using the application while the team validates smaller changes and applies lessons to subsequent phases.

This approach aligns with the **strangler fig pattern**.

**Key Exam Clues**

  * **“Existing monolithic application”** means functionality must be transitioned from an established system.

  * **“Efficient migration”** favors delivering useful improvements incrementally.

  * **“Minimizes disruption”** favors limiting the scope and risk of each change.

**Why This Is Correct**

A phased migration typically involves:

  1. Identifying a business capability with manageable dependencies.

  2. Extracting that capability into a microservice.

  3. Integrating and validating it while remaining functionality continues in the monolith.

  4. Replacing the corresponding legacy functionality and repeating the process.

Each phase provides feedback before the next capability moves. API compatibility and data dependencies still require careful management during coexistence.

Google’s guidance recommends incremental modernization and validating each extracted component before proceeding.

**Why the Other Options Are Not the Best Fit**

**Option A — Technically Possible but Not Best:** Keeping the monolith operational during a separate rebuild can preserve current service. However, waiting until the entire replacement is complete delays incremental benefits and concentrates migration risk at the final transition.

**Option B — Incorrect:** Compute Engine autoscaling adjusts the number of VM instances according to demand. It does not separate application functionality into independently deployable services, so it does not accomplish the required architectural transformation.

**Option C — Technically Possible but Not Best:** A single refactoring effort can produce microservices, but creates a large scope of interconnected changes. Integration problems emerge across the broader transformation, increasing delivery and cutover risk compared with phased replacement.

**Exam Trap**

Developing new services alongside the monolith is compatible with incremental modernization. The deciding distinction is **when individual capabilities replace their legacy implementations** : progressively, or only after the entire replacement application is complete.

**Foundation Concept**

Microservices organize an application into independently deployable capabilities with explicit interfaces. Migration strategy determines how the organization reaches that architecture while maintaining existing functionality.

**Real-World Connection**

An online retailer could extract product-catalog functionality first while checkout remains in the monolith. After validating the catalog service, the team can migrate another capability using the experience gained.

**Memory Hook**

**Extract, validate, replace, repeat.**

**30-Second Exam Takeaway**

When converting a working monolith while minimizing business impact, choose **phased feature replacement**. The strangler fig pattern supports gradual adoption and smaller migration steps.

**Official References**

  * [Google Cloud — Re-architecting to cloud native](https://cloud.google.com/resources/rearchitecting-to-cloud-native): Explains incremental modernization and the strangler fig pattern. 

  * [Google Kubernetes Engine — Modularize the monolith](https://docs.cloud.google.com/kubernetes-engine/docs/learn/cymbal-books/lp1/modular): Recommends extracting, integrating, and validating one component at a time in production. 

  * [Compute Engine — Autoscaling groups of instances](https://docs.cloud.google.com/compute/docs/autoscaler): Documents capacity scaling through adding and removing VMs.

</details>

---

### Exam 1 · Q36

You’re designing a new API that will serve images. You want to keep image storage costs low and reduce the time clients wait for images.

Which architecture best meets both goals?

- A. Use Transfer Appliance with Filestore as the backing store.
- B. Store the images in Cloud Storage and deliver them through Cloud CDN.
- C. Serve the images from Compute Engine and store them on Persistent Disk volumes.
- D. Serve the images from App Engine and store them in Cloud Storage.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Store the images in Cloud Storage and deliver them through Cloud CDN.

**Correct Answer**

**B. Store the images in Cloud Storage and deliver them through Cloud CDN.**

**Exam Reasoning Explanation**

Cloud Storage holds the images as objects without requiring dedicated VM disks. Cloud CDN can serve repeat requests for cacheable images from Google’s edge network, reducing the round-trip time and the number of requests that reach the origin. 

**Key Exam Clues**

  * **“Keep image storage costs low”** favors object storage for the image files.

  * **“Reduce the time clients wait for images”** favors caching reusable responses near clients.

**Why This Is Correct**

Configure an external Application Load Balancer to route image requests to a Cloud Storage backend bucket with Cloud CDN enabled. On a cache hit, Cloud CDN serves the response from the edge. On a cache miss, it fetches the image from Cloud Storage and can cache the response if it is eligible. 

**Why the Other Options Are Not the Best Fit**

**Option A — Different Use Case.** Transfer Appliance moves bulk data into Cloud Storage. Filestore provides managed file shares. These services address data ingestion and shared file access, while the question calls for an image delivery architecture.

**Option C — Technically Possible but Not Best.** A Compute Engine VM can serve image files from an attached Persistent Disk. This uses VM-backed block storage and, as proposed, relies on the VM to serve requests without a CDN edge cache. 

**Option D — Technically Possible but Not Best.** App Engine can serve images stored in Cloud Storage and is useful when requests need application logic. If App Engine proxies the image bytes, each such request passes through the application. B explicitly provides edge caching for the image delivery path. 

**Exam Trap**

The latency benefit depends on cacheability and cache hits. Cloud CDN adds request and data transfer charges, and misses can incur cache fill charges. The architecture is the best fit among the choices, but the total bill depends on traffic and cache behavior. 

**Foundation Concept**

The **origin** holds the authoritative image. The **edge cache** holds reusable copies of eligible responses and serves them closer to clients. 

**Real-World Connection**

A catalog API can return product metadata while the load balancer routes `/images/*` to a CDN-enabled backend bucket. Clients browsing the same product can then receive its image from the cache. 

**Memory Hook**

**Cloud Storage is the image origin. Cloud CDN serves cached copies.**

**30-Second Exam Takeaway**

For cacheable images, pair Cloud Storage with Cloud CDN. This keeps image storage separate from API compute and lets repeat requests benefit from edge caching.

**Official References**

  * [Cloud CDN — Set up a backend bucket](https://docs.cloud.google.com/cdn/docs/setting-up-cdn-with-bucket)

  * [Cloud CDN — Overview and cache behavior](https://docs.cloud.google.com/cdn/docs/overview)

  * [Google Cloud — Cloud CDN pricing](https://cloud.google.com/cdn/pricing?)

  * [App Engine — Use Cloud Storage](https://docs.cloud.google.com/appengine/docs/standard/using-cloud-storage)

</details>

---

### Exam 1 · Q38

A Cloud Run function in project A uses its runtime service account to upload a new object to a Cloud Storage bucket in project B. Cloud Storage returns `403 Forbidden` and reports that the caller lacks `storage.objects.create`.

What should you do to allow the upload?

- A. Grant the function’s runtime service account `roles/storage.objectCreator` on the destination bucket.
- B. Enable the Cloud Storage API in project B.
- C. Grant your user account `roles/storage.objectCreator` on the destination bucket.
- D. Grant your user account `roles/iam.serviceAccountUser` on project A’s Cloud Functions Service Agent (`service-[PROJECT_A_NUMBER]@gcf-admin-robot.iam.gserviceaccount.com`).

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Grant the function’s runtime service account `roles/storage.objectCreator` on the destination bucket.

**Correct Answer**

**A. Grant the function’s runtime service account**`**roles/storage.objectCreator**`**on the destination bucket.**

**Exam Reasoning Explanation**

The function’s runtime service account makes the upload request. The destination bucket’s IAM policy can grant that account permission to create objects, even though the account and the bucket belong to different projects. 

**Key Exam Clues**

  * **“Runtime service account”** identifies the principal that needs access.

  * **“Bucket in project B”** identifies where to grant access.

  * **“New object”** identifies a create operation. `roles/storage.objectCreator` includes `storage.objects.create`. 

**Why This Is Correct**

Add the function’s configured runtime service account to the destination bucket’s IAM policy with the **Storage Object Creator** role. This scopes access to the target bucket and permits object creation. If the function also needs to overwrite existing objects, that operation additionally requires `storage.objects.delete`. 

**Why the Other Options Are Not the Best Fit**

**Option B — Incorrect.** Enabling the API does not add an IAM binding for the runtime service account. The error identifies a missing object permission. 

**Option C — Incorrect.** Granting access to your user account changes what you can do with your own credentials. The deployed function makes the request using its runtime identity. 

**Option D — Different Use Case.** Service Account User includes `iam.serviceAccounts.actAs`, which lets a deployer attach a service account to a workload. It does not grant object creation permission on the bucket. 

**Exam Trap**

The original choices omit the runtime service account as the recipient of the bucket role. The revised answer corrects that identity. The `gcf-admin-robot` account is a Google-managed service agent used for function administration, including creation, updates, and deletion. Application code accesses Cloud Storage using the function’s configured runtime identity.

**Foundation Concept**

A service account can remain in the project that runs the workload. The owner of a resource in another project can authorize that account directly on the resource. 

**Real-World Connection**

A developer might upload a file successfully from a workstation and still see the deployed function receive a `403`. The two requests use different identities, so the developer’s successful upload does not establish that the function has access.

**Memory Hook**

**Grant the role to the identity making the request, on the resource it calls.**

**30-Second Exam Takeaway**

For a cross-project upload, identify the function’s runtime service account and grant it **Storage Object Creator** on the destination bucket when it only needs to create new objects.

**Official References**

  * [Cloud Run functions — Access control with ](https://docs.cloud.google.com/functions/docs/concepts/iam?utm_source=chatgpt.com)[I](https://docs.cloud.google.com/functions/docs/concepts/iam)[AM](https://docs.cloud.google.com/functions/docs/concepts/iam?utm_source=chatgpt.com)

  * [Cloud Run — Configure service identity](https://docs.cloud.google.com/run/docs/configuring/services/service-identity)

  * [Cloud Storage — IAM roles](https://docs.cloud.google.com/storage/docs/access-control/iam-roles)

  * [Cloud Storage — Set and manage IAM policies on buckets](https://docs.cloud.google.com/storage/docs/access-control/using-iam-permissions)

</details>

---

### Exam 1 · Q39

An application stores all user state in a single MySQL database. The state fields vary by user and evolve as each person uses the application over time. Maintaining a shared relational schema has made it difficult to accommodate these differences.

Which storage option best fits the application’s user-state data?

- A. Firestore
- B. Cloud SQL
- C. Cloud Storage
- D. Spanner

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Firestore

**Correct Answer**

**A. Firestore**

**Exam Reasoning Explanation**

The problem is the shape of the data. Different users need different fields, and those fields change over time. Firestore lets documents in the same collection have different fields, so the application can add state to individual user records without altering a shared table schema. 

**Key Exam Clues**

  * **“State fields vary by user”** points to records that can hold different sets of fields.

  * **“Evolve as each person uses the application”** suggests that new fields may apply only to certain users.

  * **“Difficult to accommodate these differences”** identifies schema maintenance as the problem to solve.

**Why This Is Correct**

Store each user’s state in a Firestore document keyed by user ID. Keep common fields consistent where the application needs to query across users, and add optional fields only to the documents that need them. Existing documents can remain readable without a database-wide schema migration for each new field. 

**Why the Other Options Are Not the Best Fit**

**Option B — Technically Possible but Not Best.** Cloud SQL can host the existing MySQL database and reduce administrative work. Moving the existing tables as-is would leave the schema problem in place. Addressing it would require redesigning how the application stores user state. 

**Option C — Technically Possible but Not Best.** Cloud Storage could hold a JSON object for each user. Updating a field in the object’s contents requires replacing the object, while the application handles parsing and any field-level lookup logic. 

**Option D — Technically Possible but Not Best.** Spanner can store variable attributes in a JSON column within a relational schema. The scenario calls for flexible records and gives no requirement for distributed relational workloads, so Firestore is the more direct fit. 

**Exam Trap**

Flexible fields still need application rules. Decide which fields are required, keep their types consistent, and define what older records should return when a new field is missing.

**Foundation Concept**

A Firestore collection groups related documents. Each document has its own identity and can carry the fields that apply to that record. 

**Real-World Connection**

A learning app can record onboarding progress for new users and add advanced preferences to the same users’ documents as they unlock features. The application only writes the new fields when they become relevant.

**Memory Hook**

**One user ID, one document, optional fields as needed.**

**30-Second Exam Takeaway**

Choose **Firestore** when per-user records need to evolve independently and schema changes are the main source of friction. Keep the fields you query across users consistent.

**Official References**

  * [Firebase — Firestore data model](https://firebase.google.com/docs/firestore/data-model)

  * [Google Cloud — Cloud SQL overview](https://docs.cloud.google.com/sql/docs/introduction)

  * [Google Cloud — Cloud Storage objects](https://docs.cloud.google.com/storage/docs/objects)

  * [Google Cloud — Work with JSON data in Spanner](https://docs.cloud.google.com/spanner/docs/working-with-json)

</details>

---

### Exam 1 · Q46

You’re designing a Spanner database where each customer can have multiple phone numbers. You initially considered storing the numbers in an array on the customer record. Users need to find customers efficiently using only a phone number.

How should you design the schema?

- A. Store the phone numbers in an array column in `Customers` and create a secondary index on that column.
- B. Store each phone number in a separate `Phones` table and add a `CustomerId` column to associate the number with its customer.
- C. Interleave `Phones` as a child table of `Customers`, store one number per row, and create a global secondary index on `PhoneNumber`.
- D. Store the phone numbers in an array column in `Customers` and search the array for a matching number.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Interleave `Phones` as a child table of `Customers`, store one number per row, and create a global secondary index on `PhoneNumber`.

**Correct Answer**

**C. Interleave**`**Phones**`**as a child table of**`**Customers**`**, store one number per row, and create a global secondary index on**`**PhoneNumber**`**.**

**Exam Reasoning Explanation**

A child table models the one-to-many relationship between customers and phone numbers. The global secondary index gives Spanner a direct way to find matching rows across all customers when the caller knows only the phone number. 

**Key Exam Clues**

  * **Multiple phone numbers** suggests one child row per number.

  * **Using only a phone number** means the lookup must work without a `CustomerId`.

**Why This Is Correct**

With `CustomerId` as the leading column in the child table’s primary key, Spanner colocates a customer’s phone rows with the customer record. The global index starts with `PhoneNumber` and includes the child table’s primary key columns, so a phone lookup can return the matching `CustomerId` values from the index. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** Spanner does not support an array column as a secondary index key. 

  * **Option B — Technically Possible but Not Best.** The `CustomerId` column associates each phone with its customer. The proposed design specifies neither a phone-first primary key nor a secondary index for the reverse lookup. 

  * **Option D — Technically Possible but Not Best.** Spanner can test whether an array contains a value. With the array alone, it may need to scan customer rows and evaluate the array for each row. 

**Exam Trap**

The array is the initial design preference, so the schema can change to support the lookup. Spanner search indexes can support array membership queries, but option A specifies a secondary index, which has different key rules. 

**Foundation Concept**

Interleaving controls where related rows are stored. A global secondary index provides a lookup path across parent records using a different leading key. 

**Real-World Connection**

A support agent can search for an incoming caller’s number and retrieve all matching customer IDs. The customer profile can also load that customer’s phone numbers using the child table’s `CustomerId` key prefix. 

**Memory Hook**

Interleave by customer. Index by phone number.

**30-Second Exam Takeaway**

For a repeated value that users need to look up independently of its parent, consider storing one value per child row. Use a global secondary index keyed by that value when the search spans all parents. 

**Official References**

  * [Spanner schemas and interleaved tables](https://docs.cloud.google.com/spanner/docs/schema-and-data-model)

  * [Spanner secondary indexes](https://docs.cloud.google.com/spanner/docs/secondary-indexes)

  * [Spanner search indexes versus secondary indexes](https://docs.cloud.google.com/spanner/docs/full-text-search/search-vs-secondary-index)

  * [Professional Cloud Developer exam guide](https://services.google.com/fh/files/misc/professional_cloud_developer_exam_guide_english.pdf)

</details>

---

### Exam 1 · Q49

You’re migrating the `AccountActivity` table from MySQL to Bigtable. The source table has the following structure:
    
          1. AccountActivity
      2.   Account_id        INT
      3.   Event_timestamp   DATETIME
      4.   Transaction_type  STRING
      5.   Amount            NUMERIC(18, 4)
      6.  
      7. Primary key: (Account_id, Event_timestamp)

Which Bigtable row key should you use to store each activity event as a separate row?

- A. Use `Event_timestamp` followed by `Account_id`.
- B. Use `Event_timestamp` alone.
- C. Use `Account_id` followed by `Event_timestamp`.
- D. Use `Account_id` alone.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Use `Account_id` followed by `Event_timestamp`.

**Correct Answer**

**C. Use**`**Account_id**`**followed by**`**Event_timestamp**`**.**

**Exam Reasoning Explanation**

The source primary key guarantees uniqueness for the **pair** of values. Both field orders preserve that uniqueness, but only the account-first order groups each account’s events into a contiguous range and avoids a timestamp prefix that can concentrate sequential writes. 

**Key Exam Clues**

  * `**(Account_id, Event_timestamp)**` identifies an event using both values.

  * **“Each activity event as a separate row”** means different events need distinct keys.

  * **“Bigtable row key”** makes field order important because Bigtable sorts rows lexicographically by key. 

**Why This Is Correct**

Encode the two values as one key, such as `42#20261128153000`. The `42#` prefix groups account 42’s events, and a fixed-width timestamp suffix that preserves the source precision lets you read a time range for that account. Writes across many active accounts can land in different key ranges. 

**Why the Other Options Are Not the Best Fit**

**Option A — Technically Possible but Not Best.** Both values preserve event uniqueness, but a leading timestamp can concentrate new writes in a narrow key range. It also scatters one account’s events across timestamp ranges. 

**Option B — Incorrect.** Different accounts can have events at the same timestamp. Those events would receive the same row key. This design also starts every key with a timestamp. 

**Option D — Incorrect.** An account can have multiple events. Using the account ID alone would address the same Bigtable row for each event, which fails the requirement to store one row per event. 

**Exam Trap**

Reversing the two fields preserves uniqueness but changes the physical sort order. A timestamp-first key can create a write hotspot even when every key is unique. 

**Foundation Concept**

Bigtable uses the same row key to identify a row and determine where it sorts. A well-chosen prefix groups the rows the application needs to read together. 

**Real-World Connection**

An account activity screen can retrieve one account’s transactions for a statement period by scanning between two keys with the same account prefix and different timestamp bounds.

**Memory Hook**

**The account prefix groups events. The timestamp suffix orders them.**

**30-Second Exam Takeaway**

For one row per event and efficient account history reads, use `**Account_id#Event_timestamp**`. Preserve both fields for uniqueness and put the account ID first to support range reads and spread sequential writes across active accounts.

**Official References**

  * [Bigtable — Schema design best practices](https://docs.cloud.google.com/bigtable/docs/schema-design)

  * [Bigtable — Schema design for time series data](https://docs.cloud.google.com/bigtable/docs/schema-design-time-series)

  * [Bigtable — Tables and views](https://docs.cloud.google.com/bigtable/docs/tables-and-views)

</details>

---

### Exam 1 · Q56

Your application runs in a Compute Engine managed instance group that autoscales based on average CPU utilization. During traffic spikes, response latency rises sharply while the group adds VMs. You also measure that new VMs are ready to serve traffic well before the configured autoscaler initialization period ends.

Which two autoscaler changes should you make to improve response latency during scale-out? **Choose two.**

- A. Add an `autoscale` label to the group’s instance template.
- B. Shorten the autoscaler initialization period to match the measured startup time.
- C. Lower the autoscaler’s target CPU utilization.
- D. Raise the autoscaler’s target CPU utilization.
- E. Remove the health check for individual VMs in the group.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Shorten the autoscaler initialization period to match the measured startup time. **|** C. Lower the autoscaler’s target CPU utilization.

**Correct Answer**

**B. Shorten the autoscaler initialization period to match the measured startup time.**

**C. Lower the autoscaler’s target CPU utilization.**

**Exam Reasoning Explanation**

A lower CPU target lets the group add capacity earlier as load rises. An accurate initialization period lets the autoscaler use CPU data from newly ready VMs sooner when making further scale-out decisions. 

**Key Exam Clues**

  * **Latency rises while the group adds VMs** points to insufficient spare capacity while new VMs start.

  * **VMs are ready well before the initialization period ends** indicates the configured period overestimates startup time.

**Why This Is Correct**

  * **Option B.** For scale-out, the autoscaler excludes utilization data from VMs still within their initialization period. A period that is too long can exclude valid samples and cause the autoscaler to underestimate the required group size. 

  * **Option C.** A lower CPU utilization target gives the group more headroom during rising demand. The same increase in load can trigger scale-out sooner, giving new VMs more time to become ready before existing instances are overloaded. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** Labels organize and filter resources. The CPU-based autoscaler uses utilization data and its configured target. 

  * **Option D — Incorrect.** A higher CPU target allows utilization to rise further before this signal triggers scale-out, leaving less headroom while new VMs start. 

  * **Option E — Different Use Case.** The group’s health check can detect unhealthy VMs and trigger autohealing. Removing it does not tune either the CPU target or the initialization period. 

**Exam Trap**

The **initialization period** , formerly called the **cool-down period** , tells the autoscaler how long to exclude startup samples from scale-out decisions. Shortening it is appropriate here because the current setting exceeds measured startup time. The revised question makes that condition explicit. 

**Foundation Concept**

CPU-based autoscaling evaluates average utilization across the eligible VMs. A busy individual VM can coexist with a group average below the target. 

**Real-World Connection**

Measure the time from VM startup until the application can serve requests. After tuning the CPU target and initialization period, compare p95 response latency and instance count during similar traffic bursts. A lower target can improve latency while increasing the number of VMs the group runs. 

**Memory Hook**

Lower the CPU target for headroom. Match the initialization period to measured startup.

**30-Second Exam Takeaway**

For a CPU-based managed instance group that scales out too late, lower the CPU target. If the initialization period exceeds measured startup time, shorten it so the autoscaler can use valid utilization data sooner. 

**Official References**

  * [Compute Engine CPU-based autoscaling](https://docs.cloud.google.com/compute/docs/autoscaler/scaling-cpu)

  * [Understand autoscaler decisions](https://docs.cloud.google.com/compute/docs/autoscaler/understanding-autoscaler-decisions)

  * [Managed instance group health checks and autohealing](https://docs.cloud.google.com/compute/docs/instance-groups/autohealing-instances-in-migs)

  * [Organize Compute Engine resources using labels](https://docs.cloud.google.com/compute/docs/labeling-resources)

</details>

---

### Exam 1 · Q57

Your company stores 2 PB of application user data in BigQuery and has recently expanded to serve users in the European Union. The warehouse must meet two requirements:

  * Delete all account records associated with a user when that user requests deletion.

  * Keep all EU user data in one designated Google Cloud region within the EU, in a dataset reserved for EU users.

Which two actions should you take? **Choose two.**

- A. Use a Dataflow pipeline to filter out records for each deletion request and reload the remaining data into BigQuery.
- B. Create a Cloud Storage bucket in an EU region and store only EU user data there.
- C. Create a BigQuery dataset in a single EU region and store only EU user data in that dataset.
- D. Use BigQuery DML `DELETE` statements to remove the requesting user’s records from the relevant tables.
- E. Use BigQuery external tables to query user data stored in Cloud Storage.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Create a BigQuery dataset in a single EU region and store only EU user data in that dataset. **|** D. Use BigQuery DML `DELETE` statements to remove the requesting user’s records from the relevant tables.

**Correct Answer**

**C. Create a BigQuery dataset in a single EU region and store only EU user data in that dataset.**

**D. Use BigQuery DML**`**DELETE**`**statements to remove the requesting user’s records from the relevant tables.**

**Exam Reasoning Explanation**

The scenario requires two controls. The **dataset location** determines where native BigQuery tables store their data. A **DML**`**DELETE**` with a condition on the user identifier removes matching rows from each relevant table. 

**Key Exam Clues**

  * **One designated Google Cloud region within the EU** calls for an explicit regional dataset location.

  * **When that user requests deletion** calls for a repeatable operation that targets one user’s records.

  * **2 PB** makes filtering and reloading the warehouse for individual requests an inefficient approach.

**Why This Is Correct**

Choose a named BigQuery region, such as `europe-west4` in the Netherlands, and direct EU user data to the dedicated dataset. For each deletion request, use `DELETE` with a user-specific `WHERE` condition in every table that contains the user’s account records. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Dataflow can filter and rewrite data. Reloading the remaining records for each request adds a pipeline and a bulk rewrite where BigQuery supports targeted row deletion. 

  * **Option B — Different Use Case.** A regional bucket controls where its objects are stored. The location of native BigQuery tables is set on the dataset. 

  * **Option E — Different Use Case.** External tables let BigQuery read files in Cloud Storage. They are read-only from BigQuery, so BigQuery DML cannot delete individual records from those files. 

**Exam Trap**

Verify the dataset’s exact location when the requirement names a single region. A general `EU` location label gives less explicit placement than selecting a named region such as `europe-west4`. 

**Foundation Concept**

DML removes matching rows from active tables. BigQuery can retain historical versions through time travel and fail-safe, so the recovery windows also matter if the company imposes a deadline for permanent erasure. 

**Real-World Connection**

Route EU records to the designated regional dataset at ingestion. When a deletion request arrives, use the account ID to remove matching rows from each table holding that user’s account information. 

**Memory Hook**

Dataset location controls placement. DML controls which rows remain active.

**30-Second Exam Takeaway**

For regional residency in BigQuery, create a dataset in the required region and store the relevant records there. For per-user deletion, apply a user-scoped `DELETE` to every affected native table and account for the recovery window. 

**Official References**

  * [BigQuery locations](https://docs.cloud.google.com/bigquery/docs/locations)

  * [BigQuery DML syntax](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/dml-syntax)

  * [BigQuery time travel and fail-safe retention](https://docs.cloud.google.com/bigquery/docs/time-travel)

  * [BigQuery external tables and their limitations](https://docs.cloud.google.com/bigquery/docs/external-tables)

</details>

---

### Exam 2 · Q2

Your application already uploads reports to a Cloud Storage bucket. You want each completed report upload to publish a message to a Pub/Sub topic with the least implementation effort.

What should you do?

- A. Deploy a Cloud Run function that responds to completed uploads and publishes a message to the Pub/Sub topic.
- B. Deploy a Google Kubernetes Engine application that receives each report and publishes a message to the Pub/Sub topic.
- C. Configure the Cloud Storage bucket to publish `OBJECT_FINALIZE` notifications directly to the Pub/Sub topic.
- D. Deploy an App Engine application that receives each report and publishes a message to the Pub/Sub topic.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Configure the Cloud Storage bucket to publish `OBJECT_FINALIZE` notifications directly to the Pub/Sub topic.

**Correct Answer**

**C. Configure the Cloud Storage bucket to publish**`**OBJECT_FINALIZE**`**notifications directly to the Pub/Sub topic.**

**Exam Reasoning Explanation**

Cloud Storage can publish object events directly to Pub/Sub. A bucket notification configuration supplies both the event filter and the destination topic, so the existing application can keep uploading reports through its current path. 

**Key Exam Clues**

  * **Already uploads reports** means the bucket can produce the event.

  * **Completed report upload** points to `OBJECT_FINALIZE`.

  * **Least implementation effort** favors a built-in notification configuration.

**Why This Is Correct**

`OBJECT_FINALIZE` fires when Cloud Storage successfully creates an object or a new generation of an existing object. Set the notification’s destination to the Pub/Sub topic and grant the bucket project’s Cloud Storage service agent `roles/pubsub.publisher` on that topic. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Eventarc can invoke a Cloud Run function when an object is finalized. You would also need to write and deploy the function that republishes the event. 

  * **Option B — Technically Possible but Not Best.** A GKE application can publish to Pub/Sub, but this design adds a workload and redirects uploads through it.

  * **Option D — Technically Possible but Not Best.** An App Engine receiver also requires a new application and publishing code. The bucket already has the information needed to publish the event. 

**Exam Trap**

Choose the event that matches the action. `OBJECT_METADATA_UPDATE` signals a change to an existing object’s metadata. `OBJECT_FINALIZE` signals successful creation of the uploaded object generation. 

**Foundation Concept**

Cloud Storage notifications have at-least-once delivery. A subscriber can receive more than one message for the same upload, so repeated notifications should be safe to process.

**Real-World Connection**

If reports share a bucket with other files, store them under a prefix such as `reports/` and configure the notification to match that prefix. This keeps unrelated uploads out of the report-processing topic. 

**Memory Hook**

Upload complete → `OBJECT_FINALIZE` → Pub/Sub.

**30-Second Exam Takeaway**

For a message immediately following a successful Cloud Storage upload, configure a bucket notification for `OBJECT_FINALIZE` and point it at the Pub/Sub topic. The bucket’s service agent needs permission to publish. 

**Official References**

  * [Cloud Storage Pub/Sub notifications and event types](https://docs.cloud.google.com/storage/docs/pubsub-notifications)

  * [Configure Pub/Sub notifications and grant publisher access](https://docs.cloud.google.com/storage/docs/reporting-changes)

  * [Cloud Storage notification CLI and prefix filtering](https://docs.cloud.google.com/sdk/gcloud/reference/storage/buckets/notifications/create)

  * [Trigger Cloud Run from Cloud Storage events](https://docs.cloud.google.com/run/docs/triggering/storage-triggers)

</details>

---

### Exam 2 · Q6

Your application runs on Compute Engine VMs in project A and needs to publish messages to a Pub/Sub topic in project B. You want to authenticate the workload securely and grant it access only to the required topic.

What should you do?

- A. Attach a service account from project A to the VMs and grant it Pub/Sub Publisher on the topic in project B.
- B. Configure Application Default Credentials to use a private key for a service account from project B and grant it Pub/Sub Publisher on project A.
- C. Attach a service account from project B to the VMs and grant it Pub/Sub Publisher on project A.
- D. Configure Application Default Credentials to use a private key for a service account from project A and grant it Pub/Sub Publisher on the topic in project B.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Attach a service account from project A to the VMs and grant it Pub/Sub Publisher on the topic in project B.

**Correct Answer**

**A. Attach a service account from project A to the VMs and grant it Pub/Sub Publisher on the topic in project B.**

**Exam Reasoning Explanation**

Use the VM’s attached service account for authentication. Grant that identity `roles/pubsub.publisher` on the destination topic for authorization. The service account and the topic can belong to different projects. 

**Key Exam Clues**

  * **Compute Engine VMs in project A** identifies where to attach the workload identity.

  * **Pub/Sub topic in project B** identifies where to grant publish access.

  * **Only the required topic** calls for a topic-level IAM grant.

**Why This Is Correct**

Application Default Credentials (ADC) can obtain credentials for the attached service account from the VM metadata server. The topic-level Pub/Sub Publisher role supplies `pubsub.topics.publish` for the destination topic, and the VM can authenticate without a distributed private key. 

**Why the Other Options Are Not the Best Fit**

  * **Option B — Incorrect.** The private key can authenticate the service account, but a Publisher grant on project A applies to resources in project A. The destination topic is in project B. 

  * **Option C — Incorrect.** Attaching an account from project B to a VM in project A introduces cross-project attachment requirements. Even if attachment succeeds, the Publisher grant is scoped to the wrong project. 

  * **Option D — Technically Possible but Not Best.** The topic-level grant is correct. A private key adds distribution and rotation work when Compute Engine can supply credentials for an attached identity. 

**Exam Trap**

The service account’s home project and the IAM grant’s scope are separate. For cross-project publishing, follow the target topic when deciding where to grant access. 

**Foundation Concept**

ADC answers **who is calling** by obtaining credentials. The topic’s IAM policy answers **whether that caller can publish**. 

**Real-World Connection**

Enable the Pub/Sub API in project A and configure the publisher to target `projects/PROJECT_B/topics/TOPIC_ID`. The client can authenticate through ADC using the VM’s attached service account. 

**Memory Hook**

Attach the identity where the code runs. Grant access where the topic lives.

**30-Second Exam Takeaway**

For Compute Engine publishing across projects, attach a service account to the VM and use ADC. Grant Pub/Sub Publisher on the specific destination topic in the other project. 

**Official References**

  * [Pub/Sub IAM and cross-project publishing](https://docs.cloud.google.com/pubsub/docs/access-control)

  * [Authenticate Compute Engine workloads using service accounts](https://docs.cloud.google.com/compute/docs/access/authenticate-workloads)

  * [How Application Default Credentials works](https://docs.cloud.google.com/docs/authentication/application-default-credentials)

  * [Best practices for managing service account keys](https://docs.cloud.google.com/iam/docs/best-practices-for-managing-service-account-keys)

</details>

---

### Exam 2 · Q8

Your company is migrating an on-premises Hadoop environment to Google Cloud. The cost of storing data in HDFS is rising, and maintaining HDFS takes too much time. You want to reduce that burden while keeping changes to the existing analytics jobs and architecture to a minimum.

How should you migrate?

- A. Rebuild the Hadoop environment on Compute Engine VMs with HDD-backed disks and migrate the existing jobs and HDFS data.
- B. Run the existing Hadoop jobs on a Managed Service for Apache Spark cluster. Move the HDFS data to Cloud Storage and use the Cloud Storage connector to access it.
- C. Move the Hadoop environment to a Managed Service for Apache Spark cluster and store the HDFS data on larger HDD-backed disks.
- D. Load the Hadoop data into BigQuery and modify the analytics jobs to read from BigQuery tables.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Run the existing Hadoop jobs on a Managed Service for Apache Spark cluster. Move the HDFS data to Cloud Storage and use the Cloud Storage connector to access it.

**Correct Answer**

**B. Run the existing Hadoop jobs on a Managed Service for Apache Spark cluster. Move the HDFS data to Cloud Storage and use the Cloud Storage connector to access it.**

**Exam Reasoning Explanation**

The migration needs to preserve the Hadoop processing model while moving durable data off cluster-managed HDFS. The Cloud Storage connector lets Hadoop jobs read and write Cloud Storage objects directly through the Hadoop filesystem interface. 

**Key Exam Clues**

  * **Cost of storing data in HDFS is rising** favors storage that scales independently of the cluster.

  * **Maintaining HDFS takes too much time** points to managed object storage for persistent data.

  * **Keep changes to existing analytics jobs to a minimum** favors preserving Hadoop and changing its storage paths.

**Why This Is Correct**

Managed Service for Apache Spark clusters include the Cloud Storage connector by default. Jobs that use the Hadoop filesystem interface can use `gs://` paths to access the migrated files. The data remains available when the compute cluster is shut down. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** HDD-backed Persistent Disk can be economical for sequential workloads. A self-managed Hadoop deployment still leaves the team operating the VMs and HDFS. 

  * **Option C — Technically Possible but Not Best.** The managed cluster reduces compute administration, but larger disks keep durable data in HDFS and preserve the need to plan cluster storage capacity. 

  * **Option D — Technically Possible but Not Best.** Hadoop jobs can access BigQuery through a connector, but this migration requires adapting file-based jobs to read from BigQuery tables.

**Exam Trap**

Google now calls Dataproc on Compute Engine **Managed Service for Apache Spark**. Its managed clusters support Apache Hadoop jobs, and the Cloud Storage connector supports direct access from those jobs. 

**Foundation Concept**

Separating storage from compute gives the data and the cluster independent lifecycles. Cloud Storage can retain inputs and results while clusters are created, resized, or shut down according to job demand. 

**Real-World Connection**

Use Storage Transfer Service to copy on-premises HDFS files into a Cloud Storage bucket. Update the input and output paths for a representative Hadoop job to `gs://`, then compare its results with the on-premises run before switching production jobs.

**Memory Hook**

Keep the Hadoop jobs. Move durable data to Cloud Storage.

**30-Second Exam Takeaway**

When the problem is HDFS cost and maintenance, run existing Hadoop jobs on a managed cluster and use its Cloud Storage connector. This keeps the processing model familiar and lets persistent storage scale independently. 

**Official References**

  * [Cloud Storage connector for Hadoop and Spark](https://docs.cloud.google.com/managed-spark/docs/concepts/connectors/cloud-storage)

  * [Hadoop data storage on Managed Service for Apache Spark](https://docs.cloud.google.com/managed-spark/docs/concepts/hdfs)

  * [Transfer data from HDFS to Cloud Storage](https://docs.cloud.google.com/storage-transfer/docs/create-transfers/agent-based/hdfs)

  * [Managed Service for Apache Spark release notes](https://docs.cloud.google.com/managed-spark/docs/release-notes)

</details>

---

### Exam 2 · Q9

Your application runs on Google Kubernetes Engine (GKE). You need to make it publicly accessible through a Google Cloud external Application Load Balancer for HTTP(S) traffic.

Which Kubernetes resource should you configure?

- A. Create an Ingress and set its `spec.type` to `LoadBalancer`.
- B. Create a Service for the application using the default Service type.
- C. Create an external GKE Ingress that routes requests to the application’s Service.
- D. Create a Service for the application and set its `spec.type` to `LoadBalancer`.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Create an external GKE Ingress that routes requests to the application’s Service.

**Correct Answer**

**C. Create an external GKE Ingress that routes requests to the application’s Service.**

**Exam Reasoning Explanation**

The requirement specifies a public **HTTP(S) Application Load Balancer**. When you create an external GKE Ingress, the GKE Ingress controller provisions that load balancer and configures its routing from the Ingress rules. 

**Key Exam Clues**

  * **Publicly accessible** calls for an external frontend.

  * **Application Load Balancer for HTTP(S)** calls for Layer 7 traffic handling.

**Why This Is Correct**

Configure the Ingress with `kubernetes.io/ingress.class: gce` to select the external GKE Ingress class. Reference the application’s Service and port in the Ingress rule. To serve HTTPS, configure a TLS certificate for the frontend. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** The Ingress API has no `spec.type` field. `LoadBalancer` is a value for a Kubernetes Service’s `spec.type`. 

  * **Option B — Different Use Case.** A Service defaults to `ClusterIP`, which provides an internal endpoint. It can serve as an Ingress backend with container-native load balancing, but creating it alone leaves the public frontend unconfigured. 

  * **Option D — Different Use Case.** An external `LoadBalancer` Service on GKE provisions a regional passthrough Network Load Balancer at Layer 4. It can carry HTTP traffic over TCP, but it lacks HTTP routing features such as path matching.

**Exam Trap**

Both Ingress and a `LoadBalancer` Service can expose an application publicly. The distinguishing clue is **which load balancer GKE must provision**. 

**Foundation Concept**

The Ingress defines how external requests map to Services. Each Service identifies the application Pods that should receive the traffic. 

**Real-World Connection**

A team can use one external GKE Ingress to route `/api` to an API Service and `/` to a frontend Service through the same public IP address. 

**Memory Hook**

GKE Ingress for HTTP routing. `LoadBalancer` Service for network passthrough.

**30-Second Exam Takeaway**

For a public GKE application that requires an HTTP(S) Application Load Balancer, configure an external GKE Ingress and reference the backend Service. Select the resource based on the required load-balancer layer. 

**Official References**

  * [Configure GKE Ingress for external Application Load Balancers](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/load-balance-ingress)

  * [GKE LoadBalancer Services](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/service-load-balancer)

  * [Kubernetes Ingress API reference](https://kubernetes.io/docs/reference/kubernetes-api/networking/ingress-v1/)

  * [Kubernetes Service types](https://kubernetes.io/docs/concepts/services-networking/service)

</details>

---

### Exam 2 · Q10

Your application runs on Compute Engine VMs and uses a service account to call Google Cloud APIs. You want the application to obtain its credentials securely at runtime.

What should you do?

- A. Attach a service account to the VMs and configure the application to authenticate through Application Default Credentials (ADC).
- B. Generate a P12 service account key in the Google Cloud console and copy it to each VM before starting the application.
- C. Commit a JSON service account key to the source repository and have the CI/CD pipeline package it with the application.
- D. Issue signed HTTP URLs that the application can use to access the required resources.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Attach a service account to the VMs and configure the application to authenticate through Application Default Credentials (ADC).

**Correct Answer**

**A. Attach a service account to the VMs and configure the application to authenticate through Application Default Credentials (ADC).**

**Exam Reasoning Explanation**

Compute Engine can provide credentials for the service account attached to each VM. When ADC finds no credential override, it obtains short-lived access tokens from the VM metadata server. This avoids creating and distributing a private key file. 

**Key Exam Clues**

  * **Runs on Compute Engine VMs** means the workload can use an attached service account.

  * **Obtain its credentials securely at runtime** favors short-lived tokens over distributing private keys.

**Why This Is Correct**

Attach a user-managed service account with only the IAM roles the workload needs. Google Cloud client libraries use ADC to find the attached identity and manage access tokens for API calls. 

**Why the Other Options Are Not the Best Fit**

  * **Option B — Technically Possible but Not Best.** P12 keys are available for backward compatibility. Copying a private key to each VM adds distribution, storage, and rotation work. 

  * **Option C — Incorrect.** Committing the key puts it in repository history, and packaging it spreads copies to build artifacts and deployed VMs. Anyone who obtains the key can use its service account credentials. 

  * **Option D — Different Use Case.** A Cloud Storage signed URL grants time-limited access to a particular resource and operation. The workload needs a service account identity for its Google Cloud API calls. 

**Exam Trap**

ADC is a credential discovery mechanism. It checks `GOOGLE_APPLICATION_CREDENTIALS` and the local ADC file before trying the metadata server. A credential file configured on the VM can override the attached identity. 

**Foundation Concept**

ADC supplies credentials that identify the caller. IAM roles determine which actions that identity is authorized to perform. On Compute Engine, OAuth access scopes can further restrict API calls. 

**Real-World Connection**

For an image processor running in a managed instance group, attach a dedicated service account through the instance template and grant it access to the required storage resources. Replacement VMs can authenticate through ADC as soon as the workload starts.

**Memory Hook**

Attach the identity. Let ADC obtain the token.

**30-Second Exam Takeaway**

For a Compute Engine workload that calls Google Cloud APIs, attach a least-privilege service account to the VM and use ADC. The metadata server supplies short-lived tokens, so deployment does not require a private key file. 

**Official References**

  * [How Application Default Credentials works](https://docs.cloud.google.com/docs/authentication/application-default-credentials)

  * [Authenticate Compute Engine workloads using service accounts](https://docs.cloud.google.com/compute/docs/access/authenticate-workloads)

  * [Create and delete service account keys](https://docs.cloud.google.com/iam/docs/keys-create-delete)

  * [Best practices for managing service account keys](https://docs.cloud.google.com/iam/docs/best-practices-for-managing-service-account-keys)

</details>

---

### Exam 2 · Q11

Your application is running in production. Once a new version is ready, you want to route all new production requests to it in a single cutover. The previous version must remain deployed so you can route traffic back to it if a problem occurs.

Which deployment strategy should you use?

- A. Canary deployment
- B. Rolling deployment
- C. Recreate deployment
- D. Blue/green deployment

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Blue/green deployment

**Correct Answer**

**D. Blue/green deployment**

**Exam Reasoning Explanation**

The requirements are a full traffic cutover and an already-deployed rollback target. Blue/green deployment keeps both versions deployed and uses a routing change to decide which version serves production traffic. 

**Key Exam Clues**

  * **All new production requests in a single cutover** calls for switching traffic to the new version at once.

  * **The previous version must remain deployed** means rollback can reuse the existing deployment.

**Why This Is Correct**

Deploy and validate the new version in the green environment while the blue environment continues serving production. When green is ready, direct production traffic to it. Keep blue deployed during the rollback window so you can redirect traffic back if needed. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** A canary starts with a subset of production traffic and increases the share in stages. The scenario calls for a single full cutover. 

  * **Option B — Different Use Case.** A rolling update gradually replaces old instances. Once it completes, restoring the previous version requires rolling back the workload, since its old instances have been replaced. 

  * **Option C — Violates Requirement.** A recreate deployment terminates the old instances before starting the new ones, removing the deployed rollback target. 

**Exam Trap**

A canary can eventually reach 100% traffic. The distinguishing clue is **how** it gets there. In this scenario, the team wants one cutover after validation. 

**Foundation Concept**

Blue/green separates deployment from traffic activation. The new version can be deployed and tested before it receives production traffic. 

**Real-World Connection**

On Cloud Run, deploy a tagged revision with no production traffic and test it through its tagged URL. Then assign it 100% of service traffic. If a problem appears, reassign traffic to the previous revision. 

**Memory Hook**

Deploy both versions. Switch traffic. Keep the previous version ready for rollback.

**30-Second Exam Takeaway**

Choose **blue/green** when you need a full traffic cutover and want rollback to be a routing change to an already-deployed version.

**Official References**

  * [Google Cloud example of blue/green traffic routing](https://docs.cloud.google.com/service-mesh/legacy/load-balancing-apis/configure-advanced-traffic-management)

  * [Cloud Run traffic migration and rollbacks](https://docs.cloud.google.com/run/docs/rollouts-rollbacks-traffic-migration)

  * [Cloud Deploy canary strategy](https://docs.cloud.google.com/deploy/docs/deployment-strategies/canary)

  * [Kubernetes rolling and recreate strategies](https://kubernetes.io/docs/tasks/run-application/update-deployment-rolling/)

</details>

---

### Exam 2 · Q13

A Linux application consumes messages from a subscription on a single Pub/Sub topic and inserts a corresponding database row for each message. To reduce costs, you run the application on preemptible Compute Engine VMs. You need a VM shutdown script that initiates a graceful shutdown when a VM is preempted. What should the script do?

- A. Warn all signed-in users that the VM is shutting down and ask them to save their work and sign out.
- B. Send an interprocess signal to the application so it can close its database connection.
- C. Write a marker file that the application checks every five minutes. Have the application close its database connection when it detects the file.
- D. Publish a shutdown notice to the Pub/Sub topic. Have the application close its database connection when it receives the notice.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Send an interprocess signal to the application so it can close its database connection.

**Correct Answer**

**B. Send an interprocess signal to the application so it can close its database connection.**

**Exam Reasoning Explanation**

Compute Engine gives a preemptible VM a best-effort shutdown period of up to 30 seconds. A local process signal lets the shutdown script notify the worker on that VM promptly, giving the application time to begin cleanup. 

**Key Exam Clues**

  * **Preemptible Compute Engine VMs** make prompt notification important because the shutdown window is short.

  * **A VM shutdown script** identifies the trigger and the machine whose worker needs to stop.

  * **Inserts a corresponding database row** means the worker needs to handle any in-flight writes before closing its connection.

**Why This Is Correct**

The script can send `SIGTERM` to the local subscriber process. The application must handle that signal to initiate graceful shutdown, including stopping new work and closing the database connection. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** A broadcast warns users at their terminals. The subscriber process needs its own shutdown notification. 

  * **Option C — Violates Requirement.** Five-minute polling can delay detection well past the VM’s shutdown window. The VM may stop before the application sees the file. 

  * **Option D — Technically Possible but Not Best.** A Pub/Sub notice adds a publish-and-deliver round trip. If multiple workers share the subscription, another worker can receive the notice intended for the VM that is shutting down. 

**Exam Trap**

The application already uses Pub/Sub, so publishing a shutdown notice can look natural. The notice must reach a specific process on a specific VM. A local signal targets that process directly. 

**Foundation Concept**

The VM shutdown script detects the lifecycle event and signals the worker. The worker owns cleanup because it knows which messages it is processing and which database writes are still in flight. 

**Real-World Connection**

On `SIGTERM`, an order-processing worker can stop accepting new messages, acknowledge only messages whose database writes have committed, and close its connection pool. Pub/Sub can redeliver messages that remain unacknowledged after their acknowledgment deadlines expire. 

**Memory Hook**

The VM signals. The worker cleans up.

**30-Second Exam Takeaway**

For a Linux worker on a preemptible VM, have the shutdown script signal the local process and let the application handle cleanup. Use the short, best-effort window to finish in-flight work where possible. 

**Official References**

  * [Google Cloud — Preemptible VM shutdown behavior](https://docs.cloud.google.com/compute/docs/instances/preemptible)

  * [Linux manual — Signals and signal handlers](https://man7.org/linux/man-pages/man7/signal.7.html)

  * [Google Cloud — Pub/Sub subscriber best practices](https://docs.cloud.google.com/pubsub/docs/subscribe-best-practices)

  * [Google Cloud — Professional Cloud Developer exam guide](https://services.google.com/fh/files/misc/professional_cloud_developer_exam_guide_english.pdf)

</details>

---

### Exam 2 · Q17

Your team is preparing to launch new applications on Google Cloud. Before release, you need to compare their performance with the existing applications under the same full stream of live production requests. The existing applications must continue serving users during the test. Which deployment approach should you use?

- A. Use a canary deployment and gradually increase the share of live requests served by the new applications.
- B. Use a blue/green deployment and switch production traffic to the new environment after validation.
- C. Run a side-by-side performance test by mirroring all production requests to the new applications.
- D. Use a rolling update and replace the existing application instances in batches.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Run a side-by-side performance test by mirroring all production requests to the new applications.

**Correct Answer**

**C. Run a side-by-side performance test by mirroring all production requests to the new applications.**

**Exam Reasoning Explanation**

Traffic mirroring sends a copy of each production request to the new applications while the existing applications continue returning the responses users receive. Both environments process the same live workload, so the team can compare backend performance before cutover. 

**Key Exam Clues**

  * **The same full stream** requires both versions to receive the complete workload.

  * **Live production requests** gives both versions the actual request mix and traffic spikes.

  * **Before release** and **continue serving users** mean the existing applications remain responsible for client responses.

**Why This Is Correct**

Configure the router to mirror 100% of the relevant requests to the new backends. Instrument both versions to compare request counts, processing latency, and error rates under the same traffic conditions. For example, Google Cloud’s global external Application Load Balancer omits mirrored requests from its logs and metrics, so collect the comparison metrics at the application backends.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** A canary sends a portion of live traffic to the new version during validation. At full cutover, the new version serves those users directly.

  * **Option B — Technically Possible but Not Best.** Blue/green gives you two environments and a controlled switch between them. The switch alone sends the full production stream to one environment at a time.

  * **Option D — Different Use Case.** A rolling update gradually replaces instances to maintain availability. It shares the workload across the instances serving traffic during the rollout.

**Exam Trap**

A conventional A/B traffic split assigns each request to one version. If both versions need to process the **same requests at full volume** , configure traffic mirroring.

**Foundation Concept**

Traffic routing determines which backend answers the client. Traffic mirroring can send copies to another backend independently of that decision.

**Real-World Connection**

Before releasing a new product catalog API, a team mirrors all read requests to the candidate version and compares its p95 latency and error rate with the current version during a peak shopping period.

**Memory Hook**

For full-load testing before cutover, copy every request and keep the current backend answering.

**30-Second Exam Takeaway**

Choose traffic mirroring when both versions need the complete production workload and the current version must keep serving users. Measure the candidate’s performance from its backend telemetry.

**Official References**

  * [Google Cloud — Request mirroring for global external Application Load Balancers](https://docs.cloud.google.com/load-balancing/docs/https/setting-up-global-traffic-mgmt)

  * [Google Cloud — Canary deployment strategy](https://docs.cloud.google.com/deploy/docs/deployment-strategies/canary)

  * [AWS — Blue/green and rolling deployment strategies](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs_service-options.html)

  * [Kubernetes — Deployments and rolling updates](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

</details>

---

### Exam 2 · Q19

You’re building an internal finance tool on Compute Engine behind an HTTPS load balancer. Employees already have Google Workspace accounts. The tool must authenticate them with those accounts and allow access only to members of the finance department.

What should you do?

- A. Enable Identity-Aware Proxy (IAP) for the load balancer backend, grant access to the finance Google Group, and have the application validate client certificates issued to finance staff.
- B. Use Cloud Armor to allow requests from corporate IP ranges, then issue client certificates to finance staff and validate them in the application.
- C. Use Cloud Armor to allow requests from corporate IP ranges and have the application validate a JWT supplied with each request.
- D. Enable Identity-Aware Proxy (IAP) for the load balancer backend, grant access to the finance Google Group, and validate the IAP-signed JWT in the application.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Enable Identity-Aware Proxy (IAP) for the load balancer backend, grant access to the finance Google Group, and validate the IAP-signed JWT in the application.

**Correct Answer**

**D. Enable Identity-Aware Proxy (IAP) for the load balancer backend, grant access to the finance Google Group, and validate the IAP-signed JWT in the application.**

**Exam Reasoning Explanation**

IAP authenticates employees with their existing Google accounts and applies an IAM policy to decide who can access the backend. Granting access to the finance Google Group ties that decision to department membership.

**Key Exam Clues**

  * **Existing Google Workspace accounts** give IAP an identity source.

  * **Only members of the finance department** calls for group-based authorization.

  * **Compute Engine behind an HTTPS load balancer** supports enabling IAP for the backend. 

**Why This Is Correct**

Grant the finance group **IAP-secured Web App User** (`roles/iap.httpsResourceAccessor`) on the protected backend. The application should validate the signed JWT in `X-Goog-IAP-JWT-Assertion`, including its signature, issuer, audience, and expiration. The expected audience identifies the specific backend service. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** The IAP group policy handles access. Adding client certificates introduces a separate credential lifecycle, while the backend needs to validate the assertion that IAP provides. 

  * **Option B — Different Use Case.** IP filtering and client certificates can restrict connections. This design uses a separate certificate identity system from the Google Workspace accounts and finance group specified in the question. 

  * **Option C — Incorrect.** The IP allowlist checks network origin. A JWT-based solution also needs a trusted issuer and an authorization policy that checks finance membership. This option configures only the network rule and token validation.

**Exam Trap**

Employees in different departments can share the same corporate egress IP. Use the finance group to authorize individual users and the signed IAP assertion to verify the request at the backend. 

**Foundation Concept**

Authentication establishes the employee’s identity. Authorization applies the backend’s IAM policy to that identity. IAP performs both checks before forwarding the request. 

**Real-World Connection**

Bind `finance@example.com` to the finance tool’s IAP-protected backend. When an employee joins or leaves the department, update the group membership so it reflects who should have access. 

**Memory Hook**

IAP checks the group. The backend checks the signature.

**30-Second Exam Takeaway**

For a department-only web application behind an HTTPS load balancer, use IAP with a Google Group grant on the protected backend. Validate IAP’s signed assertion in the application. 

**Official References**

  * [Enable IAP for Compute Engine](https://docs.cloud.google.com/iap/docs/enabling-compute-howto)

  * [Identity-Aware Proxy authentication and authorization](https://docs.cloud.google.com/iap/docs/concepts-overview)

  * [Validate IAP-signed JWT headers](https://docs.cloud.google.com/iap/docs/signed-headers-howto)

  * [Cloud Armor security policies](https://docs.cloud.google.com/armor/docs/security-policy-overview)

</details>

---

### Exam 2 · Q23

You’re building a high-profile, stateless web application on Google Cloud. It may receive no requests for days and then experience sudden traffic spikes. You need the application to scale capacity up and down automatically while minimizing operating costs. Which architecture should you choose?

- A. Deploy a Python application backed by Firestore on an autoscaling Compute Engine managed instance group.
- B. Deploy a Python application backed by Firestore as a Cloud Run service.
- C. Deploy a Python application backed by Cloud SQL to the App Engine standard environment.
- D. Deploy a C# application backed by Firestore to the App Engine flexible environment.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Deploy a Python application backed by Firestore as a Cloud Run service.

**Correct Answer**

**B. Deploy a Python application backed by Firestore as a Cloud Run service.**

**Exam Reasoning Explanation**

Cloud Run adds instances as requests arrive and can scale to zero when the service is idle. Request-based billing suits the application’s sporadic traffic. Firestore stores application data independently and charges for usage and stored data without requiring a dedicated database instance to stay running. 

**Key Exam Clues**

  * **Stateless web application** means any available instance can handle a request.

  * **No requests for days** makes idle capacity an important cost consideration.

  * **Sudden traffic spikes** call for scaling driven by incoming requests.

**Why This Is Correct**

Use a Cloud Run service with zero minimum instances and request-based billing. When requests return, Cloud Run starts instances automatically. The application reads persistent data from Firestore, so it can resume serving requests after all prior instances have stopped.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** A managed instance group can autoscale, but common web-serving signals such as average CPU utilization and HTTP load-balancing capacity require at least one VM. Scaling to zero requires a compatible signal and additional configuration.

  * **Option C — Technically Possible but Not Best.** App Engine standard can scale the application to zero. The Cloud SQL instance runs independently and continues to incur instance charges while it is running.

  * **Option D — Technically Possible but Not Best.** App Engine flexible can add capacity during spikes, but its autoscaling configuration requires a minimum of at least one instance, which creates an idle compute cost.

**Exam Trap**

Check the application and database tiers separately. Scaling the web tier to zero removes its idle instance capacity. A database that stays running can still contribute a baseline cost.

**Foundation Concept**

Stateless instances can be replaced because persistent data lives outside them. That lets the compute tier scale with request volume while the database retains the application’s data.

**Real-World Connection**

A promotional site might sit idle between campaigns, then receive a surge when a campaign email goes out. Cloud Run can start web instances as requests arrive, while Firestore continues to hold the campaign content.

**Memory Hook**

For intermittent traffic, check what keeps running when requests stop.

**30-Second Exam Takeaway**

For a stateless web app with long idle periods and unpredictable spikes, choose request-driven compute that can scale to zero. Evaluate the database’s idle costs separately.

**Official References**

  * [Google Cloud — Cloud Run billing settings and autoscaling](https://docs.cloud.google.com/run/docs/configuring/billing-settings)

  * [Google Cloud — Compare App Engine standard and flexible environments](https://docs.cloud.google.com/appengine/docs/the-appengine-environments)

  * [Google Cloud — Cloud SQL instance lifecycle and charges](https://docs.cloud.google.com/sql/docs/mysql/start-stop-restart-instance)

  * [Google Cloud — Compute Engine managed instance group autoscaling](https://docs.cloud.google.com/compute/docs/autoscaler)

</details>

---

### Exam 2 · Q24

You’re deploying a Cloud Run function that calls other Google Cloud resources. You want to follow least privilege for both the function’s runtime identity and the principal that deploys it. Which IAM configuration should you use?

- A. Create a runtime service account and grant it the Editor role. Allow the deployer to generate access tokens for the account.
- B. Create a runtime service account and grant it the Editor role. Allow the deployer to act as the account during deployment.
- C. Create a runtime service account and grant it a custom IAM role with only the permissions the function needs. Allow the deployer to act as the account during deployment.
- D. Create a runtime service account and grant it a custom IAM role with only the permissions the function needs. Allow the deployer to generate access tokens for the account.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Create a runtime service account and grant it a custom IAM role with only the permissions the function needs. Allow the deployer to act as the account during deployment.

**Correct Answer**

**C. Create a runtime service account and grant it a custom IAM role with only the permissions the function needs. Allow the deployer to act as the account during deployment.**

**Exam Reasoning Explanation**

The function needs permission to access its target resources. The deployer needs `iam.serviceAccounts.actAs` on the runtime service account to attach it to the function. A narrowly scoped custom role limits what the function can do, and the Service Account User role supplies the attachment permission. 

**Key Exam Clues**

  * **Calls other Google Cloud resources** points to the permissions the function uses at runtime.

  * **Least privilege** calls for granting only the required operations at the narrowest supported resource scope.

  * **Principal that deploys it** points to permission to attach the runtime service account.

**Why This Is Correct**

Grant the custom role to the runtime service account on the resources the function needs. Grant the deployer `roles/iam.serviceAccountUser` on that specific service account. Once attached, the account serves as the function’s identity for Google Cloud API calls.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** Editor grants broad permissions, and access-token creation alone is insufficient to attach the account during deployment.

  * **Option B — Violates Requirement.** The deployer can attach the account, but Editor grants the function more access than its resource calls require.

  * **Option D — Incorrect.** The custom role limits runtime access. The deployer still needs `iam.serviceAccounts.actAs` to attach the account.

**Exam Trap**

`iam.serviceAccounts.getAccessToken` lets a principal obtain short-lived credentials for the service account. `iam.serviceAccounts.actAs` lets a deployer attach that account to a workload.

**Foundation Concept**

The runtime role answers **what can the function do?** The role on the service account answers **who can deploy a workload that runs as this identity?**

**Real-World Connection**

If a function only publishes audit events, grant its runtime service account publish permission on the audit topic. Grant the deployment pipeline Service Account User on that runtime account so it can attach the account when releasing a new version.

**Memory Hook**

`actAs` attaches the identity. The runtime role governs what it can access.

**30-Second Exam Takeaway**

Give the function a dedicated service account with only the resource permissions it needs. Give the deployer `actAs` on that account so it can attach the identity at deployment.

**Official References**

  * [Google Cloud — Cloud Run functions overview](https://docs.cloud.google.com/run/docs/functions/overview)

  * [Google Cloud — Configure a Cloud Run service identity](https://docs.cloud.google.com/run/docs/configuring/services/service-identity)

  * [Google Cloud IAM — Roles for service account authentication](https://docs.cloud.google.com/iam/docs/service-account-permissions)

  * [Google Cloud IAM — Basic, predefined, and custom roles](https://docs.cloud.google.com/iam/docs/roles-overview)

</details>

---

### Exam 2 · Q25

You operate a SaaS blogging platform on a shared Google Kubernetes Engine (GKE) cluster. Each customer gets a dedicated deployment of the blogging application. You need to isolate the deployments so customers can access only their own blogs and one tenant’s workloads cannot interfere with another’s. Which GKE configuration should you use?

- A. Place each tenant’s blog in a separate namespace and enforce Kubernetes NetworkPolicies that restrict traffic between tenant workloads.
- B. Review GKE audit logs for suspicious container activity and remove containers identified as malicious.
- C. Build a custom container image for the blogging application and use Binary Authorization to block images that fail the deployment policy.
- D. Enable application-layer secrets encryption on the GKE cluster to protect stored Kubernetes Secrets.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Place each tenant’s blog in a separate namespace and enforce Kubernetes NetworkPolicies that restrict traffic between tenant workloads.

**Correct Answer**

**A. Place each tenant’s blog in a separate namespace and enforce Kubernetes NetworkPolicies that restrict traffic between tenant workloads.**

**Exam Reasoning Explanation**

Each customer’s deployment needs a boundary within the shared cluster. A namespace gives you a scope for that tenant’s Kubernetes resources. Enforced NetworkPolicies let you control which Pods can communicate across those boundaries. 

**Key Exam Clues**

  * **Shared GKE cluster** calls for isolation within a common platform.

  * **Dedicated deployment** gives each customer a distinct set of workloads to place in a namespace.

  * **One tenant’s workloads cannot interfere with another’s** calls for enforcing boundaries between tenant workloads.

**Why This Is Correct**

Put each blog’s Pods and Services in its tenant namespace. Apply ingress and egress policies that deny cross-tenant traffic by default and allow the connections each blog requires. This gives the platform an enforceable network boundary for each deployment.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Different Use Case.** Audit logs help investigate Kubernetes API activity. Removing a container after discovery is a response to an incident and leaves cross-tenant traffic unrestricted.

  * **Option C — Different Use Case.** Binary Authorization controls which images can be deployed. An approved image can still communicate with other workloads if cluster networking permits it.

  * **Option D — Different Use Case.** Application-layer secrets encryption protects Kubernetes Secrets stored in the cluster state database. It leaves Pod communication rules unchanged.

**Exam Trap**

A namespace scopes Kubernetes resources and policies. Pods can still communicate across namespaces until an enforced network policy restricts the connection.

**Foundation Concept**

NetworkPolicies control Pod connectivity. The application or gateway authorizes each customer for the requested blog, and namespace resource quotas can limit each tenant’s consumption of shared capacity.

**Real-World Connection**

A SaaS gateway can verify that a signed-in customer belongs to the tenant in the request before routing to that tenant’s blog. The blog’s NetworkPolicies can allow traffic from the gateway and block direct connections from other tenants’ Pods.

**Memory Hook**

Use the namespace to scope the tenant. Use NetworkPolicies to control who can connect.

**30-Second Exam Takeaway**

For dedicated tenant workloads on shared GKE, start with one namespace per tenant and enforce network policies across those boundaries. Use tenant-aware authorization for customer access to the blogs.

**Official References**

  * [Google Cloud — GKE cluster multitenancy](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/multitenancy-overview)

  * [Google Cloud — GKE audit logging](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/audit-logging)

  * [Google Cloud — Binary Authorization overview](https://docs.cloud.google.com/binary-authorization/docs/overview)

  * [Google Cloud — Application-layer secrets encryption in GKE](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/encrypting-secrets)

</details>

---

### Exam 2 · Q30

You’re deploying a public web application on Compute Engine. Users must be able to reach the application over HTTP and HTTPS. You also need occasional SSH access from a remote laptop to maintain individual web servers. Which configuration follows Google’s recommended practices?

- A. Place VMs with only internal IP addresses behind an external Application Load Balancer for web traffic. Use Identity-Aware Proxy (IAP) TCP forwarding for SSH.
- B. Place VMs with only internal IP addresses behind an external proxy Network Load Balancer. Use that load balancer to serve the application.
- C. Assign each web server VM its own external IP address. Allow all inbound traffic through the VPC firewall.
- D. Place VMs with only internal IP addresses behind an external Application Load Balancer. Open SSH access to a bastion host with a public IP address and connect to the web servers through it.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Place VMs with only internal IP addresses behind an external Application Load Balancer for web traffic. Use Identity-Aware Proxy (IAP) TCP forwarding for SSH.

**Correct Answer**

**A. Place VMs with only internal IP addresses behind an external Application Load Balancer for web traffic. Use Identity-Aware Proxy (IAP) TCP forwarding for SSH.**

**Exam Reasoning Explanation**

The application needs a public web endpoint, while SSH needs an authorized path to a specific VM. The external Application Load Balancer handles HTTP and HTTPS. IAP checks the administrator’s identity and permissions before tunneling SSH to the VM’s internal IP address.

**Key Exam Clues**

  * **HTTP and HTTPS** point to an external Application Load Balancer.

  * **SSH from a remote laptop** calls for an administrative connection from outside the VPC.

  * **Individual web servers** means the administrator must be able to select a specific VM.

**Why This Is Correct**

Configure HTTP and HTTPS frontends on the load balancer and keep the web VMs on internal IP addresses. Allow TCP port `22` from IAP’s forwarding range and grant authorized administrators the **IAP-secured Tunnel User** role on the target VMs, along with the permissions needed to sign in to the guest OS.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Incorrect.** A proxy Network Load Balancer can forward TCP traffic, but the configuration provides no administrative SSH path. Google recommends an external Application Load Balancer for HTTPS workloads.

  * **Option C — Violates Requirement.** Public IP addresses and unrestricted ingress expose every web server directly to the internet, including its SSH port if SSH is listening.

  * **Option D — Technically Possible but Not Best.** A bastion can reach private VMs, but this design adds an internet-facing host to patch and maintain. IAP provides the needed SSH path without that host.

**Exam Trap**

IAP TCP forwarding protects the administrative SSH path in this design. The public website continues to receive HTTP and HTTPS traffic through the Application Load Balancer.

**Foundation Concept**

A VM can serve a public application through a load balancer even when the VM itself has only an internal IP address.

**Real-World Connection**

An authorized administrator can run `gcloud compute ssh WEB_VM --tunnel-through-iap` to inspect a particular web server while customers continue using the public endpoint.

**Memory Hook**

Web traffic through the load balancer. SSH through IAP.

**30-Second Exam Takeaway**

Use an external Application Load Balancer for public HTTP and HTTPS. For occasional SSH access to private Compute Engine backends, use IAP TCP forwarding with scoped permissions and firewall rules.

**Official References**

  * Verify HTTP and HTTPS support and the recommended load balancer for each traffic type. [ Choose a load balancer](https://docs.cloud.google.com/load-balancing/docs/choosing-load-balancer)

  * Compare IAP TCP forwarding, direct SSH exposure, and bastion hosts.[Cloud — Best practices for controlling SSH network access](https://docs.cloud.google.com/compute/docs/connect/ssh-best-practices/network-access)

  * Verify the firewall and IAM requirements for IAP tunnels. [ Use IAP for TCP forwarding](https://docs.cloud.google.com/iap/docs/using-tcp-forwarding)

  * Verify the SSH command and tunneling to an internal IP address. [ Connect to Linux VMs using IAP](https://docs.cloud.google.com/compute/docs/connect/ssh-using-iap)

</details>

---

### Exam 2 · Q35

Your application runs on a Compute Engine VM and calls backend services packaged as standalone Docker containers. The backend VMs belong to managed instance groups in multiple regions. You want the application to use the same service name regardless of which backend handles the request. The value of an HTTP request header must determine which service implementation receives the call.

Which Google Cloud feature should you use?

- A. Route requests through a regional internal Application Load Balancer.
- B. Discover backend endpoints through Service Directory.
- C. Configure Cloud Service Mesh using Google Cloud service routing APIs.
- D. Configure Cloud Service Mesh using Istio APIs on Google Kubernetes Engine.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Configure Cloud Service Mesh using Google Cloud service routing APIs.

**Correct Answer**

**C. Configure Cloud Service Mesh using Google Cloud service routing APIs.**

**Exam Reasoning Explanation**

The caller needs a stable service name and a routing policy that selects an implementation for each request. Cloud Service Mesh can apply that policy to HTTP traffic from Compute Engine workloads. The application sends the request with the relevant header, and the mesh selects the backend.

**Key Exam Clues**

  * **“Standalone Docker containers”** and **“Compute Engine”** point to a VM-based deployment.

  * **“Managed instance groups in multiple regions”** requires routing beyond a single regional backend scope.

  * **“The value of an HTTP request header”** calls for request-level routing to distinct implementations.

**Why This Is Correct**

With Cloud Service Mesh, an Envoy proxy on the calling VM can apply an `HTTPRoute` rule that matches a header value and selects a backend service. The backend service can point to managed instance groups, so the application can keep using the same service name as backend VMs scale or change.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** A regional internal Application Load Balancer supports header-based routing, but its backends must be in the same region as the load balancer. Enabling global access expands where clients can connect from.

  * **Option B — Different Use Case.** Service Directory lets clients discover registered endpoints. It does not inspect each HTTP request and forward it according to a header value.

  * **Option D — Different Use Case.** The Istio API configuration in this option is for workloads on GKE. The caller and backends in this scenario run on standalone Compute Engine VMs, for which Google documents the Google Cloud service routing APIs.

**Exam Trap**

The load balancer option is specifically **regional**. A **cross-region** internal Application Load Balancer can also match HTTP headers and use backends in multiple regions. The deployment mode determines the backend scope.

**Foundation Concept**

Google combined Traffic Director and Anthos Service Mesh into Cloud Service Mesh. For an all-Compute Engine deployment, the relevant configuration uses Google Cloud service routing APIs. The routing policy chooses an implementation, and the selected backend service distributes traffic to its instances.

**Real-World Connection**

A billing application calls a single pricing service name. Requests with `X-Pricing-Version: v2` go to the new implementation, while the default route sends other requests to the existing implementation. Each implementation can scale independently.

**Memory Hook**

The service name identifies what to call. The header selects which implementation handles it.

**30-Second Exam Takeaway**

For VM-based microservices that need header-based routing across regions, look for Cloud Service Mesh with Google Cloud service routing APIs. With an internal Application Load Balancer, check the backend scope of the specific deployment mode.

**Official References**

  * [Google Cloud — Cloud Service Mesh overview and control plane choices ](https://docs.cloud.google.com/service-mesh/docs/overview)

  * [Google Cloud — Advanced traffic management with Cloud Service Mesh ](https://docs.cloud.google.com/service-mesh/docs/service-routing/advanced-traffic-management)

  * [Google Cloud — Internal Application Load Balancer deployment modes ](https://docs.cloud.google.com/load-balancing/docs/l7-internal)

  * [Google Cloud — Service Directory overview ](https://docs.cloud.google.com/service-directory/docs/overview)

</details>

---

### Exam 2 · Q40

Your team is building an ecommerce website where signed-in users can add items to a shopping cart. The website must sign users out after 30 minutes of inactivity. When a user signs in again, the items in their cart must still be available.

Which storage design follows Google Cloud best practices for these requirements?

- A. Save each shopping cart as a Cloud Storage object named after the session ID.
- B. Store session information in Pub/Sub and shopping cart information in Cloud SQL.
- C. Store session information in Memorystore for Redis or Memorystore for Valkey, and store shopping cart information in Firestore.
- D. Store session and shopping cart information in a MySQL database that your team runs on multiple Compute Engine VMs.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Store session information in Memorystore for Redis or Memorystore for Valkey, and store shopping cart information in Firestore.

**Correct Answer**

**C. Store session information in Memorystore for Redis or Memorystore for Valkey, and store shopping cart information in Firestore.**

**Exam Reasoning Explanation**

The session and cart have different lifetimes. The session must expire 30 minutes after the user’s last activity. The cart must survive sign-out and be retrievable under a new session. Use an expiring session key in Memorystore and a durable cart document in Firestore keyed by user ID.

**Key Exam Clues**

  * **“30 minutes of inactivity”** calls for a sliding timeout that resets on qualifying user activity.

  * **“Signs in again”** means the user may receive a new session ID.

  * **“Items in their cart must still be available”** calls for persistence tied to the user’s account.

**Why This Is Correct**

Set a 30-minute time to live on the session key and refresh it when the user performs a qualifying action. The application treats a missing or expired key as an ended session. Firestore stores the cart independently, so the application can retrieve it by user ID after the next sign-in.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** Cloud Storage can persist the cart object, but the object name ties it to a temporary session ID. The design provides neither session expiration nor a stable way to find the cart after the user signs in again.

  * **Option B — Different Use Case.** Cloud SQL can persist the cart. Pub/Sub delivers messages asynchronously and does not provide the keyed session lookup and sliding expiration that the application needs.

  * **Option D — Technically Possible but Not Best.** MySQL can store both types of state, but the team must implement session expiration and operate database replication, backups, and failover across the VMs. The managed services fit the two storage requirements with less operational work.

**Exam Trap**

A 30-minute TTL set only at sign-in implements a fixed session lifetime. An inactivity timeout requires refreshing the TTL when the user is active.

**Foundation Concept**

Use a temporary session ID for authentication state and a stable user ID for account data. Google has deprecated Memorystore for Memcached and recommends Memorystore for Valkey as its migration destination.

**Real-World Connection**

When a shopper adds an item, the application updates the Firestore cart for that user and refreshes the Memorystore session TTL. After the session expires, the shopper signs in again and the application loads the same cart.

**Memory Hook**

Expire the session by session ID. Restore the cart by user ID.

**30-Second Exam Takeaway**

Use Memorystore for short-lived sessions that need fast lookups and sliding expiration. Store account data that must survive sign-out in a durable database such as Firestore.

**Official References**

  * [Google Cloud — Memorystore for Memcached deprecation and alternatives ](https://docs.cloud.google.com/memorystore/docs/memcached/deprecation/memcached)

  * [Valkey — Refreshing key expiration with EXPIRE ](https://valkey.io/commands/expire/)

  * [Google Cloud — Firestore in Native mode overview ](https://docs.cloud.google.com/firestore/native/docs/overview)

</details>

---

### Exam 2 · Q41

You are building a website that lets clients download a file. The website must provide a download link that grants access for a defined period.

Which design should you use?

- A. Set an expiration on an HTTP cookie. When the application determines that the cookie is valid, fetch the file from Cloud Storage and serve it to the client.
- B. Create a temporary Cloud Storage bucket with an expiration setting. Grant download access to the bucket, copy the file into it, and share the download link.
- C. Send the file to the client as an email attachment.
- D. Generate a Cloud Storage signed URL for the file with the required expiration and give the link to the client.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Generate a Cloud Storage signed URL for the file with the required expiration and give the link to the client.

**Correct Answer**

**D. Generate a Cloud Storage signed URL for the file with the required expiration and give the link to the client.**

**Exam Reasoning Explanation**

The time limit applies to download access. A signed URL authorizes a specific download request for a specific Cloud Storage object. Cloud Storage checks the signature and expiration when the client uses the link.

**Key Exam Clues**

  * **“Download a file”** points to read access for one object.

  * **“For a defined period”** calls for an expiration on the authorization.

  * **“Provide a download link”** fits a signed URL the website can return directly to the client.

**Why This Is Correct**

Keep the object private and have the application generate a V4 signed URL for an HTTP `GET` request using an identity with permission to read it. The client downloads directly from Cloud Storage without needing Google Cloud credentials. The same link stops authorizing new requests after it expires.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** An application can enforce a server-side session timeout and serve the file itself. Cookie expiration alone controls how long the browser retains the cookie. The application would still need to validate authorization and handle the download.

  * **Option B — Incorrect.** Cloud Storage lifecycle rules act on objects, and their actions can occur after the eligibility time. Creating a temporary bucket and granting bucket-level access adds overhead and provides no precise expiration for the download link as described.

  * **Option C — Violates Requirement.** An email attachment delivers a copy that the recipient can retain. It provides no expiring website download link.

**Exam Trap**

A signed URL is a bearer link. Anyone who obtains it can use it while it is valid, so the application should give it only to a client it has authorized.

**Foundation Concept**

Signed URL expiration governs future requests to Cloud Storage. A copy that a client has already downloaded remains on that client’s device.

**Real-World Connection**

After verifying that a customer owns an order, a billing portal creates a 15-minute signed URL for that order’s invoice. The customer downloads the PDF directly from Cloud Storage.

**Memory Hook**

One file, one download link, one expiration.

**30-Second Exam Takeaway**

For a time-limited download of a private Cloud Storage object, generate a signed `GET` URL. Set its lifetime to the required access window and let Cloud Storage enforce it.

**Official References**

  * [Google Cloud — Cloud Storage signed URLs ](https://docs.cloud.google.com/storage/docs/access-control/signed-urls)

  * [Google Cloud — Cloud Storage Object Lifecycle Management ](https://docs.cloud.google.com/storage/docs/lifecycle)

  * [**MDN — HTTP Set-Cookie expiration attributes**](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)

</details>

---

### Exam 2 · Q42

Several teams run applications on a shared Google Kubernetes Engine (GKE) cluster. Their workloads have different CPU and memory needs. You need a resource-sharing policy that accounts for each workload’s needs and prevents any one team from consuming more than its share of cluster capacity.

Which two actions should you take? **(Choose two.)**

- A. Create a Kubernetes ServiceAccount for each application in the team’s namespace and configure its Pods to use that account.
- B. Create a `LimitRange` in each team’s namespace to supply default CPU and memory settings.
- C. Specify CPU and memory requests and limits in each workload’s Pod specification.
- D. Give each team its own namespace and apply a `ResourceQuota` to each namespace.
- E. Use Kubernetes `ValidatingAdmissionPolicy` to require namespace labels, and use node taints and Pod tolerations to control which nodes workloads can share.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Specify CPU and memory requests and limits in each workload’s Pod specification. **|** D. Give each team its own namespace and apply a `ResourceQuota` to each namespace.

**Correct Answer**

**C. Specify CPU and memory requests and limits in each workload’s Pod specification.**

**D. Give each team its own namespace and apply a**`**ResourceQuota**`**to each namespace.**

**Exam Reasoning Explanation**

The policy must work at two levels. Workload requests tell the scheduler how much CPU and memory each Pod needs. Namespace quotas cap the combined resource requests and limits that each team can declare.

**Key Exam Clues**

  * **“Different CPU and memory needs”** calls for workload-specific settings.

  * **“Several teams”** points to namespaces as the scope for team-level quotas.

  * **“More than its share”** calls for an aggregate cap across each team’s workloads.

**Why This Is Correct**

With **C** , the scheduler uses resource requests to place Pods on nodes with sufficient allocatable capacity. The kubelet enforces resource limits at runtime. With **D** , Kubernetes rejects a request to create a Pod if admitting it would exceed the namespace’s quota. Together, the controls account for individual workload needs and constrain each team’s aggregate allocation.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** A Kubernetes ServiceAccount gives a workload an identity for authentication. CPU and memory allocation is controlled through workload specifications and quota policies.

  * **Option B — Technically Possible but Not Best.** A `LimitRange` supplies fallback values when a workload omits resource settings. Namespace-wide defaults cannot express the different needs of individual applications or enforce a team-wide aggregate quota.

  * **Option E — Different Use Case.** Admission policy can enforce labels, and taints and tolerations affect which nodes can run a Pod. These controls address metadata and placement. Google documents `ValidatingAdmissionPolicy` as a migration path from the deprecated Policy Controller.

**Exam Trap**

A `ResourceQuota` caps what a namespace can claim. Pods still need enough allocatable CPU and memory on an eligible node before the scheduler can place them.

**Foundation Concept**

Requests guide scheduling, limits constrain runtime consumption, and quotas govern aggregate allocations in a namespace. A `LimitRange` can fill in missing settings as a fallback.

**Real-World Connection**

A checkout API and a reporting worker have different memory profiles, so each deployment declares its own requests and limits. Their teams have separate namespaces with quotas, preventing a reporting scale-up from exceeding that team’s allocation.

**Memory Hook**

Size each workload with requests and limits. Cap each team with a namespace quota.

**30-Second Exam Takeaway**

For a shared GKE cluster, declare resource requests and limits per workload and apply a `ResourceQuota` per team namespace. Size the quotas against available cluster capacity so admitted workloads can be scheduled.

**Official References**

  * [Google Cloud — GKE cluster multi-tenancy and resource quotas ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/multitenancy-overview)

  * [Kubernetes — Resource management for Pods and containers ](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)

  * [**Kubernetes — Limit ranges**](https://kubernetes.io/docs/concepts/policy/limit-range/)

  * [Google Cloud — Migrate from Policy Controller ](https://docs.cloud.google.com/kubernetes-engine/docs/deprecations/policy-controller)

</details>

---

### Exam 2 · Q43

You are designing the deployment architecture for a new application. Infrastructure definitions and subsequent changes must be versioned and auditable. The application and its deployment pipeline should use Google-managed services wherever possible, and the application must run on a serverless compute platform.

Which architecture meets all three requirements?

- A. Use a Cloud Build pipeline to provision the infrastructure with Infrastructure Manager. Build a container from the latest application source and deploy it to a Compute Engine VM.
- B. Store the application source and Terraform configuration in Git. Use Cloud Build to apply the Terraform configuration, then deploy the application as a Cloud Run function in a later pipeline step.
- C. Provision the infrastructure separately with `gcloud` commands. Configure Cloud Build to pull application source from Git, build a container, and deploy it to Cloud Run.
- D. Run a self-managed Jenkins installation on Google Cloud. Configure its pipeline to pull application source from Git and deploy it to App Engine.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Store the application source and Terraform configuration in Git. Use Cloud Build to apply the Terraform configuration, then deploy the application as a Cloud Run function in a later pipeline step.

**Correct Answer**

**B. Store the application source and Terraform configuration in Git. Use Cloud Build to apply the Terraform configuration, then deploy the application as a Cloud Run function in a later pipeline step.**

**Exam Reasoning Explanation**

Evaluate the infrastructure, pipeline, and runtime separately. Git tracks the Terraform definitions and their changes. Cloud Build executes the deployment and records the build run. Cloud Run functions provides the serverless runtime.

**Key Exam Clues**

  * **“Infrastructure definitions and subsequent changes”** means version control must cover infrastructure as well as application code.

  * **“Google-managed services wherever possible”** favors Cloud Build over a Jenkins installation your team operates.

  * **“Serverless compute platform”** rules out a Compute Engine VM as the application runtime.

**Why This Is Correct**

Terraform defines the desired infrastructure in code that reviewers can compare across Git commits. Cloud Build can apply the configuration from a specific revision and record the deployment in its build history. A later pipeline step deploys the application to Cloud Run functions, where Google manages the underlying compute.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** Infrastructure Manager provides managed infrastructure provisioning, but the application still runs on a Compute Engine VM. Packaging the application in a container leaves the runtime VM-based.

  * **Option C — Violates Requirement.** Cloud Build and Cloud Run meet the managed pipeline and serverless runtime requirements. As described, the Git workflow tracks only application source. The separate `gcloud` commands provide no versioned infrastructure definition.

  * **Option D — Technically Possible but Not Best.** App Engine meets the serverless requirement, but the team still operates Jenkins. The pipeline also versions only the application source and leaves infrastructure changes outside the described workflow.

**Exam Trap**

A managed deployment pipeline can deploy to either a serverless runtime or a VM. Check where the application actually runs. For infrastructure provisioning, Infrastructure Manager is Google’s migration path from Deployment Manager.

**Foundation Concept**

Git history shows what infrastructure configuration changed. Build history shows which deployment ran and whether it succeeded. Together, they let a team trace a deployment back to the configuration it applied.

**Real-World Connection**

A team changes a Pub/Sub subscription in Terraform. After review and merge, Cloud Build applies the approved Git revision and deploys the updated event handler to Cloud Run functions. The team can trace both steps to the same commit.

**Memory Hook**

Version infrastructure in Git, deploy it with Cloud Build, and run the application on serverless compute.

**30-Second Exam Takeaway**

Check three things independently: whether the infrastructure is versioned, who operates the deployment pipeline, and where the application runs. Git-backed Terraform, Cloud Build, and Cloud Run functions meet those requirements together.

**Official References**

  * [Google Cloud — Manage infrastructure as code with Terraform, Cloud Build, and GitOps ](https://docs.cloud.google.com/docs/terraform/resource-management/managing-infrastructure-as-code)

  * [**Google Cloud — Deploy to Cloud Run functions using Cloud Build**](https://docs.cloud.google.com/build/docs/deploying-builds/deploy-functions)

  * [Google Cloud — Deployment Manager deprecation and migration to Infrastructure Manager ](https://docs.cloud.google.com/deployment-manager/docs/deprecations)

  * [Google Cloud — Compute Engine overview ](https://docs.cloud.google.com/compute/docs/overview)

</details>

---

### Exam 2 · Q44

Your team builds and runs containerized workloads across several Google Cloud projects. An application running in a Google Kubernetes Engine (GKE) Pod needs to call Google Cloud APIs.

How should you configure the application to authenticate?

- A. Use Workload Identity Federation for GKE to let the Pod’s Kubernetes ServiceAccount impersonate an IAM service account.
- B. Bind an IAM service account to a Kubernetes RBAC role and use that binding to authorize the application.
- C. Store an IAM service account key in a Kubernetes Secret and make it available to the Pod.
- D. Attach an IAM service account to the GKE nodes and have the application use the node identity.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Use Workload Identity Federation for GKE to let the Pod’s Kubernetes ServiceAccount impersonate an IAM service account.

**Correct Answer**

**A. Use Workload Identity Federation for GKE to let the Pod’s Kubernetes ServiceAccount impersonate an IAM service account.**

**Exam Reasoning Explanation**

The application needs its own identity to call Google Cloud APIs. Workload Identity Federation for GKE gives the Pod short-lived credentials tied to its Kubernetes ServiceAccount. IAM permissions on the target resources determine what the application can do, including in another project.

**Key Exam Clues**

  * **“Running in a GKE Pod”** identifies the workload as the unit of identity.

  * **“Call Google Cloud APIs”** points to Google Cloud IAM authorization.

  * **“Several Google Cloud projects”** makes it important to grant permissions on the resources the workload actually needs.

**Why This Is Correct**

Configure the Pod to run as a dedicated Kubernetes ServiceAccount. Link that account to an IAM service account and grant it permission to impersonate that account. The application obtains short-lived credentials through the GKE metadata server. Grant the IAM service account only the roles it needs on the target resources.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Different Use Case.** Kubernetes RBAC authorizes operations on Kubernetes resources, such as listing Pods. Calls to Google Cloud services require IAM permissions on the target resources.

  * **Option C — Technically Possible but Not Best.** A Kubernetes Secret can hold a service account key, but that leaves the team responsible for distributing, protecting, and rotating a long-lived credential.

  * **Option D — Technically Possible but Not Best.** GKE uses the node identity for tasks such as pulling container images. Using that identity for application calls shares its permissions across workloads on the node and makes per-application access harder to control.

**Exam Trap**

The Pod runs as a Kubernetes ServiceAccount. The linked IAM service account is the identity it impersonates when calling Google Cloud APIs.

**Foundation Concept**

Workload Identity Federation for GKE supports two paths. Where the target API supports it, grant IAM permissions directly to the federated Kubernetes principal. IAM service account impersonation is the path described in this question.

**Real-World Connection**

An image-processing Pod in one project reads objects from a Cloud Storage bucket in another. Its Kubernetes ServiceAccount impersonates an IAM service account that has read access to that bucket.

**Memory Hook**

The Pod uses a Kubernetes ServiceAccount. Google Cloud IAM grants access to the resource.

**30-Second Exam Takeaway**

Use Workload Identity Federation for GKE when a Pod needs to call Google Cloud APIs. Grant permissions at the target resource and use short-lived credentials scoped to the workload’s identity.

**Official References**

  * [Google Cloud — Authenticate to Google Cloud APIs from GKE workloads ](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/workload-identity)

  * [Google Cloud — Workload Identity Federation for GKE and credential alternatives ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/workload-identity)

  * [Google Cloud — Authorize actions in GKE clusters using RBAC ](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/role-based-access-control)

</details>

---

### Exam 2 · Q46

Your company runs an on-premises ecommerce website as a monolith. You plan to extract its features into microservices on Google Cloud in stages. Online sales generate most of the company’s revenue, so the first migration must minimize disruption to the business.

Which feature should you migrate first?

- A. Extract order fulfillment, which connects to the order database, the inventory system, and a third-party shipping provider.
- B. Extract payment processing, which connects to the storefront, the order database, and a third-party payment provider.
- C. Extract the product catalog, which connects to the storefront and the product database.
- D. Extract the shopping cart, which connects to the storefront, the cart database, the inventory system, and payment processing.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Extract the product catalog, which connects to the storefront and the product database.

**Correct Answer**

**C. Extract the product catalog, which connects to the storefront and the product database.**

**Exam Reasoning Explanation**

Choose the first feature by weighing integration complexity and the business impact of a failed cutover. The product catalog has the fewest listed dependencies and can be migrated without moving payment or fulfillment logic in the same stage.

**Key Exam Clues**

  * **“In stages”** allows the team to validate one feature before moving others.

  * **“Online sales generate most of the company’s revenue”** gives checkout and payment failures a high business cost.

  * **“Connects to the storefront and the product database”** gives the catalog the smallest integration scope among the options.

**Why This Is Correct**

The team can test the catalog’s storefront interface and database access in isolation from the checkout and fulfillment workflows. That narrower scope lets the team validate its deployment and cutover process before taking on features with more dependencies.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Fulfillment must coordinate order data, inventory, and a shipping provider. A cutover failure could delay shipments for orders customers have already placed.

  * **Option B — Technically Possible but Not Best.** Payment processing includes a third-party integration and sits directly on the revenue path. A failed cutover could prevent customers from completing purchases.

  * **Option D — Technically Possible but Not Best.** The cart has the most listed dependencies, including inventory and payment processing. Migrating it first increases the number of checkout interactions the team must validate.

**Exam Trap**

Dependency count is only one signal. Also ask what customers and operations teams would be unable to do if the feature failed during cutover.

**Foundation Concept**

An incremental migration moves one well-bounded capability at a time. Each cutover gives the team evidence it can use to improve the next migration stage.

**Real-World Connection**

The team routes a small share of catalog requests to the new Google Cloud service and compares response accuracy, latency, and error rates. If the results fall short, it can route those requests back to the on-premises catalog.

**Memory Hook**

Start with fewer dependencies and a smaller business impact if the cutover fails.

**30-Second Exam Takeaway**

For the first stage of a monolith migration, prioritize a feature with a clear boundary, few dependencies, and a manageable failure impact. Use that cutover to validate the process before migrating revenue-critical workflows.

**Official References**

  * [Google Cloud — Assess workloads and choose what to migrate first ](https://docs.cloud.google.com/architecture/migration-to-gcp-assessing-and-discovering-your-workloads)

  * [Google Cloud — Plan your migration waves ](https://docs.cloud.google.com/migration-center/docs/plan-migration-waves)

  * [**Google Cloud — Best practices for validating a migration plan**](https://docs.cloud.google.com/architecture/migration-to-google-cloud-best-practices)

</details>

---

### Exam 2 · Q47

Your team is building an application on Cloud Run that uses PostgreSQL. All traffic between the application and the database must use private IP connectivity within Google Cloud. You want to use Google-managed services wherever possible and keep the network design simple.

Which architecture best meets these requirements?

- A. Deploy Cloud Run and a Compute Engine VM running PostgreSQL in the same project. Give the VM an internal IP, configure private services access, and connect Cloud Run to the VM through a Serverless VPC Access connector.
- B. Deploy Cloud Run and a Compute Engine VM running PostgreSQL in separate projects. Give the VM an internal IP and configure private services access. Connect the VPC networks with Cloud VPN, and use a Serverless VPC Access connector for Cloud Run.
- C. Deploy Cloud Run and Cloud SQL for PostgreSQL in the same project. Configure a private IP for Cloud SQL using private services access, and attach Cloud Run to that VPC through a Serverless VPC Access connector.
- D. Deploy Cloud Run and Cloud SQL for PostgreSQL in separate projects. Configure a private IP for Cloud SQL using private services access. Connect the VPC networks with Cloud VPN, and use a Serverless VPC Access connector for Cloud Run.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Deploy Cloud Run and Cloud SQL for PostgreSQL in the same project. Configure a private IP for Cloud SQL using private services access, and attach Cloud Run to that VPC through a Serverless VPC Access connector.

**Correct Answer**

**C. Deploy Cloud Run and Cloud SQL for PostgreSQL in the same project. Configure a private IP for Cloud SQL using private services access, and attach Cloud Run to that VPC through a Serverless VPC Access connector.**

**Exam Reasoning Explanation**

Cloud SQL meets the managed PostgreSQL requirement. Private services access connects the application’s VPC to the Google-managed network that hosts Cloud SQL. The Serverless VPC Access connector gives Cloud Run an outbound path into that VPC, where it can reach the database’s private IP.

**Key Exam Clues**

  * **“Use private IP connectivity”** requires a path from Cloud Run to the database’s internal address.

  * **“Google-managed services wherever possible”** favors Cloud SQL over PostgreSQL administered on a VM.

  * **“Keep the network design simple”** favors using the VPC already connected to Cloud SQL through private services access.

**Why This Is Correct**

Configure the connector in the VPC where you established private services access for Cloud SQL. Cloud Run can then connect to the instance’s private IP on PostgreSQL port `5432`. This provides a private path without adding a VPN between application and database networks.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** A connector can reach the VM’s internal IP, but the team still operates PostgreSQL. The VM already belongs to the customer VPC, so reaching it does not require private services access.

  * **Option B — Violates Requirement.** The database remains self-managed, and the VPN adds routing and operational work. Private services access is unnecessary for reaching the VM’s own internal IP.

  * **Option D — Technically Possible but Not Best.** A Cloud VPN connection can support private access to Cloud SQL with the appropriate route advertisements and route export. This design adds a second VPC and VPN configuration when the scenario calls for a simple private connection.

**Exam Trap**

A shared project alone does not establish connectivity. Cloud Run must send database traffic into a VPC with a route to Cloud SQL’s private IP. The connector handles outbound traffic. Cloud Run ingress is configured separately.

**Foundation Concept**

Private services access gives the customer VPC a private path to Cloud SQL. Direct VPC egress and Serverless VPC Access are both supported ways for Cloud Run to reach that VPC. For a new Cloud Run deployment, Google recommends **Direct VPC egress** when available.

**Real-World Connection**

A Cloud Run orders service connects to a private-only Cloud SQL for PostgreSQL instance. The team verifies that the application’s connection string uses the private database address and tests the connection from a deployed Cloud Run revision.

**Memory Hook**

Cloud Run needs an egress path to the VPC. Cloud SQL needs a private IP reachable from that VPC.

**30-Second Exam Takeaway**

Use managed Cloud SQL for PostgreSQL, configure private IP connectivity, and give Cloud Run an egress path into the database-connected VPC. A Serverless VPC Access connector is the supported method in the best listed option. Direct VPC egress is Google’s current recommendation for new deployments where available.

**Official References**

  * [Google Cloud — Connect Cloud Run to Cloud SQL for PostgreSQL ](https://docs.cloud.google.com/sql/docs/postgres/connect-run)

  * [Google Cloud — Configure private services access for Cloud SQL for PostgreSQL ](https://docs.cloud.google.com/sql/docs/postgres/configure-private-services-access)

  * [**Google Cloud — Send serverless traffic to a VPC network**](https://docs.cloud.google.com/vpc/docs/serverless-vpc-access)

</details>

---

### Exam 2 · Q49

Your team is breaking an existing monolithic application into microservices that can be composed into larger workflows. You need to define how callers interact with each service and ensure that the services can handle their expected workloads.

Which two design practices should you adopt? **(Choose two.)**

- A. Implement each microservice in the same programming language as the application that calls it.
- B. Run enough instances of each microservice to meet its performance requirements.
- C. Define an API contract that the microservice and its callers agree to follow.
- D. Require asynchronous communication for every interaction between a microservice and its callers.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Run enough instances of each microservice to meet its performance requirements. **|** C. Define an API contract that the microservice and its callers agree to follow.

**Correct Answer**

**B. Run enough instances of each microservice to meet its performance requirements.**

**C. Define an API contract that the microservice and its callers agree to follow.**

**Exam Reasoning Explanation**

A composable service needs a predictable interface and enough capacity to serve its callers. The API contract defines what callers can depend on. Sizing each service independently lets the team meet its performance targets as demand changes.

**Key Exam Clues**

  * **“Composed into larger workflows”** points to explicit interfaces that multiple callers can use.

  * **“How callers interact”** calls for agreement on requests, responses, and errors.

  * **“Expected workloads”** means instance capacity should reflect each service’s demand.

**Why This Is Correct**

**B** lets the team size each service against its own traffic, throughput, and latency targets. **C** gives callers a consistent interface, allowing the service team to change its implementation while preserving the behavior callers depend on.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** A shared language can simplify tooling, but services can interoperate across languages through a common API contract. Requiring the same language unnecessarily couples implementation choices.

  * **Option D — Technically Possible but Not Best.** Asynchronous messaging fits workflows where the caller can continue while work completes. Synchronous request-response fits interactions where the caller needs an immediate result. The workflow determines which pattern to use.

**Exam Trap**

Loose coupling comes from a clear service boundary. A synchronous API can preserve that boundary when callers depend on its published contract and the workflow requires an immediate response.

**Foundation Concept**

An API contract defines externally visible behavior. The implementation and the number of running instances can evolve independently as long as the service honors that contract.

**Real-World Connection**

Checkout calls an inventory API synchronously to confirm availability, then publishes an order event for asynchronous notification. During a sale, the team scales the inventory service independently while keeping its API contract stable.

**Memory Hook**

Define the contract for callers. Scale the service for demand.

**30-Second Exam Takeaway**

When decomposing a monolith, give each microservice a clear API contract and enough serving capacity to meet its performance targets. Choose synchronous or asynchronous communication according to what each interaction requires.

**Official References**

  * [**Google Cloud — Promote modular design**](https://docs.cloud.google.com/architecture/framework/performance-optimization/promote-modular-design)

  * [Google Cloud — Patterns for scalable and resilient apps ](https://docs.cloud.google.com/architecture/scalable-and-resilient-apps)

  * [Google Cloud — Synchronous and asynchronous service-to-service communication ](https://docs.cloud.google.com/run/docs/authenticating/service-to-service)

</details>

---

### Exam 2 · Q54

Your company is migrating an internal web application from its corporate intranet to Google Cloud. The application must remain available only to employees, including those traveling outside the corporate network. You want to minimize changes to the application.

Which design should you use?

- A. Deploy a Compute Engine reverse proxy that authenticates employees with their corporate accounts. Point the application’s DNS record to the proxy and have it forward requests and responses after sign-in.
- B. Deploy a Compute Engine sign-in proxy and point the application’s DNS record to it. After authentication, redirect the employee’s browser to the application backend’s public IP address.
- C. Enable Identity-Aware Proxy for the application behind an external Application Load Balancer. Grant the employee group access and have employees connect through the load balancer’s public HTTPS endpoint.
- D. Modify the application to validate employee credentials on every HTTPS request.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Enable Identity-Aware Proxy for the application behind an external Application Load Balancer. Grant the employee group access and have employees connect through the load balancer’s public HTTPS endpoint.

**Correct Answer**

**C. Enable Identity-Aware Proxy for the application behind an external Application Load Balancer. Grant the employee group access and have employees connect through the load balancer’s public HTTPS endpoint.**

**Exam Reasoning Explanation**

Employees need to reach the application while away from the corporate network. A public HTTPS endpoint provides that reachability. Identity-Aware Proxy (IAP) authenticates employees and checks their access before forwarding requests to the application, which minimizes changes to the application’s authentication logic.

**Key Exam Clues**

  * **“Only to employees”** calls for access based on the user’s identity and group membership.

  * **“Traveling outside the corporate network”** requires an endpoint employees can reach remotely.

  * **“Minimize changes to the application”** favors a managed authorization layer in front of the application.

**Why This Is Correct**

Enable IAP on the application’s backend service and grant the employee group the **IAP-Secured Web App User** role (`roles/iap.httpsResourceAccessor`) for that resource. Employees sign in through the public HTTPS endpoint. IAP forwards the request only after verifying the user’s access.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** A reverse proxy can enforce employee access, but the team must implement and operate the proxy, sign-in flow, and session handling. IAP provides those access controls as a managed service.

  * **Option B — Violates Requirement.** An HTTP redirect sends the browser directly to the backend’s public IP. Subsequent requests bypass the sign-in proxy, leaving the backend reachable without that proxy’s authorization check.

  * **Option D — Technically Possible but Not Best.** In-application credential validation can enforce access, but it requires adding and maintaining authentication code in the application.

**Exam Trap**

A public load balancer endpoint can serve an employee-only application. The critical control is ensuring that requests reach the backend through the IAP-protected path. Restrict direct access to the backend and validate IAP’s signed assertion.

**Foundation Concept**

A reverse proxy stays in the request path and can enforce access continuously. A redirect tells the browser to make a new request to a different destination.

**Real-World Connection**

A traveling employee opens the company’s HR portal over HTTPS. IAP prompts the employee to sign in with their corporate account and checks the employee group’s access before passing the request to the portal.

**Memory Hook**

Public endpoint, employee-only access through IAP.

**30-Second Exam Takeaway**

Use IAP when employees need remote HTTPS access to an internal application with minimal application changes. Grant access to the employee group on the protected resource and keep the backend reachable through the protected path.

**Official References**

  * [Google Cloud — Identity-Aware Proxy overview ](https://docs.cloud.google.com/iap/docs/concepts-overview)

  * [Google Cloud — Enable IAP for Compute Engine backends ](https://docs.cloud.google.com/iap/docs/enabling-compute-howto)

  * [Google Cloud — Manage access to IAP-secured resources ](https://docs.cloud.google.com/iap/docs/managing-access)

  * [Google Cloud — Secure your app with signed IAP headers ](https://docs.cloud.google.com/iap/docs/signed-headers-howto)

</details>

---

### Exam 2 · Q57

An HTTP Cloud Run function receives submissions through `POST` requests. Each request body contains a flat JSON object with numeric and text fields. As soon as the function successfully completes, many users must be able to include the new submission in concurrent, complex analytical queries.

How should you persist the submissions?

- A. Convert each JSON payload into a relational row and insert it into a regional Cloud SQL instance.
- B. Store each JSON payload directly as an entity in Firestore in Datastore mode.
- C. Map each JSON payload to the destination table schema and stream the resulting row into BigQuery.
- D. Save each JSON payload as a separate Cloud Storage object whose name includes the request identifier.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Map each JSON payload to the destination table schema and stream the resulting row into BigQuery.

**Correct Answer**

**C. Map each JSON payload to the destination table schema and stream the resulting row into BigQuery.**

**Exam Reasoning Explanation**

The design must satisfy both data freshness and query demand. Streaming each submission into BigQuery makes the row queryable as soon as the write is acknowledged. BigQuery provides the SQL analytics capabilities needed by many users querying in parallel.

**Key Exam Clues**

  * **“Flat JSON object with numeric and text fields”** makes it straightforward to map each submission to a typed table row.

  * **“As soon as the function successfully completes”** calls for a streaming write that the function confirms before returning success.

  * **“Concurrent, complex analytical queries”** points to a data warehouse designed for analytical workloads.

**Why This Is Correct**

Use the BigQuery Storage Write API to append each row. The default stream makes the row available for queries when BigQuery acknowledges the write and provides at-least-once delivery. Wait for a successful append before returning a successful HTTP response.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Cloud SQL supports SQL queries and can make committed rows available promptly. Its regional configuration provides a standby for failover. That configuration does not add query capacity for a large concurrent analytics workload.

  * **Option B — Different Use Case.** Firestore in Datastore mode supports indexed queries over application entities. Complex analytical queries across many submissions fit BigQuery’s data warehouse model.

  * **Option D — Technically Possible but Not Best.** Cloud Storage can retain each submission, and an external table can make compatible files queryable. That requires a separate query layer, and external tables can be slower than native BigQuery tables.

**Exam Trap**

Receiving the `POST` and completing the write are separate events. If the function returns success before BigQuery acknowledges the append, the client can receive confirmation before the row is queryable.

**Foundation Concept**

The ingestion method determines when a record becomes queryable. The storage platform determines which queries it can serve efficiently.

**Real-World Connection**

An event collection function maps each submission to a BigQuery row with an event type, timestamp, and numeric value. Once BigQuery acknowledges the append, analysts can include that event in their aggregations.

**Memory Hook**

Stream the row, confirm the write, then respond.

**30-Second Exam Takeaway**

When new submissions must be immediately queryable for concurrent analytics, stream them into a native BigQuery table. Return HTTP success after BigQuery acknowledges the write.

**Official References**

  * [**Google Cloud — Stream data using the BigQuery Storage Write API**](https://docs.cloud.google.com/bigquery/docs/write-api-streaming)

  * [Google Cloud — Choose between Firestore APIs ](https://docs.cloud.google.com/datastore/docs/firestore-or-datastore)

  * [Google Cloud — Cloud SQL high availability and regional instances ](https://docs.cloud.google.com/sql/docs/postgres/high-availability)

[Google Cloud — BigQuery external tables and query performance ](https://docs.cloud.google.com/bigquery/docs/external-tables)

</details>

---

### Exam 2 · Q58

A security audit finds that several applications on Google Kubernetes Engine (GKE) communicate in plaintext within the cluster. You need to encrypt service-to-service traffic quickly, minimize application code changes, and use a Google-supported solution.

What should you do?

- A. Apply Kubernetes NetworkPolicies to block traffic between application workloads.
- B. Define trusted IP ranges in each application and accept requests only from those ranges.
- C. Automate the issuance of Let’s Encrypt TLS certificates and configure each application to use its certificate.
- D. Enable managed Cloud Service Mesh, inject sidecar proxies into the application workloads, and enforce strict mutual TLS.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Enable managed Cloud Service Mesh, inject sidecar proxies into the application workloads, and enforce strict mutual TLS.

**Correct Answer**

**D. Enable managed Cloud Service Mesh, inject sidecar proxies into the application workloads, and enforce strict mutual TLS.**

**Exam Reasoning Explanation**

The applications still need to communicate, but their connections must be encrypted. Cloud Service Mesh moves that responsibility to the sidecar proxies. A strict mutual TLS (mTLS) policy makes participating workloads reject plaintext connections.

**Key Exam Clues**

  * **“Within the cluster”** identifies traffic between workloads as the scope.

  * **“Communicate in plaintext”** calls for encryption in transit.

  * **“Minimize application code changes”** favors handling TLS in the proxies.

  * **“Google-supported solution”** points to managed Cloud Service Mesh on GKE.

**Why This Is Correct**

Enable sidecar injection in the application namespaces and restart existing workloads so their Pods receive proxies. Once the workloads are onboarded, enforce `STRICT` mTLS through a `PeerAuthentication` policy. The proxies encrypt traffic between workloads and authenticate each peer using workload certificates.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** NetworkPolicies control which connections are allowed. Blocking traffic interrupts required service calls, and allowed connections can still carry plaintext.

  * **Option B — Different Use Case.** An IP allowlist restricts request sources. Traffic from an allowed source can still be sent in plaintext.

  * **Option C — Technically Possible but Not Best.** Automating certificate issuance helps with provisioning, but each application and its callers still need TLS configuration and certificate lifecycle management. The mesh handles transport security consistently across participating workloads.

**Exam Trap**

Automatic mTLS can encrypt calls between sidecar proxies while destination workloads still accept plaintext in `PERMISSIVE` mode. Use `STRICT` mode to reject plaintext connections.

**Foundation Concept**

Network policy controls which workloads can connect. mTLS encrypts the connection and authenticates both peers.

**Real-World Connection**

An orders service and an inventory service receive sidecars during a rolling restart. The team verifies that their calls succeed over mTLS, then applies a strict policy and confirms that plaintext requests are rejected.

**Memory Hook**

Inject the proxies. Enforce `STRICT` to reject plaintext.

**30-Second Exam Takeaway**

For Google-supported encryption between GKE workloads with minimal code changes, use managed Cloud Service Mesh. Onboard the workloads with sidecar injection, then enforce strict mTLS across the traffic scope you need to protect.

**Official References**

  * [Google Cloud — Provision a managed Cloud Service Mesh control plane on GKE ](https://docs.cloud.google.com/service-mesh/docs/onboarding/provision-control-plane)

  * [Google Cloud — Onboard Kubernetes workloads and inject sidecars ](https://docs.cloud.google.com/service-mesh/docs/onboarding/kubernetes-workloads)

  * [Google Cloud — Configure transport security and enforce strict mTLS ](https://docs.cloud.google.com/service-mesh/docs/security/configuring-mtls)

  * [Kubernetes — NetworkPolicies and their limitations ](https://kubernetes.io/docs/concepts/services-networking/network-policies/)

</details>

---

### Exam 3 · Q1

Your ecommerce application receives purchase, change, and cancellation requests. Request volume fluctuates, but the backend can process only one operation at a time. The website must stay responsive during traffic spikes, and the backend must apply requests in the order they were generated. The backend must control when it fetches more work.

Which approach should you use?

- A. Use a Pub/Sub pull subscription and a data store to track and enforce the request sequence.
- B. Use a Pub/Sub push subscription and a data store to track and enforce the request sequence.
- C. Send purchase requests and subsequent updates directly to the backend over WebSockets.
- D. Send purchase requests and subsequent updates directly to the backend through a REST API.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Use a Pub/Sub pull subscription and a data store to track and enforce the request sequence.

**Correct Answer**

**A. Use a Pub/Sub pull subscription and a data store to track and enforce the request sequence.**

**Exam Reasoning Explanation**

Pub/Sub buffers requests during traffic spikes so the website can confirm receipt without waiting for processing. A pull subscriber lets the backend fetch work at its own pace. The data store preserves the sequence needed to apply operations in the correct order.

**Key Exam Clues**

  * **“Request volume fluctuates”** calls for buffering between the website and the backend.

  * **“One operation at a time”** sets the backend’s processing limit.

  * **“In the order they were generated”** requires tracking the business sequence.

  * **“Control when it fetches more work”** points to a pull subscription.

**Why This Is Correct**

Use a single worker with a pull subscription configured for one outstanding message. Record the original sequence and processing progress in the data store. If a request arrives ahead of a missing predecessor, store it for later processing and apply it when its turn comes. Acknowledge each message after it has been applied or durably recorded for later processing.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Violates Requirement.** Pub/Sub can deliver push messages in order within an ordering key. With push delivery, Pub/Sub initiates the HTTP requests. The backend needs to initiate retrieval when it has capacity.

  * **Option C — Different Use Case.** WebSockets provide a persistent connection for real-time communication. Sending requests directly over those connections leaves the application responsible for durable buffering and sequencing across clients.

  * **Option D — Different Use Case.** A direct REST call sends each request to the backend as it arrives. The design would need a separate queue and sequencing mechanism to absorb bursts and apply requests in order.

**Exam Trap**

Pub/Sub ordering keys preserve the order in which Pub/Sub receives messages for the same key. If the business requires the order in which requests were generated, capture that sequence explicitly.

**Foundation Concept**

A queue absorbs differences between arrival rate and processing rate. Pull delivery controls how much work the consumer takes, and durable sequence tracking controls which operation it applies next.

**Real-World Connection**

A cancellation arrives before the corresponding purchase because the purchase submission was retried. The worker records the cancellation, applies the purchase when it arrives, and then applies the cancellation.

**Memory Hook**

Pull when ready. Apply by sequence.

**30-Second Exam Takeaway**

Use Pub/Sub pull when a capacity-limited backend must control when it receives work. Track business sequence durably when operations must be applied in their original order.

**Official References**

  * [Google Cloud — Choose a Pub/Sub subscription type ](https://docs.cloud.google.com/pubsub/docs/subscriber)

  * [Google Cloud — Handle transient spikes with Pub/Sub flow control ](https://docs.cloud.google.com/pubsub/docs/flow-control)

  * [Google Cloud — Pub/Sub message ordering ](https://docs.cloud.google.com/pubsub/docs/ordering)

  * [Google Cloud — Professional Cloud Developer Exam Guide, Objective 1.1 ](https://services.google.com/fh/files/misc/professional_cloud_developer_exam_guide_english.pdf)

</details>

---

### Exam 3 · Q4

Your company is choosing a database for customer purchase history. A purchase must appear in the customer’s query results immediately after the write succeeds. Customers need to sort their history by different purchase fields, and different purchase types can have different sets of fields.

Which storage option meets all three requirements?

- A. Store purchases in Firestore in Datastore mode and run global queries with read consistency set to `EVENTUAL`.
- B. Store purchases as documents in Firestore in Native mode and query them using indexed fields.
- C. Store purchases in a fixed set of relational columns in Cloud SQL and retrieve them with SQL `SELECT` queries.
- D. Store purchases as Cloud Storage objects and retrieve them by object name.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Store purchases as documents in Firestore in Native mode and query them using indexed fields.

**Correct Answer**

**B. Store purchases as documents in Firestore in Native mode and query them using indexed fields.**

**Exam Reasoning Explanation**

The application needs consistent query results and a flexible record structure. Firestore in Native mode provides strongly consistent reads, supports ordered queries, and allows documents in the same collection to contain different fields.

**Key Exam Clues**

  * **“Immediately after the write succeeds”** calls for strong read-after-write consistency.

  * **“Sort their history by different purchase fields”** calls for queries that can order records by field values.

  * **“Different sets of fields”** favors a flexible document model.

**Why This Is Correct**

Store each purchase as a document. Keep fields used for sorting, such as purchase time and total, present across the relevant documents. Purchase-specific fields can vary, and a strongly consistent query can include a newly committed purchase when it runs immediately afterward.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** A query explicitly configured with `EVENTUAL` consistency can omit a newly committed purchase for a short time.

  * **Option C — Violates Requirement.** SQL can retrieve committed rows and sort them. The fixed-column design in this option requires purchase-specific attributes to fit the predefined schema. Cloud SQL for PostgreSQL can support variable attributes through JSON columns, which this option does not use.

  * **Option D — Different Use Case.** Reading an object by name retrieves that object’s contents. Sorting a customer’s purchases by fields inside multiple objects requires a separate query layer.

**Exam Trap**

Current Firestore in Datastore mode uses **strong consistency by default** , including for global queries. With default settings, Datastore mode could also meet the requirements. The revised choice explicitly selects `EVENTUAL` to make the consistency distinction clear.

**Foundation Concept**

Record structure, query capabilities, and read consistency are separate design decisions. A flexible record model determines what you can store, while strong consistency determines when a committed record becomes visible to a query.

**Real-World Connection**

Physical purchases can include a shipping address, while digital purchases can include a license ID. Both documents include `customerId`, `purchasedAt`, and `total`, so the customer can sort the combined history by date or total.

**Memory Hook**

Flexible documents, indexed sorts, strongly consistent reads.

**30-Second Exam Takeaway**

Firestore in Native mode fits purchase records with varying fields that must be sortable and visible immediately after commit. When comparing it with Datastore mode, check the configured consistency level.

**Official References**

  * [**Google Cloud — Firestore in Native mode reads, writes, and indexing**](https://docs.cloud.google.com/firestore/native/docs/understand-reads-writes-scale)

  * [Google Cloud — Firestore in Datastore mode read consistency options ](https://docs.cloud.google.com/datastore/docs/reference/data/rest/v1/ReadOptions)

  * [Google Cloud — Cloud Storage objects ](https://docs.cloud.google.com/storage/docs/objects)

  * [PostgreSQL — JSON types and flexible document fields ](https://www.postgresql.org/docs/current/datatype-json.html)

</details>

---

### Exam 3 · Q5

You are building a browser-based JavaScript application that saves files to each user’s Google Drive. Before saving a file, the application must request the user’s permission to call the Google Drive API on their behalf.

Which credential should you create for the application?

- A. Create an OAuth 2.0 client ID for a web application.
- B. Create an IAM service account for the application.
- C. Create an API key for the Google Drive API.
- D. Create a SAML assertion for the application.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Create an OAuth 2.0 client ID for a web application.

**Correct Answer**

**A. Create an OAuth 2.0 client ID for a web application.**

**Exam Reasoning Explanation**

The application needs delegated access to each user’s Drive. A web OAuth client ID identifies the application to Google, allowing it to request consent and obtain an access token with the approved Drive scope.

**Key Exam Clues**

  * **“Browser-based JavaScript application”** identifies the OAuth client type as **Web application**.

  * **“Each user’s Google Drive”** identifies whose resources the application needs to access.

  * **“Request the user’s permission”** calls for an OAuth consent flow.

**Why This Is Correct**

Register a web OAuth client and configure its authorized JavaScript origins. Use Google Identity Services to request the `drive.file` scope, which allows the application to create new Drive files. After the user grants consent, use the returned access token to call the Drive API.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Different Use Case.** A service account represents the application itself. A Google Workspace administrator can set up domain-wide delegation, but that uses administrator authorization and serves a different access model from individual user consent.

  * **Option C — Incorrect.** An API key can support anonymous access to public data where the API permits it. Writing to a user’s private Drive requires an OAuth access token with an appropriate scope.

  * **Option D — Different Use Case.** A SAML assertion can establish a user’s identity during federated sign-in. The Drive API uses a scoped OAuth access token to authorize file creation on the user’s behalf.

**Exam Trap**

Signing in identifies the user. OAuth consent grants the application permission to perform specific actions on that user’s Drive.

**Foundation Concept**

The OAuth client ID identifies the application. The scope defines the requested access, and the access token carries the authorization used in the API call.

**Real-World Connection**

When a user selects **Save to Google Drive** in a report builder, the application asks for Drive access. After approval, it uses the access token to create the report file in that user’s Drive.

**Memory Hook**

Client ID identifies the app. Consent and scope authorize the action.

**30-Second Exam Takeaway**

When a browser application must act on a user’s Google Drive with their consent, create a web OAuth 2.0 client ID. Request the narrowest scope that supports the action, such as `drive.file` for creating files.

**Official References**

[Google for Developers — Create access credentials for Google Workspace APIs ](https://developers.google.com/workspace/guides/create-credentials)

[Google for Developers — Google Drive API JavaScript quickstart ](https://developers.google.com/workspace/drive/api/quickstart/js)

[Google for Developers — Choose Google Drive API scopes ](https://developers.google.com/workspace/drive/api/guides/api-specific-auth)

[Google Cloud — Authentication token types and SAML assertions ](https://docs.cloud.google.com/docs/authentication/token-types)

</details>

---

### Exam 3 · Q8

Your website runs on Google Kubernetes Engine (GKE) behind an external Application Load Balancer managed by GKE Ingress. You are deploying a European edition with its own Kubernetes Service and domain name. Both domains must use the **same load balancer and external IP address**. How should you configure routing?

- A. Add a rule to the existing Ingress that matches the European domain and routes requests to the European website’s Service.
- B. Create a second Ingress and set its `kubernetes.io/ingress.global-static-ip-name` annotation to the existing external IP address.
- C. Create a Service of type `LoadBalancer` for the European website and set its `spec.loadBalancerIP` to the existing external IP address.
- D. Create a second Ingress with a host rule that matches the European domain and routes requests to the European website’s Service.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Add a rule to the existing Ingress that matches the European domain and routes requests to the European website’s Service.

**Correct Answer**

**A. Add a rule to the existing Ingress that matches the European domain and routes requests to the European website’s Service.**

**Exam Reasoning Explanation**

The two domains share one frontend and need different backends. The existing Ingress can match each request’s hostname and send it to the corresponding Kubernetes Service.

**Key Exam Clues**

  * **“Managed by GKE Ingress”** identifies the Kubernetes resource that controls the load balancer’s routing rules.

  * **“Its own Kubernetes Service and domain name”** calls for a host rule that maps the new domain to the new backend.

  * **“Same load balancer and external IP address”** favors adding the rule to the existing Ingress.

**Why This Is Correct**

Keep the current host rule and add a second entry under `spec.rules`. Set its `host` to the European domain and its backend to the European website’s Service and port. GKE updates the existing load balancer’s URL map so both hostnames can use the same frontend IP.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Incorrect.** The annotation expects the **name of a reserved global static IP resource**. A second Ingress also asks GKE to provision a separate load balancer.

  * **Option C — Different Use Case.** An external `LoadBalancer` Service provisions a Layer 4 passthrough Network Load Balancer. It cannot route HTTP requests by hostname through the existing Application Load Balancer.

  * **Option D — Violates Requirement.** The new host rule would belong to a separate load balancer because it is defined on a second GKE Ingress.

**Exam Trap**

DNS gets both domains to the shared IP address. The Ingress host rules determine which backend receives each request.

**Foundation Concept**

Host-based routing uses the HTTP request hostname to select a backend. It lets one Application Load Balancer serve multiple websites through a single frontend IP.

**Real-World Connection**

Point the European domain’s DNS record to the existing external IP. For HTTPS, attach a certificate that covers the European domain to the same Ingress and verify that both hostnames reach their intended backends.

**Memory Hook**

One frontend IP, one Ingress, one host rule per domain.

**30-Second Exam Takeaway**

Add a host rule to the existing GKE Ingress when a new domain needs its own backend on the same load balancer. Point the new domain to the shared IP and configure its TLS certificate for HTTPS.

**Official References**

  * [Google Cloud — GKE Ingress, host rules, and URL maps. ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/ingress)

  * [Google Cloud — Configure DNS and static external IP addresses for GKE. ](https://docs.cloud.google.com/kubernetes-engine/docs/tutorials/configuring-domain-name-static-ip)

  * [Google Cloud — LoadBalancer Services and passthrough Network Load Balancers. ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/service-load-balancer)

  * [**Google Cloud — Configure certificates for multiple GKE Ingress domains.**](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/secure-traffic-management)

</details>

---

### Exam 3 · Q11

Several development teams manage their own Google Cloud projects from local workstations using the Google Cloud CLI. Each developer needs the permissions required for their team’s work and the identifier used to set the default project in the CLI. You want to simplify access administration as team membership changes. What should you do?

- A. Create a Google group for each team, add its developers, grant the group the required IAM roles on the team’s projects, and share the project numbers.
- B. Grant each developer the required IAM roles on the team’s projects and share the project numbers.
- C. Grant each developer the required IAM roles on the team’s projects and share the project IDs.
- D. Create a Google group for each team, add its developers, grant the group the required IAM roles on the team’s projects, and share the project IDs.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Create a Google group for each team, add its developers, grant the group the required IAM roles on the team’s projects, and share the project IDs.

**Correct Answer**

**D. Create a Google group for each team, add its developers, grant the group the required IAM roles on the team’s projects, and share the project IDs.**

**Exam Reasoning Explanation**

Grant roles to groups so team membership changes can be managed in one place. Share the project IDs so developers can set the default project in their local Google Cloud CLI configuration.

**Key Exam Clues**

  * **“Each team’s work”** points to granting only the roles that team needs on its projects.

  * **“As team membership changes”** favors group-based IAM bindings that can stay in place as people join or leave.

  * **“Set the default project in the CLI”** points to `gcloud config set project PROJECT_ID`.

**Why This Is Correct**

Google recommends granting IAM roles to groups where possible. Bind the team’s group to the required roles at the project level, then maintain access through group membership. Developers authenticate with their own accounts and use the project ID to select the default target.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** The group bindings simplify access management. The project number is a valid Google Cloud identifier, but the CLI documents the project ID for its default project setting.

  * **Option B — Technically Possible but Not Best.** Individual IAM bindings require policy updates as developers join or leave, and sharing project numbers omits the documented CLI identifier.

  * **Option C — Technically Possible but Not Best.** The project IDs fit the CLI workflow. Individual bindings create more IAM maintenance than team-level group bindings.

**Exam Trap**

A project ID and a project number identify the same project. Use the identifier documented for the operation. For `gcloud config set project`, that is the project ID.

**Foundation Concept**

IAM roles can be granted to a Google group as a principal. Group membership determines who receives the permissions, while the project-level binding determines where those permissions apply.

**Real-World Connection**

A developer moving between teams can be removed from the old group and added to the new one without editing each project’s IAM policy. Developers who work across multiple projects can use named `gcloud` configurations to switch between default project IDs.

**Memory Hook**

Group for access. Project ID for the CLI target.

**30-Second Exam Takeaway**

Grant each team’s Google group the required IAM roles on its projects. Give developers the project IDs to configure their local `gcloud` defaults.

**Official References**

  * [Google Cloud IAM — Guidance on granting roles to groups. ](https://docs.cloud.google.com/iam/docs/using-iam-securely)

  * [Google Cloud CLI — Set the default project. ](https://docs.cloud.google.com/sdk/gcloud/reference/config/set)

  * [Google Cloud Resource Manager — Project IDs and project numbers. ](https://docs.cloud.google.com/resource-manager/docs/creating-managing-projects)

  * [**Google Cloud CLI — Use named configurations.**](https://docs.cloud.google.com/sdk/gcloud/reference/topic/configurations)

</details>

---

### Exam 3 · Q12

An application uses loosely coupled services coordinated by an orchestrator running on Compute Engine. Two versions of a backend service must remain available during a rollout. When you launch a new VM, you want to select which version it calls without rebuilding the VM image or adding a startup script. How should you configure the new VMs?

- A. Set a guest operating system environment variable with the target endpoint and have the orchestrator read it at runtime.
- B. Store the target endpoint in a Compute Engine label and have the orchestrator retrieve the label through the Compute Engine API.
- C. Set the version-specific endpoint as custom instance metadata and have the orchestrator read it from the metadata server at runtime.
- D. Configure all orchestrators to use a fixed hostname and port, then replace the service behind that endpoint with the new version.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Set the version-specific endpoint as custom instance metadata and have the orchestrator read it from the metadata server at runtime.

**Correct Answer**

**C. Set the version-specific endpoint as custom instance metadata and have the orchestrator read it from the metadata server at runtime.**

**Exam Reasoning Explanation**

The version choice belongs to each VM’s launch configuration. Custom instance metadata lets VMs created from the same image receive different endpoint values and read them directly at runtime.

**Key Exam Clues**

  * **“Two versions of a backend service must remain available”** means callers must be able to select between versions during the rollout.

  * **“When you launch a new VM”** identifies when to supply the endpoint value.

  * **“Without rebuilding the VM image or adding a startup script”** favors configuration the orchestrator can retrieve directly.

**Why This Is Correct**

Set a custom instance metadata key such as `service-endpoint` when creating the VM or its instance template. When the orchestrator starts, it reads `instance/attributes/service-endpoint` from the metadata server with the `Metadata-Flavor: Google` request header and connects to the returned endpoint.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** The orchestrator can read an environment variable, but the VM’s process environment needs a mechanism to populate it at launch. Compute Engine does not automatically export custom metadata as environment variables.

  * **Option B — Different Use Case.** Labels help organize, filter, and track the cost of cloud resources. Retrieving them through the Compute Engine API adds a management API dependency to application startup.

  * **Option D — Violates Requirement.** Replacing the backend behind a shared endpoint changes the version for every caller using that endpoint. The rollout requires newly launched VMs to select a version independently.

**Exam Trap**

A resource label can describe which rollout group a VM belongs to. Custom metadata can give software running on that VM the endpoint it should use.

**Foundation Concept**

Custom instance metadata is configuration scoped to an individual VM. The same metadata key can carry different values on VMs that use the same boot image.

**Real-World Connection**

Launch a canary group from an instance template whose `service-endpoint` points to version 2. The stable group continues using version 1, and both groups use the same orchestrator image.

**Memory Hook**

Set the endpoint at launch. Read it from metadata at runtime.

**30-Second Exam Takeaway**

Use custom instance metadata to select a service version per Compute Engine VM. The orchestrator reads the endpoint from the metadata server, so version selection stays independent of the VM image.

**Official References**

  * [Google Cloud — Set custom VM instance metadata. ](https://docs.cloud.google.com/compute/docs/metadata/setting-custom-metadata)

  * [Google Cloud — Query VM metadata from the guest. ](https://docs.cloud.google.com/compute/docs/metadata/querying-metadata)

  * [Google Cloud — Organize Compute Engine resources with labels. ](https://docs.cloud.google.com/compute/docs/labeling-resources)

  * [Google Cloud CLI — Set metadata on an instance template. ](https://docs.cloud.google.com/sdk/gcloud/reference/compute/instance-templates/create)

</details>

---

### Exam 3 · Q13

You are building a stateless HTTP backend for a single-player mobile game. Player activity varies throughout the day and night, with quiet periods and sudden bursts of requests. You want the backend to add capacity during spikes and avoid paying for excess compute when traffic drops. Which platform should you use?

- A. Deploy the backend on Compute Engine using an unmanaged instance group.
- B. Deploy the backend as a Cloud Run service.
- C. Deploy the backend on Compute Engine using a managed instance group with autoscaling.
- D. Deploy the backend on Google Kubernetes Engine (GKE) with cluster autoscaling enabled.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Deploy the backend as a Cloud Run service.

**Correct Answer**

**B. Deploy the backend as a Cloud Run service.**

**Exam Reasoning Explanation**

A stateless HTTP backend can serve requests from interchangeable container instances. Cloud Run scales those instances with demand and can scale to zero during idle periods, making it a good fit for bursty traffic.

**Key Exam Clues**

  * **“Stateless HTTP backend”** fits Cloud Run’s request-serving model.

  * **“Sudden bursts of requests”** call for scaling in response to incoming demand.

  * **“Avoid paying for excess compute when traffic drops”** favors request-based billing and the ability to scale to zero.

**Why This Is Correct**

Cloud Run uses signals such as request concurrency and CPU utilization to adjust the number of container instances. With the minimum instance count set to zero, it can release all serving instances when idle. Request-based billing aligns compute charges with periods of activity.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** Compute Engine’s built-in autoscaler supports managed instance groups. An unmanaged group would require separate automation to adjust capacity.

  * **Option C — Technically Possible but Not Best.** A managed instance group can respond to load, but it scales whole VMs. Common scaling signals such as average CPU utilization also prevent the group from scaling to zero.

  * **Option D — Technically Possible but Not Best.** GKE cluster autoscaling adjusts node capacity when Pods need room to run. Workload replicas require a separate scaling configuration, such as a Horizontal Pod Autoscaler.

**Exam Trap**

Ask what each autoscaler adds. Cloud Run adds serving containers, a managed instance group adds VMs, and the GKE cluster autoscaler adds nodes for Pods.

**Foundation Concept**

Cloud Run’s concurrency setting controls how many requests a single instance can handle at once. When incoming demand exceeds available capacity, Cloud Run can start more instances.

**Real-World Connection**

The game’s save and progress APIs can run on Cloud Run. With zero minimum instances, the first request after an idle period may experience a cold start. A warm minimum is a cost and latency trade-off if the game has a strict response-time target.

**Memory Hook**

Bursty HTTP traffic and quiet idle periods point to Cloud Run.

**30-Second Exam Takeaway**

Choose Cloud Run for a stateless HTTP backend with unpredictable traffic. Request-based billing and scale-to-zero help control idle compute costs while on-demand scaling handles bursts.

**Official References**

  * [Google Cloud — Cloud Run instance autoscaling and scale-to-zero. ](https://docs.cloud.google.com/run/docs/about-instance-autoscaling)

  * [Google Cloud — Cloud Run billing settings for bursty workloads. ](https://docs.cloud.google.com/run/docs/configuring/billing-settings)

  * [Google Cloud — Compute Engine instance group autoscaling. ](https://docs.cloud.google.com/compute/docs/autoscaler)

  * [Google Cloud — GKE cluster autoscaling and Pod scheduling. ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/cluster-autoscaler)

</details>

---

### Exam 3 · Q14

You are deploying microservices to a Google Kubernetes Engine (GKE) Standard cluster. Each service needs access to a different set of Google Cloud APIs. Your team has already granted the required permissions to dedicated IAM service accounts. You must reuse those accounts and authenticate the workloads without distributing service account keys.

What should you do? **(Choose two.)**

- A. Grant each workload’s Kubernetes ServiceAccount `roles/iam.workloadIdentityUser` on its corresponding IAM service account. Annotate the Kubernetes ServiceAccount with the IAM service account’s email.
- B. Have each workload retrieve its IAM service account key from Secret Manager and use the key to authenticate to Google Cloud APIs.
- C. Create keys for the IAM service accounts and store them centrally in Secret Manager for the workloads.
- D. Enable Workload Identity Federation for GKE on the Standard cluster and configure the node pools that run these workloads to use the GKE metadata server.
- E. Grant the required API permissions to the service account attached to the GKE nodes and have the workloads use that identity.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Grant each workload’s Kubernetes ServiceAccount `roles/iam.workloadIdentityUser` on its corresponding IAM service account. Annotate the Kubernetes ServiceAccount with the IAM service account’s email. **|** D. Enable Workload Identity Federation for GKE on the Standard cluster and configure the node pools that run these workloads to use the GKE metadata server.

**Correct Answer**

**A. Grant each workload’s Kubernetes ServiceAccount**`**roles/iam.workloadIdentityUser**`**on its corresponding IAM service account. Annotate the Kubernetes ServiceAccount with the IAM service account’s email.**

**D. Enable Workload Identity Federation for GKE on the Standard cluster and configure the node pools that run these workloads to use the GKE metadata server.**

**Exam Reasoning Explanation**

Workload Identity Federation for GKE gives workloads short-lived credentials. Because this scenario requires reusing existing IAM service accounts, link each workload’s Kubernetes ServiceAccount to its corresponding IAM service account through impersonation.

**Key Exam Clues**

  * **“GKE Standard cluster”** means enabling federation at the cluster level and using federation-enabled node pools.

  * **“Different set of Google Cloud APIs”** calls for separate workload identities with distinct permissions.

  * **“Reuse those accounts”** points to impersonating the existing IAM service accounts.

  * **“Without distributing service account keys”** points to short-lived credentials.

**Why This Is Correct**

  * **Option A** authorizes the Kubernetes ServiceAccount to impersonate the IAM service account. The IAM binding and the `iam.gke.io/gcp-service-account` annotation are both required for this linking method. Run the Pod using the linked Kubernetes ServiceAccount.

  * **Option D** enables federation and makes the GKE metadata server available to the Pods on the configured node pools. Google Cloud client libraries using Application Default Credentials can obtain credentials through that server.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Violates Requirement.** Retrieving a key still delivers a long-lived credential to the workload. The workload also needs an identity to access Secret Manager in the first place.

  * **Option C — Violates Requirement.** Central storage retains the service account keys and leaves the workloads dependent on key distribution and rotation.

  * **Option E — Different Use Case.** The node service account represents the node. Using it for application access couples workload permissions to the nodes on which Pods run.

**Exam Trap**

The exact impersonation role is `roles/iam.workloadIdentityUser`. Grant it on the IAM service account to the Kubernetes ServiceAccount. The IAM service account’s permissions on target resources determine which API operations the workload can perform.

**Foundation Concept**

The Kubernetes ServiceAccount identifies the workload inside the cluster. With the impersonation binding and annotation in place, the workload can obtain short-lived credentials for the linked IAM service account.

**Real-World Connection**

A catalog service and an order-processing service can run on the same node pool while using separate Kubernetes ServiceAccounts. Each workload impersonates only the IAM service account that holds its required permissions.

**Memory Hook**

Enable federation, link the accounts, and run each Pod as its own identity.

**30-Second Exam Takeaway**

On GKE Standard, enable Workload Identity Federation and use node pools configured for the GKE metadata server. To reuse an IAM service account, grant `roles/iam.workloadIdentityUser`, add the Kubernetes ServiceAccount annotation, and run the Pod with that account.

**Official References**

  * [Google Cloud — Configure federation and link Kubernetes and IAM service accounts. ](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/workload-identity)

  * [Google Cloud — How Workload Identity Federation for GKE issues short-lived credentials. ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/workload-identity)

  * [Google Cloud IAM — Workload Identity User role. ](https://docs.cloud.google.com/iam/docs/service-account-permissions)

  * [Google Cloud IAM — Best practices for managing service account keys. ](https://docs.cloud.google.com/iam/docs/best-practices-for-managing-service-account-keys)

</details>

---

### Exam 3 · Q16

A new container image has passed pre-production tests and is ready for release to Google Kubernetes Engine (GKE). Your test environment could not reproduce production load. You need to expose the new version to real traffic in stages and increase its traffic share automatically only while performance stays within acceptable limits. What should you do?

- A. Apply a Kubernetes `RollingUpdate` with `kubectl`. Monitor performance in Cloud Monitoring and have an operator run `kubectl rollout undo` if problems appear.
- B. Use a continuous delivery pipeline for a blue/green deployment. Check the green environment’s metrics in Cloud Monitoring, then switch all production traffic to it in one step.
- C. Use weighted traffic splitting in Cloud Load Balancing. Have operators review Cloud Monitoring dashboards and increase the new version’s traffic share in stages.
- D. Use a continuous delivery pipeline for a canary deployment. Route a small share of production traffic to the new version and automatically advance through larger traffic shares when Cloud Monitoring checks pass.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Use a continuous delivery pipeline for a canary deployment. Route a small share of production traffic to the new version and automatically advance through larger traffic shares when Cloud Monitoring checks pass.

**Correct Answer**

**D. Use a continuous delivery pipeline for a canary deployment. Route a small share of production traffic to the new version and automatically advance through larger traffic shares when Cloud Monitoring checks pass.**

**Exam Reasoning Explanation**

Production traffic supplies the load that pre-production testing could not reproduce. A canary deployment exposes the new version to a limited share of that traffic. Automated performance checks decide whether the rollout moves to the next phase.

**Key Exam Clues**

  * **“Could not reproduce production load”** calls for testing the candidate with real production requests.

  * **“Expose the new version to real traffic in stages”** points to a canary rollout.

  * **“Automatically only while performance stays within acceptable limits”** requires a pipeline that uses metrics to gate each phase.

**Why This Is Correct**

Configure a Cloud Deploy canary for GKE with progressively larger traffic shares. Run an analysis job during each canary phase using Cloud Monitoring alerting policies for metrics such as latency and error rate. An `advanceRolloutRule` can advance the rollout after a successful phase. If an analysis check fails, the rollout fails and automatic advancement stops.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** A rolling update gradually replaces Pods. The workflow described relies on an operator to detect problems and roll back, and it has no metric-based gate between traffic stages.

  * **Option B — Different Use Case.** A blue/green deployment gives you a parallel environment to validate. Switching all traffic in one step skips the gradual production exposure required here.

  * **Option C — Technically Possible but Not Best.** Weighted load balancing can shift traffic in stages. As described, operators decide when to change the weights, so progression is manual.

**Exam Trap**

A rolling update controls how Pods are replaced. A metric-gated canary controls how much production traffic reaches the candidate and when that share can increase.

**Foundation Concept**

A canary rollout keeps stable and candidate versions available at the same time. Each phase gives the candidate a defined share of traffic and an observation window before the next increase.

**Real-World Connection**

Start with 5% of production traffic, then increase to 25% and 50% before moving to 100%. Evaluate latency and error rate for the candidate specifically. At low traffic shares, aggregate service metrics can hide a regression in the new version.

**Memory Hook**

Start small. Measure the canary. Advance on a pass.

**30-Second Exam Takeaway**

Use an automated canary when pre-production load tests are incomplete and the new version needs validation under real traffic. Let performance checks gate each increase in traffic.

**Official References**

  * [Google Cloud — Canary deployment phases and automatic advancement. ](https://docs.cloud.google.com/deploy/docs/deployment-strategies/canary)

  * [Google Cloud — Cloud Deploy analysis jobs and monitoring-based rollout decisions. ](https://docs.cloud.google.com/deploy/docs/analysis)

  * [Google Cloud — GKE continuous delivery and deployment strategies. ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/best-practices-continuous-integration-delivery-kubernetes)

  * [Google Cloud — Weighted traffic splitting with Cloud Load Balancing. ](https://docs.cloud.google.com/load-balancing/docs/https/traffic-management-global)

</details>

---

### Exam 3 · Q17

Your website runs on Cloud Run with request-based billing. During traffic spikes, requests wait while new instances start. Each instance queries a database during startup to load non-sensitive configuration and a small set of reference data. Both are fixed for the lifetime of a release. What should you do to reduce the delay?

- A. Include the configuration and reference data in the container image at build time so each instance can read them locally.
- B. Terminate the container process when a request times out or encounters an error so Cloud Run starts a replacement instance.
- C. Query the database for the configuration and reference data as each instance starts, then cache the results for later requests.
- D. Return the HTTP response first and perform as much of the remaining processing as possible in the same instance afterward.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Include the configuration and reference data in the container image at build time so each instance can read them locally.

**Correct Answer**

**A. Include the configuration and reference data in the container image at build time so each instance can read them locally.**

**Exam Reasoning Explanation**

The slowdown occurs before a new instance begins serving requests. Moving release-fixed data into the image removes a database dependency from initialization and shortens that wait.

**Key Exam Clues**

  * **“Requests wait while new instances start”** identifies startup latency as the bottleneck.

  * **“Queries a database during startup”** identifies the network call that delays initialization.

  * **“Fixed for the lifetime of a release”** means the files can be versioned with the application.

**Why This Is Correct**

Package the files into the image and load them locally. Each new instance skips database connection setup and queries during initialization. This also avoids a burst of identical database reads when several instances start together.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Incorrect.** Terminating an instance on a routine request error removes serving capacity. Other requests may wait for a replacement to start.

  * **Option C — Technically Possible but Not Best.** The cache helps later requests, but filling it from the database still delays every new instance.

  * **Option D — Different Use Case.** Deferring work can shorten the request handler. It leaves the startup database dependency in place, and request-based billing can limit CPU access after the response.

**Exam Trap**

Caching at startup helps once the instance is warm. Check how the cache gets populated. A remote lookup still delays the first requests.

**Foundation Concept**

Cloud Run can start new instances whenever incoming demand exceeds available capacity. Requests assigned to those instances can incur a cold-start delay even when other instances are already running.

**Real-World Connection**

Bundle files such as a localization catalog or a versioned lookup dataset with the release. Compare startup latency and pending-request latency under similar traffic before and after the change.

**Memory Hook**

Fixed at release time? Package it at build time.

**30-Second Exam Takeaway**

When traffic spikes expose slow Cloud Run startup, remove avoidable network calls from initialization. Bundle non-sensitive, release-fixed data in the image and load it locally.

**Official References**

  * [Google Cloud — Optimize Cloud Run startup and handle errors and background work. ](https://docs.cloud.google.com/run/docs/tips/general)

  * [Google Cloud — Cloud Run on-demand scaling and cold starts. ](https://docs.cloud.google.com/run/docs/about-instance-autoscaling)

  * [**Google Cloud — Diagnose pending-request latency.**](https://docs.cloud.google.com/run/docs/troubleshooting)

</details>

---

### Exam 3 · Q19

When an employee submits a timesheet, your payroll application must notify the employee and manager by email, send the timesheet to a payroll vendor’s API, and forward it to a data warehouse for headcount planning. The steps can run in any order, and each team owns its step’s error handling. You want teams to add future steps without changing the submission component. What should you do?

- A. Publish one event per submission to a shared Pub/Sub topic. Create a separate subscription to that topic for each downstream step.
- B. Deploy a Cloud Run function for each step. Have the submission component invoke each function, which calls its downstream system.
- C. Create a separate Pub/Sub topic and subscription for each step. Have the submission component publish the timesheet to every step’s topic.
- D. Deploy a coordinator on Google Kubernetes Engine (GKE). Have it call each downstream system and wait for success before starting the next step.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Publish one event per submission to a shared Pub/Sub topic. Create a separate subscription to that topic for each downstream step.

**Correct Answer**

**A. Publish one event per submission to a shared Pub/Sub topic. Create a separate subscription to that topic for each downstream step.**

**Exam Reasoning Explanation**

A timesheet submission is one business event that several consumers need to process in different ways. A shared topic with separate subscriptions gives each consumer its own delivery and retry state. A new team can add a subscription without changing the publisher.

**Key Exam Clues**

  * **“The steps can run in any order”** allows the consumers to process the event independently.

  * **“Each team owns its step’s error handling”** points to separate subscriptions with independent acknowledgement and retry behavior.

  * **“Without changing the submission component”** favors publishing a single event to a shared topic.

**Why This Is Correct**

Pub/Sub delivers the same published event to each subscription. The notification handler can acknowledge the event after sending the email even if the payroll handler needs to retry a vendor call. A future consumer can subscribe to the same topic and start receiving new submission events.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Technically Possible but Not Best.** Cloud Run functions can implement the downstream handlers. Direct invocation makes the submission component maintain the list of functions, so each new step requires a change there.

  * **Option C — Technically Possible but Not Best.** Separate topics allow independent processing, but the publisher must send a message to every destination. Adding a step requires updating the publisher’s destination list.

  * **Option D — Violates Requirement.** Waiting for each step to succeed makes later steps depend on earlier ones. A payroll API failure could delay email notifications or warehouse ingestion.

**Exam Trap**

If all three handlers share one subscription, they compete for messages. Give each handler its own subscription so each receives the submission event.

**Foundation Concept**

Pub/Sub fan-out uses one topic and multiple subscriptions to deliver the same event to multiple consumers. Acknowledgements and retries apply independently to each subscription.

**Real-World Connection**

A vendor outage can trigger retries on the payroll subscription while email and warehouse processing continue. Because Pub/Sub delivers messages at least once by default, use a unique submission ID to prevent a retry from posting the same timesheet twice.

**Memory Hook**

One event, one topic, one subscription per independent action.

**30-Second Exam Takeaway**

Use Pub/Sub fan-out when multiple teams need to react independently to the same event. Publish once and give each handler its own subscription so it can acknowledge or retry separately.

**Official References**

  * [Google Cloud — Pub/Sub fan-out and shared-subscription load balancing. ](https://docs.cloud.google.com/pubsub/docs/pubsub-basics)

  * [Google Cloud — Subscription retry behavior. ](https://docs.cloud.google.com/pubsub/docs/subscription-retry-policy)

  * [Google Cloud — At-least-once delivery and idempotent subscribers. ](https://docs.cloud.google.com/pubsub/docs/subscription-overview)

  * [Google Cloud — Trigger Cloud Run functions from Pub/Sub events. ](https://docs.cloud.google.com/run/docs/triggering/pubsub-triggers)

</details>

---

### Exam 3 · Q20

You are designing an application with stateless HTTP microservices that must run both in Google Cloud and in your on-premises VMware environment. The services must add replicas as request volume rises. You want to use Google-managed capabilities where available and minimize the autoscaling infrastructure your team maintains. What should you do?

- A. Create GKE clusters in both environments as part of a GKE Enterprise fleet. Deploy the microservices with Knative serving in each cluster.
- B. Create GKE clusters in both environments as part of a GKE Enterprise fleet. Use Cloud Build to release the microservices as standard Kubernetes Deployments.
- C. Use GKE in Google Cloud and operate an open-source Kubernetes cluster on-premises. Distribute traffic between the environments with an external load balancer.
- D. Create GKE clusters in both environments as part of a GKE Enterprise fleet. Install and operate open-source Istio as a multicluster service mesh.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Create GKE clusters in both environments as part of a GKE Enterprise fleet. Deploy the microservices with Knative serving in each cluster.

**Correct Answer**

**A. Create GKE clusters in both environments as part of a GKE Enterprise fleet. Deploy the microservices with Knative serving in each cluster.**

**Exam Reasoning Explanation**

The application needs request-driven scaling in both environments. Knative serving provides that capability on supported GKE clusters in Google Cloud and on-premises, so the team can use the same deployment model across both locations.

**Key Exam Clues**

  * **“Both in Google Cloud and in your on-premises VMware environment”** calls for a platform that spans both locations.

  * **“Add replicas as request volume rises”** identifies workload autoscaling as the requirement.

  * **“Minimize the autoscaling infrastructure your team maintains”** favors a serving platform with built-in request-driven scaling.

**Why This Is Correct**

Run the cloud workloads on GKE and the on-premises workloads on Google Distributed Cloud software only for VMware. Enable Knative serving through the GKE Enterprise fleet. Its autoscaler adjusts the Pod replica count for each revision based on observed request concurrency, within the capacity of the underlying cluster.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Technically Possible but Not Best.** Cloud Build can automate releases. Standard Deployments still need a separately configured autoscaler to change replica counts as demand rises.

  * **Option C — Technically Possible but Not Best.** A load balancer can distribute requests across environments. The team would still operate the on-premises Kubernetes cluster and configure workload autoscaling.

  * **Option D — Different Use Case.** Istio provides service-to-service routing, security, and telemetry. Installing a mesh alone leaves request-driven replica scaling unconfigured.

**Exam Trap**

Older material calls the in-cluster offering **Cloud Run for Anthos**. Current Google Cloud documentation describes **Knative serving** as a GKE Enterprise fleet component. Use that component for the hybrid deployment in this question.

**Foundation Concept**

Request-driven autoscaling changes the number of application replicas. The cluster still needs enough capacity to schedule those replicas.

**Real-World Connection**

Deploy the same service image to both clusters. Size on-premises capacity for the expected peak so additional replicas have somewhere to run when demand increases.

**Memory Hook**

The fleet spans environments. Knative serving scales replicas with requests.

**30-Second Exam Takeaway**

For stateless HTTP microservices that must run in Google Cloud and on-premises, use Knative serving on supported GKE Enterprise fleet clusters. It provides a consistent deployment model and built-in request-driven autoscaling.

**Official References**

  * [Google Cloud — Knative serving fleet installation and platform support. ](https://docs.cloud.google.com/kubernetes-engine/enterprise/knative-serving/docs/install)

  * [Google Cloud — Knative serving architecture and request-driven autoscaling. ](https://docs.cloud.google.com/kubernetes-engine/enterprise/knative-serving/docs/architecture-overview)

  * [Google Cloud — Install Knative serving on VMware. ](https://docs.cloud.google.com/kubernetes-engine/enterprise/knative-serving/docs/install/outside-gcp/vmware)

  * [Google Cloud — Deploy to GKE with Cloud Build. ](https://docs.cloud.google.com/build/docs/deploying-builds/deploy-gke)

</details>

---

### Exam 3 · Q21

Your CI/CD pipeline publishes container images to Artifact Registry and deploys them to Google Kubernetes Engine (GKE). You need to block images with known critical vulnerabilities at deployment time. The pipeline must make the decision automatically, without a manual review for each release. What should you do?

- A. Enable automatic image scanning. Review each image’s vulnerability findings in Artifact Registry, create an attestation after manual approval, and require that attestation with Binary Authorization.
- B. Enable automatic image scanning. Have the pipeline query vulnerability findings through the Container Analysis API, attest only to images that pass, and require that attestation with Binary Authorization.
- C. Use Web Security Scanner to crawl the application. Review application logs, attest to images that appear to pass, and require that attestation with Binary Authorization.
- D. Use Web Security Scanner to crawl the application. Review findings on the scan details page, attest to images that appear to pass, and require that attestation with Binary Authorization.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Enable automatic image scanning. Have the pipeline query vulnerability findings through the Container Analysis API, attest only to images that pass, and require that attestation with Binary Authorization.

**Correct Answer**

**B. Enable automatic image scanning. Have the pipeline query vulnerability findings through the Container Analysis API, attest only to images that pass, and require that attestation with Binary Authorization.**

**Exam Reasoning Explanation**

The pipeline needs findings for the exact image GKE will deploy. Artifact Analysis scans that image, the pipeline evaluates the findings, and Binary Authorization enforces the result when GKE admits the workload.

**Key Exam Clues**

  * **“Container images to Artifact Registry”** identifies the artifact to scan before deployment.

  * **“Known critical vulnerabilities”** provides the severity threshold for the pipeline’s decision.

  * **“Block images … at deployment time”** points to an enforced Binary Authorization policy.

  * **“Without a manual review for each release”** calls for programmatic evaluation and attestation.

**Why This Is Correct**

Enable the Container Scanning API to scan images pushed to Artifact Registry. For each image digest, use the Container Analysis API to confirm that the scan completed successfully and check its vulnerability findings. Create a signed attestation only if the scan found no critical vulnerabilities. Configure GKE to require that attestation in Binary Authorization’s blocking mode.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** It uses image scanning and an enforceable attestation, but every release depends on manual review and approval.

  * **Option C — Different Use Case.** Web Security Scanner crawls a running web application. Application logs from that workflow do not establish which vulnerable packages are present in the image.

  * **Option D — Different Use Case.** The scan details page reports findings about the running web application. Those findings do not establish whether the container image passes the package vulnerability policy.

**Exam Trap**

The Container Scanning API enables scanning. The Container Analysis API exposes scan status and findings. Wait for a successful scan before treating an empty findings list as a pass.

**Foundation Concept**

A Binary Authorization attestation is signed for a specific image digest. The policy verifies that a trusted attestor approved the exact image presented for deployment.

**Real-World Connection**

In Cloud Build, place the attestation step after the vulnerability check. If a scan is pending, fails, or reports a critical finding, the pipeline withholds the attestation and the GKE admission policy blocks the image.

**Memory Hook**

Scan the image. Attest the digest. Enforce at admission.

**30-Second Exam Takeaway**

Use Artifact Analysis for container vulnerability scanning and query its findings from CI/CD. Sign an attestation only after the image passes the severity policy, then require it with Binary Authorization on GKE.

**Official References**

  * [**Google Cloud — Enable automatic scanning and query scan findings.**](https://docs.cloud.google.com/artifact-analysis/docs/scan-os-automatically)

  * [Google Cloud — Create Binary Authorization attestations in Cloud Build. ](https://docs.cloud.google.com/binary-authorization/docs/cloud-build)

  * [Google Cloud — Binary Authorization policy and blocking enforcement. ](https://docs.cloud.google.com/binary-authorization/docs/policy-yaml-reference)

  * [Google Cloud — Web Security Scanner scope and behavior. ](https://docs.cloud.google.com/security-command-center/docs/concepts-web-security-scanner-overview)

</details>

---

### Exam 3 · Q22

A zone failure made your Google Kubernetes Engine (GKE) cluster’s Kubernetes API unavailable. You need a production configuration that keeps the Kubernetes API reachable and minimizes disruption to users if any one zone fails again. What should you deploy?

- A. A zonal GKE cluster with worker nodes distributed across multiple zones.
- B. An on-premises Kubernetes cluster using Google Distributed Cloud.
- C. A regional GKE cluster with worker nodes distributed across multiple zones.
- D. A zonal GKE cluster with all worker nodes in the control plane’s zone.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. A regional GKE cluster with worker nodes distributed across multiple zones.

**Correct Answer**

**C. A regional GKE cluster with worker nodes distributed across multiple zones.**

**Exam Reasoning Explanation**

The outage affected the Kubernetes API, which is served by the cluster’s control plane. A regional cluster replicates the control plane across zones. Distributing worker nodes and application replicas across zones also helps preserve user-facing service.

**Key Exam Clues**

  * **“Kubernetes API unavailable”** identifies control-plane availability as a requirement.

  * **“If any one zone fails”** calls for resources in independent zones.

  * **“Minimizes disruption to users”** means healthy application replicas must have capacity to serve traffic in the remaining zones.

**Why This Is Correct**

A regional GKE cluster runs control-plane replicas in multiple zones within one region. If one zone fails, the remaining replicas keep the Kubernetes API available. With worker nodes spread across zones, application replicas in healthy zones can continue serving traffic.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** Worker nodes in healthy zones can keep running workloads, but the zonal control plane is still tied to one zone. Losing that zone can make the Kubernetes API unavailable.

  * **Option B — Different Use Case.** Google Distributed Cloud runs Kubernetes on premises. It does not add zone redundancy to the Google Cloud cluster’s control plane.

  * **Option D — Violates Requirement.** The same zone failure can take out both the control plane and all worker nodes.

**Exam Trap**

“Multi-zonal” describes where the worker nodes run. A zonal GKE cluster can have nodes in multiple zones and still have a single-zone control plane.

**Foundation Concept**

Control-plane placement determines whether the Kubernetes API stays reachable during a zone failure. Worker-node and Pod placement determine whether application replicas can keep serving users.

**Real-World Connection**

For a three-replica service, use a Pod topology spread constraint to place replicas across three zones. If one zone fails, the other two replicas can continue serving, provided they have enough capacity for the remaining traffic.

**Memory Hook**

Regional control plane for the API. Multi-zone replicas for users.

**30-Second Exam Takeaway**

Choose regional GKE when the Kubernetes API must survive a zone failure. Spread worker nodes and application replicas across zones to protect the user-facing service too.

**Official References**

  * [Google Cloud — Regional GKE clusters and single-zone failure resilience. ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/regional-clusters)

  * [Google Cloud — Regional and zonal control planes and multi-zonal node placement. ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/configuration-overview)

  * [**Kubernetes — Pod topology spread constraints.**](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/)

  * [Google Cloud — Run Kubernetes on premises with Google Distributed Cloud. ](https://docs.cloud.google.com/kubernetes-engine/distributed-cloud/vmware/docs/overview)

</details>

---

### Exam 3 · Q31

You are migrating an on-premises Knative Serving application to Google Cloud. You want to reuse its container image and keep your revision-based release strategy, including gradually shifting traffic to a new version. You also want a fully managed runtime without operating a Kubernetes serving layer. Which service should you use?

- A. App Engine flexible environment
- B. Google Kubernetes Engine (GKE)
- C. Cloud Run
- D. Compute Engine

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Cloud Run

**Correct Answer**

**C. Cloud Run**

**Exam Reasoning Explanation**

Cloud Run preserves the parts of the Knative workflow that matter here. You can deploy the existing container as a service, release an immutable revision, and control how much traffic each revision receives. Google manages the serving infrastructure.

**Key Exam Clues**

  * **“Knative Serving application”** points to a runtime with a compatible service model.

  * **“Revision-based release strategy”** requires distinct releases and traffic control between them.

  * **“Fully managed runtime”** favors a service that provides those capabilities without an in-cluster serving installation.

**Why This Is Correct**

Cloud Run supports deploying an existing container image as a service. New deployments create immutable revisions, and you can assign traffic percentages to them for gradual rollouts or direct traffic back to a previous revision. This preserves the release strategy while moving execution to a fully managed runtime.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** App Engine flexible environment supports custom containers and traffic splitting between App Engine versions. Moving there would require adopting App Engine’s deployment configuration and version model.

  * **Option B — Technically Possible but Not Best.** GKE can run Knative serving, but the team would still configure the serving layer and its dependencies inside a cluster.

  * **Option D — Different Use Case.** Compute Engine can run the container on a VM. The team would need to provide the revision management and traffic-shifting workflow.

**Exam Trap**

Preserving the release strategy still allows for migration-specific configuration changes. Check exported Knative manifests for cluster-specific fields and dependencies before deploying to Cloud Run.

**Foundation Concept**

A Knative Service and a Cloud Run service both provide a stable entry point with separately addressable revisions. Traffic allocation can change independently of the container image.

**Real-World Connection**

Deploy the existing image to Cloud Run, then test the release workflow by sending a small percentage of traffic to a new revision. If problems appear, route traffic back to the previous revision.

**Memory Hook**

Keep the container and revision workflow. Move serving to Cloud Run.

**30-Second Exam Takeaway**

Choose Cloud Run when moving a compatible Knative Serving workload to a fully managed Google Cloud runtime. You can keep gradual rollouts and rollback by controlling traffic across revisions.

**Official References**

  * [Google Cloud — Migrate Knative serving workloads to Cloud Run. ](https://docs.cloud.google.com/kubernetes-engine/enterprise/knative-serving/docs/migrate/cloud-run)

  * [**Google Cloud — Cloud Run traffic splitting, gradual rollouts, and rollback.**](https://docs.cloud.google.com/run/docs/rollouts-rollbacks-traffic-migration)

  * [Google Cloud — Install Knative serving in a GKE Enterprise fleet. ](https://docs.cloud.google.com/kubernetes-engine/enterprise/knative-serving/docs/install)

[Google Cloud — App Engine flexible environment deployment configuration. ](https://docs.cloud.google.com/appengine/docs/flexible/reference/app-yaml)

</details>

---

### Exam 3 · Q33

Your data center migration is nearly complete when you discover a web API on a server scheduled for decommissioning. The modernized API must run on Python 3, scale automatically during month-end traffic spikes, and let developers release new versions frequently. It can use a supported Python runtime without operating system customization. You want to minimize migration effort, idle compute cost, and ongoing operations. What should you do?

- A. Deploy the modernized API to a single `n1-standard-1` Compute Engine VM.
- B. Rework the API to run in a Docker container and deploy it to Google Kubernetes Engine (GKE).
- C. Deploy the modernized API to the App Engine standard environment.
- D. Deploy the modernized API to the App Engine flexible environment.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Deploy the modernized API to the App Engine standard environment.

**Correct Answer**

**C. Deploy the modernized API to the App Engine standard environment.**

**Exam Reasoning Explanation**

App Engine standard meets all three requirements with a managed Python 3 runtime, request-driven autoscaling, and direct deployment from source. It can also scale to zero when idle, which helps control costs between peaks.

**Key Exam Clues**

  * **“Month-end traffic spikes”** calls for automatic scaling as request volume rises.

  * **“Without operating system customization”** makes the managed Python runtime a good fit.

  * **“Release new versions frequently”** favors a source-based deployment workflow with version management.

**Why This Is Correct**

Select a supported Python 3 runtime in `app.yaml` and deploy with `gcloud app deploy`. App Engine manages the runtime and adjusts instance capacity under automatic scaling. With no minimum instance count configured, the service can scale to zero when idle.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** A single Compute Engine VM has fixed capacity. Automatic VM scaling would require a managed instance group and an autoscaling policy.

  * **Option B — Technically Possible but Not Best.** GKE can autoscale the workload, but this approach adds container packaging, Kubernetes configuration, and scaling setup during a time-constrained migration.

  * **Option D — Technically Possible but Not Best.** App Engine flexible supports autoscaling and is useful when the application needs a custom runtime or OS-level dependencies. It keeps at least one instance running, adding idle cost for a capability this API does not need.

**Exam Trap**

Both App Engine environments support autoscaling. The deciding clues are compatibility with the standard runtime and the ability to scale to zero between traffic peaks.

**Foundation Concept**

App Engine versions let developers deploy code independently of traffic promotion. Automatic scaling adjusts the serving capacity for the version receiving traffic.

**Real-World Connection**

Deploy a new version with `gcloud app deploy --no-promote`, validate the API, then route traffic to it. Use month-end load tests to check that the configured scaling limits can accommodate the peak.

**Memory Hook**

Supported Python, bursty traffic, frequent releases → App Engine standard.

**30-Second Exam Takeaway**

Choose App Engine standard for a Python 3 API that fits the managed runtime and needs quick releases with automatic scaling. Its ability to scale to zero helps minimize idle compute costs.

**Official References**

  * [Google Cloud — Compare App Engine standard and flexible environments. ](https://docs.cloud.google.com/appengine/docs/the-appengine-environments)

  * [Google Cloud — Python 3 runtime for App Engine standard. ](https://docs.cloud.google.com/appengine/docs/standard/python3/runtime)

  * [Google Cloud — Deploy and test App Engine versions. ](https://docs.cloud.google.com/appengine/docs/standard/testing-and-deploying-your-app)

  * [Google Cloud — Compute Engine autoscaling for managed instance groups. ](https://docs.cloud.google.com/compute/docs/autoscaler)

</details>

---

### Exam 3 · Q34

You need to move a standalone Java application from an on-premises Linux VM to Google Kubernetes Engine (GKE). The source code is available, the application already builds with Maven, and it has no dependencies on services installed on the VM. You want a repeatable, cost-effective way to package the application as a container for future releases. What should you do?

- A. Use the Migrate to Containers CLI to generate container artifacts from the existing VM, then deploy those artifacts to GKE.
- B. Use Jib in the Maven build to create a container image and publish it to Artifact Registry. Deploy the image to GKE and test the application.
- C. Export the VM’s raw disk, import it as a Compute Engine image, and create a VM from that image.
- D. Use Migrate to Virtual Machines to move the VM to Compute Engine, then use Cloud Build to containerize the application.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Use Jib in the Maven build to create a container image and publish it to Artifact Registry. Deploy the image to GKE and test the application.

**Correct Answer**

**B. Use Jib in the Maven build to create a container image and publish it to Artifact Registry. Deploy the image to GKE and test the application.**

**Exam Reasoning Explanation**

The existing Maven build already produces the application and resolves its dependencies. Jib adds image creation and publication to that build, so the same process can be used for the migration and future releases.

**Key Exam Clues**

  * **“Already builds with Maven”** points to a build tool that integrates with the Java project.

  * **“No dependencies on services installed on the VM”** means the team can package the Java application directly.

  * **“Repeatable … for future releases”** favors building each image from version-controlled source.

**Why This Is Correct**

Jib builds Docker-compatible or OCI images through Maven without requiring a Dockerfile or Docker daemon. Configure it to publish the image to Artifact Registry, then reference that image in a GKE workload and validate the application there.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Migrate to Containers can generate artifacts from an installed Linux workload. Analyzing the VM filesystem adds a migration step when the existing Maven build already supplies the application and its dependencies.

  * **Option C — Violates Requirement.** Importing the disk produces a VM image for Compute Engine. The application would still run on a VM.

  * **Option D — Technically Possible but Not Best.** Cloud Build can build a Java container image, but moving the VM to Compute Engine first adds an intermediate migration. The team can build the image directly from source.

**Exam Trap**

Both Jib and Migrate to Containers can lead to a GKE deployment. The deciding clue is the starting point. Jib uses the Java build, while Migrate to Containers analyzes the installed workload on the VM.

**Foundation Concept**

A source-based container build packages the compiled application and its dependencies on a runtime base image. That image becomes the release artifact GKE deploys.

**Real-World Connection**

Add Jib to the existing Maven pipeline. Publish a versioned image for each release, deploy the tested image digest to GKE, and run a smoke test.

**Memory Hook**

Maven builds the app. Jib builds the image. GKE runs it.

**30-Second Exam Takeaway**

When a standalone Java application already has a working Maven build and can run independently of its VM, use Jib to build and publish the container image directly. Deploy and test that image on GKE.

**Official References**

  * [Google Container Tools — Jib and Java container builds. ](https://github.com/GoogleContainerTools/jib)

  * [Google Cloud — Deploy Artifact Registry images to GKE. ](https://docs.cloud.google.com/artifact-registry/docs/integrate-gke)

  * [**Google Cloud — Migrate Linux VM workloads to containers.**](https://docs.cloud.google.com/migrate/containers/docs/about-linux-system-containers)

  * [Google Cloud — VM migration and virtual disk import options. ](https://docs.cloud.google.com/compute/docs/import)

</details>

---

### Exam 3 · Q35

Your organization is breaking up a legacy monolith as it moves to Google Kubernetes Engine (GKE). Application instances on different worker nodes must continue reading and updating the same configuration file through a shared filesystem. You want a managed solution that preserves the existing file-access code. What should you do?

- A. Provision a Filestore instance and mount its NFS share as a `ReadWriteMany` PersistentVolume.
- B. Create a Cloud Storage bucket and mount it in each Pod using Cloud Storage FUSE.
- C. Create a Compute Engine Persistent Disk formatted with ext4 and mount it as a shared PersistentVolume.
- D. Put the configuration file in a ConfigMap and mount it as a volume in each Pod.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Provision a Filestore instance and mount its NFS share as a `ReadWriteMany` PersistentVolume.

**Correct Answer**

**A. Provision a Filestore instance and mount its NFS share as a**`**ReadWriteMany**`**PersistentVolume.**

**Exam Reasoning Explanation**

The application needs a writable filesystem shared across nodes. Filestore provides managed NFS storage that multiple GKE nodes can mount read-write. The application can keep using its existing file operations.

**Key Exam Clues**

  * **“Different worker nodes”** requires a volume that supports read-write mounts across nodes.

  * **“Reading and updating the same configuration file”** calls for shared filesystem behavior.

  * **“Preserves the existing file-access code”** favors exposing the NFS share at the path the application already uses.

**Why This Is Correct**

Use the Filestore CSI driver to expose the NFS share through a PersistentVolumeClaim with `ReadWriteMany` access. Each Pod can mount the same claim at the expected path and work with the shared file using its existing read and write operations.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Technically Possible but Not Best.** Cloud Storage FUSE presents objects through a filesystem interface, but its write behavior differs from NFS. Concurrent updates to the same object from separate mounts can fail with a stale-file error.

  * **Option C — Violates Requirement.** A standard ext4 Persistent Disk volume supports read-write mounting from one node at a time. Multi-writer block storage requires a filesystem that can coordinate writes across nodes.

  * **Option D — Violates Requirement.** ConfigMap files are mounted read-only. The application cannot update the shared file through that mount.

**Exam Trap**

A PersistentVolume describes storage available to Kubernetes. The backing storage determines whether multiple nodes can mount it read-write.

**Foundation Concept**

`ReadWriteMany` allows multiple nodes to mount the same volume for reading and writing. The application still coordinates concurrent edits to a file.

**Real-World Connection**

Mount the same Filestore-backed claim at the legacy configuration path in each Deployment. During migration testing, verify that an update made by a Pod on one node is visible to a Pod on another.

**Memory Hook**

Shared writable files across GKE nodes point to Filestore and `ReadWriteMany`.

**30-Second Exam Takeaway**

Choose a Filestore-backed NFS volume when Pods on different GKE nodes need to read and update the same file. Keep the existing mount path so the application can continue using its file-access code.

**Official References**

  * [Google Cloud — Filestore NFS and multi-node read-write access for GKE. ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/filestore-for-gke)

  * [Google Cloud — Cloud Storage FUSE write concurrency and filesystem semantics. ](https://docs.cloud.google.com/storage/docs/cloud-storage-fuse/overview)

  * [Google Cloud — GKE persistent volume access modes. ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/persistent-volumes)

  * [Kubernetes — ConfigMaps and read-only volume mounts. ](https://kubernetes.io/docs/concepts/configuration/configmap/)

</details>

---

### Exam 3 · Q36

Your microservices run on Google Kubernetes Engine (GKE) with Istio. The cluster uses Kubernetes NetworkPolicy, Istio AuthorizationPolicy, and mutual TLS (mTLS). One Pod sends HTTP `GET` requests to another Pod using the same destination hostname and TCP port. Requests to some URL paths succeed, while requests to others return `403 Forbidden`. Which configuration most likely explains this behavior?

- A. The calling Pod uses the wrong TCP port to reach the destination Pod.
- B. A Kubernetes NetworkPolicy blocks HTTP connections between the two Pods.
- C. The destination uses permissive mTLS, and the calling sidecar sends plaintext traffic.
- D. An Istio AuthorizationPolicy denies requests to specific HTTP paths on the destination workload.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. An Istio AuthorizationPolicy denies requests to specific HTTP paths on the destination workload.

**Correct Answer**

**D. An Istio AuthorizationPolicy denies requests to specific HTTP paths on the destination workload.**

**Exam Reasoning Explanation**

The caller, destination, TCP port, and HTTP method stay the same. The result changes with the URL path, which points to a policy that evaluates HTTP request attributes.

**Key Exam Clues**

  * **“Same destination hostname and TCP port”** means the requests use the same network endpoint.

  * **“Some URL paths succeed”** shows that the destination is reachable.

  * **“Others return**`**403 Forbidden**`**”** points to a request-level authorization decision.

**Why This Is Correct**

Istio AuthorizationPolicy can match the HTTP path using fields such as `paths` and `notPaths`. A policy applied to the destination workload can therefore allow `GET /health` while denying the same caller access to `GET /admin` on the same port.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** An incorrect port would affect requests to the destination regardless of the path.

  * **Option B — Different Use Case.** Kubernetes NetworkPolicy controls connectivity by network attributes such as IP address, protocol, and port. It does not evaluate HTTP paths.

  * **Option C — Incorrect.** Permissive mTLS accepts both plaintext and mTLS connections. The setting applies to the connection, so it does not explain why specific paths return `403`.

**Exam Trap**

A `403` on one path and a successful response on another is a clue to inspect HTTP authorization rules. A connection-level restriction would affect both requests when they use the same endpoint.

**Foundation Concept**

Kubernetes NetworkPolicy controls which connections are allowed. Istio PeerAuthentication controls the accepted mTLS mode. Istio AuthorizationPolicy can decide which HTTP requests an established connection may carry.

**Real-World Connection**

Compare a successful request with a failing request from the same Pod. Check the destination proxy’s logs for an RBAC denial, then inspect the path rules in the AuthorizationPolicy that applies to the workload.

**Memory Hook**

Same caller, same port, different path result? Check Istio authorization.

**30-Second Exam Takeaway**

When calls between the same Pods succeed for some HTTP paths and return `403` for others, inspect the destination’s Istio AuthorizationPolicy. It can match individual paths, while NetworkPolicy and mTLS operate at the connection level.

**Official References**

  * [**Istio — AuthorizationPolicy and HTTP path matching.**](https://istio.io/latest/docs/reference/config/security/authorization-policy/)

  * [Kubernetes — NetworkPolicy scope and traffic controls. ](https://kubernetes.io/docs/concepts/services-networking/network-policies/)

  * [**Istio — PeerAuthentication and permissive mTLS.**](https://istio.io/latest/docs/reference/config/security/peer_authentication/)

  * [Istio — Configure and test HTTP authorization. ](https://istio.io/latest/docs/tasks/security/authorization/authz-http/)

</details>

---

### Exam 3 · Q38

Your company requires customer-managed encryption keys (CMEKs) for data stored by its Google Cloud workloads. The security team will manage the key lifecycle centrally, while application teams will continue to administer their workload projects. You want project-level isolation for key administration and IAM grants that follow least privilege. What should you do? **(Choose two.)**

- A. Grant `roles/cloudkms.admin` on the CMEKs to the owners of the application projects that use them.
- B. Create the Cloud KMS keys in the same projects as the resources they protect.
- C. Create the Cloud KMS keys in a dedicated project separate from the application projects.
- D. Grant `roles/cloudkms.admin` in the key project to a security team distinct from the application project owners.
- E. Leave the key project without a Project Owner binding and rely on that omission to separate duties.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Create the Cloud KMS keys in a dedicated project separate from the application projects. **|** D. Grant `roles/cloudkms.admin` in the key project to a security team distinct from the application project owners.

**Correct Answer**

**C. Create the Cloud KMS keys in a dedicated project separate from the application projects.**

**D. Grant**`**roles/cloudkms.admin**`**in the key project to a security team distinct from the application project owners.**

**Exam Reasoning Explanation**

The design needs both a resource boundary and an IAM boundary. A dedicated project isolates the keys from application project permissions. A separate security team manages those keys through a predefined role scoped to its responsibilities.

**Key Exam Clues**

  * **“Manage the key lifecycle centrally”** calls for a dedicated key management team.

  * **“Project-level isolation”** points to storing keys outside the workload projects.

  * **“Follow least privilege”** favors a Cloud KMS administration role for the security team.

**Why This Is Correct**

  * **Option C** lets you apply IAM policies to key resources independently of the policies on application projects.

  * **Option D** gives the security team responsibility for creating and rotating keys without requiring the broad Project Owner role. For CMEK integrations, grant each service agent `roles/cloudkms.cryptoKeyEncrypterDecrypter` on the specific key it needs.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** Granting key administration to application project owners combines the responsibilities the company wants to separate.

  * **Option B — Violates Requirement.** Same-project key storage can support delegated governance with carefully separated IAM roles. It does not provide the project boundary required here.

  * **Option E — Incorrect.** Omitting the Owner binding leaves open who can administer the keys and who can use them. Separation depends on the effective IAM grants.

**Exam Trap**

Key administration and key use are distinct permissions. A security team manages the key lifecycle, while a service agent uses the key to encrypt and decrypt workload data.

**Foundation Concept**

Separation of duties limits what any one principal can do. Project boundaries separate resources, while IAM bindings assign the actions each principal can perform.

**Real-World Connection**

For a Cloud Storage bucket in an application project, the security team can manage the CMEK in the dedicated key project. The Cloud Storage service agent receives permission to use that key for the bucket.

**Memory Hook**

Separate the projects. Separate the principals. Scope key use to the service.

**30-Second Exam Takeaway**

For centralized CMEK governance with project-level isolation, store keys in a dedicated project and assign key administration to a separate security team. Grant workload service agents only the permissions needed to use their keys.

**Official References**

  * [Google Cloud — Cloud KMS separation of duties and key storage models. ](https://docs.cloud.google.com/kms/docs/separation-of-duties)

  * [Google Cloud — CMEK setup and service-agent permissions. ](https://docs.cloud.google.com/kms/docs/cmek)

[**Google Cloud — Cloud KMS permissions and roles.**](https://docs.cloud.google.com/kms/docs/reference/permissions-and-roles)

  * [Google Cloud — Least privilege and appropriate use of basic IAM roles. ](https://docs.cloud.google.com/iam/docs/using-iam-securely)

</details>

---

### Exam 3 · Q39

A microservice running on Google Kubernetes Engine (GKE) connects to a third-party database hosted on premises. Your team uses Kubernetes-native configuration for its Pods. You need to encrypt the database credentials at rest with a key your team manages and rotate them without rebuilding the application image. What should you do?

- A. Store the credentials in a Kubernetes Secret and enable GKE application-layer secrets encryption with a Cloud KMS key.
- B. Configure a service mesh policy that allows only the microservice’s Pods to connect to the database.
- C. Store the credentials on an encrypted persistent volume and mount it in the client Pod through a PersistentVolumeClaim.
- D. Store the credentials inside a sidecar proxy container and route the microservice’s database connections through the proxy.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Store the credentials in a Kubernetes Secret and enable GKE application-layer secrets encryption with a Cloud KMS key.

**Correct Answer**

**A. Store the credentials in a Kubernetes Secret and enable GKE application-layer secrets encryption with a Cloud KMS key.**

**Exam Reasoning Explanation**

The requirements call for two separate controls. The Kubernetes Secret lets the team update the database credential independently of the application image. GKE uses the Cloud KMS key to provide an additional layer of encryption for the Secret at rest.

**Key Exam Clues**

  * **“Kubernetes-native configuration”** points to a Kubernetes Secret for delivering credentials to Pods.

  * **“A key your team manages”** points to GKE application-layer secrets encryption with Cloud KMS.

  * **“Rotate them without rebuilding”** means the credential must be updatable independently of the container image.

**Why This Is Correct**

GKE uses envelope encryption to protect the stored Secret. A data encryption key encrypts the Secret, and the Cloud KMS key protects that data encryption key. Update the Secret with the new database credential and mount it as files in the Pod. Kubernetes refreshes the mounted files eventually, and the application must reload the credential before opening new connections.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Different Use Case.** A service mesh policy controls which workloads can reach the database. It leaves credential storage and rotation unaddressed.

  * **Option C — Technically Possible but Not Best.** An encrypted volume protects stored files, but the team would have to manage credential updates and access to those files separately. A Kubernetes Secret provides native credential delivery to Pods.

  * **Option D — Different Use Case.** A sidecar proxy can broker database connections. The proposed design still needs a secure way to store and replace the credential used by the proxy.

**Exam Trap**

Rotating the Cloud KMS key and rotating the database password are separate operations. Update the credential in the database and the Kubernetes Secret as part of the credential rotation.

**Foundation Concept**

A standard Secret volume receives updates after a propagation delay. A Secret mounted through `subPath` does not receive those automatic updates.

**Real-World Connection**

If the database supports overlapping credentials, activate the replacement, update the Secret, and verify that the microservice can open new connections before revoking the old credential.

**Memory Hook**

Kubernetes Secret delivers the credential. Cloud KMS protects it at rest.

**30-Second Exam Takeaway**

Use a Kubernetes Secret with Cloud KMS-backed application-layer encryption. Rotate the database credential separately and make sure the application reloads it.

**Official References**

  * [Google Cloud — Encrypt GKE Secrets at the application layer with Cloud KMS. ](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/encrypting-secrets)

[Kubernetes — Mount Secrets and propagate updates to Pods. ](https://kubernetes.io/docs/concepts/configuration/secret/)

  * [**Kubernetes — Persistent volumes and claims.**](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)

  * [Google Cloud — Cloud Service Mesh traffic and security capabilities. ](https://docs.cloud.google.com/service-mesh/docs/overview)

</details>

---

### Exam 3 · Q40

Your internal application uses Google Sign-In and calls a second-generation HTTP Cloud Run function. The application sends a Google-signed ID token with an audience the function accepts. Only users in an approved Google Group should be able to invoke the function, and they need no deployment or administration permissions. Which configuration should you use?

- A. Deploy from the source repository and grant the approved group Cloud Run Invoker (`roles/run.invoker`) on the function’s Cloud Run service.
- B. Deploy from a local checkout with the Google Cloud CLI and grant the approved group Cloud Run Developer (`roles/run.developer`).
- C. Deploy from a local checkout with the Google Cloud CLI and grant the approved group Cloud Run Admin (`roles/run.admin`).
- D. Deploy from the source repository and grant the approved group Cloud Run Viewer (`roles/run.viewer`).

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Deploy from the source repository and grant the approved group Cloud Run Invoker (`roles/run.invoker`) on the function’s Cloud Run service.

**Correct Answer**

**A. Deploy from the source repository and grant the approved group Cloud Run Invoker (**`**roles/run.invoker**`**) on the function’s Cloud Run service.**

**Exam Reasoning Explanation**

Google Sign-In establishes the caller’s identity. IAM determines whether that identity can invoke the function. Grant the approved group invocation access on the specific service.

**Key Exam Clues**

  * **“Second-generation HTTP Cloud Run function”** points to Cloud Run invocation permissions.

  * **“An audience the function accepts”** means the application already supplies a token suitable for the endpoint.

  * **“Only users in an approved Google Group”** calls for a service-level IAM binding to that group.

**Why This Is Correct**

Keep the function configured to require authentication and grant `roles/run.invoker` to the approved group on the underlying Cloud Run service. The role includes `run.routes.invoke`, which authorizes members to call the endpoint with a valid ID token.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Violates Requirement.** Cloud Run Developer grants permissions to modify Cloud Run resources. End users only need to invoke the function.

  * **Option C — Violates Requirement.** Cloud Run Admin grants broad management and IAM permissions that exceed the caller’s needs.

  * **Option D — Incorrect.** Cloud Run Viewer lets users inspect resource configuration. It does not grant `run.routes.invoke`.

**Exam Trap**

Match the invocation role to the function generation. `roles/cloudfunctions.invoker` applies to first-generation HTTP functions. Second-generation functions use Cloud Run invocation permissions.

**Foundation Concept**

The ID token identifies the caller and its intended audience. The service’s IAM policy decides whether that caller is authorized to invoke it. The source deployment method is independent of both checks.

**Real-World Connection**

Test with an approved group member and a signed-in nonmember. With valid tokens, the group member should reach the function and the nonmember should receive an authorization denial.

**Memory Hook**

Sign-In identifies the caller. Invoker grants the call.

**30-Second Exam Takeaway**

For an IAM-protected second-generation HTTP function, grant the approved group Cloud Run Invoker on the specific service. Each request still needs a valid ID token with an accepted audience.

**Official References**

  * [Google Cloud — Authenticate requests to Cloud Run functions. ](https://docs.cloud.google.com/functions/docs/securing/authenticating)

  * [Google Cloud — Cloud Run IAM roles and permissions. ](https://docs.cloud.google.com/run/docs/reference/iam/roles)

  * [Google Cloud — First-generation Cloud Functions Invoker role. ](https://docs.cloud.google.com/functions/docs/reference/iam/roles)

</details>

---

### Exam 3 · Q42

You inherit a public-facing web application running on Google Kubernetes Engine (GKE). Before releasing an update, you need to scan the running site for cross-site scripting (XSS) vulnerabilities and browser-loaded libraries with known vulnerabilities. Which service should you use?

- A. Run a custom scan with Web Security Scanner.
- B. Use Error Reporting to review application exceptions.
- C. Use Cloud Debugger to inspect application state.
- D. Use Cloud Armor to inspect incoming requests with web application firewall rules.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Run a custom scan with Web Security Scanner.

**Correct Answer**

**A. Run a custom scan with Web Security Scanner.**

**Exam Reasoning Explanation**

The task is to find vulnerabilities in the deployed site. Web Security Scanner crawls public-facing GKE web applications and can report both XSS and outdated libraries with known vulnerabilities.

**Key Exam Clues**

  * **“Scan the running site”** calls for testing the deployed application through its web interface.

  * **“Cross-site scripting (XSS)”** points to testing how the site handles browser input.

  * **“Browser-loaded libraries with known vulnerabilities”** points to the scanner’s outdated-library findings.

**Why This Is Correct**

Configure a custom scan for the application’s public URL and review the results in Security Command Center. Web Security Scanner can report `XSS` and `OUTDATED_LIBRARY` findings for the pages it scans.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Different Use Case.** Error Reporting groups application exceptions and stack traces. It does not crawl the site to identify vulnerabilities.

  * **Option C — Outdated.** Google shut down Cloud Debugger in 2023. Its purpose was inspecting the state of running code.

  * **Option D — Different Use Case.** Cloud Armor can filter incoming requests that match XSS signatures. It does not crawl the site or report vulnerable browser-loaded libraries.

**Exam Trap**

Both Cloud Armor and Web Security Scanner address XSS. Look at the requested outcome. Here, the team needs findings about the application, so it needs a scan.

**Foundation Concept**

A web vulnerability scan examines a running application through reachable URLs. Its findings reflect the pages and resources the scan was able to reach.

**Real-World Connection**

Use the findings to identify affected pages and prioritize library upgrades. Rerun the scan after remediation to check whether the findings recur.

**Memory Hook**

Web Security Scanner finds web vulnerabilities. Cloud Armor filters incoming traffic.

**30-Second Exam Takeaway**

Use Web Security Scanner to check a public-facing GKE web application for XSS and outdated libraries with known vulnerabilities. Review the scan findings in Security Command Center.

**Official References**

  * [Google Cloud — Web Security Scanner scope and findings. ](https://docs.cloud.google.com/security-command-center/docs/concepts-web-security-scanner-overview)

  * [Google Cloud — Cloud Armor protections and WAF rules. ](https://docs.cloud.google.com/armor/docs/cloud-armor-overview)

  * [Google Cloud — Error Reporting and error grouping. ](https://docs.cloud.google.com/error-reporting/docs/grouping-errors)

  * [Google Cloud — Cloud Debugger shutdown. ](https://docs.cloud.google.com/stackdriver/docs/deprecations/debugger-deprecation)

</details>

---

### Exam 3 · Q44

A financial institution’s application runs its frontend on Compute Engine and stores personally identifiable information (PII) in Cloud SQL and a Cloud Storage bucket. You need to keep database connections private and reduce the risk of data exfiltration through Google-managed APIs. The frontend and both data services must operate within a single application trust boundary. What should you do?

- A. Configure Cloud SQL with private IP only. Place the Cloud SQL project and the Cloud Storage project in separate VPC Service Controls perimeters.
- B. Use VPC firewall rules to restrict the frontend’s database traffic. Grant the frontend service account access to the Cloud Storage bucket through IAM.
- C. Use VPC firewall rules to restrict the frontend’s database traffic. Enable Private Google Access so the frontend can reach Cloud Storage privately.
- D. Configure Cloud SQL with private IP only. Put the projects that host the frontend, Cloud SQL, and Cloud Storage in one VPC Service Controls perimeter. Restrict the Cloud SQL Admin API and Cloud Storage API.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Configure Cloud SQL with private IP only. Put the projects that host the frontend, Cloud SQL, and Cloud Storage in one VPC Service Controls perimeter. Restrict the Cloud SQL Admin API and Cloud Storage API.

**Correct Answer**

**D. Configure Cloud SQL with private IP only. Put the projects that host the frontend, Cloud SQL, and Cloud Storage in one VPC Service Controls perimeter. Restrict the Cloud SQL Admin API and Cloud Storage API.**

**Exam Reasoning Explanation**

The requirements cover two paths. Private IP keeps direct database connections off a public endpoint. VPC Service Controls applies a shared boundary to requests made through the restricted Google Cloud APIs.

**Key Exam Clues**

  * **“Keep database connections private”** calls for enabling private IP and disabling public IP on Cloud SQL.

  * **“Data exfiltration through Google-managed APIs”** points to a VPC Service Controls perimeter.

  * **“Single application trust boundary”** favors placing the frontend and both data projects in the same perimeter.

**Why This Is Correct**

Configure the frontend to connect to the Cloud SQL private address. Add the relevant projects to one enforced perimeter and restrict `sqladmin.googleapis.com` and `storage.googleapis.com`. Keep least-privilege IAM and database permissions in place to control what the frontend can access inside the boundary.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** Separate perimeters split the shared trust boundary and require cross-perimeter access rules for protected API calls between them.

  * **Option B — Technically Possible but Not Best.** Firewall rules and IAM help limit connectivity and identity-based access. This design omits the service perimeter needed to control supported API operations across the boundary.

  * **Option C — Different Use Case.** Private Google Access gives VMs with internal IP addresses a path to Google APIs. The feature provides connectivity and leaves bucket authorization and API exfiltration controls to other mechanisms.

**Exam Trap**

For Cloud SQL, VPC Service Controls protects the **Cloud SQL Admin API**. Direct SQL connections use a separate IP-based path, which is why the private IP configuration matters.

**Foundation Concept**

Private IP controls the database connection path. IAM controls what an identity can do. VPC Service Controls adds context-based restrictions on supported API requests that cross a perimeter.

**Real-World Connection**

If the application later exports Cloud SQL data to its Cloud Storage bucket, keep both resource projects in the same perimeter and grant the export identity the required bucket permissions.

**Memory Hook**

Private IP for SQL connections. A shared perimeter for managed APIs.

**30-Second Exam Takeaway**

Use private-only Cloud SQL connectivity and one VPC Service Controls perimeter for the application’s related projects. Restrict both managed APIs and retain least-privilege access within the perimeter.

**Official References**

  * [Google Cloud — Configure VPC Service Controls for Cloud SQL. ](https://docs.cloud.google.com/sql/docs/mysql/admin-api/configure-service-controls)

  * [Google Cloud — VPC Service Controls and data exfiltration protection. ](https://docs.cloud.google.com/vpc-service-controls/docs/overview)

  * [Google Cloud — Add projects and restrict services in a perimeter. ](https://docs.cloud.google.com/vpc-service-controls/docs/create-service-perimeters)

</details>

---

### Exam 3 · Q46

You are building an application that serves frequently accessed static content to users around the world. You need low latency for users and an origin that can continue serving published content during a regional outage. You also want to minimize infrastructure management. Which architecture should you use?

- A. Store the content in a multi-region Standard Cloud Storage bucket. Reserve a global external IP address and configure a global external Application Load Balancer with a Cloud CDN-enabled backend bucket.
- B. Replicate the content across VMs in an unmanaged instance group. Put the group behind a global external Application Load Balancer and enable Cloud CDN.
- C. Replicate the content across VMs in a managed instance group. Put the group behind a global external Application Load Balancer and enable Cloud CDN.
- D. Store the content in a regional Standard Cloud Storage bucket. Reserve a global external IP address and configure a global external Application Load Balancer with a Cloud CDN-enabled backend bucket.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Store the content in a multi-region Standard Cloud Storage bucket. Reserve a global external IP address and configure a global external Application Load Balancer with a Cloud CDN-enabled backend bucket.

**Correct Answer**

**A. Store the content in a multi-region Standard Cloud Storage bucket. Reserve a global external IP address and configure a global external Application Load Balancer with a Cloud CDN-enabled backend bucket.**

**Exam Reasoning Explanation**

Cloud CDN serves cached content close to users. The multi-region bucket provides geographic redundancy for the origin, so replicated objects remain available when a cache miss occurs during a regional outage.

**Key Exam Clues**

  * **“Static content”** can be served directly from a Cloud Storage backend bucket.

  * **“Users around the world”** favors caching content at Cloud CDN edge locations.

  * **“During a regional outage”** calls for an origin with redundancy across regions.

  * **“Minimize infrastructure management”** favors a managed storage origin over a fleet of web servers.

**Why This Is Correct**

Store the assets in a multi-region bucket using Standard storage, which suits frequently accessed content. Route requests through the global external Application Load Balancer to a backend bucket with Cloud CDN enabled. Cache hits are served at the edge, and cache misses go to Cloud Storage. Google manages the origin’s cross-region replication.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Technically Possible but Not Best.** An unmanaged instance group can serve as an origin, but the team must maintain the VMs, web servers, and content copies.

  * **Option C — Technically Possible but Not Best.** A managed instance group automates VM operations such as replacement. The team still needs to maintain the serving software and distribute the static content across instances.

  * **Option D — Violates Requirement.** A regional bucket provides redundancy across zones within one region. During a region-wide outage, cache misses can still be affected because they depend on that origin.

**Exam Trap**

A global frontend and CDN do not make the origin multi-region. A request for an uncached object still depends on the bucket’s availability.

**Foundation Concept**

Cloud CDN caches content near users. Cloud Storage’s location determines where the origin data is replicated. Cross-region replication is asynchronous for newly uploaded objects.

**Real-World Connection**

Publish static assets under versioned object names and set cache headers appropriate to each file. The CDN can serve cached versions at the edge while the backend bucket supplies objects on cache misses.

**Memory Hook**

Cache at the edge. Replicate at the origin.

**30-Second Exam Takeaway**

Use a multi-region Standard Cloud Storage bucket as the origin for a global external Application Load Balancer with Cloud CDN. Edge caching reduces latency, and cross-region replication keeps published content available through a regional outage once it has replicated.

**Official References**

  * [Google Cloud — Configure a Cloud CDN backend bucket and global frontend. ](https://docs.cloud.google.com/cdn/docs/setting-up-cdn-with-bucket)

  * [Google Cloud — Cloud Storage availability and cross-region replication. ](https://docs.cloud.google.com/storage/docs/availability-durability)

  * [Google Cloud — Cloud CDN edge caching and cache misses. ](https://docs.cloud.google.com/cdn/docs/overview)

  * [Google Cloud — Managed and unmanaged Compute Engine instance groups. ](https://docs.cloud.google.com/compute/docs/instance-groups)

</details>

---

### Exam 3 · Q51

You plan to deploy hundreds of microservices on Google Kubernetes Engine (GKE). You need to encrypt traffic between the services and have each service authenticate its peers. Your team wants Google to manage the service mesh control plane. What should you do?

- A. Install cert-manager on GKE and configure it to issue and renew TLS certificates for the microservices.
- B. Provision managed Cloud Service Mesh on GKE, enroll the workloads, and enforce mutual TLS (mTLS) between them.
- C. Deploy and operate open-source Istio on GKE and enforce mTLS between the microservices.
- D. Put the microservices behind a global external Application Load Balancer and attach Google-managed TLS certificates.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Provision managed Cloud Service Mesh on GKE, enroll the workloads, and enforce mutual TLS (mTLS) between them.

**Correct Answer**

**B. Provision managed Cloud Service Mesh on GKE, enroll the workloads, and enforce mutual TLS (mTLS) between them.**

**Exam Reasoning Explanation**

The requirement applies to traffic between workloads inside the cluster. Managed Cloud Service Mesh provides workload identity and transport security for those connections while Google operates the mesh control plane.

**Key Exam Clues**

  * **“Traffic between the services”** identifies internal service-to-service communication.

  * **“Authenticate its peers”** calls for mutual TLS, where both sides authenticate.

  * **“Google to manage the service mesh control plane”** distinguishes managed Cloud Service Mesh from a self-managed Istio installation.

**Why This Is Correct**

Enroll the workloads in managed Cloud Service Mesh and apply a `PeerAuthentication` policy in `STRICT` mode. The mesh provisions workload certificates, and strict mTLS requires enrolled workloads to authenticate their peers and encrypt traffic between them.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** cert-manager issues and renews certificates. The workloads or their proxies still need to use those certificates and enforce mTLS.

  * **Option C — Violates Requirement.** Open-source Istio can enforce mTLS. In this design, your team operates the control plane.

  * **Option D — Different Use Case.** Google-managed certificates secure connections to the load balancer’s HTTPS frontend. That configuration leaves direct service-to-service connections inside GKE unprotected.

**Exam Trap**

Automatic mTLS can encrypt traffic between mesh proxies while workloads still accept plaintext connections. Set `PeerAuthentication` to `STRICT` when workloads must require mTLS.

**Foundation Concept**

mTLS authenticates both sides of a connection and encrypts traffic in transit. Anthos Service Mesh capabilities are now part of Cloud Service Mesh.

**Real-World Connection**

Enroll the workloads in each application namespace before enforcing strict mTLS there. This gives calling workloads time to join the mesh before destinations start rejecting plaintext connections.

**Memory Hook**

Managed Cloud Service Mesh operates the mesh. Strict mTLS protects the calls.

**30-Second Exam Takeaway**

Use managed Cloud Service Mesh when GKE workloads need encrypted, mutually authenticated communication and Google-managed mesh operations. Enroll the workloads and enforce `STRICT` mTLS.

**Official References**

  * [**Google Cloud — Managed Cloud Service Mesh control plane.**](https://docs.cloud.google.com/service-mesh/docs/managed-control-plane-overview)

  * [Google Cloud — Configure and enforce mTLS in Cloud Service Mesh. ](https://docs.cloud.google.com/service-mesh/docs/security/configuring-mtls)

  * [cert-manager — Certificate issuance and renewal. ](https://cert-manager.io/docs/usage/certificate/)

  * [Google Cloud — Google-managed certificates for load balancer frontends. ](https://docs.cloud.google.com/load-balancing/docs/ssl-certificates/google-managed-certs)

</details>

---

### Exam 3 · Q52

Your application stores sensitive unstructured data in a Cloud Storage bucket using Standard storage. Each object must remain readable by authorized users and protected from deletion or replacement for at least seven years after creation. After three years, objects are accessed less than once a year. You want to reduce storage costs with minimal operational overhead. What should you do? **(Choose two.)**

- A. Enable Object Versioning to retain previous generations for seven years.
- B. Configure a seven-year retention policy on the bucket.
- C. Create an Object Lifecycle Management rule that transitions objects from Standard storage to Archive storage after three years.
- D. Use IAM Conditions to grant access to objects beginning seven years after their creation.
- E. Schedule a daily Cloud Run function with Cloud Scheduler to move objects older than three years to a separate Archive storage bucket.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Configure a seven-year retention policy on the bucket. **|** C. Create an Object Lifecycle Management rule that transitions objects from Standard storage to Archive storage after three years.

**Correct Answer**

**B. Configure a seven-year retention policy on the bucket.**

**C. Create an Object Lifecycle Management rule that transitions objects from Standard storage to Archive storage after three years.**

**Exam Reasoning Explanation**

Retention and storage cost are separate requirements. The bucket retention policy protects each object for seven years. The lifecycle rule lowers its storage cost after year three while keeping it readable in the same bucket.

**Key Exam Clues**

  * **“Protected from deletion or replacement”** points to a bucket retention policy.

  * **“Seven years after creation”** means retention is based on each object’s age.

  * **“Accessed less than once a year”** fits Archive storage.

  * **“Minimal operational overhead”** favors a built-in lifecycle rule.

**Why This Is Correct**

  * **Option B** prevents deletion or replacement until an object meets the seven-year retention period.

  * **Option C** uses the `SetStorageClass` lifecycle action to transition eligible objects to Archive storage in place. The retention policy continues to apply, and authorized users can still read the objects directly. Archive trades lower storage costs for higher access charges.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** Object Versioning retains older generations, but authorized users or lifecycle rules can still delete them. Versioning alone sets no seven-year retention period.

  * **Option D — Different Use Case.** IAM Conditions govern when an access request is authorized. Delaying access until year seven neither preserves the object nor keeps it readable during the required period.

  * **Option E — Technically Possible but Not Best.** A cross-bucket move requires deleting the source object, which the retention policy blocks before year seven. Copying it instead would leave two copies to store and manage.

**Exam Trap**

Setting a retention policy starts enforcing the retention period. If the policy itself must be protected from removal or shortening, Bucket Lock makes that protection irreversible.

**Foundation Concept**

A retention policy controls when an object can be deleted or replaced. A lifecycle rule can change its storage class independently as the object ages.

**Real-World Connection**

An auditor can read a four-year-old Archive object directly from the bucket. The organization gets lower storage costs for that object while preserving access throughout the retention period.

**Memory Hook**

Retain for seven years. Transition to Archive after three.

**30-Second Exam Takeaway**

Use bucket retention to enforce the seven-year minimum. Use Object Lifecycle Management to transition rarely accessed objects to Archive after year three while keeping them available to authorized readers.

**Official References**

  * [Google Cloud — Bucket retention policies and Bucket Lock. ](https://docs.cloud.google.com/storage/docs/bucket-lock)

  * [**Google Cloud — Object Lifecycle Management and storage-class transitions.**](https://docs.cloud.google.com/storage/docs/lifecycle)

  * [**Google Cloud — Archive storage access patterns and costs.**](https://docs.cloud.google.com/storage/docs/storage-classes)

  * [Google Cloud — Object Versioning and deletion behavior. ](https://docs.cloud.google.com/storage/docs/object-versioning)

</details>

---

### Exam 3 · Q55

Your team runs a live dashboard for a news aggregation service on Compute Engine. The reports are public. External analysts and partners must be able to view the live dashboard over an encrypted browser connection without signing in. What should you do?

- A. Put the dashboard behind a global external Application Load Balancer and enable Identity-Aware Proxy for its backend service.
- B. Put the dashboard behind a global external Application Load Balancer and attach a Google-managed SSL certificate to its HTTPS frontend.
- C. Assign an external IP address to the VM and use its service account key to encrypt browser traffic.
- D. Use Cloud Scheduler to trigger a Cloud Build job every hour that exports the reports to a public Cloud Storage bucket.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Put the dashboard behind a global external Application Load Balancer and attach a Google-managed SSL certificate to its HTTPS frontend.

**Correct Answer**

**B. Put the dashboard behind a global external Application Load Balancer and attach a Google-managed SSL certificate to its HTTPS frontend.**

**Exam Reasoning Explanation**

The dashboard needs public access, live data, and encryption in transit. An HTTPS frontend serves the existing web application and encrypts the connection from each visitor’s browser to the load balancer.

**Key Exam Clues**

  * **“Live dashboard”** calls for serving the running application. An hourly export would introduce a delay.

  * **“Encrypted browser connection”** points to HTTPS with a certificate that browsers trust.

  * **“Without signing in”** rules out an identity-based access gate such as IAP.

**Why This Is Correct**

The external Application Load Balancer provides a public HTTPS endpoint and forwards requests to the Compute Engine backend. The Google-managed certificate lets browsers verify the dashboard’s domain during the TLS handshake. Google handles certificate provisioning and renewal, and visitors can view the dashboard anonymously.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** IAP checks the caller’s identity and redirects unauthenticated visitors to sign in.

  * **Option C — Incorrect.** An external IP makes the VM reachable. A service account key is an IAM credential. Browser HTTPS requires a TLS certificate for the dashboard’s hostname.

  * **Option D — Violates Requirement.** The bucket would serve snapshots from the last successful hourly export, so analysts would lose access to live updates.

**Exam Trap**

“Secure access” can point to encryption or access control. Here, the reports are public and the requirement is to protect the browser connection. HTTPS meets that requirement while preserving anonymous access.

**Foundation Concept**

Server-side TLS encrypts the connection and verifies the server’s identity. User authentication establishes who the visitor is and can be configured separately.

**Real-World Connection**

Analysts can bookmark the dashboard’s HTTPS URL and see current reports on each visit. Google renews the certificate as long as its domain validation requirements continue to be met.

**Memory Hook**

HTTPS protects the connection. IAP checks who’s connecting.

**30-Second Exam Takeaway**

For a public, live web app on Compute Engine, use an external Application Load Balancer with a Google-managed SSL certificate. Visitors get encrypted HTTPS access without a sign-in prompt.

**Official References**

  * [External Application Load Balancer — Public HTTP(S) frontends and backend routing. ](https://docs.cloud.google.com/load-balancing/docs/https)

  * [Google-managed SSL certificates — HTTPS proxy configuration and automatic renewal. ](https://docs.cloud.google.com/load-balancing/docs/ssl-certificates/google-managed-certs)

  * [Identity-Aware Proxy — Authentication and sign-in behavior. ](https://docs.cloud.google.com/iap/docs/concepts-overview)

  * [Service account credentials — Purpose of service account keys. ](https://docs.cloud.google.com/iam/docs/service-account-creds)

</details>

---

### Exam 4 · Q5

A fintech startup runs a Go payment gateway on Cloud Run in Singapore (`asia-southeast1`). The gateway frequently reads transaction data from a Cloud Storage bucket in the same region. Over the next six months, the startup will launch in Jakarta, Hong Kong, and Taiwan. Customer transaction data must be stored in the market where the transaction occurs. You want to meet that requirement while minimizing recurring data-transfer charges from object reads. What should you do?

- A. Create a bucket in the `ASIA` multi-region for each market. Run one Cloud Run service in Singapore with a revision for each market.
- B. Create a regional bucket in each market. Run three Cloud Run services in Singapore and point each service to its market’s bucket.
- C. Create a bucket in the `ASIA` multi-region for each market. Run three Cloud Run services in Singapore and assign a bucket to each service.
- D. Deploy a Cloud Run service and create a regional Cloud Storage bucket in each market. Configure each service to use the bucket in its own region.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Deploy a Cloud Run service and create a regional Cloud Storage bucket in each market. Configure each service to use the bucket in its own region.

**Correct Answer**

**D. Deploy a Cloud Run service and create a regional Cloud Storage bucket in each market. Configure each service to use the bucket in its own region.**

**Exam Reasoning Explanation**

The bucket location determines where the transaction data is stored. The Cloud Run service location determines whether reads from that bucket cross a region boundary. Placing both resources in the same regional location meets the storage requirement and avoids cross-region transfer charges for those reads.

**Key Exam Clues**

  * **“Jakarta, Hong Kong, and Taiwan”** identifies three markets with regional options for both services.

  * **“Stored in the market where the transaction occurs”** calls for a regional bucket in each market.

  * **“Frequently reads transaction data”** makes the location of the compute-to-storage connection important to recurring cost.

**Why This Is Correct**

Use `asia-southeast2` for Jakarta, `asia-east2` for Hong Kong, and `asia-east1` for Taiwan. In each region, deploy the gateway and point it to the corresponding regional bucket. Cloud Storage does not charge for data transfer to a Google Cloud service in the same regional location.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** An `ASIA` multi-region bucket cannot pin data to a specific market. A Cloud Run revision runs in its service’s region, so all three revisions would still run in Singapore.

  * **Option B — Technically Possible but Not Best.** The regional buckets satisfy the storage requirement. Reads from the Singapore services cross region boundaries and incur data-transfer charges.

  * **Option C — Violates Requirement.** A separate bucket per market separates the objects logically, but all three buckets still use the `ASIA` multi-region. That location explicitly excludes Hong Kong and Indonesia and provides no Taiwan-only placement.

**Exam Trap**

A bucket named for a market can still be configured for a multi-region. Check the bucket’s actual location first, then check whether the application reading from it runs in the same location.

**Foundation Concept**

Cloud Storage bucket location governs where object data is stored. A Cloud Run service runs in a selected region, and its revisions share that region.

**Real-World Connection**

When Jakarta launches, the startup can deploy the existing gateway image to `asia-southeast2` and configure that service to use the Jakarta bucket. Transaction data stays local, and frequent object reads avoid cross-region transfers.

**Memory Hook**

Choose the bucket region for residency. Match the compute region for transfer cost.

**30-Second Exam Takeaway**

For market-specific storage requirements, use regional buckets in the required markets. Run each Cloud Run service in the same region as its bucket to avoid cross-region data-transfer charges.

**Official References**

  * [Cloud Storage — Regional and multi-region bucket locations. ](https://docs.cloud.google.com/storage/docs/locations)

  * [Cloud Run — Supported deployment regions. ](https://docs.cloud.google.com/run/docs/locations)

  * [Cloud Storage pricing — Data transfer within Google Cloud. ](https://cloud.google.com/storage/pricing)

  * [Cloud Run — Service revisions and regional scope. ](https://docs.cloud.google.com/run/docs/managing/revisions)

</details>

---

### Exam 4 · Q7

You develop a Go application that runs in your organization’s production Google Kubernetes Engine (GKE) cluster. A new feature requires the application to access BigQuery. How should you grant the workload access while following Google Cloud’s recommended practices?

- A. Create an IAM service account with BigQuery access and a Kubernetes ServiceAccount. Link them using Workload Identity Federation for GKE and configure the Deployment to use the Kubernetes ServiceAccount.
- B. Create an IAM service account with BigQuery access. Store its JSON key in Secret Manager and have the application retrieve it using the Go client library.
- C. Create an IAM service account with BigQuery access. Store its JSON key in a Kubernetes Secret and configure the application to load the key from that Secret.
- D. Create an IAM service account with BigQuery access. Store its JSON key in Secret Manager and have an init container retrieve it for the application at startup.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Create an IAM service account with BigQuery access and a Kubernetes ServiceAccount. Link them using Workload Identity Federation for GKE and configure the Deployment to use the Kubernetes ServiceAccount.

**Correct Answer**

**A. Create an IAM service account with BigQuery access and a Kubernetes ServiceAccount. Link them using Workload Identity Federation for GKE and configure the Deployment to use the Kubernetes ServiceAccount.**

**Exam Reasoning Explanation**

The new feature runs in a specific workload, so grant access to that workload’s identity. Workload Identity Federation for GKE gives the Pods short-lived credentials, and the linked IAM service account’s BigQuery roles determine what the application can do.

**Key Exam Clues**

  * **“Production Google Kubernetes Engine (GKE) cluster”** points to workload identity for Pods calling Google Cloud APIs.

  * **“The application to access BigQuery”** scopes the permission grant to the application.

  * **“Go application”** means the BigQuery client library can use Application Default Credentials (ADC).

**Why This Is Correct**

Grant the Kubernetes ServiceAccount `roles/iam.workloadIdentityUser` on the IAM service account and annotate it with the IAM service account’s email. Set `spec.template.spec.serviceAccountName` in the Deployment to select that Kubernetes ServiceAccount. With federation configured, the Go client can obtain short-lived credentials through ADC.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Technically Possible but Not Best.** The application needs a Google Cloud identity to retrieve the key from Secret Manager. That introduces a bootstrap dependency and a long-lived credential to rotate.

  * **Option C — Technically Possible but Not Best.** A Kubernetes Secret can deliver the JSON key to a Pod. The key remains reusable until revoked, so anyone who obtains a copy can authenticate as the IAM service account while the key is valid.

  * **Option D — Technically Possible but Not Best.** An init container moves retrieval to startup. The application still receives a long-lived key, and startup now depends on a successful Secret Manager call.

**Exam Trap**

Secret Manager protects a credential in storage. Workload Identity Federation changes how the workload gets its credentials and removes the need to distribute a private key.

**Foundation Concept**

In this impersonation configuration, the Kubernetes ServiceAccount identifies the Pod, the IAM binding authorizes impersonation, and the IAM service account’s BigQuery roles authorize operations on Google Cloud resources.

**Real-World Connection**

For a reporting feature, give its IAM service account permission to run query jobs in the execution project and read the relevant dataset. Other Deployments can use separate identities with permissions suited to their own tasks.

**Memory Hook**

The Pod selects the identity, IAM grants access, and ADC supplies the credentials.

**30-Second Exam Takeaway**

When a GKE workload needs to call a Google Cloud API, use Workload Identity Federation for GKE and scope permissions to the workload. If you use IAM service account impersonation, verify both the account link and the target service’s IAM roles.

**Official References**

  * [Google Cloud — Authenticate to Google Cloud APIs from GKE workloads. ](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/workload-identity)

  * [**Google Cloud — Authenticate to BigQuery.**](https://docs.cloud.google.com/bigquery/docs/authentication)

  * [Google Cloud — Best practices for managing service account keys. ](https://docs.cloud.google.com/iam/docs/best-practices-for-managing-service-account-keys)

</details>

---

### Exam 4 · Q9

You inherit a production Spanner instance with manually provisioned compute capacity. Your manager asks you to lower its compute cost while preserving the existing availability configuration and meeting transaction latency targets during peak traffic. How should you determine whether the instance can run with fewer processing units?

- A. Use Cloud Monitoring to measure Spanner CPU utilization and transaction latency across a representative workload cycle. Reduce processing units in small steps and verify headroom after each change.
- B. Use Cloud Logging to check for database errors. Reduce processing units in small steps while the error logs remain clear.
- C. Use Error Reporting to track application exceptions. Reduce processing units in small steps while exception counts remain stable.
- D. Use Cloud Trace to estimate the rate of requests to Spanner. Reduce processing units in small steps when request volume is low.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Use Cloud Monitoring to measure Spanner CPU utilization and transaction latency across a representative workload cycle. Reduce processing units in small steps and verify headroom after each change.

**Correct Answer**

**A. Use Cloud Monitoring to measure Spanner CPU utilization and transaction latency across a representative workload cycle. Reduce processing units in small steps and verify headroom after each change.**

**Exam Reasoning Explanation**

Compute capacity should be sized for peak demand. Spanner’s CPU metrics show how much of the provisioned capacity the workload uses. Transaction latency shows whether the application continues to meet its performance target after each reduction.

**Key Exam Clues**

  * **“Manually provisioned compute capacity”** identifies processing units as the setting to adjust.

  * **“Peak traffic”** means the observation period must include busy intervals.

  * **“Meeting transaction latency targets”** calls for checking performance after each capacity change.

**Why This Is Correct**

Monitor peak high-priority CPU utilization and the 24-hour smoothed aggregate in Cloud Monitoring. Google recommends keeping high-priority CPU utilization below **65% for regional instances** and **45% per region for dual-region and multi-region instances**. Reduce capacity only when the metrics show headroom, then recheck CPU and latency under representative load. Verify that the smaller configuration still has enough storage capacity, because Spanner’s storage limit depends on its provisioned compute.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Different Use Case.** Error logs help diagnose failures. An instance can approach CPU saturation and experience higher latency while queries still succeed.

  * **Option C — Different Use Case.** Error Reporting groups application exceptions. Stable exception counts provide little evidence about the database’s remaining compute capacity.

  * **Option D — Technically Possible but Not Best.** Cloud Trace helps diagnose slow requests. Request count alone is a weak sizing signal because two requests can consume very different amounts of CPU.

**Exam Trap**

A quiet hour can make the instance look overprovisioned. Check peak high-priority CPU and the 24-hour aggregate before reducing capacity.

**Foundation Concept**

Spanner measures provisioned compute in processing units or nodes. CPU utilization measures the share of that capacity in use. At the same workload, reducing capacity can raise utilization and leave less headroom for spikes.

**Real-World Connection**

A team whose database is busiest during monthly billing can include that run in its baseline. It can then validate a smaller configuration against the same workload before keeping the change.

**Memory Hook**

Size for peak CPU. Verify with latency.

**30-Second Exam Takeaway**

Use Cloud Monitoring to right-size production Spanner compute. Lower processing units gradually when CPU headroom permits, then verify latency and storage capacity at the smaller size.

**Official References**

  * [Spanner CPU utilization — Recommended thresholds and capacity-sizing guidance. ](https://docs.cloud.google.com/spanner/docs/cpu-utilization)

  * [Spanner compute capacity — Processing units, resizing, and storage limits. ](https://docs.cloud.google.com/spanner/docs/compute-capacity)

  * [Google Cloud Observability — Logs, metrics, and Error Reporting. ](https://docs.cloud.google.com/stackdriver/docs)

  * [Cloud Trace — Request latency and bottleneck analysis. ](https://docs.cloud.google.com/trace/docs/overview)

</details>

---

### Exam 4 · Q13

Your team releases daily updates to a microservices application on Google Kubernetes Engine (GKE). The application uses many distinct Linux container images. Before each rollout, the team needs visibility into any known operating system (OS) vulnerabilities detected in the new images. Which approach follows Google Cloud’s recommended practices?

- A. Enable automatic scanning with Artifact Analysis, push new images to Artifact Registry, and review only critical OS vulnerability findings before deployment.
- B. Request a scan for each new image through the Container Analysis REST API and review the OS vulnerability findings before deployment.
- C. Enable automatic scanning with Artifact Analysis, push new images to Artifact Registry, and review all reported OS vulnerabilities before deployment.
- D. Run an on-demand scan for each new image using the Google Cloud CLI and review the OS vulnerability findings before deployment.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Enable automatic scanning with Artifact Analysis, push new images to Artifact Registry, and review all reported OS vulnerabilities before deployment.

**Correct Answer**

**C. Enable automatic scanning with Artifact Analysis, push new images to Artifact Registry, and review all reported OS vulnerabilities before deployment.**

**Exam Reasoning Explanation**

Daily releases and a large image inventory call for a scan trigger that applies consistently to every new image. The requirement to identify **any** known OS vulnerabilities also means reviewing findings across severity levels.

**Key Exam Clues**

  * **“Daily updates”** signals a recurring release process.

  * **“Many distinct Linux container images”** favors scanning triggered by image publication.

  * **“Any known operating system (OS) vulnerabilities”** calls for reviewing findings across severity levels.

**Why This Is Correct**

Artifact Analysis automatically scans supported Linux OS packages when a new image is pushed to an Artifact Registry repository with scanning enabled. The team can review the findings for each image digest before deploying it to GKE.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** Automatic scanning fits the release workflow. A critical-only review leaves findings at other severity levels outside the review.

  * **Option B — Incorrect.** The Container Analysis REST API can retrieve vulnerability findings. Initiating a manual scan uses the separate On-Demand Scanning API.

  * **Option D — Technically Possible but Not Best.** The Google Cloud CLI can scan images on demand, which is useful for targeted checks before an image is pushed. Applying that approach to every daily release requires a separate scan request for each image.

**Exam Trap**

Distinguish **detection scope** from **remediation priority**. The team can review all findings and still fix critical issues first.

**Foundation Concept**

Artifact Registry stores the image. Artifact Analysis scans supported packages and associates the vulnerability findings with the image digest. A digest identifies the exact image being considered for deployment.

**Real-World Connection**

A release pipeline pushes its images to Artifact Registry and checks their scan results before rollout. The team can also subscribe to Artifact Analysis events through Pub/Sub to receive notifications about new or updated findings.

**Memory Hook**

Push to Artifact Registry, scan with Artifact Analysis, and review by digest.

**30-Second Exam Takeaway**

For frequent releases with many new images, use automatic scanning on push. When the requirement says **any vulnerability** , review the full set of reported findings.

**Official References**

  * [Google Cloud — Scan packages automatically. ](https://docs.cloud.google.com/artifact-analysis/docs/package-scan-automatic)

  * [Google Cloud — Scan OS packages manually. ](https://docs.cloud.google.com/artifact-analysis/docs/scan-os-on-demand)

  * [Google Cloud — Configure Pub/Sub notifications. ](https://docs.cloud.google.com/artifact-analysis/docs/pub-sub-notifications)

  * [Google Cloud — Professional Cloud Developer Certification Exam Guide. ](https://services.google.com/fh/files/misc/professional_cloud_developer_exam_guide_english.pdf)

</details>

---

### Exam 4 · Q14

A Python application runs in production on Cloud Run. It needs to read and write objects in a Cloud Storage bucket in the same Google Cloud project. Which configuration grants the application access according to the principle of least privilege?

- A. Configure Cloud Run to use a new user-managed service account with the Storage Admin IAM role.
- B. Configure Cloud Run to use a new user-managed service account with the Editor IAM role on the project.
- C. Continue using the default service account assigned to the production Cloud Run revision.
- D. Configure Cloud Run to use a new user-managed service account with a custom IAM role.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Configure Cloud Run to use a new user-managed service account with a custom IAM role.

**Correct Answer**

**D. Configure Cloud Run to use a new user-managed service account with a custom IAM role.**

**Exam Reasoning Explanation**

The application needs object access in one bucket. A dedicated service account identifies the workload, and a bucket-level grant limits where its permissions apply. Of the available choices, a custom role lets you include only the permissions the application needs.

**Key Exam Clues**

  * **“Read and write objects”** identifies the required operations as object-level access.

  * **“A Cloud Storage bucket”** identifies the resource where the role should be granted.

  * **“Least privilege”** requires checking both the permissions in the role and the scope of the grant.

**Why This Is Correct**

Define a custom role with the required object permissions, grant it to the service account on the target bucket, and attach that account to the Cloud Run service. The Python Cloud Storage client can use Application Default Credentials (ADC) to authenticate as the attached service account.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Storage Admin includes object access and bucket administration, such as changing the bucket’s IAM policy. The application needs only object operations.

  * **Option B — Technically Possible but Not Best.** The project-level Editor role grants broad permissions across services and resources beyond the target bucket.

  * **Option C — Incorrect.** Keeping the default service account leaves access dependent on its existing grants. The option provides no targeted permission grant for the application.

**Exam Trap**

A custom role supports least privilege only when its permissions and grant scope are narrowly defined. In practice, Google recommends a predefined role when it already fits the workload’s security requirements.

**Foundation Concept**

The Cloud Run service account is the application’s runtime identity. The IAM role defines what it can do, and the resource where you grant that role defines where it can do it.

**Real-World Connection**

A service that reads objects by name and uploads new objects can use a bucket-level role containing `storage.objects.get` and `storage.objects.create`. If the application later needs to list objects, evaluate that permission as a separate requirement.

**Memory Hook**

Check three things in every IAM grant: the identity, the permissions, and the resource.

**30-Second Exam Takeaway**

For a Cloud Run service accessing one bucket, attach a dedicated service account and grant the narrowest suitable role on that bucket. Choose a custom role when the available predefined roles grant extra permissions.

**Official References**

  * [Google Cloud — Cloud Run service identity. ](https://docs.cloud.google.com/run/docs/securing/service-identity)

  * [Google Cloud — IAM roles for Cloud Storage. ](https://docs.cloud.google.com/storage/docs/access-control/iam-roles)

  * [Google Cloud — IAM permissions for Cloud Storage. ](https://docs.cloud.google.com/storage/docs/access-control/iam-permissions)

  * [Google Cloud — Choose which type of IAM role to use. ](https://docs.cloud.google.com/iam/docs/choose-role-type)

</details>

---

### Exam 4 · Q22

Your team is building the backend for a payroll application’s interactive voice response (IVR) system. Each caller has a unique IVR session, and the IVR system keeps a dedicated gRPC connection to the backend for that session. If the connection drops, the IVR system reconnects, adding a small delay to the call.

Calls last between 1 and 30 minutes and occur mostly during business hours. Volume spikes around known dates, such as paydays, and when major payroll changes occur. Where should you deploy the backend to minimize cost, implementation effort, and operational overhead?

- A. Run the backend on Compute Engine virtual machines.
- B. Deploy the backend to a Google Kubernetes Engine (GKE) Standard cluster.
- C. Deploy the backend as a Cloud Run service.
- D. Implement the backend as a Cloud Run function.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Deploy the backend as a Cloud Run service.

**Correct Answer**

**C. Deploy the backend as a Cloud Run service.**

**Exam Reasoning Explanation**

The backend needs to run a gRPC server, support calls lasting up to 30 minutes, and scale with uneven demand. Cloud Run provides managed container hosting with gRPC support, a configurable request timeout, and autoscaling.

**Key Exam Clues**

  * **“Dedicated gRPC connection”** points to a platform that can host the backend’s gRPC server.

  * **“Between 1 and 30 minutes”** means a stream that stays open for the whole call needs a timeout beyond Cloud Run’s five-minute default.

  * **“Mostly during business hours”** and **“Volume spikes”** favor capacity that grows under load and can scale to zero when idle.

  * **“Reconnects”** means the IVR system can tolerate occasional connection interruptions.

**Why This Is Correct**

Cloud Run supports unary and streaming gRPC. If a gRPC stream stays open for the entire call, enable end-to-end HTTP/2 and configure a request timeout above 30 minutes. Cloud Run allows up to 60 minutes. It can add instances as concurrent requests rise and scale to zero when idle if no minimum instances are configured.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Compute Engine can host the gRPC server. The team would also need to manage VM images, scaling, and traffic distribution.

  * **Option B — Technically Possible but Not Best.** GKE Standard can run and scale the backend. It adds cluster and node pool configuration to a workload that Cloud Run can host directly.

  * **Option D — Different Use Case.** Cloud Run functions use a function entry point for HTTP requests or CloudEvents. The backend needs to run its own gRPC server, which fits the Cloud Run service deployment model.

**Exam Trap**

A gRPC channel can carry multiple RPCs. Cloud Run’s request timeout applies to an individual RPC, so it matters when one stream stays open for the duration of the call.

**Foundation Concept**

Cloud Run scales based in part on concurrent requests. A long-running gRPC stream occupies request capacity while it is active, so concurrent calls matter when sizing the service.

**Real-World Connection**

Load-test with payroll-day concurrency and 30-minute calls. Verify that an interrupted call can resume using its IVR session ID even if the reconnect reaches a different backend instance.

**Memory Hook**

For long gRPC calls on Cloud Run, check HTTP/2, timeout, and concurrency.

**30-Second Exam Takeaway**

Choose a Cloud Run service for a gRPC backend with bursty traffic and low infrastructure overhead. For streaming RPCs, enable HTTP/2 and set the request timeout to cover the longest expected stream.

**Official References**

  * [Google Cloud — Using gRPC with Cloud Run. ](https://docs.cloud.google.com/run/docs/triggering/grpc)

  * [Google Cloud — Configure request timeout for Cloud Run services. ](https://docs.cloud.google.com/run/docs/configuring/request-timeout)

  * [Google Cloud — About instance autoscaling in Cloud Run services. ](https://docs.cloud.google.com/run/docs/about-instance-autoscaling)

  * [Google Cloud — Write Cloud Run functions. ](https://docs.cloud.google.com/run/docs/write-functions)

</details>

---

### Exam 4 · Q23

You are developing an application on Google Cloud that uses an existing MySQL schema. You expect a high volume of reads and writes, and the database will need regular backups and ongoing capacity planning. Your team can handle routine configuration and monitoring but has limited time for database administration. How should you host the database?

- A. Provision a Firestore database and import the application data into it.
- B. Provision a Spanner database and import the existing MySQL schema into it.
- C. Provision a Cloud SQL for MySQL instance and import the existing MySQL schema into it.
- D. Deploy MySQL on Compute Engine from Google Cloud Marketplace and import the schema with a MySQL client.
- E. Provision a Bigtable instance and import the application data into it.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Provision a Cloud SQL for MySQL instance and import the existing MySQL schema into it.

**Correct Answer**

**C. Provision a Cloud SQL for MySQL instance and import the existing MySQL schema into it.**

**Exam Reasoning Explanation**

The existing schema calls for a MySQL-compatible engine. The team’s limited capacity for administration favors a managed service. Cloud SQL for MySQL meets both requirements and lets the team select and adjust instance capacity as demand grows.

**Key Exam Clues**

  * **“Existing MySQL schema”** favors a managed MySQL engine that can import compatible SQL definitions.

  * **“Regular backups”** points to a service with automated backup support.

  * **“Ongoing capacity planning”** and **“limited time for database administration”** distinguish the work the team can own from the maintenance it wants Google Cloud to handle.

**Why This Is Correct**

Cloud SQL for MySQL can import the schema from a compatible SQL dump. Google Cloud handles infrastructure maintenance and database patching, and Cloud SQL supports scheduled backups. The team remains responsible for choosing the instance size, configuring backup settings, and monitoring performance and growth.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** Firestore is a managed document database. Moving the application to Firestore would require remodeling the data into documents and collections and changing how the application queries it.

  * **Option B — Technically Possible but Not Best.** Spanner supports relational workloads at scale, but a MySQL schema needs conversion to a Spanner schema. That adds migration work beyond importing a compatible MySQL dump.

  * **Option D — Technically Possible but Not Best.** A Marketplace deployment can provision MySQL on a VM and preserve the schema. The team would still manage the VM and database, including patching and backup operations.

  * **Option E — Different Use Case.** Bigtable supports high-throughput access using row keys and column families. Adopting it would require redesigning the MySQL schema and the application’s data access patterns.

**Exam Trap**

High read and write volume matters for sizing. The first selection criterion here is compatibility with the existing MySQL schema.

**Foundation Concept**

With managed MySQL, the team still owns workload decisions such as instance sizing and query tuning. The provider handles infrastructure and engine maintenance.

**Real-World Connection**

Import the schema into a Cloud SQL test instance and run a representative mix of reads and writes. Use the observed latency and resource utilization to choose the initial production capacity.

**Memory Hook**

Match the database engine first. Size it for the workload second.

**30-Second Exam Takeaway**

Choose Cloud SQL for MySQL when an application needs to preserve its MySQL schema and reduce database maintenance. Verify capacity under representative load and configure backups for the application’s recovery needs.

**Official References**

  * [Google Cloud — MySQL hosting options on Google Cloud. ](https://docs.cloud.google.com/compute/docs/instances/mysql/discover-mysql)

  * [Google Cloud — Export and import using SQL dump files. ](https://docs.cloud.google.com/sql/docs/mysql/import-export/import-export-sql)

  * [Google Cloud — Spanner migration tool for MySQL schema migration. ](https://docs.cloud.google.com/spanner/docs/use-smt-migrate-mysql-schema)

  * [Google Cloud — Relational and non-relational database options. ](https://cloud.google.com/products/databases)

</details>

---

### Exam 4 · Q24

Your ecommerce application runs behind a global external Application Load Balancer. You want to run a randomized A/B test to measure how a new product recommendation algorithm affects sales. How should you route live traffic during the experiment?

- A. Duplicate incoming requests to the application version that runs the new algorithm.
- B. Route requests to the two application versions based on HTTP header values.
- C. Turn on the feature flag for the new algorithm on one application instance.
- D. Assign traffic weights to the backend services that run the current and new application versions.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Assign traffic weights to the backend services that run the current and new application versions.

**Correct Answer**

**D. Assign traffic weights to the backend services that run the current and new application versions.**

**Exam Reasoning Explanation**

The experiment needs shoppers to see both versions across live traffic so their purchasing behavior can be compared. Weighted traffic splitting gives each backend version a configured share of matching traffic and serves the selected version’s response to the shopper.

**Key Exam Clues**

  * **“Randomized A/B test”** calls for allocating traffic between a control and a treatment.

  * **“Affects sales”** requires shoppers to see the recommendations served by their assigned version.

**Why This Is Correct**

Configure `weightedBackendServices` in the load balancer’s URL map. Point one backend service to the current version and the other to the new version. Each backend’s target share is its weight divided by the sum of both weights. Equal weights target an even traffic split.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** Mirroring sends a copy of a request to the new version. The shopper sees the response from the primary backend, so the mirrored recommendations cannot influence that shopper’s purchase.

  * **Option B — Technically Possible but Not Best.** Header-based routing can send requests to a version after another component assigns an experiment group. A header match alone routes by an existing value and provides no random assignment.

  * **Option C — Technically Possible but Not Best.** An instance-level flag exposes the feature to traffic that happens to reach that instance. It gives you no explicit control over the share of traffic assigned to each version.

**Exam Trap**

Both splitting and mirroring send production traffic to the new version. Splitting lets that version’s response reach shoppers, which is necessary to measure its effect on sales.

**Foundation Concept**

A URL map’s route rules determine which requests match. Backend weights determine how matching traffic is distributed across versions.

**Real-World Connection**

Record which recommendation variant each shopper saw and use that data to compare purchase conversion. If the experiment spans several requests, preserve the shopper’s assignment so the same person sees a consistent variant.

**Memory Hook**

Weights divide live traffic. Mirroring copies it.

**30-Second Exam Takeaway**

Use weighted backend routing when customers need to see different versions in a controlled traffic split. Use mirroring when you want to observe how a new backend handles live requests while shoppers continue to see the primary backend’s response.

**Official References**

  * [Google Cloud — Traffic management overview for global external Application Load Balancers. ](https://docs.cloud.google.com/load-balancing/docs/https/traffic-management-global)

  * [Google Cloud — Set up traffic management for global external Application Load Balancers. ](https://docs.cloud.google.com/load-balancing/docs/https/setting-up-global-traffic-mgmt)

  * [**Google Cloud — URL maps REST reference.**](https://docs.cloud.google.com/compute/docs/reference/rest/v1/urlMaps)

</details>

---

### Exam 4 · Q25

A web application uploads logs daily to a Cloud Storage bucket. Authorized users frequently review logs from the first 14 days for critical events. After that, an external auditor reviews the logs once a year. The logs must be retained for at least seven years. Which two actions meet the retention requirement and minimize storage costs? **(Choose two.)**

- A. Issue JSON Web Tokens (JWTs) to users who need to read logs stored in Coldline.
- B. Configure an Object Lifecycle Management rule to transition log objects to Coldline after their first 14 days.
- C. Configure an Object Lifecycle Management rule to transition log objects to Nearline after their first 14 days.
- D. Run a scheduled job that changes the storage class of log objects to Coldline after their first 14 days.
- E. Set a bucket retention policy of at least seven years and lock it with Bucket Lock.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Configure an Object Lifecycle Management rule to transition log objects to Coldline after their first 14 days. **|** E. Set a bucket retention policy of at least seven years and lock it with Bucket Lock.

**Correct Answer**

**B. Configure an Object Lifecycle Management rule to transition log objects to Coldline after their first 14 days.**

**E. Set a bucket retention policy of at least seven years and lock it with Bucket Lock.**

**Exam Reasoning Explanation**

The requirements call for two controls. An age-based lifecycle rule reduces storage costs after frequent review ends. A locked retention policy enforces the minimum time the logs must be kept.

**Key Exam Clues**

  * **“First 14 days”** sets the age threshold for the storage-class transition.

  * **“Once a year”** favors Coldline over Nearline among the listed classes.

  * **“At least seven years”** requires a retention policy that prevents early deletion or replacement.

**Why This Is Correct**

  * **Option B:** Use the `SetStorageClass` lifecycle action with an `age` condition of 14 days. Cloud Storage applies the transition automatically when objects become eligible. Coldline trades higher access charges for lower at-rest storage costs, which fits the annual review pattern.

  * **Option E:** The retention policy prevents objects from being deleted or replaced before they reach the required age. Bucket Lock makes that minimum permanent by preventing the policy from being shortened or removed.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** A JWT can participate in authentication, but issuing one alone grants no permission to read the logs and addresses neither storage cost nor retention. Cloud Storage access can be granted through IAM.

  * **Option C — Technically Possible but Not Best.** Nearline supports automatic transitions, but it has higher at-rest storage costs than Coldline. The annual review pattern favors Coldline’s lower storage rate.

  * **Option D — Technically Possible but Not Best.** A scheduled job can perform the transition, but it requires custom code and ongoing maintenance. Cloud Storage can apply the same age-based rule directly.

**Exam Trap**

The 14-day threshold determines when the **storage class changes**. The seven-year threshold determines when the object becomes **eligible for deletion**. A class transition can happen while the retention policy remains in effect.

**Foundation Concept**

Object Lifecycle Management controls how Cloud Storage handles objects as they age. A retention policy controls how long each object must be kept. Locking the policy is irreversible.

**Real-World Connection**

Upload new log files as Standard storage for frequent review, transition them to Coldline after two weeks, and grant the auditor read access to the logs needed for the annual review.

**Memory Hook**

Lifecycle rules move objects between classes. Retention policies keep them.

**30-Second Exam Takeaway**

Use an age-based lifecycle rule when access becomes infrequent, and use a locked bucket retention policy when the minimum retention period must be enforced. Evaluate access permissions separately.

**Official References**

  * [Google Cloud — Bucket Lock and retention policies. ](https://docs.cloud.google.com/storage/docs/bucket-lock)

  * [Google Cloud — Object Lifecycle Management. ](https://docs.cloud.google.com/storage/docs/lifecycle)

  * [**Google Cloud — Cloud Storage classes.**](https://docs.cloud.google.com/storage/docs/storage-classes)

  * [**Google Cloud — Identity and Access Management for Cloud Storage.**](https://docs.cloud.google.com/storage/docs/access-control/iam)

</details>

---

### Exam 4 · Q29

You develop an application at a financial institution and use Cloud Shell to administer Google Cloud resources. The application reads and writes sensitive user files on an ephemeral disk. A new regulation prohibits storing those files on ephemeral media. The replacement must retain the files during extended Cloud Shell inactivity and preserve the application’s existing filesystem access with minimal code changes. Where should you store the data?

- A. Store the files on a Persistent Disk volume attached to a Compute Engine VM.
- B. Store the user data in BigQuery tables.
- C. Store the files in the Cloud Shell home directory and start a session at least once every 120 days.
- D. Store the files as objects in a Cloud Storage bucket.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Store the files on a Persistent Disk volume attached to a Compute Engine VM.

**Correct Answer**

**A. Store the files on a Persistent Disk volume attached to a Compute Engine VM.**

**Exam Reasoning Explanation**

The application already uses regular file reads and writes. A mounted Persistent Disk preserves that access pattern and retains data independently of Cloud Shell sessions.

**Key Exam Clues**

  * **“Ephemeral disk”** identifies the storage lifecycle that must change.

  * **“Extended Cloud Shell inactivity”** rules out relying on a developer to keep the storage active.

  * **“Existing filesystem access”** favors a mounted disk that supports the application’s current file operations.

**Why This Is Correct**

Persistent Disk provides durable block storage that a Compute Engine VM can mount as a filesystem. Mount it at the application’s existing data path, or update that path in configuration. The application can continue using its existing file operations.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Different Use Case.** BigQuery stores data in tables for analytics. Using it would require changing the application from filesystem access to table operations.

  * **Option C — Violates Requirement.** The Cloud Shell home directory persists between sessions, but Google deletes it after 120 days without Cloud Shell access. Data retention would depend on someone starting a session.

  * **Option D — Technically Possible but Not Best.** Cloud Storage provides durable object storage. Cloud Storage FUSE can expose a bucket through a filesystem interface, but it has different semantics, including limitations on file locking and patching. A mounted disk preserves ordinary filesystem behavior more directly.

**Exam Trap**

The revised item makes retention during Cloud Shell inactivity explicit because the Cloud Shell home disk is persistent between sessions. Its 120-day inactivity rule is what makes it unsuitable here.

**Foundation Concept**

Block storage can back a filesystem with the file operations the application already uses. Object storage exposes objects, and an analytics warehouse exposes tables.

**Real-World Connection**

Mount the Persistent Disk as a separate data volume at the existing application path. If the VM is later replaced, retain the volume and attach it to the replacement VM.

**Memory Hook**

Keep the file operations. Change the disk lifecycle.

**30-Second Exam Takeaway**

When a VM workload needs durable storage and must preserve ordinary filesystem behavior, use a mounted persistent data disk. Check retention rules separately when evaluating storage tied to a developer environment.

**Official References**

  * [Google Cloud — Persistent Disk. ](https://docs.cloud.google.com/compute/docs/disks/persistent-disks)

[Google Cloud — Cloud Shell quotas and limits. ](https://docs.cloud.google.com/shell/docs/quotas-limits)

  * [**Google Cloud — Cloud Storage FUSE and filesystem semantics.**](https://docs.cloud.google.com/storage/docs/cloud-storage-fuse/overview)

  * [Google Cloud — BigQuery overview. ](https://docs.cloud.google.com/bigquery/docs/introduction)

</details>

---

### Exam 4 · Q30

Your team is creating a build pipeline for an application that will run on Google Kubernetes Engine (GKE). The cluster must reject application images that were built outside the approved pipeline. Which combination of Google Cloud services should you use?

- A. Cloud Build, Artifact Registry, and Binary Authorization
- B. Cloud Build, Cloud Storage, and Binary Authorization
- C. Cloud Deploy, Cloud Storage, and Google Cloud Armor
- D. Cloud Deploy, Artifact Registry, and Google Cloud Armor

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Cloud Build, Artifact Registry, and Binary Authorization

**Correct Answer**

**A. Cloud Build, Artifact Registry, and Binary Authorization**

**Exam Reasoning Explanation**

The pipeline needs to build the image, publish it to a container registry, and prove that the approved pipeline produced it. GKE must enforce that proof when a workload is deployed. The three services cover those steps.

**Key Exam Clues**

  * **“Build pipeline”** points to Cloud Build for producing the container image.

  * **“Reject application images”** calls for enforcement at deployment time.

  * **“Outside the approved pipeline”** means the policy must verify which pipeline approved the image.

**Why This Is Correct**

Use Cloud Build to build and publish the image to Artifact Registry. Have the approved pipeline create a signed attestation for the image digest. Configure Binary Authorization on GKE to require that pipeline’s attestation before admitting the image.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Incorrect.** Cloud Build and Binary Authorization provide the build and enforcement capabilities. Cloud Storage can hold build files or exported archives, but it does not provide the Docker or OCI registry endpoint that GKE uses to pull images.

  * **Option C — Incorrect.** Cloud Deploy orchestrates releases, Cloud Storage stores objects, and Google Cloud Armor protects application traffic. This combination lacks both a container registry and an image admission control.

  * **Option D — Incorrect.** Artifact Registry stores the images and Cloud Deploy can roll them out. Google Cloud Armor filters network and application traffic. It does not verify image attestations at deployment time.

**Exam Trap**

A registry location tells GKE where to pull an image. A signed attestation tied to the image digest provides evidence that the image passed through the approved pipeline.

**Foundation Concept**

An attestation is a signed statement about a specific image digest. Binary Authorization checks the attestation against the cluster’s policy before allowing the image to deploy.

**Real-World Connection**

Use a dedicated attestor for the approved pipeline and restrict signing permission to its build identity. Verify the policy by checking that GKE admits an attested image and rejects an unattested one.

**Memory Hook**

Cloud Build builds it. Artifact Registry stores it. Binary Authorization decides if it can run.

**30-Second Exam Takeaway**

For trusted builds on GKE, publish images to Artifact Registry, attest the approved image digests, and enforce the attestation requirement with Binary Authorization.

**Official References**

  * [**Google Cloud — Create a Binary Authorization attestation in a Cloud Build pipeline.**](https://docs.cloud.google.com/binary-authorization/docs/cloud-build)

  * [Google Cloud — Binary Authorization overview. ](https://docs.cloud.google.com/binary-authorization/docs/overview)

  * [Google Cloud — Cloud Deploy overview. ](https://docs.cloud.google.com/deploy/docs/overview)

  * [Google Cloud — Cloud Armor overview. ](https://docs.cloud.google.com/armor/docs/cloud-armor-overvie)

</details>

---

### Exam 4 · Q31

Customers provide encryption keys through your application, and Cloud Storage uses those keys to encrypt the uploaded objects. When the application tries to download an object’s contents through the Cloud Storage JSON API, it receives an HTTP 4xx response. Which request detail could cause this error?

- A. The request specifies `AES256`, the algorithm used to encrypt the object.
- B. The request includes the original customer-supplied key in Base64 format.
- C. The request omits the Base64-encoded SHA-256 hash of the customer-supplied key.
- D. The request includes the correct SHA-256 hash of the customer-supplied key in Base64 format.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. The request omits the Base64-encoded SHA-256 hash of the customer-supplied key.

**Correct Answer**

**C. The request omits the Base64-encoded SHA-256 hash of the customer-supplied key.**

**Exam Reasoning Explanation**

A direct JSON API request to download an object encrypted with a customer-supplied key needs both the original key and its SHA-256 hash. Providing the key alone leaves the encryption headers incomplete.

**Key Exam Clues**

  * **“Customers provide encryption keys”** identifies customer-supplied encryption keys (CSEKs).

  * **“Download an object’s contents”** requires Cloud Storage to decrypt the object.

  * **“Cloud Storage JSON API”** points to the encryption headers the application must supply.

**Why This Is Correct**

Cloud Storage expects three encryption headers for this request:

  * `x-goog-encryption-algorithm` carries `AES256`.

  * `x-goog-encryption-key` carries the Base64-encoded AES-256 key.

  * `x-goog-encryption-key-sha256` carries the Base64-encoded SHA-256 hash of that key.

A missing hash can produce the error reason `customerEncryptionKeySha256IsInvalid`.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** `AES256` is the required algorithm header value.

  * **Option B — Incorrect.** The original key in Base64 format is the required value for `x-goog-encryption-key`.

  * **Option D — Incorrect.** The matching hash in Base64 format is the required value for `x-goog-encryption-key-sha256`.

**Exam Trap**

The key and its hash belong in separate headers. Base64 represents the key bytes as text, while SHA-256 produces a digest of those bytes.

**Foundation Concept**

Cloud Storage records the key’s hash in the object metadata. The application supplies the original key to decrypt the object and the matching hash to complete the request.

**Real-World Connection**

When troubleshooting failed downloads, log the API error reason and verify that the request builder sets all three headers. Keep the key and its hash out of application logs.

**Memory Hook**

CSEK download headers carry the algorithm, the key, and the key’s hash.

**30-Second Exam Takeaway**

For a direct JSON API download of a CSEK-encrypted object, send `AES256`, the Base64-encoded original key, and its Base64-encoded SHA-256 hash.

**Official References**

  * [**Google Cloud — Customer-supplied encryption keys.**](https://docs.cloud.google.com/storage/docs/encryption/customer-supplied-keys)

  * [Google Cloud — Cloud Storage JSON API Objects: get. ](https://docs.cloud.google.com/storage/docs/json_api/v1/objects/get)

  * [Google Cloud — Cloud Storage JSON API status and error codes. ](https://docs.cloud.google.com/storage/docs/json_api/v1/status-codes)

</details>

---

### Exam 4 · Q36

Several teams develop microservices in a single namespace on a large Google Kubernetes Engine (GKE) cluster. Your organization is onboarding more teams and needs to separate their development environments, restrict access to each team’s resources, and prevent any team from consuming a disproportionate share of cluster capacity. Which approach follows Google Cloud’s recommendations while minimizing cost?

- A. Create a namespace for each deployment environment in the existing cluster and apply quotas to each environment’s namespace.
- B. Create a namespace for each team in the existing cluster and apply resource quotas to each team’s namespace.
- C. Provision a dedicated GKE cluster for each team.
- D. Keep the shared namespace, add separate Kubernetes RBAC bindings for each team, and apply resource quotas to the shared namespace.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Create a namespace for each team in the existing cluster and apply resource quotas to each team’s namespace.

**Correct Answer**

**B. Create a namespace for each team in the existing cluster and apply resource quotas to each team’s namespace.**

**Exam Reasoning Explanation**

The team is the unit that needs separate access and resource limits. A namespace per team gives administrators a place to enforce both. The teams can continue sharing one cluster and its capacity.

**Key Exam Clues**

  * **“Onboarding more teams”** points to a repeatable setup for each team.

  * **“Restrict access to each team’s resources”** calls for namespace-scoped authorization.

  * **“Prevent any team from consuming a disproportionate share”** calls for quotas scoped to the team.

  * **“Minimizing cost”** favors reusing the existing cluster.

**Why This Is Correct**

Give each team its own namespace. Apply a `ResourceQuota` to cap aggregate CPU and memory requests and, where needed, object counts such as the number of Pods. Use namespace-scoped `RoleBinding` objects to grant each team access to its own resources.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** Environment-level namespaces separate stages such as development and testing. Teams within the same stage still share a namespace and its quota.

  * **Option C — Technically Possible but Not Best.** Dedicated clusters provide stronger isolation. They also add per-cluster costs and operational overhead beyond what this shared development setup requires.

  * **Option D — Technically Possible but Not Best.** Separate RBAC bindings can grant different permissions, but a `ResourceQuota` caps usage across the namespace. The teams would still share one resource budget.

**Exam Trap**

RBAC answers **who can act**. A quota answers **how much can be allocated**. Separate RBAC bindings inside one namespace do not create separate resource budgets.

**Foundation Concept**

A namespace provides a logical scope for policies. RBAC enforces API access, `ResourceQuota` limits aggregate allocations, and NetworkPolicy can restrict traffic between workloads.

**Real-World Connection**

Give the catalog and checkout teams separate namespaces. Bind each team’s developer group to its namespace and set its CPU and memory quotas according to expected workload size.

**Memory Hook**

One namespace per team. Scope access and quota to that namespace.

**30-Second Exam Takeaway**

For internal teams sharing a GKE cluster, use per-team namespaces with scoped RBAC and resource quotas. This gives each team its own access scope and resource budget while preserving shared capacity.

**Official References**

  * [Google Cloud — Best practices for enterprise multi-tenancy in GKE. ](https://docs.cloud.google.com/kubernetes-engine/docs/best-practices/enterprise-multitenancy)

  * [Google Cloud — Best practices for GKE RBAC. ](https://docs.cloud.google.com/kubernetes-engine/docs/best-practices/rbac)

  * [Kubernetes — Resource Quotas. ](https://kubernetes.io/docs/concepts/policy/resource-quotas/)

  * [Kubernetes — Multi-tenancy and isolation trade-offs. ](https://kubernetes.io/docs/concepts/security/multi-tenancy/)

</details>

---

### Exam 4 · Q38

You need to deploy a Cloud Run function in Project A. The function must save each result as a new object in a Cloud Storage bucket owned by Project B. Which runtime identity and IAM configuration follows the principle of least privilege?

- A. Identify Project B’s default App Engine service account, attach it to the function in Project A, and grant it `roles/storage.objectCreator` on the bucket in Project B.
- B. Create a user-managed service account in Project B, attach it to the function in Project A, and grant it `roles/storage.objectCreator` on the bucket in Project B.
- C. Create a user-managed service account in Project A, attach it to the function in Project A, and grant it `roles/storage.objectCreator` on the bucket in Project B.
- D. Identify Project A’s default App Engine service account, attach it to the function in Project A, and grant it `roles/storage.objectCreator` on the bucket in Project B.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Create a user-managed service account in Project A, attach it to the function in Project A, and grant it `roles/storage.objectCreator` on the bucket in Project B.

**Correct Answer**

**C. Create a user-managed service account in Project A, attach it to the function in Project A, and grant it**`**roles/storage.objectCreator**`**on the bucket in Project B.**

**Exam Reasoning Explanation**

The function needs its own runtime identity and permission to create objects in one bucket. A dedicated service account in Project A gives it that identity. Project B can grant that account access directly on the bucket.

**Key Exam Clues**

  * **“Cloud Run function in Project A”** identifies where to attach the runtime identity.

  * **“Save each result as a new object”** calls for `roles/storage.objectCreator`.

  * **“A Cloud Storage bucket owned by Project B”** identifies the resource where the IAM binding belongs.

**Why This Is Correct**

Deploy the function with the dedicated service account as its runtime identity. The Cloud Storage client library can use Application Default Credentials to authenticate as that account. The bucket-level Storage Object Creator role permits new uploads and leaves reading, deleting, and overwriting objects outside the grant.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** This combines cross-project service account attachment, which requires additional IAM and organization policy configuration, with a default identity that other workloads in Project B may use.

  * **Option B — Technically Possible but Not Best.** A dedicated service account is appropriate, but attaching an account from Project B to a function in Project A requires additional delegation. The bucket grant alone covers the required cross-project access when the account resides in Project A.

  * **Option D — Technically Possible but Not Best.** The bucket grant would also apply to any other workload using Project A’s default App Engine service account. A dedicated identity confines the grant to this function.

**Exam Trap**

Cross-project **resource access** and cross-project **service account attachment** are separate operations. Here, only the bucket access needs to cross projects.

**Foundation Concept**

The service account identifies the caller. The bucket’s IAM policy determines what that caller can do, even when the identity belongs to a different project.

**Real-World Connection**

Use a unique object name for each result so the function can write its outputs using creation permissions alone.

**Memory Hook**

Attach the identity in Project A. Grant object creation on the bucket in Project B.

**30-Second Exam Takeaway**

For a function writing new objects across projects, attach a dedicated service account from the function’s project and grant Storage Object Creator on the destination bucket.

**Official References**

  * [Google Cloud — Cloud Run service identity and Application Default Credentials. ](https://docs.cloud.google.com/run/docs/securing/service-identity)

  * [Google Cloud — Configure service identity and cross-project attachment. ](https://docs.cloud.google.com/run/docs/configuring/services/service-identity)

  * [**Google Cloud — IAM roles for Cloud Storage.**](https://docs.cloud.google.com/storage/docs/access-control/iam-roles)

  * [Google Cloud — Best practices for using service accounts securely. ](https://docs.cloud.google.com/iam/docs/best-practices-service-accounts)

</details>

---

### Exam 4 · Q41

An application running on Google Kubernetes Engine (GKE) calls a legacy REST service deployed in two GKE clusters in different regions. The service must remain reachable if one region’s backends become unhealthy. Health checks must use a port separate from the REST serving port. Which two actions should you take? **(Choose two.)**

- A. Connect the application to the REST service through an Envoy sidecar configured by Cloud Service Mesh.
- B. Allow traffic from the client application Pods to reach the backend health-check port.
- C. Allow traffic from Google Cloud’s centralized health-check probers to reach the backend health-check port.
- D. Connect the application to the REST service using Cloud Service Mesh’s proxyless gRPC mode.
- E. Allow traffic from the client-side Envoy proxies to reach the backend health-check port.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Connect the application to the REST service through an Envoy sidecar configured by Cloud Service Mesh. **|** C. Allow traffic from Google Cloud’s centralized health-check probers to reach the backend health-check port.

**Correct Answer**

**A. Connect the application to the REST service through an Envoy sidecar configured by Cloud Service Mesh.**

**C. Allow traffic from Google Cloud’s centralized health-check probers to reach the backend health-check port.**

**Exam Reasoning Explanation**

The REST client needs HTTP routing to healthy backends across regions. The backend also needs a firewall rule that allows Google Cloud’s health-check probes to reach its dedicated port. These are separate traffic paths.

**Key Exam Clues**

  * **“Legacy REST service”** points to HTTP routing through Envoy.

  * **“Two GKE clusters in different regions”** calls for routing that can use healthy endpoints in either region.

  * **“A port separate from the REST serving port”** means the health check and firewall rule must use that dedicated port.

**Why This Is Correct**

  * **Option A:** Cloud Service Mesh configures the Envoy sidecar to route HTTP requests to healthy backends. Register the service endpoints from both GKE regions so the mesh can route traffic to the healthy region if the other becomes unavailable.

  * **Option C:** For GKE backends registered as zonal network endpoint groups, Google Cloud’s centralized probers send backend health checks. Configure the health check to use the dedicated port and allow the documented prober source ranges to reach it.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Incorrect.** The client Pods originate application requests. A firewall rule scoped to those Pods would omit the centralized health-check probers.

  * **Option D — Incorrect.** Proxyless mode uses compatible gRPC clients that receive routing configuration directly. The legacy backend exposes a REST interface.

  * **Option E — Incorrect.** Envoy forwards REST traffic in this setup. Google Cloud’s centralized probers send the backend health checks for these GKE endpoints.

**Exam Trap**

Cloud Service Mesh configures routing, Envoy forwards application requests, and Google Cloud’s probers check backend health. Use the prober’s source ranges when configuring the health-check firewall rule.

**Foundation Concept**

The serving port carries application requests. A separate health-check port gives the platform an independent endpoint for deciding whether a backend should receive traffic.

**Real-World Connection**

Verify that both regions’ endpoints pass the configured health check. In a controlled test, make one region’s health endpoint fail and confirm that requests shift to the healthy region.

**Memory Hook**

Envoy routes REST traffic. Google’s probers check GKE backend health.

**30-Second Exam Takeaway**

Use Cloud Service Mesh with an Envoy sidecar for resilient REST routing across GKE regions. Allow Google Cloud’s centralized probers to reach the dedicated health-check port on the backends.

**Official References**

  * [Google Cloud — Set up Envoy proxies with HTTP services. ](https://docs.cloud.google.com/service-mesh/docs/service-routing/set-up-envoy-http-mesh)

  * [Google Cloud — Set up GKE Pods using automatic Envoy injection. ](https://docs.cloud.google.com/service-mesh/legacy/load-balancing-apis/set-up-gke-pods-auto)

  * [**Google Cloud — Health checks and probe source ranges.**](https://docs.cloud.google.com/load-balancing/docs/health-check-concepts)

  * [**Google Cloud — Cloud Service Mesh with proxyless gRPC.**](https://docs.cloud.google.com/service-mesh/docs/service-routing/proxyless-overview)

</details>

---

### Exam 4 · Q42

You are deploying an internet-facing microservices application to Google Kubernetes Engine (GKE). You need to release new container images without downtime and use A/B testing to validate each release with a subset of production users before exposing it more broadly. Which approach should you use?

- A. Enable Cloud Service Mesh on the GKE cluster. Run the stable and new versions in separate Deployments with distinct version labels. Configure an Istio routing rule to send a small percentage of production traffic to the new version.
- B. Perform a rolling update that gradually replaces existing Pods with Pods running the new image. Evaluate the new version during the rollout and roll back if issues appear.
- C. Have the CI/CD pipeline update the image in the existing Deployment manifest. Apply the manifest to replace the Pods, compare the release with the previous version, and roll back if issues appear.
- D. Create a second namespace with its own Deployment and replica count. Deploy the new images there, then switch the production Ingress to the new release.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Enable Cloud Service Mesh on the GKE cluster. Run the stable and new versions in separate Deployments with distinct version labels. Configure an Istio routing rule to send a small percentage of production traffic to the new version.

**Correct Answer**

**A. Enable Cloud Service Mesh on the GKE cluster. Run the stable and new versions in separate Deployments with distinct version labels. Configure an Istio routing rule to send a small percentage of production traffic to the new version.**

**Exam Reasoning Explanation**

The stable version must continue serving while a limited share of live traffic reaches the new release. Separate Deployments keep both versions available, and weighted routing lets the team control exposure independently of Pod replacement.

**Key Exam Clues**

  * **“Without downtime”** favors keeping healthy stable replicas available while the new release starts.

  * **“A/B testing”** requires both versions to serve traffic during the comparison.

  * **“A subset of production users”** calls for deliberate control over which traffic reaches the new version.

**Why This Is Correct**

Use an Istio `DestinationRule` to define subsets based on the version labels. Then use a `VirtualService` at the ingress gateway to weight traffic between the stable and new subsets. Start sending traffic to the new subset after its Pods are ready. If validation fails, route traffic back to the still-running stable subset.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Technically Possible but Not Best.** A rolling update can preserve availability while replacing Pods. The traffic mix changes as the replica counts change, so it does not give the experiment an explicit traffic split.

  * **Option C — Technically Possible but Not Best.** Applying an updated manifest releases the new image through the existing Deployment. This workflow provides no separate routing rule to keep a controlled share of live traffic on each version.

  * **Option D — Violates Requirement.** A second namespace lets both versions run in parallel. The proposed Ingress cutover sends production traffic to the new release all at once, skipping validation with a subset.

**Exam Trap**

Rolling updates control **how Pods are replaced**. Weighted routing controls **how much traffic each version receives**. A gradual replacement can keep the service available while still lacking the traffic control needed for an A/B test.

**Foundation Concept**

Routing weights allocate a share of matching **requests**. If a test requires each shopper to see the same variant across visits, use a stable cohort assignment and route on that assignment.

**Real-World Connection**

Start with 5% of production requests going to the new version. Compare error rates and latency by version before increasing the weight. If the release regresses, restore the stable version’s weight to 100%.

**Memory Hook**

Keep both versions running. Use routing weights to control exposure.

**30-Second Exam Takeaway**

For live validation on GKE, deploy the versions side by side and use Cloud Service Mesh to route a controlled share of traffic to the new release. Keep the stable version available so rollback is a routing change.

**Official References**

  * [Google Cloud — Cloud Service Mesh canary deployments. ](https://docs.cloud.google.com/service-mesh/docs/tutorials/canary-deployment)

  * [Istio — VirtualService subsets and weighted routing. ](https://istio.io/latest/docs/reference/config/networking/virtual-service/)

  * [Kubernetes — Deployments and rolling updates. ](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

</details>

---

### Exam 4 · Q47

Your Cloud Build pipeline pulls code from a source repository, builds a container image, and pushes the image to Artifact Registry. You need to add vulnerability scanning and make the findings available to a deployment pipeline running in Google Cloud. You want to minimize changes that could disrupt other teams’ workflows. What should you do?

- A. Push a copy of each built image to Docker Hub and use Docker Hub’s scanning capabilities to check it for vulnerabilities.
- B. Connect Artifact Registry to your Aqua Security instance and configure Aqua to scan the built images.
- C. Enable Binary Authorization and configure it to require an attestation that the image contains no vulnerabilities.
- D. Enable the Container Scanning API for the Artifact Registry project so Artifact Analysis scans newly pushed images. Have the deployment pipeline retrieve the findings for the image it will deploy.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Enable the Container Scanning API for the Artifact Registry project so Artifact Analysis scans newly pushed images. Have the deployment pipeline retrieve the findings for the image it will deploy.

**Correct Answer**

**D. Enable the Container Scanning API for the Artifact Registry project so Artifact Analysis scans newly pushed images. Have the deployment pipeline retrieve the findings for the image it will deploy.**

**Exam Reasoning Explanation**

The pipeline already pushes images to Artifact Registry. That push can trigger Artifact Analysis automatically, and the deployment pipeline can retrieve the findings through the Container Analysis API. This preserves the existing build and publish workflow.

**Key Exam Clues**

  * “Pushes the image to Artifact Registry” identifies the existing action that can trigger the scan.

  * “Make the findings available to a deployment pipeline” calls for results that automation can query.

  * “Minimize changes that could disrupt other teams’ workflows” favors scanning images in the existing registry.

**Why This Is Correct**

After a new image is pushed to a repository with scanning enabled, Artifact Analysis scans it and records any findings as vulnerability occurrences. The deployment pipeline can check that the initial scan completed successfully, then query the findings for the exact image digest it plans to deploy.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Docker Hub can analyze images through Docker Scout. This approach adds a second image push and requires the deployment pipeline to retrieve findings from another platform.

  * **Option B — Technically Possible but Not Best.** Aqua can scan images in Artifact Registry. The pipeline would need an additional integration to consume Aqua’s findings.

  * **Option C — Different Use Case.** Binary Authorization verifies attestations at deployment. A scanner must produce the vulnerability findings before an attestation can represent the outcome.

**Exam Trap**

A successful push can trigger a scan while the results are still pending. Check scan status before treating an empty findings list as a completed scan with no findings.

**Foundation Concept**

An image digest identifies a specific image. Querying vulnerability occurrences by digest ties the findings to the exact artifact the deployment will use.

**Real-World Connection**

A deployment pipeline can surface high-severity findings for a release candidate as soon as its scan completes, while teams continue publishing images to the same registry.

**Memory Hook**

Push the image. Check the scan. Read findings by digest.

**30-Second Exam Takeaway**

For images already pushed to Artifact Registry, enable automatic scanning with the Container Scanning API. Let Artifact Analysis generate the findings, then have the deployment pipeline retrieve them for the image being released.

**Official References**

  * [Artifact Analysis automatic image scanning and retrieval of scan status and findings. ](https://docs.cloud.google.com/artifact-analysis/docs/scan-os-automatically)

  * [Binary Authorization attestations and deploy-time verification. ](https://docs.cloud.google.com/binary-authorization/docs/attestations)

  * [Docker Hub image analysis with Docker Scout. ](https://docs.docker.com/docker-hub/repos/manage/vulnerability-scanning/)

  * [Aqua Security’s Google Artifact Registry integration. ](https://www.aquasec.com/integrations/)

</details>

---

### Exam 4 · Q51

Your global ecommerce site runs on Cloud Run. The design team has created a new color scheme, and you need to determine whether it increases sales. You want to test the change using live production traffic. How should you design the study?

- A. Use a global external Application Load Balancer to mirror production requests to the new version. Compare sales recorded by the original and mirrored versions.
- B. Use a global external Application Load Balancer to direct predetermined shares of live traffic to the original and new color schemes during the same test period. Compare sales outcomes between the groups for statistical significance.
- C. Use a feature flag to show the new color scheme to half of users. Monitor sales for that group to see whether they rise during the test.
- D. Keep all live traffic on the original color scheme while testing the new deployment. Then switch all traffic to the new color scheme and compare sales before and after the switch.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Use a global external Application Load Balancer to direct predetermined shares of live traffic to the original and new color schemes during the same test period. Compare sales outcomes between the groups for statistical significance.

**Correct Answer**

**B. Use a global external Application Load Balancer to direct predetermined shares of live traffic to the original and new color schemes during the same test period. Compare sales outcomes between the groups for statistical significance.**

**Exam Reasoning Explanation**

A concurrent A/B test exposes one group to the original design and another to the new design. Both groups shop during the same period, which helps account for shared influences such as promotions, holidays, and changes in traffic.

**Key Exam Clues**

  * “Determine whether it increases sales” calls for measuring the effect of the design change.

  * “New color scheme” identifies the single change being tested.

  * “Live production traffic” means real shoppers must see both variants and generate measurable outcomes.

**Why This Is Correct**

The global external Application Load Balancer supports weighted traffic splitting between backend services. For a sales experiment, randomly assign shoppers and keep each shopper’s variant consistent through checkout. For example, save the assignment in a cookie and use a URL map rule to route subsequent requests. Choose a primary metric such as **revenue per assigned shopper** , then compare that metric between groups.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** Mirroring copies requests for shadow testing. Shoppers see the original response, so mirrored traffic cannot measure their reaction to the new design. The load balancer also excludes serverless NEGs from request mirroring.

  * **Option C — Technically Possible but Not Best.** A feature flag can support a valid A/B test when it assigns users consistently and the study compares both groups. The proposed setup monitors sales only for the group that sees the new design.

  * **Option D — Different Use Case.** Switching all traffic is a cutover. A before-and-after sales comparison can reflect changes in promotions, seasonality, or the mix of shoppers.

**Exam Trap**

A percentage split allocates traffic. A shopper-level experiment also needs stable assignment. If a shopper sees both designs before purchasing, it becomes harder to attribute the sale to either variant.

**Foundation Concept**

The original design is the **control** , and the new design is the **treatment**. Random assignment helps make the groups comparable. Statistical analysis estimates the size of the sales difference and its uncertainty.

**Real-World Connection**

Track variant assignment through checkout and measure revenue per assigned shopper, including shoppers who buy nothing. This keeps the comparison meaningful even if the groups receive different amounts of traffic.

**Memory Hook**

Same period, stable groups, one sales metric.

**30-Second Exam Takeaway**

Show both designs to randomly assigned production shoppers at the same time. Keep variant assignments stable and compare a predefined sales metric across the two groups.

**Official References**

  * [Global external Application Load Balancer traffic splitting, cookie matching, and mirroring limitations. ](https://docs.cloud.google.com/load-balancing/docs/https/traffic-management-global)

  * [Global external Application Load Balancer configuration for Cloud Run services. ](https://docs.cloud.google.com/run/docs/multiple-regions)

  * [A/B experiment metrics, baseline comparisons, and statistical significance.](https://firebase.google.com/docs/ab-testing/ab-concepts)

</details>

---

### Exam 4 · Q52

Your application uses Cloud Run services and Cloud Run functions. Each feature release can add more services or functions. Callers currently get their dependencies’ URLs from environment variables, which are becoming difficult to maintain. You need a scalable way for callers to discover endpoints at runtime. What should you do?

- A. Create a Service Directory namespace. Use the Service Directory API to register services and functions during deployment and resolve them at runtime.
- B. Run HashiCorp Consul on a single Compute Engine VM. Register services and functions in Consul during deployment and query its catalog at runtime.
- C. Adopt a documented naming convention for deployed services and functions so callers can construct endpoint URLs from their names.
- D. Have each microservice query the Cloud Run Admin API and the Cloud Functions API at runtime to find deployed resources in the project.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Create a Service Directory namespace. Use the Service Directory API to register services and functions during deployment and resolve them at runtime.

**Correct Answer**

**A. Create a Service Directory namespace. Use the Service Directory API to register services and functions during deployment and resolve them at runtime.**

**Exam Reasoning Explanation**

The growing maintenance burden comes from storing endpoint URLs in each caller’s configuration. Service Directory gives deployments one place to publish endpoint information and callers one API for looking it up by service name.

**Key Exam Clues**

  * “Each feature release can add more services or functions” makes automated registration valuable.

  * “Environment variables, which are becoming difficult to maintain” identifies the cost of storing URLs in each caller.

  * “Discover endpoints at runtime” calls for a service lookup that reflects deployed endpoints.

**Why This Is Correct**

The deployment pipeline can register each workload under a logical name and store its HTTPS URL in a Service Directory annotation. At runtime, callers resolve the service name through the Lookup API and read the URL from the returned annotation. When a URL changes, the deployment updates the registry entry without requiring callers to be redeployed.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Technically Possible but Not Best.** Consul supports registration and discovery. Running it on a single VM creates a single point of failure and leaves your team responsible for maintaining the registry.

  * **Option C — Violates Requirement.** A naming convention helps callers predict URLs when the endpoint format is known. Callers still depend on that format and deployment details such as project and region.

  * **Option D — Technically Possible but Not Best.** The management APIs can list supported resources. Each caller would need to handle resource types, API permissions, and endpoint selection that a shared registry can centralize.

**Exam Trap**

Service Directory stores the connection information that your deployment publishes. The lookup returns that information, and the caller uses it to connect to the workload.

**Foundation Concept**

Service discovery maps a stable logical service name to its current connection information. Registration writes the mapping, and resolution reads it.

**Real-World Connection**

If a pricing service moves to a new URL, its deployment can update the `pricing` entry. The checkout service continues to look up `pricing` using the same name.

**Memory Hook**

Register at deploy time. Resolve at runtime.

**30-Second Exam Takeaway**

Use Service Directory when a growing set of workloads needs dynamic endpoint discovery. Publish each endpoint under a logical name during deployment, then let callers resolve the name on demand.

**Official References**

  * [Service Directory overview and scaling capabilities.](https://docs.cloud.google.com/service-directory/docs/overview)

  * [Service Directory registration, annotations, and runtime resolution. ](https://docs.cloud.google.com/service-directory/docs/configuring-service-directory)

  * [Cloud Run service inventory and endpoint URLs. ](https://docs.cloud.google.com/run/docs/managing/services)

  * [HashiCorp Consul server quorum and fault tolerance.](https://developer.hashicorp.com/consul/docs/concept/consensus)

</details>

---

### Exam 5 · Q3

Your social media application currently stores user profiles and posts in an on-premises MySQL database. You’re moving both to Firestore. The application typically displays one user’s profile and lets visitors page through that user’s posts. Users can keep adding posts, and you want the document hierarchy to reflect who owns each post. How should you structure the data?

- A. Store profiles and posts in separate root-level collections. Include the author’s user ID in each post document.
- B. Store posts in a root-level collection. Put the author’s profile in a subcollection under each post document.
- C. Store profiles in a root-level collection. Embed all of each user’s posts in a list inside their profile document.
- D. Store profiles in a root-level collection. Under each profile document, create a `posts` subcollection with one document per post.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Store profiles in a root-level collection. Under each profile document, create a `posts` subcollection with one document per post.

**Correct Answer**

**D. Store profiles in a root-level collection. Under each profile document, create a**`**posts**`**subcollection with one document per post.**

**Exam Reasoning Explanation**

The usual query starts with a user and retrieves that user’s posts. A subcollection reflects this one-to-many relationship and lets the post history grow independently of the profile document.

**Key Exam Clues**

  * “Page through that user’s posts” calls for querying individual post documents.

  * “Users can keep adding posts” favors a collection that can grow independently.

  * “Hierarchy to reflect who owns each post” points to placing posts beneath the profile that owns them.

**Why This Is Correct**

Store the profile at `users/{userId}` and each post at `users/{userId}/posts/{postId}`. The application can fetch the profile on its own and query that user’s `posts` subcollection one page at a time. Adding posts does not increase the size of the profile document.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** A root-level `posts` collection supports per-user queries filtered by author ID. It represents ownership through a field instead of the document hierarchy requested here.

  * **Option B — Incorrect.** Storing profiles under individual posts reverses the relationship. It also duplicates the profile across posts, making profile updates harder to keep consistent.

  * **Option C — Technically Possible but Not Best.** An embedded list can work for a small, bounded set. A growing post history increases every profile read and can eventually reach Firestore’s 1 MiB document limit.

**Exam Trap**

Subcollections still support cross-user queries. If every user’s post subcollection is named `posts`, a collection group query can search across them when needed.

**Foundation Concept**

An embedded list is part of the parent document. A subcollection stores each item in a separate document that the application can query independently.

**Real-World Connection**

A profile page can load the user’s bio and first 20 posts. It can fetch the next page only when the visitor asks for more.

**Memory Hook**

One profile document. One post document per post.

**30-Second Exam Takeaway**

Use a `posts` subcollection under each profile when the post history can grow and the usual query starts with one user. This keeps profiles small and lets the application fetch posts in pages.

**Official References**

  * [Firestore guidance on nested lists, subcollections, and root-level collections. ](https://docs.cloud.google.com/firestore/native/docs/concepts/structure-data)

  * [Firestore collection group queries across collections with the same ID. ](https://firebase.google.com/docs/firestore/query-data/get-data)

  * [Firestore document size limits. ](https://docs.cloud.google.com/firestore/quotas)

</details>

---

### Exam 5 · Q4

You need to run a containerized web application on Google Cloud behind a global HTTPS load balancer. Users must authenticate before their requests reach the application. Your team wants to avoid writing sign-in code and managing TLS certificates. Which architecture meets these requirements using managed services?

- A. Deploy the application on Google Kubernetes Engine (GKE) and use cert-manager to issue and renew its TLS certificates.
- B. Deploy the application on GKE and configure an NGINX Ingress controller to authenticate incoming requests.
- C. Deploy the application on GKE behind a global external Application Load Balancer. Enable Identity-Aware Proxy (IAP) on the backend and attach Google-managed TLS certificates to the load balancer.
- D. Deploy the application on Compute Engine and configure Cloud Endpoints to manage access to it.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Deploy the application on GKE behind a global external Application Load Balancer. Enable Identity-Aware Proxy (IAP) on the backend and attach Google-managed TLS certificates to the load balancer.

**Correct Answer**

**C. Deploy the application on GKE behind a global external Application Load Balancer. Enable Identity-Aware Proxy (IAP) on the backend and attach Google-managed TLS certificates to the load balancer.**

**Exam Reasoning Explanation**

The architecture needs two controls at the edge. IAP authenticates users and checks whether they are authorized to reach the backend. The load balancer terminates client TLS using a certificate that Google provisions and renews.

**Key Exam Clues**

  * “Global HTTPS load balancer” identifies where client TLS should terminate.

  * “Authenticate before their requests reach the application” points to access control at the backend entry point.

  * “Avoid writing sign-in code and managing TLS certificates” points to IAP and Google-managed certificates.

**Why This Is Correct**

Use GKE Ingress to provision the external load balancer. Associate a Google-managed certificate with the Ingress and enable IAP for the backend through a `BackendConfig`. Grant authorized users or groups access through IAM. IAP checks access before forwarding requests to the application.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** cert-manager automates certificate issuance and renewal. The proposed setup still needs a separate control to authenticate web users.

  * **Option B — Technically Possible but Not Best.** An NGINX controller can integrate with an authentication provider. Your team would operate that controller and still need to configure the managed TLS frontend.

  * **Option D — Different Use Case.** Cloud Endpoints can enforce API authentication through its proxy. The proposed setup still requires VM administration and separate configuration for global HTTPS load balancing and certificate management.

**Exam Trap**

TLS and user authentication solve different problems. The TLS certificate proves the server’s identity to the browser and protects the connection. IAP verifies the user’s identity and authorizes access.

**Foundation Concept**

The load balancer handles the HTTPS connection. IAP controls which users can reach the backend. The GKE workload runs the application.

**Real-World Connection**

For an employee portal, grant IAP access to an employee group. Administrators can then manage access through group membership while Google handles certificate renewal.

**Memory Hook**

The load balancer handles TLS. IAP handles user access.

**30-Second Exam Takeaway**

For a GKE web app that needs managed HTTPS and sign-in, use a global external Application Load Balancer with Google-managed certificates and enable IAP on the backend.

**Official References**

  * [GKE Ingress configuration for Identity-Aware Proxy. ](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/ingress-configuration)

  * [Google-managed TLS certificates for GKE Ingress. ](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/secure-traffic-management)

  * [cert-manager certificate issuance and renewal. ](https://cert-manager.io/docs/usage/certificate/)

  * [Cloud Endpoints setup with ESPv2 on Compute Engine. ](https://docs.cloud.google.com/endpoints/docs/openapi/get-started-compute-engine-docker-espv2)

</details>

---

### Exam 5 · Q9

Your application runs on Google Kubernetes Engine (GKE) and calls a legacy REST service deployed to two GKE clusters in different regions. You need requests to reach a healthy backend if one region becomes unavailable. You want to keep the existing REST interface and run health probes on a port separate from the serving port. Which two actions should you take? **(Choose two.)**

- A. Allow traffic from the client application’s Pods to the health-check port on both backends.
- B. Configure a fixed-port backend health check and allow Google Cloud’s health-check probers to reach that port on both backends.
- C. Use Cloud Service Mesh with an Envoy sidecar for the client application and route REST requests to the two regional backends.
- D. Configure the client application to use Cloud Service Mesh in proxyless gRPC mode.
- E. Allow traffic from the Envoy sidecar to the health-check port on both backends.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Configure a fixed-port backend health check and allow Google Cloud’s health-check probers to reach that port on both backends. **|** C. Use Cloud Service Mesh with an Envoy sidecar for the client application and route REST requests to the two regional backends.

**Correct Answer**

**B. Configure a fixed-port backend health check and allow Google Cloud’s health-check probers to reach that port on both backends.**

**C. Use Cloud Service Mesh with an Envoy sidecar for the client application and route REST requests to the two regional backends.**

**Exam Reasoning Explanation**

Two components are needed. The Envoy sidecar routes the application’s REST requests, and Google Cloud’s health-check probers determine which backends are healthy enough to receive them.

**Key Exam Clues**

  * “Legacy REST service” and “keep the existing REST interface” favor Envoy’s HTTP routing.

  * “Two GKE clusters in different regions” calls for a backend configuration that can route across regions.

  * “A port separate from the serving port” calls for a fixed-port health check and a firewall rule for that port.

**Why This Is Correct**

  * **Option B.** Set the health check to use the dedicated port and allow inbound traffic from Google Cloud’s documented prober ranges to that port. Both regional backends need to be reachable by the probers.

  * **Option C.** Configure Cloud Service Mesh to route the client’s HTTP requests through its Envoy sidecar. With healthy backends registered in both regions, traffic can fail over when the preferred region lacks healthy capacity.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** The client Pods originate application requests. Their addresses are not the source of the managed backend probes.

  * **Option D — Violates Requirement.** Proxyless gRPC requires a compatible gRPC client. It does not provide a drop-in routing path for the existing REST client.

  * **Option E — Incorrect.** The sidecar forwards REST traffic. Allowing its traffic to the probe port does not grant Google Cloud’s centralized probers access.

**Exam Trap**

Older Traffic Director terminology can obscure the distinction between the control plane and the probe source. Cloud Service Mesh supplies routing configuration, while Google Cloud’s centralized health-check infrastructure sends the probes.

**Foundation Concept**

The data plane forwards requests. Health checks independently test backend availability, and routing uses those results to select healthy endpoints.

**Real-World Connection**

A service can accept REST requests on port `8080` and expose a health endpoint on port `8081`. The health-check firewall rule can permit the prober ranges on `8081` while the mesh sends application traffic to `8080`.

**Memory Hook**

Envoy routes. Google Cloud probes.

**30-Second Exam Takeaway**

For an existing REST service in two regions, use an Envoy sidecar with Cloud Service Mesh. Configure a separate health-check port and allow traffic to it from Google Cloud’s health-check probers.

**Official References**

  * [Cloud Service Mesh setup for Envoy sidecars and HTTP services. ](https://docs.cloud.google.com/service-mesh/docs/service-routing/set-up-envoy-http-mesh)

  * [Cloud Service Mesh features for regional failover and centralized health checking. ](https://docs.cloud.google.com/service-mesh/docs/service-routing/features)

  * [Google Cloud health-check prober ranges for Cloud Service Mesh backends.](https://docs.cloud.google.com/load-balancing/docs/health-check-concepts)

  * [Supported health-check port settings. ](https://docs.cloud.google.com/load-balancing/docs/health-checks)

</details>

---

### Exam 5 · Q18

You’re building a mobile news feed with an optional Node.js backend. The database must store semi-structured articles, serve low-latency reads, support ACID transactions, and remain available during a zonal outage without requiring your team to configure replicas. Mobile clients must be able to access the feed directly, read cached content while offline, and synchronize pending writes when they reconnect. Which solution should you choose?

- A. Use Cloud SQL and connect through the Node.js backend using the Cloud SQL Node.js Connector.
- B. Use BigQuery and retrieve feed data through the BigQuery REST API.
- C. Use Firestore in Native mode and access it through the Firebase SDK for Cloud Firestore in the mobile app.
- D. Use Bigtable and access the feed through a Bigtable client library.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Use Firestore in Native mode and access it through the Firebase SDK for Cloud Firestore in the mobile app.

**Correct Answer**

**C. Use Firestore in Native mode and access it through the Firebase SDK for Cloud Firestore in the mobile app.**

**Exam Reasoning Explanation**

The deciding requirement is built-in mobile offline support alongside a transactional database. Firestore stores articles as documents, replicates data across zones automatically, and provides a mobile SDK that caches data and synchronizes pending writes after reconnection.

**Key Exam Clues**

  * “Semi-structured articles” fit Firestore documents.

  * “Remain available during a zonal outage” points to built-in replication across zones.

  * “Access the feed directly” makes the middle tier optional.

  * “Read cached content while offline” points to the Firebase mobile SDK.

**Why This Is Correct**

Firestore provides ACID transactions and automatically replicates data across zones. The mobile app can connect directly using the Firebase SDK, with Firebase Authentication and Firestore Security Rules controlling access. When connectivity drops, the app can display cached articles and queue supported writes for synchronization.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** Cloud SQL supports relational transactions and can be configured for zonal failover. The proposed architecture requires a backend, and the connector does not provide mobile offline synchronization.

  * **Option B — Different Use Case.** BigQuery is designed for analytics. Its REST API does not provide the mobile feed’s local cache and write synchronization.

  * **Option D — Different Use Case.** Bigtable supports low-latency access at scale, with atomic operations scoped to a single row. Its client library does not provide the required mobile offline behavior.

**Exam Trap**

Offline persistence comes from the Firebase mobile SDK. The Node.js server SDK is for backend access. Cached reads and queued writes can work offline, while read-write transactions require connectivity.

**Foundation Concept**

Zonal replication protects the server-side database during an infrastructure outage. Local persistence keeps the app usable when the device loses its network connection.

**Real-World Connection**

A reader can open previously loaded articles on a flight and bookmark one. The app can synchronize the bookmark when the device reconnects.

**Memory Hook**

Firestore replicates across zones. The mobile SDK caches across disconnects.

**30-Second Exam Takeaway**

Use Firestore in Native mode for a transactional document database with built-in zonal resilience. Use the Firebase mobile SDK for direct access, cached reads, and synchronization after reconnecting.

**Official References**

  * [Firestore replication across zones and ACID guarantees.](https://docs.cloud.google.com/firestore/native/docs/understand-reads-writes-scale)

  * [Firestore mobile and web SDKs, including direct client access. ](https://docs.cloud.google.com/firestore/native/docs/reference/libraries)

  * [Firebase offline persistence and synchronization. ](https://firebase.google.com/docs/firestore/manage-data/enable-offline)

  * [Firestore transactions and offline behavior.](https://firebase.google.com/docs/firestore/manage-data/transactions)

</details>

---

### Exam 5 · Q21

You are building a mobile app that lets users manage the same to-do lists from multiple devices. Users must be able to view and edit their lists without an internet connection. Connected devices should show changes in real time, and offline edits should synchronize when the device reconnects. Which database design meets these requirements with the least operational effort?

- **A.** Store tasks in Firestore. Use the mobile SDK’s offline persistence and attach snapshot listeners to each user’s task query.
- **B.** Store tasks in SQLite on each device. Run a scheduled job to synchronize each local database with a copy in Cloud Storage.
- **C.** Store tasks in Cloud SQL for MySQL. Define a relational schema for lists and tasks, and index the queries the app runs most often.
- **D.** Store tasks in Bigtable. Design row keys to distribute writes evenly, and enable a change stream to capture task updates.

<details><summary>Answer &amp; explanation</summary>

**Correct:** **A.** Store tasks in Firestore. Use the mobile SDK’s offline persistence and attach snapshot listeners to each user’s task query.

**Correct Answer**

**A. Store tasks in Firestore. Use the mobile SDK’s offline persistence and attach snapshot listeners to each user’s task query.**

**Exam Reasoning Explanation**

The app needs offline reads and writes, synchronization across devices, and live updates. Firestore’s mobile SDK provides these capabilities without requiring the team to build and maintain a separate synchronization service.

**Key Exam Clues**

  * “from multiple devices”

  * “view and edit their lists without an internet connection”

  * “show changes in real time”

  * “least operational effort”

**Why This Is Correct**

Firestore caches data the app has accessed and queues writes made while the device is offline. The SDK synchronizes pending writes when connectivity returns. Snapshot listeners deliver the initial query results and subsequent changes, so connected devices can update their task lists as changes arrive. Offline persistence is enabled by default on Android and Apple platforms.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Violates Requirement.** SQLite supports offline storage, but scheduled synchronization delays updates on other devices. The team would also need to handle conflicting edits.

  * **Option C — Technically Possible but Not Best.** Cloud SQL can store the task data, and indexes can speed up queries. The team would still need to implement a device cache, offline write synchronization, and live updates.

  * **Option D — Different Use Case.** Bigtable change streams capture table mutations for downstream processing. The team would still need to build the mobile cache, synchronize offline edits, and deliver updates to each device.

**Exam Trap**

Real-time updates depend on connectivity. An offline edit can appear immediately on the device that made it. Other devices receive the change after that edit syncs to Firestore.

**Foundation Concept**

Offline persistence handles local reads and pending writes. Snapshot listeners keep the app’s view current as matching documents change.

**Real-World Connection**

A user checks off a task on a phone in airplane mode. The phone shows the task as complete immediately. When the phone reconnects, Firestore synchronizes the edit and the user’s connected tablet receives the update.

**Memory Hook**

Cache offline. Sync on reconnect. Listen for changes.

**30-Second Exam Takeaway**

For mobile apps that need offline editing and real-time updates across devices, use Firestore offline persistence with snapshot listeners.

**Official References**

  * [Firebase documentation on offline persistence, cached data, and synchronization after reconnecting. ](https://firebase.google.com/docs/firestore/manage-data/enable-offline)

  * [Firebase documentation on real-time document and query listeners. ](https://firebase.google.com/docs/firestore/query-data/listen)

  * [Google Cloud documentation on managed relational databases in Cloud SQL. ](https://docs.cloud.google.com/sql/docs/introduction?utm_source=chatgpt.comhttps://docs.cloud.google.com/sql/docs/introduction)

  * [Google Cloud documentation on Bigtable change streams and downstream processing. ](https://docs.cloud.google.com/bigtable/docs/change-streams-overview)

</details>

---

### Exam 5 · Q23

After a customer places an order, an online retailer runs several HTTP-triggered Cloud Run functions to fulfill it. Each function returns a result that determines which fulfillment step should run next. You need to coordinate these calls while minimizing the time between steps. What should you do?

- **A.** Use Managed Service for Apache Airflow to invoke the functions with an HTTP operator and route the order using response data in the Airflow DAG.
- **B.** Use Managed Service for Apache Airflow to invoke the functions as operator tasks and control their execution through Airflow task dependencies.
- **C.** Use Workflows to invoke the functions, capture their responses, and use `switch` conditions to jump to the appropriate next step.
- **D.** Use Workflows to invoke the functions and have each function send its result to a callback endpoint to resume the workflow.

<details><summary>Answer &amp; explanation</summary>

**Correct:** **C.** Use Workflows to invoke the functions, capture their responses, and use `switch` conditions to jump to the appropriate next step.

**Correct Answer**

**C. Use Workflows to invoke the functions, capture their responses, and use**`**switch**`**conditions to jump to the appropriate next step.**

**Exam Reasoning Explanation**

Each function returns the data needed for the next routing decision. Workflows can evaluate that response as soon as the HTTP call completes, keeping orchestration latency low for each order.

**Key Exam Clues**

  * “HTTP-triggered Cloud Run functions”

  * “returns a result that determines which fulfillment step should run next”

  * “minimizing the time between steps”

**Why This Is Correct**

Store each HTTP response in a Workflows `result` variable. A `switch` block can evaluate a field in the response body and use `next` to jump to a named step. This lets each order take the appropriate path as soon as its result is available.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** An Airflow HTTP operator can invoke the function, and a DAG can branch on the result. Airflow adds scheduling latency between tasks, making it a weaker fit for a latency-sensitive order flow.

  * **Option B — Technically Possible but Not Best.** Airflow task dependencies control execution order. Routing on a function’s response requires additional branching logic, and the tasks still incur Airflow scheduling latency.

  * **Option D — Different Use Case.** Callbacks let a workflow pause until another service sends a separate signal. Here, each HTTP response already supplies the result, so a callback adds another request to the flow.

**Exam Trap**

A callback is useful when a result arrives later, such as after a manual approval. When the result is already in the function’s response, a `switch` can branch immediately.

**Foundation Concept**

Workflows uses `result` to capture step output, `switch` to evaluate conditions, and `next` to select the destination step.

**Real-World Connection**

If the inventory function returns `reserved`, the workflow can call the shipping function. If it returns `out_of_stock`, the workflow can start the backorder process.

**Memory Hook**

Capture the response. Switch to the next step.

**30-Second Exam Takeaway**

For low-latency Cloud Run function orchestration, use Workflows. Save each function’s HTTP response and use a `switch` to route execution based on its contents.

**Official References**

  * [Google Cloud documentation on invoking Cloud Run functions from Workflows. ](https://docs.cloud.google.com/workflows/docs/calling-run-functions)

  * [Google Cloud example of a conditional jump based on a step’s HTTP response.](https://docs.cloud.google.com/workflows/docs/samples/workflows-step-conditional-jump)

  * [Google Cloud documentation on waiting for external signals with callbacks.](https://docs.cloud.google.com/workflows/docs/creating-callback-endpoints)

  * [Google Cloud comparison of Workflows and Managed Service for Apache Airflow, including execution latency. ](https://docs.cloud.google.com/workflows/docs/choose-orchestration)

</details>

---

### Exam 5 · Q27

An online retailer manages its APIs in Apigee. The `store-prod` environment group contains exactly two environments, `orders-prod` and `users-prod`. The operations team needs read-only access to review API traffic trends in those two environments. Which configuration follows Google Cloud best practices?

- **A.** Grant each operations team member the Apigee API Reader role on both environments. Review traffic in Apigee API Analytics.
- **B.** Grant the operations team the Apigee Analytics Viewer role on both environments. Review traffic in Cloud Monitoring.
- **C.** Grant the operations team the Apigee Analytics Viewer role on both environments. Review traffic in Apigee API Analytics.
- **D.** Grant each operations team member the Apigee API Reader role on both environments. Review traffic in Cloud Monitoring.

<details><summary>Answer &amp; explanation</summary>

**Correct:** **C.** Grant the operations team the Apigee Analytics Viewer role on both environments. Review traffic in Apigee API Analytics.

**Correct Answer**

**C. Grant the operations team the Apigee Analytics Viewer role on both environments. Review traffic in Apigee API Analytics.**

**Exam Reasoning Explanation**

The team needs traffic reports for two specific environments. Bind Apigee Analytics Viewer to the operations group on each environment, then use the built-in API Analytics dashboards to review traffic by environment and proxy.

**Key Exam Clues**

  * **“read-only access”** calls for a viewer role that matches the task.

  * **“those two environments”** identifies where to scope the IAM bindings.

  * **“API traffic trends”** points to Apigee API Analytics dashboards.

**Why This Is Correct**

Apigee Analytics Viewer (`roles/apigee.analyticsViewer`) includes permission to read environment statistics. Environment-level bindings scope that grant to `orders-prod` and `users-prod`. In Apigee API Analytics, the team can select either environment and compare request volumes for individual proxies over a chosen time range.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Apigee API Analytics is the right reporting tool. API Reader provides broader read access to Apigee resources, and separate grants for every team member create more work than a group binding.

  * **Option B — Different Use Case.** Cloud Monitoring can display Apigee operational metrics such as request counts. Viewing those metrics requires Cloud Monitoring permissions. Apigee Analytics Viewer is designed for the native Apigee analytics reports.

  * **Option D — Different Use Case.** API Reader provides general read access to Apigee resources. It does not grant the Cloud Monitoring permissions needed for the proposed workflow.

**Exam Trap**

An Apigee environment group groups environments for request routing and can support aggregated reporting. To scope this team’s analytics permissions, grant the role on each environment.

**Foundation Concept**

IAM determines which environment data the team can access. The dashboard’s environment and proxy filters determine which authorized data it sees in a given view.

**Real-World Connection**

If order traffic spikes after a promotion, the operations team can compare request volumes in `orders-prod` and `users-prod` to see whether the increase is isolated to the orders API.

**Memory Hook**

Grant by environment. Review by proxy.

**30-Second Exam Takeaway**

For read-only Apigee traffic analysis, grant Apigee Analytics Viewer at the environment scope and use Apigee API Analytics to examine proxy traffic over time.

**Official References**

  * [Google Cloud — Apigee roles and environment-level access: ](https://docs.cloud.google.com/apigee/docs/api-platform/system-administration/apigee-roles)

  * [**Google Cloud — Apigee API Proxy Performance dashboard:**](https://docs.cloud.google.com/apigee/docs/api-platform/analytics/api-proxy-performance-dashboard)

  * [Google Cloud — About environments and environment groups: ](https://docs.cloud.google.com/apigee/docs/api-platform/fundamentals/environments-overview)

  * [Google Cloud — Apigee metrics in Cloud Monitoring: ](https://docs.cloud.google.com/monitoring/api/metrics_gcp_a_b)

</details>

---

### Exam 5 · Q34

You are deploying a production web application made up of several Cloud Run microservices. Some services must accept requests from anonymous visitors. The others must require users to sign in with a Google identity and be authorized before they can access the service. You want to enforce these policies with minimal custom code and administrative effort. How should you configure access?

- **A.** Expose all microservices through Cloud Endpoints with Firebase Authentication. Use Firebase Security Rules to define which services require sign-in and which allow anonymous requests.
- **B.** Deploy the public and restricted microservices as separate Cloud Run services. Allow unauthenticated access to the public services. Enable Identity-Aware Proxy (IAP) on the restricted services, set their ingress to `internal-and-cloud-load-balancing`, and route external requests through an external Application Load Balancer.
- **C.** Enable IAP for every microservice. Define access policies for the restricted services and grant `allAuthenticatedUsers` access to the public services.
- **D.** Enable IAP for every microservice. Deploy a custom authorization service that decides which requests can reach each backend.

<details><summary>Answer &amp; explanation</summary>

**Correct:** **B.** Deploy the public and restricted microservices as separate Cloud Run services. Allow unauthenticated access to the public services. Enable Identity-Aware Proxy (IAP) on the restricted services, set their ingress to `internal-and-cloud-load-balancing`, and route external requests through an external Application Load Balancer.

**Correct Answer**

**B. Deploy the public and restricted microservices as separate Cloud Run services. Allow unauthenticated access to the public services. Enable Identity-Aware Proxy (IAP) on the restricted services, set their ingress to**`**internal-and-cloud-load-balancing**`**, and route external requests through an external Application Load Balancer.**

**Exam Reasoning Explanation**

Separate Cloud Run services let you set the access policy for each audience. Public services accept anonymous requests. Restricted services use IAP to check Google identities and access permissions before the application handles a request.

**Key Exam Clues**

  * **“anonymous visitors”** means public services must work without sign-in.

  * **“sign in with a Google identity and be authorized”** calls for both authentication and an access policy.

  * **“minimal custom code and administrative effort”** favors managed access controls on each service.

**Why This Is Correct**

Enable IAP directly on the restricted Cloud Run services and grant `roles/iap.httpsResourceAccessor` to the users or groups that need access. Use the load balancer for external access to those services. The restricted ingress setting blocks direct internet requests to their `run.app` URLs, and IAP checks identity and permissions on requests that reach the services. (`https://docs.cloud.google.com/iap/docs/enabling-cloud-run`)

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** Cloud Endpoints can validate Firebase ID tokens, but Firebase Security Rules govern access to supported data products such as Firestore and Cloud Storage. They do not set access policies for Cloud Run services.

  * **Option C — Violates Requirement.** `allAuthenticatedUsers` still requires an authenticated identity. Anonymous visitors would be unable to use the public services.

  * **Option D — Technically Possible but Not Best.** A custom authorization service can enforce application-specific rules, but it adds code and another service to maintain. IAP already provides identity checks and service-level access policies.

**Exam Trap**

`allAuthenticatedUsers` includes callers who have authenticated. `allUsers` includes anonymous callers as well. The difference determines whether a visitor can use the public service without signing in.

**Foundation Concept**

Ingress controls which network paths can reach a service. IAP controls which identities can access it. Configure both according to the service’s intended audience.

**Real-World Connection**

A retailer can leave its product catalog open to visitors while putting its order-management service behind IAP. Changing the support team’s access then requires an IAM update, with no change to the catalog.

**Memory Hook**

Public service, anonymous access. Restricted service, IAP.

**30-Second Exam Takeaway**

Give public and restricted microservices separate Cloud Run service policies. Allow anonymous access on public services, and use IAP and the intended ingress path to protect restricted services.

**Official References**

  * [**Google Cloud — Enable IAP for Cloud Run**](https://docs.cloud.google.com/iap/docs/enabling-cloud-run) — Explains direct IAP protection and how it works with a load balancer. 

  * [**Google Cloud — Restrict network endpoint ingress for Cloud Run services and instances**](https://docs.cloud.google.com/run/docs/securing/ingress) — Documents the load-balanced ingress mode and its effect on direct internet requests. 

  * [Google Cloud — Manage access to IAP-secured resources](https://docs.cloud.google.com/iap/docs/managing-access)

</details>

---

### Exam 5 · Q35

You are moving a containerized application to Cloud Run. Cloud Build will build the container image and push it to Artifact Registry, and Cloud Deploy will release it to production. You need a control that blocks images from being deployed unless their security approval can be verified. What should you do?

- **A.** Scan the image with Artifact Analysis and use Cloud Key Management Service (Cloud KMS) to encrypt it before the production rollout.
- **B.** Configure Binary Authorization to require a valid attestation signed with a trusted key for each image deployed to production.
- **C.** Apply a Cloud Armor security policy at the load balancer in front of the production Cloud Run service.
- **D.** Store the encrypted container image in Secret Manager and deploy it to production from there.

<details><summary>Answer &amp; explanation</summary>

**Correct:** **B.** Configure Binary Authorization to require a valid attestation signed with a trusted key for each image deployed to production.

**Correct Answer**

**B. Configure Binary Authorization to require a valid attestation signed with a trusted key for each image deployed to production.**

**Exam Reasoning Explanation**

The control must act when a new revision is deployed. Cloud Deploy carries out the rollout, and the Binary Authorization policy on the target Cloud Run service determines whether the image is eligible for deployment.

**Key Exam Clues**

  * **“blocks images from being deployed”** calls for enforcement at deployment time.

  * **“security approval can be verified”** points to a signed attestation tied to a specific image.

  * **“Cloud Deploy will release it to production”** identifies the rollout tool and the environment where the policy must be enforced.

**Why This Is Correct**

After an image passes the required security checks, a trusted signer creates an attestation for its digest. At deployment time, Binary Authorization uses the attestor’s public key to verify the signature. Cloud Run rejects a new revision whose image lacks the required valid attestation.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** Artifact Analysis identifies known vulnerabilities, and encryption protects stored data. Those steps alone provide no deployment rule that rejects images missing security approval.

  * **Option C — Different Use Case.** Cloud Armor filters inbound requests to the application. Its policies evaluate traffic, so they do not determine which container images Cloud Run can deploy.

  * **Option D — Incorrect.** Secret Manager stores credentials and other sensitive values. Artifact Registry is the image repository in this pipeline, and storing image bytes as a secret would provide no deployment approval check.

**Exam Trap**

A valid signature proves that a trusted signer approved a particular image digest. The approval is only as meaningful as the security checks the signer requires before issuing the attestation.

**Foundation Concept**

A scan produces findings. An attestation records approval for an image digest. Binary Authorization enforces that approval requirement during deployment.

**Real-World Connection**

A pipeline can issue an attestation only when the image meets the team’s vulnerability criteria. If Cloud Deploy attempts to roll out a different digest, the production policy rejects it unless that digest has its own valid attestation.

**Memory Hook**

Scan for findings. Sign the approval. Enforce at deployment.

**30-Second Exam Takeaway**

To restrict production deployments to approved images, create trusted attestations for the approved digests and require them through Binary Authorization on the target Cloud Run service.

**Official References**

  * [Google Cloud — Secure deployments using Binary Authorization: ](https://docs.cloud.google.com/deploy/docs/securing/binary-authorization)

  * [Google Cloud — Artifact Analysis and vulnerability scanning: ](https://docs.cloud.google.com/artifact-registry/docs/analysis)

  * [Google Cloud — Integrate Cloud Armor with other Google products: ](https://docs.cloud.google.com/armor/docs/integrating-cloud-armor)

  * [Google Cloud — Secret Manager overview: ](https://docs.cloud.google.com/secret-manager/docs/overview)

</details>

---

### Exam 5 · Q36

Your company runs a financial risk calculation API on Cloud Run and exposes it over gRPC. The CI/CD pipeline has built a container image with an optimized calculator and stored it in Artifact Registry. For the first stage of the rollout, only customers who signed up for early access should use the optimized calculator. Everyone else should continue using the existing calculator. Which rollout strategy should you use?

- **A.** Deploy the image as a new Cloud Run revision and use a feature flag to enable the optimized calculator for customers who opted in.
- **B.** Move traffic to the new Cloud Run revision and enable session affinity to keep each client’s requests on the same instance where possible.
- **C.** Deploy the image alongside the current version in a blue/green rollout and switch production traffic to the new version after validation.
- **D.** Split traffic between the Cloud Run revisions, assigning the new revision a traffic percentage equal to the percentage of customers who opted in.

<details><summary>Answer &amp; explanation</summary>

**Correct:** **A.** Deploy the image as a new Cloud Run revision and use a feature flag to enable the optimized calculator for customers who opted in.

**Correct Answer**

**A. Deploy the image as a new Cloud Run revision and use a feature flag to enable the optimized calculator for customers who opted in.**

**Exam Reasoning Explanation**

Early access depends on **which customer is calling** , so the rollout needs to check eligibility for each caller. A feature flag lets the API choose the calculator based on the customer’s opt-in status.

**Key Exam Clues**

  * **“only customers who signed up for early access”** identifies a known group that must be selected by customer identity.

  * **“everyone else should continue using the existing calculator”** calls for keeping the current behavior as the default.

  * **“first stage of the rollout”** points to a feature that can be enabled for more customers later.

**Why This Is Correct**

Keep both calculation paths available in the deployed code. Evaluate the flag on the server using the authenticated customer ID and the opt-in list. Customers on the list use the optimized calculator, and everyone else uses the existing path. You can expand access by updating the flag after validation. 

**Why the Other Options Are Not the Best Fit**

  * **Option B — Different Use Case.** Session affinity is a best-effort mechanism for keeping a client on the same Cloud Run instance. It does not check the customer’s opt-in status.

  * **Option C — Different Use Case.** A blue/green rollout validates the new version before switching production traffic. The cutover does not distinguish between customers who opted in and those who did not.

  * **Option D — Violates Requirement.** A percentage split allocates traffic to revisions. It can send a nonparticipant’s request to the new revision and an opted-in customer’s request to the old one.

**Exam Trap**

If 10% of customers opt in, they might generate far more or far less than 10% of requests. Even if those percentages happen to match, a traffic split does not select the registered customers.

**Foundation Concept**

A revision rollout controls which code serves a request. A feature flag controls which behavior that code enables for a particular customer.

**Real-World Connection**

You can enable the optimized calculator for a handful of participating firms, compare its latency and results with the existing calculator, and turn the flag off if validation finds a problem.

**Memory Hook**

Split by traffic share. Flag by customer identity.

**30-Second Exam Takeaway**

Use a customer-targeted feature flag when early access depends on an explicit opt-in list. Deploy both behaviors and keep the existing one as the default until the customer is eligible.

**Official References**

  * [Google Cloud — App Lifecycle Manager feature flags overview ](https://docs.cloud.google.com/app-lifecycle-manager/flags/flags-overview)— Explains targeted feature enablement and tenant allowlists. 

  * [**Google Cloud — Cloud Run rollbacks, gradual rollouts, and traffic migration**](https://docs.cloud.google.com/run/docs/rollouts-rollbacks-traffic-migration) — Documents percentage-based traffic allocation across revisions. 

  * [**Google Cloud — Set session affinity for Cloud Run services**](https://docs.cloud.google.com/run/docs/configuring/session-affinity) — Describes best-effort instance affinity and how it interacts with traffic splitting.

</details>

---

### Exam 5 · Q37

Your team maintains the backend API for a growing ecommerce site. As request volume rises, Cloud SQL is taking longer to respond, and some customer requests time out. You need to reduce the database work required to serve the API and improve response times. Which approach should you use?

- **A.** Expose the API through Apigee, enforce rate limits and access controls, and use Pub/Sub to queue incoming requests for backend processing.
- **B.** Expose the API through Cloud Load Balancing, allocate more memory to the Cloud SQL instances, and implement rate limiting in the application.
- **C.** Expose the API through Apigee, cache frequently accessed data in Memorystore for Redis, and retry transient failures with exponential backoff.
- **D.** Expose the API through Cloud Load Balancing, enable Cloud CDN on the load balancer backend to cache responses, and retry transient failures with exponential backoff.

<details><summary>Answer &amp; explanation</summary>

**Correct:** **C.** Expose the API through Apigee, cache frequently accessed data in Memorystore for Redis, and retry transient failures with exponential backoff.

**Correct Answer**

**C. Expose the API through Apigee, cache frequently accessed data in Memorystore for Redis, and retry transient failures with exponential backoff.**

**Exam Reasoning Explanation**

Cloud SQL is the bottleneck for customer-facing requests. Serving reusable data from an in-memory cache lowers the cost of answering those requests and keeps the API’s request-response behavior intact.

**Key Exam Clues**

  * **“Cloud SQL is taking longer to respond”** identifies where the load needs to be reduced.

  * **“customer requests time out”** makes timely responses part of the design goal.

  * **“your team maintains the backend API”** means the team can add application-level caching and retry logic.

**Why This Is Correct**

Have the API look up frequently accessed data in Memorystore for Redis before querying Cloud SQL. A cache hit avoids the database call. On a miss, read Cloud SQL and populate the cache with an expiration that fits the data’s freshness requirements. Use bounded exponential backoff with jitter for transient failures on operations that are safe to retry. ([https://docs.cloud.google.com/appengine/docs/standard/using-memorystore](https://docs.cloud.google.com/cdn/docs/caching))

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Apigee rate limits can protect the backend, and Pub/Sub can buffer work that can finish later. Turning interactive requests into queued work requires a separate way to deliver their results. It also leaves repeated database reads in place.

  * **Option B — Technically Possible but Not Best.** More memory can help if the database is memory-bound, and throttling can limit demand. Each admitted request still performs its database work.

  * **Option D — Technically Possible but Not Best.** Cloud CDN can speed up responses that are safe to share from an edge cache. Redis can reuse data within the API even when the full response varies by customer.

**Exam Trap**

Retries can add load to an already busy backend. Exponential backoff helps contain that load. The cache is what removes repeated database queries from the normal request path.

**Foundation Concept**

With cache-aside, the application checks the cache, queries the database on a miss, and chooses an expiration or invalidation strategy based on how fresh the data must be.

**Real-World Connection**

An ecommerce API can serve category listings and product descriptions from Redis while checking current inventory and recording orders in Cloud SQL during checkout.

**Memory Hook**

Cache hits save queries. Backoff spaces retries.

**30-Second Exam Takeaway**

When repeat reads slow a database-backed API, use an application cache for data that can be reused. Keep retries bounded and reserve asynchronous queues for work whose result can arrive later.

**Official References**

  * [**Google Cloud — Caching data with Memorystore**](https://docs.cloud.google.com/appengine/docs/standard/using-memorystore) — Explains how an in-memory cache reduces repeat database queries. 

  * [**Google Cloud — What is Pub/Sub**](https://docs.cloud.google.com/pubsub/docs/overview)**?** — Describes asynchronous messaging and queued processing. 

  * [Google Cloud — Cloud CDN caching overview ](https://docs.cloud.google.com/cdn/docs/caching)— Describes cache eligibility for dynamic and per-user responses.

</details>

---

### Exam 5 · Q38

You are releasing a new feature on a production Cloud Run service. Your site reliability engineering team requires a gradual rollout so that a regression affects only a small share of requests before it is detected. You want to meet this requirement with minimal configuration. What should you do?

- **A.** Deploy with **Serve this revision immediately** selected. Monitor for errors and roll back to the previous revision if issues appear.
- **B.** Deploy with **Serve this revision immediately** unchecked. Assign a small percentage of traffic to the new revision, monitor for errors, and increase its share as appropriate.
- **C.** Configure the frontend load balancer to switch traffic between the existing and new revisions during the rollout.
- **D.** Modify the application to direct a small percentage of users to the new revision, and increase that percentage after validation.

<details><summary>Answer &amp; explanation</summary>

**Correct:** **B.** Deploy with **Serve this revision immediately** unchecked. Assign a small percentage of traffic to the new revision, monitor for errors, and increase its share as appropriate.

**Correct Answer**

**B. Deploy with Serve this revision immediately unchecked. Assign a small percentage of traffic to the new revision, monitor for errors, and increase its share as appropriate.**

**Exam Reasoning Explanation**

The SRE requirement is to limit exposure **before** a regression is detected. Cloud Run’s built-in traffic splitting lets you start with a small share of production requests and expand the rollout without changing application code or adding routing infrastructure.

**Key Exam Clues**

  * **“gradual rollout”** calls for shifting traffic in stages.

  * **“only a small share of requests”** identifies the need to cap initial exposure.

  * **“minimal configuration”** favors Cloud Run’s native revision controls.

**Why This Is Correct**

Leave **Serve this revision immediately** unchecked so the new revision starts with no service traffic. In **Manage traffic** , allocate a small percentage to the new revision and leave the rest on the existing one. Review the new revision’s errors and latency before each increase. If it regresses, route traffic back to the stable revision. (<https://docs.cloud.google.com/run/docs/rollouts-rollbacks-traffic-migration>)

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** The checkbox sends 100% of service traffic to the new revision as soon as possible. Rolling back can limit the duration of an incident, but all traffic is exposed during the initial rollout.

  * **Option C — Technically Possible but Not Best.** External routing adds configuration for a capability Cloud Run already provides. Switching between revisions also fails to establish the required initial traffic split.

  * **Option D — Technically Possible but Not Best.** Application-level routing can implement a staged rollout, but it adds code and testing effort for a percentage split that Cloud Run can manage directly.

**Exam Trap**

**Serve this revision immediately** overrides an existing traffic split and sends traffic to the new revision. Leave it unchecked when you want to set the initial rollout percentage yourself.

**Foundation Concept**

Cloud Run separates revision deployment from traffic allocation. Once a revision exists, you can change its traffic share without deploying it again.

**Real-World Connection**

Start by sending 5% of traffic to the new revision. Compare its error rate and latency with the stable revision before expanding the rollout. If errors rise, return its traffic share to zero.

**Memory Hook**

Deploy at zero. Start small. Increase when healthy.

**30-Second Exam Takeaway**

For a low-effort canary on Cloud Run, deploy without immediately serving traffic, then use **Manage traffic** to introduce the revision gradually. Advance only after checking its production metrics.

**Official References**

  * [**Google Cloud — Rollbacks, gradual rollouts, and traffic migration**](https://docs.cloud.google.com/run/docs/rollouts-rollbacks-traffic-migration) — Documents staged traffic allocation and the behavior of **Serve this revision immediately**. 

  * [**Google Cloud — Monitor Cloud Run health and performance**](https://docs.cloud.google.com/run/docs/monitoring) — Lists the metrics available for evaluating a revision during rollout.

</details>

---

### Exam 5 · Q40

Your team runs a public streaming API on Google Kubernetes Engine (GKE). You want to offer **basic** and **premium** subscriptions, each with a different daily request allowance for each registered client application. Which design follows Google Cloud best practices?

- **A.** Put the GKE service behind an Apigee proxy and issue an API key to each client app. Use a SpikeArrest policy to apply the request limit for each subscription tier.
- **B.** Put the GKE service behind an Apigee proxy and issue an API key to each client app. Use a Quota policy to enforce the app’s daily request allowance based on its subscription tier.
- **C.** Deploy each tier to a separate GKE cluster with its own Ingress. Put each cluster behind an Apigee proxy, issue API keys, and configure tier-specific rate limits.
- **D.** Use the GKE service as the backend for separate Application Load Balancers in two projects. Configure a regional queries-per-second limit for each project and give clients the endpoint for their tier.

<details><summary>Answer &amp; explanation</summary>

**Correct:** **B.** Put the GKE service behind an Apigee proxy and issue an API key to each client app. Use a Quota policy to enforce the app’s daily request allowance based on its subscription tier.

**Correct Answer**

**B. Put the GKE service behind an Apigee proxy and issue an API key to each client app. Use a Quota policy to enforce the app’s daily request allowance based on its subscription tier.**

**Exam Reasoning Explanation**

The requirement is to count requests **per client application over a day**. Apigee can verify which app made the request and enforce that app’s allowance at the proxy, so both tiers can use the same GKE backend.

**Key Exam Clues**

  * **“different daily request allowance”** calls for a request counter with a one-day interval.

  * **“each registered client application”** means each app needs its own identity and counter.

  * **“basic and premium subscriptions”** means the allowed count depends on the app’s tier.

**Why This Is Correct**

Run `VerifyAPIKey` before the Quota policy so Apigee can identify the app and its API product. Configure the Quota policy to use the tier’s daily allowance and maintain a separate counter for each app. When an app exhausts its allowance, Apigee rejects further calls against that counter until the quota resets. (<https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/quota-policy>)

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** SpikeArrest protects the backend from short bursts of requests. It does not enforce the total number of calls an app can make over a day.

  * **Option C — Technically Possible but Not Best.** Separate clusters can isolate workloads, but Apigee can enforce both subscription tiers on a shared backend. Splitting the clusters adds infrastructure to operate for the same entitlement check.

  * **Option D — Different Use Case.** A regional load balancer QPS limit concerns aggregate infrastructure capacity. It neither identifies individual client apps nor counts their daily usage.

**Exam Trap**

Setting a quota on an API product defines the allowance. The proxy still needs to verify the credential and run the Quota policy to enforce it on requests.

**Foundation Concept**

The API product supplies the plan’s limit. The verified client identity determines whose counter to increment.

**Real-World Connection**

When a basic-tier app reaches its daily allowance, the proxy can reject that app’s next request while continuing to serve other basic and premium apps that have allowance remaining.

**Memory Hook**

Quota counts daily usage. SpikeArrest limits bursts.

**30-Second Exam Takeaway**

For subscription tiers based on calls per client per day, verify each app’s API key and enforce a tier-specific daily Quota policy at Apigee.

**Official References**

  * [**Google Cloud — Apigee Quota policy**](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/quota-policy) — Documents API-product limits, per-app counters, and quota enforcement. 

  * [**Google Cloud — Apigee rate-limiting policies**](https://docs.cloud.google.com/apigee/docs/api-platform/develop/rate-limiting) — Explains the different purposes of Quota and SpikeArrest. 

  * [**Google Cloud — Cloud Load Balancing quotas and limits**](https://docs.cloud.google.com/load-balancing/docs/quotas) — Describes regional Application Load Balancer QPS capacity.

</details>

---

### Exam 5 · Q42

Your organization manages employee accounts and groups in an external identity provider (IdP). Employees need to sign in to the Google Cloud console using their existing IdP credentials. After sign-in, the console should display each employee’s name and profile photo. How should you configure access?

- **A.** Create a service account for each employee using their name and photo. Grant each employee permission to impersonate their assigned account.
- **B.** Configure Workforce Identity Federation with the external IdP. Map the IdP’s user attributes to the corresponding Google Cloud identity and profile attributes.
- **C.** Configure Workload Identity Federation with the external IdP. Have employees exchange their IdP tokens and use the resulting credentials to sign in to the console.
- **D.** Create a Google group for employee email addresses. Have employees register separate Google accounts with the same name, work email address, and password they use at the IdP.

<details><summary>Answer &amp; explanation</summary>

**Correct:** **B.** Configure Workforce Identity Federation with the external IdP. Map the IdP’s user attributes to the corresponding Google Cloud identity and profile attributes.

**Correct Answer**

**B. Configure Workforce Identity Federation with the external IdP. Map the IdP’s user attributes to the corresponding Google Cloud identity and profile attributes.**

**Exam Reasoning Explanation**

Employees need browser-based access using identities the organization already manages. Workforce Identity Federation lets the external IdP authenticate employees and lets Google Cloud use mapped attributes to personalize the federated console.

**Key Exam Clues**

  * **“employee accounts and groups in an external identity provider”** points to federation for human users.

  * **“using their existing IdP credentials”** calls for single sign-on through that provider.

  * **“name and profile photo”** calls for mapping the claims that populate the console profile.

**Why This Is Correct**

Create a workforce identity pool and configure a provider that trusts the external IdP. Map a stable user identifier to `google.subject` and, if you grant access by group, map group membership to `google.groups`. Map the name to `google.display_name` and the photo URL to `google.profile_photo`. The console must be able to retrieve the URL to display the photo. (<https://docs.cloud.google.com/iam/docs/workforce-identity-federation>)

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** Service accounts represent workloads and cannot be used for browser-based sign-in. Impersonation lets an already authenticated principal act as the service account.

  * **Option C — Different Use Case.** Workload Identity Federation gives applications and pipelines access to Google Cloud resources. Employee sign-in to the federated console uses Workforce Identity Federation.

  * **Option D — Violates Requirement.** A Google group can organize accounts and receive IAM grants. Registering separate accounts with matching details does not establish sign-in through the external IdP or map its profile attributes.

**Exam Trap**

`google.display_name` and `google.profile_photo` personalize the console. IAM grants use identity attributes such as the mapped subject or group membership to determine access.

**Foundation Concept**

The IdP verifies the employee’s identity. Attribute mapping translates the IdP’s claims, and IAM determines which Google Cloud resources the employee can access.

**Real-World Connection**

An organization can map its IdP’s engineering group to Google Cloud IAM grants. When engineers sign in, they see their own names and photos and can access the projects assigned to that group.

**Memory Hook**

Workforce for people. Workload for software.

**30-Second Exam Takeaway**

For employee console access through an external IdP, use Workforce Identity Federation. Map the subject and any groups needed for access, plus `google.display_name` and `google.profile_photo` for personalization.

**Official References**

  * [**Google Cloud — Workforce Identity Federation**](https://docs.cloud.google.com/iam/docs/workforce-identity-federation) — Documents external workforce access and the supported identity and profile mappings. 

  * [Google Cloud — Workload Identity Federation ](https://docs.cloud.google.com/iam/docs/workload-identity-federation)— Describes federated access for applications and pipelines. 

  * [**Google Cloud — Best practices for using service accounts securely**](https://docs.cloud.google.com/iam/docs/best-practices-service-accounts) — Explains why service accounts are unsuitable for browser-based employee sign-in.

</details>

---

### Exam 5 · Q43

An ecommerce company is moving several applications to Google Cloud. The application you are migrating currently runs on a VM and has no dependencies on the VM’s operating system. You have built a container image from a Dockerfile and pushed it to Artifact Registry. Which deployment option minimizes infrastructure management and operational complexity?

- A. Run the container image on a Compute Engine VM.
- B. Deploy the container image to Cloud Run.
- C. Deploy the container image to a GKE Autopilot cluster.
- D. Deploy the container image to a GKE Standard cluster.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Deploy the container image to Cloud Run.

**Correct Answer**

**B. Deploy the container image to Cloud Run.**

**Exam Reasoning Explanation**

The deployment artifact is already available, and the application has no dependency on its current VM’s operating system. Cloud Run can run the image on managed infrastructure without requiring the team to administer VMs or Kubernetes resources.

**Key Exam Clues**

  * **“no dependencies on the VM’s operating system”** removes a reason to retain a VM-based deployment.

  * **“pushed it to Artifact Registry”** means the image is ready to reference during deployment.

  * **“minimizes infrastructure management and operational complexity”** favors a managed container runtime.

**Why This Is Correct**

Cloud Run can deploy a compatible image directly from Artifact Registry. For a request-driven service, Cloud Run manages the container instances and scales them with demand. The team can deploy the existing image and focus on application configuration. (<https://docs.cloud.google.com/run/docs/deploying>)

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Compute Engine can run the container, but the team must operate the VM and maintain its guest OS and container runtime.

  * **Option C — Technically Possible but Not Best.** GKE Autopilot manages nodes and cluster scaling, but the team still configures Kubernetes workloads and services. The scenario identifies no Kubernetes requirement.

  * **Option D — Technically Possible but Not Best.** GKE Standard offers more control over node pools and cluster settings, which adds operational responsibilities for this migration.

**Exam Trap**

A successfully built image still needs to meet the target platform’s runtime requirements. For example, a Cloud Run service’s ingress container must listen on `0.0.0.0` at the configured port.

**Foundation Concept**

Containerization makes the application portable. The deployment platform determines who manages the infrastructure that runs it.

**Real-World Connection**

The migration team can deploy the existing Artifact Registry image to Cloud Run, configure the service’s environment settings, and verify that it responds correctly before moving traffic.

**Memory Hook**

Already containerized and no cluster requirement? Think Cloud Run.

**30-Second Exam Takeaway**

When a compatible image is already in Artifact Registry and minimizing infrastructure management is the priority, deploy it directly to Cloud Run.

**Official References**

  * [**Google Cloud — Deploy container images to Cloud Run services**](https://docs.cloud.google.com/run/docs/deploying) — Documents direct deployment from Artifact Registry. 

  * [**Google Cloud — About GKE modes of operation**](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/choose-cluster-mode) — Compares the operational responsibilities of Autopilot and Standard. 

  * [Google Cloud — Cloud Run container runtime contract ](https://docs.cloud.google.com/run/docs/container-contract)— Defines the requirements an image must meet when deployed to Cloud Run.

</details>

---

### Exam 5 · Q45

You are deploying an application on a Windows Compute Engine VM. The application will connect to Cloud SQL through the Cloud SQL Auth Proxy. You have already created a dedicated service account for the VM and want to grant it only the permissions required for proxy connectivity. What should you do next?

- **A.** Grant the service account the Cloud SQL Editor role (`roles/cloudsql.editor`).
- **B.** Grant the service account the Cloud SQL Client role (`roles/cloudsql.client`) and start the proxy with `--unix-socket`.
- **C.** Grant the service account the Cloud SQL Viewer role (`roles/cloudsql.viewer`) and pass the instance connection name when starting the proxy.
- **D.** Grant the service account a custom role with `cloudsql.instances.connect` and `cloudsql.instances.get`. Start the proxy with the instance connection name and use a local TCP connection.

<details><summary>Answer &amp; explanation</summary>

**Correct:** **D.** Grant the service account a custom role with `cloudsql.instances.connect` and `cloudsql.instances.get`. Start the proxy with the instance connection name and use a local TCP connection.

**Correct Answer**

**D. Grant the service account a custom role with**`**cloudsql.instances.connect**`**and**`**cloudsql.instances.get**`**. Start the proxy with the instance connection name and use a local TCP connection.**

**Exam Reasoning Explanation**

The proxy needs permission to retrieve the target instance’s connection information and permission to connect. The Windows application also needs a supported way to reach the local proxy listener.

**Key Exam Clues**

  * **“Windows Compute Engine VM”** points to TCP for the local proxy listener.

  * **“dedicated service account”** identifies the identity the proxy should use.

  * **“only the permissions required for proxy connectivity”** limits the grant to the permissions the proxy needs.

**Why This Is Correct**

Attach the dedicated service account to the VM so the proxy can use its credentials. A custom role must include both `cloudsql.instances.get` and `cloudsql.instances.connect`. Pass the instance connection name in `PROJECT_ID:REGION:INSTANCE_ID` format when starting the proxy, then point the application at the proxy’s loopback TCP listener. (<https://github.com/GoogleCloudPlatform/cloud-sql-proxy>)

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** Cloud SQL Editor includes the connection permissions, but it also grants management capabilities such as updating or failing over an instance. The application only needs connectivity.

  * **Option B — Incorrect.** Cloud SQL Client is the appropriate predefined role for proxy connectivity, but the Cloud SQL Auth Proxy does not support Unix sockets on Windows.

  * **Option C — Incorrect.** Cloud SQL Viewer can read instance metadata but lacks `cloudsql.instances.connect`. Supplying the instance connection name does not grant that permission.

**Exam Trap**

A custom role that grants `cloudsql.instances.connect` alone is incomplete. The proxy also needs `cloudsql.instances.get`. The built-in Cloud SQL Client role already includes both.

**Foundation Concept**

IAM authorizes the proxy’s connection to the Cloud SQL instance. Database authentication and database-level permissions determine what the application can do after connecting.

**Real-World Connection**

On the Windows VM, start the proxy with the target instance connection name and configure the application’s database driver to use `127.0.0.1` and the proxy’s listening port.

**Memory Hook**

Get and connect. On Windows, use TCP.

**30-Second Exam Takeaway**

For Cloud SQL Auth Proxy on Windows, use a loopback TCP listener. Grant the VM service account Cloud SQL Client under normal circumstances, or include both `cloudsql.instances.get` and `cloudsql.instances.connect` when using a custom role.

**Official References**

  * [Google Cloud — Cloud SQL Auth Proxy repository ](https://github.com/GoogleCloudPlatform/cloud-sql-proxy)— Documents the two required IAM permissions and instance connection name syntax. 

  * [**Google Cloud — Connect to Cloud SQL from Compute Engine**](https://docs.cloud.google.com/sql/docs/mysql/connect-compute-engine) — Explains attached service account credentials and Windows socket support. 

  * [Google Cloud — Cloud SQL IAM roles ](https://docs.cloud.google.com/sql/docs/mysql/iam-roles)— Lists the permissions in Cloud SQL Client, Editor, and Viewer.

</details>

---

### Exam 5 · Q47

You are building a document-sharing platform that stores files in Cloud Storage. Users can share individual documents with recipients outside their organization. Each share must expire automatically after a configurable period. How should you grant access?

- **A.** Grant the Storage Object Viewer role on the bucket to `allAuthenticatedUsers`.
- **B.** Generate a signed download URL for each document being shared and set the URL’s expiration to the selected sharing period.
- **C.** Add the recipients to the Cloud Storage bucket’s access control list (ACL).
- **D.** Create signed policy documents for the bucket and set an expiration for each policy.

<details><summary>Answer &amp; explanation</summary>

**Correct:** **B.** Generate a signed download URL for each document being shared and set the URL’s expiration to the selected sharing period.

**Correct Answer**

**B. Generate a signed download URL for each document being shared and set the URL’s expiration to the selected sharing period.**

**Exam Reasoning Explanation**

The access grant must cover a specific document and expire by itself. A signed URL carries both the permitted operation and the expiration, so an external recipient can download the document without a bucket-level grant.

**Key Exam Clues**

  * **“individual documents”** calls for object-level access.

  * **“outside their organization”** favors a mechanism that works without granting recipients Cloud Storage permissions.

  * **“expire automatically after a configurable period”** calls for a grant with a built-in expiration.

**Why This Is Correct**

Use a signing identity that can read the object to generate a signed `GET` URL. The URL authorizes a download of that object during the configured validity period, and Cloud Storage rejects new requests using the link after it expires. A V4 signed URL can be configured with an expiration of up to seven days. (<https://docs.cloud.google.com/storage/docs/access-control/signed-urls>)

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** A bucket-level Storage Object Viewer grant to `allAuthenticatedUsers` gives a broad set of identities access to objects. It does not limit access to the selected document or give each share its own expiration.

  * **Option C — Technically Possible but Not Best.** ACLs grant access to identified principals. Their entries have no built-in expiration for a share, so the platform would need separate logic to remove them.

  * **Option D — Different Use Case.** Signed policy documents authorize browser uploads and constrain properties such as file size or content type. They do not provide a download grant for an existing object.

**Exam Trap**

A signed URL is a bearer credential. Anyone who obtains it can use it while it is valid, including someone who receives a forwarded copy.

**Foundation Concept**

A signed URL ties authorization to a specific resource, operation, and validity period. That lets the application share a private object without changing the bucket’s access policy for every recipient.

**Real-World Connection**

A user sharing a contract for two hours receives a signed download link for that contract alone. After two hours, a new request using the same link is rejected.

**Memory Hook**

One document, one signed link, one expiration.

**30-Second Exam Takeaway**

For temporary external downloads from Cloud Storage, generate an object-specific signed `GET` URL with the required expiration.

**Official References**

  * [**Google Cloud — Signed URLs**](https://docs.cloud.google.com/storage/docs/access-control/signed-urls) — Documents time-limited access, bearer behavior, and the V4 expiration limit. 

  * [**Google Cloud — Overview of Cloud Storage access control**](https://docs.cloud.google.com/storage/docs/access-control) — Compares IAM, ACLs, signed URLs, and signed policy documents. 

  * [Google Cloud — Cloud Storage access control lists ](https://docs.cloud.google.com/storage/docs/access-control/lists)— Explains how ACL entries grant permissions to users or groups.

</details>

---

### Exam 5 · Q48

A city environmental agency collects air-quality readings from thousands of devices. Each device uses `curl` once a minute to send readings to a REST API and receive a response. The API backends run in one Google Cloud region and use Premium Tier networking. Which design is best suited to reducing the devices’ daily average time to first byte (TTFB)?

- **A.** Run the API on Compute Engine VMs. Use a weighted round-robin Cloud DNS policy to distribute lookups among the VMs, and point devices to that DNS name.
- **B.** Run the API in a managed instance group. Attach the group to a Premium Tier global external Application Load Balancer, and point devices to the load balancer’s endpoint.
- **C.** Run the API in a managed instance group. Attach the group to an external passthrough Network Load Balancer, and point devices to the load balancer’s endpoint.
- **D.** Run the API on Compute Engine VMs. Publish the VM addresses in Cloud DNS for equal-weight round-robin distribution, and point devices to that DNS name.

<details><summary>Answer &amp; explanation</summary>

**Correct:** **B.** Run the API in a managed instance group. Attach the group to a Premium Tier global external Application Load Balancer, and point devices to the load balancer’s endpoint.

**Correct Answer**

**B. Run the API in a managed instance group. Attach the group to a Premium Tier global external Application Load Balancer, and point devices to the load balancer’s endpoint.**

**Exam Reasoning Explanation**

The daily average includes many short requests, so connection setup can contribute to TTFB. A global external Application Load Balancer accepts client connections at a nearby Google Front End and can reuse connections to the regional backends.

**Key Exam Clues**

  * **“uses**`**curl**`**once a minute”** makes connection setup relevant to repeated short requests.

  * **“REST API”** identifies an HTTP workload suited to an Application Load Balancer.

  * **“one Google Cloud region”** and **“Premium Tier networking”** allow an edge frontend while keeping the backends in one region.

**Why This Is Correct**

The global external Application Load Balancer terminates the device’s connection at a Google edge location near the client. It forwards the HTTP request over Google’s network and can reuse an existing backend connection, avoiding a fresh connection handshake to the VM for each new client connection. This can reduce TTFB, especially when devices are far from the backend region. (<https://docs.cloud.google.com/load-balancing/docs/tutorials/optimize-app-latency>)

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** Weighted round robin changes how often DNS returns each VM address. Devices still establish connections directly with the regional VMs.

  * **Option C — Technically Possible but Not Best.** A Premium Tier passthrough load balancer can receive traffic through a nearby Google edge location. The backend VM still terminates the device’s connection, so this design lacks the edge proxy’s connection reuse.

  * **Option D — Different Use Case.** Equal-weight DNS distribution spreads lookups among the VM addresses. It provides neither edge connection termination nor a pool of reusable backend connections.

**Exam Trap**

Traffic entering Google’s network near a device and the device’s connection terminating there are two different things. A Premium Tier passthrough load balancer can do the former. The global external Application Load Balancer does both.

**Foundation Concept**

TTFB includes time spent establishing the connection, sending the request, and waiting for the backend to begin responding. Edge termination can reduce connection setup time. Backend processing time still contributes to the result.

**Real-World Connection**

Measure `curl`’s `time_starttransfer` from representative monitoring sites over a full day. Devices already close to the backend region may see little improvement, so use the measured daily average to validate the design.

**Memory Hook**

DNS selects an address. Passthrough forwards packets. A global Application Load Balancer terminates connections at the edge.

**30-Second Exam Takeaway**

For short HTTP requests to regional backends, a Premium Tier global external Application Load Balancer can reduce TTFB through nearby connection termination and backend connection reuse. Validate the gain from the devices’ actual networks.

**Official References**

  * [Google Cloud — Optimize application latency with load balancing ](https://docs.cloud.google.com/load-balancing/docs/tutorials/optimize-app-latency)— Compares TTFB for direct VM connections, passthrough load balancing, and external Application Load Balancing. 

  * [Google Cloud — External Application Load Balancer overview ](https://docs.cloud.google.com/load-balancing/docs/https)— Documents Premium Tier routing to a Google Front End near the client. 

  * [Google Cloud — Cloud DNS routing policies and health checks ](https://docs.cloud.google.com/dns/docs/routing-policies-overview)— Explains how weighted round robin controls DNS responses.

</details>

---

### Exam 5 · Q49

You are building an API that accepts requests over gRPC and publishes them as messages for downstream services to process asynchronously. You want to expose the API while keeping infrastructure management to a minimum. Which deployment should you choose?

- **A.** Run the API as a Cloud Run service. Create a Pub/Sub topic and have the API publish request messages to it.
- **B.** Run the API on App Engine. Create a Pub/Sub topic and have the API publish request messages to it.
- **C.** Run the API on a Compute Engine VM. Provision a Kafka cluster and have the API produce request messages to Kafka.
- **D.** Run the API on a Google Kubernetes Engine (GKE) cluster. Provision a Kafka cluster and have the API produce request messages to Kafka.

<details><summary>Answer &amp; explanation</summary>

**Correct:** **A.** Run the API as a Cloud Run service. Create a Pub/Sub topic and have the API publish request messages to it.

**Correct Answer**

**A. Run the API as a Cloud Run service. Create a Pub/Sub topic and have the API publish request messages to it.**

**Exam Reasoning Explanation**

The client-facing API needs a runtime that can serve native gRPC. The downstream services need a message broker they can consume from independently. Cloud Run and Pub/Sub meet those needs without requiring your team to provision VMs, Kubernetes infrastructure, or Kafka brokers.

**Key Exam Clues**

  * **“accepts requests over gRPC”** calls for native gRPC support on the API runtime.

  * **“downstream services to process asynchronously”** points to publishing messages for subscribers.

  * **“keeping infrastructure management to a minimum”** favors managed compute and messaging.

**Why This Is Correct**

Cloud Run supports unary and streaming gRPC. The API can publish each accepted request to a Pub/Sub topic and return once publication succeeds, without waiting for downstream processing. Give each service that needs its own copy a separate subscription. If the API uses streaming gRPC, configure the Cloud Run service for HTTP/2. (<https://docs.cloud.google.com/run/docs/triggering/grpc>)

**Why the Other Options Are Not the Best Fit**

  * **Option B — Incorrect.** Pub/Sub meets the messaging requirement, but App Engine’s request path translates incoming HTTP/2 requests to HTTP/1.1 before forwarding them to the app. That path does not preserve the native gRPC interface.

  * **Option C — Technically Possible but Not Best.** A VM can host the gRPC server, and Kafka can carry the messages. This design adds VM and Kafka infrastructure to provision and manage.

  * **Option D — Technically Possible but Not Best.** GKE can host the gRPC API, and Kafka supports asynchronous messaging. The cluster-based design adds operational work that Cloud Run and Pub/Sub avoid.

**Exam Trap**

Publishing to a topic and receiving a push delivery are separate actions. The API publishes the request. A downstream service chooses how to receive it through its subscription.

**Foundation Concept**

Separate subscriptions let different services process the same message independently. Multiple consumers sharing one subscription can divide that subscription’s work.

**Real-World Connection**

An intake API can publish a request once, then let an audit service and a processing service consume it from separate subscriptions at their own pace.

**Memory Hook**

Cloud Run serves gRPC. Pub/Sub hands off the work.

**30-Second Exam Takeaway**

Use Cloud Run for a managed gRPC endpoint and Pub/Sub for asynchronous processing. Create separate subscriptions for downstream services that each need to receive the message.

**Official References**

  * [**Google Cloud — Using gRPC with Cloud Run**](https://docs.cloud.google.com/run/docs/triggering/grpc) — Documents native gRPC support and the HTTP/2 requirement for streaming. 

  * [**Google Cloud — Build a one-to-many Pub/Sub system**](https://docs.cloud.google.com/pubsub/docs/building-pubsub-messaging-system) — Shows how one publisher can deliver messages to independent subscribers. 

  * [Google Cloud — How App Engine handles requests ](https://docs.cloud.google.com/appengine/docs/standard/how-requests-are-handled)— Documents translation from HTTP/2 to HTTP/1.1 before requests reach the application.

</details>

---

### Exam 5 · Q50

Your infrastructure team creates and manages development VMs in Compute Engine using the Google Cloud console and the `gcloud` CLI. Every VM must have the required compliance labels. Missing labels need to be added automatically without changing how the team provisions VMs. Which approach scales best?

- A. Regularly review the Compute Engine VM inventory for missing labels and add them through the Google Cloud console.
- B. Use Cloud Scheduler to run a script that periodically scans all Compute Engine VMs and adds any missing labels.
- C. Configure an Eventarc trigger to invoke a Cloud Run function when Cloud Audit Logs records a VM creation. Have the function check the new VM and add any missing required labels.
- D. Provision VMs with Terraform and use `gcloud beta terraform vet` with a policy that requires labels on each VM in the plan.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Configure an Eventarc trigger to invoke a Cloud Run function when Cloud Audit Logs records a VM creation. Have the function check the new VM and add any missing required labels.

**Correct Answer**

**C. Configure an Eventarc trigger to invoke a Cloud Run function when Cloud Audit Logs records a VM creation. Have the function check the new VM and add any missing required labels.**

**Exam Reasoning Explanation**

Both provisioning paths produce Compute Engine creation audit logs. The same event-driven function can remediate VMs created through either path, and it checks only the VM involved in each event.

**Key Exam Clues**

  * **“Google Cloud console and the**`**gcloud**`**CLI”** means the solution must cover both provisioning paths.

  * **“added automatically”** requires a corrective action after creation.

  * **“without changing how the team provisions VMs”** favors reacting to an existing audit event.

  * **“scales best”** favors checking the affected VM over repeatedly scanning the fleet.

**Why This Is Correct**

Filter the Eventarc trigger for Compute Engine instance-creation audit logs and send matching events to the Cloud Run function. After creation succeeds, the function reads the VM’s current labels, merges in the missing required labels, and updates the VM only if needed. This makes repeated delivery of the same event safe. (<https://docs.cloud.google.com/eventarc/standard/docs/functions/create-triggers>)

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Manual reviews and corrections require more staff time as the VM fleet grows.

  * **Option B — Technically Possible but Not Best.** A scheduled scan can correct labels, but it repeatedly checks compliant VMs and leaves new omissions in place until the next run.

  * **Option D — Violates Requirement.** `gcloud beta terraform vet` validates Terraform plans. Requiring it changes the provisioning workflow, and it does not remediate VMs created through the console or CLI.

**Exam Trap**

A VM creation trigger covers new VMs. Pre-existing omissions and labels removed later require a separate detection path.

**Foundation Concept**

Compute Engine label updates use the current label fingerprint. Read the existing labels and merge the required additions before submitting the update so unrelated labels are preserved.

**Real-World Connection**

If a developer creates a VM from the console and omits `environment=dev`, the function can add that label after creation while preserving labels already set on the VM.

**Memory Hook**

A VM creation event triggers a check of that VM.

**30-Second Exam Takeaway**

When provisioning must stay as it is, use Eventarc to route VM creation audit events to a Cloud Run function. Check the affected VM and apply only the missing labels.

**Official References**

  * [**Google Cloud — Create a trigger for Cloud Run functions**](https://docs.cloud.google.com/eventarc/standard/docs/functions/create-triggers) — Documents routing matching audit log events to a function.

  * [Google Cloud — Organize Compute Engine resources using labels ](https://docs.cloud.google.com/compute/docs/labeling-resources)— Describes reading labels and updating them with the current label fingerprint. 

  * [Google Cloud — Validate Terraform policies ](https://docs.cloud.google.com/docs/terraform/policy-validation/validate-policies)— Documents which plans `gcloud beta terraform vet` checks.

</details>

---

### Exam 5 · Q52

Your application uses Bigtable. Its app profile directs all requests to one cluster, and the application relies on manual failover to another cluster when the primary becomes unavailable. You want Bigtable access to remain available during a cluster outage without relying on that manual switch. What should you do?

- A. Run a Dataflow template that uses the Bigtable connector for Apache Beam to stream data changes.
- B. Add a Memcached layer so the application checks the cache first and queries Bigtable on a cache miss.
- C. Change the application’s Bigtable app profile to use multi-cluster routing.
- D. Increase the number of connections in the Bigtable client’s connection pool.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Change the application’s Bigtable app profile to use multi-cluster routing.

**Correct Answer**

**C. Change the application’s Bigtable app profile to use multi-cluster routing.**

**Exam Reasoning Explanation**

The failure occurs at the cluster level. The application needs a routing policy that can send requests to another cluster when its usual target is unavailable. Multi-cluster routing moves that decision into Bigtable.

**Key Exam Clues**

  * **“directs all requests to one cluster”** identifies the single-cluster routing policy.

  * **“manual failover to another cluster”** indicates that another cluster is already available as a failover target.

  * **“without relying on that manual switch”** calls for automatic failover.

**Why This Is Correct**

Configure the app profile to route across at least two eligible clusters in the same replicated Bigtable instance. Bigtable normally routes to the nearest eligible cluster and automatically uses another available cluster if that target becomes unavailable. The application can keep using the same app profile. (<https://docs.cloud.google.com/bigtable/docs/routing>)

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** Dataflow and the Beam connector process Bigtable change records. They do not redirect the application’s live reads and writes during a cluster outage.

  * **Option B — Different Use Case.** Memcached can reduce the time needed to serve cached reads. Cache misses and writes still depend on the Bigtable routing policy.

  * **Option D — Different Use Case.** A larger connection pool can help when client connections are saturated. It leaves requests pinned to the cluster selected by the app profile.

**Exam Trap**

Multi-cluster routing improves availability with an eventual-consistency trade-off. A cluster receiving traffic after failover may briefly return older data if recent writes have yet to replicate.

**Foundation Concept**

Replication makes data available in multiple clusters. The app profile determines which clusters can serve application requests and whether Bigtable can switch between them automatically.

**Real-World Connection**

If the cluster nearest the application becomes unhealthy, Bigtable can serve requests from another eligible cluster while the first recovers. The operations team can observe the failover without initiating it.

**Memory Hook**

Replication copies data. Multi-cluster routing switches traffic.

**30-Second Exam Takeaway**

For automatic Bigtable cluster failover, use multi-cluster routing in an app profile for a replicated instance. Verify that the application can tolerate eventual consistency across clusters.

**Official References**

  * [**Google Cloud — Bigtable routing options**](https://docs.cloud.google.com/bigtable/docs/routing) — Documents automatic failover and the consistency trade-off. 

  * [**Google Cloud — Bigtable connection pools**](https://docs.cloud.google.com/bigtable/docs/connection-pools) — Explains client-side connection reuse and concurrency. 

  * [**Google Cloud — Stream Bigtable changes with Dataflow**](https://docs.cloud.google.com/bigtable/docs/change-streams-use-dataflow) — Describes reading change streams with the Beam connector.

</details>

---

### Exam 5 · Q53

Your application shares PDFs containing time-sensitive information. The files are stored in Cloud Storage. Users may access only the PDFs they are authorized to view, and they must be able to request permission to read, write, or delete those files for 24 hours. Some application users do not have a Google account. How should you provide access to the objects?

- A. Grant users the Service Account Token Creator IAM role so they can impersonate the application’s service account. Grant that service account the Cloud Storage User IAM role on the bucket and rotate its key every 24 hours.
- B. Have the application generate signed URLs that expire after 24 hours. Share each URL with the authorized user for the specific PDF and requested operation.
- C. Create a service account with access to the PDFs and set its keys to expire after 24 hours. Give users a download link to the key file and have them authenticate with it.
- D. Grant the Storage Object User IAM role to users who request access to the PDFs. Use an IAM condition to end their access after 24 hours.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Have the application generate signed URLs that expire after 24 hours. Share each URL with the authorized user for the specific PDF and requested operation.

**Correct Answer**

**B. Have the application generate signed URLs that expire after 24 hours. Share each URL with the authorized user for the specific PDF and requested operation.**

**Exam Reasoning Explanation**

The application can check whether a user is allowed to perform the requested operation on the selected PDF. It can then issue a temporary URL scoped to that object and operation, even if the user has no Google account.

**Key Exam Clues**

  * **“only the PDFs they are authorized to view”** calls for access scoped to individual objects.

  * **“read, write, or delete”** means the access mechanism must support the requested operation.

  * **“for 24 hours”** sets the expiration for each grant.

  * **“do not have a Google account”** means the application must support users who cannot authenticate directly to Cloud Storage with a Google account.

**Why This Is Correct**

After verifying authorization, the application uses a signing identity with the required Cloud Storage permission to sign a URL for one object and HTTP method. For example, it signs `GET` for reading, `PUT` for writing, or `DELETE` for deleting. The recipient can use the URL without signing in to Google until the URL expires. (<https://docs.cloud.google.com/storage/docs/access-control/signed-urls>)

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** Impersonation requires a supported authenticated identity and lets the caller act with the service account’s permissions. Rotating the key daily does not scope each user’s grant to a specific PDF and operation.

  * **Option C — Violates Requirement.** A downloaded key lets the recipient authenticate as the service account and use its permissions until the key expires. The key is broader than the individual PDF request.

  * **Option D — Incorrect.** An IAM condition can limit the duration of a role binding, but the user still needs an identity recognized by IAM. This option provides no access path for application users without such an identity.

**Exam Trap**

A signed URL is a bearer credential. Anyone who obtains it can use it until it expires, so the application should verify access before issuing it and deliver it only to the authorized requester.

**Foundation Concept**

The signature binds a request to a resource, an HTTP method, and an expiration. Changing the object or method invalidates the signature.

**Real-World Connection**

If a user is approved to replace `notice.pdf`, the application can issue a `PUT` URL for that object. The same URL cannot be reused to delete it.

**Memory Hook**

Sign one object, one operation, and one expiration.

**30-Second Exam Takeaway**

Use signed URLs when an application must grant temporary access to a Cloud Storage object without requiring a Google account. Check authorization before signing and scope the URL to the requested action.

**Official References**

  * [**Google Cloud — Signed URLs**](https://docs.cloud.google.com/storage/docs/access-control/signed-urls) — Documents time-limited read, write, and delete access for recipients who do not need their own Google account. 

  * [Google Cloud — Best practices for managing service account keys ](https://docs.cloud.google.com/iam/docs/best-practices-for-managing-service-account-keys)— Explains how a private key lets its holder authenticate as the service account. 

  * [Google Cloud — Overview of IAM Conditions ](https://docs.cloud.google.com/iam/docs/conditions-overview)— Shows how a time condition limits access granted through an IAM role binding.

</details>

---

### Exam 5 · Q54

Your infrastructure team uses HCP Terraform and Terraform configuration files to manage Google Cloud resources. You need to configure authentication to Google Cloud APIs for the infrastructure-as-code pipeline. You want a secure approach that requires as few configuration changes as possible. What should you do?

- A. Create a Google Cloud service account with the permissions needed to manage the resources. Import its key into HCP Terraform and use it to authenticate to Google Cloud APIs.
- B. Configure HCP Terraform to use Workload Identity Federation to authenticate to Google Cloud APIs.
- C. Install Terraform on a Compute Engine VM. Attach a service account with the permissions needed to manage the Google Cloud resources.
- D. Run Terraform on Google Kubernetes Engine (GKE) using a Kubernetes service account. Configure Workload Identity Federation for GKE so the workload can impersonate a Google Cloud service account.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Configure HCP Terraform to use Workload Identity Federation to authenticate to Google Cloud APIs.

**Correct Answer**

**B. Configure HCP Terraform to use Workload Identity Federation to authenticate to Google Cloud APIs.**

**Exam Reasoning Explanation**

HCP Terraform supports dynamic credentials for the Google Cloud provider. The team can keep its existing execution platform and authenticate each run with short-lived credentials, avoiding the need to store and rotate a service account key.

**Key Exam Clues**

  * **“uses HCP Terraform”** identifies the existing platform that runs Terraform.

  * **“a secure approach”** favors short-lived credentials over a persistent key.

  * **“as few configuration changes as possible”** favors enabling federation in the existing workspace.

**Why This Is Correct**

Configure a Google Cloud workload identity provider to trust OpenID Connect (OIDC) tokens from the HCP Terraform organization, then enable dynamic provider credentials in the workspace. Each run exchanges its workload identity token for short-lived Google Cloud credentials. IAM determines which resources the run can manage. (<https://docs.cloud.google.com/iam/docs/workload-identity-federation-with-deployment-pipelines)>

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** A service account key can authenticate HCP Terraform, but it introduces a persistent credential that the team must protect and rotate.

  * **Option C — Technically Possible but Not Best.** An attached service account gives Terraform keyless authentication on Compute Engine, but this option moves execution to a VM the team must manage.

  * **Option D — Technically Possible but Not Best.** Workload Identity Federation for GKE supports service account impersonation, but this option requires moving Terraform execution to GKE and configuring the Kubernetes workload identity.

**Exam Trap**

Several options provide keyless authentication. The existing execution platform determines which one requires the fewest changes.

**Foundation Concept**

Federation establishes which external workload can authenticate. IAM grants determine what that workload can do after authentication.

**Real-World Connection**

A team can restrict federation to its production HCP Terraform workspace and give that workspace’s run identity only the permissions required to deploy production resources.

**Memory Hook**

Keep the workspace. Federate the run identity.

**30-Second Exam Takeaway**

For HCP Terraform runs that need Google Cloud API access, enable dynamic credentials through Workload Identity Federation. Scope trust to the intended organization and workspace, and grant only the permissions the run needs.

**Official References**

  * [Google Cloud — Configure Workload Identity Federation with deployment pipelines ](https://docs.cloud.google.com/iam/docs/workload-identity-federation-with-deployment-pipelines)— Documents OIDC-based federation for HCP Terraform and how to restrict trust to an organization or workspace. 

  * [**HashiCorp — Use dynamic credentials with the GCP provider in HCP Terraform**](https://developer.hashicorp.com/terraform/cloud-docs/dynamic-provider-credentials/gcp-configuration) — Lists the workspace settings for enabling dynamic credentials.

  * [Google Cloud — Best practices for managing service account keys ](https://docs.cloud.google.com/iam/docs/best-practices-for-managing-service-account-keys)— Explains the risks and operational responsibilities of user-managed keys.

</details>

---

### Exam 5 · Q55

A concert venue sells event tickets through its website. When a customer submits a request for a selected seat, the website must immediately confirm whether the seat was successfully reserved. How should you design the ticket ordering process?

- A. Publish the reservation request to a Pub/Sub topic. Use Eventarc to deliver the message to the reservation service on Google Kubernetes Engine (GKE).
- B. Add the reservation request to a Cloud Tasks queue. Have the queued task start a Workflows execution that processes the reservation.
- C. Send the reservation request as an HTTP `POST` to an Application Load Balancer. Configure the load balancer to forward the request to a reservation service running in a Compute Engine managed instance group.
- D. Write the reservation request to a Cloud Storage bucket. Use an object creation event to invoke the Cloud Run service that processes the order.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Send the reservation request as an HTTP `POST` to an Application Load Balancer. Configure the load balancer to forward the request to a reservation service running in a Compute Engine managed instance group.

**Correct Answer**

**C. Send the reservation request as an HTTP**`**POST**`**to an Application Load Balancer. Configure the load balancer to forward the request to a reservation service running in a Compute Engine managed instance group.**

**Exam Reasoning Explanation**

The website needs the reservation outcome while the customer is waiting. A synchronous HTTP request lets the backend check availability, attempt the reservation, and return the outcome in the same request.

**Key Exam Clues**

  * **“immediately confirm”** indicates that the website needs a response during the customer’s interaction.

  * **“successfully reserved”** makes the completed reservation the condition for confirmation.

**Why This Is Correct**

The Application Load Balancer forwards the `POST` to the backend and returns its HTTP response. The reservation service can confirm success after saving the reservation or report that the seat is unavailable. (<https://docs.cloud.google.com/load-balancing/docs/https/setup-global-ext-https-compute>)

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** Pub/Sub and Eventarc deliver the request asynchronously. Publishing the message confirms acceptance by Pub/Sub, while the GKE service processes the reservation separately.

  * **Option B — Different Use Case.** Cloud Tasks queues work for later dispatch. The result of the Workflows execution comes after the initial enqueue operation.

  * **Option D — Different Use Case.** The upload response confirms that Cloud Storage saved the object. The Cloud Run service processes the order separately when it receives the event.

**Exam Trap**

An acknowledgment that a request was accepted can arrive immediately even when the reservation is still pending.

**Foundation Concept**

In synchronous request-response processing, the client waits for the backend to return the operation’s outcome. In asynchronous processing, the initial response can arrive before the operation finishes.

**Real-World Connection**

If two customers request the same seat at once, the backend can use a database transaction to reserve it for one customer and return an unavailable response to the other.

**Memory Hook**

Confirm the seat when the reservation commits.

**30-Second Exam Takeaway**

When the customer needs the outcome immediately, send the request directly to the backend and return the result in the original HTTP response.

**Official References**

  * [Google Cloud documents how to configure an Application Load Balancer with a Compute Engine managed instance group backend. ](https://docs.cloud.google.com/load-balancing/docs/https/setup-global-ext-https-compute)

  * [Cloud Tasks explains its asynchronous dispatch model and why it is unsuitable when a user is waiting for the result. ](https://docs.cloud.google.com/tasks/docs/dual-overview)

  * [Eventarc Standard describes asynchronous event delivery to service destinations. ](https://docs.cloud.google.com/eventarc/standard/docs)

</details>

---

### Exam 5 · Q57

Your application runs on Google Kubernetes Engine (GKE) and needs to call a REST service deployed to two GKE clusters in different regions. You need to configure both the connection to the service and its backend health checks. What should you do? (Choose two.)

- A. Allow inbound health check traffic to the REST backends from the GKE control plane’s IP ranges.
- B. Connect the application to the REST service by using Cloud Service Mesh with proxyless gRPC.
- C. Allow inbound health check traffic to the REST backends from the Google Cloud health check probe IP ranges.
- D. Allow inbound health check traffic to the REST backends from the GKE Service IP ranges.
- E. Connect the application to the REST service by using Cloud Service Mesh with sidecar proxies.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Allow inbound health check traffic to the REST backends from the Google Cloud health check probe IP ranges. **|** E. Connect the application to the REST service by using Cloud Service Mesh with sidecar proxies.

**Correct Answer**

**C. Allow inbound health check traffic to the REST backends from the Google Cloud health check probe IP ranges.**

**E. Connect the application to the REST service by using Cloud Service Mesh with sidecar proxies.**

**Exam Reasoning Explanation**

The two choices address different traffic flows. Envoy sidecars route the application’s HTTP requests to the REST backends. An ingress firewall rule lets Google Cloud’s health check probes reach those backends.

**Key Exam Clues**

  * **“REST service”** points to HTTP routing through an Envoy sidecar.

  * **“two GKE clusters in different regions”** means the mesh needs to route to backends in both clusters.

  * **“backend health checks”** identifies the traffic that the firewall must allow from Google Cloud’s probers.

**Why This Is Correct**

Cloud Service Mesh configures Envoy sidecars to route HTTP requests to the backend service. Associate a health check with that backend service and allow its probes to reach the configured port. For the documented IPv4 Envoy setup, the probe source ranges are `35.191.0.0/16` and `130.211.0.0/22`. (<https://docs.cloud.google.com/service-mesh/docs/service-routing/security-envoy-setup>)

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** GKE control plane IP ranges support cluster management traffic. Google Cloud backend health checks originate from dedicated probers.

  * **Option B — Incorrect.** Proxyless gRPC relies on a supported gRPC client that receives mesh configuration directly. The service in this scenario exposes a REST interface.

  * **Option D — Incorrect.** A GKE Service IP provides a destination for clients. It does not identify the source of Google Cloud’s health check probes.

**Exam Trap**

Application requests and health checks can reach the same backend from different sources. Allowing application traffic alone can leave the probes blocked and the backend marked unhealthy.

**Foundation Concept**

The mesh distributes routing configuration to the sidecars. Backend health checks independently assess endpoint availability and inform routing decisions.

**Real-World Connection**

If the REST endpoints in one region stop responding to health checks, the mesh can route new requests to healthy endpoints in the other region.

**Memory Hook**

REST requests use sidecars. Health checks use prober IPs.

**30-Second Exam Takeaway**

Use Cloud Service Mesh sidecars for REST traffic. For backend health checks, allow ingress from the documented Google Cloud probe ranges on the configured health check port.

**Official References**

  * [**Google Cloud — Set up service security with Envoy**](https://docs.cloud.google.com/service-mesh/docs/service-routing/security-envoy-setup) — Shows how to associate a health check with a mesh backend service and allow the probe IP ranges. 

  * [Google Cloud — Set up Envoy proxies with HTTP services ](https://docs.cloud.google.com/service-mesh/docs/service-routing/set-up-envoy-http-mesh)— Explains how Envoy sidecars receive mesh configuration and route HTTP requests to backend services. 

  * [**Google Cloud — Cloud Service Mesh with proxyless gRPC services overview**](https://docs.cloud.google.com/service-mesh/docs/service-routing/proxyless-overview) — Describes how supported gRPC clients receive mesh configuration directly.

</details>

---

### Exam 6 · Q1

You are building a new application whose internal microservices run on Cloud Run. The services exchange a high volume of requests, and some calls need to deliver large sets of records incrementally. Which approach best minimizes service-to-service latency while supporting high throughput?

- A. Use REST for service-to-service calls and configure Apigee rate limits to protect high-priority traffic during bursts.
- B. Enable end-to-end HTTP/2 on the Cloud Run services. Use gRPC for service-to-service calls and streaming RPCs for large results delivered incrementally.
- C. Use HTTP REST for service-to-service calls. Paginate large results and add indexes to speed up database queries.
- D. Use SOAP for service-to-service calls. Exchange XML messages and define a SOAP contract for each service.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Enable end-to-end HTTP/2 on the Cloud Run services. Use gRPC for service-to-service calls and streaming RPCs for large results delivered incrementally.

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

</details>

---

### Exam 6 · Q5

Your customer support chat service runs on Cloud Run. It saves each completed conversation as a uniquely named text file in a private Cloud Storage bucket. Before the chat window closes, the service gives the customer a download link. The link must work without a Google Cloud sign-in and expire 2 hours after it is issued. Which approach follows Google-recommended security practices?

- A. Generate a V4 signed URL for reading the individual transcript object. Set the URL to expire after 2 hours.
- B. Grant `allUsers` the Storage Object Viewer role on the transcript bucket. Delete each transcript 2 hours after it is created.
- C. Create a separate Cloud Storage bucket for each customer. Grant the customer read access through an IAM condition that expires after 2 hours.
- D. Use object ACLs to grant `allUsers` `READER` access to each transcript. Delete each transcript 2 hours after it is created.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Generate a V4 signed URL for reading the individual transcript object. Set the URL to expire after 2 hours.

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

</details>

---

### Exam 6 · Q6

Your company records stock prices in an internal database and needs an API to serve current quotes. Most requests are for a small subset of stock symbols. Clients need the quote in the same HTTP response and can tolerate a brief, defined delay in seeing price updates. Which design best minimizes response latency as read traffic grows?

- A. Store the entire stock dataset in Memorystore for Redis and serve every quote request directly from Redis.
- B. Cache frequently requested quotes in Memorystore for Redis. Check Redis first and query the internal database when the requested quote is missing or expired.
- C. Store the stock dataset in a BigQuery table and run a query against that table for each incoming quote request.
- D. Store the stock dataset in Bigtable and publish each request to Pub/Sub for a worker to retrieve the quote before the API responds.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Cache frequently requested quotes in Memorystore for Redis. Check Redis first and query the internal database when the requested quote is missing or expired.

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

</details>

---

### Exam 6 · Q11

Your internal applications run on Cloud Run and read database credentials from Secret Manager. Each application refreshes its credentials at runtime and can cache them for up to 15 minutes. Each database account accepts one password at a time, and you can create a second account with equivalent privileges. How should you rotate the credentials without interrupting service?

- A. Read the `latest` secret version when each Cloud Run instance starts. Keep that credential for the lifetime of the instance and let new instances pick up the updated value.
- B. Change the existing database account’s password and publish it as a new secret version. Pin the new version in the application configuration and deploy it during a maintenance window.
- C. Change the existing database account’s password and publish it as a new secret version. Have running instances read `latest` when their 15-minute cache expires.
- D. Create a second database account and publish its username and password as a new secret version. Refresh `latest` at cache expiry and retire the first account after all instances switch.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Create a second database account and publish its username and password as a new secret version. Refresh `latest` at cache expiry and retire the first account after all instances switch.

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

</details>

---

### Exam 6 · Q12

You are building a temporary image-hosting service for users worldwide. Each uploaded image can be up to 20 MB and must become eligible for automatic deletion 10 days after upload. Deleted images do not need to be recoverable. Which storage design meets these requirements at the lowest cost?

- A. Store the images in Spanner. Configure a row deletion policy that expires each row 10 days after its creation timestamp.
- B. Store the images in Bigtable. Configure age-based garbage collection on the image column family to expire cells after 10 days.
- C. Store each image as an object in a Cloud Storage bucket using Standard storage. Configure an Object Lifecycle Management `Delete` rule with an `age` of 10 days.
- D. Store the images in Firestore. Use Cloud Scheduler to invoke a Cloud Run service that queries for and deletes documents at least 10 days old.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Store each image as an object in a Cloud Storage bucket using Standard storage. Configure an Object Lifecycle Management `Delete` rule with an `age` of 10 days.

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

</details>

---

### Exam 6 · Q13

You are deploying a microservices application to Google Kubernetes Engine (GKE). One microservice downloads files from a Cloud Storage bucket. An existing IAM service account has the Storage Object Viewer role on the project that contains the bucket, and the microservice must use that account’s permissions. Workload Identity Federation for GKE is enabled on the node pool where the Pods run. How should you configure the microservice’s access?

- A. Create a Kubernetes ServiceAccount for the microservice. Allow it to impersonate the existing IAM service account, annotate it with the IAM service account’s email, and assign it to the microservice’s Pods.
- B. Assign the IAM service account to the node pool. Encrypt its service account key file with a symmetric cipher, store it on a persistent volume, and keep the encryption key in Secret Manager.
- C. Create a Kubernetes ServiceAccount and put a base64-encoded IAM service account key file in a Kubernetes Secret. Annotate the Secret with the Kubernetes ServiceAccount and assign that ServiceAccount to the Pods.
- D. Assign the IAM service account to the node pool and configure the microservice to use Application Default Credentials to access Cloud Storage.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Create a Kubernetes ServiceAccount for the microservice. Allow it to impersonate the existing IAM service account, annotate it with the IAM service account’s email, and assign it to the microservice’s Pods.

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

</details>

---

### Exam 6 · Q14

Your `ecom-web-app` application runs on three GKE clusters in the same Google Cloud project: `ecom-web-app-dev`, `ecom-web-app-qa`, and `ecom-web-app-prod`. The production cluster must block application images at admission unless the release pipeline has approved them. This requirement applies only to production. What should you do?

- A. Enable Binary Authorization with a project-wide attestation rule and exempt the image paths used by the development and QA clusters.
- B. Scan container images in Artifact Registry for vulnerabilities and tag image versions that fail the scan as `untrusted`.
- C. Trigger a Cloud Run function after each Cloud Build image build to verify the image and publish only approved images to Artifact Registry.
- D. Enable Binary Authorization enforcement and define a `clusterAdmissionRules` entry that requires release attestations for `ecom-web-app-prod`.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Enable Binary Authorization enforcement and define a `clusterAdmissionRules` entry that requires release attestations for `ecom-web-app-prod`.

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

</details>

---

### Exam 6 · Q15

Users of your chat application upload profile pictures to Cloud Storage. After each upload completes, the application must scan the image for adult or violent content and flag it if it exceeds the application’s moderation thresholds. You plan to add watermarking and compression later. Which design minimizes orchestration and operational effort while making processing steps easy to add or remove?

- A. Trigger a Cloud Run function on each upload and publish a message to Pub/Sub. Deploy GKE subscribers that call the Cloud Vision API and record the moderation result.
- B. Trigger a Cloud Run function on each upload. Have the function coordinate Cloud Run services that call the Cloud Vision API and record the moderation result.
- C. Configure Eventarc to start a workflow when Cloud Storage finalizes an upload. Define workflow steps that invoke Cloud Run functions to scan the image with the Cloud Vision API and record the moderation result.
- D. Store uploads in a temporary Cloud Storage bucket. Have the application backend fetch each new image, call the Cloud Vision API, and record the moderation result.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Configure Eventarc to start a workflow when Cloud Storage finalizes an upload. Define workflow steps that invoke Cloud Run functions to scan the image with the Cloud Vision API and record the moderation result.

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

</details>

---

### Exam 6 · Q18

You are designing a public API backed by microservices on GKE. Clients use OAuth 2.0 bearer tokens, and requests with a valid token that lacks the required scope must receive HTTP `403 Forbidden`. The API also needs DDoS protection and filtering for SQL injection and cross-site scripting (XSS). Which architecture meets these requirements?

- A. Expose Apigee through an external Application Load Balancer protected by Cloud Armor. Enforce OAuth 2.0 token and scope checks in Apigee before forwarding requests to GKE.
- B. Put an external Application Load Balancer with Cloud Armor and reCAPTCHA in front of GKE, and route requests directly to the application.
- C. Run Apache HTTP Server on Cloud Run as a public reverse proxy and configure it to forward valid requests to the API on GKE.
- D. Configure Cloud Service Mesh with an OpenID Connect identity provider, expose the API through an Istio ingress gateway, and restrict ingress with VPC firewall rules.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Expose Apigee through an external Application Load Balancer protected by Cloud Armor. Enforce OAuth 2.0 token and scope checks in Apigee before forwarding requests to GKE.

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

</details>

---

### Exam 6 · Q19

You are compiling a compliance report that requires current Artifact Analysis vulnerability findings for a specific set of container images. The images are still in Artifact Registry, but they have not been pulled in more than 30 days and their findings are stale. What should you do?

- A. Search Cloud Trace for spans containing the original vulnerability findings.
- B. Create a Pub/Sub pull subscription to receive Artifact Analysis notifications for the images.
- C. Search Cloud Storage buckets for archived Artifact Analysis scan files.
- D. Pull the affected images from Artifact Registry or push them again, then retrieve the refreshed vulnerability findings.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Pull the affected images from Artifact Registry or push them again, then retrieve the refreshed vulnerability findings.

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

</details>

---

### Exam 6 · Q20

A Python job processes millions of customer record files in a dedicated Cloud Storage bucket. The job must permanently delete the files as soon as processing finishes and confirm deletion before reporting success. You need to reuse the bucket for future runs. Object Versioning and soft delete are disabled, and the files are eligible for permanent deletion. Which approach minimizes API round trips during cleanup?

- A. Run `gcloud storage rm --recursive gs://BUCKET_NAME/` when the job finishes.
- B. Delete the bucket through the Google Cloud console after the job finishes.
- C. Configure Object Lifecycle Management to delete the files when the job finishes.
- D. Add a final Python step that submits batched object deletions to the Cloud Storage JSON API and checks each deletion result.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Add a final Python step that submits batched object deletions to the Cloud Storage JSON API and checks each deletion result.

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

</details>

---

### Exam 6 · Q21

You lead a risk calculation service on Cloud Run at a regulated financial company. An organization policy requires Binary Authorization, and the deployment policy requires attestations from a single trusted attestor. Routine CI/CD deployments occur during a 1-hour change window that starts at 11 PM local time.

A critical security fix must go live before that window, and the new image’s attestation will not be available in time. Your company’s emergency change procedure permits a deployment-specific exception with manager approval, which you have received by email. What should you do?

- A. Temporarily relax the organization policy, disable Binary Authorization on the service, and deploy the hotfix.
- B. Sign the hotfix with your private key and ask the project administrator to replace the public key in the existing attestor.
- C. Use Cloud Run’s breakglass procedure for the hotfix deployment and record the emergency justification.
- D. Add the hotfix image to the Binary Authorization exemption list and deploy it.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Use Cloud Run’s breakglass procedure for the hotfix deployment and record the emergency justification.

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

</details>

---

### Exam 6 · Q25

You are building an e-commerce application that must update related database rows in a single atomic transaction and read the latest committed data. Company policy requires records to become eligible for automatic deletion 30 days after creation. Background cleanup is acceptable. Which design meets these requirements with the least operational effort?

- A. Use Bigtable and configure a table-level time-to-live policy that deletes rows based on their creation timestamp.
- B. Use Spanner and configure Knowledge Catalog to delete records 30 days after creation.
- C. Use Spanner with strong reads and a time-to-live policy that makes rows eligible for deletion 30 days after creation.
- D. Use Bigtable and configure a column-family garbage collection policy that expires cells 30 days after their timestamps.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Use Spanner with strong reads and a time-to-live policy that makes rows eligible for deletion 30 days after creation.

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

</details>

---

### Exam 6 · Q31

You are building a dashboard that aggregates ambient temperature readings from thousands of IoT devices across a city. You expect heavy viewer traffic and substantial outbound data transfer after launch. The dashboard can display readings that are a few seconds old. You have selected Memorystore for Redis as the storage backend and need it to be highly available.

How should you configure Memorystore for Redis?

- A. Use private services access to provide low-latency network connectivity.
- B. Upgrade the Redis instance to the latest supported engine version.
- C. Configure Serverless VPC Access to keep Redis traffic off the public internet.
- D. Enable read replicas on the Memorystore for Redis instance.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Enable read replicas on the Memorystore for Redis instance.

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

</details>

---

### Exam 6 · Q35

You are building a data analytics pipeline with Google Cloud Workflows. At a specific step, the workflow must start an existing Cloud Run job and wait for it to finish before continuing.

What should you do to follow Google-recommended practices?

- A. Create a Pub/Sub topic and configure the Cloud Run job as a subscriber.
- B. Add a step that executes the Cloud Run job through the Cloud Run Admin API connector.
- C. Configure an Eventarc trigger for the Cloud Run job and add the trigger as a step in the workflow.
- D. Identify the Cloud Run job’s container entry point and send it an HTTP request from the workflow.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Add a step that executes the Cloud Run job through the Cloud Run Admin API connector.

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

</details>

---

### Exam 6 · Q37

You are building a job scheduler that dispatches work to Compute Engine VMs across your organization. The scheduler uses a persistent cache that must contain only VMs in the `RUNNING` state. When a VM stops, is suspended, or is deleted, the scheduler needs to remove it promptly. When a VM starts or resumes, the scheduler needs to add it once it reaches `RUNNING`.

How should you keep the cache current?

- A. Create a Cloud Asset Inventory feed for insert and delete events on `compute.googleapis.com/Instance`. Use Eventarc to deliver those events to the cache updater.
- B. Route organization-level logs to BigQuery. Query the destination table every minute for events from the preceding minute and update the cache.
- C. Route Compute Engine audit logs through an organization-level sink to Cloud Storage. Use an Eventarc trigger on new log objects to update the cache.
- D. Route Compute Engine lifecycle audit logs through an organization-level sink to Pub/Sub. Use an Eventarc trigger to deliver the messages to the cache updater.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Route Compute Engine lifecycle audit logs through an organization-level sink to Pub/Sub. Use an Eventarc trigger to deliver the messages to the cache updater.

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

</details>

---

### Exam 6 · Q40

You are building a mobile game whose microservices will run on GKE and Cloud Run. You do not yet have a player-volume forecast. The game needs storage for its leaderboard, player profiles, chat messages, and news feed. It also collects clickstream events for business intelligence.

Players must be able to reopen previously loaded leaderboard and player-facing content while offline, using the mobile SDK’s built-in cache. Clickstream analysis runs on the backend. You want a cost-effective solution that can scale with demand and is straightforward to operate.

Which storage configuration should you choose?

- A. Use Firestore for the leaderboard and Cloud SQL for player profiles, chats, and the news feed. Store clickstream events in BigQuery.
- B. Use Firestore for the leaderboard, player profiles, chats, and the news feed. Store clickstream events in BigQuery.
- C. Use Memorystore for the leaderboard and Firestore for player profiles, chats, and the news feed. Store clickstream events in BigQuery.
- D. Use Memorystore for the leaderboard and Spanner for player profiles, chats, and the news feed. Store clickstream events in Bigtable.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Use Firestore for the leaderboard, player profiles, chats, and the news feed. Store clickstream events in BigQuery.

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

</details>

---

### Exam 6 · Q41

Your team runs a browser-based game with many concurrent players. Players report that the leaderboard takes too long to display the highest scores. The application currently stores and queries scores in Cloud SQL for PostgreSQL. You want to improve top-score response times as much as possible while players continue submitting scores.

What should you do?

- A. Upgrade the Cloud SQL for PostgreSQL instance to the latest supported database version.
- B. Store leaderboard scores in Memorystore for Redis and serve the rankings from Redis.
- C. Migrate the PostgreSQL database to AlloyDB for PostgreSQL and serve the rankings from AlloyDB.
- D. Analyze and optimize the slow leaderboard queries in Cloud SQL for PostgreSQL.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Store leaderboard scores in Memorystore for Redis and serve the rankings from Redis.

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

</details>

---

### Exam 6 · Q43

You are building a C++ HTTP microservice for an application hosted on Google Cloud. The microservice must run in a container that includes several custom libraries developed by your team. You want to minimize maintenance of the infrastructure that runs the service.

How should you deploy the microservice?

- A. Deploy the microservice using the managed Cloud Run functions runtime.
- B. Build the container in Cloud Shell and run it on a Compute Engine VM that uses Container-Optimized OS.
- C. Build the container in Cloud Shell and deploy it to a GKE Standard cluster.
- D. Build the container with Cloud Build and deploy it as a Cloud Run service.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Build the container with Cloud Build and deploy it as a Cloud Run service.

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

</details>

---

### Exam 6 · Q44

Your company is hosting a global event and will deploy its registration portal on Cloud Run. The marketing team wants attendees to use the company’s domain, such as `register.example.com` or `example.com/register`, so they can publish a branded address.

How should you configure access following Google-recommended practices?

- A. Create a `CNAME` record that aliases the registration hostname to the default Cloud Run hostname.
- B. Run HAProxy on a Compute Engine VM and configure it to forward requests for the custom domain to the Cloud Run service.
- C. Use Cloud Armor to block direct requests to the default Cloud Run URL and allow only requests routed through the custom domain.
- D. Place a global external Application Load Balancer in front of Cloud Run and point the custom hostname’s DNS record to the load balancer’s IP address.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Place a global external Application Load Balancer in front of Cloud Run and point the custom hostname’s DNS record to the load balancer’s IP address.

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

</details>

---

### Exam 6 · Q45

You develop the ticketing website for a local concert venue. When a customer selects a seat and submits a reservation, the website must show whether the seat was successfully reserved in the response to that same request.

How should you design the reservation flow?

- A. Publish the reservation request to a Pub/Sub topic and have the backend subscribe to the topic to process it.
- B. Write the reservation request to a Cloud Storage bucket and use the object creation event to trigger the reservation backend.
- C. Add the reservation request to a Cloud Tasks queue and have the task start a workflow that processes it.
- D. Send the reservation in an HTTP `POST` request to an Application Load Balancer that routes it to the reservation backend.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Send the reservation in an HTTP `POST` request to an Application Load Balancer that routes it to the reservation backend.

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

</details>

---

### Exam 6 · Q46

Your hotel booking API runs on multiple instances. You want to limit each customer to approximately 1,000 room searches and replenish that customer’s allowance after a successful booking. The quota must also reset every 24 hours. Low search latency is more important than exact enforcement, so occasional requests above the target are acceptable.

How should you enforce the quota?

- A. Record each search and booking in BigQuery. On each search, count the customer’s requests from the previous 24 hours and deny the search if the search count exceeds 1,000 times the booking count.
- B. Maintain a per-customer counter in each API instance’s memory. Reset it after a successful booking or after 24 hours, and deny searches when the counter exceeds 1,000.
- C. Maintain a Firestore counter document keyed by customer ID. Reset it after a successful booking or after 24 hours, and deny searches when the counter exceeds 1,000.
- D. Configure a per-customer Apigee Quota policy with `Synchronous` set to `false`. Reset the allowance after a successful booking and at the end of each 24-hour quota period.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Configure a per-customer Apigee Quota policy with `Synchronous` set to `false`. Reset the allowance after a successful booking and at the end of each 24-hour quota period.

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

</details>

---

### Exam 6 · Q47

Your team wants to reduce compute costs on a GKE Autopilot cluster. The application’s manifests omit resource requests. The application is stateless, tolerates Pod interruptions and temporary reductions in capacity, and has no specialized hardware or memory requirements. You want to lower costs quickly while letting Autopilot provision capacity for the workload.

What should you do?

- A. Set both the CPU request and the CPU limit to 5 vCPUs in the Deployment manifest.
- B. Run the workload as Spot Pods by adding `cloud.google.com/gke-spot: "true"` to the Pod template’s `nodeSelector`.
- C. Use Cloud Trace and Cloud Monitoring to find peak memory usage over the past 30 days, then set the Pod’s memory request to that value.
- D. Select the `Balanced` ComputeClass in the Deployment manifest.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Run the workload as Spot Pods by adding `cloud.google.com/gke-spot: "true"` to the Pod template’s `nodeSelector`.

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

</details>

---

### Exam 6 · Q50

Your Google Cloud application makes Pub/Sub requests using the signed-in user’s Cloud Identity credentials. Each user has a dedicated topic and a pull subscription attached to that topic. All topics and subscriptions reside in the same project.

![Diagram: one app publishes to a Pub/Sub topic; the queued messages reach a second app through a subscription; an arrow labelled "User Identity" links the two apps](assets/img/gpcde/e6q50-pubsub-per-user.jpg)

You need IAM to restrict each user to publishing to their assigned topic and retrieving messages from their assigned subscription. What should you do?

- A. Grant each user a custom role containing `pubsub.topics.create` and `pubsub.subscriptions.create`.
- B. Grant each user `roles/pubsub.publisher` on their assigned topic and `roles/pubsub.subscriber` on their assigned subscription.
- C. Grant each user `roles/pubsub.publisher` and `roles/pubsub.subscriber` at the project level.
- D. Run the application under a shared service account that has `roles/pubsub.publisher` and `roles/pubsub.subscriber`.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Grant each user `roles/pubsub.publisher` on their assigned topic and `roles/pubsub.subscriber` on their assigned subscription.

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

</details>

---

### Exam 6 · Q51

You are designing a Google Cloud system that receives a continuous stream of events from thousands of devices. The application tier needs to read and update current device records, and analysts need to query historical events using SQL.

![Diagram: devices send data to 1 (Ingest, next to Cloud Monitoring and Cloud Logging), then to 2 (pipeline). The pipeline feeds 3 (Transaction Databases) and 4 (Analytics), which serve GKE, App Engine and Compute Engine (Application and Presentation)](assets/img/gpcde/e6q51-streaming-pipeline.jpg)

The architecture has four steps.

  1. Ingest the device events into a messaging layer.

  2. Process and transform the events in a streaming pipeline.

  3. Store current device records in a database that supports application transactions.

  4. Store event history in a data warehouse for SQL analysis.

The pipeline writes to both storage destinations. Which services should you use for steps 1 through 4?

- A. 1) Dataflow, 2) Pub/Sub, 3) Firestore, 4) BigQuery.
- B. 1) Pub/Sub, 2) Dataflow, 3) Firestore, 4) BigQuery.
- C. 1) Pub/Sub, 2) Dataflow, 3) BigQuery, 4) Firestore.
- D. 1) App Engine, 2) Pub/Sub, 3) BigQuery, 4) Firestore.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. 1) Pub/Sub, 2) Dataflow, 3) Firestore, 4) BigQuery.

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

</details>

---

### Exam 6 · Q52

You are exposing a PHP application as a public API on Google Cloud. Client requests first reach an existing Cloud Load Balancing frontend. Before requests reach the PHP backend, you need to authenticate callers, enforce API usage quotas, and collect metrics by API consumer.

![Diagram: a computer sends requests to Cloud Load Balancing, then to an empty box, then to a PHP app](assets/img/gpcde/e6q52-api-architecture.jpg)

Which component should you place between the load balancer and the PHP backend?

- A. Identity-Aware Proxy
- B. App Engine
- C. GKE Ingress for Application Load Balancers
- D. Cloud Endpoints

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Cloud Endpoints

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

</details>

---

### Exam 6 · Q54

You are designing a Firestore-backed chat application with multiple rooms. Each room’s message history grows over time, and users load the history one room at a time.

How should you structure the data in Firestore?

- A. Create a `rooms` collection with one document per room. Store the room’s message contents in a list inside that document.
- B. Create a `rooms` collection and place a separate collection for each room directly under it. Store one document per message in each room collection.
- C. Create top-level `rooms` and `messages` collections. Store one document per message and maintain a list of message references in each room document.
- D. Create a `rooms` collection with one document per room. Add a `messages` subcollection under each room document and store one document per message.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Create a `rooms` collection with one document per room. Add a `messages` subcollection under each room document and store one document per message.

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

</details>

---

### Exam 6 · Q57

Your application uses Memorystore for Redis Cluster to cache frequently accessed data. During brief network interruptions, Redis clients can lose their connections. The application should stay running, recover automatically, and continue serving previously retrieved data where slightly stale reads are acceptable.

What should you do?

- A. Reconnect using exponential backoff with jitter, and serve eligible reads from an application-managed local cache during brief outages.
- B. Configure the Redis client to retry the connection after a fixed delay of 60 seconds.
- C. Rely on Memorystore automatic failover to promote a replica in another zone.
- D. Terminate the application instance when it loses its Redis connection and let the restart reestablish the connection.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Reconnect using exponential backoff with jitter, and serve eligible reads from an application-managed local cache during brief outages.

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

</details>

---

### Exam 6 · Q58

You are building a web application that stores private images and videos in a Cloud Storage bucket. Visitors are anonymous and have no Google Accounts. Your application must apply its own access rules to each media request. Once approved, the visitor’s browser should retrieve the requested object directly from Cloud Storage.

How should you configure access?

- A. Grant Storage Object Viewer (`roles/storage.objectViewer`) on the bucket to `allUsers`. Show object links only to visitors who pass the application’s access checks.
- B. Keep the bucket private. After the application approves a request, return a short-lived signed `GET` URL for the requested object.
- C. Protect the web application with Identity-Aware Proxy (IAP). After IAP authenticates a visitor, give the visitor a direct link to the private object.
- D. Collect approved visitors’ IP addresses. Use those addresses to build an allowlist in a Google Cloud Armor edge security policy attached to the backend bucket.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Keep the bucket private. After the application approves a request, return a short-lived signed `GET` URL for the requested object.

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

</details>

---

### Exam 6 · Q61

Your team is building the backend for an interactive voice response (IVR) system that supports a payroll application. Each phone call has a unique IVR session. For each session, the IVR opens a dedicated gRPC connection to the backend and keeps a stream open for the duration of the call. If the connection drops, the IVR reconnects, adding a small delay.

Calls last between 1 and 30 minutes and occur mainly during business hours. Volume spikes around paydays and when major payroll changes occur. You want to minimize cost, deployment effort, and ongoing operations.

Where should you deploy the backend?

- A. Cloud Run functions
- B. Google Kubernetes Engine (GKE) in Standard mode
- C. Compute Engine
- D. A Cloud Run service

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. A Cloud Run service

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

</details>

---

### Exam 6 · Q64

You are building a Java web application whose backend calls the Cloud Storage API on behalf of its users. Users sign in with their Google Accounts and authorize the application to access Cloud Storage using their individual identities.

Which workflow should you implement?

- A.
    Redirect the user to Google’s OAuth 2.0 authorization page and request the required Cloud Storage permissions.
    Receive an authorization code after the user signs in and grants consent.
    Store the authorization code in a browser cookie.
    Have the browser present the cookie as the credential for Cloud Storage API requests.
- B.
    Prompt the user for their Google username and password in your application.
    Send those credentials over HTTPS to Google’s authorization server to request an access token.
    Receive an access token after Google validates the credentials.
    Use the access token to call the Cloud Storage API.
- C.
    Redirect the browser to Google’s OAuth 2.0 authorization endpoint and request the required Cloud Storage scope.
    After Google handles sign-in and the user grants access, receive the authorization code at the application’s registered redirect URI.
    Exchange the authorization code for an access token from the Java backend.
    Use the access token to call the Cloud Storage API on the user’s behalf.
- D.
    Prompt the user for their Google username and password in your application.
    Store the username and an SHA hash of the password in the application database.
    Send the username and hash in the `Authorization` header of HTTPS requests to Cloud Storage.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C.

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

</details>

---

### Exam 6 · Q66

You work at a financial institution and use Cloud Shell scripts to write and read sensitive user data as complete files. The scripts currently save those files to the session’s ephemeral disk. A new company policy prohibits storing sensitive data on ephemeral disks.

The files must remain available to authorized team members even if you stop using Cloud Shell. You need to preserve the existing file format and minimize changes to the scripts and infrastructure.

Where should you store the user data?

- A. Attach a Persistent Disk volume to a Compute Engine VM and store the files on that volume.
- B. Store the files in your Cloud Shell home directory and start a Cloud Shell session at least once every 120 days.
- C. Load the user records into BigQuery tables and retrieve them with queries.
- D. Store the files as objects in a private Cloud Storage bucket in a company project.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Store the files as objects in a private Cloud Storage bucket in a company project.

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

</details>

---

### Exam 6 · Q72

A Go application runs in your organization’s production Google Kubernetes Engine (GKE) cluster. A new feature requires the application to call BigQuery. You want to grant the required permissions to this workload and follow Google’s recommended authentication practices.

What should you do?

- A. Enable Workload Identity Federation for GKE. Link a dedicated Kubernetes ServiceAccount to an IAM service account with the required BigQuery permissions, and reference the Kubernetes ServiceAccount in the application’s Deployment.
- B. Grant BigQuery access to an IAM service account and store its JSON key in Secret Manager. Use an init container to retrieve the key for the application.
- C. Grant BigQuery access to an IAM service account and store its JSON key in Secret Manager. Use the Go Secret Manager client to retrieve the key when the application starts.
- D. Grant BigQuery access to an IAM service account and store its JSON key in a Kubernetes Secret. Mount the Secret in the application’s Pods.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Enable Workload Identity Federation for GKE. Link a dedicated Kubernetes ServiceAccount to an IAM service account with the required BigQuery permissions, and reference the Kubernetes ServiceAccount in the application’s Deployment.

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

</details>

---

### Exam 6 · Q75

Your application runs in a container on Google Kubernetes Engine (GKE) and needs to retrieve a new secret at runtime. The secret value must remain inaccessible through Kubernetes API resource reads, including reads by users authorized to view Kubernetes Secret objects.

What should you do?

- A. Store the value in Secret Manager. Use Workload Identity Federation for GKE to let the Pod’s Kubernetes ServiceAccount impersonate an authorized IAM service account, and have the application read the value through the Secret Manager API.
- B. Store the value in a Kubernetes Secret. Enable GKE application-layer Secrets encryption with a Cloud Key Management Service (Cloud KMS) key.
- C. Store the value in a Kubernetes Secret and pass it to the container through an environment variable.
- D. Store the value in Cloud KMS. Mount a service account’s JSON key from a ConfigMap and use that credential to retrieve the value.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Store the value in Secret Manager. Use Workload Identity Federation for GKE to let the Pod’s Kubernetes ServiceAccount impersonate an authorized IAM service account, and have the application read the value through the Secret Manager API.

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

</details>

---

### Exam 6 · Q76

You want to validate a new release with live production users before promoting it to everyone. Both releases must use the same public URL. The routing layer must send requests from selected operating systems to the new release and send all other requests to the stable release. Clients report a recognizable operating system identifier in the HTTP `User-Agent` header.

If the new release shows a regression, you need to return production traffic to the stable release as quickly as possible. What should you do?

- A. Deploy both versions as Cloud Run revisions. Assign a revision tag to the candidate and use the tagged URL for production testing.
- B. Deploy both versions on Compute Engine. Use Cloud Service Mesh with Google Cloud APIs to distribute requests between them using predefined traffic weights.
- C. Deploy both versions as Cloud Run revisions. Assign traffic percentages to the stable and candidate revisions using Cloud Run traffic splitting.
- D. Deploy both versions on GKE with Cloud Service Mesh. Configure the ingress gateway to route matching `User-Agent` values to the candidate and use the stable release as the default.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Deploy both versions on GKE with Cloud Service Mesh. Configure the ingress gateway to route matching `User-Agent` values to the candidate and use the stable release as the default.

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

</details>

---

### Exam 6 · Q77

You are deploying a microservices application to a Google Kubernetes Engine (GKE) Standard cluster. Several microservices call different Google Cloud APIs. Each microservice must use its designated IAM service account because some required API operations need that identity. Each account already has the permissions its microservice needs.

How should you configure authentication without distributing service account keys? (Choose two.)

- A. Enable Workload Identity Federation for GKE on the cluster and configure the node pools that run the microservices to use the GKE metadata server.
- B. Grant the required API permissions to the service account attached to the GKE nodes and use that identity from the Pods.
- C. Use `gcloud` to grant each Kubernetes ServiceAccount `roles/iam.workloadIdentityUser` on its corresponding IAM service account. Annotate the Kubernetes ServiceAccount with the IAM service account’s email.
- D. Configure each microservice to retrieve its IAM service account’s JSON key from Secret Manager at startup.
- E. Create a JSON key for each IAM service account and store the keys in Secret Manager.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Enable Workload Identity Federation for GKE on the cluster and configure the node pools that run the microservices to use the GKE metadata server. **|** C. Use `gcloud` to grant each Kubernetes ServiceAccount `roles/iam.workloadIdentityUser` on its corresponding IAM service account. Annotate the Kubernetes ServiceAccount with the IAM service account’s email.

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

</details>

---

### Exam 6 · Q80

A web application uploads logs to a Cloud Storage bucket every day. Authenticated users regularly review logs from the most recent 14 days for critical events. An external auditor reviews older logs once a year. Each log must be retained for at least seven years.

Which two actions should you take to meet the retention requirement and minimize storage costs? **(Choose two.)**

- A. Issue a JSON Web Token (JWT) to each user who needs to read log objects in Coldline storage.
- B. Set a bucket retention period of at least seven years and lock the policy with Bucket Lock.
- C. Configure an Object Lifecycle Management rule to transition log objects to Nearline storage when they reach 14 days of age.
- D. Run a scheduled job to change the storage class of log objects to Coldline when they reach 14 days of age.
- E. Configure an Object Lifecycle Management rule to transition log objects to Coldline storage when they reach 14 days of age.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Set a bucket retention period of at least seven years and lock the policy with Bucket Lock. **|** E. Configure an Object Lifecycle Management rule to transition log objects to Coldline storage when they reach 14 days of age.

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

</details>

---

### Exam 6 · Q81

Your application stores and retrieves objects in a Cloud Storage bucket. To meet a regulatory requirement, each object must remain available for at least seven years from its creation. After an object reaches three years of age, it is accessed less than once a year.

Which actions meet the retention requirement and optimize storage costs? **(Choose two.)**

- A. Use Cloud Scheduler to invoke a Cloud Run function daily that moves objects older than three years to a separate Archive storage bucket.
- B. Include each object’s creation time in its name prefix and use IAM Conditions to grant read access for seven years.
- C. Set a seven-year retention policy on the Cloud Storage bucket.
- D. Enable Object Versioning on the bucket to protect objects from accidental deletion for seven years.
- E. Configure an Object Lifecycle Management rule to transition objects from Standard storage to Archive storage after three years.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Set a seven-year retention policy on the Cloud Storage bucket. **|** E. Configure an Object Lifecycle Management rule to transition objects from Standard storage to Archive storage after three years.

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

</details>

---

### Exam 6 · Q82

You are deploying a web application on Google Cloud. On most days, the application receives no requests. On other days, it experiences large, unpredictable traffic spikes. The application must automatically scale up and down while keeping operating costs low.

What should you do?

- A. Use Firestore as the database and deploy the application to a GKE Standard cluster.
- B. Use Cloud SQL as the database and deploy the application to a GKE Autopilot cluster.
- C. Use Firestore as the database and deploy the application to Cloud Run.
- D. Use Firestore as the database and deploy the application to a Compute Engine managed instance group with autoscaling.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Use Firestore as the database and deploy the application to Cloud Run.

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

</details>

---

### Exam 6 · Q84

Your microservices run on Google Kubernetes Engine (GKE) with Istio sidecar proxies. You use Istio `AuthorizationPolicy`, Kubernetes `NetworkPolicy`, and mutual TLS (mTLS) to secure communication between workloads.

A client Pod sends HTTP requests to the same destination Pod on the same TCP port. Requests to some paths succeed, while the destination’s sidecar returns HTTP `403` for other paths. The HTTP method is the same in both cases.

What is the most likely cause?

- A. An Istio `AuthorizationPolicy` denies requests to specific HTTP paths on the destination workload.
- B. A Kubernetes `NetworkPolicy` denies network traffic between the two Pods.
- C. The client Pod sends its HTTP requests to the wrong destination TCP port.
- D. The client sidecar sends plaintext traffic to a destination configured with Istio’s `PERMISSIVE` mTLS mode.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. An Istio `AuthorizationPolicy` denies requests to specific HTTP paths on the destination workload.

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

</details>

---

### Exam 6 · Q89

Your organization is moving a legacy monolithic application to GKE and splitting it into microservices. Application instances on different GKE nodes must read and update the same configuration file. The application uses file locks to coordinate writes.

You want to minimize migration effort and preserve the application’s existing file-access code. What should you do?

- A. Store the configuration in a ConfigMap and mount it as a file in each Pod.
- B. Provision a Filestore instance and mount its NFS share through a `ReadWriteMany` PersistentVolume.
- C. Provision a Compute Engine Persistent Disk and mount it as a shared PersistentVolume.
- D. Create a Cloud Storage bucket and mount it in each container using Cloud Storage FUSE.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Provision a Filestore instance and mount its NFS share through a `ReadWriteMany` PersistentVolume.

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

</details>

---

### Exam 6 · Q90

Your development teams want to build container images using a variety of open source operating systems. You need to check the images for known Common Vulnerabilities and Exposures (CVEs) when they are published. Teams should be able to keep their existing development and publishing workflows. Use managed services where possible.

What should you do?

- A. Review Cloud Build output in Cloud Monitoring to identify vulnerable package versions.
- B. Run a custom CVE scan of the application source code in Cloud Run after each code check-in.
- C. Allow only commercially supported base images in the development environment.
- D. Enable the Container Scanning API to automatically scan images when they are pushed to Artifact Registry.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Enable the Container Scanning API to automatically scan images when they are pushed to Artifact Registry.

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

</details>

---

### Exam 6 · Q96

You are exposing a PHP application as a public API on Google Cloud. Requests from API clients arrive at an existing Cloud Load Balancing frontend. Before forwarding requests to the PHP application, you need to authenticate callers, enforce usage quotas, and report metrics by API consumer.

![Diagram: a computer sends requests to Cloud Load Balancing, then to an empty box, then to a PHP application](assets/img/gpcde/e6q96-api-architecture.jpg)

Which service should you place between the load balancer and the PHP application?

- A. Cloud Run
- B. GKE Ingress for Application Load Balancers
- C. Cloud Endpoints
- D. Identity-Aware Proxy

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Cloud Endpoints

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

</details>

---

### Exam 6 · Q98

Your organization is almost finished migrating its on-premises data center to Google Cloud. The deadline is approaching, and you discover a web API on a server scheduled for decommissioning. You need to modernize and migrate the API.

The modernized service must meet these requirements:

  * Scale automatically during traffic spikes at the end of each month.

  * Continue to run on Python 3.x.

  * Let developers deploy new versions quickly as the code changes.

You want to minimize migration effort, hosting costs, and ongoing operations. What should you do?

- A. Deploy the modernized API on a single `n1-standard-1` Compute Engine VM.
- B. Modernize the API and deploy it to the App Engine flexible environment.
- C. Modernize the API and deploy it as a Cloud Run service.
- D. Rewrite the API to run in a container and deploy it to GKE.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Modernize the API and deploy it as a Cloud Run service.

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

</details>

---

### Exam 6 · Q101

Your flower-ordering application runs on GKE behind Cloud Load Balancing. The **Order Service** accepts customer orders, the **Order Fulfillment Service** processes them, and the **Notification Service** tells customers when their orders are fulfilled.

The Order Service must respond promptly after accepting an order. The services must process work asynchronously, retain order information, and be able to retry a handoff if the receiving service is temporarily unavailable.

How should you design the request flow?

- A. Have Order Service call Order Fulfillment Service directly. After processing an order, have Order Fulfillment Service call Notification Service directly.
- B. Publish new orders to a Pub/Sub topic for Order Fulfillment Service. Have that service save fulfillment results in Firestore and publish completion events to a separate Pub/Sub topic for Notification Service.
- C. Have Order Service write new orders to a Cloud Storage bucket for Order Fulfillment Service. Have fulfillment write results to Cloud Storage for Notification Service.
- D. Have Order Service store new orders in Firestore for Order Fulfillment Service. Have fulfillment store results in Firestore for Notification Service.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Publish new orders to a Pub/Sub topic for Order Fulfillment Service. Have that service save fulfillment results in Firestore and publish completion events to a separate Pub/Sub topic for Notification Service.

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

</details>

---

### Exam 6 · Q102

Your multiplayer game is popular in the United States, and your company plans to expand it to other regions. A new feature will let players trade points across regions. The game’s MySQL database runs on a single Compute Engine VM that is approaching its capacity limits.

You need a database that can update both players’ balances in one transaction, keep committed balances consistent across regions, and provide high availability across those regions. Which database should you choose?

- A. BigQuery
- B. Cloud SQL for MySQL
- C. Bigtable
- D. Spanner

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Spanner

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

</details>

---

### Exam 6 · Q103

Your Cloud Run application handles a high volume of production traffic. You want to release new features quickly while limiting how many requests are affected if a release introduces a regression. Full-scale load testing for every release is too expensive.

Which approach should you take?

- A. Load-test the application in the local development environment before deploying the new revision.
- B. Use Cloud Run traffic splitting to send a small share of production requests to the new revision. Gradually increase its share as it proves healthy.
- C. Deploy and smoke-test the new revision, then route all production traffic to it at once.
- D. Schedule weekly load tests against the production application.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Use Cloud Run traffic splitting to send a small share of production requests to the new revision. Gradually increase its share as it proves healthy.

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

</details>

---

### Exam 6 · Q104

Your website currently runs on Compute Engine. The marketing team wants to compare conversion rates for three landing-page designs. Each design is available as a deployable container image, and your existing analytics can attribute conversions to the design shown.

You need to serve all three designs through one website endpoint without changing the application code. What should you do?

- A. Deploy each design as a separate HTTP Cloud Run function.
- B. Deploy the designs as three revisions of one Cloud Run service and route all traffic to the latest revision.
- C. Deploy the designs as three revisions of one Cloud Run service and configure a traffic split across the revisions.
- D. Deploy the website as a Cloud Run function and add code to select a design for each request.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Deploy the designs as three revisions of one Cloud Run service and configure a traffic split across the revisions.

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

</details>

---
