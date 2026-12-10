# Professional Cloud Developer — Practice Exam 3

60 questions.

## Question 1

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your ecommerce application receives purchase, change, and cancellation requests. Request volume fluctuates, but the backend can process only one operation at a time. The website must stay responsive during traffic spikes, and the backend must apply requests in the order they were generated. The backend must control when it fetches more work.

Which approach should you use?

- [x] A. Use a Pub/Sub pull subscription and a data store to track and enforce the request sequence.
- [ ] B. Use a Pub/Sub push subscription and a data store to track and enforce the request sequence.
- [ ] C. Send purchase requests and subsequent updates directly to the backend over WebSockets.
- [ ] D. Send purchase requests and subsequent updates directly to the backend through a REST API.

### Explanation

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

---

## Question 2

*Domain 2: Building and Testing Applications*

Your Cloud Run service calls a custom authentication service and stores transactional data in Spanner. You need to verify that the application can sustain **5,000 read transactions per second** and **1,000 write transactions per second**. The load-testing infrastructure must scale automatically, and you need to identify which component causes delays under load.

Which approach should you use?

- [ ] A. Use Cloud Scheduler and Cloud Tasks to generate 60,000 task executions per minute for 10 minutes. Analyze the results in Cloud Monitoring.
- [ ] B. Launch a single Compute Engine VM from a Cloud Marketplace LAMP image. Generate test traffic with ApacheBench and investigate latency with Cloud Trace.
- [ ] C. Deploy a request-generating test harness to Cloud Run. Use VPC Flow Logs in Cloud Logging to investigate performance.
- [x] D. Run distributed load tests with Locust or Apache JMeter on an autoscaling Google Kubernetes Engine (GKE) cluster. Use Cloud Trace to identify bottlenecks.

### Explanation

**Correct Answer**

**D. Run distributed load tests with Locust or Apache JMeter on an autoscaling Google Kubernetes Engine (GKE) cluster. Use Cloud Trace to identify bottlenecks.**

**Exam Reasoning Explanation**

The test needs to generate the required mix of reads and writes without the load generator becoming the bottleneck. Distributed workers on GKE provide scalable test capacity. Cloud Trace shows where sampled requests spend time across the service’s dependencies.

**Key Exam Clues**

  * **“5,000 read transactions per second”** and **“1,000 write transactions per second”** require measuring successful throughput for each operation separately.

  * **“Must scale automatically”** applies to the load generators as well as the infrastructure hosting them.

  * **“Which component causes delays”** calls for timing data from individual steps along the request path.

**Why This Is Correct**

Configure GKE to scale load-generator Pods and add node capacity as needed. Run the test through the normal authentication path and measure successful transactions, latency, and errors. Instrument the calls to the authentication service and Spanner so Cloud Trace can show how much time each step contributes.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** A single Cloud Tasks queue dispatches at most 500 tasks per second. The proposed rate of 60,000 per minute would require multiple queues, and the dispatch count alone does not verify successful read and write throughput.

  * **Option B — Violates Requirement.** ApacheBench can send concurrent requests, and Cloud Trace can help diagnose latency. The single VM still has fixed capacity, so the load generator can become the bottleneck and the test infrastructure cannot autoscale as configured.

  * **Option C — Technically Possible but Not Best.** A Cloud Run test harness can generate requests, but VPC Flow Logs summarize network flows. They do not show how much of an application request was spent in authentication or a Spanner transaction.

**Exam Trap**

Concurrent requests from one machine can produce substantial load. Autoscaling requires the test infrastructure to add capacity as demand increases.

**Foundation Concept**

Load-test results show throughput, latency, and errors across the workload. Distributed traces explain where individual sampled requests spent their time.

**Real-World Connection**

The team ramps both transaction rates toward their targets. If write throughput levels off while latency rises, it compares authentication and Spanner spans to see where requests are waiting.

**Memory Hook**

Scale the generators, count successful transactions, and trace the delays.

**30-Second Exam Takeaway**

Use distributed workers on autoscaling GKE to generate the required read and write mix. Verify successful throughput for each operation and use Cloud Trace spans to isolate bottlenecks.

**Official References**

  * [Google Cloud — Horizontal Pod autoscaling on GKE ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/horizontalpodautoscaler)

  * [Google Cloud — Distributed tracing on Cloud Run ](https://docs.cloud.google.com/run/docs/trace)

  * [Google Cloud — Cloud Tasks quotas and dispatch limits ](https://docs.cloud.google.com/tasks/docs/quotas)

  * [**Apache HTTP Server — ApacheBench and request concurrency**](https://httpd.apache.org/docs/current/programs/ab.html)

---

## Question 3

*Domain 2: Building and Testing Applications*

Your development teams build Docker images using several open-source Linux distributions. You need to scan the finished images for known vulnerabilities when the teams publish them to your company’s registry. You want a managed solution that lets teams keep their existing build workflows and choice of base images.

What should you do?

- [ ] A. Trigger a Cloud Run function on each source-code check-in and have it scan the repository for CVEs.
- [ ] B. Review Cloud Build output in Cloud Monitoring to determine whether a build used vulnerable software.
- [ ] C. Restrict Docker builds to base images that have commercial support.
- [x] D. Enable automatic vulnerability scanning with Artifact Analysis for the Artifact Registry repositories where the teams publish their images.

### Explanation

**Correct Answer**

**D. Enable automatic vulnerability scanning with Artifact Analysis for the Artifact Registry repositories where the teams publish their images.**

**Exam Reasoning Explanation**

The scan must examine the finished image, including the packages inherited from its base image and those added during the build. Artifact Analysis scans new images as they are pushed to Artifact Registry, so teams can keep their existing build workflows.

**Key Exam Clues**

  * **“Finished images”** identifies the built artifact as the scan target.

  * **“When the teams publish them”** points to automatic scanning on push.

  * **“Existing build workflows and choice of base images”** favors a managed scanner that supports multiple Linux distributions.

**Why This Is Correct**

Enable the Container Scanning API in the project and ensure scanning is enabled for the relevant Artifact Registry repositories. Artifact Analysis checks supported packages in newly pushed images against vulnerability data. It reports findings, including CVE IDs where available, against the image digest.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** A source scan can catch some dependency issues early. It cannot reliably establish which operating system packages ended up in the built image.

  * **Option B — Different Use Case.** Build output can show whether a build completed or report findings from a scanner that already ran. Reviewing that output does not scan the image.

  * **Option C — Violates Requirement.** Restricting base images limits the teams’ choices. Commercial support also gives no assurance that a published image has been scanned for known vulnerabilities.

**Exam Trap**

Automatic scanning is keyed to the image digest. Adding a new tag to the same image does not trigger a fresh scan.

**Foundation Concept**

Artifact Registry stores the image. Artifact Analysis reports known vulnerabilities in supported packages. A separate enforcement policy determines whether findings should block deployment.

**Real-World Connection**

One team publishes a Debian-based image and another publishes an Alpine-based image. With automatic scanning enabled, both teams can review findings for supported packages in Artifact Registry after pushing their images.

**Memory Hook**

Push the image to Artifact Registry. Review its findings in Artifact Analysis.

**30-Second Exam Takeaway**

Use Artifact Analysis automatic scanning when you need managed vulnerability checks on images published to Artifact Registry. Check the supported distributions and package types to confirm coverage for your base images.

**Official References**

  * [Google Cloud — Enable automatic vulnerability scanning ](https://docs.cloud.google.com/artifact-analysis/docs/enable-automatic-scanning)

  * [Google Cloud — Container scanning and supported packages ](https://docs.cloud.google.com/artifact-analysis/docs/container-scanning-overview)

  * [Google Cloud — Transition from Container Registry to Artifact Registry ](https://docs.cloud.google.com/artifact-registry/docs/transition/transition-from-gcr)

---

## Question 4

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your company is choosing a database for customer purchase history. A purchase must appear in the customer’s query results immediately after the write succeeds. Customers need to sort their history by different purchase fields, and different purchase types can have different sets of fields.

Which storage option meets all three requirements?

- [ ] A. Store purchases in Firestore in Datastore mode and run global queries with read consistency set to `EVENTUAL`.
- [x] B. Store purchases as documents in Firestore in Native mode and query them using indexed fields.
- [ ] C. Store purchases in a fixed set of relational columns in Cloud SQL and retrieve them with SQL `SELECT` queries.
- [ ] D. Store purchases as Cloud Storage objects and retrieve them by object name.

### Explanation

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

---

## Question 5

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are building a browser-based JavaScript application that saves files to each user’s Google Drive. Before saving a file, the application must request the user’s permission to call the Google Drive API on their behalf.

Which credential should you create for the application?

- [x] A. Create an OAuth 2.0 client ID for a web application.
- [ ] B. Create an IAM service account for the application.
- [ ] C. Create an API key for the Google Drive API.
- [ ] D. Create a SAML assertion for the application.

### Explanation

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

---

## Question 6

*Domain 2: Building and Testing Applications*

Your team uses a Git repository, Cloud Build, and Artifact Registry for its CI/CD pipeline. Each new Git tag triggers Cloud Build to run unit tests, build a Docker container image, and publish it to Artifact Registry. The final pipeline stage must release the image to a production Google Kubernetes Engine (GKE) cluster.

The release must keep the service available, automatically validate the candidate before it serves user traffic, and support a quick rollback if problems arise. Which deployment approach should you use?

- [ ] A. Trigger another Cloud Build job to deploy the image with `kubectl`, then have engineers run canary checks before expanding the rollout.
- [ ] B. Trigger a Spinnaker pipeline to run an A/B test with two live user groups, then promote the candidate if it performs better.
- [ ] C. Trigger another Cloud Build job to deploy the image with `kubectl` and mirror production requests to the candidate for shadow testing.
- [x] D. Trigger a Spinnaker pipeline to run automated canary analysis with test traffic, then promote the candidate only if it passes.

### Explanation

**Correct Answer**

**D. Trigger a Spinnaker pipeline to run automated canary analysis with test traffic, then promote the candidate only if it passes.**

**Exam Reasoning Explanation**

The deciding requirement is that automated validation must control whether the candidate reaches users. Spinnaker can compare the candidate with the stable version and use the result to gate promotion. The stable version continues serving users during the test.

**Key Exam Clues**

  * **“Keep the service available”** means the stable version should continue serving while the candidate is evaluated.

  * **“Automatically validate the candidate before it serves user traffic”** calls for test traffic and an automated pass/fail decision.

  * **“Support a quick rollback”** favors keeping the stable version ready so traffic can be switched back quickly.

**Why This Is Correct**

Spinnaker’s Canary Analysis stage uses Kayenta to compare metrics from the candidate and a baseline. Configure the pipeline to send test traffic to both, evaluate metrics such as error rate and latency, and promote the candidate only after a passing result. If the check fails, the pipeline stops promotion. Keeping the stable version available during the rollout also lets you redirect traffic quickly if problems surface after promotion.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** `kubectl` can deploy and roll back a Kubernetes workload. This option assigns the canary checks to engineers, leaving validation manual.

  * **Option B — Violates Requirement.** One of the live user groups receives responses from the candidate during the A/B test, before pre-release validation is complete.

  * **Option C — Technically Possible but Not Best.** Shadow testing sends copies of production requests to the candidate while users continue to receive stable responses. The described job would still need automated evaluation, a promotion decision, and rollback orchestration.

**Exam Trap**

A production canary often receives traffic from a small percentage of users. When validation must happen before user exposure, run the canary analysis with controlled test traffic first.

**Foundation Concept**

A canary is a limited deployment of a candidate version. An automated canary analysis compares that version with a baseline and produces a result the release pipeline can use to decide whether to proceed.

**Real-World Connection**

A GKE delivery pipeline can run synthetic requests against both versions and compare their latency and error rates. Readiness checks help ensure the candidate can accept traffic at promotion, and keeping stable replicas running gives the team a fast way to restore service if metrics worsen afterward.

**Memory Hook**

Test the candidate, compare it with the baseline, and promote on a pass.

**30-Second Exam Takeaway**

Choose Spinnaker’s automated canary analysis when a GKE release must pass validation before reaching users. Use test traffic for that validation and keep the stable version available for a quick rollback.

**Official References**

  * [**Spinnaker — Canary Analysis and Kubernetes rollback stages.**](https://spinnaker.io/docs/reference/pipeline/stages/)

  * [Spinnaker — How canary judgment works. ](https://spinnaker.io/docs/guides/user/canary/judge/)

  * [Kubernetes — Canary deployments and rollback. ](https://kubernetes.io/docs/tutorials/stateless-application/canary-deployment/)

  * [Kubernetes Gateway API — HTTP request mirroring. ](https://gateway-api.sigs.k8s.io/guides/user-guides/http-request-mirroring/)

---

## Question 7

*Domain 4: Integrating Applications with Google Cloud Services*

Your operations team needs a script that inventories Bigtable instances, Memorystore for Redis instances, and databases hosted on Cloud SQL instances in a Google Cloud project. Users will supply a filter expression in Google Cloud CLI syntax, using fields available in the relevant list results. You want to minimize custom filtering code. How should the script retrieve and filter the inventory?

- [ ] A. Query Bigtable through its HBase-compatible client, Memorystore through Redis commands, and Cloud SQL through a MySQL connection. Combine the results and apply the filter to the combined inventory.
- [x] B. Use `gcloud bigtable instances list`, `gcloud redis instances list`, and `gcloud sql databases list`. Pass the expression through `--filter` on each applicable list command, then combine and display the matching results.
- [ ] C. Use the Google Cloud CLI to list the resources, then implement filtering in the script and evaluate the expression against the combined inventory.
- [ ] D. Query Bigtable through its HBase-compatible client, Memorystore through Redis commands, and Cloud SQL through a MySQL connection. Filter each result set separately, then combine and display the matches.

### Explanation

**Correct Answer**

**B. Use**`**gcloud bigtable instances list**`**,**`**gcloud redis instances list**`**, and**`**gcloud sql databases list**`**. Pass the expression through**`**--filter**`**on each applicable list command, then combine and display the matching results.**

**Exam Reasoning Explanation**

The script needs to discover Google Cloud resources and evaluate an expression that already uses Google Cloud CLI syntax. The list commands support `--filter`, so the script can focus on discovering resources and combining the matches.

**Key Exam Clues**

  * **“In a Google Cloud project”** points to resource inventory through Google Cloud management interfaces.

  * **“Databases hosted on Cloud SQL instances”** means the script must enumerate Cloud SQL instances before listing the databases on each one.

  * **“Google Cloud CLI syntax”** and **“minimize custom filtering code”** point to the built-in `--filter` flag.

**Why This Is Correct**

List Bigtable instances in the target project and run the Memorystore list command for the relevant regions. Discover the project’s Cloud SQL instances with `gcloud sql instances list`, then run `gcloud sql databases list --instance=INSTANCE_ID` for each instance. Pass the applicable expression with `--filter` to each inventory command and combine the returned matches.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** HBase, Redis, and MySQL clients work with resources or endpoints the script already knows about. Combining their results leaves project-wide instance discovery unresolved.

  * **Option C — Technically Possible but Not Best.** The CLI retrieves the right resources, but implementing a filter evaluator in the script duplicates functionality already provided by `--filter`.

  * **Option D — Incorrect.** Filtering the results separately still requires the script to discover the project’s Bigtable, Memorystore, and Cloud SQL instances through a management interface.

**Exam Trap**

Cloud SQL instance discovery and database enumeration are separate operations. `gcloud sql databases list` requires an instance ID, so a project-wide database inventory needs a loop over the project’s Cloud SQL instances.

**Foundation Concept**

Management interfaces enumerate cloud resources. Database clients connect to known endpoints to work with the data and objects hosted there.

**Real-World Connection**

Request `--format=json` for machine-readable output. A script can then attach the region or parent instance to each match before producing a combined report.

**Memory Hook**

List instances, scope child resources, and filter with `--filter`.

**30-Second Exam Takeaway**

Use the Google Cloud CLI list commands with `--filter` for resource inventory. Account for region scope in Memorystore and supply an instance ID for each Cloud SQL database listing.

**Official References**

  * [Google Cloud CLI — List Bigtable instances. ](https://docs.cloud.google.com/sdk/gcloud/reference/bigtable/instances/list)

  * [Google Cloud CLI — List Memorystore for Redis instances. ](https://docs.cloud.google.com/sdk/gcloud/reference/redis/instances/list)

[Google Cloud CLI — List Cloud SQL instances in a project. ](https://docs.cloud.google.com/sdk/gcloud/reference/sql/instances/list)

  * [Google Cloud CLI — List and filter databases on a Cloud SQL instance. ](https://docs.cloud.google.com/sdk/gcloud/reference/sql/databases/list)

---

## Question 8

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your website runs on Google Kubernetes Engine (GKE) behind an external Application Load Balancer managed by GKE Ingress. You are deploying a European edition with its own Kubernetes Service and domain name. Both domains must use the **same load balancer and external IP address**. How should you configure routing?

- [x] A. Add a rule to the existing Ingress that matches the European domain and routes requests to the European website’s Service.
- [ ] B. Create a second Ingress and set its `kubernetes.io/ingress.global-static-ip-name` annotation to the existing external IP address.
- [ ] C. Create a Service of type `LoadBalancer` for the European website and set its `spec.loadBalancerIP` to the existing external IP address.
- [ ] D. Create a second Ingress with a host rule that matches the European domain and routes requests to the European website’s Service.

### Explanation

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

---

## Question 9

*Domain 2: Building and Testing Applications*

Your Cloud Build pipeline performs several tasks, including copying files to Compute Engine VMs. One build step generates a flat file that multiple later steps need to read during the same build run.

Where should the pipeline store the generated file?

- [ ] A. Use `curl` to send the file contents to a separate web server with an HTTP `POST`. Have later build steps retrieve the contents with an HTTP `GET`.
- [ ] B. Write the file contents to Compute Engine instance metadata. Have later build steps retrieve the contents from that metadata.
- [ ] C. Upload the file to a Cloud Storage object with `gcloud storage cp`. Have later build steps download the same object.
- [x] D. Write the file under `/workspace`. Have later build steps read it from the same path.

### Explanation

**Correct Answer**

**D. Write the file under**`**/workspace**`**. Have later build steps read it from the same path.**

**Exam Reasoning Explanation**

The file is shared within one Cloud Build run. Cloud Build provides `/workspace` as a shared volume, so each step can access files written there by earlier steps without transferring them to another service.

**Key Exam Clues**

  * **“One build step generates a flat file”** identifies a file-based handoff.

  * **“Multiple later steps”** means separate builder containers need a shared path.

  * **“During the same build run”** makes build-scoped storage sufficient.

**Why This Is Correct**

Cloud Build mounts `/workspace` into the build steps and retains its contents for the duration of the build. Write the file to a path such as `/workspace/generated.txt` and have each consuming step read that path after the generating step completes.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** A web server could persist the contents, but it adds a network dependency and requires the pipeline to manage access to that server.

  * **Option B — Different Use Case.** Compute Engine metadata supplies key-value settings to VMs. The file needs to pass between Cloud Build steps, so using VM metadata would add an unnecessary dependency on the deployment target.

  * **Option C — Technically Possible but Not Best.** Cloud Storage is useful when a file must outlive the build or be shared across builds. Within one run, it adds an upload, downloads, and storage permissions.

**Exam Trap**

Each build step runs in its own container. Put files needed by later steps in a shared volume such as `/workspace`. If steps can run concurrently, use `waitFor` to make the consuming step wait for the file to be generated.

**Foundation Concept**

`/workspace` is shared across steps in one build. Files that must survive the build need persistent storage.

**Real-World Connection**

A generation step writes a deployment manifest to `/workspace/deployment.txt`. A validation step checks it, and a later deployment step reads the same file to determine which files to copy to the VMs.

**Memory Hook**

Same build, shared file, `/workspace`.

**30-Second Exam Takeaway**

Use `/workspace` to pass files between Cloud Build steps in the same run. Make sure the producing step completes before dependent steps read the file.

**Official References**

  * [Google Cloud — Pass data between Cloud Build steps ](https://docs.cloud.google.com/build/docs/configuring-builds/pass-data-between-steps)

  * [Google Cloud — Cloud Build configuration schema and step dependencies ](https://docs.cloud.google.com/build/docs/build-config-file-schema)

  * [Google Cloud — Compute Engine VM metadata ](https://docs.cloud.google.com/compute/docs/metadata/overview)

  * [Google Cloud — Transition from gsutil to gcloud storage ](https://docs.cloud.google.com/storage/docs/gsutil-transition-to-gcloud)

---

## Question 10

*Domain 2: Building and Testing Applications*

You use Cloud Build to prepare new container images for Google Kubernetes Engine (GKE). The pipeline builds the application from source, runs unit and integration tests in separate steps, and pushes the image to Artifact Registry. The Python web application uses this Dockerfile:
    
          1. FROM python:3.7-alpine
      2. COPY . /app
      3. WORKDIR /app
      4. RUN pip install -r requirements.txt
      5. CMD ["gunicorn", "-w", "4", "main:app"]

Builds are taking longer than expected. Which two changes should you make to reduce build time? **(Choose two.)**

- [x] A. Configure Cloud Build to run on a machine type with more vCPUs.
- [ ] B. Store the application source in Cloud Storage and add a build step to download it with `gcloud storage cp`.
- [ ] C. Change the base image to `ubuntu:latest` and install Python 3.7 with the operating system’s package manager.
- [x] D. Make a previously built image available to Docker and reference it with `--cache-from` in the Cloud Build configuration.
- [ ] E. Run a private Docker registry on a Compute Engine VM in your VPC and push the finished images there.

### Explanation

**Correct Answer**

**A. Configure Cloud Build to run on a machine type with more vCPUs.**

**D. Make a previously built image available to Docker and reference it with**`**--cache-from**`**in the Cloud Build configuration.**

**Exam Reasoning Explanation**

The two changes address different sources of build time. More vCPUs can shorten CPU-bound build and test steps. Docker layer caching avoids repeating work when a layer’s inputs match a previous build.

**Key Exam Clues**

  * **“Unit and integration tests in separate steps”** identifies work that can benefit from more CPU when it is compute-bound.

  * **“New container images”** suggests repeated builds in which some Docker layers may stay the same.

  * **“**`**RUN pip install -r requirements.txt**`**”** identifies a dependency installation step whose output can be cached.

**Why This Is Correct**

**A** lets you select a higher-vCPU Cloud Build machine type, such as `E2_HIGHCPU_8`. Compare total build duration because a nondefault machine type can add startup time in the default pool. **D** lets Docker reuse valid layers from a prior image. Make that image available to the builder, then pass it to `--cache-from`.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Technically Possible but Not Best.** Downloading the source from Cloud Storage changes how the build obtains its inputs. It adds a transfer and leaves image building and testing unchanged.

  * **Option C — Technically Possible but Not Best.** The Python base image already includes the interpreter. Installing Python separately adds build work, and `ubuntu:latest` can change between builds. Python 3.7 in this legacy Dockerfile has reached end of life.

  * **Option E — Technically Possible but Not Best.** Hosting a registry on a VM changes the image destination and adds maintenance. It does not accelerate compilation or tests, and it does not enable layer reuse on its own.

**Exam Trap**

The Dockerfile copies the entire source tree before running `pip install`. A source change can invalidate the dependency layer even when `requirements.txt` is identical. To improve cache reuse, copy `requirements.txt` and install dependencies before copying the remaining source.

**Foundation Concept**

Cloud Build machine sizing affects how quickly work executes. Docker’s layer cache affects how much work needs to execute.

**Real-World Connection**

A team measures step durations and finds that tests are CPU-bound and dependency installation repeats after source-only changes. It increases build-worker CPU and places dependency installation before the source copy so Docker can reuse that layer.

**Memory Hook**

Give CPU-bound steps more CPU. Reuse layers with unchanged inputs.

**30-Second Exam Takeaway**

Use a higher-vCPU Cloud Build machine for compute-bound work and `--cache-from` for repeat Docker builds. Put stable dependency steps before frequently changing source layers.

**Official References**

  * [Google Cloud — Increase vCPU for Cloud Build runs ](https://docs.cloud.google.com/build/docs/optimize-builds/increase-vcpu-for-builds)

  * [Google Cloud — Best practices for speeding up builds ](https://docs.cloud.google.com/build/docs/optimize-builds/speeding-up-builds)

  * [Docker — Optimize cache usage in builds ](https://docs.docker.com/build/cache/optimize/)

  * [Python — Version support status ](https://devguide.python.org/versions/)

---

## Question 11

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Several development teams manage their own Google Cloud projects from local workstations using the Google Cloud CLI. Each developer needs the permissions required for their team’s work and the identifier used to set the default project in the CLI. You want to simplify access administration as team membership changes. What should you do?

- [ ] A. Create a Google group for each team, add its developers, grant the group the required IAM roles on the team’s projects, and share the project numbers.
- [ ] B. Grant each developer the required IAM roles on the team’s projects and share the project numbers.
- [ ] C. Grant each developer the required IAM roles on the team’s projects and share the project IDs.
- [x] D. Create a Google group for each team, add its developers, grant the group the required IAM roles on the team’s projects, and share the project IDs.

### Explanation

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

---

## Question 12

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

An application uses loosely coupled services coordinated by an orchestrator running on Compute Engine. Two versions of a backend service must remain available during a rollout. When you launch a new VM, you want to select which version it calls without rebuilding the VM image or adding a startup script. How should you configure the new VMs?

- [ ] A. Set a guest operating system environment variable with the target endpoint and have the orchestrator read it at runtime.
- [ ] B. Store the target endpoint in a Compute Engine label and have the orchestrator retrieve the label through the Compute Engine API.
- [x] C. Set the version-specific endpoint as custom instance metadata and have the orchestrator read it from the metadata server at runtime.
- [ ] D. Configure all orchestrators to use a fixed hostname and port, then replace the service behind that endpoint with the new version.

### Explanation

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

---

## Question 13

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are building a stateless HTTP backend for a single-player mobile game. Player activity varies throughout the day and night, with quiet periods and sudden bursts of requests. You want the backend to add capacity during spikes and avoid paying for excess compute when traffic drops. Which platform should you use?

- [ ] A. Deploy the backend on Compute Engine using an unmanaged instance group.
- [x] B. Deploy the backend as a Cloud Run service.
- [ ] C. Deploy the backend on Compute Engine using a managed instance group with autoscaling.
- [ ] D. Deploy the backend on Google Kubernetes Engine (GKE) with cluster autoscaling enabled.

### Explanation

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

---

## Question 14

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are deploying microservices to a Google Kubernetes Engine (GKE) Standard cluster. Each service needs access to a different set of Google Cloud APIs. Your team has already granted the required permissions to dedicated IAM service accounts. You must reuse those accounts and authenticate the workloads without distributing service account keys.

What should you do? **(Choose two.)**

- [x] A. Grant each workload’s Kubernetes ServiceAccount `roles/iam.workloadIdentityUser` on its corresponding IAM service account. Annotate the Kubernetes ServiceAccount with the IAM service account’s email.
- [ ] B. Have each workload retrieve its IAM service account key from Secret Manager and use the key to authenticate to Google Cloud APIs.
- [ ] C. Create keys for the IAM service accounts and store them centrally in Secret Manager for the workloads.
- [x] D. Enable Workload Identity Federation for GKE on the Standard cluster and configure the node pools that run these workloads to use the GKE metadata server.
- [ ] E. Grant the required API permissions to the service account attached to the GKE nodes and have the workloads use that identity.

### Explanation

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

---

## Question 15

*Domain 2: Building and Testing Applications*

Your team maintains a legacy .NET Framework application that runs on Windows Server and changes infrequently. A recent update must pass through test, staging, and production with the same operating system, runtime, and dependencies. You want to keep deployment costs down and avoid repeating host setup in each environment. Company policy requires the application to run directly on VMs. What should you do?

- [ ] A. Migrate the application to modern .NET, deploy it to Cloud Run, and use revisions to represent each environment.
- [ ] B. Deploy the application with Microsoft Web Deploy to Compute Engine VMs created from the latest patched Windows Server image in each environment.
- [ ] C. Use Cloud Build to package the application for Google Kubernetes Engine (GKE), with a separate namespace for each environment.
- [x] D. Use Cloud Build to create a versioned custom Compute Engine image for each release build. Promote the same image through test, staging, and production.

### Explanation

**Correct Answer**

**D. Use Cloud Build to create a versioned custom Compute Engine image for each release build. Promote the same image through test, staging, and production.**

**Exam Reasoning Explanation**

The team needs to reproduce the Windows host as well as the application. A custom VM image captures the tested operating system, runtime, and installed dependencies in one artifact. Building it once avoids repeating host setup at each stage.

**Key Exam Clues**

  * **“Same operating system, runtime, and dependencies”** points to an artifact that includes the application and its host baseline.

  * **“Avoid repeating host setup”** favors promoting one image through the pipeline.

  * **“Run directly on VMs”** points to a Compute Engine OS image.

**Why This Is Correct**

Use Cloud Build to orchestrate preparation of a Windows build VM with the application, .NET Framework runtime, and required dependencies. Prepare the VM for imaging with `GCESysprep`, then create a named custom image from its boot disk. Reference that exact image version in each environment so production boots from the artifact that passed testing.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** Cloud Run runs the application in a container. Migrating to modern .NET also adds implementation work.

  * **Option B — Technically Possible but Not Best.** Web Deploy can synchronize application content and IIS configuration. Selecting the latest Windows image independently at each stage can introduce differences in OS patches or installed dependencies.

  * **Option C — Violates Requirement.** GKE namespaces organize Kubernetes workloads. The application would still run in a container.

**Exam Trap**

Selecting the latest image at every stage can resolve to a different image between testing and production. Pin the exact image version that passed testing.

**Foundation Concept**

A custom Compute Engine OS image is a reusable boot disk artifact. It captures the installed application and its host dependencies so new VMs start from the same baseline.

**Real-World Connection**

Record the image version in the release pipeline and use it in each environment’s VM configuration. Supply environment-specific settings, such as database endpoints, at deployment time so the same tested image can move through every stage.

**Memory Hook**

Bake the Windows image once. Promote that exact version.

**30-Second Exam Takeaway**

For a legacy Windows application that must run directly on VMs, build a versioned custom Compute Engine image. Promote the same image through every environment to preserve the tested OS, runtime, and dependencies.

**Official References**

  * [Google Cloud — Create custom Windows Server images. ](https://docs.cloud.google.com/compute/docs/instances/windows/creating-windows-os-image)

  * [Google Cloud — Cloud Build builders and Google Cloud CLI steps. ](https://docs.cloud.google.com/build/docs/cloud-builders)

  * [Microsoft Learn — Web Deploy and IIS synchronization. ](https://learn.microsoft.com/en-us/iis/publish/using-web-deploy/introduction-to-web-deploy)

  * [Google Cloud — Container deployment on GKE and Cloud Run. ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/gke-and-cloud-run)

---

## Question 16

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

A new container image has passed pre-production tests and is ready for release to Google Kubernetes Engine (GKE). Your test environment could not reproduce production load. You need to expose the new version to real traffic in stages and increase its traffic share automatically only while performance stays within acceptable limits. What should you do?

- [ ] A. Apply a Kubernetes `RollingUpdate` with `kubectl`. Monitor performance in Cloud Monitoring and have an operator run `kubectl rollout undo` if problems appear.
- [ ] B. Use a continuous delivery pipeline for a blue/green deployment. Check the green environment’s metrics in Cloud Monitoring, then switch all production traffic to it in one step.
- [ ] C. Use weighted traffic splitting in Cloud Load Balancing. Have operators review Cloud Monitoring dashboards and increase the new version’s traffic share in stages.
- [x] D. Use a continuous delivery pipeline for a canary deployment. Route a small share of production traffic to the new version and automatically advance through larger traffic shares when Cloud Monitoring checks pass.

### Explanation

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

---

## Question 17

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your website runs on Cloud Run with request-based billing. During traffic spikes, requests wait while new instances start. Each instance queries a database during startup to load non-sensitive configuration and a small set of reference data. Both are fixed for the lifetime of a release. What should you do to reduce the delay?

- [x] A. Include the configuration and reference data in the container image at build time so each instance can read them locally.
- [ ] B. Terminate the container process when a request times out or encounters an error so Cloud Run starts a replacement instance.
- [ ] C. Query the database for the configuration and reference data as each instance starts, then cache the results for later requests.
- [ ] D. Return the HTTP response first and perform as much of the remaining processing as possible in the same instance afterward.

### Explanation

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

---

## Question 18

*Domain 3: Configuring Cloud-Native Applications for Deployment*

A stateless, distributed service runs as a Deployment on Google Kubernetes Engine (GKE). You need to adjust the number of Pods automatically as demand changes. Load tests show that CPU utilization rises with request volume, and the containers already define CPU requests. The release is in two weeks, so you want to make as few changes as possible. What should you do?

- [ ] A. Configure a Horizontal Pod Autoscaler to scale on a custom application metric.
- [ ] B. Configure a Vertical Pod Autoscaler to adjust Pod CPU requests based on observed CPU usage.
- [ ] C. Configure a Vertical Pod Autoscaler to scale on a custom application metric.
- [x] D. Configure a Horizontal Pod Autoscaler to scale on average CPU utilization.

### Explanation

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

---

## Question 19

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

When an employee submits a timesheet, your payroll application must notify the employee and manager by email, send the timesheet to a payroll vendor’s API, and forward it to a data warehouse for headcount planning. The steps can run in any order, and each team owns its step’s error handling. You want teams to add future steps without changing the submission component. What should you do?

- [x] A. Publish one event per submission to a shared Pub/Sub topic. Create a separate subscription to that topic for each downstream step.
- [ ] B. Deploy a Cloud Run function for each step. Have the submission component invoke each function, which calls its downstream system.
- [ ] C. Create a separate Pub/Sub topic and subscription for each step. Have the submission component publish the timesheet to every step’s topic.
- [ ] D. Deploy a coordinator on Google Kubernetes Engine (GKE). Have it call each downstream system and wait for success before starting the next step.

### Explanation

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

---

## Question 20

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are designing an application with stateless HTTP microservices that must run both in Google Cloud and in your on-premises VMware environment. The services must add replicas as request volume rises. You want to use Google-managed capabilities where available and minimize the autoscaling infrastructure your team maintains. What should you do?

- [x] A. Create GKE clusters in both environments as part of a GKE Enterprise fleet. Deploy the microservices with Knative serving in each cluster.
- [ ] B. Create GKE clusters in both environments as part of a GKE Enterprise fleet. Use Cloud Build to release the microservices as standard Kubernetes Deployments.
- [ ] C. Use GKE in Google Cloud and operate an open-source Kubernetes cluster on-premises. Distribute traffic between the environments with an external load balancer.
- [ ] D. Create GKE clusters in both environments as part of a GKE Enterprise fleet. Install and operate open-source Istio as a multicluster service mesh.

### Explanation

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

---

## Question 21

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your CI/CD pipeline publishes container images to Artifact Registry and deploys them to Google Kubernetes Engine (GKE). You need to block images with known critical vulnerabilities at deployment time. The pipeline must make the decision automatically, without a manual review for each release. What should you do?

- [ ] A. Enable automatic image scanning. Review each image’s vulnerability findings in Artifact Registry, create an attestation after manual approval, and require that attestation with Binary Authorization.
- [x] B. Enable automatic image scanning. Have the pipeline query vulnerability findings through the Container Analysis API, attest only to images that pass, and require that attestation with Binary Authorization.
- [ ] C. Use Web Security Scanner to crawl the application. Review application logs, attest to images that appear to pass, and require that attestation with Binary Authorization.
- [ ] D. Use Web Security Scanner to crawl the application. Review findings on the scan details page, attest to images that appear to pass, and require that attestation with Binary Authorization.

### Explanation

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

---

## Question 22

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

A zone failure made your Google Kubernetes Engine (GKE) cluster’s Kubernetes API unavailable. You need a production configuration that keeps the Kubernetes API reachable and minimizes disruption to users if any one zone fails again. What should you deploy?

- [ ] A. A zonal GKE cluster with worker nodes distributed across multiple zones.
- [ ] B. An on-premises Kubernetes cluster using Google Distributed Cloud.
- [x] C. A regional GKE cluster with worker nodes distributed across multiple zones.
- [ ] D. A zonal GKE cluster with all worker nodes in the control plane’s zone.

### Explanation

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

---

## Question 23

*Domain 4: Integrating Applications with Google Cloud Services*

Your team needs to process messages from a Pub/Sub topic and store the results. Each published message must produce exactly one stored result, even if Pub/Sub redelivers it. You want to meet this requirement with minimal operational overhead and processing cost. What should you do?

- [x] A. Run a Dataflow streaming pipeline in exactly-once mode. Read the messages with Apache Beam `PubsubIO` and write the results to a sink that supports exactly-once writes.
- [ ] B. Process the messages with a Cloud Run function. Append the results to a BigQuery staging table and run a separate deduplication job.
- [ ] C. Stream the messages into Bigtable with Dataflow. Run a second Dataflow pipeline to deduplicate the stored records.
- [ ] D. Run a streaming job on a Managed Service for Apache Spark cluster and append the processed results directly to storage.

### Explanation

**Correct Answer**

**A. Run a Dataflow streaming pipeline in exactly-once mode. Read the messages with Apache Beam**`**PubsubIO**`**and write the results to a sink that supports exactly-once writes.**

**Exam Reasoning Explanation**

The requirement applies to the stored result. Dataflow can deduplicate Pub/Sub redeliveries within the pipeline, and an exactly-once sink preserves that guarantee at the destination. One pipeline handles both steps without a separate cleanup job.

**Key Exam Clues**

  * **“Even if Pub/Sub redelivers it”** means the pipeline must handle repeated delivery of the same message.

  * **“Exactly one stored result”** makes the sink’s write semantics part of the decision.

  * **“Minimal operational overhead and processing cost”** favors using built-in deduplication in a single pipeline.

**Why This Is Correct**

In exactly-once streaming mode, Dataflow’s Pub/Sub connector deduplicates redeliveries by Pub/Sub message ID by default. Use a compatible sink to preserve that guarantee when committing the result. For BigQuery, Apache Beam’s `BigQueryIO` with `STORAGE_WRITE_API` is one such option.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Technically Possible but Not Best.** A staging table can contain duplicates until the cleanup job runs. That job adds processing and another component to operate.

  * **Option C — Technically Possible but Not Best.** The second Dataflow pipeline adds processing and storage overhead. The first pipeline can handle redelivery deduplication before writing to a compatible sink.

  * **Option D — Technically Possible but Not Best.** A Spark streaming job can process the messages. The direct append described here leaves redelivery and write retries unaddressed, so the team would need to configure those guarantees separately.

**Exam Trap**

Exactly-once results do not mean your transform code executes only once. Dataflow can retry a transform, so any external side effect inside it needs its own protection against duplicates.

**Foundation Concept**

A Pub/Sub redelivery carries the same message ID. If a publisher sends the same business event twice as two separate messages, those messages can have different IDs. Deduplicating those requires a stable event identifier, such as a transaction ID passed as a message attribute.

**Real-World Connection**

For an ingestion pipeline writing to BigQuery, test that retrying a delivery leaves one stored result. Then test duplicate publishing separately if the producer can submit the same business event more than once.

**Memory Hook**

Deduplicate in the pipeline. Commit once at the sink.

**30-Second Exam Takeaway**

Use a single Dataflow pipeline in exactly-once mode with `PubsubIO` and an exactly-once-capable sink. This handles Pub/Sub redelivery without adding a separate deduplication job.

**Official References**

  * [Google Cloud — Pub/Sub input and message deduplication in Dataflow. ](https://docs.cloud.google.com/dataflow/docs/concepts/streaming-with-cloud-pubsub)

  * [Google Cloud — Dataflow exactly-once processing, sinks, and side effects. ](https://docs.cloud.google.com/dataflow/docs/concepts/exactly-once)

  * [Google Cloud — BigQuery write modes for Dataflow. ](https://docs.cloud.google.com/dataflow/docs/guides/write-to-bigquery)

[Google Cloud — Managed Service for Apache Spark on clusters. ](https://docs.cloud.google.com/managed-spark/docs/concepts/clusters-overview)

---

## Question 24

*Domain 4: Integrating Applications with Google Cloud Services*

An on-premises application uses a user-managed service account key to authenticate to Cloud Storage. It reaches Google APIs through Private Google Access over Dedicated Interconnect. The application successfully obtains a fresh OAuth 2.0 access token, but a request to read an existing object returns `403 Forbidden`. The response names the expected service account and says it lacks `storage.objects.get`. What is the most likely cause?

- [x] A. The service account’s predefined IAM role no longer grants the required object-read permission on the target resource.
- [ ] B. The folder structure changed, so the application is requesting an obsolete object path.
- [ ] C. A temporary Dedicated Interconnect outage is preventing the request from reaching Cloud Storage.
- [ ] D. The service account key was rotated, and the application is still using the retired key.

### Explanation

**Correct Answer**

**A. The service account’s predefined IAM role no longer grants the required object-read permission on the target resource.**

**Exam Reasoning Explanation**

The application obtained a token, reached Cloud Storage, and received a denial that names the expected identity and the required permission. Those clues point to IAM authorization on the target resource.

**Key Exam Clues**

  * **“Successfully obtains a fresh OAuth 2.0 access token”** shows that the credential exchange succeeded.

  * **“The response names the expected service account”** confirms which identity Cloud Storage evaluated.

  * **“Lacks**`**storage.objects.get**`**”** identifies the permission needed to read the object.

**Why This Is Correct**

Cloud Storage requires `storage.objects.get` to read an object. Check whether the predefined role includes that permission and whether its IAM binding applies to the target bucket or an ancestor. The error identifies the missing effective permission, while those checks help determine what changed.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Incorrect.** The object exists at the requested path. A missing object would typically return `404 Not Found` when the caller has the necessary access.

  * **Option C — Incorrect.** Cloud Storage returned a response identifying the caller and the denied permission. A link outage that prevented the request from reaching Cloud Storage would present as a connectivity failure.

  * **Option D — Incorrect.** A retired key would typically cause the token exchange to fail. The application obtained a fresh token successfully.

**Exam Trap**

Use the response details alongside the status code. Here, the named service account and `storage.objects.get` make the IAM diagnosis more specific than a generic `403`.

**Foundation Concept**

Authentication establishes the caller’s identity. Authorization determines whether that identity can perform a particular operation on a particular resource.

**Real-World Connection**

When investigating this error, use the service account, object path, and permission from the failed request to check the relevant IAM binding. This can expose a role granted on a different bucket or project.

**Memory Hook**

Token issued. Object read denied. Check IAM.

**30-Second Exam Takeaway**

When Cloud Storage names a valid service account and denies `storage.objects.get`, verify the role and its binding on the target resource. Successful token issuance and a Cloud Storage response help rule out stale credentials and loss of connectivity.

**Official References**

  * [Google Cloud — Troubleshoot Cloud Storage permission errors. ](https://docs.cloud.google.com/storage/docs/troubleshooting)

  * [**Google Cloud — Cloud Storage JSON API error codes.**](https://docs.cloud.google.com/storage/docs/json_api/v1/status-codes)

  * [Google for Developers — Service account OAuth token exchange and signing errors. ](https://developers.google.com/identity/protocols/oauth2/service-account)

  * [Google Cloud — Private Google Access for on-premises hosts. ](https://docs.cloud.google.com/vpc/docs/configure-private-google-access-hybrid)

---

## Question 25

*Domain 4: Integrating Applications with Google Cloud Services*

Your application uses a Cloud Storage client library to upload user images. Some uploads fail with `HTTP 504 Gateway Timeout`. You want the application to recover automatically from transient failures while the user is still in the upload flow. What should you do?

- [ ] A. Retry the upload after a fixed one-second delay whenever the client returns a `504`.
- [ ] B. Display a Retry button and ask the user to restart the upload after a timeout.
- [ ] C. Queue the failed upload and tell the user the application will retry in ten minutes.
- [x] D. Use bounded exponential backoff to retry transient upload failures, using the client library’s retry settings where supported.

### Explanation

**Correct Answer**

**D. Use bounded exponential backoff to retry transient upload failures, using the client library’s retry settings where supported.**

**Exam Reasoning Explanation**

Cloud Storage treats `504 Gateway Timeout` as retryable. An automatic retry can recover from a brief interruption. Increasing the delay between attempts reduces pressure on the service if the problem persists.

**Key Exam Clues**

  * **“Some uploads fail”** describes an intermittent problem.

  * **“HTTP 504 Gateway Timeout”** identifies a retryable response.

  * **“Still in the upload flow”** favors prompt automatic recovery with a limit on how long the user waits.

**Why This Is Correct**

Use exponential backoff with jitter and a retry deadline. Jitter varies the delay so clients that fail together are less likely to retry together. Use the library’s existing retry mechanism where available, and retry only when the upload can be repeated safely.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** A fixed delay can work for isolated failures, but clients that fail together may retry in sync and continue at the same rate.

  * **Option B — Violates Requirement.** A Retry button depends on the user noticing the failure and taking action.

  * **Option C — Different Use Case.** A queue supports deferred processing. A fixed ten-minute delay moves recovery outside the active upload flow and adds infrastructure.

**Exam Trap**

A timeout leaves the upload outcome uncertain. Cloud Storage may have committed the object before the response was lost. Design retries so another attempt cannot overwrite or duplicate a successful upload.

**Foundation Concept**

Exponential backoff increases the delay after each retryable failure. Jitter spreads attempts across clients, and a deadline bounds the total wait.

**Real-World Connection**

For a create-only upload, reuse the same object name and set the generation-match precondition to `0`. If a retry returns `412 Precondition Failed`, verify that the existing object matches the intended upload before reporting success.

**Memory Hook**

Retry transient failures. Space out attempts. Make writes safe to repeat.

**30-Second Exam Takeaway**

Retry Cloud Storage `504` responses with bounded exponential backoff and jitter. Use the client library’s built-in retry settings where supported and protect writes with an appropriate precondition.

**Official References**

  * [Google Cloud — Cloud Storage retry strategy and client-library defaults. ](https://docs.cloud.google.com/storage/docs/retry-strategy)

  * [**Google Cloud — Cloud Storage JSON API status codes and HTTP 504.**](https://docs.cloud.google.com/storage/docs/json_api/v1/status-codes)

  * [Google Cloud — Generation-match preconditions for object writes. ](https://docs.cloud.google.com/storage/docs/request-preconditions)

---

## Question 26

*Domain 4: Integrating Applications with Google Cloud Services*

You are building a mobile app that stores hierarchical data. Users must be able to edit records offline and synchronize their changes automatically when they reconnect. A backend service uses a dedicated service account to read and update those records. You want a managed database that can scale as adoption grows. Which database and IAM role should you use?

- [ ] A. Use Cloud SQL and grant the backend service account `roles/cloudsql.editor`.
- [x] B. Use Firestore in Native mode and grant the backend service account `roles/datastore.user`.
- [ ] C. Use Firestore in Datastore mode and grant the backend service account `roles/datastore.viewer`.
- [ ] D. Use Bigtable and grant the backend service account `roles/bigtable.viewer`.

### Explanation

**Correct Answer**

**B. Use Firestore in Native mode and grant the backend service account**`**roles/datastore.user**`**.**

**Exam Reasoning Explanation**

The mobile app needs built-in offline persistence and synchronization. The backend has a separate requirement to read and update stored records. Firestore in Native mode supports the mobile workflow, and `roles/datastore.user` gives the backend the necessary data access.

**Key Exam Clues**

  * **“Stores hierarchical data”** fits documents organized into collections and subcollections.

  * **“Synchronize their changes automatically when they reconnect”** points to the Firestore mobile SDK’s offline persistence.

  * **“Read and update those records”** requires write permissions as well as read permissions.

**Why This Is Correct**

Firestore in Native mode supports nested fields and subcollections. The Firebase mobile SDK can cache data, accept writes offline, and synchronize pending changes on reconnection. The backend uses its dedicated service account with `roles/datastore.user`, which grants document read and write permissions.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** Cloud SQL provides a relational database. The mobile app would need a separate offline sync layer, and `roles/cloudsql.editor` manages Cloud SQL resources rather than granting SQL-level write privileges.

  * **Option C — Violates Requirement.** Datastore mode uses the Datastore API and lacks the Firestore mobile client features needed for offline sync. The Viewer role also lacks update permissions.

  * **Option D — Violates Requirement.** Bigtable can scale to high throughput, but the app would need to build its own offline sync. The Bigtable Viewer role also lacks write access.

**Exam Trap**

The `datastore` prefix in `roles/datastore.user` also applies to Firestore in Native mode. Choose the database mode for the client capabilities and the IAM role for the backend operations.

**Foundation Concept**

Firestore Security Rules govern mobile client access to documents. IAM governs access through server client libraries, so the backend service account needs its own role.

**Real-World Connection**

An inspection app can store a report as a document and its checklist items in a subcollection. An inspector can update items offline, and the backend can add enrichment fields after the changes synchronize.

**Memory Hook**

Native mode syncs mobile edits. `datastore.user` lets the backend write.

**30-Second Exam Takeaway**

Use Firestore in Native mode for hierarchical mobile data with built-in offline synchronization. Grant the backend service account `roles/datastore.user` when it needs to read and update documents.

**Official References**

  * [**Firebase — Firestore offline persistence and synchronization.**](https://firebase.google.com/docs/firestore/manage-data/enable-offline)

  * [Google Cloud — Firestore data model and hierarchical subcollections. ](https://docs.cloud.google.com/firestore/native/docs/data-model)

  * [Google Cloud — Firestore IAM roles for server client libraries. ](https://docs.cloud.google.com/firestore/native/docs/security/iam)

  * [Google Cloud — Firestore APIs and Datastore compatibility limits. ](https://docs.cloud.google.com/datastore/docs/firestore-or-datastore)

---

## Question 27

*Domain 4: Integrating Applications with Google Cloud Services*

You created a Linux Compute Engine VM today. A typo in a boot-time configuration file is the only change you made. The VM now stops in emergency mode before its network services start. You have the local administrative credentials needed for recovery. How should you correct the file?

- [ ] A. Connect with a remote desktop client and edit the file in the guest OS.
- [ ] B. Connect to the VM through SSH and edit the file from the terminal.
- [ ] C. Download the file with `scp`, correct it locally, and upload the replacement.
- [x] D. Enable interactive serial console access, connect to the VM, and correct the file from the recovery shell.

### Explanation

**Correct Answer**

**D. Enable interactive serial console access, connect to the VM, and correct the file from the recovery shell.**

**Exam Reasoning Explanation**

The VM has reached a recovery shell, but guest networking and SSH are unavailable. Compute Engine’s interactive serial console provides a way to reach the shell and repair the file during boot.

**Key Exam Clues**

  * **“Stops in emergency mode”** means the VM has reached a point where local recovery is possible.

  * **“Before its network services start”** rules out ordinary SSH, SCP, and remote desktop access.

  * **“Local administrative credentials”** lets you authenticate if the recovery shell prompts for a login.

**Why This Is Correct**

Enable interactive serial console access for the VM and connect to serial port 1 through the Google Cloud console or `gcloud compute connect-to-serial-port`. Use the recovery shell to correct the configuration file, then verify that Linux boots normally.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** A remote desktop client requires a running desktop service and a network path to the guest. Neither is available in this boot state.

  * **Option B — Incorrect.** A normal SSH connection requires the guest’s SSH daemon to be running. The VM stops before that daemon starts.

  * **Option C — Incorrect.** SCP transfers files over SSH, so it depends on the same unavailable guest service.

**Exam Trap**

Viewing serial port output helps you diagnose the boot failure. To issue commands and edit the file, use the **interactive** serial console.

**Foundation Concept**

The serial console connects to a virtual serial port and can accept input during early boot. It works independently of the guest’s SSH daemon.

**Real-World Connection**

A typo in `/etc/fstab` can put Linux into emergency mode when a required mount fails. Use the console to confirm the failing entry, correct it from the recovery shell, and verify normal startup.

**Memory Hook**

Boot stops before SSH? Use the interactive serial console.

**30-Second Exam Takeaway**

Choose Compute Engine’s interactive serial console when Linux reaches a recovery shell before starting network services. It gives you a way to edit the configuration file and verify the repair.

**Official References**

  * [Google Cloud — Enable and use the interactive serial console. ](https://docs.cloud.google.com/compute/docs/troubleshooting/troubleshooting-using-serial-console)

[**Google Cloud — Troubleshoot SSH and guest daemon startup.**](https://docs.cloud.google.com/compute/docs/troubleshooting/troubleshooting-ssh-errors)

  * [Google Cloud — Transfer files to Linux VMs with SCP. ](https://docs.cloud.google.com/compute/docs/instances/transfer-files)

  * [Google Cloud — Remote Desktop Protocol connection requirements. ](https://docs.cloud.google.com/compute/docs/instances/connecting-to-windows)

---

## Question 28

*Domain 4: Integrating Applications with Google Cloud Services*

Your application stores user files in an existing Cloud Storage bucket with a flat namespace. At signup, each user’s subdirectory must appear in folder listings before the user uploads any files. What should the application do?

- [ ] A. Create a zero-byte object named `users/USER_ID` and grant it the `WRITER` ACL permission.
- [ ] B. Create a zero-byte object named `users/USER_ID` and set its `Content-Type` to `CLOUDSTORAGE_FOLDER`.
- [x] C. Create a zero-byte object named `users/USER_ID/`, including the trailing slash.
- [ ] D. Upload a temporary object under `users/USER_ID/` and immediately delete it.

### Explanation

**Correct Answer**

**C. Create a zero-byte object named**`**users/USER_ID/**`**, including the trailing slash.**

**Exam Reasoning Explanation**

A flat-namespace bucket stores object names. Folder-aware tools interpret slashes in those names as directory separators. A zero-byte object ending in `/` gives the user’s prefix a persistent placeholder before any files exist.

**Key Exam Clues**

  * **“Existing Cloud Storage bucket with a flat namespace”** points to simulated folders based on object names.

  * **“At signup”** means the application must create the placeholder explicitly.

  * **“Before the user uploads any files”** means the prefix must remain visible without any user content.

**Why This Is Correct**

Create `users/USER_ID/` as an empty object. The trailing slash marks the folder prefix, and the object remains available for listings. The Google Cloud console uses the same convention when it creates an empty simulated folder.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** `users/USER_ID` has no trailing slash, so it represents an ordinary object at that path. The `WRITER` ACL permission applies to buckets and cannot be assigned to an object.

  * **Option B — Incorrect.** `Content-Type` describes an object’s media type. Setting it to `CLOUDSTORAGE_FOLDER` leaves the object name and its folder-listing behavior unchanged.

  * **Option D — Incorrect.** The temporary object makes the prefix visible while it exists. Deleting it leaves no object to represent the empty folder.

**Exam Trap**

Check the bucket’s namespace first. Flat-namespace buckets can simulate empty folders with marker objects. Hierarchical-namespace buckets support creating actual folder resources.

**Foundation Concept**

In a flat-namespace bucket, `users/u123/photo.jpg` is one object name. Tools group objects under `users/u123/` by interpreting the shared prefix.

**Real-World Connection**

At signup, create `users/u123/`. When the user uploads a file, store it as `users/u123/photo.jpg`. Folder-aware listings display both through the same prefix convention.

**Memory Hook**

Empty simulated folder = zero bytes plus a trailing slash.

**30-Second Exam Takeaway**

To make an empty folder appear in a flat-namespace Cloud Storage bucket, create a zero-byte object whose name ends in `/`. Keep the object as the folder’s placeholder.

**Official References**

  * [Google Cloud — Flat namespaces, simulated folders, and zero-byte placeholders. ](https://docs.cloud.google.com/storage/docs/objects)

  * [Google Cloud — Create folders in hierarchical-namespace buckets. ](https://docs.cloud.google.com/storage/docs/create-folders)

  * [Google Cloud — Bucket and object ACL permissions. ](https://docs.cloud.google.com/storage/docs/access-control/lists)

  * [Google Cloud — Object metadata and Content-Type. ](https://docs.cloud.google.com/storage/docs/metadata)

---

## Question 29

*Domain 2: Building and Testing Applications*

Company policy requires every source file used in a build to begin with a copyright comment. A Cloud Build trigger starts a build when developers push commits. You need a custom step that checks each source file and adds the approved comment wherever it is missing. The corrected files are needed only by later steps in the same build. What should you do?

- [ ] A. Run a custom builder that checks and updates the source files in `/workspace`, then commits and pushes the changes to the source repository.
- [ ] B. Run a custom builder that checks and updates source files in a Cloud Storage bucket, then commits and pushes the changes to the source repository.
- [x] C. Run a custom builder that checks and updates the source files in `/workspace`, where later build steps can read the corrected files.
- [ ] D. Run a custom builder that checks and updates source files in a Cloud Storage bucket, then writes the corrected files back to that bucket.

### Explanation

**Correct Answer**

**C. Run a custom builder that checks and updates the source files in**`**/workspace**`**, where later build steps can read the corrected files.**

**Exam Reasoning Explanation**

Cloud Build places the source checkout in `/workspace` before the first step runs. That directory is shared across build steps, so the custom builder can edit the checkout in place and the next step can read the corrected files.

**Key Exam Clues**

  * **“When developers push commits”** points to a repository trigger that supplies the source checkout.

  * **“Adds the approved comment wherever it is missing”** calls for a step that edits the checked-out files.

  * **“Only by later steps in the same build”** defines how long the changes need to persist.

**Why This Is Correct**

Use a container image that runs a script to inspect files in `/workspace` and prepend the approved comment where needed. Put this step before the steps that consume the source. Cloud Build retains changes to `/workspace` for the duration of the build, so those steps see the corrected files directly.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Editing `/workspace` satisfies the build requirement. Committing and pushing adds a repository write and can trigger another build.

  * **Option B — Technically Possible but Not Best.** This adds both a Cloud Storage copy of the source and a repository write. Later steps already have access to the build checkout.

  * **Option D — Technically Possible but Not Best.** A bucket can store the corrected files, but later steps would have to retrieve them explicitly. The triggered build already provides a shared workspace.

**Exam Trap**

Each build step runs in its own container. Write changes to `/workspace` or another shared volume so they survive when the step’s container exits.

**Foundation Concept**

A build step can use a custom container image to run a task. `/workspace` is the default shared volume for source files and intermediate files within that build.

**Real-World Connection**

Run the header check before compilation, testing, and packaging. If build steps run in parallel, declare the header check as a dependency for each step that consumes the corrected files.

**Memory Hook**

Edit in `/workspace`. Later steps see the changes.

**30-Second Exam Takeaway**

For source corrections needed only within one Cloud Build run, use a custom builder to edit the files in `/workspace`. The shared volume carries those changes forward to subsequent steps.

**Official References**

  * [Google Cloud — Pass files between Cloud Build steps. ](https://docs.cloud.google.com/build/docs/configuring-builds/pass-data-between-steps)

  * [Google Cloud — Use custom builders in Cloud Build. ](https://docs.cloud.google.com/build/docs/configuring-builds/use-community-and-custom-builders)

[Google Cloud — Configure repository triggers and source checkout. ](https://docs.cloud.google.com/build/docs/automating-builds/create-manage-triggers)

  * [Google Cloud — Build step configuration and dependencies. ](https://docs.cloud.google.com/build/docs/build-config-file-schema)

---

## Question 30

*Domain 4: Integrating Applications with Google Cloud Services*

An application on Google Kubernetes Engine (GKE) has intermittent performance problems. Your team uses a third-party logging platform whose agent collects logs from the node where it runs. You need the agent on every worker node, including nodes added or replaced after deployment. What should you do?

- [ ] A. Use Terraform to deploy the logging agent as a Kubernetes Deployment.
- [ ] B. Connect to each GKE worker node over SSH and install the logging agent manually.
- [x] C. Deploy the third-party logging agent as a Kubernetes DaemonSet.
- [ ] D. Add the logging agent to the application’s container image and redeploy the application.

### Explanation

**Correct Answer**

**C. Deploy the third-party logging agent as a Kubernetes DaemonSet.**

**Exam Reasoning Explanation**

The required unit of coverage is the **node**. A DaemonSet maintains one agent Pod on each eligible node and automatically adds an agent when a new node joins the cluster.

**Key Exam Clues**

  * **“Collects logs from the node where it runs”** means the agent must run alongside the logs it collects.

  * **“Every worker node”** requires placement by node rather than by application replica count.

  * **“Nodes added or replaced after deployment”** calls for a controller that tracks changes to cluster membership.

**Why This Is Correct**

Configure a DaemonSet whose Pod template runs the third-party logging agent and gives it access to the logs it needs. Kubernetes creates an agent Pod on each eligible worker node and reconciles coverage as nodes join or leave.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** A Deployment maintains a desired replica count. Terraform can create it, but the Deployment does not ensure one agent on every node.

  * **Option B — Technically Possible but Not Best.** Manual installation covers the nodes you visit. Newly added or replaced nodes require the installation to be repeated.

  * **Option D — Different Use Case.** Bundling the agent with the application ties it to application Pod placement. Nodes without an application Pod would have no agent.

**Exam Trap**

Setting a Deployment’s replica count equal to the node count does not guarantee one replica per node. A DaemonSet expresses the placement requirement directly.

**Foundation Concept**

A Deployment maintains a specified number of Pods. A DaemonSet maintains a copy of its Pod on each eligible node.

**Real-World Connection**

When GKE adds a worker node during a traffic spike, the DaemonSet schedules the agent there. That lets the logging platform collect logs from application Pods placed on the new node.

**Memory Hook**

One logging agent per node calls for a DaemonSet.

**30-Second Exam Takeaway**

Use a DaemonSet for node-local logging on GKE. It keeps agent placement aligned with the worker nodes as the cluster scales or replaces nodes.

**Official References**

  * [Kubernetes — DaemonSet behavior and node placement. ](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/)

  * [**Kubernetes — Logging architecture and node-level agents.**](https://kubernetes.io/docs/concepts/cluster-administration/logging/)

  * [Google Cloud — GKE logging and custom logging DaemonSets. ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/about-logs)

  * [Kubernetes — Deployments and ReplicaSets. ](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

---

## Question 31

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are migrating an on-premises Knative Serving application to Google Cloud. You want to reuse its container image and keep your revision-based release strategy, including gradually shifting traffic to a new version. You also want a fully managed runtime without operating a Kubernetes serving layer. Which service should you use?

- [ ] A. App Engine flexible environment
- [ ] B. Google Kubernetes Engine (GKE)
- [x] C. Cloud Run
- [ ] D. Compute Engine

### Explanation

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

---

## Question 32

*Domain 4: Integrating Applications with Google Cloud Services*

Your application runs on hundreds of Compute Engine VMs in a regional managed instance group (MIG). You have a new instance template that fixes a critical vulnerability and need to roll it out as quickly as possible without reducing serving capacity. The MIG already uses proactive updates with `maxUnavailable` set to `0`. You have enough quota and capacity to run a full set of replacement VMs alongside the existing fleet. Which update setting should you change?

- [ ] A. Set maximum unavailable (`maxUnavailable`) to `100%`.
- [x] B. Set maximum surge (`maxSurge`) to `100%`.
- [ ] C. Change the update mode to opportunistic.
- [ ] D. Set the minimum wait time (`minReadySec`) to `0` seconds.

### Explanation

**Correct Answer**

**B. Set maximum surge (**`**maxSurge**`**) to**`**100%**`**.**

**Exam Reasoning Explanation**

The rollout needs to create replacements quickly while keeping the existing fleet available. A 100% surge lets the MIG provision up to an entire replacement fleet in parallel. The existing `maxUnavailable` setting protects capacity during the transition.

**Key Exam Clues**

  * **“Roll it out as quickly as possible”** favors creating many replacements in parallel.

  * **“Without reducing serving capacity”** calls for bringing replacements up before retiring old VMs.

  * **“Enough quota and capacity”** makes a full surge feasible.

**Why This Is Correct**

`maxSurge` controls how many VMs the MIG can create above its target size during an update. Setting it to `100%` lets the group add up to one replacement per existing VM. With `maxUnavailable` set to `0`, the updater removes each old VM only after its replacement has been created and is running.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** A `100%` maximum-unavailable setting permits the updater to take the entire fleet offline during the rollout.

  * **Option C — Violates Requirement.** Opportunistic mode applies the template to newly created VMs or to existing VMs you explicitly update. It leaves the existing fleet without an automatic immediate rollout.

  * **Option D — Technically Possible but Not Best.** Lowering the readiness wait changes when a replacement counts as updated. It leaves the number of additional VMs the updater can create unchanged.

**Exam Trap**

`maxSurge` is a limit on temporary extra capacity. `maxUnavailable` is a limit on how much capacity the rollout may take offline.

**Foundation Concept**

A proactive update rolls the new template across the existing MIG. The surge and availability settings determine how much old and new capacity can overlap.

**Real-World Connection**

For a 300-VM group, a 100% surge allows up to 300 additional VMs during the rollout. Application health checks help the updater distinguish a VM that has booted from one whose application is ready.

**Memory Hook**

Increase surge to build faster. Keep unavailable at zero to preserve capacity.

**30-Second Exam Takeaway**

For a fast proactive MIG rollout with sufficient spare capacity, set `maxSurge` to `100%` and keep `maxUnavailable` at `0`. The updater can create replacements in parallel before removing old VMs.

**Official References**

  * [Google Cloud — MIG update modes, surge limits, and readiness. ](https://docs.cloud.google.com/compute/docs/instance-groups/rolling-out-updates-to-managed-instance-groups)

  * [Google Cloud CLI — Start a MIG rolling update and set update options. ](https://docs.cloud.google.com/sdk/gcloud/reference/compute/instance-groups/managed/rolling-action/start-update)

  * [Google Cloud — Regional managed instance group distribution and resilience. ](https://docs.cloud.google.com/compute/docs/instance-groups/regional-migs)

---

## Question 33

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your data center migration is nearly complete when you discover a web API on a server scheduled for decommissioning. The modernized API must run on Python 3, scale automatically during month-end traffic spikes, and let developers release new versions frequently. It can use a supported Python runtime without operating system customization. You want to minimize migration effort, idle compute cost, and ongoing operations. What should you do?

- [ ] A. Deploy the modernized API to a single `n1-standard-1` Compute Engine VM.
- [ ] B. Rework the API to run in a Docker container and deploy it to Google Kubernetes Engine (GKE).
- [x] C. Deploy the modernized API to the App Engine standard environment.
- [ ] D. Deploy the modernized API to the App Engine flexible environment.

### Explanation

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

---

## Question 34

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You need to move a standalone Java application from an on-premises Linux VM to Google Kubernetes Engine (GKE). The source code is available, the application already builds with Maven, and it has no dependencies on services installed on the VM. You want a repeatable, cost-effective way to package the application as a container for future releases. What should you do?

- [ ] A. Use the Migrate to Containers CLI to generate container artifacts from the existing VM, then deploy those artifacts to GKE.
- [x] B. Use Jib in the Maven build to create a container image and publish it to Artifact Registry. Deploy the image to GKE and test the application.
- [ ] C. Export the VM’s raw disk, import it as a Compute Engine image, and create a VM from that image.
- [ ] D. Use Migrate to Virtual Machines to move the VM to Compute Engine, then use Cloud Build to containerize the application.

### Explanation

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

---

## Question 35

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your organization is breaking up a legacy monolith as it moves to Google Kubernetes Engine (GKE). Application instances on different worker nodes must continue reading and updating the same configuration file through a shared filesystem. You want a managed solution that preserves the existing file-access code. What should you do?

- [x] A. Provision a Filestore instance and mount its NFS share as a `ReadWriteMany` PersistentVolume.
- [ ] B. Create a Cloud Storage bucket and mount it in each Pod using Cloud Storage FUSE.
- [ ] C. Create a Compute Engine Persistent Disk formatted with ext4 and mount it as a shared PersistentVolume.
- [ ] D. Put the configuration file in a ConfigMap and mount it as a volume in each Pod.

### Explanation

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

---

## Question 36

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your microservices run on Google Kubernetes Engine (GKE) with Istio. The cluster uses Kubernetes NetworkPolicy, Istio AuthorizationPolicy, and mutual TLS (mTLS). One Pod sends HTTP `GET` requests to another Pod using the same destination hostname and TCP port. Requests to some URL paths succeed, while requests to others return `403 Forbidden`. Which configuration most likely explains this behavior?

- [ ] A. The calling Pod uses the wrong TCP port to reach the destination Pod.
- [ ] B. A Kubernetes NetworkPolicy blocks HTTP connections between the two Pods.
- [ ] C. The destination uses permissive mTLS, and the calling sidecar sends plaintext traffic.
- [x] D. An Istio AuthorizationPolicy denies requests to specific HTTP paths on the destination workload.

### Explanation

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

---

## Question 37

*Domain 4: Integrating Applications with Google Cloud Services*

Your GKE microservices reach an on-premises CRM system and a MySQL database over Cloud VPN. Both systems and the personally identifiable information (PII) they store must remain on premises. During traffic peaks, requests to both systems time out as the active VPN tunnel reaches its throughput limit. The on-premises gateway and WAN link have spare capacity. How should you address the latency?

- [ ] A. Cache frequently read MySQL records containing PII in Memorystore for Redis.
- [ ] B. Extend the Istio service mesh to include the GKE microservices and the on-premises services.
- [ ] C. Reduce the maximum transmission unit (MTU) used on the existing VPN path.
- [x] D. Add active Cloud VPN tunnels and configure equal-cost routing to distribute traffic across them.

### Explanation

**Correct Answer**

**D. Add active Cloud VPN tunnels and configure equal-cost routing to distribute traffic across them.**

**Exam Reasoning Explanation**

The active VPN tunnel is the bottleneck. Additional active tunnels can carry separate traffic flows in parallel, increasing the aggregate throughput available to the CRM and MySQL requests.

**Key Exam Clues**

  * **“The active VPN tunnel reaches its throughput limit”** identifies where more capacity is needed.

  * **“The on-premises gateway and WAN link have spare capacity”** means those components can carry the additional tunnel traffic.

  * **“PII … must remain on premises”** rules out copying those records into a cloud cache.

**Why This Is Correct**

Configure active tunnels with equal-priority routes to the same destinations so both sides can use equal-cost multipath (ECMP) routing. ECMP distributes flows across the tunnels. That gives concurrent requests more aggregate bandwidth while the backend systems stay in place.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** Caching the records in Memorystore would put a copy of the PII in Google Cloud. It would also leave the CRM traffic on the saturated path.

  * **Option B — Different Use Case.** Istio can manage routing and telemetry between services. The underlying VPN tunnel would still have the same throughput limit.

  * **Option C — Different Use Case.** An MTU change can address packets that are too large for the path. It does not add capacity to a saturated tunnel.

**Exam Trap**

A standby tunnel provides failover. To increase aggregate throughput during normal operation, configure multiple tunnels to carry traffic concurrently.

**Foundation Concept**

ECMP selects a path using a flow hash. Multiple connections can use different tunnels, while the packets in a single TCP connection stay on one tunnel as long as it is available.

**Real-World Connection**

After the change, compare per-tunnel utilization and backend request latency during a traffic peak. Both tunnels should carry traffic, and the application should see fewer timeouts caused by tunnel saturation.

**Memory Hook**

Active tunnels add capacity. MTU controls packet size.

**30-Second Exam Takeaway**

When tunnel saturation causes timeouts and the underlying network has spare capacity, add active VPN tunnels and use ECMP. This increases aggregate throughput across connections while keeping the backends on premises.

**Official References**

  * [Google Cloud — HA VPN routing modes and aggregate throughput. ](https://docs.cloud.google.com/network-connectivity/docs/vpn/concepts/topologies)

  * [Google Cloud — Equal-cost routing and flow distribution across VPN tunnels. ](https://docs.cloud.google.com/network-connectivity/docs/vpn/concepts/order-of-routes)

  * [Google Cloud — Cloud VPN MTU and fragmentation. ](https://docs.cloud.google.com/network-connectivity/docs/vpn/concepts/mtu-considerations)

  * [Google Cloud — Service mesh traffic management and telemetry. ](https://docs.cloud.google.com/service-mesh/docs/overview)

---

## Question 38

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your company requires customer-managed encryption keys (CMEKs) for data stored by its Google Cloud workloads. The security team will manage the key lifecycle centrally, while application teams will continue to administer their workload projects. You want project-level isolation for key administration and IAM grants that follow least privilege. What should you do? **(Choose two.)**

- [ ] A. Grant `roles/cloudkms.admin` on the CMEKs to the owners of the application projects that use them.
- [ ] B. Create the Cloud KMS keys in the same projects as the resources they protect.
- [x] C. Create the Cloud KMS keys in a dedicated project separate from the application projects.
- [x] D. Grant `roles/cloudkms.admin` in the key project to a security team distinct from the application project owners.
- [ ] E. Leave the key project without a Project Owner binding and rely on that omission to separate duties.

### Explanation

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

---

## Question 39

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

A microservice running on Google Kubernetes Engine (GKE) connects to a third-party database hosted on premises. Your team uses Kubernetes-native configuration for its Pods. You need to encrypt the database credentials at rest with a key your team manages and rotate them without rebuilding the application image. What should you do?

- [x] A. Store the credentials in a Kubernetes Secret and enable GKE application-layer secrets encryption with a Cloud KMS key.
- [ ] B. Configure a service mesh policy that allows only the microservice’s Pods to connect to the database.
- [ ] C. Store the credentials on an encrypted persistent volume and mount it in the client Pod through a PersistentVolumeClaim.
- [ ] D. Store the credentials inside a sidecar proxy container and route the microservice’s database connections through the proxy.

### Explanation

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

---

## Question 40

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your internal application uses Google Sign-In and calls a second-generation HTTP Cloud Run function. The application sends a Google-signed ID token with an audience the function accepts. Only users in an approved Google Group should be able to invoke the function, and they need no deployment or administration permissions. Which configuration should you use?

- [x] A. Deploy from the source repository and grant the approved group Cloud Run Invoker (`roles/run.invoker`) on the function’s Cloud Run service.
- [ ] B. Deploy from a local checkout with the Google Cloud CLI and grant the approved group Cloud Run Developer (`roles/run.developer`).
- [ ] C. Deploy from a local checkout with the Google Cloud CLI and grant the approved group Cloud Run Admin (`roles/run.admin`).
- [ ] D. Deploy from the source repository and grant the approved group Cloud Run Viewer (`roles/run.viewer`).

### Explanation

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

---

## Question 41

*Domain 3: Configuring Cloud-Native Applications for Deployment*

Your team uses Cloud Build to validate Java code, deploy Cloud Run functions, and run integration and service tests. The code validation step passes, but `gcloud functions deploy --gen2` returns `PERMISSION_DENIED` when updating an existing function. The integration tests have yet to start. What should you check first?

- [ ] A. Verify that the function’s maximum instance count is high enough.
- [ ] B. Retry the integration and service tests using truncated exponential backoff.
- [x] C. Verify that the service account executing the build has the Cloud Functions Developer role in the project hosting the function.
- [ ] D. Verify that the Cloud Build trigger supplies the intended build parameters.

### Explanation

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

---

## Question 42

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You inherit a public-facing web application running on Google Kubernetes Engine (GKE). Before releasing an update, you need to scan the running site for cross-site scripting (XSS) vulnerabilities and browser-loaded libraries with known vulnerabilities. Which service should you use?

- [x] A. Run a custom scan with Web Security Scanner.
- [ ] B. Use Error Reporting to review application exceptions.
- [ ] C. Use Cloud Debugger to inspect application state.
- [ ] D. Use Cloud Armor to inspect incoming requests with web application firewall rules.

### Explanation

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

---

## Question 43

*Domain 4: Integrating Applications with Google Cloud Services*

A new API on a Compute Engine VM intermittently returns unexpected results during testing. The API is already running with an agent from your team’s maintained fork of the open-source Snapshot Debugger. You need to record selected variable values repeatedly when a particular line executes over the next 12 hours, without restarting or redeploying the API. What should you use?

- [ ] A. Cloud Monitoring metrics for the API and VM.
- [ ] B. A conditional snapshot in Snapshot Debugger.
- [ ] C. Cloud Trace spans for incoming API requests.
- [x] D. A logpoint in Snapshot Debugger.

### Explanation

**Correct Answer**

**D. A logpoint in Snapshot Debugger.**

**Exam Reasoning Explanation**

You need a series of observations from the same source line. A logpoint can record selected values on repeated executions of that line while the API continues running.

**Key Exam Clues**

  * **“Already running with an agent”** means the debugging capability is available without a new deployment.

  * **“Record selected variable values repeatedly”** calls for a logpoint that can fire more than once.

  * **“Over the next 12 hours”** requires a diagnostic that stays active throughout the observation window.

**Why This Is Correct**

Set a logpoint at the relevant source line and include the variables or expressions you want to record. The debugger sends entries to the application’s logging output as the line executes, subject to throttling. The documented default lifetime is 24 hours, so you can remove the logpoint after the 12-hour investigation.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** Cloud Monitoring tracks metrics such as resource utilization and service health. It cannot capture local variables at a selected source line.

  * **Option B — Different Use Case.** A conditional snapshot captures local variables and the call stack at one qualifying execution. It provides a detailed view of that execution rather than a series of observations.

  * **Option C — Different Use Case.** Cloud Trace shows request timing and instrumented spans. It does not dynamically log variable values at a chosen line.

**Exam Trap**

Google shut down the managed Cloud Debugger service on May 31, 2023. The open-source Snapshot Debugger project is archived. This scenario uses an existing, team-maintained fork.

**Foundation Concept**

A logpoint records selected expressions across executions. A snapshot captures a single execution’s state, including its local variables and call stack.

**Real-World Connection**

Set a conditional logpoint on the branch that returns an unexpected result. Record a non-sensitive value such as the validation outcome, then compare entries from different requests to see what triggers the branch.

**Memory Hook**

Logpoint for repeated observations. Snapshot for one execution.

**30-Second Exam Takeaway**

Use a logpoint when you need repeated code-level observations from a running application with a debugger agent already attached. Use a snapshot when one execution’s variables and call stack are enough.

**Official References**

  * [Google Cloud — Cloud Debugger shutdown and open-source Snapshot Debugger. ](https://docs.cloud.google.com/stackdriver/docs/deprecations/debugger-deprecation)

  * [**GoogleCloudPlatform — Snapshot Debugger logpoints and snapshots.**](https://github.com/GoogleCloudPlatform/snapshot-debugger)

  * [Google Cloud — Cloud Monitoring metrics and service health. ](https://docs.cloud.google.com/monitoring/docs/monitoring-overview)

  * [Google Cloud — Cloud Trace request latency and spans. ](https://docs.cloud.google.com/trace/docs/overview)

---

## Question 44

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

A financial institution’s application runs its frontend on Compute Engine and stores personally identifiable information (PII) in Cloud SQL and a Cloud Storage bucket. You need to keep database connections private and reduce the risk of data exfiltration through Google-managed APIs. The frontend and both data services must operate within a single application trust boundary. What should you do?

- [ ] A. Configure Cloud SQL with private IP only. Place the Cloud SQL project and the Cloud Storage project in separate VPC Service Controls perimeters.
- [ ] B. Use VPC firewall rules to restrict the frontend’s database traffic. Grant the frontend service account access to the Cloud Storage bucket through IAM.
- [ ] C. Use VPC firewall rules to restrict the frontend’s database traffic. Enable Private Google Access so the frontend can reach Cloud Storage privately.
- [x] D. Configure Cloud SQL with private IP only. Put the projects that host the frontend, Cloud SQL, and Cloud Storage in one VPC Service Controls perimeter. Restrict the Cloud SQL Admin API and Cloud Storage API.

### Explanation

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

---

## Question 45

*Domain 4: Integrating Applications with Google Cloud Services*

Your application runs on Google Kubernetes Engine (GKE). Each microservice exposes a REST API through its own Kubernetes Service, and all public APIs share one hostname. You need to release a backward-incompatible version of one API. Existing consumers, including third-party integrations, must keep using their current URLs and API contract while new consumers can opt into the new version. How should you configure routing?

- [ ] A. Deploy each API version to a separate GKE cluster and give each version its own DNS hostname.
- [ ] B. Have consumers look up the appropriate Kubernetes Service through service discovery and connect directly to its endpoint.
- [x] C. Configure GKE Ingress path rules to route existing URLs to the current Service and the new version’s URLs to a separate Service.
- [ ] D. Run both API versions behind one Kubernetes Service and require consumers to specify the version in the body of a POST request.

### Explanation

**Correct Answer**

**C. Configure GKE Ingress path rules to route existing URLs to the current Service and the new version’s URLs to a separate Service.**

**Exam Reasoning Explanation**

Existing clients need a stable contract while the two API versions run in parallel. Path-based routing lets clients select a version by URL while both versions remain available under the same public hostname.

**Key Exam Clues**

  * **“Backward-incompatible version”** calls for a new major-version endpoint.

  * **“Keep using their current URLs and API contract”** means the original route must continue serving the original behavior.

  * **“Share one hostname”** favors routing by path to separate Kubernetes Services.

**Why This Is Correct**

Keep the existing Ingress path mapped to the current Service. Add a path for the new major version, such as `/v2/orders`, and map it to the new Service. Third-party clients can keep calling the old endpoint and migrate on their own schedule.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** Separate hostnames let clients select a version, but they break the shared-hostname design and add cluster operations.

  * **Option B — Different Use Case.** Service discovery helps clients locate a backend. Requiring consumers to discover and connect to Services changes how they reach the API.

  * **Option D — Violates Requirement.** Requiring a version in the POST body changes the existing request contract. It also leaves version selection unresolved for requests such as `GET`.

**Exam Trap**

A versioned route preserves compatibility only if the old URL still reaches a backend that honors the old contract. Keep the existing path, including an unversioned path if that is what clients already use.

**Foundation Concept**

A GKE Ingress path rule maps an HTTP URL path to a Kubernetes Service. This lets one public hostname serve multiple API contracts in parallel.

**Real-World Connection**

Keep an existing `/orders` route serving the original contract and add `/v2/orders` for the new version. Run regression tests against `/orders` before publishing the new endpoint to partners.

**Memory Hook**

One hostname, separate paths, stable contracts.

**30-Second Exam Takeaway**

Use GKE Ingress path routing to release a breaking API version alongside the current one. Preserve the existing URL and backend behavior so third-party consumers can migrate when they are ready.

**Official References**

  * [Google Cloud — Configure GKE Ingress path routing to different Services. ](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/load-balance-ingress)

  * [Google API Improvement Proposals — Major API versions and migration periods. ](https://google.aip.dev/185)

  * [Kubernetes — Services and service discovery. ](https://kubernetes.io/docs/concepts/services-networking/service/)

  * [Google Cloud — DNS names and records. ](https://docs.cloud.google.com/dns/docs/overview)

---

## Question 46

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are building an application that serves frequently accessed static content to users around the world. You need low latency for users and an origin that can continue serving published content during a regional outage. You also want to minimize infrastructure management. Which architecture should you use?

- [x] A. Store the content in a multi-region Standard Cloud Storage bucket. Reserve a global external IP address and configure a global external Application Load Balancer with a Cloud CDN-enabled backend bucket.
- [ ] B. Replicate the content across VMs in an unmanaged instance group. Put the group behind a global external Application Load Balancer and enable Cloud CDN.
- [ ] C. Replicate the content across VMs in a managed instance group. Put the group behind a global external Application Load Balancer and enable Cloud CDN.
- [ ] D. Store the content in a regional Standard Cloud Storage bucket. Reserve a global external IP address and configure a global external Application Load Balancer with a Cloud CDN-enabled backend bucket.

### Explanation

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

---

## Question 47

*Domain 4: Integrating Applications with Google Cloud Services*

A Go application writes transactions to a Spanner database. You want to improve write performance under concurrent load while minimizing the code your team maintains for session management and transaction retries. Which client should you use?

- [ ] A. Use the Google API Client Library for Go to call Spanner’s REST API.
- [ ] B. Use a third-party HTTP client to send requests to Spanner’s REST API.
- [x] C. Use the official Spanner Cloud Client Library for Go.
- [ ] D. Build a custom gRPC client that calls the Spanner RPC API directly.

### Explanation

**Correct Answer**

**C. Use the official Spanner Cloud Client Library for Go.**

**Exam Reasoning Explanation**

Google recommends Cloud Client Libraries for programmatic access. The Spanner Go client uses gRPC and provides higher-level session and transaction handling, so the team can focus on the application’s write logic.

**Key Exam Clues**

  * **“Go application”** points to the supported `cloud.google.com/go/spanner` package.

  * **“Concurrent load”** makes session reuse and gRPC channel management relevant.

  * **“Minimizing the code your team maintains”** favors built-in transaction retry handling.

**Why This Is Correct**

The official Go client communicates with Spanner over gRPC, manages sessions and channels, and automatically retries aborted read-write transactions through `ReadWriteTransaction`. Reusing a client across requests avoids repeating client initialization and lets concurrent operations share its resources.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** The Google API Client Library exposes Spanner’s REST API. The application must manage the lower-level session and transaction calls itself.

  * **Option B — Technically Possible but Not Best.** A third-party HTTP client can send REST requests, but the team would need to implement Spanner-specific session and retry handling.

  * **Option D — Technically Possible but Not Best.** A custom gRPC client uses the same transport as the official library. It adds responsibility for session reuse, channel management, and transaction retries.

**Exam Trap**

gRPC is the transport. Choosing a custom gRPC client still leaves you responsible for the database-specific behavior the official client already provides.

**Foundation Concept**

A Spanner session provides the context for database operations. Multiplexed sessions let the Go client run multiple transactions concurrently through a single session, reducing session-management overhead.

**Real-World Connection**

Create a long-lived Spanner client for the database and share it across request handlers. Keep the code inside `ReadWriteTransaction` safe to rerun because the library can invoke it again after an aborted transaction.

**Memory Hook**

Use the Spanner Go client for gRPC, session reuse, and transaction retries.

**30-Second Exam Takeaway**

Choose the official Spanner Cloud Client Library for Go. It provides gRPC access and handles sessions and aborted-transaction retries with less application code.

**Official References**

  * [Google Cloud — Spanner client libraries and gRPC transport. ](https://docs.cloud.google.com/spanner/docs/reference/libraries)

  * [Google Cloud — Spanner sessions and gRPC channel management. ](https://docs.cloud.google.com/spanner/docs/sessions)

[Go package documentation — Spanner ReadWriteTransaction retry behavior. ](https://pkg.go.dev/cloud.google.com/go/spanner)

  * [Google Cloud — Cloud Client Libraries and Google API Client Libraries. ](https://docs.cloud.google.com/apis/docs/client-libraries-explained)

---

## Question 48

*Domain 4: Integrating Applications with Google Cloud Services*

Your company sends a high volume of application logs to Cloud Logging. A third-party analysis service provides an HTTPS ingestion endpoint. You need to push new log entries to that endpoint as they arrive for near-real-time processing. What should you do?

- [ ] A. Run a scheduled Cloud Run function that reads recent entries from the Cloud Logging API and posts them to the analysis service.
- [x] B. Create a Cloud Logging sink that routes matching entries to a Pub/Sub topic. Configure a push subscription targeting the analysis service’s HTTPS endpoint.
- [ ] C. Create a Cloud Logging sink that writes entries to a BigQuery dataset. Have the analysis service query the dataset for new rows.
- [ ] D. Create a Cloud Logging sink that writes JSON files to a Cloud Storage bucket. Have the analysis service process the files as they become available.

### Explanation

**Correct Answer**

**B. Create a Cloud Logging sink that routes matching entries to a Pub/Sub topic. Configure a push subscription targeting the analysis service’s HTTPS endpoint.**

**Exam Reasoning Explanation**

The requirement is continuous delivery to an external application. The log sink selects and routes the entries. The Pub/Sub push subscription sends them to the endpoint as HTTPS requests.

**Key Exam Clues**

  * **“High volume”** favors a managed log sink over repeatedly listing entries through the Logging API.

  * **“As they arrive”** points to streaming delivery. A file export introduces a batch delay.

  * **“HTTPS ingestion endpoint”** identifies the destination for a Pub/Sub push subscription.

**Why This Is Correct**

Cloud Logging routes matching entries as JSON messages to the Pub/Sub topic. Pub/Sub sends each message to the configured HTTPS endpoint. The endpoint acknowledges successful receipt with a success response, and Pub/Sub can retry deliveries that fail.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Scheduled polling introduces a delay and requires code to track which entries have already been sent. Google recommends log sinks for transferring large volumes of entries.

  * **Option C — Different Use Case.** A BigQuery sink makes logs available for SQL analysis and joins. The third-party service would have to query for new rows, so this design misses the push requirement.

  * **Option D — Violates Requirement.** Cloud Logging writes entries to Cloud Storage in hourly batches. That works for archival and batch analysis, but the delay exceeds the near-real-time requirement.

**Exam Trap**

The word “analysis” can make BigQuery look like the natural destination. Check where the analysis happens. Here, an external application does the processing, so the Google Cloud architecture needs to deliver the stream.

**Foundation Concept**

A Cloud Logging sink determines which entries leave the Log Router and where they go. A Pub/Sub subscription determines how a consumer receives messages from the topic.

**Real-World Connection**

A team can filter a sink to send only production error logs to a vendor. Pub/Sub pushes each matching entry to the vendor’s webhook as it becomes available.

**Memory Hook**

The sink routes the logs. The subscription pushes them.

**30-Second Exam Takeaway**

For near-real-time log delivery to a third-party HTTPS endpoint, route Cloud Logging entries to Pub/Sub and configure a push subscription. Use BigQuery for SQL analysis and Cloud Storage for batch exports.

**Official References**

  * [Cloud Logging — Log sink destinations and third-party integrations. ](https://docs.cloud.google.com/logging/docs/export/configure_export_v2)

  * [Pub/Sub — HTTPS push delivery and acknowledgments. ](https://docs.cloud.google.com/pubsub/docs/push)

  * [Cloud Logging — Cloud Storage exports and hourly batching. ](https://docs.cloud.google.com/logging/docs/export/storage)

  * [Cloud Logging — entries.list limits and guidance for high-volume exports. ](https://docs.cloud.google.com/logging/quotas)

---

## Question 49

*Domain 4: Integrating Applications with Google Cloud Services*

An application running on Google Kubernetes Engine (GKE) needs to call Google Cloud managed services. You already created an IAM service account with the permissions the application needs. You want to configure authentication once and have the workload’s credentials renew automatically, with as little key management as possible. What should you do?

- [ ] A. Create a key for the IAM service account and mount it in the Pod as a Kubernetes Secret.
- [ ] B. Configure HashiCorp Vault with an exported service account key and have the application request dynamic Google Cloud credentials from Vault.
- [x] C. Use Workload Identity Federation for GKE to link the Pod’s Kubernetes ServiceAccount to the existing IAM service account.
- [ ] D. Create a key for the IAM service account and embed it in the application’s source code.

### Explanation

**Correct Answer**

**C. Use Workload Identity Federation for GKE to link the Pod’s Kubernetes ServiceAccount to the existing IAM service account.**

**Exam Reasoning Explanation**

Workload Identity Federation lets the Pod impersonate the existing IAM service account and use its assigned permissions. The workload receives short-lived access tokens that renew automatically through the Google Cloud client libraries.

**Key Exam Clues**

  * **“Running on Google Kubernetes Engine”** points to the platform’s built-in workload authentication.

  * **“Already created an IAM service account”** points to linking the workload to that account through impersonation.

  * **“Credentials renew automatically”** favors short-lived tokens over an exported private key.

**Why This Is Correct**

Grant the Kubernetes ServiceAccount `roles/iam.workloadIdentityUser` on the existing IAM service account, annotate the Kubernetes ServiceAccount with the IAM service account’s email, and configure the Pod to use it. With federation enabled, Application Default Credentials obtain short-lived tokens through the GKE metadata server. The client libraries refresh the tokens as needed.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Mounting the key as a Secret lets the application read it, but the team still has to rotate the key and distribute its replacement.

  * **Option B — Technically Possible but Not Best.** Vault can issue dynamic credentials. This design adds a separate authentication dependency and an exported key that must be managed.

  * **Option D — Incorrect.** Embedding a private key exposes it through source history and build artifacts. Replacing it also requires a new application build.

**Exam Trap**

Encrypting an exported key protects it at rest. Workload Identity Federation avoids creating that private key in the first place and gives the Pod renewable access tokens.

**Foundation Concept**

The Kubernetes ServiceAccount identifies the Pod. The IAM service account supplies the permissions used when that Pod calls Google Cloud APIs.

**Real-World Connection**

For a Pod that reads from Cloud Storage, link its Kubernetes ServiceAccount to the IAM service account that already has access to the required bucket. The application can use the standard client library without mounting a JSON key file.

**Memory Hook**

Link the accounts. Let GKE renew the tokens.

**30-Second Exam Takeaway**

Use Workload Identity Federation for GKE to let a Pod impersonate an existing IAM service account. The workload gets automatically refreshed, short-lived credentials without a private key to store or rotate.

**Official References**

  * [**Google Cloud — Link Kubernetes and IAM service accounts in GKE.**](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/workload-identity)

  * [Google Cloud — GKE metadata server and access token renewal. ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/workload-identity)

  * [Google Cloud IAM — Best practices for service account keys. ](https://docs.cloud.google.com/iam/docs/best-practices-for-managing-service-account-keys)

  * [**HashiCorp — Vault’s Google Cloud secrets engine.**](https://developer.hashicorp.com/vault/docs/secrets/gcp)

---

## Question 50

*Domain 4: Integrating Applications with Google Cloud Services*

You deploy the same web application container to Cloud Run in several Google Cloud projects and regions. A status page must display the project ID and region of the deployment serving the request. The application must discover both values at runtime and keep the lookup off the page’s request path. What should you do?

- [ ] A. Set the project ID and region as environment variables on each Cloud Run revision and read them when the application starts.
- [x] B. Query the Cloud Run instance metadata server with the `Metadata-Flavor: Google` header and cache the project ID and region in memory.
- [ ] C. Query the Cloud Asset Inventory API at startup to locate the Cloud Run service and derive its project ID and region from the asset record.
- [ ] D. Record the deployment’s project ID and region in a configuration file on the container’s writable filesystem and read the file when rendering the status page.

### Explanation

**Correct Answer**

**B. Query the Cloud Run instance metadata server with the**`**Metadata-Flavor: Google**`**header and cache the project ID and region in memory.**

**Exam Reasoning Explanation**

The Cloud Run runtime provides both values through its internal metadata endpoint. Read them on the server when the application starts and reuse them for requests handled by that process. Each deployment discovers its own values without per-deployment configuration.

**Key Exam Clues**

  * **“The same web application container”** means the deployment location can vary independently of the image.

  * **“Discover both values at runtime”** points to metadata supplied by the platform.

  * **“Keep the lookup off the page’s request path”** points to a startup lookup and in-memory reuse.

**Why This Is Correct**

Send requests to `http://metadata.google.internal` with the `Metadata-Flavor: Google` header. Use `/computeMetadata/v1/project/project-id` for the project ID and `/computeMetadata/v1/instance/region` for the region. The region response is a resource path such as `projects/123456789/regions/europe-west1`. Extract `europe-west1` and cache it alongside the project ID. The browser receives only the two display values.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** Environment variables are fast to read, but this approach requires the project ID and region to be supplied for each revision. The application needs to discover them itself.

  * **Option C — Different Use Case.** Cloud Asset Inventory is designed for resource inventory and auditing. An inventory lookup adds an API dependency to retrieve values the running instance can obtain directly.

  * **Option D — Violates Requirement.** The file still needs a source for both values, and writes to the Cloud Run container filesystem disappear when the instance stops. Reading it while rendering also puts the lookup on the request path.

**Exam Trap**

Environment variables can look like the fastest answer. First check whether the application can rely on values supplied at deployment. Here, automatic discovery is required. Caching the metadata at startup gives page requests fast access to it.

**Foundation Concept**

Cloud Run’s metadata server exposes facts about the running deployment. Revision environment variables carry configuration supplied when the service is deployed.

**Real-World Connection**

A support page can display `orders-staging` in `europe-west1` and `orders-prod` in `us-central1` from the same container image. Each instance reads and caches the values for its own deployment.

**Memory Hook**

Read deployment facts from metadata. Serve them from memory.

**30-Second Exam Takeaway**

For automatic project and region discovery in Cloud Run, query the instance metadata server using the required header. Read both fields at startup and cache them for subsequent requests.

**Official References**

  * [Cloud Run container runtime contract — Metadata endpoints and filesystem behavior. ](https://docs.cloud.google.com/run/docs/container-contract)

  * [Cloud Run development tips — Reusing values across requests. ](https://docs.cloud.google.com/run/docs/tips/general)

  * [Cloud Run environment variables — Revision-scoped configuration. ](https://docs.cloud.google.com/run/docs/configuring/services/environment-variables)

  * [**Cloud Asset Inventory — Inventory use cases and consistency considerations.**](https://docs.cloud.google.com/asset-inventory/docs/asset-inventory-overview)

---

## Question 51

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You plan to deploy hundreds of microservices on Google Kubernetes Engine (GKE). You need to encrypt traffic between the services and have each service authenticate its peers. Your team wants Google to manage the service mesh control plane. What should you do?

- [ ] A. Install cert-manager on GKE and configure it to issue and renew TLS certificates for the microservices.
- [x] B. Provision managed Cloud Service Mesh on GKE, enroll the workloads, and enforce mutual TLS (mTLS) between them.
- [ ] C. Deploy and operate open-source Istio on GKE and enforce mTLS between the microservices.
- [ ] D. Put the microservices behind a global external Application Load Balancer and attach Google-managed TLS certificates.

### Explanation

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

---

## Question 52

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your application stores sensitive unstructured data in a Cloud Storage bucket using Standard storage. Each object must remain readable by authorized users and protected from deletion or replacement for at least seven years after creation. After three years, objects are accessed less than once a year. You want to reduce storage costs with minimal operational overhead. What should you do? **(Choose two.)**

- [ ] A. Enable Object Versioning to retain previous generations for seven years.
- [x] B. Configure a seven-year retention policy on the bucket.
- [x] C. Create an Object Lifecycle Management rule that transitions objects from Standard storage to Archive storage after three years.
- [ ] D. Use IAM Conditions to grant access to objects beginning seven years after their creation.
- [ ] E. Schedule a daily Cloud Run function with Cloud Scheduler to move objects older than three years to a separate Archive storage bucket.

### Explanation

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

---

## Question 53

*Domain 3: Configuring Cloud-Native Applications for Deployment*

You are deploying several stateless microservices to Google Kubernetes Engine (GKE). You need to set the replica count independently for each microservice. Other workloads in the cluster must be able to call each microservice at the same address as replicas are added or replaced. The endpoints are for in-cluster callers only. What should you do?

- [ ] A. Run each microservice as a standalone Pod. Create an Ingress for each Pod and configure callers to use the Ingress IP address.
- [ ] B. Run each microservice as a standalone Pod. Select each Pod with a `ClusterIP` Service and configure callers to use the Service’s DNS name.
- [ ] C. Run each microservice as a Deployment. Publish it through an Ingress and configure callers to use the Ingress IP address.
- [x] D. Run each microservice as a Deployment. Expose its Pods through a `ClusterIP` Service and configure callers to use the Service’s DNS name.

### Explanation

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

---

## Question 54

*Domain 4: Integrating Applications with Google Cloud Services*

Your application consists of several microservices. One Java service is consuming more CPU than expected. You need to identify which methods account for the most CPU time and where the service spends its elapsed execution time. What should you do?

- [ ] A. Use Error Reporting to group Java exceptions and inspect their stack traces.
- [ ] B. Use OpenTelemetry to record request duration and export it as a custom metric to Cloud Monitoring.
- [ ] C. Use Cloud Trace to collect request spans and compare latency across service boundaries.
- [x] D. Run the Java service with the Cloud Profiler agent and analyze its CPU-time and wall-time profiles.

### Explanation

**Correct Answer**

**D. Run the Java service with the Cloud Profiler agent and analyze its CPU-time and wall-time profiles.**

**Exam Reasoning Explanation**

The investigation focuses on methods within one Java process. Cloud Profiler samples call stacks and attributes time to code paths, so you can identify where the service uses CPU and where it spends elapsed time.

**Key Exam Clues**

  * **“Which methods account for the most CPU time”** points to a CPU-time profile.

  * **“Where the service spends its elapsed execution time”** points to a wall-time profile, which can reveal time spent waiting.

  * **“One Java service”** defines the scope of the investigation. The distributed architecture makes tracing a plausible distractor.

**Why This Is Correct**

The Cloud Profiler agent for Java collects both profile types. The CPU-time profile highlights code paths actively using the CPU. The wall-time profile includes elapsed time spent executing or waiting. Comparing them helps you distinguish CPU-heavy work from delays such as blocking I/O.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** Error Reporting groups exceptions and shows where failures occurred. Its stack traces describe error events and contain no CPU usage measurements.

  * **Option B — Different Use Case.** A custom request-duration metric shows how latency changes over time. It records the duration of the request as a whole and does not attribute CPU time to Java methods.

  * **Option C — Different Use Case.** Cloud Trace shows how long instrumented operations take across services. A slow span can narrow the investigation to one operation, while a CPU profile identifies the methods consuming CPU within that operation.

**Exam Trap**

The phrase “microservices architecture” can lead you toward Cloud Trace. Pay attention to what you need to measure. CPU time attributed to Java methods calls for profiling.

**Foundation Concept**

CPU time measures active processor use. Wall time measures elapsed time and includes waits. A method can have high wall time and low CPU time if it spends much of its execution waiting for a database response.

**Real-World Connection**

If a checkout service uses more CPU after a release, a CPU profile can show whether JSON serialization accounts for the increase. A wall-time profile can also show that waiting on a downstream payment call accounts for much of the elapsed time.

**Memory Hook**

Trace follows the request. Profiler finds the method.

**30-Second Exam Takeaway**

Choose Cloud Profiler when you need to attribute resource use to code. For Java, compare CPU-time and wall-time profiles to distinguish active computation from waiting.

**Official References**

  * [Cloud Profiler — Profiling Java applications. ](https://docs.cloud.google.com/profiler/docs/profiling-java)

  * [Google Cloud Observability for Java — Error Reporting. ](https://docs.cloud.google.com/java/docs/observability-overview)

  * [Cloud Monitoring — User-defined metrics and OpenTelemetry. ](https://docs.cloud.google.com/monitoring/custom-metrics)

  * [Cloud Trace — Request latency and spans. ](https://docs.cloud.google.com/trace/docs/overview)

---

## Question 55

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your team runs a live dashboard for a news aggregation service on Compute Engine. The reports are public. External analysts and partners must be able to view the live dashboard over an encrypted browser connection without signing in. What should you do?

- [ ] A. Put the dashboard behind a global external Application Load Balancer and enable Identity-Aware Proxy for its backend service.
- [x] B. Put the dashboard behind a global external Application Load Balancer and attach a Google-managed SSL certificate to its HTTPS frontend.
- [ ] C. Assign an external IP address to the VM and use its service account key to encrypt browser traffic.
- [ ] D. Use Cloud Scheduler to trigger a Cloud Build job every hour that exports the reports to a public Cloud Storage bucket.

### Explanation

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

---

## Question 56

*Domain 4: Integrating Applications with Google Cloud Services*

You run Terraform from your laptop to provision Google Cloud resources. Your organization requires Terraform to create resources as a designated deployment service account. The service account has the required deployment permissions, and your Cloud Identity user has `roles/iam.serviceAccountTokenCreator` on that account. How should you configure local authentication following Google’s recommended practices?

- [x] A. Run `gcloud auth application-default login --impersonate-service-account SERVICE_ACCOUNT_EMAIL` and let Terraform use the resulting Application Default Credentials.
- [ ] B. Store a JSON key for the deployment service account in HashiCorp Vault. Have Terraform retrieve it using a short-lived Vault token.
- [ ] C. Download a JSON key for the deployment service account to your laptop and set `GOOGLE_APPLICATION_CREDENTIALS` to its path.
- [ ] D. Run `gcloud auth application-default login`, sign in with your Cloud Identity user, and let Terraform use those credentials directly.

### Explanation

**Correct Answer**

**A. Run**`**gcloud auth application-default login --impersonate-service-account SERVICE_ACCOUNT_EMAIL**`**and let Terraform use the resulting Application Default Credentials.**

**Exam Reasoning Explanation**

Your user identity authorizes the impersonation. The deployment service account is the identity Terraform uses to create resources. Impersonated Application Default Credentials (ADC) give Terraform that identity through short-lived access tokens.

**Key Exam Clues**

  * **“From your laptop”** points to a local ADC configuration.

  * **“As a designated deployment service account”** determines which identity must make the provisioning calls.

  * **“**`**roles/iam.serviceAccountTokenCreator**`**on that account”** gives your user the permission needed to obtain short-lived credentials for the service account.

**Why This Is Correct**

Sign in with your Cloud Identity user when prompted by the command. The command writes a local ADC configuration that Terraform can use to obtain service account access tokens as needed. Google Cloud evaluates the deployment service account’s permissions when Terraform makes provisioning calls.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Technically Possible but Not Best.** The short-lived Vault token controls access to Vault. The JSON key retrieved from Vault is still a long-lived service account credential that must be protected and managed.

  * **Option C — Technically Possible but Not Best.** A downloaded JSON key can authenticate Terraform as the service account, but it leaves a reusable private key on the laptop. Impersonation is already available through the assigned IAM role.

  * **Option D — Violates Requirement.** A plain ADC login configures Terraform to use the signed-in user’s identity. The Token Creator role grants permission to impersonate the service account, and impersonation must be configured explicitly.

**Exam Trap**

An access token copied from `gcloud auth print-access-token` can authenticate Terraform until the token expires. Impersonated ADC lets Terraform obtain fresh tokens as needed, which makes it a better fit for repeated local runs.

**Foundation Concept**

Service account impersonation separates the permission to obtain credentials from the permissions to deploy resources. Your user needs the former. The deployment service account needs the latter.

**Real-World Connection**

A developer can run `terraform plan` and `terraform apply` from a workstation using the team’s deployment service account. When the developer’s impersonation permission is revoked, they can no longer mint new access tokens for that account.

**Memory Hook**

Your user signs in. The service account deploys.

**30-Second Exam Takeaway**

When local Terraform runs must act as a service account and you already have Token Creator on that account, configure ADC with `--impersonate-service-account`. Terraform can obtain short-lived credentials without a downloaded service account key.

**Official References**

  * [Terraform on Google Cloud — Local authentication and service account impersonation. ](https://docs.cloud.google.com/docs/terraform/authentication)

[IAM — Service account impersonation and short-lived credentials. ](https://docs.cloud.google.com/iam/docs/service-account-impersonation)

  * [IAM — Best practices for managing service account keys. ](https://docs.cloud.google.com/iam/docs/best-practices-for-managing-service-account-keys)

  * [Google Cloud CLI — Access-token lifetime for gcloud auth print-access-token. ](https://docs.cloud.google.com/sdk/gcloud/reference/auth/print-access-token)

---

## Question 57

*Domain 4: Integrating Applications with Google Cloud Services*

A customer-facing portal displays the size and content type of files in each customer’s Cloud Storage bucket. For privacy and data residency, the portal may retrieve only those two metadata properties. The file contents must stay in the source bucket. How should you use the Cloud Storage JSON API to minimize the response payload?

- [ ] A. Use `objects.compose` to create an object from the source file and read the metadata returned by the operation.
- [ ] B. Use `objects.copy` to copy the file to a temporary bucket and read the metadata in the copy response.
- [x] C. Use `objects.get` in metadata mode and set the `fields` query parameter to `size,contentType`.
- [ ] D. Use `objects.patch` with the requested metadata properties and read the object resource returned by the update.

### Explanation

**Correct Answer**

**C. Use**`**objects.get**`**in metadata mode and set the**`**fields**`**query parameter to**`**size,contentType**`**.**

**Exam Reasoning Explanation**

This is a read-only lookup with two separate requirements. `objects.get` returns metadata by default. The `fields` parameter narrows that metadata response to the two properties the portal needs.

**Key Exam Clues**

  * **“Size and content type”** identifies the exact fields to request.

  * **“The file contents must stay in the source bucket”** points to a metadata read.

  * **“Minimize the response payload”** points to a partial response using `fields`.

**Why This Is Correct**

Call `objects.get` with `fields=size,contentType` and omit `alt=media`, which requests the object contents. Cloud Storage returns a JSON response containing the selected metadata. This reduces the response size and the amount of JSON the portal has to process.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** `objects.compose` combines source objects into a new object. It performs a write when the portal only needs to read existing properties.

  * **Option B — Violates Requirement.** `objects.copy` duplicates the object data in the destination bucket. The portal only needs two fields from the source object.

  * **Option D — Different Use Case.** `objects.patch` performs a partial metadata update. The portal needs a partial response from a read.

**Exam Trap**

A partial update and a partial response solve different problems. `PATCH` limits which metadata you change. `fields` limits which metadata the server returns.

**Foundation Concept**

In the Cloud Storage JSON API, `alt=media` selects object content. For a metadata response, `fields` selects the properties included in the JSON.

**Real-World Connection**

A portal can display a large video’s size and MIME type by fetching two metadata values. The video itself stays in its bucket.

**Memory Hook**

`GET` reads the metadata. `fields` trims the response.

**30-Second Exam Takeaway**

Use `objects.get` to read Cloud Storage object metadata. Add `fields` to retrieve only the properties you need, and omit `alt=media` to avoid downloading the object contents.

**Official References**

  * [Cloud Storage Objects get — Default metadata response and alt=media behavior. ](https://docs.cloud.google.com/storage/docs/json_api/v1/objects/get)

[**Cloud Storage JSON API — Partial responses and partial updates.**](https://docs.cloud.google.com/storage/docs/json_api)

  * [Cloud Storage Objects resource — compose, copy, and patch methods. ](https://docs.cloud.google.com/storage/docs/json_api/v1/objects)

---

## Question 58

*Domain 2: Building and Testing Applications*

You are adding automated tests for a Pub/Sub subscriber that applies account updates. Each test must publish a known sequence of updates for one account and assert that the subscriber applies them in that order. You want repeatable tests that avoid Pub/Sub service charges. What should you do?

- [ ] A. Create a dedicated topic and ordered subscription in a Google Cloud test project for each developer. Publish the test updates to the developer’s topic.
- [ ] B. Mock the Pub/Sub subscriber client. Have the mock pass the updates to the application’s handler in the expected order.
- [x] C. Run the publisher and subscriber against the local Pub/Sub emulator. Enable message ordering on the test subscription and use one ordering key for the test sequence.
- [ ] D. Use a shared Pub/Sub topic and add a subscription filter that matches a developer ID attribute on the test messages.

### Explanation

**Correct Answer**

**C. Run the publisher and subscriber against the local Pub/Sub emulator. Enable message ordering on the test subscription and use one ordering key for the test sequence.**

**Exam Reasoning Explanation**

The test needs to exercise the path from publication to processing. The Pub/Sub emulator supports publishing, subscribing, and ordered delivery locally, so the test can exercise that path without calling the hosted service.

**Key Exam Clues**

  * **“Publish a known sequence”** means the test should exercise the publisher and subscriber together.

  * **“Updates for one account”** provides a natural ordering key. Use the same account ID for every update in the sequence.

  * **“Applies them in that order”** means the assertion should check the sequence of completed updates.

  * **“Avoid Pub/Sub service charges”** favors running the test against the local emulator.

**Why This Is Correct**

Create a topic and an ordering-enabled subscription in the emulator. Publish the test messages in sequence with the same ordering key, then assert the order in which the subscriber applies them. If the handler dispatches asynchronous work, checking completed updates can reveal reordering after delivery.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Dedicated cloud resources isolate developers’ tests, but they require provisioning and cleanup. Test traffic also counts toward Pub/Sub usage.

  * **Option B — Different Use Case.** A mock works for a unit test of the handler. In this setup, the mock supplies the order itself, so the test never exercises publication and ordered delivery through Pub/Sub.

  * **Option D — Different Use Case.** A subscription filter selects messages by attribute. Ordered delivery requires a common ordering key and an ordering-enabled subscription.

**Exam Trap**

The word “unit” can make a mock look like the best choice. Testing the handler with supplied inputs is a unit test. Publishing messages and observing the subscriber’s results calls for a local integration test.

**Foundation Concept**

Pub/Sub ordering applies within an ordering key. In the managed service, messages for a given key must also be published in the same region. The subscriber is responsible for preserving processing order if it sends the work to separate asynchronous tasks.

**Real-World Connection**

Publish three updates with sequence numbers `1`, `2`, and `3` using the same account ID as the ordering key. Have the test assert that the subscriber applied the updates in the sequence `[1, 2, 3]`.

**Memory Hook**

The ordering key groups the messages. The assertion checks the work.

**30-Second Exam Takeaway**

Use the Pub/Sub emulator to test ordered publication and delivery locally. Enable ordering, publish with a shared key, and verify the order in which the subscriber applies the updates.

**Official References**

  * [Pub/Sub emulator — Local testing and support for message ordering. ](https://docs.cloud.google.com/pubsub/docs/emulator)

  * [Pub/Sub message ordering — Ordering keys, subscription settings, and subscriber behavior. ](https://docs.cloud.google.com/pubsub/docs/ordering)

  * [Pub/Sub subscription filters — Message selection by attribute. ](https://docs.cloud.google.com/pubsub/docs/subscription-message-filter)

  * [Pub/Sub pricing — Publish and subscribe throughput. ](https://cloud.google.com/pubsub/pricing)

---

## Question 59

*Domain 3: Configuring Cloud-Native Applications for Deployment*

A Deployment on Google Kubernetes Engine (GKE) consumes messages from a Pub/Sub subscription. Each worker Pod processes a fixed number of messages per minute. Publishers sometimes send a large batch all at once, leaving many messages waiting after the publishing rate drops. You need the Deployment to adjust automatically so it can process the queued messages promptly. What should you do?

- [ ] A. Configure a Vertical Pod Autoscaler in `Off` mode to generate CPU and memory recommendations for the worker Pods.
- [x] B. Configure a Horizontal Pod Autoscaler to scale the worker replicas using the Pub/Sub subscription backlog as an external metric.
- [ ] C. Configure a Horizontal Pod Autoscaler to scale the worker replicas using average CPU or memory utilization.
- [ ] D. Configure a Vertical Pod Autoscaler in `Recreate` mode to apply CPU and memory recommendations automatically.

### Explanation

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

---

## Question 60

*Domain 3: Configuring Cloud-Native Applications for Deployment*

You are deploying a livestreaming application to a regional Google Kubernetes Engine (GKE) Standard cluster. Viewer traffic is unpredictable, so the application must add capacity automatically during popular events. The service must remain available if a hardware failure takes worker nodes in one zone offline. All workers use the same configuration, and your team wants to minimize node-pool administration. Which two actions should you take? **(Choose two.)**

- [ ] A. Create a separate single-zone node pool in each zone. Apply identical settings to the pools and spread the workload replicas across them.
- [x] B. Create one node pool that spans multiple zones. Use Pod topology spread constraints to distribute the workload replicas across zones.
- [ ] C. Configure Cloud Monitoring alerts for CPU and memory thresholds. Have the on-call engineer run a scaling script when an alert fires.
- [x] D. Enable the GKE cluster autoscaler to resize the node pool. Configure a Horizontal Pod Autoscaler to adjust the workload’s replica count.
- [ ] E. Configure Compute Engine autoscaling directly on the managed instance groups that back the GKE node pool.

### Explanation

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

---
