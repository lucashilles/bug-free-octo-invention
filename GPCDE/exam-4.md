# Professional Cloud Developer — Practice Exam 4

60 questions.

## Question 1

*Domain 4: Integrating Applications with Google Cloud Services*

Your team runs a production application in its own namespace on a shared Google Kubernetes Engine (GKE) cluster. Another team already has permission to connect to the cluster and needs to deploy and manage its integration there. Its Kubernetes write access must be limited to its own workloads. What should you do?

- [ ] A. Grant the integration team the basic IAM Viewer role on the project that hosts the cluster.
- [x] B. Create a namespace for the integration. Use a Kubernetes `RoleBinding` in that namespace to bind the built-in `admin` ClusterRole to the integration team.
- [ ] C. Create a namespace for the integration. Grant the integration team the basic IAM Editor role on the project that hosts the cluster.
- [ ] D. Create a second GKE cluster in the same project. Grant the integration team the basic IAM Editor role on the project.

### Explanation

**Correct Answer**

**B. Create a namespace for the integration. Use a Kubernetes**`**RoleBinding**`**in that namespace to bind the built-in**`**admin**`**ClusterRole to the integration team.**

**Exam Reasoning Explanation**

The team needs write access inside one namespace of an existing cluster. Kubernetes RBAC provides that scope. A `RoleBinding` in the integration namespace grants the permissions defined by `admin` only within that namespace.

**Key Exam Clues**

  * **“Already has permission to connect”** means cluster access is in place. The remaining task is to authorize Kubernetes operations.

  * **“Deploy and manage its integration there”** requires write permissions on the existing cluster.

  * **“Limited to its own workloads”** points to a separate namespace and a namespace-scoped binding.

**Why This Is Correct**

The built-in `admin` ClusterRole grants read and write permissions on most namespaced resources, including Deployments and Services. Referencing it from a `RoleBinding` in the integration namespace lets the team manage those resources there. The binding grants no write permissions in the production application’s namespace.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** The basic IAM Viewer role provides read-only access. It does not authorize the team to create a Deployment.

  * **Option C — Violates Requirement.** Creating a namespace does not narrow a project-level IAM grant. The Editor role gives the team write permissions beyond the integration namespace.

  * **Option D — Violates Requirement.** The integration must run on the existing cluster. A second cluster in the same project also leaves the project-level Editor grant in scope for both clusters.

**Exam Trap**

A `ClusterRole` defines a reusable permission set. Check the binding to determine its scope. A `RoleBinding` applies the grant in one namespace, even when it references a `ClusterRole`.

**Foundation Concept**

GKE uses IAM for Google Cloud permissions such as access to cluster information. Kubernetes RBAC can authorize specific actions on resources within a namespace. Grants are additive, so a narrow binding cannot cancel an existing broader grant.

**Real-World Connection**

The integration team can roll out a new version of its Deployment in `integration`. That binding leaves updates to Deployments in `production` with the team that already administers them.

**Memory Hook**

The role defines what. The binding defines where.

**30-Second Exam Takeaway**

Give the integration team its own namespace and grant write access there through a Kubernetes `RoleBinding`. Project-level Viewer is read-only, while project-level Editor is broader than the team needs.

**Official References**

  * [**GKE RBAC — Cluster access and namespace-scoped role bindings.**](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/role-based-access-control)

  * [Kubernetes RBAC — Permissions of the built-in admin ClusterRole. ](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)

  * [**GKE access control — Project-level IAM and namespace-level RBAC.**](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/access-control)

  * [Google Cloud IAM — Basic Viewer and Editor permissions. ](https://docs.cloud.google.com/iam/docs/roles-overview)

---

## Question 2

*Domain 4: Integrating Applications with Google Cloud Services*

You administer a zonal Google Kubernetes Engine (GKE) cluster from Cloud Shell. The cluster exposes its control plane on an external IP address, and GKE authorized networks restrict access to your company’s egress ranges. From Cloud Shell, `gcloud container clusters get-credentials` succeeds and writes the correct external IP address to `kubeconfig`. When you run `kubectl get pods`, the connection times out before the API server returns a response. What is the most likely cause?

- [ ] A. An ingress firewall rule on the worker-node VPC is blocking the request to the control plane.
- [ ] B. Your authenticated identity lacks Kubernetes RBAC permission to list Pods.
- [ ] C. The external control-plane endpoint requires Cloud Shell to be in the same VPC as the cluster.
- [x] D. The Cloud Shell session’s outgoing IP address is outside the cluster’s authorized network ranges.

### Explanation

**Correct Answer**

**D. The Cloud Shell session’s outgoing IP address is outside the cluster’s authorized network ranges.**

**Exam Reasoning Explanation**

`get-credentials` retrieves cluster connection information and updates `kubeconfig`. When you run `kubectl`, it makes a separate connection to the Kubernetes API server. That connection is subject to the source IP restrictions on the control-plane endpoint.

**Key Exam Clues**

  * **“External IP address”** identifies the endpoint `kubectl` is trying to reach.

  * **“Authorized networks restrict access to your company’s egress ranges”** means GKE checks where that connection originates.

  * **“Times out before the API server returns a response”** points to network reachability. A Kubernetes authorization denial would return an HTTP response.

**Why This Is Correct**

GKE authorized networks allow connections based on the client’s source IP address. The `kubectl` request originates from Cloud Shell, so GKE checks the Cloud Shell session’s outgoing IP against the configured CIDR ranges. If the IP is outside those ranges, the connection can time out before Kubernetes evaluates the request.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** `kubectl` sends this request to the managed control plane’s external endpoint. A worker-node ingress rule governs traffic to the worker nodes.

  * **Option B — Incorrect.** If the API server receives the request and denies it on authorization grounds, it returns `403 Forbidden`. The observed request times out before that stage.

  * **Option C — Incorrect.** An external control-plane endpoint can accept clients outside the cluster VPC. The authorized networks determine which source IPs can reach it.

**Exam Trap**

A successful `get-credentials` command confirms that the client obtained cluster configuration. Check control-plane reachability separately when the subsequent `kubectl` command times out.

**Foundation Concept**

GKE authorized networks govern which source IP addresses can reach an IP-based control-plane endpoint. Kubernetes RBAC governs which operations an authenticated identity can perform once the request arrives.

**Real-World Connection**

An administrator might reach the cluster from the corporate VPN, then see the same command time out in Cloud Shell. The identity is the same, but the requests originate from different egress IP addresses.

**Memory Hook**

`get-credentials` gets the address. Authorized networks govern who can reach it.

**30-Second Exam Takeaway**

When `get-credentials` succeeds but `kubectl` times out against a restricted external GKE endpoint, check whether the client’s outgoing IP is included in the authorized network ranges. A `403 Forbidden` response points to authorization after the connection succeeds.

**Official References**

  * [GKE troubleshooting — kubectl timeouts and authorized source IPs. ](https://docs.cloud.google.com/kubernetes-engine/docs/troubleshooting/kubectl)

  * [GKE network isolation — External endpoints and authorized networks. ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/network-isolation)

[Google Cloud CLI — How get-credentials updates kubeconfig. ](https://docs.cloud.google.com/sdk/gcloud/reference/container/clusters/get-credentials)

  * [Kubernetes authorization — HTTP 403 Forbidden behavior. ](https://kubernetes.io/docs/reference/access-authn-authz/authorization/)

---

## Question 3

*Domain 4: Integrating Applications with Google Cloud Services*

Your web application serves private photos and videos stored in Cloud Storage. Visitors use guest sessions without signing in to an identity provider. The application decides which media each session may view. Once the application approves access, the browser should fetch the requested file directly from Cloud Storage. How should you configure access?

- [ ] A. Protect the web application with Identity-Aware Proxy (IAP) and let visitors open the Cloud Storage object URL after signing in through IAP.
- [ ] B. Attach a Cloud Armor edge security policy to the backend bucket and allow requests from IP addresses recorded for approved guest sessions.
- [x] C. Keep the bucket private. After the application authorizes a guest session to view an object, generate a short-lived signed `GET` URL for that object.
- [ ] D. Grant `roles/storage.objectViewer` to `allUsers` on the bucket and display object URLs only after the application approves the session.

### Explanation

**Correct Answer**

**C. Keep the bucket private. After the application authorizes a guest session to view an object, generate a short-lived signed**`**GET**`**URL for that object.**

**Exam Reasoning Explanation**

The application decides whether the guest session may view the file. Cloud Storage validates the signed URL when the browser requests that file. This lets the browser fetch the object directly while the bucket stays private.

**Key Exam Clues**

  * **“Guest sessions without signing in”** means visitors need a way to fetch the file without their own cloud credentials.

  * **“Which media each session may view”** calls for authorizing access to individual objects.

  * **“Fetch the requested file directly from Cloud Storage”** points to a signed URL the browser can use.

**Why This Is Correct**

After checking the session’s permission for the requested object, the backend uses an authorized signing identity to generate a URL for a `GET` request with an expiration time. Cloud Storage accepts that signed request for the specified object during the validity window. Anyone who has the URL can use it until it expires, so the application controls access by deciding when to issue it and how long it lasts.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** IAP requires visitors to sign in, whether through Google or a supported external identity provider. Signing in to the application also does not grant direct access to a private Cloud Storage object.

  * **Option B — Different Use Case.** Cloud Armor can filter requests by source IP. Multiple visitors can share an IP address, so an IP allowlist cannot enforce which media each guest session may view.

  * **Option D — Violates Requirement.** Granting Object Viewer to `allUsers` makes the objects publicly readable. Anyone who obtains an object URL can access it directly, bypassing the application’s session check.

**Exam Trap**

Check the scope of the grant. The browser needs temporary permission to read the requested object. Bucket-wide Viewer access exposes every object covered by that grant.

**Foundation Concept**

A signed URL is a bearer credential for a specific request. Its signature covers the object, the HTTP method, and the validity window.

**Real-World Connection**

A private event gallery can validate a guest’s invitation code, then issue a five-minute signed URL for a selected video. The guest’s browser fetches the video directly from Cloud Storage.

**Memory Hook**

The app decides. The signed URL grants the read.

**30-Second Exam Takeaway**

Use short-lived Cloud Storage signed URLs when guests need direct access to private files. Apply the application’s authorization rules first, then sign a `GET` request for the specific object.

**Official References**

  * [Cloud Storage — Signed URL permissions, scope, and expiration. ](https://docs.cloud.google.com/storage/docs/access-control/signed-urls)

  * [Cloud Storage — Public access through allUsers. ](https://docs.cloud.google.com/storage/docs/access-control/making-data-public)

  * [Cloud Armor — IP filtering and edge security policies for backend buckets. ](https://docs.cloud.google.com/armor/docs/security-policy-overview)

  * [Identity-Aware Proxy — Sign-in and supported identity providers. ](https://docs.cloud.google.com/iap/docs/concepts-overview)

---

## Question 4

*Domain 3: Configuring Cloud-Native Applications for Deployment*

You manage a Deployment on Google Kubernetes Engine (GKE). Occasionally, a running replica’s database connection pool gets stuck and cannot reconnect even though the database is healthy. Restarting the application container clears the fault. You need Kubernetes to detect this failure after startup and run a cleanup script inside the affected container before restarting it. How should you configure the Deployment?

- [ ] A. Add an `initContainer` that checks database connectivity. Configure a `preStop` hook on the application container to run the cleanup script.
- [ ] B. Create one Kubernetes Job to check database connectivity and a second Job to run the cleanup script when the check fails.
- [ ] C. Add a `postStart` hook that checks database connectivity. Configure a `preStop` hook to run the cleanup script.
- [x] D. Add a `livenessProbe` that fails when the application reports an unrecoverable database connection fault. Configure a `preStop` hook with an `exec` handler to run the cleanup script.

### Explanation

**Correct Answer**

**D. Add a**`**livenessProbe**`**that fails when the application reports an unrecoverable database connection fault. Configure a**`**preStop**`**hook with an**`**exec**`**handler to run the cleanup script.**

**Exam Reasoning Explanation**

The failure can develop while the container is running, and restarting that container restores service. A liveness probe detects the fault and triggers the restart. The `preStop` hook runs the cleanup script during termination.

**Key Exam Clues**

  * **“A running replica’s database connection pool gets stuck”** calls for a recurring check after startup.

  * **“Restarting the application container clears the fault”** points to a liveness probe.

  * **“Run a cleanup script inside the affected container”** points to a `preStop.exec` handler.

**Why This Is Correct**

When consecutive liveness failures reach the configured threshold, the kubelet begins terminating the container. It runs the `preStop` script inside the container before sending the termination signal, subject to the termination grace period. Allow enough time for both the script and the application’s shutdown.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** An init container can verify connectivity before the application starts. It finishes before the application runs, so it cannot detect a connection pool that gets stuck later.

  * **Option B — Incorrect.** A Job runs a task in its own Pod. This pair of Jobs provides neither a per-container liveness check nor a hook that runs inside the affected container during termination.

  * **Option C — Different Use Case.** `postStart` runs when the container is created. A successful startup check leaves later connection failures undetected.

**Exam Trap**

Use liveness for a fault that a restart can fix, such as this replica’s stuck connection pool. A shared database outage can cause every replica to restart if liveness depends on database availability. A readiness probe can remove affected replicas from Service traffic while the database recovers.

**Foundation Concept**

A liveness probe determines when Kubernetes should restart a container. A readiness probe determines whether a Pod should receive Service traffic. A `preStop` hook gives a running container a chance to clean up before it stops.

**Real-World Connection**

A checkout replica can report that its connection pool is stuck after exhausting its reconnect attempts. Before restarting, the container’s cleanup script can stop local workers and flush buffered telemetry.

**Memory Hook**

Liveness triggers the restart. `preStop` runs the cleanup.

**30-Second Exam Takeaway**

Use `livenessProbe` to detect a persistent container fault that a restart can fix. Pair it with `preStop.exec` to run an in-container shutdown script before termination.

**Official References**

  * [Kubernetes probes — Liveness restart behavior and readiness checks for dependencies. ](https://kubernetes.io/docs/concepts/workloads/pods/probes/)

  * [Kubernetes container lifecycle hooks — postStart, preStop, and the termination grace period. ](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/)

  * [Kubernetes init containers — Checks that run before application startup. ](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)

  * [Kubernetes Jobs — Tasks that run to completion in separate Pods. ](https://kubernetes.io/docs/concepts/workloads/controllers/job/)

---

## Question 5

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

A fintech startup runs a Go payment gateway on Cloud Run in Singapore (`asia-southeast1`). The gateway frequently reads transaction data from a Cloud Storage bucket in the same region. Over the next six months, the startup will launch in Jakarta, Hong Kong, and Taiwan. Customer transaction data must be stored in the market where the transaction occurs. You want to meet that requirement while minimizing recurring data-transfer charges from object reads. What should you do?

- [ ] A. Create a bucket in the `ASIA` multi-region for each market. Run one Cloud Run service in Singapore with a revision for each market.
- [ ] B. Create a regional bucket in each market. Run three Cloud Run services in Singapore and point each service to its market’s bucket.
- [ ] C. Create a bucket in the `ASIA` multi-region for each market. Run three Cloud Run services in Singapore and assign a bucket to each service.
- [x] D. Deploy a Cloud Run service and create a regional Cloud Storage bucket in each market. Configure each service to use the bucket in its own region.

### Explanation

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

---

## Question 6

*Domain 4: Integrating Applications with Google Cloud Services*

A Go service on Google Kubernetes Engine (GKE) Standard continues to use a high amount of CPU during quiet production periods. The operations team has confirmed that the service’s containers are responsible. You need to identify the Go functions that account for the most CPU time so you can prioritize code changes. What should you do?

- [ ] A. Connect to a GKE node over SSH and use Linux `top` to inspect CPU usage for the Go process.
- [ ] B. Deploy a Fluent Bit DaemonSet to send application logs to Cloud Logging and review entries from the quiet periods.
- [x] C. Instrument the Go application with Cloud Profiler and examine CPU-time flame graphs from the affected periods.
- [ ] D. Create a Cloud Monitoring dashboard that charts CPU usage for the application’s containers over time.

### Explanation

**Correct Answer**

**C. Instrument the Go application with Cloud Profiler and examine CPU-time flame graphs from the affected periods.**

**Exam Reasoning Explanation**

The team already knows which containers are using CPU. The remaining question is where that CPU time is spent inside the Go process. Cloud Profiler samples call stacks and attributes CPU time to functions and their callers.

**Key Exam Clues**

  * **“During quiet production periods”** tells you when to collect and inspect profiles. Background work can run even when requests are scarce.

  * **“The service’s containers are responsible”** means container-level metrics have already narrowed the investigation.

  * **“Go functions that account for the most CPU time”** calls for CPU profiling at function level.

**Why This Is Correct**

Initialize the Cloud Profiler Go package in the application and select the CPU-time profiles from a quiet period. In the flame graph, wider frames represent more sampled CPU time. Check **self** CPU time to find work performed directly by a function and **total** CPU time to see the cost of the function together with its callees.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** Linux `top` shows CPU usage by process or thread. It can confirm that the Go process is busy, but it cannot attribute that usage to individual Go functions.

  * **Option B — Different Use Case.** Fluent Bit collects and forwards log entries. Logs can show which jobs ran during the period, but ordinary application logs provide no sampled breakdown of CPU time.

  * **Option D — Different Use Case.** A Cloud Monitoring dashboard shows when container CPU use rises or stays high. Container metrics lack the call-stack detail needed to identify the functions responsible.

**Exam Trap**

Once you know which container is busy, another CPU chart gives you more detail about timing. A CPU profile gives you the code-level attribution needed to decide what to optimize.

**Foundation Concept**

CPU profiling samples active execution. A function can have high total CPU time because it calls expensive functions. Self CPU time helps you identify which function is doing the work directly.

**Real-World Connection**

A profile taken during a traffic lull might show that a background refresh loop repeatedly serializes the same data. The team can optimize that loop and compare CPU profiles before and after the change.

**Memory Hook**

A CPU chart shows when. A CPU profile shows where in the code.

**30-Second Exam Takeaway**

Use Cloud Profiler to find CPU hotspots in a Go service on GKE. Examine CPU-time profiles from the affected period and use self and total CPU time to identify the functions worth optimizing.

**Official References**

  * [**Cloud Profiler — Go instrumentation on GKE and supported profile types.**](https://docs.cloud.google.com/profiler/docs/profiling-go)

  * [Cloud Profiler — Flame graph frame widths, self time, and total time. ](https://docs.cloud.google.com/profiler/docs/interacting-flame-graph)

  * [GKE observability — Application logs and system metrics. ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/observability)

  * [**Linux top manual — Process and thread monitoring.**](https://man7.org/linux/man-pages/man1/top.1.html)

---

## Question 7

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You develop a Go application that runs in your organization’s production Google Kubernetes Engine (GKE) cluster. A new feature requires the application to access BigQuery. How should you grant the workload access while following Google Cloud’s recommended practices?

- [x] A. Create an IAM service account with BigQuery access and a Kubernetes ServiceAccount. Link them using Workload Identity Federation for GKE and configure the Deployment to use the Kubernetes ServiceAccount.
- [ ] B. Create an IAM service account with BigQuery access. Store its JSON key in Secret Manager and have the application retrieve it using the Go client library.
- [ ] C. Create an IAM service account with BigQuery access. Store its JSON key in a Kubernetes Secret and configure the application to load the key from that Secret.
- [ ] D. Create an IAM service account with BigQuery access. Store its JSON key in Secret Manager and have an init container retrieve it for the application at startup.

### Explanation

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

---

## Question 8

*Domain 4: Integrating Applications with Google Cloud Services*

Your application exports OpenTelemetry spans to Cloud Trace. It reads W3C Trace Context from incoming HTTP requests and uses a parent-based sampler that honors the caller’s sampling decision. You need to capture the latency of one specific diagnostic request while keeping the normal sampling policy for other traffic. What should you do?

- [ ] A. Send the same request repeatedly from a development client until a trace for that request type appears.
- [ ] B. Send the request once and wait for Cloud Trace to capture traffic of that type automatically.
- [x] C. Send the diagnostic request with a valid `traceparent` header whose sampled flag is set to `01`.
- [ ] D. Use the Cloud Trace API to add a diagnostic attribute to spans for the request.

### Explanation

**Correct Answer**

**C. Send the diagnostic request with a valid**`**traceparent**`**header whose sampled flag is set to**`**01**`**.**

**Exam Reasoning Explanation**

The application makes its sampling decision when it starts the request span. The `traceparent` header carries that decision from the caller. In this setup, the parent-based sampler records the server span when the incoming context indicates that its parent was sampled.

**Key Exam Clues**

  * **“One specific diagnostic request”** calls for sampling that exact request.

  * **“Reads W3C Trace Context”** identifies `traceparent` as the header the application uses.

  * **“Honors the caller’s sampling decision”** means the application will act on the sampled flag.

**Why This Is Correct**

Send a valid header in the form `00-<trace-id>-<parent-span-id>-01`. The `01` flag indicates a sampled parent. The application joins that trace and exports the sampled request span through its existing pipeline. Use the trace ID to find the request in Cloud Trace and inspect its latency.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** Repeating the request may produce a trace for a later attempt. That gives you latency for a different execution.

  * **Option B — Incorrect.** Waiting allows time for a sampled span to reach Cloud Trace. The application’s sampling decision has already been made.

  * **Option D — Different Use Case.** Attributes describe span data. Adding an attribute through the Trace API does not cause the application to record a span for the request.

**Exam Trap**

Cloud Trace displays spans that the application exports. To capture a particular request, follow the sampling policy in the application and supply the trace context before it starts processing.

**Foundation Concept**

The trace ID links related spans. The sampled flag carries the caller’s recording decision. In legacy Google Cloud integrations that support `X-Cloud-Trace-Context`, `o=1` conveys the equivalent sampled-parent decision.

**Real-World Connection**

An engineer investigating a slow checkout can send one diagnostic request from a test client with a sampled trace context, then use its trace ID to inspect the latency of that exact attempt.

**Memory Hook**

The trace ID finds the request. The sampled flag helps capture it.

**30-Second Exam Takeaway**

When an OpenTelemetry service honors W3C parent sampling, send the diagnostic request with a valid `traceparent` header ending in `01`. The legacy `X-Cloud-Trace-Context` equivalent uses `o=1` where that header is supported.

**Official References**

  * [Cloud Trace — W3C and legacy Google Cloud trace headers. ](https://docs.cloud.google.com/trace/docs/trace-context)

  * [OpenTelemetry Tracing SDK — Parent-based sampling and remote sampled parents. ](https://opentelemetry.io/docs/specs/otel/trace/sdk/)

  * [Cloud Trace — Where sampling decisions are made. ](https://docs.cloud.google.com/trace/docs/trace-sampling)

  * [Cloud Trace API — Writing spans to a trace. ](https://docs.cloud.google.com/trace/docs/reference/v2/rest/v2/projects.traces/batchWrite)

---

## Question 9

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You inherit a production Spanner instance with manually provisioned compute capacity. Your manager asks you to lower its compute cost while preserving the existing availability configuration and meeting transaction latency targets during peak traffic. How should you determine whether the instance can run with fewer processing units?

- [x] A. Use Cloud Monitoring to measure Spanner CPU utilization and transaction latency across a representative workload cycle. Reduce processing units in small steps and verify headroom after each change.
- [ ] B. Use Cloud Logging to check for database errors. Reduce processing units in small steps while the error logs remain clear.
- [ ] C. Use Error Reporting to track application exceptions. Reduce processing units in small steps while exception counts remain stable.
- [ ] D. Use Cloud Trace to estimate the rate of requests to Spanner. Reduce processing units in small steps when request volume is low.

### Explanation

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

---

## Question 10

*Domain 2: Building and Testing Applications*

Your team is adding unit tests for a Cloud Run function, and you are responsible for implementing them. The function’s source code is stored in an existing Cloud Source Repositories repository. Only one designated service account has permission to deploy the function. How should you configure the process so that deployment can occur only after the unit tests pass?

- [x] A. Run Cloud Build as the designated service account. Run the unit tests first, and deploy the function from the same build if the tests pass.
- [ ] B. Run the unit tests in Cloud Build. After the tests pass, have a developer deploy the function.
- [ ] C. Run Cloud Build as the designated service account. Deploy the function first, and run the unit tests after deployment succeeds.
- [ ] D. Configure Cloud Build to deploy the function and send you a deployment approval request after the unit tests pass.

### Explanation

**Correct Answer**

**A. Run Cloud Build as the designated service account. Run the unit tests first, and deploy the function from the same build if the tests pass.**

**Exam Reasoning Explanation**

The pipeline must enforce two conditions. The source revision being deployed must pass its unit tests, and the deployment must run as the one account authorized to deploy it. A single Cloud Build workflow ties those conditions together.

**Key Exam Clues**

  * **“Only one designated service account”** identifies the required build execution identity.

  * **“Only after the unit tests pass”** makes successful testing a prerequisite for deployment.

**Why This Is Correct**

Set the designated service account on the Cloud Build trigger. Configure the deployment step to depend on the test step. Have the test runner return a failure status when a test fails so Cloud Build stops before deployment.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Incorrect.** Running the tests in Cloud Build verifies the code, but the option assigns deployment to a developer. The scenario grants deployment permission only to the designated service account.

  * **Option C — Violates Requirement.** The designated account can deploy the function, but running tests afterward allows untested code to go live.

  * **Option D — Different Use Case.** Cloud Build’s built-in approval controls when a pending build starts. The approval request leaves the deployment step’s dependency on successful tests and its execution identity unspecified.

**Exam Trap**

Check whether the test result controls the deployment step. A test result reported after deployment can reveal a defect after the code is already live.

**Foundation Concept**

Cloud Build steps normally wait for preceding steps to succeed. The `waitFor` field can make a dependency explicit when a build contains multiple independent steps.

**Real-World Connection**

A commit to the release branch triggers Cloud Build to test and deploy the same source revision. The release team limits who can modify the trigger or use the deployment service account to keep that path enforceable.

**Memory Hook**

The test result controls when deployment runs. The service account controls whether it has permission to run.

**30-Second Exam Takeaway**

Make a successful test run a dependency of the deployment step. Configure the trigger to run as the account authorized to deploy the tested revision.

**Official References**

  * [**Google Cloud — Configuring the order of build steps.**](https://docs.cloud.google.com/build/docs/configuring-builds/configure-build-step-order)

  * [Google Cloud — Create and manage build triggers. ](https://docs.cloud.google.com/build/docs/automating-builds/create-manage-triggers)

  * [Google Cloud — Deploying to Cloud Run functions. ](https://docs.cloud.google.com/build/docs/deploying-builds/deploy-functions)

  * [Google Cloud — Gate builds on approval. ](https://docs.cloud.google.com/build/docs/securing-builds/gate-builds-on-approval)

---

## Question 11

*Domain 3: Configuring Cloud-Native Applications for Deployment*

You are launching a school administration API at `https://api.example.com`. Clients will use three paths on that hostname: `/students`, `/teachers`, and `/classes`. Each path must invoke an independently deployed HTTP function. You want infrastructure to select the function based on the request path. How should you deploy the API?

- [ ] A. Deploy one Cloud Run function behind an external Application Load Balancer. Route all three paths to that function and dispatch requests in its code.
- [ ] B. Deploy one Cloud Run function and give clients its direct HTTPS URL. Implement the three routes in the function’s code.
- [x] C. Deploy three Cloud Run functions behind one external Application Load Balancer. Configure a separate backend service for each function and map each path to its corresponding backend.
- [ ] D. Deploy three Cloud Run functions and give clients each function’s direct HTTPS URL.

### Explanation

**Correct Answer**

**C. Deploy three Cloud Run functions behind one external Application Load Balancer. Configure a separate backend service for each function and map each path to its corresponding backend.**

**Exam Reasoning Explanation**

The API needs one public hostname and three independently deployed functions. An external Application Load Balancer can serve the hostname over HTTPS and use a URL map to select the backend service for each path.

**Key Exam Clues**

  * **“Three paths on that hostname”** calls for a shared HTTPS frontend.

  * **“Independently deployed HTTP function”** calls for a separate Cloud Run function deployment for each operation.

  * **“Infrastructure to select the function”** points to path rules in the load balancer’s URL map.

**Why This Is Correct**

Deploy the students, teachers, and classes handlers as separate Cloud Run functions. For each function, create a serverless network endpoint group (NEG) in the same region and attach it to the corresponding backend service. Configure the URL map for `api.example.com` so `/students`, `/teachers`, and `/classes` each route to the intended backend.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** The load balancer provides a shared frontend, but all three paths reach one deployed function. The application code performs the dispatch, and the handlers share the same deployment.

  * **Option B — Violates Requirement.** One function can handle several paths in code. This design leaves the three operations coupled to a single deployment and puts routing in the application.

  * **Option D — Violates Requirement.** The functions can be deployed independently, but their direct URLs provide no shared routing for the three paths on `api.example.com`.

**Exam Trap**

One public hostname can serve multiple backends. Check where path selection happens and whether each handler can be deployed independently.

**Foundation Concept**

The URL map matches the hostname and path to a backend service. The serverless NEG connects that backend service to the Cloud Run function that handles the request.

**Real-World Connection**

The school administration team can release an update to the teachers function on its own. Clients keep using `/teachers`, and the students and classes functions require no redeployment.

**Memory Hook**

One hostname. A path rule for each function.

**30-Second Exam Takeaway**

For independently deployed Cloud Run functions under one HTTPS hostname, use an external Application Load Balancer with path-based routing. Connect each backend service to its function using a serverless NEG.

**Official References**

  * [**Cloud Load Balancing — URL maps, host rules, and path matching.**](https://docs.cloud.google.com/load-balancing/docs/url-map-concepts)

  * [Cloud Load Balancing — Serverless NEGs and regional function targets. ](https://docs.cloud.google.com/load-balancing/docs/negs/serverless-neg-concepts)

  * [Cloud Load Balancing — Set up an external Application Load Balancer for serverless backends. ](https://docs.cloud.google.com/load-balancing/docs/https/setup-global-ext-https-serverless)

  * [Cloud Run functions — Function entry points and separate deployments. ](https://docs.cloud.google.com/run/docs/write-functions)

---

## Question 12

*Domain 2: Building and Testing Applications*

You are building a Java web application whose backend must call Google Cloud APIs on behalf of signed-in users. Each user must authorize access with their own Google Account. Which workflow should the application implement?

- [ ] A. Redirect the user to Google to sign in and approve the requested permissions. Receive an authorization code in the redirect. Store the code in a browser cookie. Have the browser present that code when calling Google Cloud APIs.
- [x] B. Redirect the user to Google to sign in and approve the requested permissions. Receive an authorization code at the application’s callback. Exchange the code for an access token from the backend. Use the access token to call Google Cloud APIs.
- [ ] C. Ask the user for their Google Account username and password. Store the username and a SHA hash of the password in the application database. Send the username and hash in the `Authorization` header of HTTPS requests to Google Cloud APIs.
- [ ] D. Ask the user for their Google Account username and password. Submit the credentials to Google over HTTPS and request an access token. Receive the token after Google validates the credentials. Use the token to call Google Cloud APIs.

### Explanation

**Correct Answer**

**B. Redirect the user to Google to sign in and approve the requested permissions. Receive an authorization code at the application’s callback. Exchange the code for an access token from the backend. Use the access token to call Google Cloud APIs.**

**Exam Reasoning Explanation**

The backend needs delegated access under the user’s identity. In the OAuth 2.0 authorization code flow, Google handles sign-in and consent, and the backend obtains a scoped access token for API calls.

**Key Exam Clues**

  * **“Java web application”** identifies a server-side client that can handle the callback and exchange the code.

  * **“On behalf of signed-in users”** requires delegated access under each user’s identity.

  * **“Authorize access with their own Google Account”** points to Google’s sign-in and consent flow.

**Why This Is Correct**

The application sends the user to Google’s authorization endpoint with the required OAuth scopes. Google returns the authorization code to the registered redirect URI. The Java backend exchanges the code at Google’s token endpoint and presents the resulting access token in the `Authorization: Bearer` header.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** The sign-in and consent steps are valid. The authorization code must be redeemed at the token endpoint before the application can call the API with an access token. Storing the code in a cookie does not perform that exchange.

  * **Option C — Incorrect.** A username and password hash are not valid OAuth credentials for Google Cloud API calls. Collecting and storing them also exposes user credentials to the application.

  * **Option D — Incorrect.** Google’s web-server OAuth flow uses an authorization code for the initial token exchange. Sending a user’s password over HTTPS does not make it a supported exchange.

**Exam Trap**

The authorization code arrives through the browser redirect, which can make it look like the final credential. Its destination is the token endpoint. The resulting access token is the credential the API receives.

**Foundation Concept**

OAuth scopes limit what the application can request on the user’s behalf. The user’s IAM permissions still determine whether the requested operation is allowed on the Google Cloud resource.

**Real-World Connection**

An internal Java portal can show engineers the Google Cloud resources they’re authorized to view. After an engineer grants consent, the portal’s backend uses that engineer’s access token for the API calls.

**Memory Hook**

Send the code to the token endpoint. Send the access token to the API.

**30-Second Exam Takeaway**

For server-side API calls under a user’s identity, use the OAuth 2.0 authorization code flow. Let Google handle sign-in and consent, redeem the code on the backend, and make API requests with the access token.

**Official References**

  * [Google for Developers — Using OAuth 2.0 for Web Server Applications. ](https://developers.google.com/identity/protocols/oauth2/web-server)

  * [Google Cloud — Authentication for Google Cloud APIs and services. ](https://docs.cloud.google.com/docs/authentication)

  * [**IETF — Best Current Practice for OAuth 2.0 Security, RFC 9700.**](https://www.rfc-editor.org/rfc/rfc9700.html)

---

## Question 13

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your team releases daily updates to a microservices application on Google Kubernetes Engine (GKE). The application uses many distinct Linux container images. Before each rollout, the team needs visibility into any known operating system (OS) vulnerabilities detected in the new images. Which approach follows Google Cloud’s recommended practices?

- [ ] A. Enable automatic scanning with Artifact Analysis, push new images to Artifact Registry, and review only critical OS vulnerability findings before deployment.
- [ ] B. Request a scan for each new image through the Container Analysis REST API and review the OS vulnerability findings before deployment.
- [x] C. Enable automatic scanning with Artifact Analysis, push new images to Artifact Registry, and review all reported OS vulnerabilities before deployment.
- [ ] D. Run an on-demand scan for each new image using the Google Cloud CLI and review the OS vulnerability findings before deployment.

### Explanation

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

---

## Question 14

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

A Python application runs in production on Cloud Run. It needs to read and write objects in a Cloud Storage bucket in the same Google Cloud project. Which configuration grants the application access according to the principle of least privilege?

- [ ] A. Configure Cloud Run to use a new user-managed service account with the Storage Admin IAM role.
- [ ] B. Configure Cloud Run to use a new user-managed service account with the Editor IAM role on the project.
- [ ] C. Continue using the default service account assigned to the production Cloud Run revision.
- [x] D. Configure Cloud Run to use a new user-managed service account with a custom IAM role.

### Explanation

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

---

## Question 15

*Domain 2: Building and Testing Applications*

You want to deploy a new application to Cloud Run, and the source code has no Dockerfile. Your organization requires the built image to be published to its designated central Artifact Registry Docker repository, which is separate from Cloud Run’s default source-deployment repository. Which two approaches build and publish the image to the required repository? **(Choose two.)**

- [x] A. Submit a Cloud Build job that uses buildpacks and publishes the image to the central repository.
- [ ] B. Upload the application’s source code directly to the central Artifact Registry Docker repository.
- [ ] C. Run `gcloud run deploy` with `--platform=kubernetes` to build the container image.
- [x] D. Run `pack build` with Google Cloud buildpacks and publish the image to the central repository.
- [ ] E. Run `gcloud run deploy` with `--source` and leave the image destination unset.

### Explanation

**Correct Answer**

**A. Submit a Cloud Build job that uses buildpacks and publishes the image to the central repository.**

**D. Run**`**pack build**`**with Google Cloud buildpacks and publish the image to the central repository.**

**Exam Reasoning Explanation**

Each approach must meet two requirements: build a runnable image from source without a Dockerfile, and publish that image to a specific repository. Both buildpack workflows let you specify the destination image URI.

**Key Exam Clues**

  * **“No Dockerfile”** points to buildpacks for building the container from source.

  * **“Designated central Artifact Registry Docker repository”** means the build output must go to a specific destination.

  * **“Build and publish”** requires both image creation and upload.

**Why This Is Correct**

  * **Option A:** `gcloud builds submit --pack image=IMAGE_URI` runs the build in Cloud Build and publishes the result to the Artifact Registry repository named in `IMAGE_URI`.

  * **Option D:** With a Google Cloud buildpack builder, `pack build --publish IMAGE_URI` builds from source and publishes the image directly to the specified repository.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Incorrect.** An Artifact Registry Docker repository stores container images. The application source still needs a build step to produce an image.

  * **Option C — Outdated.** The legacy `--platform=kubernetes` flag selected a Kubernetes deployment target. It leaves the build method and image destination unspecified.

  * **Option E — Violates Requirement.** `--source` can build the application without a Dockerfile. With the image destination unset, Cloud Run stores the image in its default `cloud-run-source-deploy` repository.

**Exam Trap**

The current Cloud Run CLI supports combining `--source` with `--image` to specify an Artifact Registry destination. Option E leaves `--image` unset, so the default repository applies.

**Foundation Concept**

Buildpacks detect the application runtime and dependencies and turn source code into a runnable container image. The image URI identifies where to publish that image and what Cloud Run can deploy.

**Real-World Connection**

A release pipeline can use Cloud Build with buildpacks to publish a commit-tagged image to the central repository. It can then deploy that exact image to Cloud Run by digest.

**Memory Hook**

Buildpacks create the image. The image URI selects the repository.

**30-Second Exam Takeaway**

For a Dockerfile-free build with an explicit registry destination, use `gcloud builds submit --pack image=IMAGE_URI` or `pack build --publish IMAGE_URI`. When evaluating a Cloud Run source deployment, check whether the command specifies the image destination.

**Official References**

  * [Google Cloud — Build sources to containers. ](https://docs.cloud.google.com/run/docs/building/containers)

  * [Google Cloud — Deploy services from source code. ](https://docs.cloud.google.com/run/docs/deploying-source-code)

  * [**Google Cloud CLI — gcloud run deploy.**](https://docs.cloud.google.com/sdk/gcloud/reference/run/deploy)

---

## Question 16

*Domain 2: Building and Testing Applications*

Your company operates an ecommerce site in one region and plans to expand internationally. You need a relational database and a schema that can handle growing transaction volume. The `Transactions` table must store every customer transaction and enforce uniqueness for each `TransactionId` and `CustomerId` pair. Which design should you choose?

- [ ] A. Use Cloud SQL with a composite primary key of (`TransactionId`, `CustomerId`). Generate `TransactionId` as a random UUID.
- [x] B. Use Spanner with a composite primary key of (`TransactionId`, `CustomerId`). Generate `TransactionId` as a random UUID.
- [ ] C. Use Cloud SQL with a composite primary key of (`TransactionId`, `CustomerId`). Generate `TransactionId` as a sequential integer.
- [ ] D. Use Spanner with a composite primary key of (`TransactionId`, `CustomerId`). Generate `TransactionId` as a sequential integer.

### Explanation

**Correct Answer**

**B. Use Spanner with a composite primary key of (**`**TransactionId**`**,**`**CustomerId**`**). Generate**`**TransactionId**`**as a random UUID.**

**Exam Reasoning Explanation**

The design needs to scale at two levels. Spanner provides a relational database with a path from regional to multi-region deployment. A random leading key distributes transaction inserts across its key space as write volume grows.

**Key Exam Clues**

  * **“Expand internationally”** favors a database with regional and multi-region configurations.

  * **“Growing transaction volume”** makes write distribution important.

  * **“Each**`**TransactionId**`**and**`**CustomerId**`**pair”** calls for a composite key that permits multiple transactions per customer.

**Why This Is Correct**

Spanner organizes rows by primary-key range. Using a random version 4 UUID for the leading `TransactionId` spreads inserts across those ranges and reduces the risk of a write hotspot. The composite primary key rejects duplicate pairs.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Cloud SQL can store UUIDs and enforce the composite key. Its read replicas can offload queries, while transaction writes still go to the primary instance.

  * **Option C — Technically Possible but Not Best.** Sequential IDs can identify transactions in Cloud SQL. The application still relies on a single primary instance for writes as transaction volume grows.

  * **Option D — Technically Possible but Not Best.** Spanner fits the expansion plan, but a sequential leading key directs new inserts to the same end of the key space and can create a write hotspot.

**Exam Trap**

`CustomerId` can appear in many transaction rows. The composite primary key enforces uniqueness of the pair. If `TransactionId` must also be unique across customers, enforce that with a separate uniqueness constraint.

**Foundation Concept**

Column order serves two purposes. The full key identifies the row, and the leading column has the strongest influence on where Spanner places new rows.

**Real-World Connection**

An ecommerce team can start with a regional Spanner instance and move to a multi-region configuration as it enters new markets. The same UUID-based transaction key continues to distribute inserts as checkout traffic grows.

**Memory Hook**

The full key identifies the row. The first key column drives write distribution.

**30-Second Exam Takeaway**

For a relational workload that needs to scale globally, evaluate Spanner. On a high-write table, use a well-distributed leading key such as a random version 4 UUID to reduce hotspot risk.

**Official References**

  * [Google Cloud — Spanner schema design best practices. ](https://docs.cloud.google.com/spanner/docs/schema-design)

  * [**Google Cloud — Spanner regional, dual-region, and multi-region configurations.**](https://docs.cloud.google.com/spanner/docs/instance-configurations)

  * [Google Cloud — About replication in Cloud SQL. ](https://docs.cloud.google.com/sql/docs/postgres/replication)

---

## Question 17

*Domain 2: Building and Testing Applications*

Your team notices a spike in errors from a Cloud Run application in its production project. The application consumes messages from Pub/Sub topic A, processes them, and publishes the results to topic B. You have mock messages available. How should you use them to investigate the errors?

- [ ] A. Publish the mock messages to topic A using the `gcloud` CLI. Set the application’s logging level to `DEBUG` or `INFO`, then inspect its logs.
- [ ] B. Publish the mock messages to topic A using the Google Cloud console. Set the application’s logging level to `DEBUG` or `INFO`, then inspect its logs.
- [ ] C. Start the Pub/Sub emulator on your workstation and configure the production application to use its local topics. Publish the mock messages to local topic A, then inspect the application logs.
- [x] D. Start the Pub/Sub emulator and run the application locally in Cloud Code’s Cloud Run emulator. Set logging to `DEBUG` or `INFO`, publish the mock messages to local topic A, and inspect the logs.

### Explanation

**Correct Answer**

**D. Start the Pub/Sub emulator and run the application locally in Cloud Code’s Cloud Run emulator. Set logging to**`**DEBUG**`**or**`**INFO**`**, publish the mock messages to local topic A, and inspect the logs.**

**Exam Reasoning Explanation**

Reproduce the message flow in an isolated environment. Running both the application and Pub/Sub locally lets you replay the same inputs, inspect the processing path, and check the output while keeping test traffic out of production.

**Key Exam Clues**

  * **“Production project”** makes isolating test traffic important.

  * **“Consumes messages from Pub/Sub topic A”** and **“publishes the results to topic B”** identify the input and output to reproduce locally.

  * **“Mock messages available”** gives you controlled inputs you can replay while investigating the failure.

**Why This Is Correct**

Create topics A and B and a subscription to topic A in the Pub/Sub emulator. Point the local application’s Pub/Sub clients to the emulator and publish the mock messages with a supported client library. Use the application logs and output on local topic B to narrow down where processing fails.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** The `gcloud` CLI can publish to managed Pub/Sub. Publishing to production topic A can trigger the live application and send test results downstream through topic B.

  * **Option B — Technically Possible but Not Best.** The console can also publish to the production topic. The mock messages would enter the same live subscription and processing path.

  * **Option C — Incorrect.** The emulator listens on the workstation’s loopback interface by default. A production Cloud Run instance cannot reach that endpoint through its own loopback address. Reconfiguring the production service also changes its live message flow.

**Exam Trap**

Mock messages still trigger real processing when published to a live topic. Choosing the console or CLI changes how you publish, while the destination determines which subscribers receive the messages.

**Foundation Concept**

Cloud Code runs the application locally, and the Pub/Sub emulator provides the local messaging API. This setup can reproduce application-level message handling. Managed features such as Pub/Sub IAM require separate verification.

**Real-World Connection**

Replay a known-good message and one with a missing field. Compare the logs and check which message produces an output on local topic B to isolate the failing processing stage.

**Memory Hook**

Local app, local topics, repeatable inputs.

**30-Second Exam Takeaway**

For a Cloud Run application that consumes and publishes Pub/Sub messages, reproduce both sides of the message flow locally. Replay mock inputs and use logs and output messages to locate the failure.

**Official References**

  * [Google Cloud — Test a Cloud Run service locally. ](https://docs.cloud.google.com/run/docs/testing/local)

  * [Google Cloud — Testing apps locally with the Pub/Sub emulator. ](https://docs.cloud.google.com/pubsub/docs/emulator)

  * [Google Cloud — Publish messages to Pub/Sub topics. ](https://docs.cloud.google.com/pubsub/docs/publisher)

---

## Question 18

*Domain 4: Integrating Applications with Google Cloud Services*

A Go web application running on Google Kubernetes Engine (GKE) is using more CPU and memory than usual. You need to identify the functions and call paths responsible for the highest CPU consumption and heap usage. What should you do?

- [ ] A. Install the Snapshot Debugger agent on the VM hosting the workload. Capture snapshots of slow functions and inspect their stack frames and local variables.
- [ ] B. Query the application logs in Cloud Logging. Use a Python script to subtract function entry timestamps from exit timestamps and rank the functions by duration.
- [ ] C. Configure an OpenTelemetry tracer provider to export spans to Cloud Trace. Review request and span latency in Trace Explorer to locate bottlenecks.
- [x] D. Add the Cloud Profiler package to the Go application and start the profiling agent. Review the CPU time and heap flame graphs in the Google Cloud console.

### Explanation

**Correct Answer**

**D. Add the Cloud Profiler package to the Go application and start the profiling agent. Review the CPU time and heap flame graphs in the Google Cloud console.**

**Exam Reasoning Explanation**

The task is to attribute resource consumption to source code. CPU profiles show where the application spends CPU time, and heap profiles show which allocation paths account for memory in use when the profile is collected.

**Key Exam Clues**

  * **“Go web application”** identifies a runtime supported by the Cloud Profiler agent.

  * **“Functions and call paths”** calls for stack-level attribution.

  * **“CPU consumption and heap usage”** requires two profile types to answer two distinct questions.

**Why This Is Correct**

Import `cloud.google.com/go/profiler` and call `profiler.Start` during application startup. In Cloud Profiler, select **CPU time** to investigate CPU-heavy call paths and **Heap** to find allocation paths associated with memory in use. Select **Allocated heap** if you also need to investigate allocation churn, including memory that was subsequently freed.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** A debug snapshot captures application state at a particular point, including local variables and the call stack. It provides no aggregate measure of CPU or heap usage. Google shut down the managed Cloud Debugger service, and the open source Snapshot Debugger was archived.

  * **Option B — Different Use Case.** Subtracting entry and exit timestamps estimates elapsed time for functions with matching log entries. That time can include waiting on I/O, and the timestamps provide no memory attribution.

  * **Option C — Different Use Case.** Cloud Trace shows where requests spend time across instrumented operations. Span duration can reveal a slow dependency, while the question asks which application functions consume CPU and heap memory.

**Exam Trap**

A slow function may spend most of its time waiting for a network response. Use the CPU profile to determine whether that function is actually consuming CPU.

**Foundation Concept**

A flame graph’s width represents the metric selected for the profile. In a CPU flame graph, a wide frame can reflect work done by the function itself or by functions it calls. Follow the stack to find where the work occurs.

**Real-World Connection**

After a GKE rollout, compare profiles from before and after the change. The CPU profile might point to a new serialization path, while the heap profile shows that a cache accounts for most of the increase in memory use.

**Memory Hook**

CPU profile for computation. Heap profile for live allocations. Trace for request latency.

**30-Second Exam Takeaway**

When a question asks which code consumes CPU or memory, choose profiling. Use CPU time for computation and heap for memory in use at collection time.

**Official References**

  * [Google Cloud — Profiling Go applications. ](https://docs.cloud.google.com/profiler/docs/profiling-go)

  * [**Google Cloud — Tutorial: Optimize a Go app.**](https://docs.cloud.google.com/profiler/docs/quickstart-go-app)

  * [Google Cloud — Cloud Trace overview. ](https://docs.cloud.google.com/trace/docs/overview)

  * [Google Cloud — Cloud Debugger deprecation. ](https://docs.cloud.google.com/stackdriver/docs/deprecations/debugger-deprecation)

---

## Question 19

*Domain 3: Configuring Cloud-Native Applications for Deployment*

A container running on Google Kubernetes Engine (GKE) takes longer to initialize on some launches. Its existing liveness probe sometimes fails before initialization finishes. Which change best handles the variable startup time?

- [ ] A. Add a readiness probe to the container.
- [x] B. Add a startup probe to the container.
- [ ] C. Raise the container’s CPU limit.
- [ ] D. Extend the liveness probe’s initial delay.

### Explanation

**Correct Answer**

**B. Add a startup probe to the container.**

**Exam Reasoning Explanation**

The failures occur during initialization. A startup probe lets Kubernetes wait for a successful startup check before it begins liveness checks, even when initialization time varies.

**Key Exam Clues**

  * **“Takes longer to initialize on some launches”** points to a startup check that can succeed at different times.

  * **“Fails before initialization finishes”** identifies when the liveness check is premature.

**Why This Is Correct**

Kubernetes runs the startup probe until it succeeds or reaches its failure threshold. While the startup check is pending, Kubernetes holds off on liveness and readiness probes. Set the startup probe’s `periodSeconds` and `failureThreshold` to allow enough time for a slow launch.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** A readiness probe controls whether the Pod receives Service traffic. Liveness checks run independently of the readiness result.

  * **Option C — Different Use Case.** Raising the CPU limit can help if CPU throttling is slowing initialization. The scenario gives no evidence of throttling, and the change leaves the probe schedule in place.

  * **Option D — Technically Possible but Not Best.** A longer `initialDelaySeconds` can prevent early failures when startup time is predictable. It applies the same delay to every launch, including fast ones.

**Exam Trap**

A readiness probe can keep traffic away during initialization. The startup probe is the one that gates liveness checks.

**Foundation Concept**

Startup checks whether initialization has finished. Liveness checks whether the container needs a restart. Readiness checks whether the Pod should receive traffic.

**Real-World Connection**

A service may take longer to start when it loads an empty cache. A startup probe can allow time for that work while liveness checks can take over as soon as the startup check succeeds.

**Memory Hook**

Startup gates checks. Liveness triggers restarts. Readiness gates traffic.

**30-Second Exam Takeaway**

When liveness checks fail during variable initialization, add a startup probe with a suitable failure threshold. Once it succeeds, Kubernetes can begin the regular health checks.

**Official References**

  * [**Kubernetes — Configure Liveness, Readiness and Startup Probes.**](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)

  * [Google Cloud — Troubleshoot CrashLoopBackOff events in GKE. ](https://docs.cloud.google.com/kubernetes-engine/docs/troubleshooting/crashloopbackoff-events)

  * [Kubernetes — Resource Management for Pods and Containers. ](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)

---

## Question 20

*Domain 3: Configuring Cloud-Native Applications for Deployment*

You are preparing to release a new container revision through an existing Deployment in a production Google Kubernetes Engine (GKE) cluster. The new container might fail after deployment, so you want to limit the impact on the running application. Which configuration is the best fit?

- [ ] A. Roll out the revision through the Deployment and set the HorizontalPodAutoscaler’s scale-down policy `value` to `0`.
- [ ] B. Replace the Deployment with a StatefulSet, then roll out the revision with a PodDisruptionBudget set to `minAvailable: "80%"`.
- [x] C. Roll out the revision through the Deployment and configure a PodDisruptionBudget with `minAvailable: "80%"`.
- [ ] D. Replace the Deployment with a StatefulSet, then roll out the revision with the HorizontalPodAutoscaler’s scale-down policy `value` set to `0`.

### Explanation

**Correct Answer**

**C. Roll out the revision through the Deployment and configure a PodDisruptionBudget with**`**minAvailable: "80%"**`**.**

**Exam Reasoning Explanation**

C is the best of the listed options because it keeps the existing Deployment and uses its native rolling update strategy. The Deployment’s rollout settings control how Pods are replaced. The PodDisruptionBudget separately limits voluntary evictions, such as those requested during a node drain.

**Key Exam Clues**

  * **“Existing Deployment”** points to the controller that already manages the application.

  * **“The new container might fail”** makes it important to retain healthy replicas while the new ones start.

**Why This Is Correct**

A Deployment rolling update gradually scales up the new ReplicaSet and scales down the old one as new Pods become available. Configure the Deployment’s `maxUnavailable` and `maxSurge` to control how much capacity can be lost or added during the rollout. The 80% PodDisruptionBudget applies when Kubernetes evaluates eviction requests.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** An HPA scaling policy requires a `value` greater than zero. The HPA manages replica count in response to metrics. The Deployment manages how the revision rolls out.

  * **Option B — Different Use Case.** A StatefulSet is useful for workloads that need stable Pod identities or per-Pod storage. The scenario gives no reason to change controllers, and the PodDisruptionBudget still applies to evictions.

  * **Option D — Incorrect.** Changing to a StatefulSet adds an unnecessary migration, and the HPA policy still rejects `value: 0`.

**Exam Trap**

The two availability settings apply to different operations. To require at least 80% availability during a Deployment rollout, set the Deployment’s `maxUnavailable` to `20%`. A PodDisruptionBudget with `minAvailable: "80%"` applies that threshold to voluntary evictions.

**Foundation Concept**

The Deployment replaces Pods during a release. The HPA adjusts the desired replica count. The PodDisruptionBudget constrains voluntary evictions.

**Real-World Connection**

If the cluster has room for an extra Pod, use `maxUnavailable: 0` and `maxSurge: 1` with a readiness probe that checks whether the new Pod can serve requests. Monitor the rollout and revert to the previous revision if the release fails validation.

**Memory Hook**

Deployment settings govern replacements. Disruption budgets govern evictions.

**30-Second Exam Takeaway**

For a risky GKE revision, keep the Deployment and configure its rolling update limits. Use a PodDisruptionBudget to protect the workload during voluntary evictions.

**Official References**

  * [Kubernetes — Deployments. ](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

  * [**Kubernetes — Disruptions.**](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/)

  * [Kubernetes — HorizontalPodAutoscaler API reference. ](https://kubernetes.io/docs/reference/kubernetes-api/autoscaling/horizontal-pod-autoscaler-v2/)

  * [Google Cloud — About StatefulSets in GKE. ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/statefulset)

---

## Question 21

*Domain 3: Configuring Cloud-Native Applications for Deployment*

Before rolling out a new application version to all production users, you want to test it with selected users based on their device operating system. If the release causes errors, you need to redirect traffic to the stable version quickly. Which deployment and routing configuration should you use?

- [ ] A. Deploy both revisions to Cloud Run and direct a share of traffic to the new revision using its revision tag.
- [ ] B. Deploy both versions to App Engine and split traffic between them by client IP address.
- [x] C. Deploy both versions to Google Kubernetes Engine (GKE) with Cloud Service Mesh and route requests to the new version based on the HTTP `User-Agent` header.
- [ ] D. Deploy both versions to Compute Engine and use Cloud Service Mesh to split traffic between them using predefined weights.

### Explanation

**Correct Answer**

**C. Deploy both versions to Google Kubernetes Engine (GKE) with Cloud Service Mesh and route requests to the new version based on the HTTP**`**User-Agent**`**header.**

**Exam Reasoning Explanation**

Entry into the canary group depends on the client’s reported operating system. A header-based rule can send matching requests to the new version and route all other requests to the stable version. Keeping both versions deployed lets you roll back by changing the route.

**Key Exam Clues**

  * **“Based on their device operating system”** calls for matching a client attribute carried in the request.

  * **“Selected users”** calls for a rule that defines which requests qualify for the canary.

  * **“Redirect traffic to the stable version quickly”** favors a routing change that reuses the running stable version.

**Why This Is Correct**

Configure an Istio `VirtualService` at the mesh ingress. Place the `user-agent` match for the target operating system before the default route. Send matching requests to the new version and send the rest to the stable version. If errors appear, remove the canary rule so all incoming requests follow the stable route.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** A Cloud Run revision tag gives you a direct URL for testing, and Cloud Run can assign a percentage of traffic to that revision. The tag alone provides no operating-system match.

  * **Option B — Different Use Case.** App Engine can split traffic by hashing the client IP address. The resulting group is based on network address, which does not identify the device’s operating system.

  * **Option D — Technically Possible but Not Best.** Weights control the proportion of traffic each version receives. A weight-only rule distributes requests without selecting an operating-system group.

**Exam Trap**

A **match condition** determines which requests qualify for a route. A **weight** determines how qualifying traffic is divided among that route’s destinations.

**Foundation Concept**

A canary rollout keeps the stable version available while a limited group tries the new version. Routing rules control exposure and give operators a way to restore traffic to the stable version.

**Real-World Connection**

Route requests whose `User-Agent` reports Android to the canary and keep the stable version as the default. If error rates rise for the canary, remove the Android routing rule.

**Memory Hook**

Match the header to select the group. Restore the stable route to roll back.

**30-Second Exam Takeaway**

When a canary must target users by a request attribute, use a routing match for that attribute. Keep the stable version running so you can roll back by updating the route.

**Official References**

  * [Google Cloud — Cloud Service Mesh canary deployments. ](https://docs.cloud.google.com/service-mesh/docs/tutorials/canary-deployment)

  * [Istio — VirtualService routing and HTTP header matching. ](https://istio.io/latest/docs/reference/config/networking/virtual-service/)

  * [Google Cloud — Cloud Run rollbacks, gradual rollouts, and traffic migration. ](https://docs.cloud.google.com/run/docs/rollouts-rollbacks-traffic-migration)

  * [Google Cloud — Splitting traffic in App Engine. ](https://docs.cloud.google.com/appengine/docs/standard/splitting-traffic)

---

## Question 22

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your team is building the backend for a payroll application’s interactive voice response (IVR) system. Each caller has a unique IVR session, and the IVR system keeps a dedicated gRPC connection to the backend for that session. If the connection drops, the IVR system reconnects, adding a small delay to the call.

Calls last between 1 and 30 minutes and occur mostly during business hours. Volume spikes around known dates, such as paydays, and when major payroll changes occur. Where should you deploy the backend to minimize cost, implementation effort, and operational overhead?

- [ ] A. Run the backend on Compute Engine virtual machines.
- [ ] B. Deploy the backend to a Google Kubernetes Engine (GKE) Standard cluster.
- [x] C. Deploy the backend as a Cloud Run service.
- [ ] D. Implement the backend as a Cloud Run function.

### Explanation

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

---

## Question 23

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are developing an application on Google Cloud that uses an existing MySQL schema. You expect a high volume of reads and writes, and the database will need regular backups and ongoing capacity planning. Your team can handle routine configuration and monitoring but has limited time for database administration. How should you host the database?

- [ ] A. Provision a Firestore database and import the application data into it.
- [ ] B. Provision a Spanner database and import the existing MySQL schema into it.
- [x] C. Provision a Cloud SQL for MySQL instance and import the existing MySQL schema into it.
- [ ] D. Deploy MySQL on Compute Engine from Google Cloud Marketplace and import the schema with a MySQL client.
- [ ] E. Provision a Bigtable instance and import the application data into it.

### Explanation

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

---

## Question 24

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your ecommerce application runs behind a global external Application Load Balancer. You want to run a randomized A/B test to measure how a new product recommendation algorithm affects sales. How should you route live traffic during the experiment?

- [ ] A. Duplicate incoming requests to the application version that runs the new algorithm.
- [ ] B. Route requests to the two application versions based on HTTP header values.
- [ ] C. Turn on the feature flag for the new algorithm on one application instance.
- [x] D. Assign traffic weights to the backend services that run the current and new application versions.

### Explanation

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

---

## Question 25

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

A web application uploads logs daily to a Cloud Storage bucket. Authorized users frequently review logs from the first 14 days for critical events. After that, an external auditor reviews the logs once a year. The logs must be retained for at least seven years. Which two actions meet the retention requirement and minimize storage costs? **(Choose two.)**

- [ ] A. Issue JSON Web Tokens (JWTs) to users who need to read logs stored in Coldline.
- [x] B. Configure an Object Lifecycle Management rule to transition log objects to Coldline after their first 14 days.
- [ ] C. Configure an Object Lifecycle Management rule to transition log objects to Nearline after their first 14 days.
- [ ] D. Run a scheduled job that changes the storage class of log objects to Coldline after their first 14 days.
- [x] E. Set a bucket retention policy of at least seven years and lock it with Bucket Lock.

### Explanation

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

---

## Question 26

*Domain 2: Building and Testing Applications*

Your team is developing a Cloud Run function that responds to Cloud Storage events. You want to shorten the edit-and-test cycle while verifying how the function handles those events. Which approach follows Google Cloud’s recommended practices?

- [x] A. Install the Functions Framework and run a local copy of the function. Edit the copy and use `curl` to send mock Cloud Storage events to it.
- [ ] B. Duplicate the function in the Google Cloud console and edit the copy in the source editor. Update the web application to invoke the copy and test it in production.
- [ ] C. Create a second function that reacts to Cloud Audit Logs for the original function’s `cloudfunctions.functions.sourceCodeSet` operation. Send mock requests to the second function to evaluate its behavior.
- [ ] D. Duplicate the function and rewrite the copy as an HTTP-triggered function. Edit the copy and send mock requests to its HTTP endpoint.

### Explanation

**Correct Answer**

**A. Install the Functions Framework and run a local copy of the function. Edit the copy and use**`**curl**`**to send mock Cloud Storage events to it.**

**Exam Reasoning Explanation**

The behavior under test is how the function processes a Cloud Storage event. The Functions Framework runs the same event handler locally, so you can edit the code and replay representative events without a cloud deployment for every change.

**Key Exam Clues**

  * **“Responds to Cloud Storage events”** identifies the event format the test should preserve.

  * **“Shorten the edit-and-test cycle”** favors running the function locally and reusing mock inputs.

  * **“Verify how the function handles those events”** points to testing the existing handler signature.

**Why This Is Correct**

Start the local Functions Framework with the function’s entry point and CloudEvent signature. Use `curl` to send a representative event to the local endpoint. For an object upload, use the event type `google.cloud.storage.object.v1.finalized` and include the bucket and object details in the payload.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Technically Possible but Not Best.** The console can edit and redeploy a function, but this workflow requires cloud deployments and a production application change for testing.

  * **Option C — Incorrect.** `cloudfunctions.functions.sourceCodeSet` is an IAM permission associated with source-code administration. The audit activity it relates to describes changes to a function, which is a different input from a Cloud Storage object event.

  * **Option D — Technically Possible but Not Best.** An HTTP-triggered copy can accept mock requests, but rewriting the handler changes the interface the team needs to test.

**Exam Trap**

`curl` sends HTTP requests, and HTTP can carry a CloudEvent. The Functions Framework can decode that event and pass it to the original event handler.

**Foundation Concept**

Local testing verifies how the handler processes an event. A deployed integration test verifies that Cloud Storage and Eventarc deliver the event with the expected permissions and configuration.

**Real-World Connection**

Keep sample events for a valid upload and an unexpected object name. Replay both locally after each change and check that the function processes the expected object and handles the other case correctly.

**Memory Hook**

Keep the event handler. Replay the event locally.

**30-Second Exam Takeaway**

For rapid iteration on a Cloud Storage-triggered function, run its existing CloudEvent handler locally with the Functions Framework and send representative CloudEvents with `curl`.

**Official References**

  * [Google Cloud — Local functions development. ](https://docs.cloud.google.com/run/docs/local-dev-functions)

  * [Google Cloud — Cloud Run function triggers. ](https://docs.cloud.google.com/run/docs/function-triggers)

  * [Google Cloud — Cloud Run functions audit logging. ](https://docs.cloud.google.com/functions/docs/monitoring/audit-logging)

  * [Google Cloud — Deploy and edit a Cloud Run function using the console. ](https://docs.cloud.google.com/run/docs/quickstarts/functions/deploy-functions-console)

---

## Question 27

*Domain 3: Configuring Cloud-Native Applications for Deployment*

Your organization uses Cloud Deploy to release a web application to three Google Kubernetes Engine (GKE) clusters in order: Dev, Test, and Prod. When a release rolls out successfully to Dev, it should be promoted automatically to Test. Which configuration follows Google Cloud’s recommended approach?

- [ ] A. Trigger a Cloud Build pipeline on successful build notifications from `cloud-builds` and use the `gke-deploy` builder to deploy directly to Test.
- [ ] B. Trigger a Cloud Build pipeline on successful Dev rollout notifications from `clouddeploy-operations` and have the pipeline promote the release to Test.
- [ ] C. Trigger a Cloud Run function on successful build notifications from `cloud-builds` and have it call the Cloud Deploy API to promote the release to Test.
- [x] D. Add a Cloud Deploy `Automation` resource that selects Dev and uses a `promoteReleaseRule` to promote the release to Test.

### Explanation

**Correct Answer**

**D. Add a Cloud Deploy**`**Automation**`**resource that selects Dev and uses a**`**promoteReleaseRule**`**to promote the release to Test.**

**Exam Reasoning Explanation**

The event that should trigger promotion is a successful **Dev rollout**. Cloud Deploy already tracks that result and can use it to promote the same release to Test.

**Key Exam Clues**

  * **“Uses Cloud Deploy”** identifies the service that already manages the release and its progression.

  * **“Rolls out successfully to Dev”** makes rollout success the prerequisite.

  * **“Promoted automatically to Test”** calls for a release promotion rule scoped to that transition.

**Why This Is Correct**

Create an `Automation` resource for the delivery pipeline. Select Dev as the source target and set `destinationTargetId` to the Test target ID. After the Dev rollout succeeds, Cloud Deploy uses the configured automation service account to create a Test rollout for the same release.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** The `gke-deploy` builder can deploy to GKE directly. This workflow bypasses the Cloud Deploy promotion and uses build success as its trigger.

  * **Option B — Technically Possible but Not Best.** `clouddeploy-operations` provides the right rollout event. A Cloud Build subscriber adds a separate workflow for a transition that Cloud Deploy can already automate.

  * **Option C — Incorrect.** The function can call the Cloud Deploy API, but `cloud-builds` reports build status. A successful build does not establish that the release rolled out successfully to Dev.

**Exam Trap**

The revised item includes Cloud Deploy’s native promotion rule as the current best answer. A Pub/Sub-driven workflow is useful when an external check must run between stages. This scenario requires only a successful Dev rollout.

**Foundation Concept**

A **release** is the version being promoted. A **rollout** is the deployment of that release to a specific target. Promotion creates a rollout for the same release in the destination target.

**Real-World Connection**

Automate Dev-to-Test promotion and keep Prod behind its own approval policy. Selecting Dev as the source scopes the automation to the intended transition.

**Memory Hook**

Dev rollout succeeds. Cloud Deploy promotes the same release to Test.

**30-Second Exam Takeaway**

Use `promoteReleaseRule` when success in one Cloud Deploy target should automatically promote the release to another. Use `clouddeploy-operations` when an external workflow needs to react to rollout events.

**Official References**

  * [**Google Cloud — Using Cloud Deploy automation rules.**](https://docs.cloud.google.com/deploy/docs/automation-rules)

  * [Google Cloud — Integrating Cloud Deploy with other systems. ](https://docs.cloud.google.com/deploy/docs/integrating)

  * [Google Cloud — Subscribe to Cloud Build notifications. ](https://docs.cloud.google.com/build/docs/subscribe-build-notifications)

  * [**Google Cloud — Deploying to GKE with Cloud Build.**](https://docs.cloud.google.com/build/docs/deploying-builds/deploy-gke)

---

## Question 28

*Domain 3: Configuring Cloud-Native Applications for Deployment*

A containerized application runs on Google Kubernetes Engine (GKE). You need to make a new credential available to the application at runtime. Which approach provides the most secure access among the options?

- [ ] A. Store the credential in a Kubernetes Secret and expose it to the container as an environment variable.
- [ ] B. Store the credential in Cloud Key Management Service (Cloud KMS). Grant an IAM service account access and mount its exported JSON key in the container so the application can retrieve the credential.
- [x] C. Store the credential in Secret Manager and grant an IAM service account access to it. Run the Pod as a Kubernetes ServiceAccount and use Workload Identity Federation for GKE to let it impersonate the IAM service account.
- [ ] D. Enable application-layer secrets encryption on the GKE cluster using a Cloud KMS key.

### Explanation

**Correct Answer**

**C. Store the credential in Secret Manager and grant an IAM service account access to it. Run the Pod as a Kubernetes ServiceAccount and use Workload Identity Federation for GKE to let it impersonate the IAM service account.**

**Exam Reasoning Explanation**

The application needs both a place to store the credential and an identity it can use to retrieve it. Secret Manager stores the credential. Workload Identity Federation for GKE gives the Pod short-lived credentials for calling the API.

**Key Exam Clues**

  * **“Available to the application at runtime”** calls for a way for the running workload to retrieve the credential.

  * **“Runs on Google Kubernetes Engine”** identifies the workload identity mechanism available to the Pod.

  * **“Most secure access”** favors limiting permission to the specific secret and avoiding a service account key file.

**Why This Is Correct**

Grant the IAM service account `roles/secretmanager.secretAccessor` on the specific secret. Authorize the Kubernetes ServiceAccount to impersonate that IAM account and configure the Pod to run as the Kubernetes ServiceAccount. The application can then use Application Default Credentials to call the Secret Manager API.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Kubernetes can inject a Secret as an environment variable. Debug endpoints or dependencies that log the process environment can expose the value.

  * **Option B — Incorrect.** Cloud KMS manages cryptographic keys and performs operations such as encryption and decryption. Secret Manager stores application credentials for retrieval. Mounting a service account JSON key also places a long-lived credential in the Pod.

  * **Option D — Different Use Case.** Application-layer encryption adds protection for Kubernetes Secret objects stored in the cluster’s state database. Enabling it alone gives the application no credential to retrieve.

**Exam Trap**

Encryption at rest and runtime access solve different problems. Ask where the secret is stored, which identity can retrieve it, and how that identity authenticates.

**Foundation Concept**

Secret Manager holds the payload. IAM grants access to it. Workload Identity Federation supplies the credentials the Pod uses to make the request.

**Real-World Connection**

A GKE application can retrieve its database password from Secret Manager at startup. Grant its service account access to that password alone so other application secrets stay outside its permission scope.

**Memory Hook**

Store the secret in Secret Manager. Authenticate the Pod with Workload Identity Federation.

**30-Second Exam Takeaway**

For a GKE workload that needs an application secret, use Secret Manager with a narrowly scoped IAM grant and Workload Identity Federation for GKE. The Pod can retrieve the secret without carrying a service account key file.

**Official References**

  * [Google Cloud — Secret Manager best practices. ](https://docs.cloud.google.com/secret-manager/docs/best-practices)

  * [**Google Cloud — Authenticate to Google Cloud APIs from GKE workloads.**](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/workload-identity)

  * [Google Cloud — Secret Manager overview and comparison with Cloud KMS. ](https://docs.cloud.google.com/secret-manager/docs/overview)

  * [Google Cloud — Encrypt GKE secrets at the application layer. ](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/encrypting-secrets)

---

## Question 29

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You develop an application at a financial institution and use Cloud Shell to administer Google Cloud resources. The application reads and writes sensitive user files on an ephemeral disk. A new regulation prohibits storing those files on ephemeral media. The replacement must retain the files during extended Cloud Shell inactivity and preserve the application’s existing filesystem access with minimal code changes. Where should you store the data?

- [x] A. Store the files on a Persistent Disk volume attached to a Compute Engine VM.
- [ ] B. Store the user data in BigQuery tables.
- [ ] C. Store the files in the Cloud Shell home directory and start a session at least once every 120 days.
- [ ] D. Store the files as objects in a Cloud Storage bucket.

### Explanation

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

---

## Question 30

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your team is creating a build pipeline for an application that will run on Google Kubernetes Engine (GKE). The cluster must reject application images that were built outside the approved pipeline. Which combination of Google Cloud services should you use?

- [x] A. Cloud Build, Artifact Registry, and Binary Authorization
- [ ] B. Cloud Build, Cloud Storage, and Binary Authorization
- [ ] C. Cloud Deploy, Cloud Storage, and Google Cloud Armor
- [ ] D. Cloud Deploy, Artifact Registry, and Google Cloud Armor

### Explanation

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

---

## Question 31

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Customers provide encryption keys through your application, and Cloud Storage uses those keys to encrypt the uploaded objects. When the application tries to download an object’s contents through the Cloud Storage JSON API, it receives an HTTP 4xx response. Which request detail could cause this error?

- [ ] A. The request specifies `AES256`, the algorithm used to encrypt the object.
- [ ] B. The request includes the original customer-supplied key in Base64 format.
- [x] C. The request omits the Base64-encoded SHA-256 hash of the customer-supplied key.
- [ ] D. The request includes the correct SHA-256 hash of the customer-supplied key in Base64 format.

### Explanation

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

---

## Question 32

*Domain 4: Integrating Applications with Google Cloud Services*

You support a business-critical application running on Cloud Run. HTTP 500 responses are affecting production users. You need an automatic notification whenever more than 15% of the service’s requests return HTTP 500 within a specified time window. What should you do?

- [ ] A. Open the service’s Metrics tab in the Google Cloud console and refresh the error chart daily to check for breaches.
- [ ] B. Write a Cloud Run function that queries the Cloud Monitoring API and sends an alert when the threshold is exceeded. Invoke it daily with Cloud Scheduler.
- [ ] C. Write a Cloud Run function that queries the Cloud Monitoring API and sends an alert when the threshold is exceeded. Invoke it daily with Managed Service for Apache Airflow.
- [x] D. Create a Cloud Monitoring alerting policy that evaluates the percentage of requests returning HTTP 500 over the specified window and sends a notification when it exceeds 15%.

### Explanation

**Correct Answer**

**D. Create a Cloud Monitoring alerting policy that evaluates the percentage of requests returning HTTP 500 over the specified window and sends a notification when it exceeds 15%.**

**Exam Reasoning Explanation**

The threshold is a percentage of requests. Count HTTP 500 responses and total requests for the same service over the same window, then divide the first count by the second. Cloud Monitoring can evaluate that ratio automatically and notify the on-call team.

**Key Exam Clues**

  * **“HTTP 500”** identifies the exact response code to count.

  * **“More than 15% of the service’s requests”** defines a ratio with all requests as its denominator.

  * **“Within a specified time window”** requires both counts to use the same interval.

**Why This Is Correct**

Use `run.googleapis.com/request_count` for both counts. Filter the numerator to `response_code="500"` and include all response codes in the denominator. Aggregate requests across the service’s revisions over the same window, compare the ratio to `0.15`, and attach a notification channel.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** The Metrics tab helps you investigate error trends. A daily manual check provides no automatic notification.

  * **Option B — Technically Possible but Not Best.** Cloud Scheduler can invoke the function, but daily execution can delay notification. The team would also maintain code that Cloud Monitoring can replace with a policy.

  * **Option C — Technically Possible but Not Best.** Managed Service for Apache Airflow can schedule the check, but it adds workflow infrastructure and still evaluates the condition only when the daily job runs.

**Exam Trap**

A raw error count can rise simply because traffic increased. Use the error ratio, and filter for `500` specifically so other `5xx` responses stay outside the numerator.

**Foundation Concept**

The measurement window defines which requests contribute to the ratio. A retest window controls how long the condition must remain above the threshold before Cloud Monitoring opens an incident.

**Real-World Connection**

If 180 out of 1,000 requests return HTTP 500 during the measurement window, the error ratio is 18%. The policy can notify the on-call team when the configured condition is met.

**Memory Hook**

Same service, same window, HTTP 500 responses divided by all requests.

**30-Second Exam Takeaway**

For a percentage-based Cloud Run alert, use a Cloud Monitoring metric ratio. Filter the numerator to the relevant response code and evaluate it against all requests over the same window.

**Official References**

  * [Google Cloud — Cloud Run request metrics and response-code labels. ](https://docs.cloud.google.com/stackdriver/docs/solutions/slo-monitoring/sli-metrics/req-resp-metrics)

  * [Google Cloud — About ratios of metrics. ](https://docs.cloud.google.com/monitoring/charts/metric-ratios)

  * [**Google Cloud — Monitor Cloud Run health and performance.**](https://docs.cloud.google.com/run/docs/monitoring)

  * [**Google Cloud — Behavior of metric-based alerting policies.**](https://docs.cloud.google.com/monitoring/alerts/concepts-indepth)

---

## Question 33

*Domain 3: Configuring Cloud-Native Applications for Deployment*

During a Kubernetes Deployment rollout on Google Kubernetes Engine (GKE), a container was terminated before the application closed its database connection. You want the application to close the connection as part of a graceful shutdown during future rollouts. What should you do?

- [ ] A. Increase the Pod’s `terminationGracePeriodSeconds` setting.
- [x] B. Update the application to handle `SIGTERM` by closing its database connection before exiting.
- [ ] C. Configure a PodDisruptionBudget to prevent the Pod from being terminated during the rollout.
- [ ] D. Configure a `preStop` lifecycle hook to stop the application.

### Explanation

**Correct Answer**

**B. Update the application to handle**`**SIGTERM**`**by closing its database connection before exiting.**

**Exam Reasoning Explanation**

Kubernetes gives the container a chance to shut down before forcing it to stop. The application owns the database connection, so its shutdown handler should close the connection during that grace period.

**Key Exam Clues**

  * **“During a Kubernetes Deployment rollout”** identifies a normal Pod termination event.

  * **“Before the application closed its database connection”** identifies the cleanup the application must perform.

**Why This Is Correct**

During normal termination, the container runtime typically sends `SIGTERM` to the container’s main process. The application should handle that signal, finish in-flight database work, close its connection or connection pool, and exit within the grace period. If the process is still running when the grace period expires, Kubernetes can force it to stop with `SIGKILL`.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** A longer grace period helps when an existing cleanup routine needs more time. Increasing it alone leaves the application without logic to close the connection.

  * **Option C — Incorrect.** A PodDisruptionBudget limits voluntary evictions. It does not control Pod replacement during a Deployment rollout.

  * **Option D — Technically Possible but Not Best.** A `preStop` hook can invoke an existing graceful shutdown mechanism. A hook that merely stops the process does not close the connection gracefully.

**Exam Trap**

The grace period controls **how long** the workload has to shut down. The signal handler controls **what cleanup** happens during that time.

**Foundation Concept**

If configured, `preStop` runs before the termination signal and consumes part of the same grace period. The application’s cleanup must finish within the time available.

**Real-World Connection**

In a test rollout, verify that an old Pod finishes its in-flight database work, closes its connection pool, and exits before the grace period expires.

**Memory Hook**

`SIGTERM` starts cleanup. The grace period gives it time to finish.

**30-Second Exam Takeaway**

When a GKE application must release resources during a rollout, handle `SIGTERM` in the application and complete cleanup before the Pod’s termination grace period expires.

**Official References**

  * [Kubernetes — Termination of Pods. ](https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/)

  * [**Kubernetes — Container lifecycle hooks.**](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/)

  * [**Kubernetes — Disruptions and PodDisruptionBudgets.**](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/)

  * [Google Cloud — GKE application best practices for graceful shutdown. ](https://docs.cloud.google.com/architecture/best-practices-for-running-cost-effective-kubernetes-applications-on-gke)

---

## Question 34

*Domain 2: Building and Testing Applications*

You are developing a Cloud Run web application and pushing changes to an existing Cloud Source Repositories repository. You already have a Cloud Build YAML configuration that builds the container image and runs `gcloud run deploy`. You want to deploy new code efficiently. What should you configure next?

- [x] A. Create a Cloud Build trigger that runs the YAML configuration when changes are pushed to the development branch.
- [ ] B. Create a Cloud Build webhook trigger that runs the YAML configuration when its endpoint receives an HTTP POST request.
- [ ] C. Configure the repository to publish push notifications to a Pub/Sub topic, then create a Pub/Sub trigger that runs the YAML configuration.
- [ ] D. Schedule a cron job to run `gcloud builds submit` once every 24 hours.

### Explanation

**Correct Answer**

**A. Create a Cloud Build trigger that runs the YAML configuration when changes are pushed to the development branch.**

**Exam Reasoning Explanation**

The build and deployment steps are already defined. The remaining task is to connect them to the source change that should start a release. A native repository trigger handles that event directly and filters it by branch.

**Key Exam Clues**

  * **“Pushing changes to an existing Cloud Source Repositories repository”** identifies the event and its source.

  * **“Already have a Cloud Build YAML configuration”** means you can reuse the build and deployment steps.

  * **“Deploy new code efficiently”** favors starting the workflow as soon as a relevant push occurs.

**Why This Is Correct**

Select **Push to a branch** as the trigger event, specify the development branch, and point the trigger to the YAML file. On a matching push, Cloud Build checks out the commit that triggered the build and runs the configured steps.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Technically Possible but Not Best.** The webhook needs a system to send an HTTP POST when the repository changes. Cloud Build can receive the branch-push event directly.

  * **Option C — Technically Possible but Not Best.** Cloud Source Repositories can publish push notifications to Pub/Sub, and Cloud Build can respond to them. This adds a topic and notification configuration to a workflow the native trigger already supports.

  * **Option D — Technically Possible but Not Best.** A daily schedule can delay deployment until the next run and can start a build even when the code hasn’t changed.

**Exam Trap**

The YAML defines what the build does. The trigger defines when it runs. An existing build file needs an event configuration to run automatically.

**Foundation Concept**

A branch trigger ties the build to a specific source revision. That lets the pipeline associate the container image and deployment with the triggering commit.

**Real-World Connection**

Tag the image with Cloud Build’s $COMMIT_SHA, push it to Artifact Registry, and deploy that image to Cloud Run. The tag makes it easier to trace a deployed revision back to its source.

**Memory Hook**

The push starts the pipeline. The YAML runs it.

**30-Second Exam Takeaway**

When Cloud Build already has a deployment configuration and supports the source repository directly, create a branch-push trigger that points to the existing file.

**Official References**

  * [Google Cloud — Automating builds from Cloud Source Repositories. ](https://docs.cloud.google.com/source-repositories/docs/integrating-with-cloud-build)

  * [Google Cloud — Deploying to Cloud Run using Cloud Build. ](https://docs.cloud.google.com/build/docs/deploying-builds/deploy-cloud-run)

  * [**Google Cloud — Cloud Build trigger types.**](https://docs.cloud.google.com/build/docs/triggers)

  * [Google Cloud — Pub/Sub notifications for Cloud Source Repositories. ](https://docs.cloud.google.com/source-repositories/docs/pubsub-notifications)

---

## Question 35

*Domain 4: Integrating Applications with Google Cloud Services*

You lead development of a retail application that uses Cloud Run and Firestore in Datastore mode. The web UI must show available products when users open it and let them browse the entire catalog. The initial implementation fetches every available product for each catalog request.

Several months after launch, Cloud Run instances exceed their memory limits and return HTTP 500 errors during busy periods. Datastore entity reads spike at the same time. Which change reduces memory pressure and unnecessary reads while preserving access to the full catalog?

- [x] A. Paginate the product query using Datastore cursors.
- [ ] B. Paginate the product query using integer offsets.
- [ ] C. Add a result limit to the product query.
- [ ] D. Increase the Cloud Run service’s memory limit.

### Explanation

**Correct Answer**

**A. Paginate the product query using Datastore cursors.**

**Exam Reasoning Explanation**

Fetching the entire catalog on each request increases memory use and reads products the user may never view. Cursor-based pagination fetches one bounded page at a time and lets the next query resume where the previous one ended.

**Key Exam Clues**

  * **“Fetches every available product”** identifies why each request can use substantial memory and trigger many reads.

  * **“Browse the entire catalog”** requires a way to continue beyond the first page.

  * **“Reduces memory pressure and unnecessary reads”** calls for changing how the application retrieves data.

**Why This Is Correct**

Apply a page-size limit and return a continuation cursor with the results. When the user requests the next page, reuse the same query with that cursor as its starting point. Datastore resumes at the cursor position without rereading the entities from earlier pages. Requests load only the pages users ask to see.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Technically Possible but Not Best.** Offsets can limit what the application receives, but Datastore still reads and bills for skipped entities. Later pages therefore incur extra reads.

  * **Option C — Technically Possible but Not Best.** A limit bounds the first response. By itself, it gives the application no position from which to fetch the next page.

  * **Option D — Technically Possible but Not Best.** More memory can reduce terminations, but the application still retrieves the entire catalog and incurs the same Datastore reads per query.

**Exam Trap**

A limit controls **how many** results you receive. A cursor controls **where** the next query starts. Use both to browse a large result set efficiently.

**Foundation Concept**

A Datastore cursor marks a position in the query’s index results. An offset asks Datastore to skip a number of results, which still requires retrieving those entities internally.

**Real-World Connection**

Load the first 24 products when the catalog opens and fetch the next 24 only when the shopper selects **Next**. A shopper who views one page triggers reads for just that page’s products.

**Memory Hook**

The limit sets the page size. The cursor remembers where to resume.

**30-Second Exam Takeaway**

Use cursor-based pagination when users need to browse all Datastore results without loading them at once. Pair the cursor with a page-size limit to bound each response and avoid the skipped reads that offsets incur.

**Official References**

  * [Google Cloud — Datastore queries, limits, and cursors. ](https://docs.cloud.google.com/datastore/docs/concepts/queries)

  * [Google Cloud — Datastore best practices. ](https://docs.cloud.google.com/datastore/docs/cloud-datastore-best-practices)

  * [Google Cloud — Troubleshoot Cloud Run memory limit errors. ](https://docs.cloud.google.com/run/docs/troubleshooting)

---

## Question 36

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Several teams develop microservices in a single namespace on a large Google Kubernetes Engine (GKE) cluster. Your organization is onboarding more teams and needs to separate their development environments, restrict access to each team’s resources, and prevent any team from consuming a disproportionate share of cluster capacity. Which approach follows Google Cloud’s recommendations while minimizing cost?

- [ ] A. Create a namespace for each deployment environment in the existing cluster and apply quotas to each environment’s namespace.
- [x] B. Create a namespace for each team in the existing cluster and apply resource quotas to each team’s namespace.
- [ ] C. Provision a dedicated GKE cluster for each team.
- [ ] D. Keep the shared namespace, add separate Kubernetes RBAC bindings for each team, and apply resource quotas to the shared namespace.

### Explanation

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

---

## Question 37

*Domain 4: Integrating Applications with Google Cloud Services*

A Java application runs on Cloud Run and needs to connect to a Cloud SQL database. A regulatory requirement specifies that the application must use the instance’s private IP address. Which configuration gives the Cloud Run service the required network path?

- [ ] A. Configure the application to connect through a Cloud SQL Auth Proxy instance.
- [ ] B. Add the Cloud SQL instance to the Cloud Run service’s Cloud SQL connections settings.
- [x] C. Configure the Cloud Run service to use a Serverless VPC Access connector on a VPC network that can reach the Cloud SQL instance.
- [ ] D. Configure the application to use the Cloud SQL Java Connector.

### Explanation

**Correct Answer**

**C. Configure the Cloud Run service to use a Serverless VPC Access connector on a VPC network that can reach the Cloud SQL instance.**

**Exam Reasoning Explanation**

The requirement is about **network reachability**. Cloud Run needs a route into a VPC that can reach the Cloud SQL private address. Of the listed choices, the Serverless VPC Access connector provides that route.

**Key Exam Clues**

  * **“Private IP address”** identifies the destination the service must reach through the VPC.

  * **“Gives the Cloud Run service the required network path”** points to egress configuration.

  * **“Java application”** makes the Java Connector relevant for authentication and encryption once the network path exists.

**Why This Is Correct**

Attach the Serverless VPC Access connector to the Cloud Run service and configure egress so database traffic passes through it. The application can then open a TCP connection to the Cloud SQL instance’s private IP and database port.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** The Cloud SQL Auth Proxy handles connection authorization and encryption. To use the instance’s private IP, the proxy must already run somewhere with network access to that address.

  * **Option B — Different Use Case.** Adding a Cloud SQL connection configures the built-in connection integration. Private IP access still requires VPC egress from Cloud Run.

  * **Option D — Different Use Case.** The Cloud SQL Java Connector can use IAM-based authorization and encryption. Setting `ipTypes=PRIVATE` selects the instance’s private address, which must already be reachable.

**Exam Trap**

Google currently recommends **Direct VPC egress** for Cloud Run where available. A **Serverless VPC Access connector** remains supported and is the VPC egress option listed here.

**Foundation Concept**

VPC egress determines whether the service can reach the database. The Java Connector or Auth Proxy can secure the database connection over that network path.

**Real-World Connection**

A team can configure Cloud Run VPC egress first, then set the Java Connector to `ipTypes=PRIVATE` so the application explicitly selects the private address.

**Memory Hook**

VPC egress provides the route. The database connector secures the connection.

**30-Second Exam Takeaway**

When Cloud Run must reach Cloud SQL through a private IP, configure VPC egress first. Use Direct VPC egress where available or a Serverless VPC Access connector where appropriate, then configure database authentication.

**Official References**

  * [Google Cloud — Connect to Cloud SQL from Cloud Run. ](https://docs.cloud.google.com/sql/docs/mysql/connect-run)

  * [Google Cloud — Send serverless traffic to a VPC network. ](https://docs.cloud.google.com/vpc/docs/serverless-vpc-access)

  * [Google Cloud — Connect using Cloud SQL Language Connectors. ](https://docs.cloud.google.com/sql/docs/mysql/connect-connectors)

  * [Google Cloud — About the Cloud SQL Auth Proxy. ](https://docs.cloud.google.com/sql/docs/mysql/sql-proxy)

---

## Question 38

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You need to deploy a Cloud Run function in Project A. The function must save each result as a new object in a Cloud Storage bucket owned by Project B. Which runtime identity and IAM configuration follows the principle of least privilege?

- [ ] A. Identify Project B’s default App Engine service account, attach it to the function in Project A, and grant it `roles/storage.objectCreator` on the bucket in Project B.
- [ ] B. Create a user-managed service account in Project B, attach it to the function in Project A, and grant it `roles/storage.objectCreator` on the bucket in Project B.
- [x] C. Create a user-managed service account in Project A, attach it to the function in Project A, and grant it `roles/storage.objectCreator` on the bucket in Project B.
- [ ] D. Identify Project A’s default App Engine service account, attach it to the function in Project A, and grant it `roles/storage.objectCreator` on the bucket in Project B.

### Explanation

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

---

## Question 39

*Domain 4: Integrating Applications with Google Cloud Services*

A new regulation requires your organization to send a copy of selected application logs to a separate Google Cloud project whose log readers are restricted to the security team. The application project must continue storing those logs through its existing routing. What should you do?

- [ ] A. Run a job that copies entries from the application project’s `_Required` log bucket to a log bucket in the security project.
- [ ] B. Run a job that copies System Event audit logs from the application project’s `_Required` log bucket to a log bucket in the security project.
- [ ] C. Change the application project’s `_Default` sink to route entries to a log bucket in the security project.
- [x] D. Create a user-defined log bucket in the security project. Create a filtered Cloud Logging sink in the application project that routes the selected entries to that bucket.

### Explanation

**Correct Answer**

**D. Create a user-defined log bucket in the security project. Create a filtered Cloud Logging sink in the application project that routes the selected entries to that bucket.**

**Exam Reasoning Explanation**

The requirement is to **duplicate selected entries**. Cloud Logging sinks evaluate incoming entries independently, so a new sink can route matching logs to the security project while the existing sink continues routing them in the application project.

**Key Exam Clues**

  * **“Send a copy”** calls for an additional route.

  * **“Selected application logs”** calls for a sink inclusion filter.

  * **“Separate Google Cloud project”** identifies where the destination log bucket belongs.

**Why This Is Correct**

Create the destination bucket in the security project. In the application project, configure a sink with an inclusion filter for the required logs and the destination bucket’s fully qualified name. Grant the sink’s writer identity the required write permissions in the security project and scope read access to the security team.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** The `_Required` bucket stores designated audit and compliance logs. A job that reads from it would miss the application logs described in the scenario.

  * **Option B — Incorrect.** System Event audit logs describe actions taken by Google Cloud systems, such as autoscaling events. Copying those entries targets the wrong log category.

  * **Option C — Violates Requirement.** Changing the `_Default` sink’s destination redirects entries that would otherwise reach the application project’s `_Default` bucket. The requirement calls for an additional copy.

**Exam Trap**

Each sink has one destination. Multiple sinks can match the same log entry and send it to different destinations.

**Foundation Concept**

A sink’s filter selects the entries, its destination determines where they are stored, and IAM controls who can read them there.

**Real-World Connection**

Filter the new sink by the application’s log ID and relevant resource labels. Generate a matching entry and verify that it appears in both projects.

**Memory Hook**

Add a filtered sink to create a second copy.

**30-Second Exam Takeaway**

For cross-project log duplication, create a filtered sink in the source project and point it at a user-defined log bucket in the destination project. Keep the existing route in place.

**Official References**

  * [Google Cloud — Route logs to supported destinations. ](https://docs.cloud.google.com/logging/docs/export/configure_export_v2)

  * [Google Cloud — How Cloud Logging routes log entries. ](https://docs.cloud.google.com/logging/docs/routing/overview)

  * [Google Cloud — Log bucket types and storage behavior. ](https://docs.cloud.google.com/logging/docs/store-log-entries)

  * [**Google Cloud — Cloud Audit Logs overview.**](https://docs.cloud.google.com/logging/docs/audit/)

---

## Question 40

*Domain 2: Building and Testing Applications*

You are deploying a new Go application to Cloud Run. Its source code is already in a Cloud Source Repositories repository. You want a fully managed pipeline that builds and deploys the application whenever a commit is pushed to the release branch. Which approach requires the least operational effort?

- [x] A. Create a Cloud Build repository trigger that builds the container image and deploys it to Cloud Run on each matching push.
- [ ] B. Connect the repository through Cloud Run’s built-in continuous deployment setup and select buildpacks.
- [ ] C. Configure Jenkins to build the container image and deploy it to Cloud Run whenever a commit is pushed to the repository.
- [ ] D. Schedule a cron job on developer workstations to periodically run `gcloud run deploy --source` from the working directory.

### Explanation

**Correct Answer**

**A. Create a Cloud Build repository trigger that builds the container image and deploys it to Cloud Run on each matching push.**

**Exam Reasoning Explanation**

The deployment must start when code is pushed to the existing repository. Cloud Build supports branch-push triggers for Cloud Source Repositories and can run both the build and deployment steps as a managed service.

**Key Exam Clues**

  * **“Already in a Cloud Source Repositories repository”** identifies the repository the trigger must support.

  * **“Whenever a commit is pushed”** calls for a repository event trigger.

  * **“Fully managed pipeline”** favors a service that runs the build and deployment without a separate CI server.

**Why This Is Correct**

Create a **Push to a branch** trigger in Cloud Build and select the release branch. Configure the build to create the Go container image, publish it to Artifact Registry, and deploy that image as a new Cloud Run revision.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Incorrect.** Cloud Run’s built-in repository connection flow supports GitHub through Cloud Build, and GitHub, GitLab, and Bitbucket through Developer Connect. For the existing Cloud Source Repositories repository, create the trigger in Cloud Build.

  * **Option C — Technically Possible but Not Best.** Jenkins can automate the workflow, but it adds a separate CI system to configure and maintain.

  * **Option D — Violates Requirement.** The cron job runs on a timer and depends on a workstation’s availability and local checkout. The required trigger is a push to the remote repository.

**Exam Trap**

Buildpacks determine **how the image is built**. The repository trigger determines **when the pipeline runs**. You can use buildpacks inside a Cloud Build pipeline triggered by a push.

**Foundation Concept**

A branch-push trigger ties a build to the commit that started it. The pipeline can then deploy the image built from that commit.

**Real-World Connection**

Tag the image with Cloud Build’s $COMMIT_SHA so the team can trace a deployed Cloud Run revision back to its source commit.

**Memory Hook**

A push starts the trigger. Cloud Build builds and deploys the commit.

**30-Second Exam Takeaway**

For an existing Cloud Source Repositories repository, use a Cloud Build branch-push trigger for continuous deployment to Cloud Run. Configure the pipeline to build, publish, and deploy the resulting image.

**Official References**

  * [Google Cloud — Automating builds from Cloud Source Repositories. ](https://docs.cloud.google.com/source-repositories/docs/integrating-with-cloud-build)

  * [Google Cloud — Deploying to Cloud Run using Cloud Build. ](https://docs.cloud.google.com/build/docs/deploying-builds/deploy-cloud-run)

  * [Google Cloud — Continuously deploy to Cloud Run from a repository. ](https://docs.cloud.google.com/run/docs/continuous-deployment)

---

## Question 41

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

An application running on Google Kubernetes Engine (GKE) calls a legacy REST service deployed in two GKE clusters in different regions. The service must remain reachable if one region’s backends become unhealthy. Health checks must use a port separate from the REST serving port. Which two actions should you take? **(Choose two.)**

- [x] A. Connect the application to the REST service through an Envoy sidecar configured by Cloud Service Mesh.
- [ ] B. Allow traffic from the client application Pods to reach the backend health-check port.
- [x] C. Allow traffic from Google Cloud’s centralized health-check probers to reach the backend health-check port.
- [ ] D. Connect the application to the REST service using Cloud Service Mesh’s proxyless gRPC mode.
- [ ] E. Allow traffic from the client-side Envoy proxies to reach the backend health-check port.

### Explanation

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

---

## Question 42

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are deploying an internet-facing microservices application to Google Kubernetes Engine (GKE). You need to release new container images without downtime and use A/B testing to validate each release with a subset of production users before exposing it more broadly. Which approach should you use?

- [x] A. Enable Cloud Service Mesh on the GKE cluster. Run the stable and new versions in separate Deployments with distinct version labels. Configure an Istio routing rule to send a small percentage of production traffic to the new version.
- [ ] B. Perform a rolling update that gradually replaces existing Pods with Pods running the new image. Evaluate the new version during the rollout and roll back if issues appear.
- [ ] C. Have the CI/CD pipeline update the image in the existing Deployment manifest. Apply the manifest to replace the Pods, compare the release with the previous version, and roll back if issues appear.
- [ ] D. Create a second namespace with its own Deployment and replica count. Deploy the new images there, then switch the production Ingress to the new release.

### Explanation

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

---

## Question 43

*Domain 2: Building and Testing Applications*

Your application runs on a production Google Kubernetes Engine (GKE) cluster, and Cloud Deploy handles production releases. Developers need to test frequent source changes on their laptops before pushing commits. The tools must automatically test local changes, build and run the container, and reproduce the Kubernetes deployment workflow with minimal resource overhead. Which tools should you use?

- [ ] A. Use Docker Compose with the Docker daemon (`dockerd`).
- [ ] B. Use Terraform with `kubeadm`.
- [ ] C. Use `kaniko` with Tekton.
- [x] D. Use Minikube with Skaffold.

### Explanation

**Correct Answer**

**D. Use Minikube with Skaffold.**

**Exam Reasoning Explanation**

Minikube provides a local Kubernetes cluster that can run the application’s Kubernetes manifests. Skaffold automates the build, test, and deploy loop as developers edit files.

**Key Exam Clues**

  * **“Before pushing commits”** means the workflow needs to run against local source changes.

  * **“Automatically test local changes”** points to Skaffold’s file-watching development mode.

  * **“Reproduce the Kubernetes deployment workflow”** calls for a local Kubernetes target and compatible deployment manifests.

**Why This Is Correct**

Run `skaffold dev` against the Minikube cluster. Skaffold watches source files and can rebuild the image, run configured tests, and redeploy the application when files change. It can load images directly into Minikube, avoiding a remote registry round trip. Cloud Deploy also uses Skaffold to render and apply Kubernetes manifests, so the two workflows can share compatible configuration.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** Docker Compose can run containers locally and watch for changes. It uses Compose configuration, so it does not exercise the Kubernetes manifests used for the GKE deployment.

  * **Option B — Different Use Case.** Terraform provisions infrastructure, and `kubeadm` bootstraps a Kubernetes cluster. The pair leaves the file-watching build, test, and deploy loop to other tools.

  * **Option C — Technically Possible but Not Best.** `kaniko` builds container images, and Tekton runs CI/CD tasks on Kubernetes. This combination requires an existing cluster and additional setup to trigger the pipeline from local file changes.

**Exam Trap**

A container running successfully on a laptop only answers part of the question. The local workflow also needs to exercise how Kubernetes deploys that container.

**Foundation Concept**

Minikube supplies the Kubernetes target. Skaffold coordinates the development loop. Cloud Deploy manages releases to the production target.

**Real-World Connection**

Reuse the application’s base Kubernetes manifests and use a Skaffold profile to supply local settings. Developers can test changes on one local node while exercising the same workload definitions used in production.

**Memory Hook**

Minikube runs Kubernetes. Skaffold watches, builds, tests, and deploys.

**30-Second Exam Takeaway**

For automatic pre-commit testing that follows a GKE-style deployment workflow, run `skaffold dev` against Minikube. Share compatible manifests between local development and Cloud Deploy.

**Official References**

  * [Google Cloud — Get started with Skaffold in Cloud Deploy. ](https://docs.cloud.google.com/deploy/docs/using-skaffold/getting-started-skaffold)

  * [Skaffold — Continuous development with skaffold dev. ](https://skaffold.dev/docs/workflows/dev/)

  * [Skaffold — Working with local Kubernetes clusters. ](https://skaffold.dev/docs/environment/local-cluster/)

  * [Docker — Docker Compose overview. ](https://docs.docker.com/compose/)

---

## Question 44

*Domain 2: Building and Testing Applications*

Your team releases a Python service to Cloud Run from an existing Cloud Source Repositories repository. Cloud Build runs the following pipeline for each release:
    
          1. steps:
      2.   - name: python
      3.     entrypoint: pip
      4.     args: ['install', '-r', 'requirements.txt', '--user']
      5.  
      6.   - name: gcr.io/cloud-builders/docker
      7.     args:
      8.       - build
      9.       - '-t'
      10.       - 'us-central1-docker.pkg.dev/${PROJECT_ID}/${_REPO_NAME}/myimage:${SHORT_SHA}'
      11.       - '.'
      12.  
      13.   - name: gcr.io/cloud-builders/docker
      14.     args:
      15.       - push
      16.       - 'us-central1-docker.pkg.dev/${PROJECT_ID}/${_REPO_NAME}/myimage:${SHORT_SHA}'
      17.  
      18.   - name: google/cloud-sdk
      19.     args:
      20.       - gcloud
      21.       - run
      22.       - deploy
      23.       - 'helloworld-${SHORT_SHA}'
      24.       - '--image=us-central1-docker.pkg.dev/${PROJECT_ID}/${_REPO_NAME}/myimage:${SHORT_SHA}'
      25.       - '--region'
      26.       - 'us-central1'
      27.       - '--platform'
      28.       - managed
      29.       - '--allow-unauthenticated'

You want to shorten the release cycle by avoiding unnecessary work in the pipeline. What should you do?

- [ ] A. Store the built container image in a Cloud Storage bucket in the same region as the Cloud Run service.
- [x] B. Add `--cache-from` to the `docker build` step and use a previously built image as the cache source.
- [ ] C. Set up a Docker registry in a VPC network and run the pipeline in a Cloud Build private pool connected to that network.
- [ ] D. Remove the step that pushes the newly built container image to Artifact Registry.

### Explanation

**Correct Answer**

**B. Add**`**--cache-from**`**to the**`**docker build**`**step and use a previously built image as the cache source.**

**Exam Reasoning Explanation**

The release pipeline builds a new image for each commit. When a commit changes only application code, Docker can reuse earlier layers whose inputs are unchanged. Reusing those layers can shorten the build stage and get the new image to Cloud Run sooner.

**Key Exam Clues**

  * “Cloud Build runs the following pipeline for each release” describes a recurring build that can use an earlier image as a cache source.

  * `${SHORT_SHA}` gives each release a commit-specific image tag.

  * The `--image` argument points Cloud Run to the image published by the preceding `push` step.

**Why This Is Correct**

Configure the build to pull a previous successful image from Artifact Registry, then pass that image to `docker build --cache-from`. Docker can reuse matching layers and rebuild the layers affected by the new commit. The first build can proceed without a cache, and subsequent builds still publish and deploy the new `${SHORT_SHA}` image.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** Cloud Storage can hold an image archive. The shown Cloud Run command pulls a container image from Artifact Registry, and storing an archive in the same region provides no Docker layer reuse.

  * **Option C — Technically Possible but Not Best.** A private pool can reach a registry in a VPC. Moving the pipeline there adds infrastructure, and the Docker build would still need a cache configuration to reuse layers.

  * **Option D — Violates Requirement.** In this pipeline, the push publishes the new commit-tagged image before Cloud Run tries to pull it. Removing the push leaves the deployment pointing to an image that the build has only created locally.

**Exam Trap**

Cloud Build’s top-level `images` field pushes images after all build steps finish. A Cloud Run deploy step in the same build needs the image published before that step runs, so the explicit push serves a purpose here.

**Foundation Concept**

Docker caches build layers. A change to an input can invalidate that layer and the layers that follow it. Copying `requirements.txt` and installing Python dependencies before copying application code lets ordinary code changes reuse the dependency layer.

**Real-World Connection**

Publish a stable cache tag alongside the commit-specific release tag. Use the stable tag to find the previous build’s layers and the commit-specific tag to deploy the intended release.

**Memory Hook**

Pull the previous image, reuse matching layers, push the new image, then deploy.

**30-Second Exam Takeaway**

Use `--cache-from` with a previous image to speed up repeated Docker builds. Publish the new image to Artifact Registry before the Cloud Run deploy step references it.

**Official References**

  * [Cloud Build guidance on speeding up Docker builds. ](https://docs.cloud.google.com/build/docs/optimize-builds/speeding-up-builds)

  * [Cloud Build workflow for building, pushing, and deploying to Cloud Run. ](https://docs.cloud.google.com/build/docs/deploying-builds/deploy-cloud-run)

  * [Cloud Build guidance on publishing container images during or after a build. ](https://docs.cloud.google.com/build/docs/building/build-containers)

---

## Question 45

*Domain 2: Building and Testing Applications*

You have created a Pub/Sub topic for an event-driven application. The application must process messages as they arrive, operate independently of the systems that publish them, and avoid paying for compute while waiting for new messages. Which architecture should you use?

- [x] A. Deploy the processing code as a Cloud Run function and configure a Pub/Sub trigger for the existing topic.
- [ ] B. Run the application on Compute Engine and configure a Pub/Sub push subscription to deliver messages to it.
- [ ] C. Run the application on Google Kubernetes Engine (GKE) and use the Pub/Sub API to create a pull subscription that the application reads from.
- [ ] D. Deploy the processing code as a Cloud Run function with a Pub/Sub trigger. Use the Pub/Sub API to create a separate pull subscription that the function reads from when invoked.

### Explanation

**Correct Answer**

**A. Deploy the processing code as a Cloud Run function and configure a Pub/Sub trigger for the existing topic.**

**Exam Reasoning Explanation**

The key decision is what starts the processor. A Pub/Sub trigger invokes the function when a message is published. The publisher only needs to know the topic, and Cloud Run can scale the function to zero when idle.

**Key Exam Clues**

  * “Process messages as they arrive” points to automatic invocation on message delivery.

  * “Operate independently of the systems that publish them” points to Pub/Sub decoupling.

  * “Avoid paying for compute while waiting” points to scale-to-zero execution with request-based billing.

**Why This Is Correct**

The trigger delivers the published message to the function, which can process the payload directly. With request-based billing and zero minimum instances, the function can scale to zero between bursts. Compute charges are tied to handling requests and the associated instance startup and shutdown.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Violates Requirement.** A push subscription can deliver messages promptly. The Compute Engine VM still needs to run between messages so its endpoint can receive them, incurring ongoing compute charges.

  * **Option C — Violates Requirement.** A pull subscription relies on a running subscriber to request messages. As configured, the GKE workload needs a running consumer even when the topic is quiet.

  * **Option D — Technically Possible but Not Best.** The trigger already delivers the message payload. A separate pull subscription creates a second delivery path and adds subscriber logic to the function.

**Exam Trap**

Evaluate message delivery and compute billing separately. Pub/Sub push supports prompt delivery, while the destination’s runtime determines whether idle compute is billed.

**Foundation Concept**

A pull subscription requires a subscriber to request messages. With push delivery, Pub/Sub initiates the request. A managed trigger uses that incoming event to invoke the processing code.

**Real-World Connection**

A retailer can publish order events to a topic and use a Cloud Run function to validate each order. The order service publishes the same event regardless of how many downstream processors subscribe.

**Memory Hook**

Publish to the topic. Let the trigger invoke the function.

**30-Second Exam Takeaway**

For near-real-time Pub/Sub processing without an always-running worker, use a Pub/Sub trigger on a Cloud Run function. Keep minimum instances at zero and use request-based billing to avoid idle compute charges.

**Official References**

  * [Cloud Run Pub/Sub triggers and automatic function invocation.](https://docs.cloud.google.com/run/docs/triggering/pubsub-triggers)

  * [Cloud Run request-based billing and minimum-instance charges. ](https://cloud.google.com/run/pricing)

  * [Pub/Sub push and pull subscription behavior. ](https://docs.cloud.google.com/pubsub/docs/subscriber)

  * [Compute Engine instance states and their effect on billing. ](https://docs.cloud.google.com/compute/docs/instances/suspend-stop-reset-instances-overview)

---

## Question 46

*Domain 4: Integrating Applications with Google Cloud Services*

An application on Google Kubernetes Engine (GKE) uses a logging library to write to standard output. You need the application logs to reach Cloud Logging and include metadata about each request. Which approach requires the least setup?

- [ ] A. Replace the current logging library with a Cloud Logging client library and configure the application to write log entries directly to Cloud Logging.
- [ ] B. Install Fluent Bit on every GKE node and configure it to forward all logs under `/var/log`.
- [ ] C. Configure the existing logger to write CSV records to standard output and include the request metadata in each record.
- [x] D. Configure the existing logger to write one JSON object per line to standard output and include the request metadata in each object.

### Explanation

**Correct Answer**

**D. Configure the existing logger to write one JSON object per line to standard output and include the request metadata in each object.**

**Exam Reasoning Explanation**

With GKE workload logging enabled, the managed logging agent already collects the container’s standard output and sends it to Cloud Logging. The application only needs to include request metadata and emit it in a format the agent recognizes as structured data.

**Key Exam Clues**

  * “Write to standard output” identifies the stream that GKE’s managed logging agent already collects.

  * “Metadata about each request” points to fields the application can attach to each log entry.

  * “Least setup” favors configuring the existing logger and using GKE’s built-in collection.

**Why This Is Correct**

GKE’s logging agent parses single-line JSON from standard output. Cloud Logging stores custom fields such as `requestId` in `jsonPayload` and maps recognized keys such as `httpRequest` to dedicated log entry fields. You can then filter by those fields in Logs Explorer.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** The client library can write structured entries directly, but switching libraries and configuring direct API writes adds setup when GKE already collects standard output.

  * **Option B — Technically Possible but Not Best.** GKE already provides a managed Fluent Bit-based agent. A second agent can duplicate logs, and forwarding files cannot add request metadata that the application never recorded.

  * **Option C — Incorrect.** The built-in agent can collect CSV lines as text, but it does not parse CSV columns into individually queryable fields.

**Exam Trap**

GKE adds infrastructure metadata such as the pod, container, and cluster. Your application supplies request-specific details such as a request ID or HTTP status.

**Foundation Concept**

Structured logs store metadata in named fields. This lets Logs Explorer filter on a specific request ID without searching through the full message text.

**Real-World Connection**

When investigating a failed checkout, an engineer can filter on `jsonPayload.requestId` to find every application log entry for that request.

**Memory Hook**

Write JSON to standard output. Let GKE ship it.

**30-Second Exam Takeaway**

For GKE workloads that already log to standard output, emit one JSON object per line and include request metadata as fields. GKE’s managed agent delivers the structured entries to Cloud Logging.

**Official References**

  * [GKE log collection, structured output, and custom logging agents.](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/about-logs)

  * [Cloud Logging structured payloads and recognized JSON fields. ](https://docs.cloud.google.com/logging/docs/structured-logging)

  * [Cloud Logging client libraries and the integrated GKE logging agent. ](https://docs.cloud.google.com/logging/docs/reference/libraries)

---

## Question 47

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your Cloud Build pipeline pulls code from a source repository, builds a container image, and pushes the image to Artifact Registry. You need to add vulnerability scanning and make the findings available to a deployment pipeline running in Google Cloud. You want to minimize changes that could disrupt other teams’ workflows. What should you do?

- [ ] A. Push a copy of each built image to Docker Hub and use Docker Hub’s scanning capabilities to check it for vulnerabilities.
- [ ] B. Connect Artifact Registry to your Aqua Security instance and configure Aqua to scan the built images.
- [ ] C. Enable Binary Authorization and configure it to require an attestation that the image contains no vulnerabilities.
- [x] D. Enable the Container Scanning API for the Artifact Registry project so Artifact Analysis scans newly pushed images. Have the deployment pipeline retrieve the findings for the image it will deploy.

### Explanation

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

---

## Question 48

*Domain 4: Integrating Applications with Google Cloud Services*

Your online gaming platform runs as a set of microservices on Google Kubernetes Engine (GKE). Players are reporting on social media that certain URLs take a long time to load. You need to identify slow HTTP requests and determine which operations along each request’s path contribute to the delay. What should you do?

- [ ] A. Configure workload metrics with `kubectl` and send metrics from all Pods to Cloud Monitoring. Build a custom dashboard to investigate performance bottlenecks.
- [x] B. Instrument the microservices with OpenTelemetry tracing and export their spans to Cloud Trace. Use Trace Explorer to find slow requests and inspect their spans.
- [ ] C. Write each request’s HTTP method and URL path to standard output. Use the Log Router to route the container logs to Cloud Logging, then filter by method and path to evaluate latency.
- [ ] D. Run `tcpdump` on the GKE nodes to capture traffic over an extended period. Analyze the captures in Wireshark to investigate the delays.

### Explanation

**Correct Answer**

**B. Instrument the microservices with OpenTelemetry tracing and export their spans to Cloud Trace. Use Trace Explorer to find slow requests and inspect their spans.**

**Exam Reasoning Explanation**

You need the timing of individual requests and the operations within them. Distributed tracing links those operations across microservices so you can see where a slow request spent its time.

**Key Exam Clues**

  * “Certain URLs take a long time to load” points to a problem affecting particular routes.

  * “Identify slow HTTP requests” calls for inspecting individual requests and their durations.

  * “Which operations along each request’s path” points to correlated spans across services.

**Why This Is Correct**

OpenTelemetry records timed spans for instrumented operations. Propagating trace context across service calls lets Cloud Trace show those spans as part of the same request. In Trace Explorer, sort spans by duration to find outliers, then open the trace to inspect the timing of its parent and child spans.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** Workload metrics can show latency trends and resource pressure. The proposed dashboard aggregates measurements across requests, so it cannot show the individual operations within a slow request.

  * **Option C — Incorrect.** HTTP methods and URL paths tell you which endpoints were called. The proposed log entries lack request durations and the timing of downstream calls.

  * **Option D — Different Use Case.** Packet captures can help diagnose network symptoms such as retransmissions. They do not expose application spans for operations such as request handling or database queries.

**Exam Trap**

Google retired the Cloud Trace **Analysis reports** page in June 2025. **Trace Explorer** is the current interface for filtering traces and investigating slow spans.

**Foundation Concept**

A **trace** represents a request’s journey through a system. A **span** is a timed operation within that journey, such as an HTTP handler, a downstream service call, or a database query.

**Real-World Connection**

A slow game lobby request might spend most of its time waiting on a player-profile lookup. The trace timeline can show that delay even when overall Pod CPU and memory look healthy.

**Memory Hook**

Follow the trace. Find the slow span.

**30-Second Exam Takeaway**

When the question asks where a specific HTTP request spent its time across microservices, instrument with OpenTelemetry, propagate trace context, and inspect span durations in Cloud Trace’s Trace Explorer.

**Official References**

  * [OpenTelemetry instrumentation and trace export to Google Cloud.](https://docs.cloud.google.com/trace/docs/setup)

  * [Trace Explorer filters, span durations, and individual trace inspection.](https://docs.cloud.google.com/trace/docs/finding-traces)

  * [Cloud Trace release notes documenting the removal of Analysis reports. ](https://docs.cloud.google.com/trace/docs/release-notes)

  * [GKE application performance metrics and aggregate latency measurements. ](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/app-performance-metrics)

---

## Question 49

*Domain 4: Integrating Applications with Google Cloud Services*

You need to load-test REST API endpoints on Cloud Run that accept HTTP POST requests. The test must generate requests from multiple concurrent threads, send traffic from multiple source IP addresses, and let you increase the load by adding test instances. Which setup follows Google-recommended practices?

- [ ] A. Package cURL and the test plan in a container image. Run one copy of the container on each VM in a managed instance group.
- [ ] B. Pull a distributed load-testing framework’s container image into Cloud Shell. Start several copies of the container in sequence to increase the request volume.
- [ ] C. Package cURL and the test plan in a container image. Run one copy of the container on each VM in an unmanaged instance group.
- [x] D. Run a distributed load-testing framework on a private Google Kubernetes Engine (GKE) cluster. Scale the worker Pods to increase load and configure their egress to use multiple source IP addresses.

### Explanation

**Correct Answer**

**D. Run a distributed load-testing framework on a private Google Kubernetes Engine (GKE) cluster. Scale the worker Pods to increase load and configure their egress to use multiple source IP addresses.**

**Exam Reasoning Explanation**

The test has two independent requirements. A distributed test harness controls concurrent users and scales across workers. The network configuration determines which source IPs the receiving endpoint sees.

**Key Exam Clues**

  * “Multiple concurrent threads” calls for a test harness that controls concurrency.

  * “Multiple source IP addresses” requires deliberate egress configuration.

  * “Increase the load by adding test instances” points to a test plan that runs across multiple workers.

**Why This Is Correct**

A distributed framework such as Apache JMeter can run a POST test plan with multiple threads on each worker. Adding worker Pods increases the available load. If the test runs through a public load balancer, you can route worker groups through distinct Cloud NAT egress IPs and verify the source addresses at the load balancer.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** A managed instance group can scale the number of VMs, and cURL can generate HTTP traffic. The proposed setup leaves coordination, concurrency control, and reporting across VMs to custom scripting.

  * **Option B — Violates Requirement.** Containers launched in the same Cloud Shell session share one host. Starting more containers there neither adds independent worker hosts nor provides distinct egress paths.

  * **Option C — Technically Possible but Not Best.** An unmanaged instance group can run the cURL containers, but you have to provision and add VMs yourself. Coordinating the test across them still requires custom scripting.

**Exam Trap**

More Pods can generate more load while sharing the same egress IP. Verify source IP diversity at the receiving endpoint separately from worker count.

**Foundation Concept**

Threads determine concurrency within a worker. Worker replicas increase total load-generation capacity. Egress routing determines the source IPs visible to the destination.

**Real-World Connection**

To test a staging checkout API, set the thread count per JMeter worker, add workers in stages, and verify the observed source addresses before comparing throughput and latency.

**Memory Hook**

Threads set concurrency. Workers scale load. Egress sets source IPs.

**30-Second Exam Takeaway**

Use a distributed test harness on private GKE to generate controlled, parallel POST traffic. Add worker Pods to increase load, and configure and verify distinct egress IPs to meet the source-address requirement.

**Official References**

  * [Cloud Run load-testing guidance, including JMeter thread groups and controlled traffic generation. ](https://docs.cloud.google.com/run/docs/about-load-testing)

  * [Apache JMeter distributed testing across worker instances.](https://jmeter.apache.org/usermanual/remote-test.html)

  * [Cloud NAT rules for assigning egress IP addresses based on source ranges. ](https://docs.cloud.google.com/nat/docs/nat-rules-overview)

  * [Compute Engine managed and unmanaged instance group capabilities. ](https://docs.cloud.google.com/compute/docs/instance-groups)

---

## Question 50

*Domain 4: Integrating Applications with Google Cloud Services*

Your team is building a web application on Cloud Run that reads images from a private Cloud Storage bucket. You need to grant the application IAM read access and protect the bucket against accidental public exposure. Which configuration follows Google-recommended security practices?

- [ ] A. Have the application retrieve images through signed URLs. Attach a dedicated user-managed service account to the Cloud Run service and grant it Storage Object Viewer on the bucket.
- [ ] B. Enforce public access prevention on the bucket and grant Storage Object Viewer on the bucket to the Compute Engine default service account.
- [x] C. Enforce public access prevention on the bucket. Attach a dedicated user-managed service account to the Cloud Run service and grant it Storage Object Viewer on the bucket.
- [ ] D. Have the application retrieve images through signed URLs and grant Storage Object Viewer on the bucket to the Compute Engine default service account.

### Explanation

**Correct Answer**

**C. Enforce public access prevention on the bucket. Attach a dedicated user-managed service account to the Cloud Run service and grant it Storage Object Viewer on the bucket.**

**Exam Reasoning Explanation**

Two controls satisfy the requirements. Public access prevention protects the bucket against public grants. A bucket-level IAM role gives the Cloud Run application’s own identity permission to read the images.

**Key Exam Clues**

  * “Reads images” calls for object read access.

  * “Grant the application IAM read access” points to the Cloud Run service’s runtime identity.

  * “Protect the bucket against accidental public exposure” points to public access prevention.

**Why This Is Correct**

Public access prevention blocks access granted through the `allUsers` and `allAuthenticatedUsers` principals. Cloud Run uses the attached service account as its runtime identity, and the application can authenticate through Application Default Credentials. Granting `roles/storage.objectViewer` on the specific bucket gives that identity permission to read and list its objects.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** The dedicated service account is appropriate. Signed URLs give whoever holds the URL temporary access to a specific object. The bucket still needs public access prevention to block public grants.

  * **Option B — Technically Possible but Not Best.** Public access prevention protects the bucket. The default service account can be shared by multiple workloads, so granting it bucket access can give those workloads the same permission.

  * **Option D — Violates Requirement.** This configuration grants access to a potentially shared identity and uses signed URLs for object delivery. It leaves the bucket without the requested protection against public grants.

**Exam Trap**

A bucket can be private today and still accept a public grant later. Enforcing public access prevention blocks that change. A named service account can still receive explicit IAM access.

**Foundation Concept**

The Cloud Run service account identifies the caller. The bucket’s IAM policy determines what that caller can do. Public access prevention controls whether public principals can receive access.

**Real-World Connection**

A Cloud Run product catalog can read images from its catalog bucket using a dedicated service account. Other Cloud Run services using different identities receive no access from that grant.

**Memory Hook**

Protect the bucket. Give the workload its own identity. Grant read access where the images live.

**30-Second Exam Takeaway**

For a Cloud Run application reading private Cloud Storage objects, enforce public access prevention and grant bucket-level Storage Object Viewer to the service’s dedicated user-managed service account.

**Official References**

  * [Cloud Run service identity and the recommendation to use a user-managed service account. ](https://docs.cloud.google.com/run/docs/securing/service-identity)

  * [Cloud Storage public access prevention and its effect on public grants. ](https://docs.cloud.google.com/storage/docs/public-access-prevention)

  * [Cloud Storage IAM roles and Storage Object Viewer permissions. ](https://docs.cloud.google.com/iam/docs/roles-permissions/storage)

  * [Cloud Storage signed URLs and time-limited access. ](https://docs.cloud.google.com/storage/docs/access-control/signed-urls)

---

## Question 51

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your global ecommerce site runs on Cloud Run. The design team has created a new color scheme, and you need to determine whether it increases sales. You want to test the change using live production traffic. How should you design the study?

- [ ] A. Use a global external Application Load Balancer to mirror production requests to the new version. Compare sales recorded by the original and mirrored versions.
- [x] B. Use a global external Application Load Balancer to direct predetermined shares of live traffic to the original and new color schemes during the same test period. Compare sales outcomes between the groups for statistical significance.
- [ ] C. Use a feature flag to show the new color scheme to half of users. Monitor sales for that group to see whether they rise during the test.
- [ ] D. Keep all live traffic on the original color scheme while testing the new deployment. Then switch all traffic to the new color scheme and compare sales before and after the switch.

### Explanation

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

---

## Question 52

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your application uses Cloud Run services and Cloud Run functions. Each feature release can add more services or functions. Callers currently get their dependencies’ URLs from environment variables, which are becoming difficult to maintain. You need a scalable way for callers to discover endpoints at runtime. What should you do?

- [x] A. Create a Service Directory namespace. Use the Service Directory API to register services and functions during deployment and resolve them at runtime.
- [ ] B. Run HashiCorp Consul on a single Compute Engine VM. Register services and functions in Consul during deployment and query its catalog at runtime.
- [ ] C. Adopt a documented naming convention for deployed services and functions so callers can construct endpoint URLs from their names.
- [ ] D. Have each microservice query the Cloud Run Admin API and the Cloud Functions API at runtime to find deployed resources in the project.

### Explanation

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

---

## Question 53

*Domain 2: Building and Testing Applications*

Your development team uses Git to manage a shared codebase. You want to adopt a source control workflow that supports frequent, reliable software delivery. Which workflow should your team use?

- [ ] A. Have each group work in its own copy of the repository and merge its changes into the shared repository just before each release.
- [ ] B. Have developers commit directly to `main` just before each release. Test the combined changes and roll them back if integration fails.
- [ ] C. Have each group work on a shared feature branch and merge it into `main` after the change advisory board approves the changes.
- [x] D. Have developers work in small batches on short-lived branches and merge their changes into `main` at least daily.

### Explanation

**Correct Answer**

**D. Have developers work in small batches on short-lived branches and merge their changes into**`**main**`**at least daily.**

**Exam Reasoning Explanation**

This is **trunk-based development**. Small, frequent merges keep branches from diverging and surface integration problems while the changes are still easy to trace. This gives the team a reliable foundation for releasing more often.

**Key Exam Clues**

  * “Shared codebase” points to a common integration branch.

  * “Frequent, reliable software delivery” calls for integrating small changes regularly.

  * “Source control workflow” makes merge frequency and branch lifetime central to the decision.

**Why This Is Correct**

Merging into `main` at least daily limits how much code must be integrated at once. Fast automated tests around each merge reveal regressions early and help the team keep `main` in a working state.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Separate repository copies can accumulate divergent changes. Merging them near release time delays feedback and makes conflicts harder to resolve.

  * **Option B — Technically Possible but Not Best.** Direct commits to `main` can support trunk-based development. In this workflow, waiting until release time batches the changes and delays integration testing.

  * **Option C — Technically Possible but Not Best.** Requiring board approval before each merge can keep feature branches open longer. Peer review and automated checks give teams faster feedback on routine changes.

**Exam Trap**

The branch name matters less than its lifetime. A feature branch can fit trunk-based development if it stays short-lived and merges back into `main` frequently.

**Foundation Concept**

Continuous integration combines frequent merges to a shared mainline with fast automated builds and tests. A merge and a production release are separate events, so developers can integrate daily even when releases follow a different schedule.

**Real-World Connection**

A team building a new checkout flow can merge small, tested changes behind a feature flag while keeping the unfinished flow hidden from customers.

**Memory Hook**

Small changes, short branches, daily merges.

**30-Second Exam Takeaway**

For higher delivery frequency, use trunk-based development. Keep changes small, merge into `main` at least daily, and use automated tests to catch integration problems early.

**Official References**

[DORA guidance on trunk-based development, short-lived branches, and daily merges. ](https://dora.dev/capabilities/trunk-based-development/)

[DORA guidance on continuous integration and automated tests around each merge. ](https://dora.dev/capabilities/continuous-integration/)

[DORA research on change advisory boards, peer review, and automated checks. ](https://dora.dev/capabilities/streamlining-change-approval/)

---

## Question 54

*Domain 4: Integrating Applications with Google Cloud Services*

You administer Google Kubernetes Engine (GKE) clusters enrolled in a release channel. You need to receive notifications when a new version becomes available in that channel or when Google publishes a security bulletin that affects one of your clusters. What should you do?

- [ ] A. Query the GKE API for versions available in each cluster’s location and release channel.
- [x] B. Configure GKE cluster notifications to publish to a Pub/Sub topic and receive the events through a subscription.
- [ ] C. Schedule a BigQuery query against the `google_cloud_release_notes` dataset to look for GKE upgrade and security announcements.
- [ ] D. Subscribe to the GKE release notes feed and configure your feed reader to send a daily digest.

### Explanation

**Correct Answer**

**B. Configure GKE cluster notifications to publish to a Pub/Sub topic and receive the events through a subscription.**

**Exam Reasoning Explanation**

The requirement is to receive events relevant to the clusters you manage. GKE already determines which upgrade announcements and security bulletins apply and can publish those events to Pub/Sub.

**Key Exam Clues**

  * “Enrolled in a release channel” determines which new versions are relevant.

  * “Receive notifications” points to event delivery as updates become available.

  * “A security bulletin that affects one of your clusters” requires information tied to the cluster’s version or configuration.

**Why This Is Correct**

GKE sends `UpgradeAvailableEvent` notifications to clusters enrolled in a release channel when a new version becomes available in that channel. It sends `SecurityBulletinEvent` notifications when a bulletin directly relates to a cluster’s configuration or version. A Pub/Sub subscription lets your team consume both event types.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** The GKE API returns available versions and release channel configuration. Polling those fields can detect version changes, but it does not deliver cluster-specific security bulletin events.

  * **Option C — Different Use Case.** The BigQuery dataset supports analysis of public release notes. Your team would still have to determine which announcements apply to its clusters.

  * **Option D — Different Use Case.** A daily digest summarizes GKE product updates. It leaves your team to check each announcement against its clusters’ versions and configurations.

**Exam Trap**

GKE writes cluster notifications to Cloud Logging by default. Configure Pub/Sub delivery explicitly when a subscriber needs to receive those events.

**Foundation Concept**

GKE evaluates which events apply to a cluster. Pub/Sub transports those events to subscribers, which can filter or route them to the appropriate team.

**Real-World Connection**

A platform team can route security bulletin events to its on-call channel and send upgrade availability events to the team that schedules maintenance.

**Memory Hook**

For cluster-specific updates, subscribe to cluster events.

**30-Second Exam Takeaway**

Use GKE cluster notifications with Pub/Sub when you need upgrade and security events relevant to your clusters. The release notes feed and BigQuery dataset are useful for tracking product announcements.

**Official References**

  * [GKE cluster notification delivery, upgrade events, and security bulletin events.](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/cluster-notifications)

  * [GKE API version and release channel configuration fields.](https://docs.cloud.google.com/kubernetes-engine/docs/reference/rest/v1/ServerConfig)

  * [GKE product release notes and feed. ](https://docs.cloud.google.com/kubernetes-engine/docs/release-notes)

  * [Google Cloud’s public release notes dataset in BigQuery. ](https://cloud.google.com/blog/products/data-analytics/whats-new-with-google-data-cloud)

---

## Question 55

*Domain 2: Building and Testing Applications*

Your company operates three Google Kubernetes Engine (GKE) clusters. Developers frequently switch between them and need to keep using their preferred tools on their workstations. How should you configure cluster access using Google-recommended practices?

- [ ] A. Have developers open Cloud Shell and run `gcloud container clusters get-credentials` for the cluster they want to use.
- [x] B. Install the Google Cloud CLI on each developer’s workstation. Have developers use their own Google Cloud identities and run `gcloud container clusters get-credentials` locally for the cluster they want to use.
- [ ] C. Have each developer open three terminal windows and use `kubectl config` to select a different cluster in each window.
- [ ] D. Create and distribute a shared kubeconfig file that defines all three clusters, users, and contexts. Have developers add those entries to their local configuration with `kubectl config`.

### Explanation

**Correct Answer**

**B. Install the Google Cloud CLI on each developer’s workstation. Have developers use their own Google Cloud identities and run**`**gcloud container clusters get-credentials**`**locally for the cluster they want to use.**

**Exam Reasoning Explanation**

GKE’s `get-credentials` command generates or updates a cluster’s entry in the local kubeconfig and makes that cluster the current context. Developers can then use their existing IDEs and Kubernetes tools from the same workstation.

**Key Exam Clues**

  * “Three Google Kubernetes Engine (GKE) clusters” means developers need multiple cluster contexts.

  * “Frequently switch between them” favors saving contexts and selecting them as needed.

  * “Preferred tools on their workstations” points to configuring access locally.

**Why This Is Correct**

Install the Google Cloud CLI, `kubectl`, and the `gke-gcloud-auth-plugin` for local Kubernetes access. Each developer signs in with their own authorized Google Cloud identity and runs `gcloud container clusters get-credentials` for the relevant cluster. After registering all three clusters, they can use `kubectl config use-context` to switch between saved contexts. Their permissions still determine which actions they can perform in each cluster.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** The command works in Cloud Shell. It configures the Cloud Shell environment, so tools on the developer’s workstation do not inherit that context.

  * **Option C — Incorrect.** Three terminal windows that use the same kubeconfig share its current context. Switching in one window can change the default cluster for commands in the others.

  * **Option D — Technically Possible but Not Best.** A trusted, correctly configured kubeconfig can define several contexts. Manually distributing and maintaining those entries adds work that the GKE command handles for each developer.

**Exam Trap**

A terminal window does not isolate the current context. When you need to target a different cluster for one command, use `kubectl --context` to select it explicitly.

**Foundation Concept**

A kubeconfig context associates a cluster with an authentication configuration and, optionally, a default namespace. Changing the context changes the default target for `kubectl`.

**Real-World Connection**

Before applying a manifest, a developer can run `kubectl config current-context` to verify that the command will target the intended cluster.

**Memory Hook**

`get-credentials` sets up GKE access. `use-context` switches saved targets.

**30-Second Exam Takeaway**

Configure GKE access on each developer’s workstation with `gcloud container clusters get-credentials` and the GKE authentication plugin. Once the contexts are saved, use `kubectl config use-context` for routine switching.

**Official References**

  * [GKE workstation setup, authentication plugin, and kubeconfig context generation.](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/cluster-access-for-kubectl)

  * [Google Cloud CLI reference for gcloud container clusters get-credentials.](https://docs.cloud.google.com/sdk/gcloud/reference/container/clusters/get-credentials)

  * [Kubernetes guidance on kubeconfig files and switching between clusters. ](https://kubernetes.io/docs/tasks/access-application-cluster/configure-access-multiple-clusters/)

---

## Question 56

*Domain 4: Integrating Applications with Google Cloud Services*

Your retail application runs on Cloud Run and stores its product catalog in Firestore. The storefront currently loads the full catalog in one request. During busy periods, Firestore query volume spikes and Cloud Run terminates instances with `HTTP 500: Container instances are exceeding memory limits` errors.

You need to reduce per-request memory use and avoid reading products that shoppers never view. Shoppers must still be able to browse the entire catalog. What should you do?

- [ ] A. Create a custom Firestore index for the product catalog query.
- [ ] B. Paginate the product catalog query by using an integer offset for each page.
- [ ] C. Increase the memory limit for the Cloud Run service.
- [x] D. Paginate the product catalog query with a result limit and a cursor marking the end of the previous page.

### Explanation

**Correct Answer**

**D. Paginate the product catalog query with a result limit and a cursor marking the end of the previous page.**

**Exam Reasoning Explanation**

The full-catalog query makes Cloud Run load more product data than it needs to display at once. Fetching one page at a time bounds the amount of data handled per request. Shoppers who stop after a few pages also avoid reading the remaining product documents.

**Key Exam Clues**

  * “Loads the full catalog in one request” identifies the oversized result set.

  * “Avoid reading products that shoppers never view” points to fetching pages on demand.

  * “Browse the entire catalog” means each page needs a way to continue from the previous one.

**Why This Is Correct**

Apply a stable ordering and use `limit()` to fetch one page. When a shopper requests the next page, use `startAfter()` with the last document from the previous page. Firestore resumes from that position without incurring reads for documents skipped by an offset.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** An index can make a query more efficient, but it does not reduce the number of product documents returned by the full-catalog query.

  * **Option B — Technically Possible but Not Best.** Offsets can support pagination, but Firestore still bills reads for skipped documents. Later pages can therefore incur more reads than cursor-based pages.

  * **Option C — Technically Possible but Not Best.** Increasing the memory limit gives each instance more headroom. The application would still load the full catalog, and Firestore would still read those documents.

**Exam Trap**

The original wording asks for fewer Firestore queries. Cursor pagination can **increase query calls** when a shopper opens multiple pages. The revised item tests the benefit it can deliver here: smaller responses and fewer unnecessary document reads when shoppers view only part of the catalog.

**Foundation Concept**

A limit controls **how many** results Firestore returns. A cursor controls **where** the next page starts.

**Real-World Connection**

If a catalog contains 10,000 products and the storefront displays 25 per page, the first request needs only 25 product documents. A shopper who never opens page two avoids the remaining catalog reads.

**Memory Hook**

Limit the page. Resume after the last result.

**30-Second Exam Takeaway**

Use `limit()` with a Firestore query cursor to bound each response and let shoppers browse on demand. This reduces per-request memory use and avoids the skipped-document reads charged with offsets.

**Official References**

  * [Firestore cursor pagination with query limits.](https://docs.cloud.google.com/firestore/native/docs/query-data/query-cursors)

  * [Firestore billing for documents skipped by offsets. ](https://docs.cloud.google.com/firestore/native/docs/billing-questions)

  * [Firestore index behavior and configuration. ](https://firebase.google.com/docs/firestore/query-data/indexing)

  * [Cloud Run memory limits and instance termination. ](https://docs.cloud.google.com/run/docs/configuring/services/memory-limits)

---

## Question 57

*Domain 4: Integrating Applications with Google Cloud Services*

You’re developing a C++ microservice that depends on several libraries built by your team. You need to package the service and its dependencies in a container and run it on Google Cloud without managing servers or a Kubernetes cluster. How should you deploy it?

- [ ] A. Deploy the microservice from source as a Cloud Run function using a managed language runtime.
- [ ] B. Build the container image in Cloud Shell and deploy it to a Google Kubernetes Engine (GKE) Standard cluster.
- [ ] C. Build the container image in Cloud Shell and run it on a Compute Engine VM that uses Container-Optimized OS.
- [x] D. Build a custom container image with Cloud Build and deploy it as a Cloud Run service.

### Explanation

**Correct Answer**

**D. Build a custom container image with Cloud Build and deploy it as a Cloud Run service.**

**Exam Reasoning Explanation**

The deployment needs to support both a custom C++ runtime environment and managed infrastructure. A custom container packages the executable and its libraries. Cloud Run operates the infrastructure that runs the container.

**Key Exam Clues**

  * “C++ microservice” calls for a deployment that can run a compiled C++ executable.

  * “Libraries built by your team” means the image must include or link those dependencies.

  * “Without managing servers or a Kubernetes cluster” points to a fully managed container platform.

**Why This Is Correct**

Use Cloud Build to compile the service and package its runtime dependencies into an image. Push the image to Artifact Registry and deploy it as a Cloud Run service. The image can use your chosen base image and libraries as long as it meets Cloud Run’s container runtime contract.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** C++ is absent from the supported managed runtimes for source-deployed Cloud Run functions. The container deployment path supports your compiled executable and dependencies.

  * **Option B — Technically Possible but Not Best.** GKE Standard can run the custom image. The team still has to operate a Kubernetes environment, including its cluster and workload configuration.

  * **Option C — Technically Possible but Not Best.** Container-Optimized OS can run the image. The team still manages the VM’s lifecycle and has to configure how the service runs and scales.

**Exam Trap**

Check the deployment mode when a question specifies a language. Cloud Run functions have a supported runtime list. A Cloud Run service deployed from a container image follows the container runtime contract.

**Foundation Concept**

Cloud Build builds the image, Artifact Registry stores it, and Cloud Run runs it. The image carries the application and its dependencies, while Cloud Run manages the host infrastructure.

**Real-World Connection**

A multi-stage Dockerfile can compile the C++ service in a build stage, then copy the executable and required shared libraries into the runtime image. The service listens on the port supplied by Cloud Run.

**Memory Hook**

Package the C++ runtime yourself. Let Cloud Run operate the infrastructure.

**30-Second Exam Takeaway**

For a containerized C++ service with custom libraries and no server or cluster management, build the image with Cloud Build, publish it to Artifact Registry, and deploy it as a Cloud Run service.

**Official References**

  * [Cloud Build workflow for building, publishing, and deploying an image to Cloud Run. ](https://docs.cloud.google.com/build/docs/deploying-builds/deploy-cloud-run)

  * [Cloud Run container runtime contract, including executable and port requirements. ](https://docs.cloud.google.com/run/docs/container-contract)

  * [Supported language runtimes for Cloud Run functions. ](https://docs.cloud.google.com/functions/docs/runtime-support)

  * [Google Cloud guidance on choosing among Cloud Run, GKE, and Compute Engine. ](https://docs.cloud.google.com/docs/compute-area/choose-compute-options)

---

## Question 58

*Domain 2: Building and Testing Applications*

Your web application publishes messages to Pub/Sub. You build new versions on your workstation and want a quick, repeatable way to test publishing without sending test messages to the managed Pub/Sub service. How should you configure local testing?

- [ ] A. Install and start the Pub/Sub emulator. Run `gcloud beta emulators pubsub env-init` by itself, then launch the application from the same shell.
- [ ] B. Enable the Pub/Sub API through the API Library in the Google Cloud console. Point the local application to `pubsub.googleapis.com`.
- [x] C. Install and start the Pub/Sub emulator with a correctly formatted test project ID. Export `PUBSUB_EMULATOR_HOST` with the emulator’s address and configure the application’s Pub/Sub client to use it during tests.
- [ ] D. Use Cloud Code in your IDE to enable Pub/Sub for a Google Cloud project. Point the local application to `pubsub.googleapis.com`.

### Explanation

**Correct Answer**

**C. Install and start the Pub/Sub emulator with a correctly formatted test project ID. Export**`**PUBSUB_EMULATOR_HOST**`**with the emulator’s address and configure the application’s Pub/Sub client to use it during tests.**

**Exam Reasoning Explanation**

Running the application locally and running Pub/Sub locally are separate decisions. The Pub/Sub client’s endpoint determines where messages go. Pointing it to the emulator lets you test publishing on your workstation.

**Key Exam Clues**

  * “Build new versions on your workstation” identifies where the tests run.

  * “Quick, repeatable” favors starting the emulator and preparing test resources locally.

  * “Without sending test messages to the managed Pub/Sub service” calls for using the emulator’s endpoint.

**Why This Is Correct**

Set `PUBSUB_EMULATOR_HOST` to the emulator’s host and port in the environment that launches the tests. Many Pub/Sub client libraries detect the variable automatically. Java, C#, and Rust require explicit emulator configuration in the client. The test project ID must follow Google Cloud project ID syntax and can be a local placeholder.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** Running `env-init` by itself prints the commands that set the environment variables. The shell must execute those commands before launching the application.

  * **Option B — Violates Requirement.** Enabling the API in the console and using `pubsub.googleapis.com` sends the test requests to the managed service.

  * **Option D — Violates Requirement.** Cloud Code can enable the API from the IDE. The configured endpoint still sends requests to the managed service.

**Exam Trap**

In a compatible POSIX shell, `$(gcloud beta emulators pubsub env-init)` applies the printed environment settings. The `${...}` form in the source item is parameter expansion. Exporting `PUBSUB_EMULATOR_HOST` directly is also valid.

**Foundation Concept**

A service emulator provides a local endpoint for testing client behavior. The endpoint configuration controls where the client sends its requests.

**Real-World Connection**

A local test can create a topic and subscription in the emulator, publish an event through the application, and verify the received message before the build is pushed.

**Memory Hook**

Start the emulator. Set the host. Run the test.

**30-Second Exam Takeaway**

For local Pub/Sub integration tests, start the emulator and point the test client to its host and port using `PUBSUB_EMULATOR_HOST`. If you use `env-init`, apply its output before launching the application.

**Official References**

  * [Pub/Sub emulator setup, local project IDs, and language-specific client configuration. ](https://docs.cloud.google.com/pubsub/docs/emulator)

  * [Google Cloud CLI reference for gcloud beta emulators pubsub env-init. ](https://docs.cloud.google.com/sdk/gcloud/reference/beta/emulators/pubsub/env-init)

  * [Managed Pub/Sub API service endpoint. ](https://docs.cloud.google.com/pubsub/docs/reference/rest)

---

## Question 59

*Domain 3: Configuring Cloud-Native Applications for Deployment*

Your application must run its processing logic when new contents replace one specific file in a Cloud Storage bucket. Updates to other files in the bucket should be ignored. Your team expects to add or change event types later and wants a trigger configuration that several team members can maintain. What should you do?

- [ ] A. Deploy the application using Cloud Functions for Firebase. Run the processing logic whenever an object in the bucket is updated.
- [ ] B. Deploy the application as a Cloud Run function. Configure a Cloud Storage trigger that runs the processing logic for updates to any object in the bucket.
- [x] C. Use Eventarc to route object-finalized events from the bucket to Cloud Run. Check the full object name in the event before running the processing logic.
- [ ] D. Send Cloud Storage notifications to Pub/Sub. Use a Pub/Sub trigger to start a Cloud Build job that executes the application.

### Explanation

**Correct Answer**

**C. Use Eventarc to route object-finalized events from the bucket to Cloud Run. Check the full object name in the event before running the processing logic.**

**Exam Reasoning Explanation**

Eventarc manages which bucket and event type send events to Cloud Run. The application checks the object name before doing any work. The team can manage the trigger separately from the processing code.

**Key Exam Clues**

  * “New contents replace one specific file” points to an object-finalized event and an exact object-name check.

  * “Updates to other files in the bucket should be ignored” requires filtering within the bucket.

  * “Add or change event types later” favors a managed trigger that can be added or replaced independently of the service.

**Why This Is Correct**

Configure Eventarc to deliver `google.cloud.storage.object.v1.finalized` events from the specified bucket. Cloud Storage emits this event when an object is created or overwritten. The Cloud Run handler compares the full object name, including any prefix, with the configured target and runs the processing logic only on a match. To change the event type, create a replacement trigger that targets the same service.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** Cloud Functions for Firebase supports Cloud Storage triggers. The proposed handler runs for updates across the bucket, including updates to unrelated files.

  * **Option B — Violates Requirement.** A Cloud Run function can receive Cloud Storage events. As configured, it runs the processing logic for every matching object update in the bucket.

  * **Option D — Technically Possible but Not Best.** Cloud Build can filter Pub/Sub notifications by object ID. This setup adds a notification, a build trigger, and a build configuration to run application logic.

**Exam Trap**

A direct Cloud Storage trigger in Eventarc filters by bucket and event type. Cloud Run can receive events for other objects in that bucket. The exact filename check belongs in the handler so those events never reach the processing logic.

**Foundation Concept**

Event routing decides which events arrive at a service. The handler uses the event’s details to decide whether to act. A Cloud Storage event includes the object name so the handler can make that decision.

**Real-World Connection**

A retailer can replace `imports/catalog.csv` to start a catalog refresh. The same bucket can receive other files, and the handler skips them.

**Memory Hook**

Route by bucket and event type. Process by exact object name.

**30-Second Exam Takeaway**

Route Cloud Storage object-finalized events to Cloud Run with Eventarc. Match the full object name before processing so only updates to the intended file run the application logic.

**Official References**

  * [Eventarc Cloud Storage triggers, supported filters, and object-finalized events. ](https://docs.cloud.google.com/eventarc/standard/docs/run/route-trigger-cloud-storage)

  * [Cloud Storage CloudEvent format and object name in the event subject. ](https://docs.cloud.google.com/eventarc/docs/cloudevents-json)

  * [Cloud Storage triggers in Cloud Functions for Firebase. ](https://firebase.google.com/docs/functions/gcp-storage-events)

  * [Cloud Build Pub/Sub triggers and object ID filtering for Cloud Storage notifications. ](https://docs.cloud.google.com/build/docs/automate-builds-pubsub-events)

---

## Question 60

*Domain 2: Building and Testing Applications*

Your application runs on Cloud Run in a production Google Cloud project. You need to run automated system tests in an environment isolated from production. Cloud Build should provision the environment and run the tests. You want repeatable provisioning with minimal maintenance. What should you do?

- [ ] A. Use Cloud Build to run `gcloud` commands that deploy a new revision of the production Cloud Run service. Split traffic between the production and test revisions.
- [ ] B. Use Cloud Build to apply Terraform that deploys a new revision of the production Cloud Run service. Split traffic between the production and test revisions.
- [x] C. Use Cloud Build to apply Terraform that provisions a separate Google Cloud project and deploys the application as a Cloud Run service in that project. Run the system tests against the test service.
- [ ] D. Use Cloud Build to run `gcloud` commands that create a separate Google Cloud project and deploy a Cloud Run service in that project. Run the system tests against the test service.

### Explanation

**Correct Answer**

**C. Use Cloud Build to apply Terraform that provisions a separate Google Cloud project and deploys the application as a Cloud Run service in that project. Run the system tests against the test service.**

**Exam Reasoning Explanation**

The separate project provides a boundary for test resources and IAM. Terraform defines the environment in version-controlled configuration, and Cloud Build applies it before running the tests against the test service’s endpoint.

**Key Exam Clues**

  * “Isolated from production” points to a separate project and a separate Cloud Run service.

  * “Cloud Build should provision the environment and run the tests” calls for a pipeline that provisions first and tests second.

  * “Repeatable provisioning with minimal maintenance” favors declarative configuration that can be applied again.

**Why This Is Correct**

Terraform tracks the resources it manages and determines what needs to be created or changed on subsequent runs. Once the test service is ready, a later Cloud Build step can run the system tests against its URL. The test project can use its own service accounts and data so the tests exercise test resources.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** Traffic splitting routes requests between revisions of the production service. The test revision still belongs to that service and its project.

  * **Option B — Violates Requirement.** Terraform makes the revision deployment repeatable. The test revision still shares the production service boundary.

  * **Option D — Technically Possible but Not Best.** A `gcloud` script can create an isolated project and deploy the test service. The team must maintain the logic that handles existing resources, configuration changes, and retries.

**Exam Trap**

A new revision gives you another version of an existing service. Traffic splitting is useful for a gradual rollout. For isolated system tests, provision a separate service in a test project.

**Foundation Concept**

Infrastructure as code records the desired environment. Terraform uses that configuration and its state to plan changes, while Cloud Build runs the provisioning and testing steps in order.

**Real-World Connection**

A pipeline can deploy a candidate image to the test project and run checkout tests against test data and service accounts. The test suite reports failures before the candidate is promoted.

**Memory Hook**

Separate project, declarative setup, automated tests.

**30-Second Exam Takeaway**

Use Cloud Build to apply Terraform for a dedicated test project and Cloud Run service. Run system tests against that service’s endpoint. Use revision traffic splitting for rollouts within an existing service.

**Official References**

  * [Google Cloud guidance on using separate projects or folders for isolated tests.](https://docs.cloud.google.com/docs/terraform/best-practices/testing)

  * [Automatically applying Terraform configurations with Cloud Build. ](https://docs.cloud.google.com/docs/terraform/resource-management/managing-infrastructure-as-code)

  * [Cloud Run revision traffic splitting and rollout behavior. ](https://docs.cloud.google.com/run/docs/rollouts-rollbacks-traffic-migration)

---
