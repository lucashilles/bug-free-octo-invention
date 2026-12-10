# Domain 3 Study Guide — Configuring Cloud-Native Applications for Deployment

> Condensed from the 53-question bank in [`03-deploying-applications.md`](03-deploying-applications.md), written against the April 2026 exam guide (section 3: 3.1 Cloud Run, 3.2 GKE). Citations look like (Exam N · QM). Several scenarios repeat across exams, so look for paired citations. Traffic splitting for releases is covered in domain 1, and monitoring and troubleshooting in domain 4.

---

## 1. Deploying to Cloud Run: from source and through pipelines

### Key facts
- **`gcloud run deploy --source .`** deploys straight from the current directory. Cloud Build builds the code (with **Google Cloud buildpacks**, or your `Dockerfile` if there is one), pushes the image to an Artifact Registry repository (`cloud-run-source-deploy` by default) and deploys a new revision, all in one command. It's the fastest way to get a real backend running, for example to test an Apigee proxy end to end (Exam 6 · Q34).
- Buildpacks detect common languages (Python, Node.js, Go, Java, .NET, Ruby, PHP) from files such as `requirements.txt` or `package.json`, so no `Dockerfile` is needed (Exam 6 · Q34).
- **Cloud Run functions** are deployed from source too (`gcloud functions deploy --gen2`, or `gcloud run deploy --function`). They run on Cloud Run and use Eventarc for event triggers.
- A **Cloud Build pipeline** that builds an image must **push it to Artifact Registry before `gcloud run deploy --image=...`**. `docker build -t` only tags the image inside the build VM. The `images:` field pushes only after all steps finish, which is too late for a deploy step in the same build (Exam 5 · Q51).
- **The deploy step returns `PERMISSION_DENIED`** after earlier steps pass: check the IAM roles of the **service account that runs the build**. For `gcloud functions deploy --gen2` it needs the **Cloud Functions Developer** role (`roles/cloudfunctions.developer`) in the function's project, plus Service Account User on the runtime service account. For Cloud Run it's Cloud Run Developer or Admin (Exam 3 · Q41).
- **Cloud Deploy promotion between targets** (Dev → Test → Prod): the recommended way to promote automatically after a successful rollout is a Cloud Deploy **`Automation` resource with a `promoteReleaseRule`**. Building your own promoter on Pub/Sub notifications (`clouddeploy-operations` or `cloud-builds`) is extra code, and the `cloud-builds` topic carries build events, not rollout events (Exam 4 · Q27).
- **Binary Authorization** lets only attested images run on GKE (and Cloud Run). For "only images that passed UAT may run in production": after UAT, a pipeline step **signs an attestation with a Cloud KMS key**, and the **production project's policy** has a cluster-specific rule that requires that attestation. Keys in Kubernetes Secrets and rules in the UAT project are wrong (Exam 5 · Q22).

### Decision rules
- "Quickest deploy of source code to Cloud Run" → **`gcloud run deploy --source .`**, not a local build and push or a ZIP in Cloud Storage (Exam 6 · Q34).
- Pipeline reaches the deploy step and the deploy fails → first check **was the image pushed?** and then **does the build's service account have the deploy role?** (Exam 5 · Q51), (Exam 3 · Q41).
- "Promote automatically after a successful rollout" with Cloud Deploy → **Automation + promoteReleaseRule** (Exam 4 · Q27).
- "Only images that passed X may run in prod" → **attestation signed with Cloud KMS + rule in the prod project's policy** (Exam 5 · Q22).

### Traps
- There is no "Cloud Run emulator" you can point a deployed Apigee proxy at. A local run can't test the deployed integration path (Exam 6 · Q34).
- Renaming the service to match the image name or removing `--allow-unauthenticated` doesn't fix a missing image (Exam 5 · Q51).
- Raising max instances, retrying tests with backoff or checking trigger parameters doesn't fix a permission error (Exam 3 · Q41).
- The `gke-deploy` builder deploying straight to Test bypasses Cloud Deploy's release tracking (Exam 4 · Q27).

---

## 2. Event-driven triggers: Eventarc and Pub/Sub

### Key facts
- **Eventarc** routes events from Google Cloud sources to a target such as a **Cloud Run service** (the *event receiver*), which gets each event as a **CloudEvent in an HTTP POST**. The trigger is configured separately from the application code, so a team can manage it and add event types later (Exam 4 · Q59), (Exam 6 · Q63).
- Eventarc trigger types:
  - **Direct events**, for example Cloud Storage `google.cloud.storage.object.v1.finalized`. Filters are the **bucket** and event type only, so the receiver must **check the object name** itself (Exam 4 · Q59).
  - **Cloud Audit Logs events** (`google.cloud.audit.log.v1.written`), filtered by `serviceName`, `methodName` and **`resourceName`** (exact match or path pattern). This can target **one exact object**, such as writes (`storage.objects.create`) to `daily-report.csv` (Exam 6 · Q63), or admin actions such as **`storage.buckets.create`** (Exam 6 · Q48). Admin Activity logs are always on; **Data Access logs** (object reads and writes) must be enabled first.
  - **Pub/Sub events** from a topic.
- **Object finalized** fires when an upload completes, including when a new version replaces an existing object. It's the event for "process the file when the upload completes" (Exam 4 · Q59), (Exam 6 · Q23).
- **Cloud Run functions triggers** (all Eventarc underneath): HTTP, Pub/Sub, Cloud Storage, **Firestore** (document created, updated, deleted, written) and other Eventarc events. "Email the customer when an order document is created" → a function **triggered by document creation** in the `orders` collection (Exam 6 · Q7).
- **Pub/Sub trigger** on a Cloud Run function: Pub/Sub delivers each message in the invocation, and the function scales to zero between messages. You don't create your own pull subscription in code (Exam 6 · Q71).
- **Pub/Sub push to Cloud Run:** create a **push subscription** with an **OIDC token** for a service account that has **`roles/run.invoker`**. Cloud Run acknowledges a message by returning **2xx**; anything else makes Pub/Sub retry. Event receivers should be **idempotent**, because delivery is at-least-once.
- **Internal ingress:** a Cloud Run service with ingress **Internal** accepts requests from the VPC and from some Google services (Pub/Sub, Eventarc, Cloud Scheduler, Cloud Tasks, Workflows) **only when they're in the same project or VPC Service Controls perimeter**. A Cloud Scheduler job in another project is blocked, so have it **publish to Pub/Sub** and use an **authenticated push subscription in the Cloud Run project** that targets the default **`run.app` URL** (Exam 5 · Q1).
- **Identity for the receiver's own API calls:** attach a **runtime service account** and use **Application Default Credentials**. Never create and distribute a service account key (Exam 6 · Q23).

### Trigger selector

| Need | Trigger | Source |
|---|---|---|
| New or replaced file in a bucket, receiver filters by name | Eventarc direct Cloud Storage `finalized` + name check in code | (Exam 4 · Q59) |
| Writes to **one exact object** only, no filtering in code | Eventarc **audit-log** trigger, `storage.objects.create` + exact `resourceName` | (Exam 6 · Q63) |
| Every bucket creation, as it happens | Eventarc **audit-log** trigger, `storage.buckets.create` | (Exam 6 · Q48) |
| Upload complete → process with a service account | Cloud Run function + Eventarc `finalized` + runtime SA and ADC | (Exam 6 · Q23) |
| New Firestore document → call an API | Cloud Run function with a **Firestore document-created** trigger | (Exam 6 · Q7) |
| Message on an existing topic, pay nothing when idle | Cloud Run function with a **Pub/Sub trigger** | (Exam 6 · Q71) |
| Schedule an internal-ingress service from another project | Scheduler → Pub/Sub → **push subscription in the Cloud Run project** | (Exam 5 · Q1) |

### Decision rules
- "Manage the trigger separately" or "add event types later" → **Eventarc → Cloud Run**, not a Firebase function or a direct trigger hard-wired to code (Exam 4 · Q59), (Exam 6 · Q63).
- "Exact object" and Data Access logs already enabled → **audit-log trigger with `resourceName`**; otherwise → **direct trigger + name check** (Exam 6 · Q63), (Exam 4 · Q59).
- "Each event, as soon as it's available" → an **event trigger**, not a log-based alert or metric (Exam 6 · Q48).
- "Least deployment effort" to react to a data change → a **managed trigger on that change**, not a new VM or a publisher added to the app (Exam 6 · Q7).
- Internal ingress blocks a caller → move the call to an **allowed source in the same project** (Pub/Sub push), don't loosen ingress (Exam 5 · Q1).

### Traps
- **Pub/Sub → Cloud Build** to run application code misuses a CI tool as a runtime (Exam 4 · Q59), (Exam 6 · Q63).
- **Log-based alerts and metric alerts** notify people; they're not an event-delivery pipeline (Exam 6 · Q48).
- **Cloud Scheduler polling every minute** is not "when each upload completes" (Exam 6 · Q23).
- `roles/run.developer` manages services; invoking needs **`roles/run.invoker`**. Switching ingress to "Internal and Cloud Load Balancing" breaks the "keep Internal" requirement (Exam 5 · Q1).
- A Pub/Sub trigger **plus** a separate pull subscription to the same topic processes messages twice and adds code (Exam 6 · Q71).

---

## 3. Exposing, versioning and securing APIs

### Key facts
- **API management layers:** **Apigee** (full platform: proxies, policies, API products, analytics, monetization), **API Gateway** (lightweight managed gateway for serverless backends, OpenAPI config) and **Cloud Endpoints** (ESPv2 proxy, OpenAPI config). All of them can authenticate callers and map API routes to backends.
- **Breaking API change:** keep the old backend for existing clients, deploy a **new backend for the new major version**, and expose **both versions** (`/v1/...`, `/v2/...`) through the gateway, which routes each version to its function. Don't branch inside one function or load-balance between incompatible versions (Exam 2 · Q34).
- **Apigee environments and environment groups:** a proxy is deployed to an **environment**; **hostnames belong to environment groups**. To give test and prod the same path on different hostnames, put each environment in **its own group** and assign each hostname **only to its group** (Exam 5 · Q14).
- **Public API with per-customer authorization:** put **Apigee** in front of the functions. It **validates customer tokens** (OAuthV2, VerifyJWT) from your identity provider, enforces **per-operation permissions**, and uses **HTTPS on both legs**. The backend requires authenticated invocation, and Apigee calls it with its own service account identity (Exam 6 · Q4).
- **One hostname, several independently deployed functions, routing by path in infrastructure:** an **external Application Load Balancer** with **one backend service (serverless NEG) per function** and a **URL map** that maps each path to its backend (Exam 4 · Q11), (Exam 6 · Q70).
- **CORS:** a page on `https://www.example.com` calling a function on `https://fn.example.com` is cross-origin. The function returns **`Access-Control-Allow-Origin: https://www.example.com`**, the exact page origin (Exam 2 · Q52).
- **Scan a deployed web app for XSS and vulnerable libraries:** **Web Security Scanner** (part of Security Command Center). Cloud Armor blocks traffic, Error Reporting groups exceptions, and Cloud Debugger was shut down in 2023 (Exam 1 · Q50).

### API exposure selector

| Need | Use | Not | Source |
|---|---|---|---|
| Old and new major versions side by side | Two backends + **versioned routes** in the gateway | One function with a version switch, LB traffic split | (Exam 2 · Q34) |
| Same path, separate test and prod hostnames | **One environment group per environment**, hostname on the group | Hostnames on environments, one shared group | (Exam 5 · Q14) |
| Per-customer authorization, encrypted end to end | **Apigee**: token validation + per-operation policy + HTTPS | IAM for customers, API key alone, Cloud Armor | (Exam 6 · Q4) |
| One hostname, path → separate function | **External ALB + URL map + one backend per function** | One function dispatching in code, direct function URLs | (Exam 4 · Q11), (Exam 6 · Q70) |
| Browser calls from one other origin | `Access-Control-Allow-Origin: <that origin>` | `*`, `https://*.example.com`, the function's own origin | (Exam 2 · Q52) |
| XSS and vulnerable library scan | **Web Security Scanner** | Cloud Armor, Error Reporting | (Exam 1 · Q50) |

### Decision rules
- "Breaking change, old clients keep working" → **new major version, both served, explicit routes** (Exam 2 · Q34).
- In Apigee, **hostname picks the environment group; base path picks the proxy** (Exam 5 · Q14).
- "Authorize each call for the signed-in customer" → **API management that validates user tokens**, not IAM grants to customers (Exam 6 · Q4).
- "Infrastructure selects the function by path" → **load balancer URL map** (Exam 4 · Q11), (Exam 6 · Q70).

### Traps
- An **API key** identifies a calling app, not a signed-in customer; it's not enough as the only credential (Exam 6 · Q4).
- **Cloud Armor** is a WAF and DDoS shield; it doesn't authorize users or scan code (Exam 6 · Q4), (Exam 1 · Q50).
- Two environments in one group with both hostnames lets each hostname reach both environments (Exam 5 · Q14).
- Cloud Run functions don't route requests between functions by version on their own (Exam 2 · Q34).

---

## 4. Deploying containerized applications to GKE

### Key facts
- **Deployment** = N interchangeable stateless replicas with rolling updates and self-healing. Use **one Deployment per microservice** so each has its own replica count (Exam 3 · Q53), (Exam 6 · Q74).
- **StatefulSet** = each replica keeps a **stable network identity** (ordinal hostname) and **its own PersistentVolumeClaim** across Pod replacements. ReplicaSet and ReplicationController (legacy) don't (Exam 1 · Q45).
- **Service** = a stable virtual IP plus a DNS name (`name.namespace.svc.cluster.local`) in front of a changing set of Pods. In-cluster clients **use the Service name as the hostname** (Exam 1 · Q11).
- **ClusterIP** (default) is reachable only inside the cluster. **NodePort** opens a port on every node. **LoadBalancer** provisions a Layer 4 load balancer with one IP per Service (Exam 2 · Q38), (Exam 3 · Q53), (Exam 6 · Q74).
- **One container per independently running component** (Apache, PHP, MySQL), each with its own probes, so Kubernetes can route and restart them separately. Don't stuff a whole stack into one container with a supervisor or Bash background jobs (Exam 2 · Q18).
- **Gateway API** on GKE provisions Google load balancers from `Gateway` + `HTTPRoute` resources. **`gatewayClassName: gke-l7-rilb`** gives a **regional internal Application Load Balancer** (one private IP, Layer 7 path routing), reachable from on-premises over Interconnect or VPN in the same region. External classes include `gke-l7-global-external-managed` (Exam 6 · Q73).
- An internal `LoadBalancer` Service (`networking.gke.io/load-balancer-type: "Internal"`) is a **Layer 4 passthrough** load balancer: one IP per Service and no path routing (Exam 6 · Q73).
- **GKE Autopilot** manages nodes for you. To run on **Arm**, request it in the Pod spec: the **`Scale-Out` ComputeClass** and **`kubernetes.io/arch: arm64`**. Autopilot provisions matching nodes; no node pools, taints or new cluster needed (Exam 6 · Q33).
- **GKE nodes are Compute Engine VMs**, so they use **Compute Engine quota**. An `insufficient regional quota ... resource "CPUS"` error is fixed by a **Compute Engine CPU quota increase** for that region (Exam 1 · Q34).

### Object selector

| Need | Object | Source |
|---|---|---|
| Stateless replicas, own replica count per microservice | **Deployment** | (Exam 3 · Q53), (Exam 6 · Q74) |
| Stable identity + own disk per replica | **StatefulSet** | (Exam 1 · Q45) |
| Stable in-cluster address | **ClusterIP Service** + DNS name | (Exam 1 · Q11), (Exam 3 · Q53), (Exam 6 · Q74) |
| One private IP, path routing to several Services | **Gateway (`gke-l7-rilb`) + HTTPRoute** | (Exam 6 · Q73) |
| Arm Pods on Autopilot | **Scale-Out ComputeClass + arm64** | (Exam 6 · Q33) |

### Decision rules
- "Own replica count" + "same address as Pods change" + "in-cluster only" → **Deployment + ClusterIP Service + Service DNS name** (Exam 3 · Q53), (Exam 6 · Q74).
- "Each replica keeps its own identity and disk" → **StatefulSet** (Exam 1 · Q45).
- "Several Services behind one IP by HTTP path" → **Layer 7: Gateway + HTTPRoute** (or Ingress), not Layer 4 Services (Exam 6 · Q73).
- Autopilot + special hardware → **ask for it in the workload manifest** (ComputeClass, node selectors) (Exam 6 · Q33).
- Quota error naming CPUS, disks or IPs → **Compute Engine quota** (Exam 1 · Q34).

### Traps
- **Bare Pods** have no replica management or self-healing (Exam 3 · Q53), (Exam 6 · Q74).
- **Ingress for in-cluster service-to-service calls** is the wrong tool; Ingress and Gateway are for traffic from outside the cluster (Exam 3 · Q53), (Exam 6 · Q74).
- Cloud DNS A records or Endpoints objects for in-cluster discovery add layers; Kubernetes DNS already does it (Exam 1 · Q11).
- One Service selecting Pods of two Deployments mixes them behind one address with no path routing (Exam 6 · Q73).
- Taints and tolerations repel or allow Pods on existing nodes; they don't create Arm nodes (Exam 6 · Q33).
- "Request a GKE quota increase" for a CPU shortfall: there is no separate GKE CPU quota (Exam 1 · Q34).

---

## 5. Configuration, storage and secrets on GKE

### Key facts
- **Config files on an existing NFS share:** a **PersistentVolume** pointing at the NFS export, a **PersistentVolumeClaim** bound to it, mounted in the Pod. An `ENTRYPOINT` script reads and validates the config before starting the server. Baking it into the image with `COPY` freezes a snapshot; a node startup script couples config to nodes; `gcloud storage cp` is for Cloud Storage, not NFS (Exam 2 · Q45).
- **Grow a volume:** raise **`spec.resources.requests.storage` on the PVC**. With the Persistent Disk CSI driver and a StorageClass that has `allowVolumeExpansion: true`, Kubernetes resizes the disk (if needed) and the file system. Editing the PV's capacity, recreating Pods or running `fdisk` doesn't (Exam 5 · Q11).
- **Credentials at runtime, most secure:** store them in **Secret Manager**, grant an **IAM service account** access, run the Pod as a **Kubernetes ServiceAccount**, and link the two with **Workload Identity Federation for GKE**. No exported keys, short-lived tokens (Exam 4 · Q28).
- A **Kubernetes Secret** is only base64-encoded and readable through the API server. **Application-layer secrets encryption** with Cloud KMS encrypts Secrets at rest in etcd, but they're still served by the API server. **Cloud KMS** stores keys, not secrets (Exam 4 · Q28).
- **ConfigMaps** hold non-secret configuration as env vars or files; ConfigMap volumes are read-only.

### Decision rules
- Config already lives on NFS → **mount it (PV + PVC)**, don't copy it (Exam 2 · Q45).
- Volume needs more space → **edit the PVC's request** (Exam 5 · Q11).
- Secret on GKE → **Secret Manager + Workload Identity Federation for GKE** (Exam 4 · Q28).

### Traps
- Any option that **exports a service account JSON key** into the container is wrong (Exam 4 · Q28).
- Editing the **PV** instead of the **PVC**: Kubernetes then sees nothing to resize (Exam 5 · Q11).

---

## 6. Kubernetes health checks and Pod lifecycle

### Key facts
- **readinessProbe** decides whether the Pod is in the Service's endpoints, so it controls **whether load-balanced traffic reaches it**. "Use `/healthz` to decide when the Pod can receive requests" → `readinessProbe: httpGet: {path: /healthz, port: 80}`. On GKE, Ingress and Gateway health checks are also derived from the readiness probe (Exam 1 · Q10).
- **livenessProbe** makes the kubelet **restart a container** that is stuck (Exam 2 · Q18), (Exam 4 · Q4).
- **startupProbe** holds off liveness and readiness checks until startup succeeds. It's the fix when **variable startup time trips the liveness probe** (Exam 4 · Q19).
- Probe handlers: `httpGet`, `tcpSocket`, `exec`, `grpc`. Key fields: `initialDelaySeconds`, `periodSeconds`, `failureThreshold`, `timeoutSeconds`.
- **Lifecycle hooks:** `postStart` runs once after the container starts; **`preStop`** runs before the container is stopped, **including when a liveness probe failure kills it**. "Detect a stuck connection pool after startup, then run a cleanup script before the restart" → **livenessProbe that fails on that fault + `preStop` `exec` hook** (Exam 4 · Q4).
- **Termination:** Kubernetes runs `preStop`, sends **SIGTERM**, waits `terminationGracePeriodSeconds` (default 30 s), then sends SIGKILL. To close database connections cleanly during rollouts, the **application must handle SIGTERM** (Exam 4 · Q33).

### Probe selector

| Need | Use | Source |
|---|---|---|
| Send traffic only when the app can serve | **readinessProbe** | (Exam 1 · Q10), (Exam 2 · Q18) |
| Restart a hung container | **livenessProbe** | (Exam 2 · Q18), (Exam 4 · Q4) |
| Slow or variable startup trips liveness | **startupProbe** | (Exam 4 · Q19) |
| Cleanup inside the container before it stops | **preStop** hook (`exec`) | (Exam 4 · Q4) |
| Close connections during rollouts | **SIGTERM handler** in the app | (Exam 4 · Q33) |

### Decision rules
- "Ready to receive requests" → **readiness**; "restart if unresponsive" → **liveness**; "slow to start" → **startup** (Exam 1 · Q10), (Exam 2 · Q18), (Exam 4 · Q19).
- "Detect after startup" means a **recurring probe**, not an initContainer or `postStart`, which run once (Exam 4 · Q4).
- "Graceful shutdown" → **handle SIGTERM in code** first; extra time or hooks don't help an app that ignores the signal (Exam 4 · Q33).

### Traps
- `healthCheck:` and `loadbalancerHealthCheck:` aren't Pod spec fields (Exam 1 · Q10).
- Lengthening the liveness `initialDelaySeconds` slows detection of real hangs on every start; a readiness probe or more CPU doesn't stop the restarts (Exam 4 · Q19).
- Liveness probes that check an **external dependency** restart every Pod when that dependency is down. Use them only for faults a restart fixes, as in (Exam 4 · Q4) where the database is healthy.
- Raising `terminationGracePeriodSeconds`, adding a PodDisruptionBudget or a `preStop` that kills the app doesn't make the app close its connections (Exam 4 · Q33).

---

## 7. Rollouts and voluntary disruptions

### Key facts
- **RollingUpdate** knobs: **`maxSurge`** = extra Pods above `replicas`; **`maxUnavailable`** = Pods allowed below it. **`maxSurge: 1`, `maxUnavailable: 0`** starts a new Pod and removes an old one only once the new one is Ready. **`Recreate`** kills all old Pods first and has no surge or unavailable settings (Exam 1 · Q19).
- **Compute Engine MIG rolling updates** use the same two knobs. "Stay at or below the target size" (no extra cost) → **`maxSurge: 0`, `maxUnavailable: 1`**: one VM is replaced at a time and must pass its health check before the update continues (Exam 1 · Q59).
- **PodDisruptionBudget (PDB)** limits **voluntary evictions** (node drains, upgrades, cluster autoscaler scale-down). "During node drains, keep at least 10% of replicas" → PDB **`minAvailable: "10%"`** (Exam 5 · Q56). A PDB does **not** control the pace of a Deployment rollout; `maxSurge`/`maxUnavailable` do (Exam 4 · Q20).
- **Risky new revision on an existing Deployment:** keep the Deployment and its rolling update; a PDB (`minAvailable: "80%"`) protects against evictions that overlap the release. Don't convert to a StatefulSet; an HPA scale-down policy `value` must be greater than 0 (Exam 4 · Q20).
- **Route a canary by device OS:** GKE with **Cloud Service Mesh** can match the **`User-Agent` header** and send matching requests to the new version; rollback is a route change. Cloud Run tags, App Engine IP splits and weighted splits can't select by OS (Exam 4 · Q21).

### Decision rules
- "Keep existing replicas until the new one is healthy" → **surge 1, unavailable 0**; "don't exceed target size" → **surge 0, unavailable 1** (Exam 1 · Q19), (Exam 1 · Q59).
- "Node drain" or "upgrade" + "keep N available" → **PDB** (Exam 5 · Q56).
- "Users with a given header / OS / device" → **header-based routing in a service mesh** (Exam 4 · Q21).

### Traps
- `Recreate` with `maxSurge`/`maxUnavailable` values is invalid (Exam 1 · Q19).
- `maxHealthy`/`maxUnhealthy` aren't MIG update settings (Exam 1 · Q59).
- Adding 10% more replicas, raising HPA `maxReplicas` or a VPA doesn't limit evictions (Exam 5 · Q56).

---

## 8. Autoscaling GKE workloads with the Horizontal Pod Autoscaler

### Key facts
- **HPA** changes the **number of Pods**; **VPA** changes **Pod CPU and memory requests**; **Cluster Autoscaler** changes the **number of nodes** (adds nodes when Pods are Pending, removes underused ones) (Exam 6 · Q97), (Exam 3 · Q60).
- HPA metric types: **Resource** (CPU or memory **utilization as a percentage of the container's requests**, so requests must be set), **Pods** and **Object** (custom metrics) and **External** (metrics from outside the cluster, such as **Pub/Sub `num_undelivered_messages`**) (Exam 3 · Q18), (Exam 3 · Q59).
- HPA spec: `scaleTargetRef`, **`minReplicas`**, **`maxReplicas`**, `metrics` (target such as `averageUtilization: 60`), and optional `behavior` (`scaleUp`/`scaleDown` policies and `stabilizationWindowSeconds`; scale-down waits 300 s by default).
- **Stateless service, CPU tracks load, requests already set, little time** → **HPA on average CPU utilization**. A custom-metric HPA needs new instrumentation, and VPA resizes Pods rather than adding them (Exam 3 · Q18), (Exam 6 · Q78).
- **Internal stateless service that must scale fast** → **HPA + ClusterIP Service** (Exam 2 · Q38).
- **Pub/Sub workers with bursty backlogs** → **HPA on the subscription backlog as an external metric**. CPU can drop while messages still wait (Exam 3 · Q59).
- **Pods and nodes both follow demand** → **HPA + Cluster Autoscaler** on the node pool. Don't autoscale the node pool's MIG directly (Exam 6 · Q97).
- **Regional cluster, survive a zone outage, unpredictable load, little admin:** **one multi-zone node pool** + **Pod topology spread constraints** across zones, and **Cluster Autoscaler + HPA** (Exam 3 · Q60).

### Autoscaler selector

| Signal / need | Use | Source |
|---|---|---|
| CPU tracks demand, minimal change | **HPA, CPU utilization** | (Exam 3 · Q18), (Exam 6 · Q78) |
| Queue backlog drives work | **HPA, External metric (Pub/Sub backlog)** | (Exam 3 · Q59) |
| Pods and nodes | **HPA + Cluster Autoscaler** | (Exam 6 · Q97), (Exam 3 · Q60) |
| Fast scaling, in-cluster callers | **HPA + ClusterIP** | (Exam 2 · Q38) |
| Right-size Pod requests | VPA (not for bursts) | (Exam 3 · Q59) |

### Decision rules
- "Number of Pods / replicas" → **HPA**; "size of Pods" → **VPA**; "nodes" → **Cluster Autoscaler** (Exam 6 · Q97).
- "Messages waiting" → **external metric**, not CPU (Exam 3 · Q59).
- "Release soon, as few changes as possible" → the **built-in CPU metric** (Exam 3 · Q18), (Exam 6 · Q78).
- Zone failure + autoscaling + less admin → **multi-zone pool + topology spread + both autoscalers** (Exam 3 · Q60).

### Traps
- **VPA `Off` mode** only recommends; it scales nothing (Exam 3 · Q59).
- **MIG autoscaling on a GKE node pool** fights Cluster Autoscaler (Exam 6 · Q97), (Exam 3 · Q60).
- One single-zone node pool per zone means more pools to manage; alerts plus a manual script is not autoscaling (Exam 3 · Q60).
- Don't run HPA and VPA on the same CPU or memory metric.

---

## 9. App Engine and Compute Engine deployment settings

### Key facts
- **App Engine custom domain** (`www.example.com`): **verify the domain in Google Search Console**, **map the hostname** in App Engine, and publish the **CNAME** it generates (pointing at `ghs.googlehosted.com`). Not an A record to a "single global IP", and not `dispatch.yaml`, which routes between services inside the app (Exam 1 · Q47).
- **App Engine standard scaling:** automatic (F classes), **basic** and **manual** (B classes). "Scale with demand, at most 5 instances" on a B class → **`basic_scaling: max_instances: 5`** (optionally `idle_timeout`). Manual scaling runs a fixed `instances` count; `min_pending_latency` belongs to automatic scaling (Exam 1 · Q58).
- **Compute Engine configuration by metadata:** the app reads values from the **metadata server** at runtime. Pick the scope that matches what varies: **instance template metadata** for one value per MIG (Exam 1 · Q51); **project metadata** when each environment is its own project (Exam 2 · Q12).
- **MIG rolling update** knobs are covered in lesson 7 (Exam 1 · Q59).

### Decision rules
- Custom domain on App Engine → **verify + map + CNAME** (Exam 1 · Q47).
- B instance class + an upper bound → **basic scaling `max_instances`** (Exam 1 · Q58).
- Same image, different config per group or per project → **template or project metadata** (Exam 1 · Q51), (Exam 2 · Q12).

### Traps
- Startup scripts with hardcoded values, Bigtable or a persistent disk for small config values (Exam 1 · Q51).
- Inferring the environment from the project name in a startup script is brittle; setting metadata on every VM is repetitive (Exam 2 · Q12).

---

## 10. Application state and data in deployment scenarios

### Key facts
- **Large uploads (up to 1 GB), least ops:** the backend issues **Cloud Storage signed URLs** and clients upload **directly to Cloud Storage**. No upload server, no credentials sent to clients (Exam 1 · Q52).
- **Firestore, unbounded children** (comments per article): store each child as a **document in a subcollection** under the parent. Arrays in the parent hit the 1 MiB document limit (Exam 2 · Q36).
- **Spanner write hotspots:** keys that **increase monotonically** (timestamps, sequential IDs, time-ordered UUIDs) send all inserts to the end of the key space, so adding capacity doesn't help. Use **UUIDv4**, a hash prefix or bit-reversed sequences (Exam 2 · Q14).
- **Sessions vs carts:** session records with an idle timeout in **Memorystore for Redis** (TTL reset on activity); carts that must survive sign-out in **Firestore** keyed by account ID. Local memory plus session affinity loses data when an instance goes away (Exam 6 · Q79).

### Decision rules
- Big files from clients → **signed URLs** (Exam 1 · Q52).
- Unbounded one-to-many in Firestore → **subcollection** (Exam 2 · Q36).
- Throughput flat as Spanner grows → **check for monotonically increasing keys** (Exam 2 · Q14).
- Short-lived state → **Memorystore**; durable per-user state → **Firestore** (Exam 6 · Q79).

### Traps
- One bucket and service account per user, with keys sent to clients (Exam 1 · Q52).
- Document IDs appended to an array on the parent still grow the parent without limit (Exam 2 · Q36).
- Column types (`STRING` vs `NUMERIC`, `INT64`) and `LIKE` vs `STARTS_WITH` don't limit write throughput (Exam 2 · Q14).
- BigQuery for sessions, or a cart object named after a session ID that ends at sign-out (Exam 6 · Q79).

---

## ⚠️ Questionable answers

| Item | Issue |
|---|---|
| **(Exam 4 · Q20)** | Keys "rolling update + PodDisruptionBudget `minAvailable: 80%`" for limiting the impact of a risky revision. A PDB only limits voluntary evictions, not the rollout itself; the rollout pace comes from `maxSurge`/`maxUnavailable` (set `maxUnavailable: 20%` for 80% availability). The explanation says so; the key is only the best of the options offered. |
| **(Exam 2 · Q34)** | Keys **Cloud Endpoints** for exposing two API versions. Endpoints still works, but **API Gateway** and **Apigee** are Google's main API-management products today. If one of them is offered with the same versioned routes, treat it as the same answer. |

---

## Last-minute cheat sheet

- Source to Cloud Run fastest → **`gcloud run deploy --source .`** (buildpacks + Cloud Build) (Exam 6 · Q34).
- Deploy step fails → image **not pushed**, or build SA **missing the deploy role** (Exam 5 · Q51), (Exam 3 · Q41).
- Cloud Deploy auto-promotion → **Automation + promoteReleaseRule** (Exam 4 · Q27).
- Only UAT-passed images in prod → **KMS-signed attestation + rule in the prod policy** (Exam 5 · Q22).
- Bucket file events → **Eventarc → Cloud Run**; exact object → **audit-log trigger with `resourceName`** (Exam 4 · Q59), (Exam 6 · Q63).
- Bucket creation events → **Eventarc audit-log trigger `storage.buckets.create`** (Exam 6 · Q48).
- Firestore doc created → **function with Firestore trigger**; topic message → **function with Pub/Sub trigger** (Exam 6 · Q7), (Exam 6 · Q71).
- Upload complete + identity → **`finalized` trigger + runtime SA + ADC**, no keys (Exam 6 · Q23).
- Internal ingress, caller in another project → **Pub/Sub push subscription in the Cloud Run project** (Exam 5 · Q1).
- Breaking API change → **new version alongside old, versioned routes** (Exam 2 · Q34).
- Apigee hostnames → **on environment groups**, one group per environment (Exam 5 · Q14).
- Per-customer authorization → **Apigee token validation + per-operation policy + HTTPS** (Exam 6 · Q4).
- Path → separate function → **ALB URL map, one backend per function** (Exam 4 · Q11), (Exam 6 · Q70).
- CORS → **exact page origin** (Exam 2 · Q52); XSS scan → **Web Security Scanner** (Exam 1 · Q50).
- Microservice on GKE → **Deployment + ClusterIP Service + DNS name** (Exam 3 · Q53), (Exam 6 · Q74), (Exam 1 · Q11).
- Own identity + disk per replica → **StatefulSet** (Exam 1 · Q45).
- One private IP + path routing → **Gateway `gke-l7-rilb` + HTTPRoute** (Exam 6 · Q73).
- Autopilot Arm → **Scale-Out ComputeClass + arm64** (Exam 6 · Q33); CPU quota error → **Compute Engine quota** (Exam 1 · Q34).
- Config on NFS → **PV + PVC**; grow volume → **edit PVC** (Exam 2 · Q45), (Exam 5 · Q11).
- Secrets → **Secret Manager + Workload Identity Federation for GKE** (Exam 4 · Q28).
- Traffic gate → **readiness**; restart → **liveness**; slow boot → **startup** (Exam 1 · Q10), (Exam 2 · Q18), (Exam 4 · Q19).
- Cleanup before restart → **liveness + preStop**; graceful shutdown → **handle SIGTERM** (Exam 4 · Q4), (Exam 4 · Q33).
- Keep old Pods until new is healthy → **surge 1, unavailable 0**; MIG without extra VMs → **surge 0, unavailable 1** (Exam 1 · Q19), (Exam 1 · Q59).
- Node drains → **PDB**; PDB doesn't pace rollouts (Exam 5 · Q56), (Exam 4 · Q20).
- Canary by OS → **Cloud Service Mesh `User-Agent` routing** (Exam 4 · Q21).
- Pod count on CPU → **HPA**; backlog → **HPA external metric**; nodes → **+ Cluster Autoscaler** (Exam 3 · Q18), (Exam 6 · Q78), (Exam 3 · Q59), (Exam 6 · Q97).
- Fast internal scaling → **HPA + ClusterIP** (Exam 2 · Q38); zone-resilient → **multi-zone pool + topology spread + autoscalers** (Exam 3 · Q60).
- App Engine domain → **verify + map + CNAME**; cap at 5 → **basic_scaling max_instances** (Exam 1 · Q47), (Exam 1 · Q58).
- VM config → **template metadata** per MIG, **project metadata** per environment project (Exam 1 · Q51), (Exam 2 · Q12).
- Big uploads → **signed URLs**; unbounded children → **subcollection**; Spanner hotspot → **monotonic keys**; sessions → **Memorystore**, carts → **Firestore** (Exam 1 · Q52), (Exam 2 · Q36), (Exam 2 · Q14), (Exam 6 · Q79).
