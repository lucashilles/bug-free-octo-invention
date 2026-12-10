# Professional Cloud Developer — Practice Exam 5

60 questions.

## Question 1

*Domain 3: Configuring Cloud-Native Applications for Deployment*

Your system runs on stateless Compute Engine VMs and a Cloud Run service connected to a VPC. The service’s ingress is set to **Internal**. You need to invoke it on a schedule using Cloud Scheduler.

The Scheduler job must stay in a separate Google Cloud project, and neither project is in a VPC Service Controls perimeter. A direct HTTP test fails. You already have a service account in the Cloud Run project with `roles/run.invoker` on the service. How should you configure the schedule while keeping ingress set to **Internal**?

- [ ] A. Configure a cron job on the stateless Compute Engine VMs to call the Cloud Run service on schedule.
- [ ] B. Change the service’s ingress to **Internal and Cloud Load Balancers** and keep the direct HTTP target.
- [x] C. Configure Cloud Scheduler to publish to a Pub/Sub topic in the Scheduler project. Create an authenticated push subscription in the Cloud Run project that targets the service’s default `run.app` URL.
- [ ] D. Grant the service account `roles/run.developer` and keep the direct HTTP target.

### Explanation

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

---

## Question 2

*Domain 2: Building and Testing Applications*

Your team needs a new Git repository. The security team must be able to use Google Cloud Identity and Access Management (IAM) to control who can read and write to the primary repository. Developers also need to merge into `main` frequently to reduce merge conflicts and support faster releases. Which approach should you use?

- [ ] A. Use GitHub as the primary repository and mirror it to Secure Source Manager. Keep feature branches open until each feature is complete.
- [x] B. Use Secure Source Manager as the primary repository. Adopt trunk-based development and merge small changes into `main` frequently.
- [ ] C. Use Secure Source Manager as the primary repository. Develop each feature on a separate branch and merge it into `main` when the feature is complete.
- [ ] D. Use GitHub as the primary repository and mirror it to Secure Source Manager. Adopt trunk-based development and merge small changes into `main` frequently.

### Explanation

**Correct Answer**

**B. Use Secure Source Manager as the primary repository. Adopt trunk-based development and merge small changes into**`**main**`**frequently.**

**Exam Reasoning Explanation**

The choice has two parts. Secure Source Manager lets the security team manage access to the primary repository through Google Cloud IAM. Trunk-based development keeps changes small and integrates them frequently, reducing the time branches have to diverge.

**Key Exam Clues**

  * “Google Cloud Identity and Access Management (IAM)” identifies how repository access must be governed.

  * “Primary repository” means the access policy must apply where developers actually read and write code.

  * “Merge into `main` frequently” points to trunk-based development.

**Why This Is Correct**

Grant developers access to the Secure Source Manager instance and assign repository-level reader or writer roles as needed. Organize changes into small batches and merge short-lived branches into `main` at least daily. This gives the team earlier feedback on integration problems.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** IAM can control access to the Secure Source Manager mirror, while GitHub still governs access to the primary repository. Waiting for each feature to finish also delays integration.

  * **Option C — Technically Possible but Not Best.** Secure Source Manager meets the IAM requirement. Keeping branches open until entire features are complete increases the chance that their changes diverge from `main`.

  * **Option D — Violates Requirement.** Trunk-based development supports frequent merges. GitHub still controls access to the primary repository, so IAM on the mirror covers only the copy.

**Exam Trap**

Cloud Source Repositories was the service named in the original item. Google lists it as **End of Sale** and recommends Secure Source Manager as a migration option. The revised item uses Secure Source Manager for the new repository.

**Foundation Concept**

Repository IAM controls **who can access the code**. The branching workflow controls **how often changes are integrated**. Both decisions matter here.

**Real-World Connection**

A team can grant an engineering group write access to the repository and merge small, reviewed changes throughout the day. A feature flag can keep unfinished behavior hidden while the code is integrated.

**Memory Hook**

IAM governs the repository. Small merges keep `main` current.

**30-Second Exam Takeaway**

Use Secure Source Manager as the primary repository when Google Cloud IAM must govern access. Use trunk-based development to merge small changes into `main` at least daily and catch integration conflicts earlier.

**Official References**

  * [Secure Source Manager instance and repository IAM roles. ](https://docs.cloud.google.com/secure-source-manager/docs/access-control)

  * [DORA guidance on trunk-based development and daily merges. ](https://dora.dev/capabilities/trunk-based-development/)

  * [Cloud Source Repositories End of Sale and migration options. ](https://docs.cloud.google.com/source-repositories/docs/migration-guides)

[GitHub repository access management.](https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/managing-an-individuals-access-to-an-organization-repository)

---

## Question 3

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your social media application currently stores user profiles and posts in an on-premises MySQL database. You’re moving both to Firestore. The application typically displays one user’s profile and lets visitors page through that user’s posts. Users can keep adding posts, and you want the document hierarchy to reflect who owns each post. How should you structure the data?

- [ ] A. Store profiles and posts in separate root-level collections. Include the author’s user ID in each post document.
- [ ] B. Store posts in a root-level collection. Put the author’s profile in a subcollection under each post document.
- [ ] C. Store profiles in a root-level collection. Embed all of each user’s posts in a list inside their profile document.
- [x] D. Store profiles in a root-level collection. Under each profile document, create a `posts` subcollection with one document per post.

### Explanation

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

---

## Question 4

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You need to run a containerized web application on Google Cloud behind a global HTTPS load balancer. Users must authenticate before their requests reach the application. Your team wants to avoid writing sign-in code and managing TLS certificates. Which architecture meets these requirements using managed services?

- [ ] A. Deploy the application on Google Kubernetes Engine (GKE) and use cert-manager to issue and renew its TLS certificates.
- [ ] B. Deploy the application on GKE and configure an NGINX Ingress controller to authenticate incoming requests.
- [x] C. Deploy the application on GKE behind a global external Application Load Balancer. Enable Identity-Aware Proxy (IAP) on the backend and attach Google-managed TLS certificates to the load balancer.
- [ ] D. Deploy the application on Compute Engine and configure Cloud Endpoints to manage access to it.

### Explanation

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

---

## Question 5

*Domain 2: Building and Testing Applications*

Your application uses Spanner as its primary datastore. Recent features have sometimes slowed database operations, so you want Cloud Build to run an automated performance test for each commit. Builds can run concurrently, and one test run must not affect another’s results. You want to keep provisioning overhead low. How should you set up the tests?

- [ ] A. Start a local Spanner emulator for each build, load the test data, and stop the emulator after the test.
- [ ] B. Use one shared Spanner instance with a baseline dataset. Configure Cloud Build to restore the dataset after each test.
- [ ] C. Create a uniquely named Google Cloud project for each build, provision Spanner and load the test data, then delete the project after the test.
- [x] D. Provision a dedicated Spanner instance for each build in an existing test project. Load the test data, run the performance test, and delete the instance afterward.

### Explanation

**Correct Answer**

**D. Provision a dedicated Spanner instance for each build in an existing test project. Load the test data, run the performance test, and delete the instance afterward.**

**Exam Reasoning Explanation**

A performance test needs a consistent dataset and compute capacity. Giving each build its own Spanner instance lets concurrent tests use independent data and compute while exercising the managed service.

**Key Exam Clues**

  * “Automated performance test for each commit” calls for repeatable setup and cleanup.

  * “Builds can run concurrently” means their workloads can overlap.

  * “One test run must not affect another’s results” requires isolation during the test.

**Why This Is Correct**

Spanner allocates compute capacity at the instance level. Each build can create a uniquely named instance, load the same baseline dataset, and run against a consistent configuration and capacity. Separate instances prevent concurrent builds from competing for the same instance capacity or modifying each other’s test data.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** The Spanner emulator is useful for functional tests. Its performance and scaling behavior differ from the managed service, so its measurements are unsuitable for this benchmark.

  * **Option B — Violates Requirement.** Restoring the dataset after a test helps with sequential runs. Overlapping runs still share instance capacity, and one build’s restore can affect another build’s test.

  * **Option C — Technically Possible but Not Best.** A project per build can isolate tests. It adds project creation, billing and API setup, and project cleanup on top of provisioning Spanner.

**Exam Trap**

Separate databases within one Spanner instance can isolate test data. They still share the instance’s compute allocation, so concurrent tests can influence each other’s measured latency and throughput.

**Foundation Concept**

A Spanner project can contain multiple instances. Each instance defines its own configuration and compute capacity, making it the relevant isolation boundary for these tests.

**Real-World Connection**

A build can seed its instance with a fixed dataset, run a standard workload, and compare p95 latency with a baseline measured at the same instance capacity.

**Memory Hook**

One build, one Spanner instance, one independent benchmark.

**30-Second Exam Takeaway**

For concurrent Spanner performance tests, create a real instance per Cloud Build run. Seed consistent test data, benchmark the workload, and delete the instance when the run ends.

**Official References**

  * [Spanner instances and instance-level compute allocation. ](https://docs.cloud.google.com/spanner/docs/instances)

  * [Spanner emulator capabilities and performance limitations. ](https://docs.cloud.google.com/spanner/docs/emulator)

  * [Cloud Build triggers for automating builds on repository events. ](https://docs.cloud.google.com/build/docs/automate-builds)

  * [Google Cloud project creation and billing setup. ](https://docs.cloud.google.com/resource-manager/docs/creating-managing-projects)

---

## Question 6

*Domain 2: Building and Testing Applications*

Your web application publishes messages to Pub/Sub. You want to verify publishing after each workstation build while keeping the application and its Pub/Sub integration tests local. How should you configure the test environment?

- [ ] A. Enable the Pub/Sub API in the Google Cloud console and point the application to `pubsub.googleapis.com`.
- [ ] B. Enable the Pub/Sub API for a Google Cloud project through Cloud Code in your IDE and point the application to `pubsub.googleapis.com`.
- [ ] C. Set `api_endpoint_overrides/pubsub` to `https://pubsubemulator.googleapis.com.com/` with `gcloud config set`, then start the application.
- [x] D. Install and start the Pub/Sub emulator using the Google Cloud CLI and a correctly formatted test project ID. Export `PUBSUB_EMULATOR_HOST` and configure the application’s Pub/Sub client to use that address.

### Explanation

**Correct Answer**

**D. Install and start the Pub/Sub emulator using the Google Cloud CLI and a correctly formatted test project ID. Export**`**PUBSUB_EMULATOR_HOST**`**and configure the application’s Pub/Sub client to use that address.**

**Exam Reasoning Explanation**

The application’s Pub/Sub client determines where messages are published. Pointing that client at the emulator lets you exercise the application’s publishing code against a service running on your workstation.

**Key Exam Clues**

  * “After each workstation build” calls for a repeatable development setup.

  * “Verify publishing” means exercising the application’s Pub/Sub client.

  * “Keeping the application and its Pub/Sub integration tests local” points to the emulator’s host and port.

**Why This Is Correct**

Start the emulator with a project ID that follows Google Cloud naming rules. The ID can be a placeholder. Export `PUBSUB_EMULATOR_HOST` in the environment that runs the application and tests. Many Pub/Sub client libraries read it automatically. Java, C#, and Rust clients require explicit emulator configuration.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** `pubsub.googleapis.com` is a managed service endpoint. The application would run locally while its Pub/Sub requests went to Google Cloud.

  * **Option B — Violates Requirement.** Cloud Code can enable the API for a Google Cloud project. The specified endpoint still sends the application’s traffic to the managed service.

  * **Option C — Incorrect.** `api_endpoint_overrides/pubsub` controls the endpoint used by the `gcloud pubsub` command group. The application’s client uses its own endpoint configuration, and the URL shown is a remote hostname.

**Exam Trap**

Check which process reads each setting. A `gcloud` configuration property affects CLI commands. `PUBSUB_EMULATOR_HOST` supplies the local address to the application’s test configuration.

**Foundation Concept**

An emulator implements service APIs at a local endpoint. Configuring the client to use that endpoint lets the application exercise its integration code locally.

**Real-World Connection**

A test can create a topic and subscription in the emulator, publish an event through the application, and verify that the subscriber receives the expected payload.

**Memory Hook**

Start the emulator. Point the application client at its host and port.

**30-Second Exam Takeaway**

For local Pub/Sub integration tests, start the emulator and configure the application’s client with `PUBSUB_EMULATOR_HOST`. Changing a CLI endpoint override affects CLI commands.

**Official References**

  * [Pub/Sub emulator setup, project IDs, and language-specific client configuration. ](https://docs.cloud.google.com/pubsub/docs/emulator)

  * [Google Cloud CLI properties and the Pub/Sub endpoint override. ](https://docs.cloud.google.com/sdk/gcloud/reference/config/list)

  * [Managed Pub/Sub API endpoints. ](https://docs.cloud.google.com/pubsub/docs/reference/rest)

  * [Enabling Google Cloud APIs through Cloud Code. ](https://docs.cloud.google.com/code/docs/vscode/client-libraries)

---

## Question 7

*Domain 4: Integrating Applications with Google Cloud Services*

Your application receives a high volume of stock-price updates through Pub/Sub and writes them to a shared in-memory database. Each message contains a stock symbol, a price, and the update timestamp. A downstream trading service reads the latest stored price for each symbol.

The subscriber atomically updates a price only when the incoming timestamp is newer than the stored timestamp. You want high throughput, low delivery latency, and subscriber-controlled flow control. How should you configure the subscription?

- [ ] A. Create a push subscription with exactly-once delivery enabled.
- [x] B. Create a pull subscription with message ordering and exactly-once delivery disabled.
- [ ] C. Create a pull subscription with exactly-once delivery enabled.
- [ ] D. Create a push subscription with message ordering and exactly-once delivery disabled.

### Explanation

**Correct Answer**

**B. Create a pull subscription with message ordering and exactly-once delivery disabled.**

**Exam Reasoning Explanation**

The timestamp check already protects the stored price from stale or duplicate updates. A standard pull subscription lets the consumer use StreamingPull for high throughput and low latency while controlling how much work is in flight.

**Key Exam Clues**

  * “High volume of stock-price updates” points to a subscriber that can receive messages efficiently at scale.

  * “Only when the incoming timestamp is newer” makes older and repeated updates safe to ignore.

  * “Subscriber-controlled flow control” points to pull delivery.

**Why This Is Correct**

StreamingPull delivers messages over a persistent connection and lets the subscriber limit outstanding work to protect the database. Standard Pub/Sub delivery is at least once, so messages can be redelivered. The atomic timestamp check ensures those redeliveries cannot overwrite a newer price.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** Pub/Sub supports exactly-once delivery only for pull subscriptions.

  * **Option C — Technically Possible but Not Best.** Exactly-once pull delivery reduces duplicate delivery and adds publish-to-subscribe latency. The timestamp check already makes repeated updates safe.

  * **Option D — Technically Possible but Not Best.** Push can deliver updates promptly. Pub/Sub regulates the push rate, while this workload requires the subscriber to control how much work it accepts.

**Exam Trap**

Exactly-once delivery and event freshness are separate concerns. A message delivered once can still carry an older price. The revised scenario makes the atomic timestamp check explicit because it is what protects the database from stale writes.

**Foundation Concept**

The subscription controls how messages arrive. An atomic conditional write controls whether an incoming message can replace stored state.

**Real-World Connection**

If `ACME` has a stored price timestamped `10:15:03`, the subscriber can acknowledge and skip a delayed update timestamped `10:15:01`.

**Memory Hook**

Pull for throughput. Compare timestamps for freshness.

**30-Second Exam Takeaway**

For high-volume updates that are safe to replay, use a standard pull subscription with StreamingPull and subscriber-side flow control. Store an update only when its timestamp is newer than the one already stored.

**Official References**

  * [Pub/Sub subscription types, throughput considerations, and flow control. ](https://docs.cloud.google.com/pubsub/docs/subscriber)

  * [StreamingPull behavior and its throughput and latency benefits. ](https://docs.cloud.google.com/pubsub/docs/pull)

  * [Exactly-once delivery support and its latency trade-off. ](https://docs.cloud.google.com/pubsub/docs/exactly-once-delivery)

---

## Question 8

*Domain 4: Integrating Applications with Google Cloud Services*

Your application runs on Google Kubernetes Engine (GKE), and its containers have configured memory limits. You want an alert when the application’s average container memory utilization drops below 20% or rises above 80% of those limits. How should you configure the alert?

- [x] A. Create a metric-based alerting policy in Cloud Monitoring. Evaluate the application’s average container memory utilization and notify the team when either threshold is crossed.
- [ ] B. Schedule a Cloud Run function to query the Monitoring API once an hour and send an alert when the average is outside the range.
- [ ] C. Schedule a Cloud Run function to run `kubectl top` across the cluster, calculate average memory usage, and email the team when it is outside the range.
- [ ] D. Write a script that collects operating system memory usage from the GKE nodes and emails the team when the average is outside the range.

### Explanation

**Correct Answer**

**A. Create a metric-based alerting policy in Cloud Monitoring. Evaluate the application’s average container memory utilization and notify the team when either threshold is crossed.**

**Exam Reasoning Explanation**

GKE already reports container memory metrics to Cloud Monitoring. A managed alerting policy can aggregate those measurements for the application and notify the team when the average falls outside the expected range.

**Key Exam Clues**

  * “Application’s average container memory utilization” calls for aggregating metrics from the application’s containers.

  * “Of those limits” identifies each container’s configured memory limit as the denominator.

  * “Drops below 20% or rises above 80%” calls for two threshold conditions combined with **OR**.

**Why This Is Correct**

Use `kubernetes.io/container/memory/limit_utilization` and scope it to the application’s containers. Calculate the mean across containers after combining any separate memory-type series for each container. Configure conditions for **below**`**0.20**` and **above**`**0.80**`, select **Any condition is met** , and attach a notification channel.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Technically Possible but Not Best.** An hourly function can query the right metric, but it adds custom code and can delay alerts or miss short excursions between checks.

  * **Option C — Technically Possible but Not Best.** `kubectl top` reports recent resource usage. The function would still need to identify the application’s containers, retrieve their limits, and implement the alert logic.

  * **Option D — Violates Requirement.** Node-level memory usage includes other workloads and system processes. It does not measure the application’s container memory utilization.

**Exam Trap**

Use **OR** for an out-of-range alert. The same average cannot be below 20% and above 80% at the same time.

**Foundation Concept**

Container memory-limit utilization measures memory used as a fraction of the configured limit. Averaging those fractions gives each container equal weight.

**Real-World Connection**

If short memory spikes are normal for your workload, set a retest window so the team is notified only when the average stays outside the range long enough to warrant attention.

**Memory Hook**

Average the containers. Alert on either boundary.

**30-Second Exam Takeaway**

Use a Cloud Monitoring metric alert on the application’s average GKE container memory-limit utilization. Configure thresholds below 20% and above 80%, combine them with **OR** , and attach a notification channel.

**Official References**

  * [GKE system metrics, including container memory-limit utilization. ](https://docs.cloud.google.com/monitoring/api/metrics_kubernetes)

  * [Cloud Monitoring threshold policies and time-series aggregation. ](https://docs.cloud.google.com/monitoring/alerts/using-alerting-ui)

  * [Cloud Monitoring condition combinations, including Any condition is met.](https://docs.cloud.google.com/monitoring/alerts/concepts-indepth)

  * [Kubernetes kubectl top and its Metrics Server dependency. ](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_top/)

---

## Question 9

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your application runs on Google Kubernetes Engine (GKE) and calls a legacy REST service deployed to two GKE clusters in different regions. You need requests to reach a healthy backend if one region becomes unavailable. You want to keep the existing REST interface and run health probes on a port separate from the serving port. Which two actions should you take? **(Choose two.)**

- [ ] A. Allow traffic from the client application’s Pods to the health-check port on both backends.
- [x] B. Configure a fixed-port backend health check and allow Google Cloud’s health-check probers to reach that port on both backends.
- [x] C. Use Cloud Service Mesh with an Envoy sidecar for the client application and route REST requests to the two regional backends.
- [ ] D. Configure the client application to use Cloud Service Mesh in proxyless gRPC mode.
- [ ] E. Allow traffic from the Envoy sidecar to the health-check port on both backends.

### Explanation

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

---

## Question 10

*Domain 4: Integrating Applications with Google Cloud Services*

Your Go web application runs on Google Kubernetes Engine (GKE). After noticing an increase in CPU and memory utilization, you need to identify which functions account for the most CPU time and in-use Go heap memory. What should you do?

- [x] A. Initialize the Cloud Profiler agent in the Go application. Review the CPU time and heap flame graphs in the Google Cloud console.
- [ ] B. Collect application logs with a Cloud Logging query. Use a Python script to compare function start and end timestamps and rank functions by elapsed time.
- [ ] C. Instrument the application with OpenTelemetry tracing and export spans to Cloud Trace. Use Trace Explorer to identify the functions with the highest span latency.
- [ ] D. Add log statements that record each function call, redeploy the application, and compare function call counts.

### Explanation

**Correct Answer**

**A. Initialize the Cloud Profiler agent in the Go application. Review the CPU time and heap flame graphs in the Google Cloud console.**

**Exam Reasoning Explanation**

You need to attribute resource use to functions. Cloud Profiler samples application call stacks and lets you inspect CPU time and heap memory in separate profiles. The most CPU-intensive function and the largest source of heap allocations can be different.

**Key Exam Clues**

  * “Go web application” identifies a runtime supported by Cloud Profiler.

  * “Most CPU time” calls for a CPU profile.

  * “In-use Go heap memory” calls for a heap profile that identifies allocation sites.

**Why This Is Correct**

Initialize the Go profiler in the application and deploy the instrumented version to GKE. Inspect the **CPU time** profile to find where execution spends CPU cycles. Inspect the **Heap** profile to find the call stacks that allocated memory still in use when the profile was collected.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Different Use Case.** Timestamp differences measure elapsed time, which can include waiting for I/O, network responses, or locks. They also provide no heap measurements.

  * **Option C — Different Use Case.** Cloud Trace shows where a request spends time across instrumented operations. Span duration measures elapsed time and does not attribute CPU time or heap memory to functions.

  * **Option D — Incorrect.** Call counts show how often functions run. A frequently called function may use little CPU or memory per call.

**Exam Trap**

A wide frame in a CPU flame graph includes CPU time spent in the functions it calls. Check **self CPU time** to see how much work the function itself performs.

**Foundation Concept**

A CPU profile attributes processor time to call stacks. A heap profile attributes live heap memory to the call stacks that allocated it.

**Real-World Connection**

A service might spend most of its CPU time encoding responses while holding most of its live heap in a cache. Inspecting both profiles shows where to investigate each increase.

**Memory Hook**

Trace request delays. Profile CPU and heap.

**30-Second Exam Takeaway**

When you need function-level CPU and memory attribution for Go on GKE, use Cloud Profiler. Compare the **CPU time** and **Heap** profiles to find what drives each resource increase.

**Official References**

  * [Configuring Cloud Profiler for Go applications on GKE. ](https://docs.cloud.google.com/profiler/docs/profiling-go)

  * [Cloud Profiler profile types, including CPU time and heap. ](https://docs.cloud.google.com/profiler/docs/selecting-profiles)

  * [Flame graph interpretation and self versus total CPU time. ](https://docs.cloud.google.com/profiler/docs/concepts-flame)

  * [Trace Explorer for analyzing request latency and spans. ](https://docs.cloud.google.com/trace/docs/finding-traces)

---

## Question 11

*Domain 3: Configuring Cloud-Native Applications for Deployment*

An application on Google Kubernetes Engine (GKE) writes files to a Compute Engine Persistent Disk. Its Deployment mounts the disk through a PersistentVolumeClaim (PVC) bound to a PersistentVolume (PV). The volume uses the Persistent Disk CSI driver and a StorageClass that allows expansion.

You increased the disk size directly in Compute Engine. The PV and PVC still show the old capacity, and the file system inside the container has not grown. What should you do?

- [x] A. Set the PVC’s `spec.resources.requests.storage` to the expanded disk size and apply the updated PVC with `kubectl`.
- [ ] B. Delete the `DEPLOYMENT_NAME` Deployment and reapply `deployment.yaml` to recreate its Pods.
- [ ] C. Run `fdisk` or `parted` inside the Pod to extend the disk partition to its maximum size.
- [ ] D. Set the PV’s `spec.capacity.storage` to the expanded disk size and apply the updated PV with `kubectl`.

### Explanation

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

---

## Question 12

*Domain 4: Integrating Applications with Google Cloud Services*

Your application consumes Pub/Sub messages to maintain current stock prices in an in-memory database. Each message contains a stock symbol, a price, and the update timestamp. A downstream trading service reads the latest stored price for each symbol.

You need Pub/Sub to deliver updates for each symbol in the order it receives them, while allowing updates for different symbols to be processed independently. How should you configure delivery?

- [ ] A. Create a push subscription with message ordering and exactly-once delivery disabled.
- [ ] B. Create a push subscription and enable exactly-once delivery.
- [ ] C. Create a pull subscription with message ordering and exactly-once delivery disabled.
- [x] D. Enable message ordering on a pull subscription and have publishers set the stock symbol as the ordering key.

### Explanation

**Correct Answer**

**D. Enable message ordering on a pull subscription and have publishers set the stock symbol as the ordering key.**

**Exam Reasoning Explanation**

Each stock symbol has its own stream of updates. Using the symbol as the ordering key preserves the sequence for that stock while allowing the subscriber to process other symbols independently.

**Key Exam Clues**

  * “Latest stored price for each symbol” identifies the stock symbol as the unit of state.

  * “In the order it receives them” calls for Pub/Sub message ordering.

  * “Different symbols to be processed independently” points to a separate ordering key for each symbol.

**Why This Is Correct**

Set the symbol in the message’s Pub/Sub ordering key and enable ordering when creating the subscription. Publish all updates for a given key to the same region. Pub/Sub then delivers messages in the order it received them for that key.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** With ordering disabled, push delivery gives no per-symbol ordering guarantee.

  * **Option B — Incorrect.** Pub/Sub supports exactly-once delivery only for pull subscriptions. Exactly-once delivery also addresses duplicate delivery, which is separate from ordering.

  * **Option C — Violates Requirement.** Pull delivery lets the subscriber request messages, but disabling ordering leaves it without the required per-symbol sequence.

**Exam Trap**

Pub/Sub orders messages by when it receives them. A delayed market update can arrive with an older timestamp than the price already stored. The subscriber should update the price and timestamp together only if the incoming timestamp is newer.

**Foundation Concept**

An ordering key defines the scope of ordering. Messages with the same key follow a sequence. Messages with different keys can be processed in parallel.

**Real-World Connection**

If the database already holds a price for `ACME` timestamped `10:15:03`, the subscriber can ignore a delayed `ACME` update timestamped `10:15:01` and keep the newer price.

**Memory Hook**

Order by symbol. Keep the newest timestamp.

**30-Second Exam Takeaway**

Enable Pub/Sub ordering and use the stock symbol as the key. Publish each key’s updates to the same region, and compare timestamps before writing so delayed or redelivered updates cannot overwrite a newer price.

**Official References**

  * [Pub/Sub ordering keys, regional requirements, and redelivery behavior. ](https://docs.cloud.google.com/pubsub/docs/ordering)

  * [Pub/Sub publishing behavior for ordering keys and multiple publishers. ](https://docs.cloud.google.com/pubsub/docs/publisher)

  * [Pub/Sub exactly-once delivery and supported subscription types. ](https://docs.cloud.google.com/pubsub/docs/exactly-once-delivery)

---

## Question 13

*Domain 4: Integrating Applications with Google Cloud Services*

Your ecommerce services call a Cloud Run function to send order confirmations through a third-party email provider. After a marketing campaign launches, some calls to the function return HTTP 500 errors, and customers report missing confirmations. How should you redesign email delivery to minimize lost requests during traffic spikes and transient failures?

- [ ] A. Have each calling service retry failed invocations of the function every second.
- [ ] B. Store each email request in Memorystore, then call the function directly so it can retrieve the request and send the email.
- [ ] C. Increase the function’s timeout to nine minutes so it has more time to contact the email provider.
- [x] D. Publish each email request to a Pub/Sub topic. Configure a Pub/Sub trigger with retries enabled to invoke the Cloud Run function.

### Explanation

**Correct Answer**

**D. Publish each email request to a Pub/Sub topic. Configure a Pub/Sub trigger with retries enabled to invoke the Cloud Run function.**

**Exam Reasoning Explanation**

Pub/Sub separates the act of requesting an email from the act of sending it. Once Pub/Sub accepts the message, the confirmation request can survive a transient function or provider failure and be delivered again.

**Key Exam Clues**

  * “After a marketing campaign launches” suggests a burst of email requests.

  * “HTTP 500 errors” indicates that direct invocations can fail.

  * “Minimize lost requests” calls for retaining pending work and retrying failed deliveries.

**Why This Is Correct**

The calling service waits for Pub/Sub to confirm that it accepted the message. The triggered function returns success only after the email provider accepts the send request. If a transient failure occurs, the function reports failure so the trigger can retry within the message retention window.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Fixed one-second retries can add traffic during an outage and leave retry state with each caller. A caller that restarts can lose pending work.

  * **Option B — Technically Possible but Not Best.** Memorystore can hold the email details. The proposed design still relies on a direct invocation, so it needs a separate mechanism to find and retry unsent requests.

  * **Option C — Different Use Case.** A longer timeout can help when a valid send request needs more time to complete. It leaves failed invocations without a managed retry path.

**Exam Trap**

Pub/Sub can deliver an event more than once. If the provider accepts an email and the acknowledgment is lost, a retry can attempt the send again. Use a stable confirmation ID as an idempotency key when the provider supports it.

**Foundation Concept**

A message broker buffers work independently of the producer. The consumer acknowledges successful work, and retryable failures can be delivered again.

**Real-World Connection**

The confirmation pipeline can route repeatedly failing messages to a dead-letter topic so the support team can investigate and recover those requests.

**Memory Hook**

Queue the request. Send the email. Acknowledge success.

**30-Second Exam Takeaway**

Use Pub/Sub to buffer confirmation requests and trigger a Cloud Run function with retries enabled. Acknowledge after the provider accepts the email, and make repeat deliveries safe.

**Official References**

  * [Pub/Sub-triggered Cloud Run functions using Eventarc.](https://docs.cloud.google.com/run/docs/tutorials/pubsub-eventdriven)

  * [Cloud Run function retry configuration and handling. ](https://docs.cloud.google.com/run/docs/tips/function-retries)

  * [Eventarc retry policies, retention, and dead-letter topics. ](https://docs.cloud.google.com/eventarc/docs/retry-events)

  * [Memorystore for Redis availability and data durability. ](https://docs.cloud.google.com/memorystore/docs/redis/general-best-practices)

---

## Question 14

*Domain 3: Configuring Cloud-Native Applications for Deployment*

Your ecommerce team is exposing an Orders API through Apigee. You created two environments that will serve the same API path, `/api/v1/orders`, at different URLs.

  * `orders-test` must serve `https://test.lnk-42.com/api/v1/orders`.

  * `orders-prod` must serve `https://lnk-42.com/api/v1/orders`.

Each hostname must route only to its assigned environment. How should you configure Apigee?

- [ ] A. Attach both environments to an `orders` environment group. Configure each hostname directly on its assigned environment.
- [ ] B. Attach `orders-test` to a `test` environment group and `orders-prod` to a `production` environment group. Configure each hostname directly on its assigned environment.
- [x] C. Attach `orders-test` to a `test` environment group and `orders-prod` to a `production` environment group. Assign each hostname only to its corresponding environment group.
- [ ] D. Attach both environments to an `orders` environment group and assign both hostnames to that group.

### Explanation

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

---

## Question 15

*Domain 2: Building and Testing Applications*

You’re building an MVP with microservices that run on Cloud Run, store data in Bigtable, and exchange messages through Pub/Sub. You want to test and debug how the services work together after each code change while minimizing iteration time and cloud costs. Which workflow should you use?

- [ ] A. Use Cloud Shell Editor and Cloud Shell to deploy each iteration. Test the deployed resources from the Google Cloud console.
- [ ] B. Use Cloud Code to develop and deploy the microservices. Test the deployed services and inspect their logs in Cloud Logging.
- [x] C. Run the Cloud Run containers locally against the Bigtable and Pub/Sub emulators. Deploy the code to your Google Cloud project after the local integration tests pass.
- [ ] D. Run unit tests in Cloud Build and require manual approval before the deployment build runs. Then deploy the application to your Google Cloud project.

### Explanation

**Correct Answer**

**C. Run the Cloud Run containers locally against the Bigtable and Pub/Sub emulators. Deploy the code to your Google Cloud project after the local integration tests pass.**

**Exam Reasoning Explanation**

The main task is to test how the microservices interact with their dependencies. Running the containers and dependencies locally lets you reproduce failures, attach a debugger, and rerun the same test without provisioning cloud resources for each iteration.

**Key Exam Clues**

  * “Test and debug how the services work together” points to integration testing.

  * “After each code change” favors a fast feedback loop.

  * “Minimizing iteration time and cloud costs” favors running the containers and their dependencies locally.

**Why This Is Correct**

Run the Cloud Run containers locally with Docker or the Cloud Code emulator. Configure the application clients to use the local Bigtable and Pub/Sub endpoints. Seed the test tables, topics, and subscriptions so you can repeat the same test after each change.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Cloud Shell can deploy the application, but deploying every iteration adds time and can incur cloud resource charges.

  * **Option B — Technically Possible but Not Best.** Cloud Code supports local debugging. The workflow described here deploys first and uses Cloud Logging to investigate the deployed services.

  * **Option D — Different Use Case.** Unit tests and approval gates help control releases. The proposed workflow adds an approval step and does not exercise the interactions with Bigtable and Pub/Sub before deployment.

**Exam Trap**

Cloud Code supports both local debugging and deployment. Check where the containers run and which endpoints their clients call.

**Foundation Concept**

Local integration tests exercise interactions between components. Emulators provide local implementations of service APIs. A deployed test environment is still useful for validating cloud-specific behavior such as IAM and scaling.

**Real-World Connection**

A test can publish a sample event to the local Pub/Sub emulator, run the subscriber container, and verify that it writes the expected row to the Bigtable emulator.

**Memory Hook**

Run locally. Emulate dependencies. Deploy after the integration tests pass.

**30-Second Exam Takeaway**

For rapid MVP iteration, run Cloud Run containers locally and point their clients at the Bigtable and Pub/Sub emulators. Deploy once the local integration tests pass.

**Official References**

  * [Local Cloud Run testing with Docker or the Cloud Code emulator. ](https://docs.cloud.google.com/run/docs/testing/local)

  * [Bigtable emulator setup and client configuration. ](https://docs.cloud.google.com/bigtable/docs/emulator)

  * [Pub/Sub emulator setup and local integration testing. ](https://docs.cloud.google.com/pubsub/docs/emulator)

  * [Cloud Build approval gates. ](https://docs.cloud.google.com/build/docs/securing-builds/gate-builds-on-approval)

---

## Question 16

*Domain 2: Building and Testing Applications*

Your organization uses Google Cloud services and internal applications in Virtual Private Cloud (VPC) networks protected by VPC Service Controls and accessed through Private Service Connect endpoints. Developers use different operating systems, frameworks, and IDEs. You need a consistent development environment that enforces common security controls, reaches private resources, and supports custom tools. What should you recommend?

- [ ] A. Install Cloud Code in the IDEs developers already use. Use Cloud VPN to connect their networks to the VPCs.
- [ ] B. Use Cloud Workstations and let each developer build and maintain their own workstation image.
- [x] C. Use private Cloud Workstations with centrally managed configurations. Add custom tools to images derived from Google’s preconfigured base images, and rebuild the custom images when Google publishes weekly base-image updates.
- [ ] D. Install Cloud Code in the IDEs developers already use. Use Identity-Aware Proxy (IAP) to grant access to the internal services.

### Explanation

**Correct Answer**

**C. Use private Cloud Workstations with centrally managed configurations. Add custom tools to images derived from Google’s preconfigured base images, and rebuild the custom images when Google publishes weekly base-image updates.**

**Exam Reasoning Explanation**

Cloud Workstations gives the platform team a way to define the development environment centrally. A private cluster provides a path to internal resources, and custom images let the team add tools while maintaining a shared baseline.

**Key Exam Clues**

  * “Different operating systems, frameworks, and IDEs” points to a reproducible environment that can support multiple approved configurations.

  * “Enforces common security controls” calls for centrally managed workstation settings.

  * “Reaches private resources” and “supports custom tools” point to private networking and customizable images.

**Why This Is Correct**

Deploy a private workstation cluster in the VPC environment and configure it to reach the required Private Service Connect endpoints within the applicable service perimeter. Use workstation configurations to specify access and container images. Build the team’s tools into images derived from Google’s base images, and automate rebuilds when those base images are updated.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Cloud VPN can connect networks, and Cloud Code adds Google Cloud tooling to supported IDEs. Developers would still maintain separate local runtimes and tools.

  * **Option B — Technically Possible but Not Best.** Cloud Workstations supports custom images. Letting each developer maintain their own image leaves package versions, toolchains, and patch cadence to individuals.

  * **Option D — Different Use Case.** IAP can enforce access to supported applications. Adding it to a local IDE workflow leaves the development runtime and toolchain unmanaged.

**Exam Trap**

Google rebuilds its base images weekly. Your team maintains the custom images and the packages it adds. Automate custom-image rebuilds so base-image updates reach developers.

**Foundation Concept**

A workstation configuration defines the environment developers start with. The container image defines its software, while networking and access settings control how developers connect and which resources the workstation can reach.

**Real-World Connection**

A platform team can publish separate Java and Python images with the tools each team needs while applying the same private networking and access controls to both workstation configurations.

**Memory Hook**

Standardize the configuration. Customize the image. Keep access private.

**30-Second Exam Takeaway**

Use private Cloud Workstations for a consistent development environment inside a protected VPC. Manage configurations centrally and rebuild custom toolchain images when Google updates their base images.

**Official References**

  * [Cloud Workstations configurations and reproducible development environments. ](https://docs.cloud.google.com/workstations/docs/overview)

  * [Private workstation clusters, VPC Service Controls, and Private Service Connect. ](https://docs.cloud.google.com/workstations/docs/configure-vpc-service-controls-private-clusters)

  * [Custom workstation images and automated rebuilds. ](https://docs.cloud.google.com/workstations/docs/customize-container-images)

  * [Cloud Workstations security practices and weekly base-image updates. ](https://docs.cloud.google.com/workstations/docs/set-up-security-best-practices)

---

## Question 17

*Domain 2: Building and Testing Applications*

You’re preparing to load-test a Cloud Run service with Apache JMeter. The load generator must run inside your Google Cloud test VPC. You want to query individual request logs after the test and visualize latency and errors over short intervals without converting log files. Which setup should you use?

- [ ] A. Run JMeter on a Compute Engine VM in the test VPC. Route Cloud Run logs to Cloud Storage and analyze the results in Looker.
- [x] B. Run JMeter on a Compute Engine VM in the test VPC. Route Cloud Run logs to BigQuery with a log sink and visualize the results in Data Studio.
- [ ] C. Run JMeter on your workstation. Route Cloud Run logs to BigQuery with a log sink and analyze the results in Looker.
- [ ] D. Run JMeter on a Compute Engine VM in the test VPC. Route Cloud Run logs to Cloud Storage and connect the bucket to Data Studio.

### Explanation

**Correct Answer**

**B. Run JMeter on a Compute Engine VM in the test VPC. Route Cloud Run logs to BigQuery with a log sink and visualize the results in Data Studio.**

**Exam Reasoning Explanation**

The VM generates controlled traffic from the test VPC. The log sink sends request-level data to BigQuery, where you can query short intervals and connect the results to a Data Studio dashboard.

**Key Exam Clues**

  * “Run inside your Google Cloud test VPC” points to running JMeter on a VM in that network.

  * “Query individual request logs” points to a BigQuery log sink.

  * “Visualize latency and errors over short intervals without converting log files” favors a dashboard connected directly to BigQuery.

**Why This Is Correct**

Create the log sink before running the test and filter it to the Cloud Run service under test. Use JMeter to control concurrency and pacing. Then query the exported logs in BigQuery by timestamp, latency, and HTTP status, and use Data Studio’s BigQuery connector to chart the results.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** The VM satisfies the load-generation requirement. Cloud Storage receives logs in batches, and the logs need a queryable data source before this workflow can analyze them in Looker.

  * **Option C — Violates Requirement.** BigQuery and Looker can support the analysis. The proposed JMeter process runs on a workstation outside the test VPC.

  * **Option D — Technically Possible but Not Best.** Cloud Storage is a valid log destination. Its Data Studio connector expects CSV, so the exported log files would need conversion or another query layer.

**Exam Trap**

The original options used **Looker Studio** , which Google renamed **Data Studio** in April 2026. Look for the direct connection between BigQuery request-log data and the dashboard.

**Foundation Concept**

JMeter generates the workload, Cloud Logging routes the request records, BigQuery queries them, and Data Studio visualizes the results.

**Real-World Connection**

Chart requests per second, HTTP 5xx counts, and p95 latency on the same timeline to see when errors or slow responses start as load increases.

**Memory Hook**

Generate on Compute Engine. Query in BigQuery. Visualize in Data Studio.

**30-Second Exam Takeaway**

Run JMeter on a Compute Engine VM in the test VPC. Set up the Cloud Run log sink to BigQuery before the test, then use Data Studio to visualize request-level results.

**Official References**

  * [Cloud Run load-testing guidance for JMeter and exporting logs to BigQuery. ](https://docs.cloud.google.com/run/docs/about-load-testing)

  * [Cloud Logging export behavior for Cloud Storage destinations. ](https://docs.cloud.google.com/logging/docs/export/storage)

  * [Data Studio’s BigQuery connector. ](https://docs.cloud.google.com/data-studio/connect-to-google-bigquery)

  * [Data Studio naming update and supported data sources. ](https://docs.cloud.google.com/data-studio/welcome)

---

## Question 18

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You’re building a mobile news feed with an optional Node.js backend. The database must store semi-structured articles, serve low-latency reads, support ACID transactions, and remain available during a zonal outage without requiring your team to configure replicas. Mobile clients must be able to access the feed directly, read cached content while offline, and synchronize pending writes when they reconnect. Which solution should you choose?

- [ ] A. Use Cloud SQL and connect through the Node.js backend using the Cloud SQL Node.js Connector.
- [ ] B. Use BigQuery and retrieve feed data through the BigQuery REST API.
- [x] C. Use Firestore in Native mode and access it through the Firebase SDK for Cloud Firestore in the mobile app.
- [ ] D. Use Bigtable and access the feed through a Bigtable client library.

### Explanation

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

---

## Question 19

*Domain 4: Integrating Applications with Google Cloud Services*

Your application streams user behavior events to BigQuery using the BigQuery Storage Write API. If the writer loses its connection before receiving an acknowledgment, it must be able to retry the same append without inserting the batch twice. You want to use the simplest approach supported by the API. What should you do?

- [ ] A. Append events to the default write stream and retry failed requests.
- [ ] B. Publish events to Pub/Sub and use a Cloud Run function to remove duplicates before writing to BigQuery.
- [ ] C. Send events through a Kafka cluster and use a stable UUID as the key for each event.
- [x] D. Create a committed write stream and supply an explicit offset for every append. Retry the same batch at the same offset.

### Explanation

**Correct Answer**

**D. Create a committed write stream and supply an explicit offset for every append. Retry the same batch at the same offset.**

**Exam Reasoning Explanation**

A lost acknowledgment leaves the writer unsure whether BigQuery accepted the batch. An explicit offset gives the retry a fixed position in the stream. BigQuery accepts the batch if that position is the next available offset and rejects a second append at an offset already written.

**Key Exam Clues**

  * “BigQuery Storage Write API” points to native write-stream semantics.

  * “Before receiving an acknowledgment” means the original append might already have succeeded.

  * “Retry the same append without inserting the batch twice” requires reusing the original stream and offset.

**Why This Is Correct**

Create an application-managed `COMMITTED` stream. Record the starting row offset for each batch and pass it to `AppendRows`. If the outcome is uncertain, resend the same batch to the same stream at the same offset. With correct offset tracking, `ALREADY_EXISTS` on that retry indicates that BigQuery already wrote it.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** The default stream provides at-least-once writes. A retry can insert the batch again if the original append succeeded.

  * **Option B — Technically Possible but Not Best.** A function can implement deduplication, but coordinating its deduplication state with the BigQuery write adds work that stream offsets handle for append retries.

  * **Option C — Technically Possible but Not Best.** A UUID identifies an event. Preventing duplicate writes still requires enforcement, and BigQuery does not enforce primary-key uniqueness.

**Exam Trap**

A committed stream needs explicit offsets for exactly-once appends. The guarantee applies within that stream. If the same event arrives at two different offsets, BigQuery can store both copies.

**Foundation Concept**

An offset identifies a row position in a write stream. Reusing that position makes retrying the same append idempotent.

**Real-World Connection**

If a batch starts at offset `500` and the acknowledgment is lost, retry it at `500`. Moving it to the next offset would give BigQuery a new position at which to write the same records.

**Memory Hook**

Same batch, same stream, same offset.

**30-Second Exam Takeaway**

Use an application-created committed stream with explicit offsets for exactly-once append retries. Preserve the original offset whenever you resend a batch.

**Official References**

  * [BigQuery committed streams and exactly-once writes with offsets. ](https://docs.cloud.google.com/bigquery/docs/write-api-streaming)

  * [Storage Write API offset management and retry errors. ](https://docs.cloud.google.com/bigquery/docs/write-api-best-practices)

  * [BigQuery primary-key constraints and enforcement behavior. ](https://docs.cloud.google.com/bigquery/docs/primary-foreign-keys)

---

## Question 20

*Domain 4: Integrating Applications with Google Cloud Services*

Your mobile game uses Firebase, Firestore, and Cloud Run functions. During a recent traffic surge, Firestore API calls returned HTTP `429 RESOURCE_EXHAUSTED`. The game has stabilized, and your incident review confirmed that the requests exceeded a project quota eligible for an increase. Another marketing campaign starts next week. You need more quota headroom and a retry strategy that limits additional load. What should you do?

- [ ] A. Request an increase to the affected quota and retry failed calls after a fixed delay.
- [ ] B. Optimize Firestore queries to reduce reads and writes, and retry transient failures using exponential backoff.
- [ ] C. Optimize Firestore queries to reduce reads and writes, and retry failed calls after a fixed delay.
- [x] D. Request an increase to the affected quota and retry transient failures using exponential backoff.

### Explanation

**Correct Answer**

**D. Request an increase to the affected quota and retry transient failures using exponential backoff.**

**Exam Reasoning Explanation**

The incident review identified a quota bottleneck the team can address before the campaign. A quota increase provides headroom if approved. Exponential backoff reduces retry pressure when requests are temporarily throttled.

**Key Exam Clues**

  * “Project quota eligible for an increase” identifies a limit you can request to change.

  * “Another marketing campaign starts next week” makes it important to submit the request before the surge.

  * “Limits additional load” favors progressively spacing out retries.

**Why This Is Correct**

Request an increase for the quota that was exhausted and verify the approved value before the campaign. For retryable calls, use bounded exponential backoff with jitter. The increasing delay reduces retry frequency, and jitter prevents many clients from retrying at the same moment.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** The quota request addresses the confirmed limit. Fixed retry intervals can synchronize callers and send another burst while the service is still throttling requests.

  * **Option B — Technically Possible but Not Best.** Query optimization reduces demand, and exponential backoff handles transient failures. This option does not increase the confirmed quota before the expected surge.

  * **Option C — Technically Possible but Not Best.** Reducing unnecessary operations can help, but the existing quota stays in place and fixed-delay retries can worsen a burst.

**Exam Trap**

`RESOURCE_EXHAUSTED` can also occur when Firestore traffic ramps up too quickly. The revised scenario confirms an adjustable quota so that a quota increase is justified. If a daily allowance is exhausted, retrying before it resets or is increased will keep hitting the same limit.

**Foundation Concept**

A quota increase changes how much usage the project is allowed. Backoff changes when clients retry. They address different parts of the failure.

**Real-World Connection**

Before the campaign, confirm the approved quota and load-test retry behavior so that throttled requests do not return as a synchronized second wave.

**Memory Hook**

Raise the confirmed quota. Spread out the retries.

**30-Second Exam Takeaway**

When an adjustable Firestore quota is the confirmed bottleneck, request more headroom ahead of the surge. Use bounded exponential backoff with jitter for transient failures.

**Official References**

  * [Firestore RESOURCE_EXHAUSTED causes and troubleshooting. ](https://docs.cloud.google.com/firestore/native/docs/understand-error-codes)

  * [Firestore REST API guidance for quota errors. ](https://firebase.google.com/docs/firestore/use-rest-api)

  * [Google Cloud quota troubleshooting and exponential backoff with jitter. ](https://docs.cloud.google.com/docs/quotas/troubleshoot)

[Requesting and verifying quota adjustments. ](https://docs.cloud.google.com/docs/quotas/view-manage)

---

## Question 21

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are building a mobile app that lets users manage the same to-do lists from multiple devices. Users must be able to view and edit their lists without an internet connection. Connected devices should show changes in real time, and offline edits should synchronize when the device reconnects. Which database design meets these requirements with the least operational effort?

- [x] **A.** Store tasks in Firestore. Use the mobile SDK’s offline persistence and attach snapshot listeners to each user’s task query.
- [ ] **B.** Store tasks in SQLite on each device. Run a scheduled job to synchronize each local database with a copy in Cloud Storage.
- [ ] **C.** Store tasks in Cloud SQL for MySQL. Define a relational schema for lists and tasks, and index the queries the app runs most often.
- [ ] **D.** Store tasks in Bigtable. Design row keys to distribute writes evenly, and enable a change stream to capture task updates.

### Explanation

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

---

## Question 22

*Domain 3: Configuring Cloud-Native Applications for Deployment*

Your team runs an application on Google Kubernetes Engine (GKE) clusters in separate Google Cloud projects for testing and production. Cloud Build runs automated user acceptance tests (UAT) against each candidate container image and is integrated with Artifact Analysis. The Binary Authorization API is enabled in both projects, and you have already created an attestor.

You need production GKE clusters to admit only container images that pass the required UAT checks. What should you do next?

- [ ] **A.** After UAT passes, sign an image attestation with a key stored in a Kubernetes Secret. Require the attestation in a cluster-specific Binary Authorization rule in the production project.
- [x] **B.** After UAT passes, sign an image attestation with a Cloud Key Management Service (Cloud KMS) key. Require the attestation in a cluster-specific Binary Authorization rule in the production project.
- [ ] **C.** After UAT passes, sign an image attestation with a Cloud KMS key. Require the attestation in the default Binary Authorization rule in the UAT project.
- [ ] **D.** After UAT passes, sign an image attestation with a key stored in a Kubernetes Secret. Require the attestation in a cluster-specific Binary Authorization rule in the UAT project.

### Explanation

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

---

## Question 23

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

After a customer places an order, an online retailer runs several HTTP-triggered Cloud Run functions to fulfill it. Each function returns a result that determines which fulfillment step should run next. You need to coordinate these calls while minimizing the time between steps. What should you do?

- [ ] **A.** Use Managed Service for Apache Airflow to invoke the functions with an HTTP operator and route the order using response data in the Airflow DAG.
- [ ] **B.** Use Managed Service for Apache Airflow to invoke the functions as operator tasks and control their execution through Airflow task dependencies.
- [x] **C.** Use Workflows to invoke the functions, capture their responses, and use `switch` conditions to jump to the appropriate next step.
- [ ] **D.** Use Workflows to invoke the functions and have each function send its result to a callback endpoint to resume the workflow.

### Explanation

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

---

## Question 24

*Domain 4: Integrating Applications with Google Cloud Services*

Your team publishes microservice images to Artifact Registry and deploys them to Google Kubernetes Engine (GKE). After a rollout, the application stops behaving as expected. You run `kubectl get pods` and see `CrashLoopBackOff` in the `STATUS` column for one Pod. What should you do first to determine why its container keeps restarting?

- [ ] **A.** Run `gcloud projects get-iam-policy PROJECT_ID` for the project that hosts Artifact Registry. Check whether the node pool’s service account has `roles/artifactregistry.reader`.
- [ ] **B.** In Cloud Logging, query the project that hosts the cluster’s VPC for denied egress to the IP range used by Private Google Access.
- [ ] **C.** Run `kubectl exec -it POD_NAME -- /bin/bash` to open a shell in the affected container. Inspect `/var/log/messages` for errors.
- [x] **D.** Run `kubectl logs POD_NAME --previous` to retrieve the logs from the last terminated container instance. Review them for errors that explain why it exited.

### Explanation

**Correct Answer**

**D. Run**`**kubectl logs POD_NAME --previous**`**to retrieve the logs from the last terminated container instance. Review them for errors that explain why it exited.**

**Exam Reasoning Explanation**

`CrashLoopBackOff` means a container is repeatedly starting and exiting, and Kubernetes is delaying its next restart. The most recent failed instance may have logged the startup error before it exited.

**Key Exam Clues**

  * **“After a rollout”** points to the newly deployed workload as the starting point for investigation.

  * **“CrashLoopBackOff”** indicates repeated container exits followed by a restart delay.

  * **“why its container keeps restarting”** calls for evidence from the failed instance.

**Why This Is Correct**

The `--previous` flag explicitly retrieves the last terminated instance’s logs, if available. Those logs can show a missing environment variable, an invalid configuration, or an application exception. For a Pod with multiple containers, add `-c CONTAINER_NAME` to target the one that is restarting.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** Checking Artifact Registry permissions helps diagnose an image pull denied by IAM. The reported status points to the container’s restart cycle.

  * **Option B — Different Use Case.** Checking denied egress makes sense when Pod events show that a node cannot reach the registry. It gives no direct evidence about why this container exited.

  * **Option C — Technically Possible but Not Best.** `kubectl exec` requires the container to be running and the image to contain Bash. A container that exits quickly may offer no time to attach, and its application logs may go to standard output or standard error.

**Exam Trap**

`CrashLoopBackOff` points to repeated container exits. `ImagePullBackOff` points to repeated failures to retrieve an image. Use the status to decide whether to investigate container startup or registry access.

**Foundation Concept**

`kubectl logs --previous` targets the prior container instance within the same Pod. `kubectl describe pod` shows termination details and events, which help when the previous instance produced no logs.

**Real-World Connection**

If a new release exits because it cannot find a required environment variable, the previous container logs can name the missing variable and direct you to the Deployment configuration.

**Memory Hook**

Crash loop? Read the previous container’s logs.

**30-Second Exam Takeaway**

For `CrashLoopBackOff`, start with `kubectl logs POD_NAME --previous`. If the logs are empty, check the container’s last termination reason and Pod events with `kubectl describe pod`.

**Official References**

  * [Google Cloud — Troubleshoot CrashLoopBackOff events: ](https://docs.cloud.google.com/kubernetes-engine/docs/troubleshooting/crashloopbackoff-events)

  * [Kubernetes — kubectl logs: ](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/)

  * [Google Cloud — Troubleshoot image pulls: ](https://docs.cloud.google.com/kubernetes-engine/docs/troubleshooting/image-pulls)

  * [Kubernetes — kubectl exec: ](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/)

---

## Question 25

*Domain 4: Integrating Applications with Google Cloud Services*

Your team uses Cloud Build to build and test container images, stores them in Artifact Registry, and deploys them to a Cloud Run service. You need Cloud Run to reject any image that has not passed the required tests. Which approach enforces this requirement with the least operational overhead?

- [ ] **A.** Deploy a tagged Cloud Run revision with no service traffic. Test it at its revision-specific URL, then route service traffic to the revision if it passes.
- [ ] **B.** Provision a Google Kubernetes Engine (GKE) cluster. Confirm that the image passed all required tests, then deploy it to the cluster.
- [ ] **C.** Generate build provenance in Cloud Build. Confirm that the image passed all required tests, then deploy it to Cloud Run.
- [x] **D.** Enable Binary Authorization for the Cloud Run service. Create an attestation for each image after it passes all required tests, and enforce a policy that requires the attestation at deployment.

### Explanation

**Correct Answer**

**D. Enable Binary Authorization for the Cloud Run service. Create an attestation for each image after it passes all required tests, and enforce a policy that requires the attestation at deployment.**

**Exam Reasoning Explanation**

The requirement is a deployment gate. Cloud Build supplies evidence that the image passed testing, and Cloud Run checks that evidence before accepting a new revision. The existing pipeline and runtime stay in place.

**Key Exam Clues**

  * **“uses Cloud Build to build and test”** identifies where to create the attestation after the tests succeed.

  * **“Cloud Run to reject any image”** calls for enforcement at deployment.

  * **“least operational overhead”** favors a managed policy on the existing service.

**Why This Is Correct**

Make attestation creation depend on all required tests passing. The attestation is signed for the exact image digest that was tested. When a new revision is deployed, Binary Authorization uses a trusted attestor to verify that signature. An image without a valid attestation fails the policy check.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** A tag and zero-percent traffic allocation let you validate a revision before routing normal service traffic to it. The revision has already been deployed when that validation begins.

  * **Option B — Violates Requirement.** This moves the workload from Cloud Run to GKE, adds a cluster to operate, and leaves enforcement to the deployment process.

  * **Option C — Technically Possible but Not Best.** A pipeline can check its test results before deploying, and build provenance records how the image was built. This option leaves Cloud Run without a policy that enforces the test requirement for other deployment paths.

**Exam Trap**

The built-in `built-by-cloud-build` attestor establishes that Cloud Build produced an image. If the requirement names a specific test suite, issue a test attestation only after that suite passes.

**Foundation Concept**

An image digest identifies exact image contents. A policy that verifies an attestation against the digest keeps the approval tied to the tested artifact even if a registry tag is moved.

**Real-World Connection**

If an engineer attempts a manual deployment with an image that skipped CI, Cloud Run rejects the new revision under the enforced policy because the digest lacks the required test attestation.

**Memory Hook**

Pass the tests. Sign the digest. Enforce at deploy time.

**30-Second Exam Takeaway**

When Cloud Run must admit only tested images, attest the image digest after the required tests succeed and configure Binary Authorization to require that attestation for new revisions.

**Official References**

  * [Google Cloud — Binary Authorization setup for Cloud Run: ](https://docs.cloud.google.com/binary-authorization/docs/run/overview)

  * [Google Cloud — Attestations overview: ](https://docs.cloud.google.com/binary-authorization/docs/attestations)

  * [Google Cloud — Generate and validate build provenance: ](https://docs.cloud.google.com/build/docs/securing-builds/generate-validate-build-provenance)

  * [Google Cloud — Cloud Run rollouts, gradual rollbacks, and traffic migration: ](https://docs.cloud.google.com/run/docs/rollouts-rollbacks-traffic-migration)

---

## Question 26

*Domain 4: Integrating Applications with Google Cloud Services*

You are building an internal web application for a company that uses Google Workspace. Authorized employees must be able to sign in with their existing work accounts. The application must scale with demand, and your team wants to minimize the infrastructure and authentication code it maintains. Which two actions should you take? **(Choose two.)**

- [ ] **A.** Provision a Compute Engine VM in a VPC, install a web server, and deploy the application to the VM.
- [ ] **B.** Store user records and password hashes in Cloud SQL, and build a sign-in page that checks employee credentials.
- [x] **C.** Configure Identity-Aware Proxy (IAP) for the application and grant `roles/iap.httpsResourceAccessor` to authorized employees.
- [ ] **D.** Configure Identity-Aware Proxy (IAP) for the application and grant `roles/iap.tunnelResourceAccessor` to authorized employees.
- [x] **E.** Package the application as a container image and deploy it as a Cloud Run service.

### Explanation

**Correct Answer**

**C. Configure Identity-Aware Proxy (IAP) for the application and grant**`**roles/iap.httpsResourceAccessor**`**to authorized employees.**

**E. Package the application as a container image and deploy it as a Cloud Run service.**

**Exam Reasoning Explanation**

The scenario calls for managed hosting and managed employee access. Cloud Run handles container hosting and scaling. IAP uses the employees’ Google identities and checks their permissions before forwarding requests.

**Key Exam Clues**

  * **“existing work accounts”** points to using Google Workspace identities.

  * **“authorized employees”** calls for granting access to specific users or groups.

  * **“scale with demand”** and **“minimize the infrastructure and authentication code”** favor a managed runtime and a managed sign-in layer.

**Why This Is Correct**

  * **Option C** enables IAP directly on the Cloud Run service. Grant the IAP-secured Web App User role (`roles/iap.httpsResourceAccessor`) to the employees or group that need access. IAP authenticates users and checks their authorization before forwarding the request.

  * **Option E** runs the container as an HTTP service on a fully managed platform. Cloud Run scales instances with demand, so the team can focus on the application instead of maintaining VMs and web servers.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** A VM can host the application, but the team would manage the operating system, web server, and scaling setup.

  * **Option B — Technically Possible but Not Best.** Cloud SQL can store credential records, but the team would have to build and maintain sign-in, password lifecycle, and session handling. IAP can use the company’s existing Google Workspace identities.

  * **Option D — Different Use Case.** `roles/iap.tunnelResourceAccessor` grants access to IAP-secured TCP tunnels, such as SSH access to a VM. Browser access to an IAP-protected web app uses the HTTPS resource accessor role.

**Exam Trap**

The IAM roles apply to different identities. Employees receive `roles/iap.httpsResourceAccessor` to access the web app. The IAP service agent uses `roles/run.invoker` to forward authorized requests to Cloud Run.

**Foundation Concept**

IAP checks who is making an HTTPS request and whether they have access to the application. Cloud Run executes the application after that check.

**Real-World Connection**

For an internal finance portal, grant the IAP web access role to the finance team’s Google group on the Cloud Run service. The team can then manage access through group membership without changing the application.

**Memory Hook**

Cloud Run runs the app. IAP checks the user.

**30-Second Exam Takeaway**

For a scalable employee web app that uses Google Workspace sign-in, deploy the container to Cloud Run and enable IAP. Grant `roles/iap.httpsResourceAccessor` to the users or groups that need browser access.

**Official References**

  * [Google Cloud — Configure IAP for Cloud Run: ](https://docs.cloud.google.com/run/docs/securing/identity-aware-proxy-cloud-run)

  * [Google Cloud — Identity-Aware Proxy overview: ](https://docs.cloud.google.com/iap/docs/concepts-overview)

  * [Google Cloud — What is Cloud Run?: ](https://docs.cloud.google.com/run/docs/overview/what-is-cloud-run)

  * [Google Cloud — Use IAP for TCP forwarding: ](https://docs.cloud.google.com/iap/docs/using-tcp-forwarding)

---

## Question 27

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

An online retailer manages its APIs in Apigee. The `store-prod` environment group contains exactly two environments, `orders-prod` and `users-prod`. The operations team needs read-only access to review API traffic trends in those two environments. Which configuration follows Google Cloud best practices?

- [ ] **A.** Grant each operations team member the Apigee API Reader role on both environments. Review traffic in Apigee API Analytics.
- [ ] **B.** Grant the operations team the Apigee Analytics Viewer role on both environments. Review traffic in Cloud Monitoring.
- [x] **C.** Grant the operations team the Apigee Analytics Viewer role on both environments. Review traffic in Apigee API Analytics.
- [ ] **D.** Grant each operations team member the Apigee API Reader role on both environments. Review traffic in Cloud Monitoring.

### Explanation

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

---

## Question 28

*Domain 4: Integrating Applications with Google Cloud Services*

A recently migrated media application stores videos and images in Cloud Storage. After the application goes viral, users report intermittent failures, and the number of HTTP `429 Too Many Requests` responses from the Cloud Storage APIs rises tenfold. You need the application to recover from these errors and remain stable during future traffic spikes. What should you do?

- [x] **A.** Configure the application to retry Cloud Storage requests that receive HTTP 429, using exponential backoff between attempts.
- [ ] **B.** Move the videos and images to Firestore and replace the application’s Cloud Storage calls with Firestore operations.
- [ ] **C.** Refactor the application to eliminate unnecessary Cloud Storage API calls and reduce its overall request volume.
- [ ] **D.** Compress the videos and images to reduce storage and bandwidth usage, and add a custom limit on concurrent Cloud Storage API calls.

### Explanation

**Correct Answer**

**A. Configure the application to retry Cloud Storage requests that receive HTTP 429, using exponential backoff between attempts.**

**Exam Reasoning Explanation**

The immediate problem is that Cloud Storage is throttling requests during a traffic surge. Exponential backoff lets eligible requests recover after waiting and reduces the risk that simultaneous retries prolong the overload.

**Key Exam Clues**

  * **“HTTP**`**429 Too Many Requests**`**”** signals throttling and is a retryable response for eligible Cloud Storage operations.

  * **“rises tenfold”** suggests many clients could be retrying at the same time.

  * **“remain stable during future traffic spikes”** calls for a repeatable retry policy in the application.

**Why This Is Correct**

Increase the delay after each retryable failure, add jitter to spread retries across clients, and cap the total retry time. Configure the Cloud Storage client library’s retry policy where available. Retry idempotent operations safely and use appropriate preconditions for conditionally idempotent writes.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Different Use Case.** Firestore is a document database with a 1 MiB document limit. Moving media there would require a redesign without addressing how the application handles throttled requests.

  * **Option C — Technically Possible but Not Best.** Eliminating unnecessary calls reduces load. Requests that still receive HTTP 429 need a recovery strategy.

  * **Option D — Technically Possible but Not Best.** Compression reduces bytes transferred, and a concurrency limit can reduce pressure on Cloud Storage. Neither step recovers requests that Cloud Storage has already throttled.

**Exam Trap**

Immediate retries can amplify the original spike. Exponential backoff spaces out attempts, and jitter keeps clients from retrying on the same schedule.

**Foundation Concept**

Backoff changes **when** a request is retried. Idempotency determines **whether** repeating that operation is safe.

**Real-World Connection**

If many users request the same video during a launch, the application can retry throttled reads on staggered schedules. A retry deadline keeps persistent failures from tying up requests indefinitely.

**Memory Hook**

On 429, back off, add jitter, and cap retries.

**30-Second Exam Takeaway**

For transient Cloud Storage throttling, use bounded exponential backoff with jitter on eligible requests. If 429s persist after backoff, investigate sustained request rates and how traffic is distributed across objects.

**Official References**

  * [Google Cloud — Cloud Storage retry strategy: ](https://docs.cloud.google.com/storage/docs/retry-strategy)

  * [Google Cloud — Cloud Storage request rate and access distribution guidelines: ](https://docs.cloud.google.com/storage/docs/request-rate)

  * [Google Cloud — Firestore quotas and limits: ](https://docs.cloud.google.com/firestore/quotas)

---

## Question 29

*Domain 2: Building and Testing Applications*

You are designing a container build pipeline for an application that runs on Google Kubernetes Engine (GKE). The cluster must accept only images produced by this pipeline. Source code and build artifacts must stay within your controlled environment and be protected against unauthorized transfer. Which configuration meets both requirements?

- [ ] **A.** Run Cloud Build in the default worker pool. Push the images to a private container registry in your VPC and configure VPC firewall rules to deny traffic to and from public networks.
- [ ] **B.** Run Cloud Build in a private worker pool. Push the images to Artifact Registry and protect the repository with customer-managed encryption keys (CMEK).
- [ ] **C.** Run Cloud Build in the default worker pool. Push the images to Artifact Registry and configure Binary Authorization on GKE to require a signed build attestation.
- [x] **D.** Run Cloud Build in a private worker pool without public egress. Protect the pipeline’s services with a VPC Service Controls perimeter and require the pipeline’s signed attestations through Binary Authorization on GKE.

### Explanation

**Correct Answer**

**D. Run Cloud Build in a private worker pool without public egress. Protect the pipeline’s services with a VPC Service Controls perimeter and require the pipeline’s signed attestations through Binary Authorization on GKE.**

**Exam Reasoning Explanation**

The pipeline needs two controls. Private workers and a service perimeter limit where build data can go. Binary Authorization checks where each image came from before GKE admits it.

**Key Exam Clues**

  * **“only images produced by this pipeline”** calls for an attestation tied to the approved pipeline.

  * **“stay within your controlled environment”** points to a private worker pool with public egress disabled.

  * **“protected against unauthorized transfer”** calls for a service perimeter around the supported services that handle source and artifacts.

**Why This Is Correct**

Configure the private pool with `NO_PUBLIC_EGRESS` and place the projects and supported services that handle build data inside the VPC Service Controls perimeter. Give the approved pipeline’s build identity permission to sign attestations for the image digests it produces. Configure Binary Authorization on GKE to verify those attestations and block images that lack them.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** Firewall rules on your VPC do not govern the Cloud Build default workers’ public internet access. This option also lacks an admission check for image provenance.

  * **Option B — Different Use Case.** CMEK protects artifacts at rest. It supplies neither a service perimeter for data transfers nor an admission policy for GKE.

  * **Option C — Violates Requirement.** Binary Authorization can enforce signed build provenance. VPC Service Controls protection for Cloud Build requires a private pool, so the default pool leaves the build data protection requirement unmet.

**Exam Trap**

For a requirement tied to **one pipeline** , check who can generate the accepted attestation. A project-wide build attestation can also cover images from other builds in that project. A pipeline-specific signing identity gives GKE a way to enforce the narrower requirement.

**Foundation Concept**

VPC Service Controls governs data movement across a service perimeter. Binary Authorization verifies evidence about an image at deployment time.

**Real-World Connection**

If another pipeline can upload an image to the same Artifact Registry repository, the production cluster still blocks that image unless its digest has a valid attestation from the approved signer.

**Memory Hook**

Private pool for the build. Perimeter for the data. Attestation for deployment.

**30-Second Exam Takeaway**

Use Cloud Build private pools without public egress and VPC Service Controls to protect the build environment. Require a trusted, pipeline-specific attestation in the GKE Binary Authorization policy.

**Official References**

  * [Google Cloud — Use VPC Service Controls with Cloud Build: ](https://docs.cloud.google.com/build/docs/private-pools/using-vpc-service-controls)

  * [Google Cloud — Protect Artifact Registry repositories in a service perimeter: ](https://docs.cloud.google.com/artifact-registry/docs/securing-with-vpc-sc)

  * [Google Cloud — Create a Binary Authorization attestation in a Cloud Build pipeline: ](https://docs.cloud.google.com/binary-authorization/docs/cloud-build)

  * [Google Cloud — Control access and protect artifacts: ](https://docs.cloud.google.com/artifact-registry/docs/protect-artifacts)

---

## Question 30

*Domain 2: Building and Testing Applications*

An ecommerce site stores customer orders in Cloud SQL for PostgreSQL. Marketing data scientists run reports against the same database, slowing the website when their queries run. You need to give the team an up-to-date order dataset and move reporting queries off the production database. What should you do?

- [ ] **A.** Use Cloud Scheduler to invoke a Cloud Run function every hour. Have the function export order data from Cloud SQL as CSV files in Cloud Storage.
- [x] **B.** Create a BigQuery dataset for the marketing team. Use Datastream to replicate the relevant Cloud SQL tables into that dataset.
- [ ] **C.** Create a Bigtable table for the marketing team. Update the application to write each order change to both Cloud SQL and Bigtable.
- [ ] **D.** Give the marketing team a clone of the Cloud SQL instance. Schedule a job to replace the clone every 15 minutes.

### Explanation

**Correct Answer**

**B. Create a BigQuery dataset for the marketing team. Use Datastream to replicate the relevant Cloud SQL tables into that dataset.**

**Exam Reasoning Explanation**

The website needs Cloud SQL for order transactions. Marketing needs a current copy for analytical queries. Datastream keeps the BigQuery copy up to date in near real time, and the reports run on BigQuery.

**Key Exam Clues**

  * **“run reports against the same database”** identifies the contention between reporting and transactions.

  * **“up-to-date order dataset”** favors continuous replication over periodic copies.

  * **“move reporting queries off the production database”** calls for a separate analytics destination.

**Why This Is Correct**

Datastream can backfill existing records and use PostgreSQL logical replication to capture subsequent changes from the write-ahead log. Replicating only the relevant tables limits the source-side workload. The initial backfill and ongoing replication still consume some source resources, but report queries no longer compete with website transactions.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Hourly exports produce snapshots that become stale between runs. Repeated exports can also consume resources on the source database.

  * **Option C — Technically Possible but Not Best.** Dual writes require application changes and a way to recover if one write succeeds and the other fails. The team would also need a separate backfill for existing orders.

  * **Option D — Technically Possible but Not Best.** A clone isolates reporting queries, but each clone is a point-in-time copy. Replacing it every 15 minutes creates recurring provisioning work and leaves gaps in freshness.

**Exam Trap**

A recent clone starts falling behind as soon as the source changes. Change data capture continuously sends new changes to the reporting destination.

**Foundation Concept**

Cloud SQL serves the transactional workload. Datastream moves changes to BigQuery, where analytical queries use separate compute resources.

**Real-World Connection**

During a promotion, marketing can run sales reports in BigQuery while customers continue placing orders in Cloud SQL. New orders flow into the reporting dataset as Datastream processes their changes.

**Memory Hook**

Transact in Cloud SQL. Stream with Datastream. Report in BigQuery.

**30-Second Exam Takeaway**

When reports slow a transactional PostgreSQL database and the data needs to stay current, use Datastream to replicate the required tables to BigQuery. Run the reports against the replicated dataset.

**Official References**

  * [Google Cloud — Configure a Cloud SQL for PostgreSQL database for change data capture: ](https://docs.cloud.google.com/datastream/docs/configure-cloudsql-psql)

  * [**Google Cloud — BigQuery destination for Datastream:**](https://docs.cloud.google.com/datastream/docs/destination-bigquery)

[Google Cloud — Cloud SQL import and export best practices: ](https://docs.cloud.google.com/sql/docs/postgres/import-export)

  * [Google Cloud — Clone Cloud SQL for PostgreSQL instances: ](https://docs.cloud.google.com/sql/docs/postgres/clone-instance)

---

## Question 31

*Domain 2: Building and Testing Applications*

A production web application uses Cloud Run and Cloud Storage. To restore service, you need to run a workaround script from the application’s Git repository and verify that it worked. Your corporate laptop is unavailable, but you can access the repository and the Google Cloud project from a personal computer using your corporate credentials. What should you do to apply the workaround quickly and minimize additional cost?

- [ ] **A.** Install Visual Studio Code and the Cloud Code extension on your personal computer. Use Cloud Code to check the Cloud Run logs, then run the workaround script and verify recovery.
- [x] **B.** Open Cloud Shell from the Google Cloud console on your personal computer. Clone the Git repository, run the workaround script, and verify recovery.
- [ ] **C.** Install the Google Cloud CLI on your personal computer and authorize it to access the project. Clone the Git repository, run the workaround script, and verify recovery.
- [ ] **D.** Create and launch a Cloud Workstations environment from your personal computer. Set up API access, clone the Git repository, run the workaround script, and verify recovery.

### Explanation

**Correct Answer**

**B. Open Cloud Shell from the Google Cloud console on your personal computer. Clone the Git repository, run the workaround script, and verify recovery.**

**Exam Reasoning Explanation**

The immediate task is to clone a repository and run a script. Cloud Shell provides a browser-based terminal with Git and the `gcloud` CLI already installed, so you can start without setting up the personal computer or provisioning a workstation.

**Key Exam Clues**

  * **“corporate laptop is unavailable”** favors a browser-based environment.

  * **“workaround script from the application’s Git repository”** requires Git and a terminal.

  * **“quickly and minimize additional cost”** favors an existing, preconfigured environment.

**Why This Is Correct**

Sign in to the Google Cloud console with your corporate account, open Cloud Shell, and authorize the session when prompted. Use your existing repository credentials to clone the code and run the script. Cloud Shell itself is free for users with a Google Cloud account.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Cloud Code can display Cloud Run logs, but installing an editor and an extension adds setup before you can run the script.

  * **Option C — Technically Possible but Not Best.** A local CLI can run the Google Cloud commands once it is installed and authorized. Cloud Shell already has that CLI and Git ready to use.

  * **Option D — Technically Possible but Not Best.** Cloud Workstations provides managed development environments. Creating one for a one-time workaround adds provisioning time and billable workstation resources.

**Exam Trap**

Cloud Shell authorization covers Google Cloud access. A private Git repository can still require its own sign-in or credentials before you can clone it.

**Foundation Concept**

Cloud Shell runs commands in a Google-hosted environment. The browser gives you access to that environment from the device you have available.

**Real-World Connection**

An on-call developer can run the workaround from Cloud Shell, send a request through the affected application path, and check Cloud Run logs to confirm recovery.

**Memory Hook**

Browser, Git, and `gcloud` ready to use. Think Cloud Shell.

**30-Second Exam Takeaway**

For an urgent Git or Google Cloud CLI task from a computer without your usual tools, use Cloud Shell. It gives you a ready-to-use terminal without local installation or new workstation provisioning.

**Official References**

  * [Google Cloud — How Cloud Shell works: ](https://docs.cloud.google.com/shell/docs/how-cloud-shell-works)

  * [Google Cloud — Cloud Shell pricing: ](https://cloud.google.com/shell/pricing)

  * [Google Cloud — Install the Cloud Code for VS Code extension: ](https://docs.cloud.google.com/code/docs/vscode/install)

  * [Google Cloud — Cloud Workstations pricing: ](https://cloud.google.com/workstations/pricing)

---

## Question 32

*Domain 4: Integrating Applications with Google Cloud Services*

Your team develops an App Engine application backed by Cloud SQL for PostgreSQL. Before deploying a new version to the shared development environment, you want to test the code locally against the Cloud SQL instance. Traffic from your workstation to Cloud SQL must be encrypted, the connection must be authorized through IAM, and the application must authenticate to PostgreSQL. What should you do before starting the local development server?

- [ ] **A.** Run HAProxy and the Cloud SQL Auth Proxy on a Compute Engine VM. Authorize the proxy using the VM’s service account and point the local application at the VM’s IP address.
- [ ] **B.** Install PostgreSQL on your workstation and start a local database. Configure the application to connect to that database on `localhost`.
- [x] **C.** Install and start the Cloud SQL Auth Proxy on your workstation, targeting the Cloud SQL instance. Configure the application to connect to the proxy on `localhost`.
- [ ] **D.** Point the local application directly at the Cloud SQL instance’s private IP address. Encrypt database fields before writing them and store the decryption key in an App Engine environment variable.

### Explanation

**Correct Answer**

**C. Install and start the Cloud SQL Auth Proxy on your workstation, targeting the Cloud SQL instance. Configure the application to connect to the proxy on**`**localhost**`**.**

**Exam Reasoning Explanation**

The app must exercise the actual Cloud SQL instance during local testing. A proxy on the same workstation gives the PostgreSQL driver a local endpoint and handles the IAM-authorized, encrypted connection to Cloud SQL.

**Key Exam Clues**

  * **“test the code locally against the Cloud SQL instance”** requires access to the managed database from the workstation.

  * **“traffic from your workstation to Cloud SQL must be encrypted”** identifies the network leg that needs TLS.

  * **“authorized through IAM”** and **“authenticate to PostgreSQL”** identify two distinct access checks.

**Why This Is Correct**

Start the Cloud SQL Auth Proxy with the instance connection name and Google credentials that have Cloud SQL Client access. The proxy listens on `localhost` and establishes the encrypted connection to Cloud SQL. Configure the application’s PostgreSQL driver to use the local listener and an authorized database login. If the instance uses automatic IAM database authentication, run the proxy with `--auto-iam-authn` and connect as the configured IAM database user.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** The proxy secures the VM-to-Cloud SQL connection. This setup supplies no transport encryption for the workstation-to-VM connection and adds a VM and a second proxy to manage.

  * **Option B — Different Use Case.** Local PostgreSQL is useful for isolated tests. It does not exercise the application’s connection or authentication to the Cloud SQL instance.

  * **Option D — Violates Requirement.** Field-level encryption protects selected values. The database connection still needs its own TLS configuration and authentication, which this option does not provide.

**Exam Trap**

The default connection from the application to the local proxy listener stays on the workstation and is unencrypted. The proxy encrypts the network connection from the workstation to Cloud SQL. That distinction explains why the proxy should run alongside the local app.

**Foundation Concept**

IAM authorizes the proxy to connect to the Cloud SQL instance. PostgreSQL authenticates the database user and applies that user’s database permissions.

**Real-World Connection**

A developer can run a local App Engine test against the shared development database by pointing the app at the proxy’s loopback port, then verify that database reads and writes work before deploying a new version.

**Memory Hook**

App to `localhost`. Proxy to Cloud SQL.

**30-Second Exam Takeaway**

For secure local testing against Cloud SQL, run the Cloud SQL Auth Proxy alongside your application. Point the database driver at the loopback listener and configure the PostgreSQL login separately.

**Official References**

  * [Google Cloud — Connect to Cloud SQL from App Engine standard environment: ](https://docs.cloud.google.com/sql/docs/postgres/connect-app-engine-standard)

  * [Google Cloud — About the Cloud SQL Auth Proxy: ](https://docs.cloud.google.com/sql/docs/postgres/sql-proxy)

  * [Google Cloud — Connect using the Cloud SQL Auth Proxy: ](https://docs.cloud.google.com/sql/docs/postgres/connect-auth-proxy)

  * [Google Cloud — Log in using IAM database authentication: ](https://docs.cloud.google.com/sql/docs/postgres/iam-logins)

---

## Question 33

*Domain 4: Integrating Applications with Google Cloud Services*

You are load-testing a public web application through its default Cloud Run `run.app` URL. The service responds normally at low request rates, but latency rises and requests start failing under sustained heavy load. What should you check first, and what should you change if that check confirms a capacity limit?

- [x] **A.** Compare the Cloud Run instance count during the test with the configured maximum. Increase the maximum if the service is reaching that limit.
- [ ] **B.** Check whether Cloud Armor is treating the test traffic as a distributed denial-of-service attack. Disable the relevant Cloud Armor policies if they are blocking requests.
- [ ] **C.** Confirm the traffic spike in Cloud Monitoring. If needed, split traffic and send some requests to an earlier Cloud Run revision.
- [ ] **D.** Check the Cloud Run minimum instance setting. If needed, raise it to match the number of virtual users in the load test.

### Explanation

**Correct Answer**

**A. Compare the Cloud Run instance count during the test with the configured maximum. Increase the maximum if the service is reaching that limit.**

**Exam Reasoning Explanation**

The load test already establishes that traffic increased. The next useful check is whether Cloud Run kept adding instances as demand rose or reached its configured limit when latency and errors increased.

**Key Exam Clues**

  * **“responds normally at low request rates”** indicates that the issue appears as demand increases.

  * **“sustained heavy load”** points to checking scale-out capacity.

  * **“default Cloud Run**`**run.app**`**URL”** identifies a direct request path to the service.

**Why This Is Correct**

Compare the **Container instance count** metric in Cloud Monitoring with the effective maximum for the service or revision. If the count reaches that limit when latency and errors rise, and quotas and downstream systems can support more instances, raise the limit and rerun the same test. Cloud Run can return HTTP 429 when no instance becomes available to handle a queued request. (`https://docs.cloud.google.com/run/docs/troubleshooting`)

**Why the Other Options Are Not the Best Fit**

  * **Option B — Different Use Case.** Cloud Armor filters requests that pass through a configured load balancer. The test sends traffic directly to the default Cloud Run URL.

  * **Option C — Technically Possible but Not Best.** Traffic splitting can help during a rollout or when investigating a revision-specific regression. Confirming a known traffic increase and shifting requests does not determine whether the tested revision reached its scaling limit.

  * **Option D — Technically Possible but Not Best.** Minimum instances keep capacity warm and can reduce startup latency. Matching that value to virtual users ignores per-instance concurrency and does not raise the scale-out ceiling.

**Exam Trap**

Minimum instances control warm capacity. Maximum instances control how far the service can scale out. A sharp startup delay and a sustained plateau at the maximum point to different settings.

**Foundation Concept**

Correlate request rate, latency, errors, and instance count over the same time window. If the instance count stays below its limit, investigate other bottlenecks such as container concurrency, slow requests, or downstream dependencies.

**Real-World Connection**

If the instance count flattens at the configured maximum while errors rise, rerun the same test after increasing the limit. A drop in errors alongside higher instance counts supports the diagnosis.

**Memory Hook**

Minimum keeps instances warm. Maximum sets the scale-out ceiling.

**30-Second Exam Takeaway**

When Cloud Run slows down under sustained load, compare the instance count with the configured maximum. Raise it when the metrics confirm saturation and the rest of the system can handle the additional traffic.

**Official References**

  * [Google Cloud — Troubleshoot Cloud Run issues ](https://docs.cloud.google.com/run/docs/troubleshooting)— Explains how to diagnose instance-limit saturation and capacity-related HTTP 429 errors. 

  * [Google Cloud — Set minimum instances for services ](https://docs.cloud.google.com/run/docs/configuring/min-instances)— Explains how minimum instances keep capacity warm. 

  * [**Google Cloud — Integrate Cloud Armor with other Google products**](https://docs.cloud.google.com/armor/docs/integrating-cloud-armor) — Describes Cloud Armor’s load balancer integration and the direct Cloud Run URL.

---

## Question 34

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are deploying a production web application made up of several Cloud Run microservices. Some services must accept requests from anonymous visitors. The others must require users to sign in with a Google identity and be authorized before they can access the service. You want to enforce these policies with minimal custom code and administrative effort. How should you configure access?

- [ ] **A.** Expose all microservices through Cloud Endpoints with Firebase Authentication. Use Firebase Security Rules to define which services require sign-in and which allow anonymous requests.
- [x] **B.** Deploy the public and restricted microservices as separate Cloud Run services. Allow unauthenticated access to the public services. Enable Identity-Aware Proxy (IAP) on the restricted services, set their ingress to `internal-and-cloud-load-balancing`, and route external requests through an external Application Load Balancer.
- [ ] **C.** Enable IAP for every microservice. Define access policies for the restricted services and grant `allAuthenticatedUsers` access to the public services.
- [ ] **D.** Enable IAP for every microservice. Deploy a custom authorization service that decides which requests can reach each backend.

### Explanation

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

---

## Question 35

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are moving a containerized application to Cloud Run. Cloud Build will build the container image and push it to Artifact Registry, and Cloud Deploy will release it to production. You need a control that blocks images from being deployed unless their security approval can be verified. What should you do?

- [ ] **A.** Scan the image with Artifact Analysis and use Cloud Key Management Service (Cloud KMS) to encrypt it before the production rollout.
- [x] **B.** Configure Binary Authorization to require a valid attestation signed with a trusted key for each image deployed to production.
- [ ] **C.** Apply a Cloud Armor security policy at the load balancer in front of the production Cloud Run service.
- [ ] **D.** Store the encrypted container image in Secret Manager and deploy it to production from there.

### Explanation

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

---

## Question 36

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your company runs a financial risk calculation API on Cloud Run and exposes it over gRPC. The CI/CD pipeline has built a container image with an optimized calculator and stored it in Artifact Registry. For the first stage of the rollout, only customers who signed up for early access should use the optimized calculator. Everyone else should continue using the existing calculator. Which rollout strategy should you use?

- [x] **A.** Deploy the image as a new Cloud Run revision and use a feature flag to enable the optimized calculator for customers who opted in.
- [ ] **B.** Move traffic to the new Cloud Run revision and enable session affinity to keep each client’s requests on the same instance where possible.
- [ ] **C.** Deploy the image alongside the current version in a blue/green rollout and switch production traffic to the new version after validation.
- [ ] **D.** Split traffic between the Cloud Run revisions, assigning the new revision a traffic percentage equal to the percentage of customers who opted in.

### Explanation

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

---

## Question 37

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your team maintains the backend API for a growing ecommerce site. As request volume rises, Cloud SQL is taking longer to respond, and some customer requests time out. You need to reduce the database work required to serve the API and improve response times. Which approach should you use?

- [ ] **A.** Expose the API through Apigee, enforce rate limits and access controls, and use Pub/Sub to queue incoming requests for backend processing.
- [ ] **B.** Expose the API through Cloud Load Balancing, allocate more memory to the Cloud SQL instances, and implement rate limiting in the application.
- [x] **C.** Expose the API through Apigee, cache frequently accessed data in Memorystore for Redis, and retry transient failures with exponential backoff.
- [ ] **D.** Expose the API through Cloud Load Balancing, enable Cloud CDN on the load balancer backend to cache responses, and retry transient failures with exponential backoff.

### Explanation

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

---

## Question 38

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are releasing a new feature on a production Cloud Run service. Your site reliability engineering team requires a gradual rollout so that a regression affects only a small share of requests before it is detected. You want to meet this requirement with minimal configuration. What should you do?

- [ ] **A.** Deploy with **Serve this revision immediately** selected. Monitor for errors and roll back to the previous revision if issues appear.
- [x] **B.** Deploy with **Serve this revision immediately** unchecked. Assign a small percentage of traffic to the new revision, monitor for errors, and increase its share as appropriate.
- [ ] **C.** Configure the frontend load balancer to switch traffic between the existing and new revisions during the rollout.
- [ ] **D.** Modify the application to direct a small percentage of users to the new revision, and increase that percentage after validation.

### Explanation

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

---

## Question 39

*Domain 4: Integrating Applications with Google Cloud Services*

You are developing a discussion portal on Cloud Run. An incoming request passes through several microservices before the portal returns a response, and some services query databases along the way. You plan to load-test the portal and need to identify which parts of the request path slow down under load. What should you do?

- [ ] A. Add a time series of per-service elapsed times to each response. Use Observability Analytics in Cloud Logging to build a heatmap of potential bottlenecks.
- [ ] B. Expose per-service latency metrics for requests. Use Google Cloud Managed Service for Prometheus to scrape and analyze the metrics.
- [x] C. Capture distributed traces in Cloud Trace for requests sent by the load-test clients. Inspect the timing of spans across the microservices.
- [ ] D. Add log statements that record elapsed time at each service. Analyze the resulting logs and metrics in BigQuery.

### Explanation

**Correct Answer**

**C. Capture distributed traces in Cloud Trace for requests sent by the load-test clients. Inspect the timing of spans across the microservices.**

**Exam Reasoning Explanation**

You need to know where an individual slow request spent its time. A distributed trace links service calls and database operations to the original request, so you can see which operations delayed the response.

**Key Exam Clues**

  * **“passes through several microservices”** calls for following a request across service boundaries.

  * **“some services query databases”** points to measuring dependencies as well as service handlers.

  * **“which parts of the request path slow down”** requires timing individual operations within the same request.

**Why This Is Correct**

Instrument the services to propagate trace context and record spans for downstream calls and database operations. During the load test, inspect representative slow requests in Cloud Trace. The waterfall view shows which spans took time, how they relate to each other, and whether they delayed the overall response. (<https://docs.cloud.google.com/run/docs/trace>)

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** A chart of service timings can reveal trends. This approach couples diagnostic data to API responses and requires a separate path to log and correlate those timings.

  * **Option B — Different Use Case.** Prometheus latency metrics show service-level trends and distributions. Scraped metrics alone do not reconstruct the sequence of calls for a particular slow request.

  * **Option D — Technically Possible but Not Best.** BigQuery can analyze timing records, but reconstructing a request from logs requires consistent correlation IDs and custom queries. Cloud Trace provides that request structure directly.

**Exam Trap**

Cloud Run automatically produces traces for sampled incoming requests. To see an end-to-end request across your custom services and database calls, propagate the trace context and instrument the operations you need to measure.

**Foundation Concept**

A trace represents one request. Spans represent timed operations within it, and their parent-child relationships show how those operations fit together.

**Real-World Connection**

A slow page-load trace might show that the discussion service spends most of its elapsed time waiting for a database query. That directs the investigation to the query or its connection pool instead of the service that merely forwarded the request.

**Memory Hook**

Follow one slow request. Find the span that held it up.

**30-Second Exam Takeaway**

Use distributed tracing when a request crosses multiple services and you need to explain its latency. Propagate trace context, capture dependency spans, and inspect slow requests in Cloud Trace during the load test.

**Official References**

  * [**Google Cloud — Using distributed tracing in Cloud Run**](https://docs.cloud.google.com/run/docs/trace) — Explains request sampling, cross-service propagation, and custom database spans.

  * [Google Cloud — Find and explore traces ](https://docs.cloud.google.com/trace/docs/finding-traces)— Shows how to identify slow spans and view them in the context of a request. 

  * [**Google Cloud — Analyze logs using Logs Explorer and Observability Analytics**](https://docs.cloud.google.com/logging/docs/log-analytics) — Describes SQL-based log analysis and linked BigQuery datasets.

---

## Question 40

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your team runs a public streaming API on Google Kubernetes Engine (GKE). You want to offer **basic** and **premium** subscriptions, each with a different daily request allowance for each registered client application. Which design follows Google Cloud best practices?

- [ ] **A.** Put the GKE service behind an Apigee proxy and issue an API key to each client app. Use a SpikeArrest policy to apply the request limit for each subscription tier.
- [x] **B.** Put the GKE service behind an Apigee proxy and issue an API key to each client app. Use a Quota policy to enforce the app’s daily request allowance based on its subscription tier.
- [ ] **C.** Deploy each tier to a separate GKE cluster with its own Ingress. Put each cluster behind an Apigee proxy, issue API keys, and configure tier-specific rate limits.
- [ ] **D.** Use the GKE service as the backend for separate Application Load Balancers in two projects. Configure a regional queries-per-second limit for each project and give clients the endpoint for their tier.

### Explanation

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

---

## Question 41

*Domain 4: Integrating Applications with Google Cloud Services*

You are building an application that resizes, crops, and watermarks images. It must coordinate those processing steps, handle large volumes of images efficiently, and let your team inspect workflow runs and diagnose failures. Which solution automates the processing and monitoring with the least operational effort?

- [ ] **A.** Coordinate the image-processing steps with Managed Service for Apache Airflow. Use Managed Service for Apache Spark to monitor and analyze workflow runs.
- [ ] **B.** Deploy the image-processing operations on Cloud Run and expose them through Apigee. Use Cloud Logging to review the processing activity.
- [ ] **C.** Configure Cloud Build to invoke Cloud Run functions for the image-processing operations. Use Cloud Monitoring to track the workflow.
- [x] **D.** Coordinate the image-processing operations with Workflows. Use Cloud Logging to monitor workflow executions.

### Explanation

**Correct Answer**

**D. Coordinate the image-processing operations with Workflows. Use Cloud Logging to monitor workflow executions.**

**Exam Reasoning Explanation**

The application needs to control when each image-processing step runs and show what happened across the full sequence. Workflows provides managed orchestration, while its built-in Cloud Logging integration gives the team execution visibility without a separate monitoring pipeline.

**Key Exam Clues**

  * **“coordinate those processing steps”** calls for an orchestrator that can sequence service calls.

  * **“handle large volumes of images efficiently”** favors processing independent images in parallel.

  * **“inspect workflow runs and diagnose failures”** points to execution logs and call-level detail.

**Why This Is Correct**

Define the order of dependent operations in Workflows and use bounded parallel steps to process independent images concurrently. Workflows sends execution logs to Cloud Logging automatically. You can also enable call logging to see which processing call failed. (`https://docs.cloud.google.com/workflows/docs/log-workflow`)

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Managed Airflow can coordinate tasks, but introducing a separate Spark service adds work. Spark runs data-processing workloads and does not serve as the workflow’s execution log.

  * **Option B — Technically Possible but Not Best.** Cloud Run can process images, and Apigee can expose the API. The team would still need to implement the logic that sequences dependent calls and tracks each image through the process.

  * **Option C — Different Use Case.** Cloud Build triggers automate build and delivery tasks. Using build jobs to coordinate runtime image processing adds operational work, even if Cloud Monitoring tracks service metrics.

**Exam Trap**

Workflows coordinates processing services. The image-processing code still runs in those services. Logs from individual services can help diagnose errors, while workflow execution logs show which step failed in the sequence.

**Foundation Concept**

Run steps in sequence when one needs another’s output. Use parallel execution for independent work, with a concurrency limit that the downstream processing services can handle.

**Real-World Connection**

A workflow can resize an image, pass the result to a cropping service, and apply a watermark last. It can run that sequence for several images concurrently and use call logs to identify the step that failed for a specific image.

**Memory Hook**

Workers transform images. Workflows coordinates them. Cloud Logging shows what happened.

**30-Second Exam Takeaway**

Use Workflows when several services must cooperate in a defined sequence. Parallelize independent work and use Cloud Logging to inspect executions and troubleshoot failures.

**Official References**

  * [**Google Cloud — Send execution logs to Cloud Logging**](https://docs.cloud.google.com/workflows/docs/log-workflow) — Documents automatic execution logs and optional call logging.

  * [Google Cloud — Execute workflow steps in parallel ](https://docs.cloud.google.com/workflows/docs/execute-parallel-steps)— Explains concurrent branches, loops, and concurrency limits. 

  * [Google Cloud — Choose Workflows or Managed Airflow for service orchestration ](https://docs.cloud.google.com/workflows/docs/choose-orchestration)— Compares serverless service orchestration with Airflow’s data pipeline use cases.

---

## Question 42

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your organization manages employee accounts and groups in an external identity provider (IdP). Employees need to sign in to the Google Cloud console using their existing IdP credentials. After sign-in, the console should display each employee’s name and profile photo. How should you configure access?

- [ ] **A.** Create a service account for each employee using their name and photo. Grant each employee permission to impersonate their assigned account.
- [x] **B.** Configure Workforce Identity Federation with the external IdP. Map the IdP’s user attributes to the corresponding Google Cloud identity and profile attributes.
- [ ] **C.** Configure Workload Identity Federation with the external IdP. Have employees exchange their IdP tokens and use the resulting credentials to sign in to the console.
- [ ] **D.** Create a Google group for employee email addresses. Have employees register separate Google accounts with the same name, work email address, and password they use at the IdP.

### Explanation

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

---

## Question 43

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

An ecommerce company is moving several applications to Google Cloud. The application you are migrating currently runs on a VM and has no dependencies on the VM’s operating system. You have built a container image from a Dockerfile and pushed it to Artifact Registry. Which deployment option minimizes infrastructure management and operational complexity?

- [ ] A. Run the container image on a Compute Engine VM.
- [x] B. Deploy the container image to Cloud Run.
- [ ] C. Deploy the container image to a GKE Autopilot cluster.
- [ ] D. Deploy the container image to a GKE Standard cluster.

### Explanation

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

---

## Question 44

*Domain 2: Building and Testing Applications*

Your financial services company takes a container-first approach to developing microservices. Your Cloud Build pipeline builds container images, runs regression tests, and publishes the images to Artifact Registry. Only images that pass the regression tests may be deployed to your Google Kubernetes Engine (GKE) clusters. Binary Authorization is already enabled on those clusters. What should you do next?

- [ ] A. Deploy Voucher Server and Voucher Client. Add a Cloud Build step that runs Voucher Client after an image passes the regression tests.
- [ ] B. Apply the Restricted Pod Security Standard to the relevant namespaces. Add a Cloud Build step that digitally signs images after they pass the regression tests.
- [ ] C. Create an attestor and a Binary Authorization policy that requires its attestation. Add a Cloud Build step that creates the image attestation based on a vulnerability scan.
- [x] D. Create an attestor and a Binary Authorization policy that requires its attestation. Add a Cloud Build step that creates the image attestation only after the regression tests pass.

### Explanation

**Correct Answer**

**D. Create an attestor and a Binary Authorization policy that requires its attestation. Add a Cloud Build step that creates the image attestation only after the regression tests pass.**

**Exam Reasoning Explanation**

The pipeline knows whether an image passed testing. Binary Authorization controls whether that image can be deployed. The attestation connects those two decisions by giving Binary Authorization verifiable evidence tied to the tested image.

**Key Exam Clues**

  * **“Only images that pass the regression tests”** identifies the exact condition the deployment policy must enforce.

  * **“Binary Authorization is already enabled”** means the next step is to configure what it must verify.

  * **“Cloud Build pipeline”** identifies where to issue the attestation after the tests pass.

**Why This Is Correct**

After the tests pass, Cloud Build creates a signed attestation for the image digest. At deployment time, Binary Authorization uses the configured attestor to verify that attestation and blocks the image if the required evidence is missing or invalid. (<https://docs.cloud.google.com/binary-authorization/docs/attestations>)

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** Voucher can sign images, but adding its client to the pipeline leaves out the Binary Authorization policy rule that requires the signature at deployment.

  * **Option B — Different Use Case.** The Restricted Pod Security Standard enforces controls on the Pod configuration, such as running as a non-root user. It does not verify image signatures or test results.

  * **Option C — Different Use Case.** A vulnerability scan checks for known security issues. An attestation based on that scan does not establish that the image passed the regression suite.

**Exam Trap**

An attestation is only as meaningful as the check that controls when it is issued. Scanning, building, and regression testing establish different facts about an image.

**Foundation Concept**

An attestation is tied to an immutable image digest. Moving a tag to a different image leaves the existing attestation tied to the original digest.

**Real-World Connection**

If someone manually pushes an image to Artifact Registry, GKE can reject it at deployment even though the image is available in the registry. The image still needs the attestation issued by the test pipeline.

**Memory Hook**

Tests pass. Attest the digest. Require the attestation.

**30-Second Exam Takeaway**

When deployment depends on a CI check, issue an attestation only after that check succeeds and configure Binary Authorization to require it at deployment.

**Official References**

  * [**Google Cloud — Attestations overview**](https://docs.cloud.google.com/binary-authorization/docs/attestations) — Explains how Binary Authorization verifies digest-bound attestations for checks such as regression tests and vulnerability scans.

  * [Shopify Engineering — Vouching for Docker Images ](https://shopify.engineering/voucher-docker-images)— Describes Voucher’s signing role and the separate cluster policy that enforces signatures. 

  * [Kubernetes — Pod Security Standards ](https://kubernetes.io/docs/concepts/security/pod-security-standards/)— Lists the Pod configuration controls enforced by the Restricted standard.

---

## Question 45

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are deploying an application on a Windows Compute Engine VM. The application will connect to Cloud SQL through the Cloud SQL Auth Proxy. You have already created a dedicated service account for the VM and want to grant it only the permissions required for proxy connectivity. What should you do next?

- [ ] **A.** Grant the service account the Cloud SQL Editor role (`roles/cloudsql.editor`).
- [ ] **B.** Grant the service account the Cloud SQL Client role (`roles/cloudsql.client`) and start the proxy with `--unix-socket`.
- [ ] **C.** Grant the service account the Cloud SQL Viewer role (`roles/cloudsql.viewer`) and pass the instance connection name when starting the proxy.
- [x] **D.** Grant the service account a custom role with `cloudsql.instances.connect` and `cloudsql.instances.get`. Start the proxy with the instance connection name and use a local TCP connection.

### Explanation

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

---

## Question 46

*Domain 4: Integrating Applications with Google Cloud Services*

Your team is preparing to use AlloyDB for PostgreSQL as the database backend for an upcoming application release. The application currently runs in a different Google Cloud project and Virtual Private Cloud (VPC) network from the AlloyDB instances. You need secure connectivity while keeping the application and database in separate projects. You want to follow Google-recommended practices and minimize ongoing operational effort. How should you configure the network?

- [ ] A. Run the AlloyDB Auth Proxy and configure the application project’s firewall to allow outbound connections to port `5433`.
- [ ] B. Create a service account in the AlloyDB project. Pass its JSON key to the AlloyDB Auth Proxy by using `--credentials-file`.
- [ ] C. Ask the database team to provision AlloyDB in the same project and VPC network as the application.
- [x] D. Set up a Shared VPC host project. Attach the application project and the AlloyDB project as service projects.

### Explanation

**Correct Answer**

**D. Set up a Shared VPC host project. Attach the application project and the AlloyDB project as service projects.**

**Exam Reasoning Explanation**

The requirement is to establish a private network path while preserving separate project boundaries. Shared VPC lets both teams use centrally managed networking while keeping the application and database resources in their respective projects.

**Key Exam Clues**

  * **“a different Google Cloud project and Virtual Private Cloud (VPC) network”** signals that network reachability must be established.

  * **“keeping the application and database in separate projects”** rules out placing both workloads in one project.

  * **“minimize ongoing operational effort”** favors managing the shared network centrally.

**Why This Is Correct**

Configure private services access for AlloyDB on the host VPC and connect the application through an authorized shared subnet. This gives the application a private path to AlloyDB while preserving separate projects for managing each workload. (<https://docs.cloud.google.com/alloydb/docs/about-private-services-access>)

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** The AlloyDB Auth Proxy can authorize and encrypt connections, but it requires a network path to the instance. Allowing traffic on port `5433` alone does not create that path.

  * **Option B — Incorrect.** The JSON key supplies credentials to the proxy. The application still needs a network path, and the key adds a credential to manage.

  * **Option C — Violates Requirement.** Placing AlloyDB in the application project removes the required project boundary.

**Exam Trap**

A firewall rule permits traffic along an available path. A proxy or service account controls how a connection is secured. Neither step establishes private reachability between the networks on its own.

**Foundation Concept**

Shared VPC centralizes network and subnet administration in a host project. Attached service projects retain ownership of their resources, and administrators can control which shared subnets each team uses.

**Real-World Connection**

A central networking team can manage the shared subnets and private services access. The application team manages its deployment, and the database team manages AlloyDB in its own project.

**Memory Hook**

Separate projects can share a private network.

**30-Second Exam Takeaway**

When workloads must stay in separate projects and can use a common VPC, attach both projects to a Shared VPC host. Configure private services access for AlloyDB on that network.

**Official References**

  * [Google Cloud — Private services access overview ](https://docs.cloud.google.com/alloydb/docs/about-private-services-access)— Documents how to configure AlloyDB private connectivity with a Shared VPC host and service project. 

  * [**Google Cloud — Shared VPC overview**](https://docs.cloud.google.com/vpc/docs/shared-vpc) — Describes how service projects use shared subnets while keeping resources in separate projects. 

  * [Google Cloud — Connect using the AlloyDB Auth Proxy ](https://docs.cloud.google.com/alloydb/docs/auth-proxy/connect)— Documents the network path requirement, outbound port `5433`, and the `--credentials-file` option.

**⚠️ Note:** Shared VPC is the best of the listed options. AlloyDB also supports Private Service Connect, which gives a cross-project private endpoint without sharing a whole VPC network, so expect it as an answer on newer questions.

---

## Question 47

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are building a document-sharing platform that stores files in Cloud Storage. Users can share individual documents with recipients outside their organization. Each share must expire automatically after a configurable period. How should you grant access?

- [ ] **A.** Grant the Storage Object Viewer role on the bucket to `allAuthenticatedUsers`.
- [x] **B.** Generate a signed download URL for each document being shared and set the URL’s expiration to the selected sharing period.
- [ ] **C.** Add the recipients to the Cloud Storage bucket’s access control list (ACL).
- [ ] **D.** Create signed policy documents for the bucket and set an expiration for each policy.

### Explanation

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

---

## Question 48

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

A city environmental agency collects air-quality readings from thousands of devices. Each device uses `curl` once a minute to send readings to a REST API and receive a response. The API backends run in one Google Cloud region and use Premium Tier networking. Which design is best suited to reducing the devices’ daily average time to first byte (TTFB)?

- [ ] **A.** Run the API on Compute Engine VMs. Use a weighted round-robin Cloud DNS policy to distribute lookups among the VMs, and point devices to that DNS name.
- [x] **B.** Run the API in a managed instance group. Attach the group to a Premium Tier global external Application Load Balancer, and point devices to the load balancer’s endpoint.
- [ ] **C.** Run the API in a managed instance group. Attach the group to an external passthrough Network Load Balancer, and point devices to the load balancer’s endpoint.
- [ ] **D.** Run the API on Compute Engine VMs. Publish the VM addresses in Cloud DNS for equal-weight round-robin distribution, and point devices to that DNS name.

### Explanation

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

---

## Question 49

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are building an API that accepts requests over gRPC and publishes them as messages for downstream services to process asynchronously. You want to expose the API while keeping infrastructure management to a minimum. Which deployment should you choose?

- [x] **A.** Run the API as a Cloud Run service. Create a Pub/Sub topic and have the API publish request messages to it.
- [ ] **B.** Run the API on App Engine. Create a Pub/Sub topic and have the API publish request messages to it.
- [ ] **C.** Run the API on a Compute Engine VM. Provision a Kafka cluster and have the API produce request messages to Kafka.
- [ ] **D.** Run the API on a Google Kubernetes Engine (GKE) cluster. Provision a Kafka cluster and have the API produce request messages to Kafka.

### Explanation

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

---

## Question 50

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your infrastructure team creates and manages development VMs in Compute Engine using the Google Cloud console and the `gcloud` CLI. Every VM must have the required compliance labels. Missing labels need to be added automatically without changing how the team provisions VMs. Which approach scales best?

- [ ] A. Regularly review the Compute Engine VM inventory for missing labels and add them through the Google Cloud console.
- [ ] B. Use Cloud Scheduler to run a script that periodically scans all Compute Engine VMs and adds any missing labels.
- [x] C. Configure an Eventarc trigger to invoke a Cloud Run function when Cloud Audit Logs records a VM creation. Have the function check the new VM and add any missing required labels.
- [ ] D. Provision VMs with Terraform and use `gcloud beta terraform vet` with a policy that requires labels on each VM in the plan.

### Explanation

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

---

## Question 51

*Domain 3: Configuring Cloud-Native Applications for Deployment*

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

- [ ] A. The unit tests are failing. Fix the application code so the tests pass, then rerun the pipeline.
- [ ] B. The Cloud Run service name differs from the container image name. Change the service name to match the image name, then rerun the pipeline.
- [x] C. The image was built but never pushed to Artifact Registry. Add a step that pushes the tagged image before deployment, then rerun the pipeline.
- [ ] D. Cloud Run requires authenticated invocations. Remove `--allow-unauthenticated` from the deployment step, then rerun the pipeline.

### Explanation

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

---

## Question 52

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your application uses Bigtable. Its app profile directs all requests to one cluster, and the application relies on manual failover to another cluster when the primary becomes unavailable. You want Bigtable access to remain available during a cluster outage without relying on that manual switch. What should you do?

- [ ] A. Run a Dataflow template that uses the Bigtable connector for Apache Beam to stream data changes.
- [ ] B. Add a Memcached layer so the application checks the cache first and queries Bigtable on a cache miss.
- [x] C. Change the application’s Bigtable app profile to use multi-cluster routing.
- [ ] D. Increase the number of connections in the Bigtable client’s connection pool.

### Explanation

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

---

## Question 53

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your application shares PDFs containing time-sensitive information. The files are stored in Cloud Storage. Users may access only the PDFs they are authorized to view, and they must be able to request permission to read, write, or delete those files for 24 hours. Some application users do not have a Google account. How should you provide access to the objects?

- [ ] A. Grant users the Service Account Token Creator IAM role so they can impersonate the application’s service account. Grant that service account the Cloud Storage User IAM role on the bucket and rotate its key every 24 hours.
- [x] B. Have the application generate signed URLs that expire after 24 hours. Share each URL with the authorized user for the specific PDF and requested operation.
- [ ] C. Create a service account with access to the PDFs and set its keys to expire after 24 hours. Give users a download link to the key file and have them authenticate with it.
- [ ] D. Grant the Storage Object User IAM role to users who request access to the PDFs. Use an IAM condition to end their access after 24 hours.

### Explanation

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

---

## Question 54

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your infrastructure team uses HCP Terraform and Terraform configuration files to manage Google Cloud resources. You need to configure authentication to Google Cloud APIs for the infrastructure-as-code pipeline. You want a secure approach that requires as few configuration changes as possible. What should you do?

- [ ] A. Create a Google Cloud service account with the permissions needed to manage the resources. Import its key into HCP Terraform and use it to authenticate to Google Cloud APIs.
- [x] B. Configure HCP Terraform to use Workload Identity Federation to authenticate to Google Cloud APIs.
- [ ] C. Install Terraform on a Compute Engine VM. Attach a service account with the permissions needed to manage the Google Cloud resources.
- [ ] D. Run Terraform on Google Kubernetes Engine (GKE) using a Kubernetes service account. Configure Workload Identity Federation for GKE so the workload can impersonate a Google Cloud service account.

### Explanation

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

---

## Question 55

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

A concert venue sells event tickets through its website. When a customer submits a request for a selected seat, the website must immediately confirm whether the seat was successfully reserved. How should you design the ticket ordering process?

- [ ] A. Publish the reservation request to a Pub/Sub topic. Use Eventarc to deliver the message to the reservation service on Google Kubernetes Engine (GKE).
- [ ] B. Add the reservation request to a Cloud Tasks queue. Have the queued task start a Workflows execution that processes the reservation.
- [x] C. Send the reservation request as an HTTP `POST` to an Application Load Balancer. Configure the load balancer to forward the request to a reservation service running in a Compute Engine managed instance group.
- [ ] D. Write the reservation request to a Cloud Storage bucket. Use an object creation event to invoke the Cloud Run service that processes the order.

### Explanation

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

---

## Question 56

*Domain 3: Configuring Cloud-Native Applications for Deployment*

Your application runs on Google Kubernetes Engine (GKE) and has a stateless web frontend that must remain highly available. Automatic upgrades are enabled, and GKE needs to drain several nodes. During the drain, at least 10% of the frontend’s pre-drain replica count must remain available to serve traffic. What should you do?

- [ ] A. Increase the frontend’s Pod replica count by 10%.
- [ ] B. Configure a Vertical Pod Autoscaler (VPA) to increase CPU and memory by 10%, and set `updateMode` to `Auto`.
- [ ] C. Set the Horizontal Pod Autoscaler (HPA) `maxReplicas` value to 10% above the current replica count.
- [x] D. Configure a PodDisruptionBudget (PDB) for the frontend and set `minAvailable` to `"10%"`.

### Explanation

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

---

## Question 57

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your application runs on Google Kubernetes Engine (GKE) and needs to call a REST service deployed to two GKE clusters in different regions. You need to configure both the connection to the service and its backend health checks. What should you do? (Choose two.)

- [ ] A. Allow inbound health check traffic to the REST backends from the GKE control plane’s IP ranges.
- [ ] B. Connect the application to the REST service by using Cloud Service Mesh with proxyless gRPC.
- [x] C. Allow inbound health check traffic to the REST backends from the Google Cloud health check probe IP ranges.
- [ ] D. Allow inbound health check traffic to the REST backends from the GKE Service IP ranges.
- [x] E. Connect the application to the REST service by using Cloud Service Mesh with sidecar proxies.

### Explanation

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

---

## Question 58

*Domain 4: Integrating Applications with Google Cloud Services*

You are building an API on the current stable release of Python 3. The API must securely and reliably create, read, update, and delete records in a production Cloud SQL database. You want to minimize implementation and maintenance effort. What should you do?

- [x] A. Connect the API to Cloud SQL by using the Cloud SQL Python Connector with a compatible database driver.
    Grant the application’s service account an IAM role that includes `cloudsql.instances.connect`.
- [ ] B. Use Managed Service for Apache Airflow to manage the Python application’s connection to Cloud SQL.
    Grant the application’s service account the Composer Worker role (`roles/composer.worker`).
- [ ] C.Use the Cloud SQL Admin API to connect the Python application to the database.
    Grant the application’s service account an IAM role that includes `cloudsql.instances.login`.
- [ ] D. Use a Cloud SQL emulator from Cloud Shell to connect to the production database.
    Grant the user an IAM role that includes `cloudsql.instances.login`.

### Explanation

**Correct Answer**

**A.1. Connect the API to Cloud SQL by using the Cloud SQL Python Connector with a compatible database driver.**  
**2\. Grant the application’s service account an IAM role that includes**`**cloudsql.instances.connect**`**.**

**Exam Reasoning Explanation**

CRUD operations require a database connection that the Python API can use to issue SQL statements. The Python Connector establishes the secure connection, and the database driver executes the statements.

**Key Exam Clues**

  * **“current stable release of Python 3”** points to the connector designed for Python applications.

  * **“create, read, update, and delete records”** calls for SQL access to table data.

  * **“minimize implementation and maintenance effort”** favors a connector that manages connection security in the application.

**Why This Is Correct**

The Cloud SQL Python Connector uses IAM to authorize the connection and handles encryption without requiring the application team to manage TLS certificates. Grant the application’s service account the Cloud SQL Client role (`roles/cloudsql.client`), which includes `cloudsql.instances.connect`. The application also needs a database identity with the privileges required for its CRUD operations. (<https://docs.cloud.google.com/sql/docs/postgres/connect-connectors>)

**Why the Other Options Are Not the Best Fit**

  * **Option B — Different Use Case.** Managed Service for Apache Airflow orchestrates workflows. The Composer Worker role supports Airflow environment operations and does not give the Python API its own authorized database connection.

  * **Option C — Incorrect.** The Cloud SQL Admin API manages instances and related resources. The `cloudsql.instances.login` permission supports IAM database authentication, but the application still needs a database connection and driver to execute SQL.

  * **Option D — Incorrect.** Cloud Shell can be used to connect interactively to a real Cloud SQL instance. The proposed emulator does not provide a connection from the production Python API.

**Exam Trap**

Cloud SQL connection authorization and database login are separate checks. The ability to connect to an instance does not grant permission to modify its tables.

**Foundation Concept**

The Cloud SQL Python Connector and Cloud SQL Auth Proxy are separate connection methods. The Python Connector runs inside the application and works alongside a database driver.

**Real-World Connection**

A Python API can use a pool of connector-backed connections and restrict its database user to the tables it serves. This lets the API reuse connections while limiting the data it can access.

**Memory Hook**

The connector opens the connection. The driver runs SQL.

**30-Second Exam Takeaway**

Use the Cloud SQL Python Connector and a compatible driver for secure SQL access from a Python API. Grant the service account permission to connect and the database identity permission to perform the required operations.

**Official References**

  * [Google Cloud — Connect using Cloud SQL Language Connectors ](https://docs.cloud.google.com/sql/docs/postgres/connect-connectors)— Explains how the Python Connector works with database drivers and manages connection security. 

  * [Google Cloud — Cloud SQL IAM roles and permissions ](https://docs.cloud.google.com/sql/docs/postgres/iam-roles)— Distinguishes `cloudsql.instances.connect` from `cloudsql.instances.login` and lists the roles that contain them. 

  * [**Google Cloud — Managed Service for Apache Airflow roles and permissions**](https://docs.cloud.google.com/iam/docs/roles-permissions/composer) — Describes the scope of the Composer Worker role.

---

## Question 59

*Domain 4: Integrating Applications with Google Cloud Services*

An on-premises containerized service runs on the current stable release of Python 3 and is available only to users in the United States. It receives heavy traffic during the day and no traffic overnight. You need to migrate the service to Google Cloud and track application errors in Error Reporting. Which approach minimizes cost and effort?

- [ ] A. Deploy the container to a GKE Autopilot cluster. Configure the application to write errors to standard error.
- [ ] B. Deploy the container to Cloud Run. Configure the application to stream errors to a Cloud Storage bucket.
- [ ] C. Deploy the container to a GKE Autopilot cluster. Configure the application to write errors to a Cloud Storage bucket.
- [x] D. Deploy the container to Cloud Run. Configure the application to write errors to standard error.

### Explanation

**Correct Answer**

**D. Deploy the container to Cloud Run. Configure the application to write errors to standard error.**

**Exam Reasoning Explanation**

Cloud Run can reuse the existing container and scale to zero during the overnight traffic gap. Writing exception stack traces to standard error uses the built-in logging integration to surface errors without a separate ingestion pipeline.

**Key Exam Clues**

  * **“containerized service”** indicates that the application is already packaged for a container platform.

  * **“heavy traffic during the day and no traffic overnight”** favors automatic scaling that can reach zero instances.

  * **“track application errors in Error Reporting”** calls for sending errors through a supported logging path.

**Why This Is Correct**

With a minimum of zero instances, Cloud Run can scale down when requests stop. Cloud Run automatically sends standard error (`stderr`) output to Cloud Logging, where Error Reporting can detect and group supported Python stack traces. (<https://docs.cloud.google.com/error-reporting/docs/setup/cloud-run>)

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** GKE collects container `stderr` logs, but deploying to Autopilot adds a Kubernetes cluster and workload configuration. Cloud Run provides request-driven scaling directly.

  * **Option B — Incorrect.** Cloud Run fits the traffic pattern, but writing errors to Cloud Storage requires a separate ingestion path before Error Reporting can analyze them.

  * **Option C — Incorrect.** This adds Kubernetes deployment work and leaves the error logs in Cloud Storage, where they still need a separate ingestion path.

**Exam Trap**

Writing to `stderr` makes the log available to Cloud Logging. For automatic error grouping, include the exception stack trace or use a supported error event format.

**Foundation Concept**

Standard streams provide a simple interface between a container and the hosting platform. Cloud Logging collects the output, and Error Reporting groups eligible entries into recurring application errors.

**Real-World Connection**

When a Python request handler catches an unexpected exception, it can write the full traceback to `stderr`. After the migration, the team can use the error group to see whether the failure is recurring.

**Memory Hook**

Idle service, zero instances. Python traceback, `stderr`.

**30-Second Exam Takeaway**

For a containerized service with long idle periods, choose Cloud Run for request-driven scaling. Send exception stack traces to `stderr` to use its built-in Error Reporting integration.

**Official References**

  * [**Google Cloud — Setting up Error Reporting on Cloud Run**](https://docs.cloud.google.com/error-reporting/docs/setup/cloud-run) — Explains automatic detection of stack traces written to `stderr` or `stdout`. 

  * [**Google Cloud — Set minimum instances for services**](https://docs.cloud.google.com/run/docs/configuring/min-instances) — Explains scaling to zero and idle billing with zero minimum instances. 

  * [**Google Cloud — About GKE logs**](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/about-logs) — Describes how GKE collects standard output and standard error from containers into Cloud Logging.

---

## Question 60

*Domain 2: Building and Testing Applications*

Your team packages a new application as a container image and stores it in Artifact Registry. You manage the Cloud Build CI/CD pipelines, but developers sometimes push images directly from their workstations for local development or during an emergency. Every new image push must start a separate Cloud Build pipeline that scans the image for vulnerabilities. Which approach requires the least effort?

- [ ] A. Add a step to the Cloud Build pipeline that publishes the image. Have that step send a Pub/Sub message that starts the vulnerability scan pipeline.
- [ ] B. Schedule a Cloud Scheduler job to check Artifact Registry for new image versions. Start the vulnerability scan pipeline when the job finds a new version.
- [ ] C. Configure Artifact Registry to publish image push notifications to Pub/Sub. Have Pub/Sub invoke a Cloud Run function that starts the vulnerability scan pipeline.
- [x] D. Configure Artifact Registry to publish image push notifications to Pub/Sub. Use a Cloud Build Pub/Sub trigger to start the vulnerability scan pipeline.

### Explanation

**Correct Answer**

**D. Configure Artifact Registry to publish image push notifications to Pub/Sub. Use a Cloud Build Pub/Sub trigger to start the vulnerability scan pipeline.**

**Exam Reasoning Explanation**

Both automated and manual pushes reach Artifact Registry. Using the registry as the event source covers both paths, and Cloud Build can consume the Pub/Sub notification directly.

**Key Exam Clues**

  * **“push images directly from their workstations”** means some images bypass the publishing pipeline.

  * **“Every new image push”** identifies the event that must start the scan.

  * **“least effort”** favors the built-in Cloud Build Pub/Sub trigger.

**Why This Is Correct**

Artifact Registry publishes push notifications to the `gcr` Pub/Sub topic. Configure the Cloud Build trigger to select image push events for the target repository, then pass the image digest from the notification to the scan so it checks the exact version that was uploaded. (<https://docs.cloud.google.com/build/docs/automate-builds-pubsub-events)>

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** The publishing pipeline sends notifications for its own pushes. Developers who push directly bypass that step.

  * **Option B — Technically Possible but Not Best.** Polling requires logic to track which versions have already been seen and delays scans until the next scheduled check.

  * **Option C — Technically Possible but Not Best.** A Cloud Run function can receive the event and start the build, but it adds code and a deployment where Cloud Build already supports a direct trigger.

**Exam Trap**

A build-completion event covers one publishing path. A registry push event covers any path that uploads an image to the repository.

**Foundation Concept**

Place the trigger at the point shared by all producers. Here, Artifact Registry observes the upload, Pub/Sub carries the event, and Cloud Build runs the scan.

**Real-World Connection**

If an engineer pushes an emergency hotfix from a workstation, the scan can use the digest in the registry notification even if someone later moves the image’s tag.

**Memory Hook**

Trigger at the registry. Scan by digest.

**30-Second Exam Takeaway**

When an action can originate from several tools, trigger downstream work from the service that receives it. For Artifact Registry pushes, connect the registry’s Pub/Sub notifications directly to Cloud Build.

**Official References**

  * [Google Cloud — Automate builds in response to Pub/Sub events —](https://docs.cloud.google.com/build/docs/automate-builds-pubsub-events) Shows how to configure Cloud Build triggers for Artifact Registry events and filter the notification payload. 

  * [Google Cloud — Configuring Pub/Sub notifications ](https://docs.cloud.google.com/artifact-registry/docs/configure-notifications)— Documents the notification payload for image pushes, including the action and image digest. 

  * [Google Cloud — Cloud Run function triggers ](https://docs.cloud.google.com/run/docs/function-triggers)— Confirms that Pub/Sub messages can invoke a Cloud Run function.

---
