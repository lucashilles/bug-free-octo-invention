# Domain 3 — Configuring Cloud-Native Applications for Deployment

53 questions. Answers are collapsed — try each question before expanding it.

## Quick-review: memory hooks

- **Ready → receive requests. Live → avoid restart.** *(Q1.10)*
- **Discover the Service by name; let Kubernetes track the Pods.** *(Q1.11)*
- Create before removing: **surge one, unavailable zero**. *(Q1.19)*
- GKE nodes consume Compute Engine CPUs → request Compute Engine CPU quota. *(Q1.34)*
- **The Pod can change. Its ordinal, DNS name, and volume claim carry over.** *(Q1.45)*
- Verify the parent domain. Map the hostname. Publish the generated DNS record. *(Q1.47)*
- Web Security Scanner finds weaknesses. Cloud Armor filters requests. *(Q1.50)*
- The image carries the application. The template carries the deployment settings. *(Q1.51)*
- The backend authorizes. The client uploads. Cloud Storage stores. *(Q1.52)*
- Basic scaling sets a maximum. Manual scaling sets a count. *(Q1.58)*
- Zero surge keeps the VM count under the cap. One unavailable slot makes replacements sequential. *(Q1.59)*
- One environment per project, one project-level `environment` value. *(Q2.12)*
- Increasing keys send new writes to the same end of the table. *(Q2.14)*
- Readiness controls traffic. Liveness controls recovery. *(Q2.18)*
- A breaking change gets a new major version and an explicit route. *(Q2.34)*
- A growing child list belongs in a subcollection. *(Q2.36)*
- Scale replica count with HPA. Keep the Service endpoint internal with `ClusterIP`. *(Q2.38)*
- Mount the share, validate the configuration, then start the server. *(Q2.45)*
- Allow the origin of the page that makes the call. *(Q2.52)*
- HPA adds Pods. VPA right-sizes Pods. *(Q3.18)*
- Check the identity that runs the deploy step. *(Q3.41)*
- Deployment for replica count. `ClusterIP` Service for the in-cluster address. *(Q3.53)*
- Scale the workers by the work waiting in the queue. *(Q3.59)*
- Spread replicas across zones. Scale Pods for demand and nodes for capacity. *(Q3.60)*
- Liveness triggers the restart. `preStop` runs the cleanup. *(Q4.4)*
- One hostname. A path rule for each function. *(Q4.11)*
- Startup gates checks. Liveness triggers restarts. Readiness gates traffic. *(Q4.19)*
- Deployment settings govern replacements. Disruption budgets govern evictions. *(Q4.20)*
- Match the header to select the group. Restore the stable route to roll back. *(Q4.21)*
- Dev rollout succeeds. Cloud Deploy promotes the same release to Test. *(Q4.27)*
- Store the secret in Secret Manager. Authenticate the Pod with Workload Identity Federation. *(Q4.28)*
- `SIGTERM` starts cleanup. The grace period gives it time to finish. *(Q4.33)*
- Route by bucket and event type. Process by exact object name. *(Q4.59)*
- Topic with Scheduler. Push subscription with Cloud Run. Invoker on the push identity. *(Q5.1)*
- Request the resize on the claim. Verify it at the mount. *(Q5.11)*
- Hostname selects the group. Path selects the proxy. *(Q5.14)*
- Pass the tests. Sign the digest. Enforce in production. *(Q5.22)*
- Build the image, push the tag, deploy the URI. *(Q5.51)*
- For a planned drain, `minAvailable` sets the floor. *(Q5.56)*
- Verify the customer at the proxy. Authenticate the proxy to the function. Encrypt both hops. *(Q6.4)*
- New order document → creation trigger → personalized email. *(Q6.7)*
- Eventarc starts the work. The attached account authorizes it. *(Q6.23)*
- A selector requires a match. A toleration permits a match. *(Q6.33)*
- Deploy from source. Test through the proxy. *(Q6.34)*
- Route the creation event first. Alert after validation. *(Q6.48)*
- Match the method for the operation and the resource name for the file. *(Q6.63)*
- The URL map picks the backend. The serverless NEG points to the function. *(Q6.70)*
- Pub/Sub pushes the message. Cloud Run starts the handler. *(Q6.71)*
- The Gateway provides the private IP. The `HTTPRoute` maps each path to its Service. *(Q6.73)*
- Set the replica count on the Deployment. Put the client-facing name on the Service. *(Q6.74)*
- HPA changes how many Pods run. VPA changes how much each Pod gets. *(Q6.78)*
- Expire the session. Keep the cart with the account. *(Q6.79)*
- HPA scales replicas. Cluster Autoscaler scales nodes. *(Q6.97)*

## Questions

### Exam 1 · Q10

You are deploying an application to Google Kubernetes Engine (GKE). The application provides an HTTP health endpoint at `/healthz`. You want Kubernetes to use this endpoint to determine whether a Pod is ready to receive load-balanced requests.

Which configuration fragment should you add to the application container’s definition in the Pod specification?

- A.
      
            1. livenessProbe:
        2.   httpGet:
        3.     path: /healthz
        4.     port: 80
- B.
      
            1. readinessProbe:
        2.   httpGet:
        3.     path: /healthz
        4.     port: 80
- C.
      
            1. loadbalancerHealthCheck:
        2.   httpGet:
        3.     path: /healthz
        4.     port: 80
- D.
      
            1. healthCheck:
        2.   httpGet:
        3.     path: /healthz
        4.     port: 80

<details><summary>Answer &amp; explanation</summary>

**Correct:** B.

**Correct Answer**

**B.**
    
          1.  readinessProbe:
      2.   httpGet:
      3.     path: /healthz
      4.     port: 80

**Exam Reasoning Explanation**

The requirement concerns whether the application should receive traffic. A readiness probe evaluates that condition by checking the application’s endpoint.

Configure `readinessProbe` to perform an HTTP GET against `/healthz` on port `80`. When the container becomes unready, the Pod is excluded from normal Service traffic.

**Key Exam Clues**

  * **“Ready to receive … requests”** — Identifies readiness rather than container restart behavior.

  * **“HTTP health endpoint at**`**/healthz**`**”** — Requires an `httpGet` probe with that path.

  * **“Container’s definition”** — The probe belongs under `spec.containers[]`.

**Why This Is Correct**

The kubelet executes the readiness probe and updates the container’s readiness status. Failed readiness checks prevent normal Service traffic from being directed to an unready Pod without restarting the container solely because readiness failed.

The snippet supplies the correct field, request mechanism, path, and port.

**Why the Other Options Are Not the Best Fit**

**Option A — Different Use Case:** A liveness probe identifies conditions that warrant restarting a container. It does not replace the readiness check needed to control traffic eligibility.

**Option C — Incorrect:** `loadbalancerHealthCheck` is not a supported Kubernetes container field. Its descriptive name does not make it valid Pod configuration.

**Option D — Incorrect:** `healthCheck` is not a supported container probe field. GKE does use a `healthCheck` field in a separate `BackendConfig` resource, but that resource has a different purpose and schema.

**Exam Trap**

**Readiness controls traffic eligibility; liveness controls restart decisions.**

Google Cloud load balancer health checks are separate from Kubernetes probes. GKE Ingress can infer certain initial health-check settings from a readiness probe when its requirements are satisfied, but subsequent probe changes are not automatically synchronized.

**Foundation Concept**

An application can be running while temporarily unable to serve requests—for example, while initializing or recovering a dependency. Readiness lets Kubernetes withhold traffic during that period without requiring a restart.

**Real-World Connection**

A service loads reference data during startup. Its readiness endpoint reports failure until initialization completes, preventing normal Service requests from reaching the Pod prematurely.

**Memory Hook**

**Ready → receive requests. Live → avoid restart.**

**30-Second Exam Takeaway**

When an endpoint determines whether a Pod should receive traffic, choose `readinessProbe`. Place it in the container specification and configure the endpoint’s path and listening port.

**Official References**

  * [**Kubernetes — Liveness, Readiness, and Startup Probes**](https://kubernetes.io/docs/concepts/workloads/pods/probes/) — Explains readiness and liveness behavior. 

  * [**Kubernetes — Configure Probes**](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/) — Documents readiness configuration and HTTP probes. 

  * [**Kubernetes — Pod API Reference**](https://kubernetes.io/docs/reference/kubernetes-api/core/pod-v1/) — Defines supported container fields. 

  * [**GKE — Troubleshoot Ingress Health Checks**](https://docs.cloud.google.com/kubernetes-engine/docs/troubleshooting/ingress-health-checks) — Distinguishes load balancer health checks, readiness probes, and `BackendConfig`.

</details>

---

### Exam 1 · Q11

You are building a JPEG image-resizing API on Google Kubernetes Engine (GKE). All clients run within the same cluster and need to discover the API’s service IP address.

Which approach should you use?

- A. Create a Kubernetes Service and have clients resolve its cluster IP through the corresponding Cloud DNS A record.
- B. Create a Kubernetes Service and have clients use its service name as the hostname in their request URLs.
- C. Create a Kubernetes Endpoints resource and have clients retrieve its name from a container environment variable.
- D. Create a Kubernetes Endpoints resource and have clients retrieve its name through Cloud DNS.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Create a Kubernetes Service and have clients use its service name as the hostname in their request URLs.

**Correct Answer**

**B. Create a Kubernetes Service and have clients use its service name as the hostname in their request URLs.**

**Exam Reasoning Explanation**

Create a normal `ClusterIP` Service for the API. Kubernetes service discovery provides a DNS name that resolves to the Service’s cluster IP.

Clients can use that name in their request URLs, allowing ordinary DNS resolution to obtain the address without embedding an IP in application configuration.

**Key Exam Clues**

  * **“Within the same cluster”** — A `ClusterIP` Service provides the appropriate internal endpoint.

  * **“Discover … service IP address”** — Use Service DNS resolution.

  * **“API”** — Clients can place the Service’s DNS name in the hostname portion of their requests.

**Why This Is Correct**

A normal Kubernetes Service provides a stable virtual IP while its backing Pods can change. Cluster DNS maps the Service name to that IP.

Clients in the same namespace can use the short Service name. Clients in another namespace should qualify it—for example, `image-resizer.images`, where `images` is the namespace.

**Why the Other Options Are Not the Best Fit**

**Option A — Technically Possible but Not Best:** Cloud DNS can provide GKE cluster DNS and automatically create Service records. This option can work when that provider is configured. B states the general discovery mechanism without assuming a particular DNS provider; A must not be dismissed as universally invalid.

**Option C — Incorrect:** Endpoints resources describe backend addresses. Kubernetes-provided discovery environment variables identify Services, such as their host IP and port; creating an Endpoints resource does not populate an endpoint-name variable for clients.

**Option D — Incorrect:** Creating an Endpoints resource alone does not establish the Service DNS name and cluster IP required here. A Service is the appropriate client-facing abstraction.

**Exam Trap**

**A Service name is itself a DNS name.** Using it in a URL causes the client to resolve an IP automatically.

Also, Cloud DNS is a supported GKE cluster DNS provider. The distinction favoring B is its general applicability, rather than any claim that Cloud DNS cannot resolve internal Services.

**Foundation Concept**

Services provide stable discovery and connectivity while backend Pods change. Modern Kubernetes tracks backend addresses through EndpointSlices; the older Endpoints API is deprecated.

**Real-World Connection**

A frontend calls the `image-resizer` Service in its namespace. When resizing Pods are replaced during deployment, clients continue using the same Service hostname.

**Memory Hook**

**Discover the Service by name; let Kubernetes track the Pods.**

**30-Second Exam Takeaway**

For clients inside a GKE cluster, create a Service and use its DNS name. Qualify the name with its namespace when clients and the Service reside in different namespaces.

**Official References**

  * [**Kubernetes — DNS for Services and Pods**](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service) — Documents Service DNS names and resolution to cluster IP addresses. 

  * [**Kubernetes — Service**](https://kubernetes.io/docs/concepts/services-networking/service/) — Explains Service discovery, environment variables, EndpointSlices, and legacy Endpoints. 

  * [**GKE — Service discovery and DNS**](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/service-discovery) — Documents kube-dns and Cloud DNS as cluster DNS providers.

</details>

---

### Exam 1 · Q19

Your CI/CD pipeline releases new application versions to GKE by updating `spec.template.spec.containers[0].image` in the Deployment below. During each rollout, at least one replica of the new version must start while the existing replicas remain available until the replacement is healthy.

Which strategy configuration should you add?
    
          1. apiVersion: apps/v1
      2. kind: Deployment
      3. metadata:
      4.   name: ecommerce-frontend-deployment
      5. spec:
      6.   replicas: 3
      7.   selector:
      8.     matchLabels:
      9.       app: ecommerce-frontend
      10.   template:
      11.     metadata:
      12.       labels:
      13.         app: ecommerce-frontend
      14.     spec:
      15.       containers:
      16.       - name: ecommerce-frontend-webapp
      17.         image: ecommerce-frontend-webapp:1.7.9
      18.         ports:
      19.         - containerPort: 80

- A. Use `RollingUpdate` with `maxSurge: 0` and `maxUnavailable: 1`.
- B. Use `RollingUpdate` with `maxSurge: 1` and `maxUnavailable: 0`.
- C. Use `Recreate` with `maxSurge: 0` and `maxUnavailable: 1`.
- D. Use `Recreate` with `maxSurge: 1` and `maxUnavailable: 0`.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Use `RollingUpdate` with `maxSurge: 1` and `maxUnavailable: 0`.

**Correct Answer**

**B. Use**`**RollingUpdate**`**with**`**maxSurge: 1**`**and**`**maxUnavailable: 0**`**.**

**Exam Reasoning Explanation**

The rollout needs permission to create an additional Pod while preserving the desired available replica count. `maxSurge: 1` permits that extra Pod, and `maxUnavailable: 0` prevents the rollout from deliberately reducing availability below three replicas.

**Key Exam Clues**

  * **“At least one replica of the new version must start”** — requires capacity to create a replacement before removing an existing Pod.

  * **“Existing replicas remain available”** — requires zero permitted unavailability during replacement.

  * **“Until the replacement is healthy”** — requires readiness to accurately represent application health.

**Why This Is Correct**

Add the following under the Deployment’s `spec`, alongside `replicas`:
    
          1. strategy:
      2.   type: RollingUpdate
      3.   rollingUpdate:
      4.     maxSurge: 1
      5.     maxUnavailable: 0

Starting with three available old-version Pods, Kubernetes can create one new-version Pod. Once that Pod becomes available, the controller can remove an old Pod and continue replacing replicas. The cluster must have capacity to schedule the additional Pod.

**Why the Other Options Are Not the Best Fit**

**Option A — Violates Requirement.** `maxSurge: 0` prevents creating an extra Pod above the desired count. With `maxUnavailable: 1`, Kubernetes can remove an existing Pod before its replacement is available, reducing available replicas to two.

**Option C — Violates Requirement.** `Recreate` terminates the old-version Pods before creating the replacements. Furthermore, `maxSurge` and `maxUnavailable` belong to the `RollingUpdate` configuration, not `Recreate`.

**Option D — Incorrect.** Setting surge values does not change `Recreate` into a rolling replacement strategy. These settings do not apply to `Recreate`, whose termination-first behavior conflicts with the requirement.

**Exam Trap**

The manifest already defaults to `RollingUpdate`, with both values set to `25%`. For three replicas, rounding produces an effective surge of **one** and permitted unavailability of **zero**. Therefore, B makes the intended behavior explicit; it does not change the default numerical behavior at this replica count.

**Foundation Concept**

`maxSurge` controls additional Pods above the desired count. `maxUnavailable` controls how far the available count may fall below the desired count.

Availability depends on readiness and `minReadySeconds`. The supplied manifest has no `readinessProbe`; configure an appropriate probe to ensure Kubernetes checks application readiness before treating the replacement as available.

**Real-World Connection**

An ecommerce frontend starts its replacement Pod while three existing replicas serve customers. A readiness probe waits for initialization to finish before the rollout removes an old replica.

**Memory Hook**

Create before removing: **surge one, unavailable zero**.

**30-Second Exam Takeaway**

Choose `RollingUpdate`, `maxSurge: 1`, and `maxUnavailable: 0` to replace replicas without intentionally reducing available capacity. Pair this strategy with meaningful readiness checks.

**Official References**

  * [Kubernetes — Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/): Explains replacement strategies, percentage rounding, defaults, and availability. 

  * [Kubernetes — Deployment API](https://kubernetes.io/docs/reference/kubernetes-api/apps/deployment-v1/): Defines `maxSurge`, `maxUnavailable`, and their applicability to `RollingUpdate`. 

  * [Kubernetes — Readiness probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/): Explains how application readiness is evaluated.

</details>

---

### Exam 1 · Q34

You attempt to provision a GKE cluster using this command:
    
          1. gcloud container clusters create large-cluster --num-nodes 200

The operation fails with the following error:
    
          1. insufficient regional quota to satisfy request: resource "CPUS": request
      2. requires '200.0' and is short '176.0'. project has a quota of '24.0' with
      3. '24.0' available

Which action should you take to address the failure?

- A. Submit a GKE quota increase request in the Google Cloud console.
- B. Submit a Compute Engine quota increase request in the Google Cloud console.
- C. Open a support case requesting a GKE quota increase.
- D. Decouple the services and redesign the clusters to operate with fewer CPU cores.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Submit a Compute Engine quota increase request in the Google Cloud console.

**Correct Answer**

**B. Submit a Compute Engine quota increase request in the Google Cloud console.**

**Exam Reasoning Explanation**

The error identifies insufficient regional **CPU allocation quota**. GKE worker nodes use Compute Engine resources, so creating those nodes consumes Compute Engine CPU quota. Increasing a GKE-specific quota would not address the named resource limit.

**Key Exam Clues**

  * `**resource "CPUS"**` — identifies the exhausted Compute Engine allocation quota.

  * **“Regional quota”** — the increase must target the affected region.

  * `**200.0**`**required versus**`**24.0**`**available** — confirms a capacity allocation shortfall.

**Why This Is Correct**

In the Google Cloud console, open **IAM & Admin → Quotas & System Limits**, filter for **Compute Engine API** , and locate the relevant regional CPU quota.

For the reported values, request a new total limit of at least **200 CPUs** , assuming usage remains unchanged. **176 CPUs is the shortfall** , rather than the required new total limit. Retry provisioning after the adjustment is approved.

**Why the Other Options Are Not the Best Fit**

**Option A — Incorrect.** GKE-specific quotas govern resources such as cluster counts and API operations. The error concerns Compute Engine CPUs used by the worker nodes.

**Option C — Incorrect.** Support can assist with quota adjustments, but requesting additional **GKE** quota still targets the wrong resource. The relevant quota belongs to Compute Engine.

**Option D — Technically Possible but Not Best.** Reducing the total provisioned CPU requirement could avoid the limit. However, merely splitting services across clusters does not increase their shared regional quota. Redesigning the application is unnecessary to address this allocation failure.

**Exam Trap**

Identify the quota from the **error’s resource name** , rather than the product named in the command.

Also, node count is not universally equal to CPU count. The actual requirement depends on node machine types and locations; `--num-nodes` specifies nodes per zone. Treat `200.0` as the requirement reported by this particular attempt.

**Foundation Concept**

A managed service can consume another service’s quotas. GKE provisions worker infrastructure using Compute Engine, whose allocation quotas are shared with other applicable resources in the project and region.

**Real-World Connection**

A platform team expands its GKE infrastructure while other Compute Engine VMs operate in the same region. Both consume regional CPU quota, so the team checks aggregate usage before requesting an increase.

**Memory Hook**

GKE nodes consume Compute Engine CPUs → request Compute Engine CPU quota.

**30-Second Exam Takeaway**

For a GKE provisioning failure naming insufficient regional `CPUS`, request the appropriate Compute Engine quota increase. Quota approval permits allocation; it does not guarantee physical resource availability.

**Official References**

  * [GKE — Planning large workloads](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/planning-large-workloads): Explains the Compute Engine quotas consumed and shared by GKE workloads. 

  * [Compute Engine — Allocation quotas](https://docs.cloud.google.com/compute/resource-usage): Defines regional CPU quotas and distinguishes quota from resource availability. 

  * [Google Cloud — View and manage quotas](https://docs.cloud.google.com/docs/quotas/view-manage): Documents requesting quota adjustments through the console. 

  * [Google Cloud CLI — Create a GKE cluster](https://docs.cloud.google.com/sdk/gcloud/reference/container/clusters/create?u): Defines node-count and machine-type settings.

</details>

---

### Exam 1 · Q45

You’re preparing to run an application on Google Kubernetes Engine (GKE). The application supports horizontal scaling, but each replica must keep its own network identity and persistent disk when its Pod is replaced.

Which Kubernetes workload object should you use?

- A. StatefulSet
- B. Deployment
- C. ReplicaSet
- D. ReplicationController

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. StatefulSet

**Correct Answer**

**A. StatefulSet**

**Exam Reasoning Explanation**

Several Kubernetes controllers can scale a workload. The deciding requirement is that each replacement Pod must inherit the identity and storage of the replica it replaces. A StatefulSet maintains that association across Pod replacements. 

**Key Exam Clues**

  * **“Each replica”** makes the requirements specific to individual Pods.

  * **“Its own network identity and persistent disk”** calls for a stable hostname and a dedicated volume claim per replica.

  * **“When its Pod is replaced”** requires both to survive the original Pod’s lifecycle.

**Why This Is Correct**

A StatefulSet assigns each replica an ordinal, which produces predictable Pod names such as `app-0` and `app-1`. A governing headless Service gives each Pod a stable DNS name. Define `volumeClaimTemplates` so that each replica receives its own PersistentVolumeClaim (PVC). With a compatible GKE StorageClass, each claim can be backed by a Compute Engine Persistent Disk. A replacement Pod for the same ordinal can mount the existing volume.

**Why the Other Options Are Not the Best Fit**

**Option B — Different Use Case.** A Deployment manages rollouts and scaling for interchangeable Pods. Its Pods can mount persistent storage, but the controller does not assign a stable identity and dedicated PVC to each replica. 

**Option C — Different Use Case.** A ReplicaSet maintains the desired number of Pods. Its replica count can stay stable even as individual Pods are replaced. It does not preserve a per-replica identity or storage assignment. 

**Option D — Outdated.** A ReplicationController is a legacy controller for maintaining a Pod count. Kubernetes recommends Deployments and ReplicaSets for that replication model. A ReplicationController lacks the identity and storage guarantees required here. 

**Exam Trap**

A stable network identity does not imply a fixed Pod IP. Clients use the stable DNS name, which can resolve to a different IP after replacement. 

**Foundation Concept**

The ordinal identifies a logical replica. Kubernetes uses it to keep the replica’s predictable Pod name and volume claim associated through replacements. 

**Real-World Connection**

If `db-1` fails in a replicated database, its replacement can rejoin its peers using the same DNS name and mount the volume previously used by `db-1`.

**Memory Hook**

**The Pod can change. Its ordinal, DNS name, and volume claim carry over.**

**30-Second Exam Takeaway**

Choose a **StatefulSet** when each replica needs its own durable identity and disk. Configure a headless Service for per-Pod DNS and `volumeClaimTemplates` for per-Pod storage.

**Official References**

  * [Kubernetes — StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)

  * [Google Cloud — GKE persistent volumes and provisioning](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/persistent-volumes)

  * [Kubernetes — ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)

  * [Kubernetes — ReplicationController](https://kubernetes.io/docs/concepts/workloads/controllers/replicationcontroller/)

</details>

---

### Exam 1 · Q47

You’re deploying a single website on App Engine. Visitors must be able to reach it at `http://www.altostrat.com/`.

How should you configure the custom hostname?

- A. Verify ownership of `altostrat.com` in Google Search Console, then point an `A` record for `www` at a single global App Engine IP address.
- B. Verify ownership of `altostrat.com` in Google Search Console, map `www.altostrat.com` in App Engine, and publish the generated `CNAME` record.
- C. Route `www.altostrat.com` to the service in `dispatch.yaml`, then point a `CNAME` record for `www` at the App Engine DNS target.
- D. Route `www.altostrat.com` to the service in `dispatch.yaml`, then point an `A` record for `www` at a single global App Engine IP address.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Verify ownership of `altostrat.com` in Google Search Console, map `www.altostrat.com` in App Engine, and publish the generated `CNAME` record.

**Correct Answer**

**B. Verify ownership of**`**altostrat.com**`**in Google Search Console, map**`**www.altostrat.com**`**in App Engine, and publish the generated**`**CNAME**`**record.**

**Exam Reasoning Explanation**

App Engine needs a custom domain mapping to associate the public hostname with the application. After you verify the parent domain and save the `www` mapping, App Engine displays the DNS record to publish. 

**Key Exam Clues**

  * `**www.altostrat.com**` identifies a subdomain. Verify ownership of `altostrat.com`, then map the `www` hostname.

  * **Single website** fits the default service routing. The scenario gives no reason to override it. 

**Why This Is Correct**

Domain verification establishes ownership, the App Engine mapping registers the hostname, and the `CNAME` directs DNS lookups to the target shown for that mapping. Requests to the mapped hostname go to the `default` service unless a service is explicitly targeted. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** Domain verification is appropriate, but direct App Engine custom domain mappings use shared IP addresses. The documented `www` mapping uses the generated `CNAME` record. 

  * **Option C — Incorrect.** The `CNAME` is appropriate for this subdomain. The `dispatch.yaml` rule only routes incoming requests within the application and leaves the required custom domain mapping missing. 

  * **Option D — Incorrect.** The dispatch rule leaves the hostname unregistered, and the proposed `A` record relies on an assumed single IP address.

**Exam Trap**

A hostname in `dispatch.yaml` can look like a custom domain mapping. App Engine evaluates dispatch rules after a request reaches the application. The custom domain mapping and DNS record are what make that hostname reach the application. 

**Foundation Concept**

Domain verification establishes control of the parent domain. DNS resolves the public hostname. App Engine uses the mapping to associate that hostname with the application and applies service routing to the request. 

**Real-World Connection**

A team can publish the `www` website while keeping the apex domain’s existing DNS records. Verifying ownership of `altostrat.com` and mapping `www.altostrat.com` are separate steps.

**Memory Hook**

Verify the parent domain. Map the hostname. Publish the generated DNS record.

**30-Second Exam Takeaway**

For a `www` hostname served directly by App Engine, verify the parent domain in Google Search Console, add the custom domain mapping, and use the `CNAME` target App Engine displays. Reserve `dispatch.yaml` for service routing overrides. 

**Official References**

  * [App Engine custom domain mappings](https://docs.cloud.google.com/appengine/docs/standard/mapping-custom-domains)

  * [How App Engine routes requests](https://docs.cloud.google.com/appengine/docs/standard/how-requests-are-routed)

  * [App Engine `dispatch.yaml`](https://docs.cloud.google.com/appengine/docs/standard/reference/dispatch-yaml?utm_source=chatgpt.com)[ reference](https://docs.cloud.google.com/appengine/docs/standard/reference/dispatch-yaml)

  * [Professional Cloud Developer exam guide](https://services.google.com/fh/files/misc/professional_cloud_developer_exam_guide_english.pdf)

</details>

---

### Exam 1 · Q50

Your team has inherited a web application running on App Engine. You need to check the deployed application for cross-site scripting (XSS) vulnerabilities and determine whether it serves web libraries with known security flaws.

Which service should you use?

- A. Cloud Debugger
- B. Cloud Armor
- C. Error Reporting
- D. Web Security Scanner

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Web Security Scanner

**Correct Answer**

**D. Web Security Scanner**

**Exam Reasoning Explanation**

The task is to assess a running web application for vulnerabilities. Web Security Scanner, a built-in service in Security Command Center, crawls the deployed App Engine application and generates findings for issues it detects. 

**Key Exam Clues**

  * **Deployed application** calls for testing the running website.

  * **XSS vulnerabilities** calls for checking how the application handles web inputs.

  * **Web libraries with known security flaws** calls for identifying recognized vulnerable library versions.

**Why This Is Correct**

Web Security Scanner follows in-scope links and exercises reachable inputs. It can report `XSS` findings for vulnerable fields and `OUTDATED_LIBRARY` findings when it recognizes a library version with a known vulnerability. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Outdated.** Cloud Debugger was a tool for inspecting application state. Google shut down the managed service in May 2023.

  * **Option B — Different Use Case.** Cloud Armor can filter incoming traffic for XSS patterns. Its web application firewall rules act on requests. The question requires findings about vulnerabilities in the application itself. 

  * **Option C — Different Use Case.** Error Reporting groups application errors for triage. An application can contain an XSS flaw or serve a vulnerable library without generating an application error. 

**Exam Trap**

Both Web Security Scanner and Cloud Armor address XSS. The decision turns on the action requested. Use Web Security Scanner to discover vulnerable application behavior. Use Cloud Armor to filter suspicious traffic. 

**Foundation Concept**

Dynamic web scanning tests a running application through its reachable web pages and inputs. The library check in this question is scoped to recognizable library versions exposed by the website. 

**Real-World Connection**

A team taking ownership of an App Engine site can scan a publicly reachable staging deployment with test data. A finding for a vulnerable jQuery version gives the team a specific dependency to update and retest. 

**Memory Hook**

Web Security Scanner finds weaknesses. Cloud Armor filters requests.

**30-Second Exam Takeaway**

For XSS and known vulnerable web libraries in a running App Engine website, choose **Web Security Scanner**. Look for its findings in Security Command Center.

**Official References**

  * [Web Security Scanner overview and finding types](https://docs.cloud.google.com/security-command-center/docs/concepts-web-security-scanner-overview)

  * [Cloud Armor overview](https://docs.cloud.google.com/armor/docs/cloud-armor-overview)

  * [Cloud Debugger deprecation](https://docs.cloud.google.com/stackdriver/docs/deprecations/debugger-deprecation)

  * [Error Reporting overview](https://docs.cloud.google.com/error-reporting/docs/grouping-errors)

</details>

---

### Exam 1 · Q51

Your application is packaged in a custom Compute Engine boot disk image. Several managed instance groups use that same image, and each group has its own instance template. Every VM in a group needs the same configuration values, but the values differ across groups.

Which built-in Compute Engine feature should you use to supply the values?

- A. Store each deployment’s settings as custom instance metadata in its instance template.
- B. Store each deployment’s settings in a Bigtable table.
- C. Embed each deployment’s settings in the startup script defined in its instance template.
- D. Store each deployment’s settings on a Persistent Disk volume.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Store each deployment’s settings as custom instance metadata in its instance template.

**Correct Answer**

**A. Store each deployment’s settings as custom instance metadata in its instance template.**

**Exam Reasoning Explanation**

Each group already has a template, so define its configuration there as key-value pairs. The templates can reference the same boot disk image while exposing different metadata values to their VMs. 

**Key Exam Clues**

  * **Same image** means the application binaries are shared across deployments.

  * **Each group has its own instance template** gives you a place to define settings at the right scope.

  * **Values differ across groups** points to instance-level metadata supplied by each template.

**Why This Is Correct**

VMs created from a group’s template receive the custom metadata defined in that template. The application or its bootstrap code can read the values from the VM metadata server under `instance/attributes/`. Newly created VMs receive the same settings as other VMs created from that template. 

**Why the Other Options Are Not the Best Fit**

  * **Option B — Violates Requirement.** Bigtable can store key-value data, but the application would need to authenticate to and query a separate service. The question asks for a built-in Compute Engine configuration mechanism. 

  * **Option C — Technically Possible but Not Best.** A startup script can set configuration at boot. Hardcoding values in the script couples each deployment’s settings to executable code. A shared startup script can read values from custom metadata instead. 

  * **Option D — Technically Possible but Not Best.** A disk can hold configuration files, but each deployment would need to populate those files and make them available to its VMs. Template metadata supplies the values directly. 

**Exam Trap**

A startup script is itself supplied through metadata, which makes both template options plausible. Use the script for commands that run at startup and custom metadata keys for the values those commands consume. 

**Foundation Concept**

An instance template references a boot disk image and defines VM properties. The revised question uses **custom boot disk image** for that reusable artifact. A Compute Engine **machine image** is a separate resource that captures VM configuration and data from multiple disks. 

**Real-World Connection**

Staging and production groups can boot the same application image. Their templates can set `environment=staging` and `environment=production` respectively, and a shared startup script can read the value when each VM boots. 

**Memory Hook**

The image carries the application. The template carries the deployment settings.

**30-Second Exam Takeaway**

When multiple managed instance groups share a boot disk image and each already has its own template, put the group-specific settings in custom instance metadata. Read those values from inside the VM through the metadata server. 

**Official References**

  * [Create an instance template and set custom metadata](https://docs.cloud.google.com/sdk/gcloud/reference/compute/instance-templates/create)

  * [View and query VM metadata](https://docs.cloud.google.com/compute/docs/metadata/querying-metadata)

  * [Use startup scripts on Linux VMs](https://docs.cloud.google.com/compute/docs/instances/startup-scripts/linux)

  * [Compute Engine machine images](https://docs.cloud.google.com/compute/docs/machine-images)

</details>

---

### Exam 1 · Q52

You’re adding an image upload feature to a social media application. Each image will be between 2 MB and 1 GB. You want to minimize the infrastructure operations overhead of handling these uploads.

What should you do?

- A. Create a Cloud Storage bucket and a write-enabled service account for each user. Send the corresponding service account credentials to the client for uploads.
- B. Have the application receive the images and store them in the same database that holds user information.
- C. Have the application generate Cloud Storage signed URLs and return them to clients so they can upload images directly to Cloud Storage.
- D. Deploy a web server to receive images, save them in a file store, and update the application to retrieve them from that store.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Have the application generate Cloud Storage signed URLs and return them to clients so they can upload images directly to Cloud Storage.

**Correct Answer**

**C. Have the application generate Cloud Storage signed URLs and return them to clients so they can upload images directly to Cloud Storage.**

**Exam Reasoning Explanation**

The backend authorizes the upload and issues a signed URL. The client sends the image bytes directly to Cloud Storage, which removes the need to operate an upload server that handles large request bodies. 

**Key Exam Clues**

  * **2 MB to 1 GB** makes the path that carries the image bytes an important design decision.

  * **Minimize infrastructure operations overhead** favors direct transfer to a managed storage service.

**Why This Is Correct**

A signed URL grants temporary permission to perform an upload for a specific object. The client can use it without a Google Cloud account or access to the signer’s credentials. Cloud Storage supports objects up to 5 TiB, so the entire stated image size range fits. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Direct uploads help, but provisioning a bucket and service account per user creates ongoing resource and credential management. Sending service account credentials to clients also exposes them to the client environment. 

  * **Option B — Technically Possible but Not Best.** This can work if the database supports objects of that size. The application still handles every upload, and the user database must also absorb image storage and I/O. 

  * **Option D — Technically Possible but Not Best.** A dedicated server can handle uploads, but the team must deploy, scale, and maintain the server and manage its integration with the file store. 

**Exam Trap**

A separate upload server can take load off the main application, but it still leaves the team operating a service that transfers every image. With signed URLs, the backend makes the access decision and Cloud Storage handles the transfer. 

**Foundation Concept**

A signed URL authorizes a particular request against a Cloud Storage resource for a limited time. Anyone who possesses the URL can use it within that scope while it is valid. 

**Real-World Connection**

For an image near 1 GB, the client can use a signed URL to initiate a resumable upload. Cloud Storage returns a session URI the client can use to continue sending data after a network interruption. 

**Memory Hook**

The backend authorizes. The client uploads. Cloud Storage stores.

**30-Second Exam Takeaway**

When users need to upload large files with minimal infrastructure to operate, give clients time-limited authorization to upload directly to Cloud Storage. Resumable uploads let clients continue large transfers after a connection drops. 

**Official References**

  * [Cloud Storage signed URLs](https://docs.cloud.google.com/storage/docs/access-control/signed-urls)

  * [Cloud Storage resumable uploads](https://docs.cloud.google.com/storage/docs/resumable-uploads)

  * [Cloud Storage quotas and limits](https://docs.cloud.google.com/storage/quotas)

  * [Best practices for managing service account keys](https://docs.cloud.google.com/iam/docs/best-practices-for-managing-service-account-keys)

</details>

---

### Exam 1 · Q58

Your `production` service runs in the App Engine standard environment with these settings in `app.yaml`:
    
          1. service: production
      2. instance_class: B1

You want this service version to scale with demand up to a maximum of five instances. Which block should you add to `app.yaml`?

- A.
      
            1. manual_scaling:
        2.   instances: 5
        3.   min_pending_latency: 30ms
- B.
      
            1. basic_scaling:
        2.   max_instances: 5
        3.   idle_timeout: 10m
- C.
      
            1. manual_scaling:
        2.   max_instances: 5
        3.   idle_timeout: 10m
- D.
      
            1. basic_scaling:
        2.   instances: 5
        3.   min_pending_latency: 30ms

<details><summary>Answer &amp; explanation</summary>

**Correct:** B.

**Correct Answer**

**B.**
    
          1.  basic_scaling:
      2.   max_instances: 5
      3.   idle_timeout: 10m

**Exam Reasoning Explanation**

`B1` supports basic and manual scaling. The requirement is a ceiling of five instances with the ability to run fewer as demand falls. Basic scaling provides that ceiling through `max_instances`. 

**Key Exam Clues**

  * `**instance_class: B1**` narrows the choice to basic or manual scaling.

  * **Scale with demand up to a maximum of five** calls for a cap on a variable instance count.

**Why This Is Correct**

`basic_scaling.max_instances: 5` caps the number of instances for this service version. The optional `idle_timeout: 10m` tells App Engine to shut down an instance after 10 minutes of inactivity. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** Manual scaling uses `instances: 5` for a fixed count. `min_pending_latency` belongs under `automatic_scaling`. 

  * **Option C — Incorrect.** Both fields are valid under `basic_scaling`. The `manual_scaling` block expects `instances`. 

  * **Option D — Incorrect.** Basic scaling requires `max_instances`. The `instances` and `min_pending_latency` fields belong to manual and automatic scaling, respectively. 

**Exam Trap**

“Up to five” describes a ceiling. Setting `manual_scaling.instances: 5` targets five running instances regardless of demand. 

**Foundation Concept**

App Engine applies this scaling configuration per service version. If two versions of `production` serve traffic simultaneously, each version has its own instance limit.

**Real-World Connection**

During a traffic burst, App Engine can start additional instances up to the cap. When traffic drops, instances that receive no requests for 10 minutes can shut down. 

**Memory Hook**

Basic scaling sets a maximum. Manual scaling sets a count.

**30-Second Exam Takeaway**

For a `B1` service version that should scale on demand up to five instances, set `basic_scaling.max_instances: 5`. Set `idle_timeout` under the same block to control when idle instances shut down. 

**Official References**

  * [App Engine standard `app.yaml`](https://docs.cloud.google.com/appengine/docs/standard/reference/app-yaml?utm_source=chatgpt.com)[ reference](https://docs.cloud.google.com/appengine/docs/standard/reference/app-yaml)

  * [How App Engine instances are managed](https://docs.cloud.google.com/appengine/docs/standard/how-instances-are-managed)

  * [App Engine standard instance classes](https://docs.cloud.google.com/appengine/docs/standard/overview)

</details>

---

### Exam 1 · Q59

Your application runs in a zonal Compute Engine managed instance group with an application health check configured. You’re rolling out a new instance template. To control costs, the rollout must stay at or below the group’s target VM count. After replacing a VM, the rollout should proceed only when the replacement passes its health check.

Which rolling update settings should you use?

- A. Set `maxHealthy` to `1` and `maxUnhealthy` to `0`.
- B. Set `maxSurge` to `1` and `maxUnavailable` to `0`.
- C. Set `maxHealthy` to `0` and `maxUnhealthy` to `1`.
- D. Set `maxSurge` to `0` and `maxUnavailable` to `1`.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Set `maxSurge` to `0` and `maxUnavailable` to `1`.

**Correct Answer**

**D. Set**`**maxSurge**`**to**`**0**`**and**`**maxUnavailable**`**to**`**1**`**.**

**Exam Reasoning Explanation**

The rollout needs room to take one VM out of service before creating its replacement. That allows the group to update one VM at a time without adding temporary capacity above its target size. 

**Key Exam Clues**

  * **At or below the group’s target VM count** calls for `maxSurge: 0`.

  * **After replacing a VM** calls for an unavailability budget of one.

  * **Passes its health check** means the replacement must report healthy before the updater counts it as available. 

**Why This Is Correct**

With zero surge, the updater makes room by removing an old VM before creating its replacement. That replacement uses the single unavailable slot until it is `RUNNING` and its health check has reported `HEALTHY`. Once the slot is free, the updater can proceed to the next VM. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** `maxHealthy` and `maxUnhealthy` are unsupported update policy fields. Use `maxSurge` to control temporary capacity. 

  * **Option B — Violates Requirement.** This policy keeps existing capacity available while a replacement starts, but `maxSurge: 1` permits an extra VM above the target size. 

  * **Option C — Incorrect.** `maxUnhealthy` is unsupported. The supported `maxUnavailable` field counts VMs that are unavailable, including replacements that are still starting.

**Exam Trap**

A VM can be `RUNNING` while its application is still starting. The configured group health check makes application health part of the updater’s availability decision. 

**Foundation Concept**

The unavailability budget includes VMs unavailable for other reasons. If a VM is already unavailable, it can consume the only slot and delay the rollout. 

**Real-World Connection**

In a healthy six-VM group, the rollout can temporarily leave five VMs available while one replacement starts. If the replacement fails its health check, it continues to consume the unavailable slot, preventing the updater from taking another VM out of service. 

**Memory Hook**

Zero surge keeps the VM count under the cap. One unavailable slot makes replacements sequential.

**30-Second Exam Takeaway**

For a zonal managed instance group, use `maxSurge: 0` and `maxUnavailable: 1` to replace VMs one at a time without exceeding the target size. Configure an application health check on the group to gate the rollout on replacement health. 

**Official References**

  * [Automatically apply VM configuration updates in a managed instance group](https://docs.cloud.google.com/compute/docs/instance-groups/rolling-out-updates-to-managed-instance-groups)

  * [Compute Engine instance group manager update policy](https://docs.cloud.google.com/compute/docs/reference/rest/v1/instanceGroupManagers)

  * [Google Cloud CLI rolling update reference](https://docs.cloud.google.com/sdk/gcloud/reference/compute/instance-groups/managed/rolling-action/start-update)

</details>

---

### Exam 2 · Q12

Your team deploys the same application code to Compute Engine VMs in four separate Google Cloud projects, one each for development, QA, staging, and production. During deployment, each VM must receive the configuration for its environment. You want to minimize setup steps. What should you do?

- A. Set a custom `environment` metadata key at the project level in each project. Have the deployment tool read that key from the VM’s metadata server and apply the matching configuration.
- B. Set a custom `environment` metadata key on each VM when you create it. Have the deployment tool read the VM-level key and apply the matching configuration.
- C. Use `gcloud` to attach a startup script when you create each VM. Have the script infer the environment from the project name and apply the matching configuration.
- D. Run a deployment tool on a dedicated VM in each project. Configure a deployment job to retrieve the environment’s configuration file from version control and apply it to the target VMs.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Set a custom `environment` metadata key at the project level in each project. Have the deployment tool read that key from the VM’s metadata server and apply the matching configuration.

**Correct Answer**

**A. Set a custom**`**environment**`**metadata key at the project level in each project. Have the deployment tool read that key from the VM’s metadata server and apply the matching configuration.**

**Exam Reasoning Explanation**

Each project represents one environment, so every VM in that project needs the same environment selector. Project metadata lets you define the value once and make it available to all VMs in the project. 

**Key Exam Clues**

  * **One project per environment** makes the project the right scope for the shared value.

  * **Same application code** lets the deployment tool reuse the same configuration-selection logic.

  * **Fewest setup steps** favors configuring the selector once per project.

**Why This Is Correct**

The deployment step running inside each VM reads `project/attributes/environment` from the metadata server. It uses the returned value to select the configuration for that environment. Newly created VMs can read the same project-level key. 

**Why the Other Options Are Not the Best Fit**

  * **Option B — Technically Possible but Not Best.** Instance metadata works for values that vary by VM. Here, it requires setting the same value on every VM at creation. 

  * **Option C — Technically Possible but Not Best.** A startup script can configure the application, but inferring the environment from the project name makes deployment depend on a naming convention. An explicit metadata value gives the deployment tool the selector directly. 

  * **Option D — Technically Possible but Not Best.** This adds a deployment-tool VM and a repository-backed job in each project. The existing deployment tool can select the configuration using a project metadata key. 

**Exam Trap**

The VM’s metadata server exposes both scopes. Read project-level custom keys under `project/attributes/` and VM-level custom keys under `instance/attributes/`. 

**Foundation Concept**

Match the scope of a configuration value to the resources that share it. Project metadata applies across the project, while instance metadata applies to one VM. 

**Real-World Connection**

Set `environment=staging` in the staging project. When a replacement VM is deployed, its deployment step reads that value and selects the staging configuration. 

**Memory Hook**

One environment per project, one project-level `environment` value.

**30-Second Exam Takeaway**

When all VMs in a project need the same environment selector, set it once in project metadata and read it during deployment. Instance metadata is appropriate when the value varies by VM. 

**Official References**

  * [Compute Engine metadata scopes](https://docs.cloud.google.com/compute/docs/metadata/overview)

  * [Set and remove custom metadata](https://docs.cloud.google.com/compute/docs/metadata/setting-custom-metadata)

  * [View and query VM metadata](https://docs.cloud.google.com/compute/docs/metadata/querying-metadata)

  * [Use startup scripts on Linux VMs](https://docs.cloud.google.com/compute/docs/instances/startup-scripts/linux)

</details>

---

### Exam 2 · Q14

An ecommerce application stores customer, order, and inventory data in relational tables in Spanner. During a load test, adding compute capacity produces little improvement in order insert throughput. Which implementation choice is the most likely cause?

- A. Storing arbitrary-precision numeric values as `STRING` columns.
- B. Using version 1 UUIDs as order primary keys, with new key values sorting in increasing order.
- C. Using `INT64` columns for values that fit within a 32-bit integer.
- D. Using parameterized `LIKE` predicates for prefix searches instead of `STARTS_WITH`.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Using version 1 UUIDs as order primary keys, with new key values sorting in increasing order.

**Correct Answer**

**B. Using version 1 UUIDs as order primary keys, with new key values sorting in increasing order.**

**Exam Reasoning Explanation**

Spanner stores rows in primary-key order. When new order IDs sort in increasing order, inserts concentrate at the end of the key space. The server handling that range can become a bottleneck even when the instance has more compute capacity available. 

**Key Exam Clues**

  * **Order insert throughput** points to the write path.

  * **Adding capacity yields little improvement** suggests the workload may be concentrated in one key range.

  * **New keys sort in increasing order** explains where those inserts land.

**Why This Is Correct**

Spanner distributes work across _splits_ , which are ranges of rows ordered by key. As an increasing key range grows and splits, new inserts can keep concentrating on the newest split. Google recommends random version 4 UUIDs to distribute inserts across the key space. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** Storing numbers as `STRING` affects numeric comparisons and calculations. It gives no indication that new orders are landing in a single primary-key range. 

  * **Option C — Incorrect.** `INT64` is Spanner’s GoogleSQL integer type. The scaling issue depends on how primary-key values are distributed, regardless of whether individual values fit within 32 bits. 

  * **Option D — Technically Possible but Not Best.** A parameterized `LIKE` predicate can make prefix reads inefficient. `STARTS_WITH` can help optimize those reads when the column is indexed. The load test is measuring order inserts. 

**Exam Trap**

A UUID guarantees neither random ordering nor even write distribution. Check how newly generated IDs sort in the actual primary key. 

**Foundation Concept**

Spanner’s ability to scale writes depends on distributing them across key ranges. The first part of a primary key determines where rows begin to cluster in that ordering. 

**Real-World Connection**

A GoogleSQL `Orders` table can use a `UUID` primary-key column with `NEW_UUID()` as its default and store `CreatedAt` separately. This preserves the order timestamp while generating a random order ID. 

**Memory Hook**

Increasing keys send new writes to the same end of the table.

**30-Second Exam Takeaway**

When Spanner insert throughput stalls as you add capacity, check whether the leading primary-key value increases with each write. Random version 4 UUIDs help spread new writes across key ranges. 

**Official References**

  * [Spanner schema design best practices](https://docs.cloud.google.com/spanner/docs/schema-design)

  * [Spanner SQL best practices](https://docs.cloud.google.com/spanner/docs/sql-best-practices)

  * [Spanner GoogleSQL data types](https://docs.cloud.google.com/spanner/docs/reference/standard-sql/data-types)

</details>

---

### Exam 2 · Q18

You’re migrating an Apache, MySQL, and PHP application from a single machine to Google Kubernetes Engine (GKE). You want Kubernetes to route traffic only to components that are ready and to restart containers that become unresponsive.

How should you containerize the application?

- A. Package the entire stack in one container and use a Bash entrypoint to launch each component as a background process.
- B. Package each component in a separate container and use a custom script to coordinate startup.
- C. Package the entire stack in one container and use a process supervisor to manage the components.
- D. Package each independently running component in a separate container and configure Kubernetes readiness and liveness probes.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Package each independently running component in a separate container and configure Kubernetes readiness and liveness probes.

**Correct Answer**

**D. Package each independently running component in a separate container and configure Kubernetes readiness and liveness probes.**

**Exam Reasoning Explanation**

Separating the components lets Kubernetes check their health individually. Readiness determines whether a Pod should receive Service traffic. Liveness lets the kubelet detect a stuck container and restart it according to its restart policy.

**Key Exam Clues**

  * **Apache, MySQL, and PHP** identifies components with distinct responsibilities.

  * **Route traffic only to components that are ready** points to readiness probes.

  * **Restart containers that become unresponsive** points to liveness probes.

**Why This Is Correct**

A failed readiness probe marks the Pod unready and takes it out of traffic from matching Services. When liveness failures reach the configured threshold, the kubelet terminates the affected container so it can restart. Google recommends configuring both probes to reflect the application’s actual behavior.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Bash can launch multiple processes, but the entrypoint then has to supervise them and handle their exits. Launching them in the background provides no ongoing readiness signal to Kubernetes. 

  * **Option B — Technically Possible but Not Best.** Separate containers are appropriate. A startup script coordinates launch, while probes give Kubernetes health information throughout the workload’s lifecycle. 

  * **Option C — Technically Possible but Not Best.** A supervisor can manage child processes, but the stack shares a container lifecycle. Separate containers let Kubernetes apply health checks and restart the affected container individually.

**Exam Trap**

A process can be running while the application is still initializing or unable to make progress. Readiness checks whether it can serve requests, and liveness checks whether it needs a restart.

**Foundation Concept**

Separate containers can share a Pod when they are tightly coupled and need shared networking or storage. Kubernetes schedules the Pod and runs probes against its individual containers.

**Real-World Connection**

Give the web tier a readiness check that succeeds after its local initialization finishes. Use a lightweight liveness check to detect a stuck web process, so a temporary MySQL outage does not trigger unnecessary web container restarts. 

**Memory Hook**

Readiness controls traffic. Liveness controls recovery.

**30-Second Exam Takeaway**

Package independently running services in separate containers. Use readiness probes to keep unready Pods out of Service traffic and liveness probes to recover containers that have stopped making progress. 

**Official References**

  * [Google Cloud GKE workload best practices](https://docs.cloud.google.com/architecture/best-practices-for-running-cost-effective-kubernetes-applications-on-gke)

  * [Kubernetes liveness, readiness, and startup probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/)

  * [Kubernetes Pods and multi-container workloads](https://kubernetes.io/docs/concepts/workloads/pods/)

  * [Docker guidance on separating services into containers](https://docs.docker.com/engine/containers/multi-service_container/)

</details>

---

### Exam 2 · Q34

You migrated a monolithic application to Google Cloud by splitting it into microservices. One microservice runs as a Cloud Run function. You are introducing a breaking change to its API. Existing clients must continue using the original API, while new clients must be able to use the revised API.

Which deployment approach should you use?

- A. Keep the existing function and deploy a separate function for the new API. Configure Cloud Endpoints to expose both API versions and route each version to its corresponding function.
- B. Update and redeploy the existing function to handle both API versions. Select the implementation to invoke from a version identifier in each request.
- C. Keep the existing function and deploy a separate function for the new API. Use a load balancer to distribute incoming requests across the two functions.
- D. Keep the existing function and deploy a separate function containing only the changed API. Rely on Cloud Run functions to route requests to the appropriate function automatically.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Keep the existing function and deploy a separate function for the new API. Configure Cloud Endpoints to expose both API versions and route each version to its corresponding function.

**Correct Answer**

**A. Keep the existing function and deploy a separate function for the new API. Configure Cloud Endpoints to expose both API versions and route each version to its corresponding function.**

**Exam Reasoning Explanation**

A breaking API change requires clients to reach the implementation that matches their API contract. Running both functions preserves the original behavior. Cloud Endpoints uses explicit versioned routes so each caller reaches the intended implementation.

**Key Exam Clues**

  * **“Breaking change”** calls for a new major API version.

  * **“Existing clients must continue using the original API”** requires preserving the original request and response contract.

  * **“New clients must be able to use the revised API”** requires serving both versions concurrently.

**Why This Is Correct**

Cloud Endpoints uses Extensible Service Proxy V2 (ESPv2) as a gateway for HTTP Cloud Run functions. Its OpenAPI configuration can map versioned operations, such as `/v1/orders` and `/v2/orders`, to separate function backends. Each version can then be deployed and rolled back independently.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Technically Possible but Not Best.** A single function can implement both contracts, provided it also preserves behavior for existing requests that omit a version identifier. This requires modifying and redeploying the existing function and ties both versions to the same release.

  * **Option C — Incorrect.** Distributing requests across the functions can send a caller to an incompatible backend. An Application Load Balancer can route by versioned paths with explicit URL rules, but this option specifies only traffic distribution.

  * **Option D — Incorrect.** Deploying a second function creates another backend. Cloud Run functions needs explicit routing configuration to dispatch API requests by version.

**Exam Trap**

Traffic splitting controls how much traffic each backend receives. API version routing sends each request to the backend that implements the contract the caller selected.

**Foundation Concept**

A major API version identifies a client-facing contract. A function deployment supplies the implementation. A gateway can map each contract to its own deployment.

**Real-World Connection**

A checkout team keeps its original order endpoint available for older mobile apps. New app releases call `/v2/orders`, which Cloud Endpoints routes to a separate function with the revised response schema.

**Memory Hook**

A breaking change gets a new major version and an explicit route.

**30-Second Exam Takeaway**

When old and new clients need incompatible API contracts at the same time, serve both major versions concurrently. Map each versioned route to the backend that implements it.

**Official References**

  * [Google Cloud — Versioning an API with Cloud Endpoints ](https://docs.cloud.google.com/endpoints/docs/openapi/versioning-an-api)

  * [Google Cloud — Set up Endpoints OpenAPI for Cloud Run functions with ESPv2 ](https://docs.cloud.google.com/endpoints/docs/openapi/set-up-cloud-functions-espv2)

  * [Google Cloud — Use URL maps with Application Load Balancers ](https://docs.cloud.google.com/load-balancing/docs/url-map)

</details>

---

### Exam 2 · Q36

You are building a news application that lets readers view and submit comments on articles. The application will store its data in Firestore. You cannot predict how many articles will be published or how many comments each article will receive.

Which schema should you use?

- A. Store each comment as a separate document and append its document ID to an array on the author’s user profile.
- B. Embed each comment in an array field on the corresponding article document.
- C. Store each comment as a separate document and append its document ID to an array on the corresponding article document.
- D. Store each comment as a separate document in a subcollection under the corresponding article document.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Store each comment as a separate document in a subcollection under the corresponding article document.

**Correct Answer**

**D. Store each comment as a separate document in a subcollection under the corresponding article document.**

**Exam Reasoning Explanation**

The application reads comments by article, and each article can accumulate an unpredictable number of comments. A subcollection preserves that relationship and lets the application query the comments directly. Adding comments leaves the article document’s size unchanged.

**Key Exam Clues**

  * **“View and submit comments on articles”** identifies the article as the starting point for comment reads and writes.

  * **“Cannot predict how many comments each article will receive”** favors a collection of independently stored documents over a growing field in one document.

**Why This Is Correct**

Store articles in a top-level `articles` collection and write each comment to `articles/{articleId}/comments/{commentId}`. Firestore stores the comments as individual documents, so they do not count toward the parent article’s 1 MiB document limit. The app can order, limit, and paginate queries against an article’s `comments` subcollection.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** The profile array organizes comments by author, so it offers no direct way to retrieve all comments for an article. A prolific author’s ID array also grows toward the profile document’s size limit.

  * **Option B — Technically Possible but Not Best.** An embedded array can suit a small, bounded list. Here, every comment increases the size of the article document and consumes part of its 1 MiB limit.

  * **Option C — Technically Possible but Not Best.** Separate comment documents keep the comment bodies out of the article, but the ID array still grows with every comment. Displaying the comments also requires fetching the documents referenced by the array.

**Exam Trap**

Replacing full comments with document IDs slows the growth of the parent document. Each additional ID still consumes space in that document.

**Foundation Concept**

In Firestore, an array is a field within a document. A subcollection holds independently stored and queryable documents under a parent path.

**Real-World Connection**

An article page queries its `comments` subcollection for the latest 20 comments ordered by timestamp. When the reader selects **Load more** , the app starts the next query after the last comment it displayed.

**Memory Hook**

A growing child list belongs in a subcollection.

**30-Second Exam Takeaway**

When a parent can accumulate an unpredictable number of child records and the app reads them by parent, use a subcollection. This keeps the parent document’s size stable and lets the app query the child records in pages.

**Official References**

  * [**Firebase — Choose a Firestore data structure**](https://firebase.google.com/docs/firestore/manage-data/structure-data)

  * [Google Cloud — Firestore quotas and limits ](https://docs.cloud.google.com/firestore/quotas)

  * [Firebase — Paginate data with query cursors ](https://firebase.google.com/docs/firestore/query-data/query-cursors)

</details>

---

### Exam 2 · Q38

Your team is deploying a new stateless service to Google Kubernetes Engine (GKE). Only workloads in the same cluster will call the service. It must adjust capacity quickly as request load changes.

Which autoscaling and Service configuration should you use?

- A. Configure a Vertical Pod Autoscaler for the workload and expose it through a `ClusterIP` Service.
- B. Configure a Horizontal Pod Autoscaler for the workload and expose it through a `ClusterIP` Service.
- C. Configure a Vertical Pod Autoscaler for the workload and expose it through a `NodePort` Service.
- D. Configure a Horizontal Pod Autoscaler for the workload and expose it through a `NodePort` Service.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Configure a Horizontal Pod Autoscaler for the workload and expose it through a `ClusterIP` Service.

**Correct Answer**

**B. Configure a Horizontal Pod Autoscaler for the workload and expose it through a**`**ClusterIP**`**Service.**

**Exam Reasoning Explanation**

The two requirements call for separate decisions. A stateless workload can handle rising demand by adding Pod replicas so more requests can be processed in parallel. A `ClusterIP` Service gives callers inside the cluster a stable endpoint as those replicas change.

**Key Exam Clues**

  * **“Stateless service”** means requests can be distributed across interchangeable replicas.

  * **“Adjust capacity quickly as request load changes”** points to metric-driven replica scaling.

  * **“Only workloads in the same cluster”** calls for a cluster-internal Service endpoint.

**Why This Is Correct**

The Horizontal Pod Autoscaler adjusts the replica count based on metrics such as CPU utilization or a suitable application metric. As new Pods become ready, the `ClusterIP` Service can route traffic to them through the same internal endpoint.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** `ClusterIP` meets the access requirement, but the Vertical Pod Autoscaler adjusts CPU and memory resources for individual Pods. It does not add replicas to handle a traffic spike.

  * **Option C — Violates Requirement.** Vertical autoscaling adjusts per-Pod resources, while `NodePort` adds an endpoint on node IP addresses. Clients outside the cluster can use that endpoint if network controls allow access.

  * **Option D — Violates Requirement.** Horizontal autoscaling meets the scaling requirement, but `NodePort` adds node-level exposure that the service does not need.

**Exam Trap**

A `NodePort` Service also gets a cluster IP, so internal clients can use it. The deciding detail is the additional port on the nodes, which creates another path to the service.

**Foundation Concept**

Horizontal autoscaling changes how many Pods run. Vertical autoscaling changes the resources allocated to each Pod. The Service type controls how clients reach those Pods.

**Real-World Connection**

An internal pricing service starts with two replicas. When CPU utilization rises, the Horizontal Pod Autoscaler adds replicas. Checkout continues to call the same internal Service DNS name as the new Pods become ready.

**Memory Hook**

Scale replica count with HPA. Keep the Service endpoint internal with `ClusterIP`.

**30-Second Exam Takeaway**

For a stateless GKE service that needs to respond to changing demand and serve only in-cluster callers, pair a Horizontal Pod Autoscaler with a `ClusterIP` Service. Actual scale-up time depends on metric collection, available capacity, and how quickly new Pods become ready.

**Official References**

  * [Google Cloud — Horizontal Pod autoscaling ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/horizontalpodautoscaler)

  * [Google Cloud — Vertical Pod autoscaling ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/verticalpodautoscaler)

  * [Kubernetes — Service types ](https://kubernetes.io/docs/concepts/services-networking/service/)

</details>

---

### Exam 2 · Q45

You have containerized a legacy application for deployment to Google Kubernetes Engine (GKE). Its configuration files remain on an existing NFS share. The application must retrieve those files before it starts accepting requests.

What should you do?

- A. Configure a startup script on the GKE nodes to mount the NFS share. Copy the files from the node into the container, then start the service with an `ENTRYPOINT` script.
- B. Run `gcloud storage cp` inside the container at startup to retrieve the configuration files, then start the service with an `ENTRYPOINT` script.
- C. Mount the NFS share in the Pod through a `PersistentVolumeClaim`. Use an `ENTRYPOINT` script to read the configuration from the mounted volume before starting the service.
- D. Use Dockerfile `COPY` to include the configuration in the image. Use an `ENTRYPOINT` script to verify the bundled files before starting the service.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Mount the NFS share in the Pod through a `PersistentVolumeClaim`. Use an `ENTRYPOINT` script to read the configuration from the mounted volume before starting the service.

**Correct Answer**

**C. Mount the NFS share in the Pod through a**`**PersistentVolumeClaim**`**. Use an**`**ENTRYPOINT**`**script to read the configuration from the mounted volume before starting the service.**

**Exam Reasoning Explanation**

The configuration lives on an existing network file share, and the application needs it at runtime. A Pod volume gives the container access to that share. The startup script controls when the service begins listening for requests.

**Key Exam Clues**

  * **“Existing NFS share”** identifies the storage backend the Pod must mount.

  * **“Configuration files remain”** means the image should retrieve the configuration at runtime.

  * **“Before it starts accepting requests”** means the startup script must make successful configuration loading a prerequisite for launching the service.

**Why This Is Correct**

Define a `PersistentVolume` that points to the existing NFS server and export, bind a `PersistentVolumeClaim` to it, and mount the claim in the Pod. The `ENTRYPOINT` script reads and validates the required files. It launches the service only after that succeeds.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** GKE reserves the `startup-script` node metadata key. A host-level mount would also require a separate mechanism to expose the files to the container and would tie the deployment to node setup.

  * **Option B — Different Use Case.** `gcloud storage cp` transfers Cloud Storage objects. The source in this scenario is an NFS export, so this approach would require changing where the configuration is stored.

  * **Option D — Violates Requirement.** Dockerfile `COPY` embeds the files at build time. Verifying those bundled files at startup only checks the image’s snapshot and leaves the current NFS configuration unread.

**Exam Trap**

A `PersistentVolumeClaim` gives the Pod access to a volume. The `ENTRYPOINT` script still needs to confirm that the required files can be read before launching the service.

**Foundation Concept**

The `PersistentVolume` describes the storage, the `PersistentVolumeClaim` binds the workload to it, and the container’s volume mount exposes the files at a path the application can read.

**Real-World Connection**

A legacy reporting service mounts its NFS configuration read-only. If the required settings file is missing or invalid, the startup script exits and the server never opens its listening port.

**Memory Hook**

Mount the share, validate the configuration, then start the server.

**30-Second Exam Takeaway**

For configuration stored on an existing NFS share, mount it in the GKE Pod through a `PersistentVolume` and `PersistentVolumeClaim`. Make successful configuration loading a condition for starting the service.

**Official References**

  * [Kubernetes — Volume types, including NFS and PersistentVolumeClaim ](https://kubernetes.io/docs/reference/storage/volume-types/)

  * [Docker — Dockerfile reference for COPY and ENTRYPOINT ](https://docs.docker.com/reference/dockerfile/)

  * [Google Cloud — Transition from gsutil to gcloud storage ](https://docs.cloud.google.com/storage/docs/gsutil-transition-to-gcloud)

  * [**Google Cloud — GKE NodeConfig and reserved metadata keys**](https://docs.cloud.google.com/kubernetes-engine/docs/reference/rest/v1/NodeConfig)

</details>

---

### Exam 2 · Q52

An HTTP Cloud Run function receives user activity metrics through `POST` requests at `https://fn.example.com`. The desktop and mobile web experiences are served from `https://www.example.com`. A legacy constraint requires the function to stay on its separate hostname.

Which response header should the function return to allow cross-origin access from only the web application’s origin under CORS?

- A. `Access-Control-Allow-Origin: https://www.example.com`
- B. `Access-Control-Allow-Origin: *`
- C. `Access-Control-Allow-Origin: https://*.example.com`
- D. `Access-Control-Allow-Origin: https://fn.example.com`

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. `Access-Control-Allow-Origin: https://www.example.com`

**Correct Answer**

**A.**`**Access-Control-Allow-Origin: https://www.example.com**`

**Exam Reasoning Explanation**

The page running the client code determines the request’s origin. Here, that page is served from `https://www.example.com`. The function’s response must allow that exact origin.

**Key Exam Clues**

  * **“Separate hostname”** makes this a cross-origin request, even though both hosts are under `example.com`.

  * **“Only the web application’s origin”** calls for one explicit origin.

  * **“Response header”** points to `Access-Control-Allow-Origin`, which the function returns.

**Why This Is Correct**

The browser compares the response’s `Access-Control-Allow-Origin` value with the request’s origin. If the browser preflights the `POST`, return the same allowed origin in the `OPTIONS` response and allow `POST` and any required request headers there.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Violates Requirement.** The standalone `*` allows any origin for requests without credentials.

  * **Option C — Incorrect.** CORS accepts a single explicit origin or the standalone wildcard for this use case. It does not interpret `https://*.example.com` as a subdomain pattern.

  * **Option D — Incorrect.** `https://fn.example.com` identifies the destination. The request originates from `https://www.example.com`, so the browser’s origin check fails.

**Exam Trap**

CORS governs browser behavior. Some cross-origin `POST` requests can still reach the function, and native mobile HTTP clients can make requests independently of CORS. Enforce who can submit metrics with server-side authentication and authorization.

**Foundation Concept**

An origin consists of the scheme, hostname, and port. Two HTTPS URLs with different hostnames are different origins.

**Real-World Connection**

The analytics page sends a JSON `POST` to the function. The function permits the website’s origin in its preflight response, then validates the caller’s credentials before accepting the metrics.

**Memory Hook**

Allow the origin of the page that makes the call.

**30-Second Exam Takeaway**

Set `Access-Control-Allow-Origin` to the calling page’s exact origin. Handle preflight when required and enforce submission permissions on the server.

**Official References**

  * [Google Cloud — Handle CORS in Cloud Run functions ](https://docs.cloud.google.com/run/docs/write-functions)

  * [WHATWG — Fetch Standard and CORS checks ](https://fetch.spec.whatwg.org/)

  * [MDN — Cross-Origin Resource Sharing and preflight requests ](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)

  * [**Google Cloud — Professional Cloud Developer Exam Guide, Objective 3.1**](https://services.google.com/fh/files/misc/professional_cloud_developer_exam_guide_english.pdf)

</details>

---

### Exam 3 · Q18

A stateless, distributed service runs as a Deployment on Google Kubernetes Engine (GKE). You need to adjust the number of Pods automatically as demand changes. Load tests show that CPU utilization rises with request volume, and the containers already define CPU requests. The release is in two weeks, so you want to make as few changes as possible. What should you do?

- A. Configure a Horizontal Pod Autoscaler to scale on a custom application metric.
- B. Configure a Vertical Pod Autoscaler to adjust Pod CPU requests based on observed CPU usage.
- C. Configure a Vertical Pod Autoscaler to scale on a custom application metric.
- D. Configure a Horizontal Pod Autoscaler to scale on average CPU utilization.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Configure a Horizontal Pod Autoscaler to scale on average CPU utilization.

**Correct Answer**

**D. Configure a Horizontal Pod Autoscaler to scale on average CPU utilization.**

**Exam Reasoning Explanation**

The service needs more or fewer replicas as demand changes. The Horizontal Pod Autoscaler (HPA) adjusts the Deployment’s replica count, and the existing CPU metric already tracks demand well enough for this release.

**Key Exam Clues**

  * **“Adjust the number of Pods”** points directly to horizontal scaling.

  * **“CPU utilization rises with request volume”** makes CPU a suitable scaling signal.

  * **“The containers already define CPU requests”** means the HPA can calculate CPU utilization against those requests.

  * **“Make as few changes as possible”** favors a built-in metric that requires no new application instrumentation.

**Why This Is Correct**

Set a target average CPU utilization and minimum and maximum replica counts on the HPA. It measures CPU usage relative to the containers’ CPU requests and uses the average across Pods to determine the desired replica count. The application code can stay as it is.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** An HPA can scale on a custom metric such as requests per second. That metric must be collected and made available to the HPA, adding setup when CPU already tracks demand.

  * **Option B — Different Use Case.** The Vertical Pod Autoscaler (VPA) uses observed resource consumption to right-size CPU and memory requests per Pod. The Deployment needs its replica count to change.

  * **Option C — Incorrect.** The VPA right-sizes Pod resources based on resource usage. Scaling the replica count from a custom application metric is an HPA capability.

**Exam Trap**

Both autoscalers use resource measurements. Check what the question asks you to change. HPA changes the replica count. VPA changes how much CPU or memory each Pod requests.

**Foundation Concept**

An HPA CPU target of 70% means 70% of the requested CPU on average across the target Pods. The CPU request provides the baseline for that calculation.

**Real-World Connection**

Add an HPA to the existing Deployment and repeat the load test. Check that replicas increase as CPU rises, then return toward the configured minimum as traffic subsides.

**Memory Hook**

HPA adds Pods. VPA right-sizes Pods.

**30-Second Exam Takeaway**

Choose an HPA when a stateless GKE Deployment needs to scale its replica count. Use average CPU utilization when it tracks demand and CPU requests are already configured.

**Official References**

  * [Google Cloud — HPA metrics and CPU request requirements. ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/horizontalpodautoscaler)

  * [**Google Cloud — Configure an HPA with a CPU utilization target.**](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/horizontal-pod-autoscaling)

  * [**Google Cloud — Vertical Pod autoscaling and resource right-sizing.**](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/verticalpodautoscaler)

  * [Google Cloud — Set up custom metrics for Pod autoscaling. ](https://docs.cloud.google.com/kubernetes-engine/docs/tutorials/autoscaling-metrics)

</details>

---

### Exam 3 · Q41

Your team uses Cloud Build to validate Java code, deploy Cloud Run functions, and run integration and service tests. The code validation step passes, but `gcloud functions deploy --gen2` returns `PERMISSION_DENIED` when updating an existing function. The integration tests have yet to start. What should you check first?

- A. Verify that the function’s maximum instance count is high enough.
- B. Retry the integration and service tests using truncated exponential backoff.
- C. Verify that the service account executing the build has the Cloud Functions Developer role in the project hosting the function.
- D. Verify that the Cloud Build trigger supplies the intended build parameters.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Verify that the service account executing the build has the Cloud Functions Developer role in the project hosting the function.

**Correct Answer**

**C. Verify that the service account executing the build has the Cloud Functions Developer role in the project hosting the function.**

**Exam Reasoning Explanation**

Cloud Build reached the deployment step, and the API denied the update. Check the permissions of the service account that runs the build because that identity submits the deployment request.

**Key Exam Clues**

  * **“The code validation step passes”** locates the failure after source validation.

  * **“**`**gcloud functions deploy --gen2**`**”** identifies the Cloud Functions v2 deployment path.

  * **“**`**PERMISSION_DENIED**`**when updating an existing function”** points to the deployer’s effective IAM permissions.

**Why This Is Correct**

The Cloud Functions Developer role (`roles/cloudfunctions.developer`) includes `cloudfunctions.functions.update`. Identify the service account configured for the build trigger and verify its role binding in the project that hosts the function.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** Maximum instances controls how far the function can scale at runtime. It does not authorize an API update.

  * **Option B — Incorrect.** Backoff can help with transient failures. Retrying tests cannot grant the build identity permission to deploy the function.

  * **Option D — Technically Possible but Not Best.** Incorrect parameters can target an unintended resource. Here, the update to the existing function was denied, so the deployer’s IAM permissions are the first check.

**Exam Trap**

Cloud Run functions can be deployed through different APIs. Match the IAM role to the command in the pipeline. `gcloud functions deploy --gen2` uses the Cloud Functions v2 API.

**Foundation Concept**

The build service account submits the deployment request. The runtime service account is the identity the function uses once it runs. Each needs permissions for its own actions.

**Real-World Connection**

When a deployment fails, check the denied permission in the build log. `cloudfunctions.functions.update` points to function deployment access. An `iam.serviceAccounts.actAs` denial calls for checking Service Account User access on the service account named in the error.

**Memory Hook**

Check the identity that runs the deploy step.

**30-Second Exam Takeaway**

For a Cloud Build deployment using `gcloud functions deploy --gen2`, verify that the build identity has `roles/cloudfunctions.developer` in the function’s project when the API denies an update.

**Official References**

  * [Google Cloud — Deploy Cloud Run functions from Cloud Build. ](https://docs.cloud.google.com/build/docs/deploying-builds/deploy-functions)

  * [Google Cloud — Cloud Functions Developer permissions and deployment roles. ](https://docs.cloud.google.com/functions/docs/reference/iam/roles)

  * [Google Cloud — Identify the service account configured for a build trigger. ](https://docs.cloud.google.com/build/docs/securing-builds/configure-user-specified-service-accounts)

</details>

---

### Exam 3 · Q53

You are deploying several stateless microservices to Google Kubernetes Engine (GKE). You need to set the replica count independently for each microservice. Other workloads in the cluster must be able to call each microservice at the same address as replicas are added or replaced. The endpoints are for in-cluster callers only. What should you do?

- A. Run each microservice as a standalone Pod. Create an Ingress for each Pod and configure callers to use the Ingress IP address.
- B. Run each microservice as a standalone Pod. Select each Pod with a `ClusterIP` Service and configure callers to use the Service’s DNS name.
- C. Run each microservice as a Deployment. Publish it through an Ingress and configure callers to use the Ingress IP address.
- D. Run each microservice as a Deployment. Expose its Pods through a `ClusterIP` Service and configure callers to use the Service’s DNS name.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Run each microservice as a Deployment. Expose its Pods through a `ClusterIP` Service and configure callers to use the Service’s DNS name.

**Correct Answer**

**D. Run each microservice as a Deployment. Expose its Pods through a**`**ClusterIP**`**Service and configure callers to use the Service’s DNS name.**

**Exam Reasoning Explanation**

The question asks you to manage two things independently. The Deployment controls how many Pod replicas run. The Service gives callers one stable address for the microservice as those replicas change.

**Key Exam Clues**

  * **“Set the replica count independently”** points to a separate Deployment and replica setting for each microservice.

  * **“At the same address as replicas are added or replaced”** points to a Service with a stable DNS name.

  * **“For in-cluster callers only”** points to the `ClusterIP` Service type.

**Why This Is Correct**

Set `spec.replicas` on each Deployment and configure the corresponding Service to select the labels on its Pods. The Service’s DNS name resolves to its cluster IP, and Kubernetes routes requests to its backing Pods. Changing the replica count leaves the caller’s endpoint intact.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** A standalone Pod has no replica controller. Ingress routes HTTP(S) traffic through a configured backend, typically a Service, and adds no replica management.

  * **Option B — Incorrect.** The `ClusterIP` Service provides stable discovery, but the standalone Pod leaves the replica requirement unmet.

  * **Option C — Different Use Case.** The Deployment manages replicas correctly. Ingress adds HTTP(S) host or path routing, which is useful when callers need a shared entry point. These microservices need individual endpoints for in-cluster discovery.

**Exam Trap**

Option B solves the DNS requirement. Check what will maintain the desired number of Pods before picking it.

**Foundation Concept**

A Deployment maintains the desired set of Pods. A Service uses label selectors to track the Pods that back a stable network endpoint.

**Real-World Connection**

An `orders` microservice can keep calling `inventory` by its Service name within the same namespace while the inventory team scales its Deployment from two replicas to six.

**Memory Hook**

Deployment for replica count. `ClusterIP` Service for the in-cluster address.

**30-Second Exam Takeaway**

When a GKE microservice needs a configurable replica count and a stable internal address, pair a Deployment with a `ClusterIP` Service. Have other workloads call the Service by DNS name.

**Official References**

  * [Kubernetes Deployments — Desired replica count and Pod management. ](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

  * [Google Cloud GKE Services — ClusterIP and Pod selectors. ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/service)

  * [Kubernetes DNS for Services and Pods — Service DNS resolution. ](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)

  * [Kubernetes Ingress — HTTP(S) routing and backends. ](https://kubernetes.io/docs/concepts/services-networking/ingress/)

</details>

---

### Exam 3 · Q59

A Deployment on Google Kubernetes Engine (GKE) consumes messages from a Pub/Sub subscription. Each worker Pod processes a fixed number of messages per minute. Publishers sometimes send a large batch all at once, leaving many messages waiting after the publishing rate drops. You need the Deployment to adjust automatically so it can process the queued messages promptly. What should you do?

- A. Configure a Vertical Pod Autoscaler in `Off` mode to generate CPU and memory recommendations for the worker Pods.
- B. Configure a Horizontal Pod Autoscaler to scale the worker replicas using the Pub/Sub subscription backlog as an external metric.
- C. Configure a Horizontal Pod Autoscaler to scale the worker replicas using average CPU or memory utilization.
- D. Configure a Vertical Pod Autoscaler in `Recreate` mode to apply CPU and memory recommendations automatically.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Configure a Horizontal Pod Autoscaler to scale the worker replicas using the Pub/Sub subscription backlog as an external metric.

**Correct Answer**

**B. Configure a Horizontal Pod Autoscaler to scale the worker replicas using the Pub/Sub subscription backlog as an external metric.**

**Exam Reasoning Explanation**

Each Pod processes messages at a fixed rate, so adding replicas increases the Deployment’s total processing capacity. The subscription backlog measures the work that still needs to be processed, even after publishers stop sending messages.

**Key Exam Clues**

  * **“Fixed number of messages per minute”** means each additional replica contributes a predictable amount of processing capacity.

  * **“Large batch all at once”** means the backlog can stay high after the publishing spike ends.

  * **“Adjust automatically”** calls for an autoscaler that changes the Deployment’s replica count based on remaining work.

**Why This Is Correct**

Configure the HPA to read a Cloud Monitoring backlog metric for the specific subscription, such as `pubsub.googleapis.com/subscription/num_undelivered_messages`. Set a target backlog per replica based on how many messages each Pod can process and how quickly the queue needs to drain. The HPA adds replicas as the backlog grows and reduces them as it clears.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** VPA in `Off` mode provides resource recommendations for review. The Deployment’s replica count still requires a separate scaling mechanism.

  * **Option C — Technically Possible but Not Best.** CPU and memory utilization measure how busy the existing Pods are. A small queue and a large queue can produce similar per-Pod utilization when every worker is already processing at its limit.

  * **Option D — Different Use Case.** VPA in `Recreate` mode adjusts CPU and memory requests by replacing Pods when needed. The workload needs more workers to increase aggregate throughput.

**Exam Trap**

Both HPA options add replicas. Look at what drives the decision. A subscription backlog captures the size of the remaining workload after a burst.

**Foundation Concept**

Horizontal scaling changes the number of Pods. Vertical scaling changes the resources requested by each Pod. A Pub/Sub subscription metric is external to Kubernetes because Pub/Sub reports it outside the cluster.

**Real-World Connection**

If a worker processes 200 messages per minute, a target of 1,000 queued messages per replica represents about five minutes of work per Pod at that rate. A batch that leaves 6,000 messages queued gives the HPA a target of six replicas, within the configured scaling bounds.

**Memory Hook**

Scale the workers by the work waiting in the queue.

**30-Second Exam Takeaway**

For fixed-throughput GKE workers consuming Pub/Sub messages, use an HPA driven by the subscription backlog. The backlog stays relevant after a publishing spike ends and tells the autoscaler how much work remains.

**Official References**

  * [**GKE autoscaling tutorial — HPA configuration using a Pub/Sub backlog metric.**](https://docs.cloud.google.com/kubernetes-engine/docs/tutorials/autoscaling-metrics)

  * [GKE horizontal Pod autoscaling — Resource and external metric types. ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/horizontalpodautoscaler)

  * [GKE vertical Pod autoscaling — Off and Recreate update modes. ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/verticalpodautoscaler)

  * [Pub/Sub monitoring — Subscription backlog and subscriber capacity. ](https://docs.cloud.google.com/pubsub/docs/monitoring)

</details>

---

### Exam 3 · Q60

You are deploying a livestreaming application to a regional Google Kubernetes Engine (GKE) Standard cluster. Viewer traffic is unpredictable, so the application must add capacity automatically during popular events. The service must remain available if a hardware failure takes worker nodes in one zone offline. All workers use the same configuration, and your team wants to minimize node-pool administration. Which two actions should you take? **(Choose two.)**

- A. Create a separate single-zone node pool in each zone. Apply identical settings to the pools and spread the workload replicas across them.
- B. Create one node pool that spans multiple zones. Use Pod topology spread constraints to distribute the workload replicas across zones.
- C. Configure Cloud Monitoring alerts for CPU and memory thresholds. Have the on-call engineer run a scaling script when an alert fires.
- D. Enable the GKE cluster autoscaler to resize the node pool. Configure a Horizontal Pod Autoscaler to adjust the workload’s replica count.
- E. Configure Compute Engine autoscaling directly on the managed instance groups that back the GKE node pool.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Create one node pool that spans multiple zones. Use Pod topology spread constraints to distribute the workload replicas across zones. **|** D. Enable the GKE cluster autoscaler to resize the node pool. Configure a Horizontal Pod Autoscaler to adjust the workload’s replica count.

**Correct Answer**

**B. Create one node pool that spans multiple zones. Use Pod topology spread constraints to distribute the workload replicas across zones.**

**D. Enable the GKE cluster autoscaler to resize the node pool. Configure a Horizontal Pod Autoscaler to adjust the workload’s replica count.**

**Exam Reasoning Explanation**

Availability depends on where replicas run. Elasticity depends on how both the workload and the cluster grow. A multi-zone node pool gives the scheduler workers in several zones, and topology spread constraints distribute replicas across them. The two autoscalers then adjust application capacity and node capacity as needed.

**Key Exam Clues**

  * **“Hardware failure takes worker nodes in one zone offline”** calls for active replicas in other zones.

  * **“All workers use the same configuration”** favors managing one node pool that spans zones.

  * **“Add capacity automatically”** calls for scaling both Pod replicas and the nodes that host them.

**Why This Is Correct**

**B** provides capacity in several zones under one node-pool configuration. Pod topology spread constraints guide replica placement so a single zone failure is less likely to take down the whole workload.

**D** handles demand spikes in two stages. The Horizontal Pod Autoscaler (HPA) increases the Deployment’s replica count when its configured metric rises. If those Pods cannot be scheduled because the cluster lacks capacity, the GKE cluster autoscaler can add nodes within its configured limits.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Separate zonal pools can support cross-zone replica placement, but they duplicate administration for workers with identical settings.

  * **Option C — Violates Requirement.** Alerts notify the on-call engineer. Scaling still waits for someone to run the script.

  * **Option E — Incorrect.** GKE cluster autoscaling uses Kubernetes scheduling and Pod resource requests. Enabling Compute Engine autoscaling directly on the backing instance groups can conflict with GKE’s autoscaler.

**Exam Trap**

A regional cluster provides infrastructure across zones. Check where the workload replicas will actually run. Topology spread constraints address Pod placement, while the node pool determines where workers are available.

**Foundation Concept**

The HPA changes how many Pods the workload requests. The cluster autoscaler changes how many nodes are available to run those Pods. The Kubernetes scheduler places Pods according to their resource requirements and placement rules.

**Real-World Connection**

During a tournament, the HPA can add livestream-serving replicas as concurrent viewership rises. If one zone loses its workers, healthy replicas in the other zones can continue accepting connections.

**Memory Hook**

Spread replicas across zones. Scale Pods for demand and nodes for capacity.

**30-Second Exam Takeaway**

Use a multi-zone node pool and spread replicas across zones for resilience. Pair HPA with the GKE cluster autoscaler so the workload and its underlying capacity can grow automatically.

**Official References**

  * [GKE regional clusters — Node placement across zones. ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/regional-clusters)

  * [**Kubernetes topology spread constraints — Replica placement across failure domains**](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/)**.**

  * [GKE horizontal Pod autoscaling — Adjusting replica counts based on metrics. ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/horizontalpodautoscaler)

  * [GKE cluster autoscaling — Node-pool scaling and conflicts with Compute Engine autoscaling. ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/cluster-autoscaler)

</details>

---

### Exam 4 · Q4

You manage a Deployment on Google Kubernetes Engine (GKE). Occasionally, a running replica’s database connection pool gets stuck and cannot reconnect even though the database is healthy. Restarting the application container clears the fault. You need Kubernetes to detect this failure after startup and run a cleanup script inside the affected container before restarting it. How should you configure the Deployment?

- A. Add an `initContainer` that checks database connectivity. Configure a `preStop` hook on the application container to run the cleanup script.
- B. Create one Kubernetes Job to check database connectivity and a second Job to run the cleanup script when the check fails.
- C. Add a `postStart` hook that checks database connectivity. Configure a `preStop` hook to run the cleanup script.
- D. Add a `livenessProbe` that fails when the application reports an unrecoverable database connection fault. Configure a `preStop` hook with an `exec` handler to run the cleanup script.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Add a `livenessProbe` that fails when the application reports an unrecoverable database connection fault. Configure a `preStop` hook with an `exec` handler to run the cleanup script.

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

</details>

---

### Exam 4 · Q11

You are launching a school administration API at `https://api.example.com`. Clients will use three paths on that hostname: `/students`, `/teachers`, and `/classes`. Each path must invoke an independently deployed HTTP function. You want infrastructure to select the function based on the request path. How should you deploy the API?

- A. Deploy one Cloud Run function behind an external Application Load Balancer. Route all three paths to that function and dispatch requests in its code.
- B. Deploy one Cloud Run function and give clients its direct HTTPS URL. Implement the three routes in the function’s code.
- C. Deploy three Cloud Run functions behind one external Application Load Balancer. Configure a separate backend service for each function and map each path to its corresponding backend.
- D. Deploy three Cloud Run functions and give clients each function’s direct HTTPS URL.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Deploy three Cloud Run functions behind one external Application Load Balancer. Configure a separate backend service for each function and map each path to its corresponding backend.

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

</details>

---

### Exam 4 · Q19

A container running on Google Kubernetes Engine (GKE) takes longer to initialize on some launches. Its existing liveness probe sometimes fails before initialization finishes. Which change best handles the variable startup time?

- A. Add a readiness probe to the container.
- B. Add a startup probe to the container.
- C. Raise the container’s CPU limit.
- D. Extend the liveness probe’s initial delay.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Add a startup probe to the container.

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

</details>

---

### Exam 4 · Q20

You are preparing to release a new container revision through an existing Deployment in a production Google Kubernetes Engine (GKE) cluster. The new container might fail after deployment, so you want to limit the impact on the running application. Which configuration is the best fit?

- A. Roll out the revision through the Deployment and set the HorizontalPodAutoscaler’s scale-down policy `value` to `0`.
- B. Replace the Deployment with a StatefulSet, then roll out the revision with a PodDisruptionBudget set to `minAvailable: "80%"`.
- C. Roll out the revision through the Deployment and configure a PodDisruptionBudget with `minAvailable: "80%"`.
- D. Replace the Deployment with a StatefulSet, then roll out the revision with the HorizontalPodAutoscaler’s scale-down policy `value` set to `0`.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Roll out the revision through the Deployment and configure a PodDisruptionBudget with `minAvailable: "80%"`.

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

</details>

---

### Exam 4 · Q21

Before rolling out a new application version to all production users, you want to test it with selected users based on their device operating system. If the release causes errors, you need to redirect traffic to the stable version quickly. Which deployment and routing configuration should you use?

- A. Deploy both revisions to Cloud Run and direct a share of traffic to the new revision using its revision tag.
- B. Deploy both versions to App Engine and split traffic between them by client IP address.
- C. Deploy both versions to Google Kubernetes Engine (GKE) with Cloud Service Mesh and route requests to the new version based on the HTTP `User-Agent` header.
- D. Deploy both versions to Compute Engine and use Cloud Service Mesh to split traffic between them using predefined weights.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Deploy both versions to Google Kubernetes Engine (GKE) with Cloud Service Mesh and route requests to the new version based on the HTTP `User-Agent` header.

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

</details>

---

### Exam 4 · Q27

Your organization uses Cloud Deploy to release a web application to three Google Kubernetes Engine (GKE) clusters in order: Dev, Test, and Prod. When a release rolls out successfully to Dev, it should be promoted automatically to Test. Which configuration follows Google Cloud’s recommended approach?

- A. Trigger a Cloud Build pipeline on successful build notifications from `cloud-builds` and use the `gke-deploy` builder to deploy directly to Test.
- B. Trigger a Cloud Build pipeline on successful Dev rollout notifications from `clouddeploy-operations` and have the pipeline promote the release to Test.
- C. Trigger a Cloud Run function on successful build notifications from `cloud-builds` and have it call the Cloud Deploy API to promote the release to Test.
- D. Add a Cloud Deploy `Automation` resource that selects Dev and uses a `promoteReleaseRule` to promote the release to Test.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Add a Cloud Deploy `Automation` resource that selects Dev and uses a `promoteReleaseRule` to promote the release to Test.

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

</details>

---

### Exam 4 · Q28

A containerized application runs on Google Kubernetes Engine (GKE). You need to make a new credential available to the application at runtime. Which approach provides the most secure access among the options?

- A. Store the credential in a Kubernetes Secret and expose it to the container as an environment variable.
- B. Store the credential in Cloud Key Management Service (Cloud KMS). Grant an IAM service account access and mount its exported JSON key in the container so the application can retrieve the credential.
- C. Store the credential in Secret Manager and grant an IAM service account access to it. Run the Pod as a Kubernetes ServiceAccount and use Workload Identity Federation for GKE to let it impersonate the IAM service account.
- D. Enable application-layer secrets encryption on the GKE cluster using a Cloud KMS key.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Store the credential in Secret Manager and grant an IAM service account access to it. Run the Pod as a Kubernetes ServiceAccount and use Workload Identity Federation for GKE to let it impersonate the IAM service account.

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

</details>

---

### Exam 4 · Q33

During a Kubernetes Deployment rollout on Google Kubernetes Engine (GKE), a container was terminated before the application closed its database connection. You want the application to close the connection as part of a graceful shutdown during future rollouts. What should you do?

- A. Increase the Pod’s `terminationGracePeriodSeconds` setting.
- B. Update the application to handle `SIGTERM` by closing its database connection before exiting.
- C. Configure a PodDisruptionBudget to prevent the Pod from being terminated during the rollout.
- D. Configure a `preStop` lifecycle hook to stop the application.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Update the application to handle `SIGTERM` by closing its database connection before exiting.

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

</details>

---

### Exam 4 · Q59

Your application must run its processing logic when new contents replace one specific file in a Cloud Storage bucket. Updates to other files in the bucket should be ignored. Your team expects to add or change event types later and wants a trigger configuration that several team members can maintain. What should you do?

- A. Deploy the application using Cloud Functions for Firebase. Run the processing logic whenever an object in the bucket is updated.
- B. Deploy the application as a Cloud Run function. Configure a Cloud Storage trigger that runs the processing logic for updates to any object in the bucket.
- C. Use Eventarc to route object-finalized events from the bucket to Cloud Run. Check the full object name in the event before running the processing logic.
- D. Send Cloud Storage notifications to Pub/Sub. Use a Pub/Sub trigger to start a Cloud Build job that executes the application.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Use Eventarc to route object-finalized events from the bucket to Cloud Run. Check the full object name in the event before running the processing logic.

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

</details>

---

### Exam 5 · Q1

Your system runs on stateless Compute Engine VMs and a Cloud Run service connected to a VPC. The service’s ingress is set to **Internal**. You need to invoke it on a schedule using Cloud Scheduler.

The Scheduler job must stay in a separate Google Cloud project, and neither project is in a VPC Service Controls perimeter. A direct HTTP test fails. You already have a service account in the Cloud Run project with `roles/run.invoker` on the service. How should you configure the schedule while keeping ingress set to **Internal**?

- A. Configure a cron job on the stateless Compute Engine VMs to call the Cloud Run service on schedule.
- B. Change the service’s ingress to **Internal and Cloud Load Balancers** and keep the direct HTTP target.
- C. Configure Cloud Scheduler to publish to a Pub/Sub topic in the Scheduler project. Create an authenticated push subscription in the Cloud Run project that targets the service’s default `run.app` URL.
- D. Grant the service account `roles/run.developer` and keep the direct HTTP target.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Configure Cloud Scheduler to publish to a Pub/Sub topic in the Scheduler project. Create an authenticated push subscription in the Cloud Run project that targets the service’s default `run.app` URL.

**Correct Answer**

**C. Configure Cloud Scheduler to publish to a Pub/Sub topic in the Scheduler project. Create an authenticated push subscription in the Cloud Run project that targets the service’s default**`**run.app**`**URL.**

**Exam Reasoning Explanation**

Cloud Run checks both the request’s origin and the caller’s identity. The direct Scheduler request originates in a separate project. A Pub/Sub push subscription in the Cloud Run project provides an eligible internal source, and the service account provides permission to invoke the service.

**Key Exam Clues**

  * “Ingress is set to **Internal** ” requires a request from an eligible internal source.

  * “The Scheduler job must stay in a separate Google Cloud project” rules out direct same-project invocation.

  * “`roles/run.invoker` on the service” supplies the permission needed by the push identity.

**Why This Is Correct**

Cloud Scheduler requires its Pub/Sub target topic to be in the job’s project. Pub/Sub supports attaching a subscription from another project to that topic. Create the push subscription in the Cloud Run project, configure it to authenticate as the service account with `roles/run.invoker`, and target the default `run.app` URL. Cloud Run recognizes the same-project subscription as an internal source and checks the caller’s IAM permission.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** A VM on an eligible network can invoke the service. Running cron on stateless VMs shifts scheduling to the fleet, where multiple replicas can start the same task and VM restarts can interrupt scheduling.

  * **Option B — Violates Requirement.** This change adds an ingress path through an external Application Load Balancer. The direct Scheduler request would still use its existing path, and the service would no longer have the requested ingress setting.

  * **Option D — Incorrect.** `roles/run.invoker` is sufficient for the invocation permission. Granting a broader role leaves the request’s origin unchanged.

**Exam Trap**

The original `403 Permission Denied` error alone does not establish the cause. A direct authenticated Scheduler request can reach an internal Cloud Run service from the same project or VPC Service Controls perimeter using the default URL. The revised question specifies the project boundary so the required routing decision is clear.

**Foundation Concept**

Ingress determines which request paths can reach Cloud Run. IAM determines which identities can invoke it. An authenticated Pub/Sub push must satisfy both checks.

**Real-World Connection**

A central operations project can own a schedule while the application team owns the push subscription and invocation permissions in its own project.

**Memory Hook**

Topic with Scheduler. Push subscription with Cloud Run. Invoker on the push identity.

**30-Second Exam Takeaway**

For this cross-project schedule, publish to a topic in the Scheduler project. Use an authenticated push subscription in the Cloud Run project to call the default service URL and keep ingress **Internal**.

**Official References**

  * [Cloud Run internal ingress rules for Cloud Scheduler and Pub/Sub. ](https://docs.cloud.google.com/run/docs/securing/ingress)

  * [Cloud Scheduler’s same-project requirement for Pub/Sub target topics. ](https://docs.cloud.google.com/scheduler/docs/reference/rest/v1/projects.locations.jobs)

  * [Pub/Sub support for subscriptions attached to topics in another project.](https://docs.cloud.google.com/pubsub/docs/manage-subscriptions)

  * [Authenticated Pub/Sub push and Cloud Run Invoker permissions.](https://docs.cloud.google.com/pubsub/docs/authenticate-push-subscriptions)

</details>

---

### Exam 5 · Q11

An application on Google Kubernetes Engine (GKE) writes files to a Compute Engine Persistent Disk. Its Deployment mounts the disk through a PersistentVolumeClaim (PVC) bound to a PersistentVolume (PV). The volume uses the Persistent Disk CSI driver and a StorageClass that allows expansion.

You increased the disk size directly in Compute Engine. The PV and PVC still show the old capacity, and the file system inside the container has not grown. What should you do?

- A. Set the PVC’s `spec.resources.requests.storage` to the expanded disk size and apply the updated PVC with `kubectl`.
- B. Delete the `DEPLOYMENT_NAME` Deployment and reapply `deployment.yaml` to recreate its Pods.
- C. Run `fdisk` or `parted` inside the Pod to extend the disk partition to its maximum size.
- D. Set the PV’s `spec.capacity.storage` to the expanded disk size and apply the updated PV with `kubectl`.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Set the PVC’s `spec.resources.requests.storage` to the expanded disk size and apply the updated PVC with `kubectl`.

**Correct Answer**

**A. Set the PVC’s**`**spec.resources.requests.storage**`**to the expanded disk size and apply the updated PVC with**`**kubectl**`**.**

**Exam Reasoning Explanation**

The disk has more block storage, but the mounted file system still has its original size. Increasing the PVC’s storage request above the capacity recorded on the PV tells Kubernetes to reconcile the volume and expand its file system.

**Key Exam Clues**

  * “Increased the disk size directly in Compute Engine” means the backing disk is already larger.

  * “PV and PVC still show the old capacity” means the Kubernetes resize workflow still needs a larger storage request.

  * “StorageClass that allows expansion” confirms that the PVC can request more capacity.

**Why This Is Correct**

Update the PVC’s requested capacity to match the larger disk. The Persistent Disk CSI driver and kubelet handle the resize workflow for the existing volume and its supported file system. Check the PVC’s reported capacity and the mounted file system after the resize completes.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Incorrect.** Recreating the Pods remounts the volume using the same PVC. The storage request stays at the old size.

  * **Option C — Incorrect.** `fdisk` and `parted` modify partition tables. This bypasses the Kubernetes resize workflow and does not grow the mounted file system.

  * **Option D — Incorrect.** Editing the PV changes the capacity recorded in Kubernetes. If the PV and PVC then match, Kubernetes can conclude that no resize is needed while the file system remains at its old size.

**Exam Trap**

Raise the PVC’s **requested** storage in `spec.resources.requests.storage`. The PV capacity and the PVC’s `status.capacity` report state.

**Foundation Concept**

The disk provides block capacity, the PVC requests capacity, and the file system determines how much space the application can use. Kubernetes coordinates those layers through the CSI driver and kubelet.

**Real-World Connection**

After updating the claim, check `kubectl describe pvc` for resize events and use `df -h` inside the Pod to confirm the application sees the additional space.

**Memory Hook**

Request the resize on the claim. Verify it at the mount.

**30-Second Exam Takeaway**

For a GKE volume that supports expansion, update `spec.resources.requests.storage` on the PVC. Let the storage driver and kubelet handle expansion, then verify the mounted file-system size.

**Official References**

  * [GKE volume expansion, StorageClass requirements, and PVC updates. ](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/persistent-volumes/volume-expansion)

  * [GKE troubleshooting for volume expansion that is not visible in the container file system. ](https://docs.cloud.google.com/kubernetes-engine/docs/troubleshooting/storage)

  * [Kubernetes PersistentVolumeClaim resizing and file-system expansion behavior.](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)

</details>

---

### Exam 5 · Q14

Your ecommerce team is exposing an Orders API through Apigee. You created two environments that will serve the same API path, `/api/v1/orders`, at different URLs.

  * `orders-test` must serve `https://test.lnk-42.com/api/v1/orders`.

  * `orders-prod` must serve `https://lnk-42.com/api/v1/orders`.

Each hostname must route only to its assigned environment. How should you configure Apigee?

- A. Attach both environments to an `orders` environment group. Configure each hostname directly on its assigned environment.
- B. Attach `orders-test` to a `test` environment group and `orders-prod` to a `production` environment group. Configure each hostname directly on its assigned environment.
- C. Attach `orders-test` to a `test` environment group and `orders-prod` to a `production` environment group. Assign each hostname only to its corresponding environment group.
- D. Attach both environments to an `orders` environment group and assign both hostnames to that group.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Attach `orders-test` to a `test` environment group and `orders-prod` to a `production` environment group. Assign each hostname only to its corresponding environment group.

**Correct Answer**

**C. Attach**`**orders-test**`**to a**`**test**`**environment group and**`**orders-prod**`**to a**`**production**`**environment group. Assign each hostname only to its corresponding environment group.**

**Exam Reasoning Explanation**

Apigee uses the request hostname to select an environment group. Each group can contain just one environment, so test and production can expose the same API path through different hostnames.

**Key Exam Clues**

  * “Same API path” means the deployment needs a way to distinguish test from production before matching the path.

  * “Different URLs” provides a distinct hostname for each environment.

  * “Only to its assigned environment” calls for separate environment groups.

**Why This Is Correct**

Assign `test.lnk-42.com` to the group containing `orders-test` and `lnk-42.com` to the group containing `orders-prod`. Apigee selects the group by hostname and resolves the API path within that group. Each environment can therefore serve `/api/v1/orders` through its assigned hostname.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** Apigee configures hostnames on environment groups. Putting both environments in one group also gives them the same hostname scope.

  * **Option B — Incorrect.** The separate groups are appropriate. The hostnames must be assigned to those groups for routing to work.

  * **Option D — Violates Requirement.** Both hostnames would address the same group, so neither would be reserved for a single environment. Proxy base paths must also be unique within a group.

**Exam Trap**

Adding a second hostname to a group gives clients another way to reach proxies in that group. It does not create a dedicated hostname-to-environment mapping.

**Foundation Concept**

An Apigee environment is where a proxy is deployed. An environment group defines the hostname scope for routing. The proxy defines the base path.

**Real-World Connection**

A team can deploy a candidate Orders API revision to `orders-test` and validate it through the test hostname while production clients continue using their existing URL.

**Memory Hook**

Hostname selects the group. Path selects the proxy.

**30-Second Exam Takeaway**

When test and production share an API path and need separate hostnames, place each environment in its own Apigee environment group. Assign the corresponding hostname to each group.

**Official References**

  * [Apigee environment groups, hostname isolation, and base path uniqueness. ](https://docs.cloud.google.com/apigee/docs/api-platform/fundamentals/environments-overview)

  * [Managing Apigee environment groups and assigning hostnames. ](https://docs.cloud.google.com/apigee/docs/api-platform/fundamentals/environmentgroups-working-with)

  * [Apigee proxy endpoint and base path configuration. ](https://docs.cloud.google.com/apigee/docs/api-platform/reference/api-proxy-configuration-reference)

</details>

---

### Exam 5 · Q22

Your team runs an application on Google Kubernetes Engine (GKE) clusters in separate Google Cloud projects for testing and production. Cloud Build runs automated user acceptance tests (UAT) against each candidate container image and is integrated with Artifact Analysis. The Binary Authorization API is enabled in both projects, and you have already created an attestor.

You need production GKE clusters to admit only container images that pass the required UAT checks. What should you do next?

- **A.** After UAT passes, sign an image attestation with a key stored in a Kubernetes Secret. Require the attestation in a cluster-specific Binary Authorization rule in the production project.
- **B.** After UAT passes, sign an image attestation with a Cloud Key Management Service (Cloud KMS) key. Require the attestation in a cluster-specific Binary Authorization rule in the production project.
- **C.** After UAT passes, sign an image attestation with a Cloud KMS key. Require the attestation in the default Binary Authorization rule in the UAT project.
- **D.** After UAT passes, sign an image attestation with a key stored in a Kubernetes Secret. Require the attestation in a cluster-specific Binary Authorization rule in the UAT project.

<details><summary>Answer &amp; explanation</summary>

**Correct:** **B.** After UAT passes, sign an image attestation with a Cloud Key Management Service (Cloud KMS) key. Require the attestation in a cluster-specific Binary Authorization rule in the production project.

**Correct Answer**

**B. After UAT passes, sign an image attestation with a Cloud Key Management Service (Cloud KMS) key. Require the attestation in a cluster-specific Binary Authorization rule in the production project.**

**Exam Reasoning Explanation**

The pipeline issues evidence that a specific image passed UAT. The production deployment policy enforces that requirement when GKE receives a request to run the image.

**Key Exam Clues**

  * “automated user acceptance tests (UAT)”

  * “production GKE clusters”

  * “only container images that pass”

  * “already created an attestor”

**Why This Is Correct**

Configure the Cloud Build attestation step to run only after the required tests succeed. The step uses Cloud KMS to sign an attestation for the tested image digest while keeping the private key in Cloud KMS. Configure the production cluster’s Binary Authorization rule to require an attestation verified by the existing attestor. At deployment, the attestor’s public key verifies the signature, and the enforced rule blocks images without valid approval.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** The rule targets the right clusters, but storing the private key in a Kubernetes Secret makes the pipeline responsible for handling the key material. Cloud KMS can perform signing while retaining the private key.

  * **Option C — Violates Requirement.** Cloud KMS provides the signing mechanism, but the UAT project’s default rule governs admissions in that project. The production clusters need their own enforcement rule.

  * **Option D — Violates Requirement.** The cluster-specific rule applies to UAT clusters, leaving production admissions outside its scope. A Kubernetes Secret also requires the pipeline to handle the private key material.

**Exam Trap**

A successful Cloud Build test has to be tied to the exact image digest. A tag can point to a different image later, so the attestation covers the digest that actually passed UAT.

**Foundation Concept**

The attestation is the signed evidence. The attestor supplies the public key used to verify it. The Binary Authorization policy determines which deployments require that evidence.

**Real-World Connection**

If someone pushes a replacement image under the same release tag after UAT, its digest differs. The production rule blocks the replacement unless that digest also has a valid UAT attestation.

**Memory Hook**

Pass the tests. Sign the digest. Enforce in production.

**30-Second Exam Takeaway**

Use Cloud Build to create a Cloud KMS–signed attestation for each image digest that passes UAT. Require that attestation in the Binary Authorization rule for the production GKE clusters.

**Official References**

  * [Google Cloud documentation on signing attestations with Cloud KMS in Cloud Build. ](https://docs.cloud.google.com/binary-authorization/docs/cloud-build)

  * [Google Cloud documentation on requiring attestations in cluster-specific Binary Authorization rules. ](https://docs.cloud.google.com/binary-authorization/docs/configuring-policy-console)

  * [Google Cloud documentation on image digests and attestation verification. ](https://docs.cloud.google.com/binary-authorization/docs/attestations)

  * [Google Cloud documentation on running build steps after their dependencies succeed. ](https://docs.cloud.google.com/build/docs/configuring-builds/configure-build-step-order)

</details>

---

### Exam 5 · Q51

You want to package a Python application as a container and deploy it to Cloud Run. Your Cloud Build pipeline uses the following configuration.
    
          1. steps:
      2.   - name: python
      3.     entrypoint: pip
      4.     args: ['install', '-r', 'requirements.txt', '--user']
      5.  
      6.   - name: python
      7.     entrypoint: python
      8.     args: ['-m', 'pytest', '--junitxml=${SHORT_SHA}_test_log.xml']
      9.   - name: 'gcr.io/cloud-builders/docker'
      10.     args:
      11.       - 'build'
      12.       - '-t'
      13.       - 'us-central1-docker.pkg.dev/${PROJECT_ID}/${_ARTIFACT_REGISTRY_REPO}/myimage:${SHORT_SHA}'
      14.       - '.'
      15.  
      16.   - name: 'gcr.io/google.com/cloudsdktool/google-cloud-cli:stable'
      17.     entrypoint: gcloud
      18.     args:
      19.       - 'run'
      20.       - 'deploy'
      21.       - 'helloworld-${SHORT_SHA}'
      22.       - '--image=us-central1-docker.pkg.dev/${PROJECT_ID}/${_ARTIFACT_REGISTRY_REPO}/myimage:${SHORT_SHA}'
      23.       - '--region'
      24.       - 'us-central1'
      25.       - '--allow-unauthenticated'

The Cloud Build logs show that the pipeline reaches the final step, but the Cloud Run deployment fails. What caused the failure, and how should you fix it?

- A. The unit tests are failing. Fix the application code so the tests pass, then rerun the pipeline.
- B. The Cloud Run service name differs from the container image name. Change the service name to match the image name, then rerun the pipeline.
- C. The image was built but never pushed to Artifact Registry. Add a step that pushes the tagged image before deployment, then rerun the pipeline.
- D. Cloud Run requires authenticated invocations. Remove `--allow-unauthenticated` from the deployment step, then rerun the pipeline.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. The image was built but never pushed to Artifact Registry. Add a step that pushes the tagged image before deployment, then rerun the pipeline.

**Correct Answer**

**C. The image was built but never pushed to Artifact Registry. Add a step that pushes the tagged image before deployment, then rerun the pipeline.**

**Exam Reasoning Explanation**

`docker build -t` creates and tags the image in the build environment. The final step references the image in Artifact Registry, so that exact tag must be published before Cloud Run can import it.

**Key Exam Clues**

  * **“reaches the final step”** indicates that the earlier steps, including the test step, completed successfully in this configuration.

  * **“Cloud Run deployment fails”** directs attention to the inputs the deployment step needs, especially the remote image named by `--image`.

**Why This Is Correct**

Insert a `docker push` step immediately after the Docker build step. Push the full Artifact Registry image URI with the same `${SHORT_SHA}` tag used by `--image`. Cloud Run can then import that image during deployment. (<https://docs.cloud.google.com/build/docs/deploying-builds/deploy-cloud-run>)

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** The steps run sequentially and require preceding steps to succeed. A failing `pytest` step would stop this pipeline before deployment.

  * **Option B — Incorrect.** The service name identifies the Cloud Run service. The `--image` argument independently identifies the image to deploy, so the names can differ.

  * **Option D — Incorrect.** Cloud Run supports public invocation where permissions and organization policy allow it. Changing invocation authentication leaves the referenced image unpublished.

**Exam Trap**

An Artifact Registry URI in `docker build -t` is a tag. The image becomes available in the registry when it is pushed.

**Foundation Concept**

A deployment in the same build needs the image published before its deploy step runs. Cloud Build processes the top-level `images` field after all build steps succeed. The YAML above uses the current Google Cloud CLI container image and managed Cloud Run command syntax.

**Real-World Connection**

Using the same commit-derived tag in the build, push, and deploy steps lets the team trace the running image back to the tested commit.

**Memory Hook**

Build the image, push the tag, deploy the URI.

**30-Second Exam Takeaway**

When `gcloud run deploy --image` points to a newly built image in Artifact Registry, check that an explicit push of the same URI and tag completes first.

**Official References**

  * [Google Cloud — Deploying to Cloud Run using Cloud Build ](https://docs.cloud.google.com/build/docs/deploying-builds/deploy-cloud-run)— Shows the build, push, and deploy steps in order and uses separate service and image names. 

  * [Google Cloud — REST Resource: projects.builds ](https://docs.cloud.google.com/build/docs/api/reference/rest/v1/projects.builds)— Documents build step dependencies and when the `images` field publishes images.

  * [**Google Cloud — Allowing public (unauthenticated) access**](https://docs.cloud.google.com/run/docs/authenticating/public) — Documents the use of `--allow-unauthenticated` when deploying a public Cloud Run service.

</details>

---

### Exam 5 · Q56

Your application runs on Google Kubernetes Engine (GKE) and has a stateless web frontend that must remain highly available. Automatic upgrades are enabled, and GKE needs to drain several nodes. During the drain, at least 10% of the frontend’s pre-drain replica count must remain available to serve traffic. What should you do?

- A. Increase the frontend’s Pod replica count by 10%.
- B. Configure a Vertical Pod Autoscaler (VPA) to increase CPU and memory by 10%, and set `updateMode` to `Auto`.
- C. Set the Horizontal Pod Autoscaler (HPA) `maxReplicas` value to 10% above the current replica count.
- D. Configure a PodDisruptionBudget (PDB) for the frontend and set `minAvailable` to `"10%"`.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Configure a PodDisruptionBudget (PDB) for the frontend and set `minAvailable` to `"10%"`.

**Correct Answer**

**D. Configure a PodDisruptionBudget (PDB) for the frontend and set**`**minAvailable**`**to**`**"10%"**`**.**

**Exam Reasoning Explanation**

A node drain evicts Pods as part of planned maintenance. The requirement sets a minimum number of Pods that must remain available, so it calls for a policy that limits voluntary evictions.

**Key Exam Clues**

  * **“drain several nodes”** identifies a planned disruption that uses Pod eviction.

  * **“at least 10%”** specifies a minimum availability threshold.

  * **“remain available to serve traffic”** refers to healthy frontend replicas during the drain.

**Why This Is Correct**

A PDB selects the frontend Pods and limits voluntary evictions. With `minAvailable: "10%"`, Kubernetes rounds 10% of the workload’s desired replica count up to a whole Pod and blocks evictions that would take the healthy count below that floor. (<https://kubernetes.io/docs/tasks/run-application/configure-pdb/>)

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** Extra replicas provide headroom, but the replica count alone places no limit on how many Pods the drain can evict at once.

  * **Option B — Different Use Case.** VPA adjusts CPU and memory requests per Pod. The requirement concerns how many Pods remain available.

  * **Option C — Incorrect.** `maxReplicas` caps how far HPA can scale out. It does not set a minimum number of healthy Pods during eviction.

**Exam Trap**

Increasing capacity by 10% leaves the eviction policy unchanged. A PDB sets the percentage that must remain available.

**Foundation Concept**

A PDB governs voluntary evictions. During a GKE Standard surge upgrade, GKE honors the budget for up to one hour, so replacement Pods need enough capacity elsewhere to become ready promptly.

**Real-World Connection**

For a frontend with 25 desired replicas, a 10% budget requires at least three healthy Pods. If an eviction would leave only two, the drain waits for another Pod to become ready while the budget is enforced.

**Memory Hook**

For a planned drain, `minAvailable` sets the floor.

**30-Second Exam Takeaway**

When a question asks how many Pods must stay available during planned maintenance, use a PDB with `minAvailable`. Use autoscaling settings to manage workload capacity.

**Official References**

  * [Kubernetes — Specifying a Disruption Budget for your Application ](https://kubernetes.io/docs/tasks/run-application/configure-pdb/)— Defines `minAvailable`, Pod selection, and percentage rounding. 

  * [**Google Cloud — Standard cluster upgrades**](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/cluster-upgrades) — Explains node draining and how long surge upgrades honor PDBs. 

  * [Google Cloud — Demand scaling overview ](https://docs.cloud.google.com/docs/compute-area/scale-overview)— Describes how HPA adjusts replica counts and VPA adjusts CPU and memory resources.

</details>

---

### Exam 6 · Q4

You are building a public e-commerce API backed by HTTP-triggered Cloud Run functions. Customers sign in through your application’s identity provider. Each API call must be authorized for the signed-in customer, and traffic must be encrypted from the client to the public endpoint and from that endpoint to the functions. Which design meets these requirements as traffic grows?

- A. Expose the functions over HTTPS, use IAM to grant customers invocation permissions, and monitor security findings in Security Command Center.
- B. Expose the functions through Apigee. Validate customer tokens, enforce permissions for each API operation, and require HTTPS on both connections.
- C. Put the functions behind an HTTPS Application Load Balancer and use Cloud Armor to filter malicious traffic and mitigate DDoS attacks.
- D. Put the functions behind an HTTPS API Gateway endpoint and use an API key as the sole credential for customer requests.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Expose the functions through Apigee. Validate customer tokens, enforce permissions for each API operation, and require HTTPS on both connections.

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

</details>

---

### Exam 6 · Q7

Your e-commerce site saves each completed order as a new document in the Firestore `orders` collection. Once the order is saved, the customer should receive an email containing their order number and purchase summary. Your company already has an email delivery API. Which approach requires the least deployment effort?

- A. Create a log-based metric for order creation and configure a Cloud Monitoring alerting policy with an email notification channel.
- B. Deploy an email-sending application on Compute Engine and have the checkout application invoke it over HTTP.
- C. Publish a Pub/Sub message when the `orders/` API returns HTTP `200 OK` and deploy a subscriber to send the confirmation.
- D. Deploy a Cloud Run function triggered by document creation in the Firestore `orders` collection. Have the function build the personalized confirmation and call the email delivery API.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Deploy a Cloud Run function triggered by document creation in the Firestore `orders` collection. Have the function build the personalized confirmation and call the email delivery API.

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

</details>

---

### Exam 6 · Q23

You have tested a Python script that reads uploaded files from Cloud Storage and writes extracted records to Bigtable. The `python-script` service account already has the Bigtable User role on the destination table. The code will run in the same Google Cloud project as the source bucket. Processing should start when each upload completes. Which deployment follows Google-recommended authentication practices?

- A.
    Deploy the code as a Cloud Run function with a Cloud Storage upload trigger.
    Create and distribute a key for the `python-script` service account.
- B.
    Deploy the code as a containerized Cloud Run service and use Cloud Scheduler to invoke it every minute.
    Attach `python-script` as the runtime service account and grant access through IAM.
- C.
    Deploy the code as a containerized Cloud Run service and use Cloud Scheduler to invoke it every minute.
    Create and distribute a key for the `python-script` service account.
- D.
    Deploy the code as a Cloud Run function with an Eventarc trigger for finalized objects in the source bucket.
    Attach `python-script` as the runtime service account and use Application Default Credentials with the required IAM permissions.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D.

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

</details>

---

### Exam 6 · Q33

You are deploying workloads to an existing Google Kubernetes Engine (GKE) Autopilot cluster. The Pods must run on nodes with Arm CPUs, but the cluster currently has no Arm nodes. You want to meet the architecture requirement with minimal cluster administration.

What should you do?

- A. Specify the `Scale-Out` ComputeClass and the `arm64` CPU architecture in the Pod manifest.
- B. Create a GKE Standard cluster with an Arm node pool and use `nodeSelector` to target that pool.
- C. Apply taints to the node pools so that GKE schedules the workloads only on Arm nodes.
- D. Add tolerations to the Pods so that GKE avoids scheduling them on non-Arm nodes.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Specify the `Scale-Out` ComputeClass and the `arm64` CPU architecture in the Pod manifest.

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

</details>

---

### Exam 6 · Q34

You are developing a Python 3 API that will run on Cloud Run behind an existing Apigee proxy. You need to verify that requests sent through the deployed proxy reach the API on Cloud Run. You want to run this integration test as quickly as possible.

What should you do?

- A. Run the API locally with the Cloud Run emulator and point the Apigee proxy at the emulator to test the integration.
- B. Deploy the API from the current directory with `gcloud run deploy --source .`, then test it through the Apigee proxy targeting Cloud Run.
- C. Build the container image locally, push it to Artifact Registry, and deploy it to Cloud Run. Point the Apigee proxy at the deployed service and test the integration.
- D. Package the API source as a ZIP file in Cloud Storage and deploy from that archive with `gcloud run deploy --source`. Point the Apigee proxy at Cloud Run and test the integration.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Deploy the API from the current directory with `gcloud run deploy --source .`, then test it through the Apigee proxy targeting Cloud Run.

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

</details>

---

### Exam 6 · Q48

A Cloud Run service checks Cloud Storage bucket names against your organization’s naming policy. The service must receive each bucket creation event in the monitored project as soon as it is available. If a bucket name violates the policy, the service alerts the project owner.

How should you deliver these events to Cloud Run following Google-recommended practices?

- A. Configure an Eventarc Cloud Audit Logs trigger for `storage.buckets.create` and route matching events to the Cloud Run service.
- B. Create a log-based metric for bucket creations and configure a metric alert to notify the Cloud Run service through a webhook.
- C. Create a log-based alert for audit entries matching `storage.buckets.create` and send notifications to a Cloud Run webhook.
- D. Create a log-based alert for audit entries matching `storage.buckets.create`. Send notifications to a Pub/Sub topic that pushes them to Cloud Run.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Configure an Eventarc Cloud Audit Logs trigger for `storage.buckets.create` and route matching events to the Cloud Run service.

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

</details>

---

### Exam 6 · Q63

An uploader regularly replaces `daily-report.csv` in a Cloud Storage bucket that contains other files. Your application must receive write events for that exact object and process the file only after a successful write. Cloud Storage Data Access audit logging for data writes is already enabled.

Your team wants to manage the trigger separately from the application and use other supported event types as requirements change.

What should you do?

- A. Deploy the application as a Cloud Function for Firebase. Use an object finalization trigger on the bucket to invoke the function.
- B. Deploy the application as a Cloud Run function. Configure a direct Cloud Storage trigger for object finalization in the bucket.
- C. Create an Eventarc Standard trigger that matches Cloud Storage write audit events for the exact object resource name. Route those events to a Cloud Run service.
- D. Send Cloud Storage object finalization notifications to Pub/Sub. Use a Pub/Sub trigger to run the application as a Cloud Build job.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Create an Eventarc Standard trigger that matches Cloud Storage write audit events for the exact object resource name. Route those events to a Cloud Run service.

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

</details>

---

### Exam 6 · Q70

You are publishing an API at `https://yourcompany.com`. It must expose three paths: `/students`, `/teachers`, and `/classes`.

Each path must invoke a different, independently deployed HTTP function. The routing layer must select the function before the request reaches the application code.

What should you do?

- A. Deploy one Cloud Run function behind an external HTTPS Application Load Balancer. Route all three paths to that function’s backend service.
- B. Deploy one Cloud Run function and expose its HTTPS endpoint directly.
- C. Deploy three Cloud Run functions behind one external HTTPS Application Load Balancer. Configure a separate backend service for each function and map each path to its corresponding backend.
- D. Deploy three Cloud Run functions and expose each function’s HTTPS endpoint directly.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Deploy three Cloud Run functions behind one external HTTPS Application Load Balancer. Configure a separate backend service for each function and map each path to its corresponding backend.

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

</details>

---

### Exam 6 · Q71

Your event-driven application receives messages on an existing Pub/Sub topic. Each message should start processing as soon as it arrives. You want the simplest managed setup and want to avoid paying for idle application compute between messages.

What should you do?

- A. Deploy the application on Google Kubernetes Engine (GKE). Run a subscriber that reads messages through a Pub/Sub pull subscription.
- B. Deploy the application as a Cloud Run function with a Pub/Sub trigger. Have the function retrieve messages through a separate pull subscription to the same topic.
- C. Deploy the application on Compute Engine. Configure a Pub/Sub push subscription to send messages to the application’s HTTPS endpoint.
- D. Deploy the application as a Cloud Run function. Configure a direct Pub/Sub trigger on the existing topic and process the message delivered with each invocation.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Deploy the application as a Cloud Run function. Configure a direct Pub/Sub trigger on the existing topic and process the message delivered with each invocation.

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

</details>

---

### Exam 6 · Q73

Your application runs in one Google Kubernetes Engine (GKE) cluster. It has two Deployments, each exposed by its own Kubernetes Service and reached through a different HTTP path.

A legacy on-premises client connects to the cluster’s VPC through Cloud Interconnect. The VLAN attachment and Cloud Router are in the same region as the cluster. The client must use one private IP address for both HTTP paths.

How should you expose the application? (Choose two.)

- A. Create a `LoadBalancer` Service with the `networking.gke.io/load-balancer-type: "Internal"` annotation.
- B. Create a Service of type `LoadBalancer` with the default GKE settings.
- C. Create one Service with a selector that matches Pods from both Deployments.
- D. Create a Service of type `NodePort` to expose the application on cluster node addresses.
- E. Create an `HTTPRoute` attached to the Gateway, with a separate path rule for each Service.
- F. Create a Gateway with an HTTP listener and `gatewayClassName: gke-l7-rilb`.

<details><summary>Answer &amp; explanation</summary>

**Correct:** E. Create an `HTTPRoute` attached to the Gateway, with a separate path rule for each Service. **|** F. Create a Gateway with an HTTP listener and `gatewayClassName: gke-l7-rilb`.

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

</details>

---

### Exam 6 · Q74

You are deploying several microservices to Google Kubernetes Engine (GKE). Each microservice must be reachable only within the cluster and must have its own configurable replica count. Other microservices must be able to call it using the same network name as its Pods scale or are replaced.

What should you do?

- A. Run each microservice as a Deployment. Expose it through an internal GKE Ingress and have other microservices call the Ingress IP address.
- B. Run each microservice as a standalone Pod. Expose it through an internal GKE Ingress and have other microservices call the Ingress IP address.
- C. Run each microservice as a standalone Pod. Expose it through a `ClusterIP` Service and have other microservices use the Service’s DNS name.
- D. Run each microservice as a Deployment. Expose its Pods through a `ClusterIP` Service and have other microservices use the Service’s DNS name.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Run each microservice as a Deployment. Expose its Pods through a `ClusterIP` Service and have other microservices use the Service’s DNS name.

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

</details>

---

### Exam 6 · Q78

Your product team wants a stateless, distributed service on Google Kubernetes Engine (GKE) to add or remove replicas automatically as customer demand changes. The feature goes live in two weeks, so you want to minimize implementation changes.

Load tests show that CPU utilization rises as demand increases. The containers already have CPU requests configured, and the application exports no custom metrics.

What should you do?

- A. Configure a Vertical Pod Autoscaler to adjust resource requests based on a custom application metric.
- B. Configure a Horizontal Pod Autoscaler to adjust the Deployment’s replica count based on a custom application metric.
- C. Configure a Vertical Pod Autoscaler to adjust resource requests based on observed CPU usage.
- D. Configure a Horizontal Pod Autoscaler to adjust the Deployment’s replica count based on average CPU utilization.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Configure a Horizontal Pod Autoscaler to adjust the Deployment’s replica count based on average CPU utilization.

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

</details>

---

### Exam 6 · Q79

Your team is building an ecommerce website where signed-in users can add items to a shopping cart. The website must sign users out after 30 minutes of inactivity. When users sign in again, their carts must still contain the items they added.

How should you store session and cart information following Google Cloud recommended practices?

- A. Store session records in Memorystore for Redis with a 30-minute idle timeout. Store each user’s cart in Firestore under their account ID.
- B. Store each cart in a Cloud Storage object named after the current session ID.
- C. Store session records and shopping carts in BigQuery tables.
- D. Store session records and shopping carts in the application server’s local memory. Enable cookie-based session affinity on a global external Application Load Balancer.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Store session records in Memorystore for Redis with a 30-minute idle timeout. Store each user’s cart in Firestore under their account ID.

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

</details>

---

### Exam 6 · Q97

You run a web application on a GKE Standard cluster. Cloud Monitoring shows that the workload’s CPU utilization rises and falls with demand throughout the day. The application containers already have CPU requests configured.

You want to use the existing CPU utilization metric to adjust the number of application Pods automatically and have GKE adjust node capacity as needed. What should you do?

- A. Enable GKE Cluster Autoscaler on the node pool and configure a Horizontal Pod Autoscaler (HPA) that targets the workload’s CPU utilization.
- B. Enable CPU-based autoscaling directly on the node pool’s managed instance group (MIG) and use a Vertical Pod Autoscaler (VPA) to adjust the workload’s CPU requests.
- C. Enable GKE Cluster Autoscaler on the node pool and configure an HPA that targets a custom workload metric.
- D. Enable CPU-based autoscaling directly on the node pool’s MIG and specify minimum and maximum node counts.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Enable GKE Cluster Autoscaler on the node pool and configure a Horizontal Pod Autoscaler (HPA) that targets the workload’s CPU utilization.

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

</details>

---
