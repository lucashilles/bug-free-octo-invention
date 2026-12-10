# Professional Cloud Developer — Practice Exam 2

60 questions.

## Question 1

*Domain 2: Building and Testing Applications*

Your Cloud Build pipeline promotes a Docker image through Development, Test, and Production. Every environment must deploy the exact image that the pipeline built, even if someone later reassigns an image tag.

Which image identifier should the pipeline use?

- [ ] A. A semantic version tag, such as `:v1.2.3`.
- [ ] B. A unique image name without a tag or digest.
- [ ] C. The `:latest` tag.
- [x] D. The image’s SHA-256 digest.

### Explanation

**Correct Answer**

**D. The image’s SHA-256 digest.**

**Exam Reasoning Explanation**

Capture the digest of the image produced by the build and use that digest in every deployment. This pins all three environments to the same image version.

**Key Exam Clues**

  * **Exact image that the pipeline built** calls for an identifier tied to the built artifact.

  * **Someone later reassigns an image tag** means the deployment reference must work independently of tag changes.

**Why This Is Correct**

An image digest is a SHA-256 hash of the image manifest or image index. A reference such as `IMAGE@sha256:DIGEST` selects that exact version, even after a tag moves to another version. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** A semantic version tag communicates release intent. It can be reassigned unless the repository enforces tag immutability. 

  * **Option B — Incorrect.** An image name identifies the image within a repository. It can have several versions, and Artifact Registry looks for `latest` when the reference omits both a tag and a digest. 

  * **Option C — Incorrect.** In a repository that allows mutable tags, `latest` can point to a different image by the time the next environment deploys. 

**Exam Trap**

A tag such as `v1.2.3` looks permanent because it names a release. Its stability comes from an enforced repository policy. The digest identifies the artifact directly.

**Foundation Concept**

A tag maps a readable label to an image version. A digest identifies that version by content, so multiple tags can refer to the same digest. 

**Real-World Connection**

List the image in the Cloud Build configuration’s `images` field so it appears in the build results. Capture its digest and carry the same digest-pinned reference from Development through Test to Production. 

**Memory Hook**

Tags label releases. Digests pin artifacts.

**30-Second Exam Takeaway**

Build the image once, capture its digest, and deploy the same `IMAGE@sha256:DIGEST` reference in every environment.

**Official References**

  * [Artifact Registry image names, tags, and digests](https://docs.cloud.google.com/artifact-registry/docs/docker/names)

  * [Retrieve a container image digest from Cloud Build](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/about-container-images)

  * [Build and publish container images with Cloud Build](https://docs.cloud.google.com/build/docs/building/build-containers)

---

## Question 2

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your application already uploads reports to a Cloud Storage bucket. You want each completed report upload to publish a message to a Pub/Sub topic with the least implementation effort.

What should you do?

- [ ] A. Deploy a Cloud Run function that responds to completed uploads and publishes a message to the Pub/Sub topic.
- [ ] B. Deploy a Google Kubernetes Engine application that receives each report and publishes a message to the Pub/Sub topic.
- [x] C. Configure the Cloud Storage bucket to publish `OBJECT_FINALIZE` notifications directly to the Pub/Sub topic.
- [ ] D. Deploy an App Engine application that receives each report and publishes a message to the Pub/Sub topic.

### Explanation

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

---

## Question 3

*Domain 4: Integrating Applications with Google Cloud Services*

A teammate wrote this Java method to credit an existing account in Firestore in Datastore mode. Two requests can credit the same account at the same time.
    
          1. public Entity creditAccount(long accountId, long creditAmount) {
      2.     Entity account = datastore.get(keyFactory.newKey(accountId));
      3.     Entity updatedAccount = Entity.newBuilder(account)
      4.         .set("balance", account.getLong("balance") + creditAmount)
      5.         .build();
      6.     datastore.put(updatedAccount);
      7.     return updatedAccount;
      8. }

Which change should you recommend to prevent concurrent requests from losing a credit?

- [x] A. Read the account, calculate the new balance, and write it back within one read-write transaction.
- [ ] B. Remove the account entity from the method’s return value.
- [ ] C. Replace the key lookup with an ancestor query.
- [ ] D. Move the account data to another strongly consistent database that supports transactions.

### Explanation

**Correct Answer**

**A. Read the account, calculate the new balance, and write it back within one read-write transaction.**

**Exam Reasoning Explanation**

The method reads and writes the entity in separate operations. If the balance is 100, two requests crediting 20 and 30 can both read 100 and calculate 120 and 130. The last write wins, so one credit is lost. A transaction protects the whole read-modify-write sequence. 

**Key Exam Clues**

  * **Same account at the same time** signals that requests can compete to update one entity.

  * `**get**`**followed by**`**put**` shows that the write depends on the value read earlier.

**Why This Is Correct**

Use the transaction for both the lookup and the write, then return the updated entity after the transaction commits. Datastore mode provides serializable isolation. Depending on the concurrency mode, competing transactions can wait or fail on conflict, which prevents both from committing updates based on the same original balance. 

**Why the Other Options Are Not the Best Fit**

  * **Option B — Different Use Case.** Changing the return value changes the method’s interface. The race occurs during the database operations, before the method returns.

  * **Option C — Different Use Case.** An ancestor query selects entities in a hierarchy. The account key already identifies the target entity, and changing the lookup leaves the read and write in separate operations. 

  * **Option D — Technically Possible but Not Best.** Datastore mode already supports read-write transactions with serializable isolation. A different database would add migration work, and the code would still need to use a transaction for the update. 

**Exam Trap**

A strongly consistent read can return the current balance at the moment of the lookup. Another request can update that balance before the first request writes its result. Transaction isolation protects the sequence across both operations. 

**Foundation Concept**

In a read-modify-write operation, the new value depends on the value read. Put the dependent operations in the same transaction so the database can enforce their isolation. 

**Real-World Connection**

If a transaction is confirmed aborted because of contention, retry the full transaction and read the balance again. For a credit request that can be replayed after an ambiguous commit result, record a stable request ID in the same transaction to prevent duplicate credits. 

**Memory Hook**

Read, calculate, and write in one transaction.

**30-Second Exam Takeaway**

When multiple requests can update a balance based on its current value, perform both the lookup and the write in one read-write transaction. Retry confirmed conflicts from a fresh read and make replayed credit requests idempotent. 

**Official References**

  * [Firestore in Datastore mode transactions and isolation](https://docs.cloud.google.com/datastore/docs/concepts/transactions)

  * [Datastore queries and ancestor filters](https://docs.cloud.google.com/datastore/docs/concepts/queries)

  * [Java Datastore ](https://docs.cloud.google.com/java/docs/reference/google-cloud-datastore/latest/com.google.cloud.datastore.Entity?utm_source=chatgpt.com)[Entity API reference](https://docs.cloud.google.com/java/docs/reference/google-cloud-datastore/latest/com.google.cloud.datastore.Entity)

---

## Question 4

*Domain 2: Building and Testing Applications*

Your company stores its source code in an existing Cloud Source Repositories repository. You need to build and test the code automatically when developers push commits. The team wants a managed solution with minimal operational overhead.

Which approach should you use?

- [ ] A. Install an open-source continuous integration tool on a Compute Engine VM and configure it to watch the repository for pushes.
- [x] B. Configure a Cloud Build trigger for pushes to the repository and define the build and test steps in `cloudbuild.yaml`.
- [ ] C. Deploy Jenkins through Google Cloud Marketplace and configure it to run the pipeline when developers push commits.
- [ ] D. Publish a Pub/Sub message when code is pushed and use an App Engine service to receive the message and build the code.

### Explanation

**Correct Answer**

**B. Configure a Cloud Build trigger for pushes to the repository and define the build and test steps in**`**cloudbuild.yaml**`**.**

**Exam Reasoning Explanation**

Cloud Build integrates directly with existing Cloud Source Repositories repositories. A matching branch push starts the build, and Google-hosted workers execute the configured steps. The team maintains the pipeline configuration while Google operates the build infrastructure. 

**Key Exam Clues**

  * **Existing Cloud Source Repositories repository** supports the direct Cloud Build integration.

  * **When developers push commits** identifies the event the trigger should watch.

  * **Minimal operational overhead** favors hosted build workers.

**Why This Is Correct**

Configure a **Push to a branch** trigger and set the branch pattern to match the branches you want to build. Use `.*` if all branches are in scope. The build configuration defines the commands to compile the code and run the tests.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** A CI tool on Compute Engine can watch the repository. The team would operate the VM and maintain the CI software. 

  * **Option C — Technically Possible but Not Best.** Marketplace simplifies the initial Jenkins deployment. The team still operates the deployed Jenkins environment and manages updates. 

  * **Option D — Technically Possible but Not Best.** Pub/Sub can deliver push messages to App Engine. This approach adds a subscription, a message handler, and custom build logic where Cloud Build already supports the repository event. 

**Exam Trap**

The trigger reacts to a push to the remote repository. A commit made locally becomes eligible when it is pushed to a branch that matches the trigger. Cloud Source Repositories closed to new customers in June 2024, and the documented integration still applies to organizations that previously used it. 

**Foundation Concept**

The trigger determines **when** Cloud Build runs. The build configuration determines **what** it runs, including dependency retrieval, compilation, and tests.

**Real-World Connection**

For a Java service, put the Maven test and package steps in `cloudbuild.yaml`. Developers can change the CI configuration in the same repository as the code that it builds and tests. 

**Memory Hook**

The push starts the build. `cloudbuild.yaml` defines the work.

**30-Second Exam Takeaway**

For managed build-and-test automation on an existing Cloud Source Repositories repository, use a Cloud Build branch-push trigger and put the build and test commands in the build configuration. 

**Official References**

  * [Automate Cloud Source Repositories builds with Cloud Build](https://docs.cloud.google.com/source-repositories/docs/integrating-with-cloud-build)

  * [Create and manage Cloud Build triggers](https://docs.cloud.google.com/build/docs/automating-builds/create-manage-triggers)

  * [Cloud Build overview and managed worker pools](https://docs.cloud.google.com/build/docs/overview)

  * [Build and test Java applications with Cloud Build](https://docs.cloud.google.com/build/docs/building/build-java)

---

## Question 5

*Domain 4: Integrating Applications with Google Cloud Services*

Developers report that downloading data from `gs://my-bucket` is slowing down your application’s API. You need to measure Cloud Storage transfer performance and save the results in a standalone JSON file for Google Cloud Customer Care.

Which command should you run?

- [ ] A. `gsutil test -o output.json gs://my-bucket`
- [ ] B. `gcloud services test -o output.json gs://my-bucket`
- [ ] C. `gcloud compute scp example-instance:~/test-data -o output.json gs://my-bucket`
- [x] D. `gsutil perfdiag -o output.json gs://my-bucket`

### Explanation

**Correct Answer**

**D.**`**gsutil perfdiag -o output.json gs://my-bucket**`

**Exam Reasoning Explanation**

Use `perfdiag` to benchmark transfers against the affected bucket. The `-o` flag writes the measurements and system information to `output.json` so Customer Care can review them. 

**Key Exam Clues**

  * **Downloading data is slowing down the API** calls for measuring Cloud Storage read latency and throughput.

  * **Standalone JSON file** points to the `-o` flag of `gsutil perfdiag`.

**Why This Is Correct**

`perfdiag` runs bucket-level tests using temporary objects. Its default tests measure download throughput, upload throughput, and operation latency. The command requires write access to the target bucket because it creates test objects.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** `gsutil test` runs tests of the `gsutil` tool itself. The bucket performance suite and JSON export flag belong to `perfdiag`.

  * **Option B — Incorrect.** `gcloud services` manages API availability for a project. Its command group has no `test` subcommand for this purpose. 

  * **Option C — Different Use Case.** `gcloud compute scp` copies files between a Compute Engine VM and a local machine over SSH. Its destination syntax is for filesystem paths, and it provides no Cloud Storage performance report. 

**Exam Trap**

`gcloud storage diagnose` is the current Google Cloud CLI tool for similar diagnostics. Its `--export` flag packages the results and logs in a `.tar.gz` bundle. The standalone JSON requirement in this question is why `gsutil perfdiag -o` remains the correct choice. 

**Foundation Concept**

Latency measures how long an operation takes. Throughput measures how much data transfers per unit of time. Measuring both helps distinguish slow individual requests from slow bulk transfers. 

**Real-World Connection**

Run the diagnostic from a host that uses the same network path as the affected application. Include the test timestamp and execution environment with the report so support can correlate the measurements with the incident.

**Memory Hook**

`perfdiag` measures bucket performance. `-o` saves the JSON report.

**30-Second Exam Takeaway**

For a standalone Cloud Storage performance report, run `gsutil perfdiag -o output.json gs://my-bucket`. If the support workflow calls for a diagnostic bundle, `gcloud storage diagnose --export` produces that format.

**Official References**

  * [Google-maintained `gsutil perfdiag`](https://github.com/GoogleCloudPlatform/gsutil/blob/master/gslib/commands/perfdiag.py?utm_source=chatgpt.com)[ command help](https://github.com/GoogleCloudPlatform/gsutil/blob/master/gslib/commands/perfdiag.py)

  * [Google’s gsutil migration guide](https://github.com/GoogleCloudPlatform/gsutil/blob/master/GCLOUD-MIGRATION.md)

  * [Google Cloud CLI `gcloud storage diagnose`](https://docs.cloud.google.com/sdk/gcloud/reference/storage/diagnose?utm_source=chatgpt.com)[ reference](https://docs.cloud.google.com/sdk/gcloud/reference/storage/diagnose)

  * [Best practices for working with Google Cloud Customer Care](https://docs.cloud.google.com/support/docs/best-practices)

---

## Question 6

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your application runs on Compute Engine VMs in project A and needs to publish messages to a Pub/Sub topic in project B. You want to authenticate the workload securely and grant it access only to the required topic.

What should you do?

- [x] A. Attach a service account from project A to the VMs and grant it Pub/Sub Publisher on the topic in project B.
- [ ] B. Configure Application Default Credentials to use a private key for a service account from project B and grant it Pub/Sub Publisher on project A.
- [ ] C. Attach a service account from project B to the VMs and grant it Pub/Sub Publisher on project A.
- [ ] D. Configure Application Default Credentials to use a private key for a service account from project A and grant it Pub/Sub Publisher on the topic in project B.

### Explanation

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

---

## Question 7

*Domain 4: Integrating Applications with Google Cloud Services*

Your API backend runs across multiple cloud providers. You need to collect timing data for requests that cross provider boundaries and report how long those calls take.

Which two steps should you take? **Choose two.**

- [ ] A. Use Cloud Profiler to report cross-cloud API latency from application profiles.
- [ ] B. Use Cloud Debugger to generate a latency report from application snapshots.
- [x] C. Use Cloud Trace to analyze the collected spans and report API latency.
- [x] D. Use a Zipkin collector with a Cloud Trace integration to collect and forward request spans.
- [ ] E. Use a Fluentd agent to collect the request data for distributed tracing.

### Explanation

**Correct Answer**

**C. Use Cloud Trace to analyze the collected spans and report API latency.**

**D. Use a Zipkin collector with a Cloud Trace integration to collect and forward request spans.**

**Exam Reasoning Explanation**

The solution needs both collection and analysis. Instrumented services emit spans to the Zipkin collector. Its Cloud Trace integration sends those spans to Google Cloud, where you can analyze the timings for requests that cross providers. 

**Key Exam Clues**

  * **Multiple cloud providers** means a request can span several services and environments.

  * **Timing data for requests** points to distributed trace spans.

  * **Report how long those calls take** calls for analyzing span durations and latency percentiles.

**Why This Is Correct**

Zipkin collects spans from instrumented services. Cloud Trace associates spans with the same trace ID so you can inspect their timings together. Trace Explorer can chart duration percentiles such as p95 and p99. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** Cloud Profiler attributes resource usage to functions in a running process. Distributed traces show how the request moves between services and where it spends time. 

  * **Option B — Outdated.** Cloud Debugger inspected application state at selected points in the code. Google shut down the managed service in May 2023. 

  * **Option E — Different Use Case.** Fluentd collects and routes logs. This workflow needs spans that share a trace ID so Cloud Trace can reconstruct the request path. 

**Exam Trap**

A cross-cloud client span measures the elapsed time observed by the caller, which can include both network transit and processing by the remote service. Also, the legacy **Analysis reports** page was removed in June 2025. Use **Trace Explorer** to analyze span durations today. 

**Foundation Concept**

A span records one operation. Propagating trace context across service boundaries gives the related spans a shared trace ID and preserves the call hierarchy.

**Real-World Connection**

If an API starts slowing down, filter Trace Explorer to the span for a cross-cloud dependency and compare its p95 duration across time windows. Then inspect a slow trace to see where that call sits in the overall request. 

**Memory Hook**

Zipkin collects the spans. Cloud Trace shows where the request spent its time.

**30-Second Exam Takeaway**

For API latency across cloud providers, collect spans through a Zipkin collector configured to send them to Cloud Trace. Use Trace Explorer to find slow calls and chart their latency percentiles. 

**Official References**

  * [OpenZipkin integration with Google Cloud Trace](https://github.com/openzipkin/zipkin-gcp)

  * [Cloud Trace traces and spans](https://docs.cloud.google.com/trace/docs/traces-and-spans)

  * [Find and explore traces in Cloud Trace](https://docs.cloud.google.com/trace/docs/finding-traces)

  * [Cloud Trace release notes](https://docs.cloud.google.com/trace/docs/release-notes)

**⚠️ Note:** The Zipkin-to-Cloud Trace collector (zipkin-gcp) is a legacy path. Google now recommends instrumenting services with OpenTelemetry and exporting spans to Cloud Trace (directly or through an OpenTelemetry Collector), which also works for services outside Google Cloud. Choose OpenTelemetry if it is offered; among these options, the Zipkin collector plus Cloud Trace is still the best pair.

---

## Question 8

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your company is migrating an on-premises Hadoop environment to Google Cloud. The cost of storing data in HDFS is rising, and maintaining HDFS takes too much time. You want to reduce that burden while keeping changes to the existing analytics jobs and architecture to a minimum.

How should you migrate?

- [ ] A. Rebuild the Hadoop environment on Compute Engine VMs with HDD-backed disks and migrate the existing jobs and HDFS data.
- [x] B. Run the existing Hadoop jobs on a Managed Service for Apache Spark cluster. Move the HDFS data to Cloud Storage and use the Cloud Storage connector to access it.
- [ ] C. Move the Hadoop environment to a Managed Service for Apache Spark cluster and store the HDFS data on larger HDD-backed disks.
- [ ] D. Load the Hadoop data into BigQuery and modify the analytics jobs to read from BigQuery tables.

### Explanation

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

---

## Question 9

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your application runs on Google Kubernetes Engine (GKE). You need to make it publicly accessible through a Google Cloud external Application Load Balancer for HTTP(S) traffic.

Which Kubernetes resource should you configure?

- [ ] A. Create an Ingress and set its `spec.type` to `LoadBalancer`.
- [ ] B. Create a Service for the application using the default Service type.
- [x] C. Create an external GKE Ingress that routes requests to the application’s Service.
- [ ] D. Create a Service for the application and set its `spec.type` to `LoadBalancer`.

### Explanation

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

---

## Question 10

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your application runs on Compute Engine VMs and uses a service account to call Google Cloud APIs. You want the application to obtain its credentials securely at runtime.

What should you do?

- [x] A. Attach a service account to the VMs and configure the application to authenticate through Application Default Credentials (ADC).
- [ ] B. Generate a P12 service account key in the Google Cloud console and copy it to each VM before starting the application.
- [ ] C. Commit a JSON service account key to the source repository and have the CI/CD pipeline package it with the application.
- [ ] D. Issue signed HTTP URLs that the application can use to access the required resources.

### Explanation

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

---

## Question 11

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your application is running in production. Once a new version is ready, you want to route all new production requests to it in a single cutover. The previous version must remain deployed so you can route traffic back to it if a problem occurs.

Which deployment strategy should you use?

- [ ] A. Canary deployment
- [ ] B. Rolling deployment
- [ ] C. Recreate deployment
- [x] D. Blue/green deployment

### Explanation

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

---

## Question 12

*Domain 3: Configuring Cloud-Native Applications for Deployment*

Your team deploys the same application code to Compute Engine VMs in four separate Google Cloud projects, one each for development, QA, staging, and production. During deployment, each VM must receive the configuration for its environment. You want to minimize setup steps. What should you do?

- [x] A. Set a custom `environment` metadata key at the project level in each project. Have the deployment tool read that key from the VM’s metadata server and apply the matching configuration.
- [ ] B. Set a custom `environment` metadata key on each VM when you create it. Have the deployment tool read the VM-level key and apply the matching configuration.
- [ ] C. Use `gcloud` to attach a startup script when you create each VM. Have the script infer the environment from the project name and apply the matching configuration.
- [ ] D. Run a deployment tool on a dedicated VM in each project. Configure a deployment job to retrieve the environment’s configuration file from version control and apply it to the target VMs.

### Explanation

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

---

## Question 13

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

A Linux application consumes messages from a subscription on a single Pub/Sub topic and inserts a corresponding database row for each message. To reduce costs, you run the application on preemptible Compute Engine VMs. You need a VM shutdown script that initiates a graceful shutdown when a VM is preempted. What should the script do?

- [ ] A. Warn all signed-in users that the VM is shutting down and ask them to save their work and sign out.
- [x] B. Send an interprocess signal to the application so it can close its database connection.
- [ ] C. Write a marker file that the application checks every five minutes. Have the application close its database connection when it detects the file.
- [ ] D. Publish a shutdown notice to the Pub/Sub topic. Have the application close its database connection when it receives the notice.

### Explanation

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

---

## Question 14

*Domain 3: Configuring Cloud-Native Applications for Deployment*

An ecommerce application stores customer, order, and inventory data in relational tables in Spanner. During a load test, adding compute capacity produces little improvement in order insert throughput. Which implementation choice is the most likely cause?

- [ ] A. Storing arbitrary-precision numeric values as `STRING` columns.
- [x] B. Using version 1 UUIDs as order primary keys, with new key values sorting in increasing order.
- [ ] C. Using `INT64` columns for values that fit within a 32-bit integer.
- [ ] D. Using parameterized `LIKE` predicates for prefix searches instead of `STARTS_WITH`.

### Explanation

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

---

## Question 15

*Domain 2: Building and Testing Applications*

Your application consumes credit card data from a Pub/Sub subscription. The code is complete and its unit tests have passed. You need to verify the Pub/Sub integration before deploying the application to Google Cloud. What should you do?

- [x] A. Run the Pub/Sub emulator and use a publisher service to send a predefined set of test messages to it.
- [ ] B. Run the Pub/Sub emulator and use a publisher service to send messages captured from production Pub/Sub to it.
- [ ] C. Run the Pub/Sub emulator and use a publisher service to generate and send messages with random payloads.
- [ ] D. Use a publisher service to replay messages captured from production Pub/Sub directly to the application.

### Explanation

**Correct Answer**

**A. Run the Pub/Sub emulator and use a publisher service to send a predefined set of test messages to it.**

**Exam Reasoning Explanation**

The integration test needs to exercise message delivery through a Pub/Sub topic and subscription. The emulator provides that path locally. A predefined set of synthetic messages lets you check the application’s behavior against expected results without copying production card data. 

**Key Exam Clues**

  * **Its unit tests have passed** means the next test should exercise the boundary between the application and Pub/Sub.

  * **Consumes credit card data** favors synthetic test records that match the expected message format.

  * **Before deploying the application to Google Cloud** points to running the integration locally with the emulator. 

**Why This Is Correct**

Create a topic and subscription in the emulator, point the publisher and consumer at the emulator, and publish the predefined messages. The test can verify that the application receives each test case through its subscription and handles it as expected. The same cases can be rerun to reproduce a failure. 

**Why the Other Options Are Not the Best Fit**

  * **Option B — Technically Possible but Not Best.** The emulator exercises the correct integration path, but replaying production messages brings real card data into the test environment. Synthetic messages can cover the same formats and cases. 

  * **Option C — Technically Possible but Not Best.** Random payloads can uncover unexpected cases. A predefined set gives this integration test consistent coverage of known cases and makes failures easier to reproduce. 

  * **Option D — Incorrect.** Sending messages directly to the application bypasses delivery through the Pub/Sub subscription, which is the integration under test. It also uses production card data. 

**Exam Trap**

The strongest distractor also uses the emulator. Check the source of the messages. A curated synthetic set can reproduce production message formats and known edge cases using test data.

**Foundation Concept**

An emulator provides a local service endpoint. A test fixture provides a known input and expected result. Together they let you exercise the service interface and verify the application’s behavior. 

**Real-World Connection**

A CI job could publish two synthetic records to an emulated topic. One has all required fields and the other is missing a required field. The job verifies that the consumer processes the first and handles the second through its validation path. 

**Memory Hook**

Emulate the service. Control the messages. Check the outcome.

**30-Second Exam Takeaway**

For a predeployment Pub/Sub integration test, use the emulator to exercise the topic-to-subscription path. Publish known synthetic inputs so the test can assert expected behavior and reproduce failures. 

**Official References**

  * [Google Cloud — Test Pub/Sub applications locally with the emulator](https://docs.cloud.google.com/pubsub/docs/emulator)

  * [Google Cloud — Publish messages to topics](https://docs.cloud.google.com/pubsub/docs/publisher)

  * [GoogleTest — Principles of repeatable testing](https://google.github.io/googletest/primer.html)

  * [Google Cloud — Professional Cloud Developer exam guide](https://services.google.com/fh/files/misc/professional_cloud_developer_exam_guide_english.pdf)

---

## Question 16

*Domain 2: Building and Testing Applications*

Your startup uses Git to manage a Node.js application that relies on Cloud Storage and Cloud Build. Over the weekend, your manager asks you to make an urgent website update, and you’re the only developer available. You need access to Google Cloud, but your work laptop is unavailable. Company policy prohibits storing source code locally on a non-corporate computer. How should you set up your development environment?

- [x] A. Use Cloud Shell Editor to make the update, then submit the changes through the team’s pull request workflow.
- [ ] B. Mount a versioned Cloud Storage bucket on the public computer, edit the source there, and point the bucket at the team’s Git repository.
- [ ] C. Run a VM on the public computer and use its text editor and Git CLI to prepare and submit a pull request.
- [ ] D. Use a text editor and the Git CLI on the public computer to prepare and submit a pull request.

### Explanation

**Correct Answer**

**A. Use Cloud Shell Editor to make the update, then submit the changes through the team’s pull request workflow.**

**Exam Reasoning Explanation**

The decisive requirement is where the Git working copy resides. Cloud Shell runs on a Google-managed VM that you access through a browser. Cloning the repository within that session keeps the working copy on the remote VM while preserving the team’s Git workflow. 

**Key Exam Clues**

  * **Your work laptop is unavailable** calls for a development environment you can access remotely.

  * **Prohibits storing source code locally** makes the location of the checkout decisive.

  * **Uses Git** means the fix should go through the existing repository and review process.

**Why This Is Correct**

Open Cloud Shell Editor, clone the repository into the Cloud Shell workspace, and make the change on a branch. Push that branch from Cloud Shell and open the pull request on the Git hosting platform.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Incorrect.** Object Versioning retains earlier versions of bucket objects. Enabling it gives you no mechanism to commit the edits to the team’s repository or open a pull request.

  * **Option C — Violates Requirement.** A VM running on the public computer typically stores its virtual disk on that same computer. The checkout is therefore still stored on the non-corporate device.

  * **Option D — Violates Requirement.** Editing a Git checkout in the public computer’s local environment puts the source code on that device.

**Exam Trap**

A VM can be local or remote. Read **“on the public computer”** carefully. A guest VM isolates the environment, but its virtual disk can still reside on the host.

**Foundation Concept**

A development environment has both an interface and a workspace. In Cloud Shell Editor, the browser provides the interface and the remote VM hosts the workspace.

**Real-World Connection**

For a weekend hotfix, a developer can update the affected Node.js route, run the project’s tests in Cloud Shell, and push a hotfix branch for review.

**Memory Hook**

Follow the checkout. Its location determines where the source is stored.

**30-Second Exam Takeaway**

When policy prohibits a local source checkout, use a remote workspace for cloning, editing, testing, and committing. Submit the fix through the team’s normal pull request process.

**Official References**

  * [Google Cloud — How Cloud Shell works](https://docs.cloud.google.com/shell/docs/how-cloud-shell-works)

  * [Google Cloud — Use version control with Cloud Shell Editor](https://docs.cloud.google.com/shell/docs/version-control)

  * [Google Cloud — Cloud Storage Object Versioning](https://docs.cloud.google.com/storage/docs/object-versioning)

  * [Git — How a repository clone creates a checkout](https://git-scm.com/docs/git-clone)

---

## Question 17

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your team is preparing to launch new applications on Google Cloud. Before release, you need to compare their performance with the existing applications under the same full stream of live production requests. The existing applications must continue serving users during the test. Which deployment approach should you use?

- [ ] A. Use a canary deployment and gradually increase the share of live requests served by the new applications.
- [ ] B. Use a blue/green deployment and switch production traffic to the new environment after validation.
- [x] C. Run a side-by-side performance test by mirroring all production requests to the new applications.
- [ ] D. Use a rolling update and replace the existing application instances in batches.

### Explanation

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

---

## Question 18

*Domain 3: Configuring Cloud-Native Applications for Deployment*

You’re migrating an Apache, MySQL, and PHP application from a single machine to Google Kubernetes Engine (GKE). You want Kubernetes to route traffic only to components that are ready and to restart containers that become unresponsive.

How should you containerize the application?

- [ ] A. Package the entire stack in one container and use a Bash entrypoint to launch each component as a background process.
- [ ] B. Package each component in a separate container and use a custom script to coordinate startup.
- [ ] C. Package the entire stack in one container and use a process supervisor to manage the components.
- [x] D. Package each independently running component in a separate container and configure Kubernetes readiness and liveness probes.

### Explanation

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

---

## Question 19

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You’re building an internal finance tool on Compute Engine behind an HTTPS load balancer. Employees already have Google Workspace accounts. The tool must authenticate them with those accounts and allow access only to members of the finance department.

What should you do?

- [ ] A. Enable Identity-Aware Proxy (IAP) for the load balancer backend, grant access to the finance Google Group, and have the application validate client certificates issued to finance staff.
- [ ] B. Use Cloud Armor to allow requests from corporate IP ranges, then issue client certificates to finance staff and validate them in the application.
- [ ] C. Use Cloud Armor to allow requests from corporate IP ranges and have the application validate a JWT supplied with each request.
- [x] D. Enable Identity-Aware Proxy (IAP) for the load balancer backend, grant access to the finance Google Group, and validate the IAP-signed JWT in the application.

### Explanation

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

---

## Question 20

*Domain 4: Integrating Applications with Google Cloud Services*

Your team runs several services on Google Kubernetes Engine (GKE). You want to standardize their application logs and make the logs easier to analyze, following Google’s GKE logging guidance with as few setup steps as possible. Which two actions should you take? **(Choose two.)**

- [ ] A. Require each service to write structured log entries directly through the Cloud Logging API.
- [ ] B. Use an aggregated Cloud Logging sink to route application logs to Cloud Storage for analysis.
- [ ] C. Require each service to publish structured logs to Pub/Sub, then use a Dataflow streaming pipeline to normalize the logs and write them to BigQuery.
- [x] D. Use an aggregated Cloud Logging sink to route application logs to BigQuery for analysis.
- [x] E. Write one JSON object per line to `stdout` so GKE ingests the output into Cloud Logging as structured entries.

### Explanation

**Correct Answer**

**D. Use an aggregated Cloud Logging sink to route application logs to BigQuery for analysis.**

**E. Write one JSON object per line to**`**stdout**`**so GKE ingests the output into Cloud Logging as structured entries.**

**Exam Reasoning Explanation**

The question calls for two steps: collecting logs in a consistent format and making them queryable. GKE’s built-in logging agent can ingest single-line JSON from container `stdout` as structured entries. An aggregated sink can route those entries to a writable BigQuery dataset for SQL analysis. 

**Key Exam Clues**

  * **Services on GKE** points to the platform’s built-in collection of container output.

  * **Standardize their application logs** calls for structured records with fields the services use consistently.

  * **Easier to analyze** favors a destination where the team can query the routed logs directly.

  * **As few setup steps as possible** favors the built-in collector and a sink over a separate processing pipeline.

**Why This Is Correct**

**Option E** lets services use their existing logging libraries to emit single-line JSON. With GKE workload logging enabled, the built-in agent collects the records and preserves their structure.

**Option D** lets the team use a folder- or organization-level sink to select application logs and route them to a central BigQuery dataset. Analysts can query the routed entries in BigQuery.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** The Cloud Logging API accepts structured entries. Requiring every service to call it introduces application-level integration that GKE’s built-in collector already handles.

  * **Option B — Technically Possible but Not Best.** Cloud Storage receives logs as JSON files. SQL analysis then requires an additional step to expose or load those files into a query engine.

  * **Option C — Technically Possible but Not Best.** Pub/Sub and Dataflow can support custom log transformations. Here, they add a separate publishing and processing path when the services can emit the agreed format at the source.

**Exam Trap**

An aggregated sink selects and routes log entries. It does not normalize inconsistent field names or turn an unstructured message into a structured record. Set the format when the application emits the log.

**Foundation Concept**

JSON gives the logs a shared format. Consistent field names and types give them a shared meaning, so the same query can compare records across services.

**Real-World Connection**

A team can have every service log `request_id`, `service`, and `status_code` using the same field names and types. Once the entries reach BigQuery, analysts can group errors by service or trace a request across services.

**Memory Hook**

JSON at the source, a sink to BigQuery for SQL.

**30-Second Exam Takeaway**

Use single-line JSON on `stdout` for structured GKE workload logs. When the choices call for direct SQL analysis of routed logs, select BigQuery as the sink destination.

**Official References**

  * [Google Cloud — About GKE logs and logging best practices](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/about-logs)

  * [Google Cloud — Structured logging](https://docs.cloud.google.com/logging/docs/structured-logging)

  * [Google Cloud — Configure aggregated sinks](https://docs.cloud.google.com/logging/docs/export/aggregated_sinks)

  * [Google Cloud — Log routing and supported destinations](https://docs.cloud.google.com/logging/docs/routing/overview)

---

## Question 21

*Domain 4: Integrating Applications with Google Cloud Services*

Your application logs repeated HTTP 503 (Service Unavailable) responses from the Cloud Storage API and gives up on each affected request. You want to improve the success rate using Google’s recommended retry strategy. Which approach should you implement?

- [ ] A. Queue failed requests and retry them together when the error count reaches a configured threshold.
- [x] B. Increase the delay between retries of each failed request, up to a configured attempt limit.
- [ ] C. Keep the delay between retries of each failed request constant, up to a configured attempt limit.
- [ ] D. Decrease the delay between retries of each failed request, up to a configured attempt limit.

### Explanation

**Correct Answer**

**B. Increase the delay between retries of each failed request, up to a configured attempt limit.**

**Exam Reasoning Explanation**

HTTP 503 can indicate a temporary service failure. For Cloud Storage requests that are safe to repeat, Google recommends truncated exponential backoff with jitter. Waiting longer after subsequent failures gives the service time to recover, while jitter spreads retries from different clients across time.

**Key Exam Clues**

  * **HTTP 503 (Service Unavailable)** points to a potentially transient failure.

  * **Gives up on each affected request** identifies where to add retry handling.

  * **Google’s recommended retry strategy** points to exponential backoff with jitter.

**Why This Is Correct**

Increase the base delay exponentially after each failed attempt until it reaches a configured cap. Apply jitter to spread out retries, and stop when the request succeeds or reaches the attempt limit.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** A failure-count threshold can leave individual requests waiting while errors accumulate. Retrying the queued requests together can create a burst of traffic.

  * **Option C — Technically Possible but Not Best.** A fixed interval bounds the retry frequency, but clients that fail at the same time can keep retrying together at the same cadence.

  * **Option D — Incorrect.** Shorter delays increase retry pressure as failures continue, giving the service progressively less time to recover.

**Exam Trap**

An attempt limit and a delay cap control different things. The attempt limit bounds how many times the client tries. The delay cap bounds how long it waits between attempts.

**Foundation Concept**

Check both the error and the operation before retrying. An object read is safe to repeat. Some writes are safe to retry only with a precondition, such as matching the expected object generation.

**Real-World Connection**

An image service that receives a 503 while reading an object could retry with base delays of 1, 2, and 4 seconds plus jitter. If the read still fails after the final attempt, the service returns the error to its caller.

**Memory Hook**

Increase the wait, randomize the timing, cap the attempts.

**30-Second Exam Takeaway**

For a transient Cloud Storage error such as HTTP 503, confirm the request is safe to repeat and use bounded exponential backoff with jitter.

**Official References**

  * [Google Cloud — Cloud Storage retry strategy and idempotency](https://docs.cloud.google.com/storage/docs/retry-strategy)

  * [Google Cloud — Cloud Storage HTTP status and error codes](https://docs.cloud.google.com/storage/docs/json_api/v1/status-codes)

  * [Google SRE — Addressing cascading failures](https://sre.google/sre-book/addressing-cascading-failures/)

---

## Question 22

*Domain 4: Integrating Applications with Google Cloud Services*

Your authentication and audit services currently run on the same Compute Engine VM. To handle a large increase in audit events, you’ll run multiple VMs for each service. The authentication instances will publish events to Pub/Sub, and the audit instances will share the processing workload. How should you configure the topics and subscriptions to support high throughput and scale efficiently?

- [ ] A. Create one topic per authentication instance. Attach a pull subscription to each topic and assign it to a single audit instance.
- [ ] B. Create one topic and one push subscription. Set its endpoint to a load balancer that distributes requests to the audit instances.
- [ ] C. Create one topic and give each audit instance its own pull subscription to that topic.
- [x] D. Create one topic for all authentication instances and one pull subscription shared by all audit instances.
- [ ] E. Create one topic per authentication instance. Attach a push subscription to each topic and point it to a single audit instance.

### Explanation

**Correct Answer**

**D. Create one topic for all authentication instances and one pull subscription shared by all audit instances.**

**Exam Reasoning Explanation**

All authentication instances produce the same kind of event, and the audit instances perform the same processing. Pub/Sub can distribute messages from one subscription across multiple subscribers. A shared pull subscription also supports batched delivery and acknowledgments, which helps the audit fleet handle high throughput efficiently. 

**Key Exam Clues**

  * **Multiple VMs for each service** means publishers and consumers should be able to scale independently.

  * **Share the processing workload** points to multiple audit workers consuming from the same subscription.

  * **High throughput** favors parallel consumption with batched delivery and acknowledgments.

**Why This Is Correct**

Every authentication VM publishes to the shared topic. Every audit VM uses the same pull subscription. As event volume grows, you can add audit VMs that consume from that subscription using `StreamingPull`, with subscriber-side flow control to manage how much work each instance takes on.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Assigning one topic and subscriber to each authentication instance couples publisher growth to messaging configuration. A busy publisher’s assigned audit instance can become overloaded while other workers have spare capacity.

  * **Option B — Technically Possible but Not Best.** A load balancer can distribute push deliveries across the audit fleet. Each push delivery carries one message per request, while the shared pull design supports batching and avoids the load balancer for message delivery.

  * **Option C — Incorrect.** Each subscription receives its own copy of the topic’s message stream. A subscription per audit instance would have every instance process the same events independently.

  * **Option E — Technically Possible but Not Best.** Each push subscription delivers to a single audit endpoint. Adding audit capacity elsewhere leaves that endpoint’s workload unchanged until you reconfigure delivery.

**Exam Trap**

Count distinct processing groups, not VMs. Ten audit VMs that divide one workload share one subscription. A separate consumer that needs its own copy of every event gets its own subscription.

**Foundation Concept**

A topic is where publishers send events. A subscription tracks delivery and acknowledgments for one logical consumer group. Multiple workers can consume concurrently from that subscription.

**Real-World Connection**

When the audit backlog grows during a sign-in surge, add audit VMs using the same subscription. Have workers acknowledge events after persisting them and make writes idempotent so redeliveries don’t create duplicate records.

**Memory Hook**

One subscription per processing group. Many workers can share it.

**30-Second Exam Takeaway**

Use one topic for publishers of the same event stream and one shared pull subscription for workers that divide the processing. Add workers to that subscription as demand grows.

**Official References**

  * [Google Cloud — Pub/Sub publisher and subscriber patterns](https://docs.cloud.google.com/pubsub/docs/pubsub-basics)

  * [Google Cloud — Compare pull and push subscriptions](https://docs.cloud.google.com/pubsub/docs/subscriber)

  * [Google Cloud — Pull subscriptions and StreamingPull](https://docs.cloud.google.com/pubsub/docs/pull)

  * [Google Cloud — Subscription delivery and acknowledgment behavior](https://docs.cloud.google.com/pubsub/docs/subscription-overview)

---

## Question 23

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You’re building a high-profile, stateless web application on Google Cloud. It may receive no requests for days and then experience sudden traffic spikes. You need the application to scale capacity up and down automatically while minimizing operating costs. Which architecture should you choose?

- [ ] A. Deploy a Python application backed by Firestore on an autoscaling Compute Engine managed instance group.
- [x] B. Deploy a Python application backed by Firestore as a Cloud Run service.
- [ ] C. Deploy a Python application backed by Cloud SQL to the App Engine standard environment.
- [ ] D. Deploy a C# application backed by Firestore to the App Engine flexible environment.

### Explanation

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

---

## Question 24

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You’re deploying a Cloud Run function that calls other Google Cloud resources. You want to follow least privilege for both the function’s runtime identity and the principal that deploys it. Which IAM configuration should you use?

- [ ] A. Create a runtime service account and grant it the Editor role. Allow the deployer to generate access tokens for the account.
- [ ] B. Create a runtime service account and grant it the Editor role. Allow the deployer to act as the account during deployment.
- [x] C. Create a runtime service account and grant it a custom IAM role with only the permissions the function needs. Allow the deployer to act as the account during deployment.
- [ ] D. Create a runtime service account and grant it a custom IAM role with only the permissions the function needs. Allow the deployer to generate access tokens for the account.

### Explanation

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

---

## Question 25

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You operate a SaaS blogging platform on a shared Google Kubernetes Engine (GKE) cluster. Each customer gets a dedicated deployment of the blogging application. You need to isolate the deployments so customers can access only their own blogs and one tenant’s workloads cannot interfere with another’s. Which GKE configuration should you use?

- [x] A. Place each tenant’s blog in a separate namespace and enforce Kubernetes NetworkPolicies that restrict traffic between tenant workloads.
- [ ] B. Review GKE audit logs for suspicious container activity and remove containers identified as malicious.
- [ ] C. Build a custom container image for the blogging application and use Binary Authorization to block images that fail the deployment policy.
- [ ] D. Enable application-layer secrets encryption on the GKE cluster to protect stored Kubernetes Secrets.

### Explanation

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

---

## Question 26

*Domain 4: Integrating Applications with Google Cloud Services*

A Linux Compute Engine VM runs both third-party software and applications developed in-house. Each application writes plain-text logs to local files. You want Cloud Logging to ingest those records. What should you do?

- [x] A. Install the Ops Agent on the VM and configure it to collect the application log files.
- [ ] B. Pipe the contents of the application log files to the Linux syslog daemon.
- [ ] C. Use `cron` to upload the application log files to Cloud Storage once a day.
- [ ] D. Install Google Cloud’s `collectd`-based Monitoring agent on the VM.

### Explanation

**Correct Answer**

**A. Install the Ops Agent on the VM and configure it to collect the application log files.**

**Exam Reasoning Explanation**

The applications already write the records to disk. The Ops Agent can tail those files and send new records to Cloud Logging, so both packaged and in-house applications can keep their existing logging behavior.

**Key Exam Clues**

  * **Linux Compute Engine VM** identifies the host where the collection agent runs.

  * **Plain-text logs to local files** points to a file receiver and the paths it should watch.

  * **Cloud Logging** is the required destination for individual log records.

**Why This Is Correct**

Define a `files` receiver in the Ops Agent configuration, add the application log paths under `include_paths`, and attach the receiver to a logging pipeline. Restart the agent to apply the configuration.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Incorrect.** The local syslog daemon can receive the records, but piping them to it alone does not send them to Cloud Logging. A forwarder still needs to be configured.

  * **Option C — Different Use Case.** A daily upload archives files as Cloud Storage objects. It does not ingest their contents as Cloud Logging entries.

  * **Option D — Different Use Case.** The legacy `collectd`-based agent sends system and application metrics to Cloud Monitoring. It does not tail application log files for Cloud Logging.

**Exam Trap**

Older material may refer to Google’s Fluentd-based Logging agent. Google now recommends the Ops Agent for new Compute Engine setups. The legacy Logging and Monitoring agents reached end of standard support on September 28, 2026.

**Foundation Concept**

A file receiver identifies where records originate. A logging pipeline activates that receiver so the agent can collect and forward the records.

**Real-World Connection**

Configure separate receivers for a vendor application’s logs and an internal service’s logs. Each receiver can watch its own path pattern, making the resulting logs easier to distinguish in Logs Explorer.

**Memory Hook**

Local log files → Ops Agent file receiver → Cloud Logging.

**30-Second Exam Takeaway**

When applications on a Compute Engine VM already log to disk, use the Ops Agent with a file receiver connected to a logging pipeline. Explicitly configure any application paths that the default configuration does not collect.

**Official References**

  * Verify the Ops Agent’s support for collecting system and application log files. [docs.cloud.google.com](https://docs.cloud.google.com/monitoring/agent/ops-agent)

  * Configure file paths and connect receivers to a logging pipeline. [docs.cloud.google.com](https://docs.cloud.google.com/monitoring/agent/ops-agent/configuration) Verify that the `collectd`-based agent collects metrics. [docs.cloud.google.com](https://docs.cloud.google.com/monitoring/agent/monitoring)

  * Check the lifecycle of the legacy Logging and Monitoring agents. [Google Cloud — ](https://docs.cloud.google.com/stackdriver/docs/deprecations/legacy-agents)

---

## Question 27

*Domain 2: Building and Testing Applications*

You’re migrating an application from Compute Engine to Google Kubernetes Engine (GKE). Before deploying it, you need Cloud Build to build a container image from the source directory’s `Dockerfile` and push it to the `apps` Docker repository in Artifact Registry in `us-central1`.

You’re considering two build configurations.

**Configuration 1**
    
          1.  steps:
      2.   - name: 'gcr.io/cloud-builders/gcloud'
      3.     args: ['app', 'deploy']
      4.     timeout: '1600s'

**Configuration 2**
    
          1.  steps:
      2.   - name: 'gcr.io/cloud-builders/docker'
      3.     args: ['build', '-t', 'us-central1-docker.pkg.dev/$PROJECT_ID/apps/app-name', '.']
      4.   - name: 'gcr.io/cloud-builders/docker'
      5.     args: ['push', 'us-central1-docker.pkg.dev/$PROJECT_ID/apps/app-name']

Which two actions should you take? **(Choose two.)**

- [ ] A. Save Configuration 1 as `cloudbuild.yaml` in the application source directory.
- [x] B. Save Configuration 2 as `cloudbuild.yaml` in the application source directory.
- [ ] C. Run the following command from the application source directory:
      
            1. gcloud artifacts docker tags add \
        2.   "us-central1-docker.pkg.dev/$PROJECT_ID/apps/app-name:build" \
        3.   "us-central1-docker.pkg.dev/$PROJECT_ID/apps/app-name:latest"
- [ ] D. Run the following command from the application source directory:
      
            1. gcloud run deploy app-name \
        2.   --image="us-central1-docker.pkg.dev/$PROJECT_ID/apps/app-name"
- [x] E. Run `gcloud builds submit` from the application source directory.

### Explanation

**Correct Answer**

**B. Save Configuration 2 as**`**cloudbuild.yaml**`**in the application source directory.**

**E. Run**`**gcloud builds submit**`**from the application source directory.**

**Exam Reasoning Explanation**

The task ends when the built image is available in Artifact Registry. Configuration 2 defines the Docker build and push steps. Submitting the build from the source directory starts those steps in Cloud Build.

**Key Exam Clues**

  * **Build a container image** calls for building from the source and `Dockerfile`.

  * **Push it to Artifact Registry** means the image tag and push target must use the repository’s URI.

  * **Cloud Build** calls for submitting the source and build configuration to the managed build service.

**Why This Is Correct**

**Option B** defines two steps. The first builds and tags the image with its Artifact Registry URI. The second pushes that image to the repository. **Option E** starts the build using `cloudbuild.yaml`, the default configuration filename. The build service account needs permission to write to the repository.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** `gcloud app deploy` targets App Engine. It does not publish the specified image for the GKE migration.

  * **Option C — Different Use Case.** Adding a tag changes how an existing Artifact Registry image is referenced. The command does not build an image from source.

  * **Option D — Different Use Case.** `gcloud run deploy --image` deploys an existing image to Cloud Run. It assumes the image is already available.

**Exam Trap**

Check which image URI plays which role. `gcr.io/cloud-builders/docker` is Google’s builder image. `us-central1-docker.pkg.dev/...` is the destination for the application image.

**Foundation Concept**

The build file defines the steps. The submit command starts the build. The registry stores the resulting image for a later deployment.

**Real-World Connection**

A release pipeline can publish the image to Artifact Registry during its build stage, then use that image’s digest in a separate GKE deployment stage.

**Memory Hook**

Define the build, submit the source, push the image.

**30-Second Exam Takeaway**

When asked to build and publish an image for GKE, look for a Cloud Build configuration that builds from the `Dockerfile` and pushes to Artifact Registry, plus the command that submits the build.

**Official References**

  * Build and push an image in separate Cloud Build steps. [docs.cloud.google.com](https://docs.cloud.google.com/build/docs/building/build-containers)

  * `gcloud builds submit` defaults to `cloudbuild.yaml`. [docs.cloud.google.com](https://docs.cloud.google.com/sdk/gcloud/reference/builds/submit)

* The Artifact Registry tag command operates on an existing image. [docs.cloud.google.com](https://docs.cloud.google.com/sdk/gcloud/reference/artifacts/docker/tags/add)

  * `gcloud app deploy` targets App Engine. [Google Cloud CLI — Deploy to App Engine](https://docs.cloud.google.com/sdk/gcloud/reference/app/deploy)

---

## Question 28

*Domain 2: Building and Testing Applications*

Your company uses Google Workspace and runs an internal event-planning web app on a single Compute Engine VM. Employees need to sign in with their company accounts from any location, including outside the corporate network. How should you configure access?

- [ ] A. Assign the VM a public IP address and configure an ingress firewall rule that accepts traffic only from the corporate proxy’s IP address.
- [ ] B. Assign the VM a public IP address, allow internet traffic, and share a randomly generated subdomain with employees.
- [x] C. Put an external Application Load Balancer with an HTTPS frontend in front of the VM. Enable Identity-Aware Proxy (IAP) on the backend service and grant access to the company’s Google Workspace domain.
- [ ] D. Establish a site-to-site VPN between the corporate network and the VM’s VPC. Configure routing and firewall rules on both networks.

### Explanation

**Correct Answer**

**C. Put an external Application Load Balancer with an HTTPS frontend in front of the VM. Enable Identity-Aware Proxy (IAP) on the backend service and grant access to the company’s Google Workspace domain.**

**Exam Reasoning Explanation**

Employees need to prove their identity even when connecting from outside the office. The external HTTPS frontend makes the app reachable, and IAP requires users to sign in and checks whether their accounts are authorized before forwarding requests to the VM.

**Key Exam Clues**

  * **Company accounts** identifies the Google Workspace identities the app should accept.

  * **From any location** means access must work independently of the employee’s source IP.

  * **Single Compute Engine VM** can serve as the application backend behind the load balancer.

**Why This Is Correct**

Enable IAP on the load balancer’s Compute Engine backend service. Grant the company’s Workspace domain the **IAP-secured Web App User** role (`roles/iap.httpsResourceAccessor`) on that backend. Restrict direct access to the VM’s application port so requests pass through the IAP-protected path.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** A proxy IP allowlist checks the request’s network source. It neither verifies the employee’s Workspace identity nor supports users connecting directly from elsewhere.

  * **Option B — Incorrect.** A randomly generated hostname can be shared or discovered. Anyone who knows it can reach the publicly exposed app without proving they are an employee.

  * **Option D — Different Use Case.** A site-to-site VPN connects two networks. It provides a route from the corporate network to the VPC, while the app still needs a way to authenticate individual employees.

**Exam Trap**

An internet-reachable URL and an employee-only application can coexist. The load balancer exposes the HTTPS endpoint, and IAP enforces who can use it.

**Foundation Concept**

Authentication establishes who signed in. Authorization determines whether that identity has access to the protected application. IAP applies both checks before forwarding the request.

**Real-World Connection**

An employee opening the event planner from home signs in with their corporate Google account. A visitor opening the same URL with a personal account is denied by the IAP policy.

**Memory Hook**

Workspace sign-in → IAP access check → application.

**30-Second Exam Takeaway**

When remote employees need to sign in to a Compute Engine web app with Google Workspace accounts, put an IAP-protected HTTPS endpoint in front of the VM and grant access to the intended Workspace identities.

**Official References**

  * Enable IAP on a Compute Engine backend and grant access to a Workspace domain. [ Enable IAP for Compute Engine](https://docs.cloud.google.com/iap/docs/enabling-compute-howto)

  * Protect the application-serving port from direct requests that can bypass IAP. [ Identity-Aware Proxy overview](https://docs.cloud.google.com/iap/docs/concepts-overview)

  * Filter inbound traffic by source IP range. [ VPC firewall rules](https://docs.cloud.google.com/firewall/docs/firewalls)

  * Connect networks using site-to-site IPsec. [ Cloud VPN overview](https://docs.cloud.google.com/network-connectivity/docs/vpn/concepts/overview)

---

## Question 29

*Domain 4: Integrating Applications with Google Cloud Services*

An application running on a Compute Engine VM connects to Cloud SQL through the Cloud SQL Auth Proxy. The proxy authenticates using the service account attached to the VM.

Which IAM role should you grant the service account to authorize the connection while following the principle of least privilege?

- [x] A. Grant Cloud SQL Client (`roles/cloudsql.client`) on the project.
- [ ] B. Grant Editor (Legacy) (`roles/editor`) on the project.
- [ ] C. Grant Owner (Legacy) (`roles/owner`) on the project.
- [ ] D. Grant Cloud SQL Editor (`roles/cloudsql.editor`) on the project.

### Explanation

**Correct Answer**

**A. Grant Cloud SQL Client (**`**roles/cloudsql.client**`**) on the project.**

**Exam Reasoning Explanation**

Identify the operation the service account must perform. The proxy needs to establish a connection to a Cloud SQL instance. Cloud SQL Client authorizes that operation with the fewest permissions among the listed roles.

**Key Exam Clues**

  * **“Cloud SQL Auth Proxy”** identifies the component that needs IAM authorization to connect.

  * **“Service account attached to the VM”** identifies the principal that receives the role.

  * **“Principle of least privilege”** means choosing the narrowest role that supports the connection.

**Why This Is Correct**

Cloud SQL Client includes `cloudsql.instances.connect` and `cloudsql.instances.get`. The proxy can use credentials from the attached VM service account to establish the connection without a service account key file.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Violates Requirement.** Editor (Legacy) can modify resources across multiple Google Cloud services. Those permissions exceed what the proxy needs.

  * **Option C — Violates Requirement.** Owner (Legacy) adds broad project control, including the ability to manage project access. A runtime service account needs only connection permissions for this task.

  * **Option D — Technically Possible but Not Best.** Cloud SQL Editor can authorize the connection, but it also permits operations such as updating databases and creating backups.

**Exam Trap**

Cloud SQL Editor is specific to Cloud SQL, so it may look sufficiently narrow. Check the operations it authorizes. The proxy needs connectivity, while Cloud SQL Editor also grants instance management capabilities.

**Foundation Concept**

Cloud SQL connection authorization and database access are separate. IAM authorizes the proxy to connect to the instance. The database authenticates the application’s database user and enforces that user’s privileges.

**Real-World Connection**

An inventory service runs on a VM with a dedicated service account that has Cloud SQL Client. Its database user receives read and write privileges on the inventory tables the service uses.

**Memory Hook**

For the proxy connection, think Cloud SQL Client.

**30-Second Exam Takeaway**

When a Compute Engine VM uses its attached service account with the Cloud SQL Auth Proxy, grant Cloud SQL Client for connection authorization. Configure database login and data permissions separately.

**Official References**

  * [Google Cloud — Connect to Cloud SQL from Compute Engine ](https://docs.cloud.google.com/sql/docs/mysql/connect-compute-engine)

  * [Google Cloud — Cloud SQL roles and permissions ](https://docs.cloud.google.com/iam/docs/roles-permissions/cloudsql)

  * [Google Cloud — IAM roles overview ](https://docs.cloud.google.com/iam/docs/roles-overview)

---

## Question 30

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You’re deploying a public web application on Compute Engine. Users must be able to reach the application over HTTP and HTTPS. You also need occasional SSH access from a remote laptop to maintain individual web servers. Which configuration follows Google’s recommended practices?

- [x] A. Place VMs with only internal IP addresses behind an external Application Load Balancer for web traffic. Use Identity-Aware Proxy (IAP) TCP forwarding for SSH.
- [ ] B. Place VMs with only internal IP addresses behind an external proxy Network Load Balancer. Use that load balancer to serve the application.
- [ ] C. Assign each web server VM its own external IP address. Allow all inbound traffic through the VPC firewall.
- [ ] D. Place VMs with only internal IP addresses behind an external Application Load Balancer. Open SSH access to a bastion host with a public IP address and connect to the web servers through it.

### Explanation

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

---

## Question 31

*Domain 4: Integrating Applications with Google Cloud Services*

You are deploying a microservices application to Google Kubernetes Engine (GKE). Its Pods must read from and write to a Spanner database. You want to follow security best practices and keep application code changes to a minimum.

How should you configure the Pods to obtain credentials for Spanner?

- [ ] A. Configure the necessary routes and use a VPC-native GKE cluster so the Pods can connect directly to Spanner.
- [ ] B. Store the application credentials in Cloud Key Management Service and retrieve them each time the application connects to Spanner.
- [ ] C. Store the application credentials in Kubernetes Secrets and expose them to the Pods as environment variables.
- [x] D. Configure the appropriate service accounts and run the Pods with Workload Identity Federation for GKE.

### Explanation

**Correct Answer**

**D. Configure the appropriate service accounts and run the Pods with Workload Identity Federation for GKE.**

**Exam Reasoning Explanation**

The Pods need an identity that Spanner can authenticate and that IAM can authorize for reads and writes. Workload Identity Federation for GKE gives the workload short-lived credentials. If the Spanner client library already uses Application Default Credentials (ADC), the work is in GKE and IAM configuration.

**Key Exam Clues**

  * **“Pods”** points to a Kubernetes ServiceAccount as the workload identity.

  * **“Read from and write to”** calls for IAM permissions that allow both operations on the target database.

  * **“Keep application code changes to a minimum”** favors the client library’s built-in ADC flow.

**Why This Is Correct**

Assign a dedicated Kubernetes ServiceAccount to the Pods and grant its federated identity the required Spanner access. The Spanner client library uses ADC to obtain a short-lived access token through the GKE metadata server. This avoids distributing service account keys to the Pods.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** VPC-native networking addresses reachability. Spanner still requires an authenticated identity with permission to access the database.

  * **Option B — Incorrect.** Cloud Key Management Service manages cryptographic keys and performs encryption and decryption. A design that encrypts application credentials with Cloud KMS still needs separate storage, retrieval, and credential-handling logic.

  * **Option C — Technically Possible but Not Best.** Kubernetes can inject Secret values into a container’s environment. Delivering a service account key this way adds a long-lived credential to distribute and rotate, and the application or its startup logic must load it.

**Exam Trap**

A Pod can reach the Spanner endpoint and still receive a permission error. Routing gets the request to the service. The workload’s identity and IAM permissions determine whether Spanner accepts it.

**Foundation Concept**

Workload Identity Federation for GKE supplies credentials for the Pod’s identity. Spanner IAM determines which operations that identity can perform.

**Real-World Connection**

An orders microservice runs under its own Kubernetes ServiceAccount. The team grants that identity the Spanner Database User role (`roles/spanner.databaseUser`) on the orders database so the service can read and update orders.

**Memory Hook**

The Pod gets a token through federation. Spanner checks the token’s identity against IAM.

**30-Second Exam Takeaway**

For GKE workloads that call Google Cloud APIs, configure Workload Identity Federation for GKE and grant the workload the permissions it needs. An ADC-enabled Spanner client obtains credentials through the standard client library flow.

**Official References**

  * [Google Cloud — About Workload Identity Federation for GKE ](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/workload-identity)

  * [Google Cloud — Connect Spanner with a GKE cluster ](https://docs.cloud.google.com/spanner/docs/connect-gke-cluster)

  * [Google Cloud — Cloud Key Management Service overview ](https://docs.cloud.google.com/kms/docs/key-management-service)

  * [Google Cloud — Professional Cloud Developer Exam Guide, Objective](https://services.google.com/fh/files/misc/professional_cloud_developer_exam_guide_english.pdf)

---

## Question 32

*Domain 2: Building and Testing Applications*

Your team uses Cloud Build to promote a Node.js application on App Engine from staging to production. The application uses photos organized in several directories in the `webphotos-staging` Cloud Storage bucket. The photos must be available in `webphotos-prod` when the production release goes live. You want to automate the transfer, and the promotion step uses Cloud Build’s default dependency ordering.

You’re considering these two build steps.

**Step 1**
    
          1.  - name: 'gcr.io/cloud-builders/gcloud'
      2.   args: ['storage', 'cp', '--recursive', 'gs://webphotos-staging', 'gs://webphotos-prod']
      3.   waitFor: ['-']

**Step 2**
    
          1.  - name: 'gcr.io/cloud-builders/gcloud'
      2.   args: ['cp', '-A', 'gs://webphotos-staging', 'gs://webphotos-prod']
      3.   waitFor: ['-']

What should you do?

- [x] A. Add Step 1 to `cloudbuild.yaml` before the production promotion step.
- [ ] B. Configure the application’s startup command in `app.yaml` to move the photos from `webphotos-staging` to `webphotos-prod`.
- [ ] C. Add Step 2 to `cloudbuild.yaml` before the production promotion step.
- [ ] D. Manually copy the photos from `webphotos-staging` to `webphotos-prod` before each promotion.

### Explanation

**Correct Answer**

**A. Add Step 1 to**`**cloudbuild.yaml**`**before the production promotion step.**

**Exam Reasoning Explanation**

Make the photo copy part of the release pipeline. The recursive copy transfers objects across all the source directories. The promotion step waits for earlier steps to succeed, so a failed copy blocks the release.

**Key Exam Clues**

  * **Several directories** calls for a recursive copy.

  * **Available when the production release goes live** makes the transfer a prerequisite for promotion.

  * **Automate the transfer** points to the existing Cloud Build pipeline.

**Why This Is Correct**

The `gcloud` builder runs `gcloud storage cp --recursive` to copy the photos between buckets. Give the build service account permission to read and list source objects and write destination objects. The command copies the photos while keeping the staging objects available.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Different Use Case.** App Engine startup runs when application instances start. That puts the transfer in the application lifecycle, where it could run repeatedly, and moving the photos would remove the staging copies.

  * **Option C — Incorrect.** The arguments invoke `gcloud cp`, which lacks the required `storage` command group. In `gcloud storage cp`, `-A` copies all object versions. Recursion requires `--recursive`.

  * **Option D — Technically Possible but Not Best.** A manual copy can make the photos available, but it leaves an operator responsible for completing the same prerequisite on every release.

**Exam Trap**

`waitFor: ['-']` starts the copy step when the build starts. The **promotion step’s** default dependency behavior makes it wait for the copy to succeed.

**Foundation Concept**

A release dependency needs two things: a step that prepares it and a dependency rule that prevents promotion until preparation succeeds.

**Real-World Connection**

If the build service account loses write access to `webphotos-prod`, the copy step fails. The production promotion waits for a successful build run with the required access restored.

**Memory Hook**

Copy release assets first. Promote after the copy succeeds.

**30-Second Exam Takeaway**

When production needs Cloud Storage assets at launch, add a recursive bucket-to-bucket copy to the release pipeline and make successful completion a prerequisite for promotion.

**Official References**

  * Verify `--recursive` and distinguish it from `-A`. [Google Cloud CLI — gcloud storage cp](https://docs.cloud.google.com/sdk/gcloud/reference/storage/cp)

  * Confirm the current equivalent of `gsutil cp`. [ Transition from gsutil to gcloud storage](https://docs.cloud.google.com/storage/docs/gsutil-transition-to-gcloud)

  * Verify step ordering and the meaning of `waitFor`. [Configure Cloud Build step order](https://docs.cloud.google.com/build/docs/configuring-builds/configure-build-step-order)

  * Verify when an App Engine startup command runs. [ App Engine ](https://docs.cloud.google.com/appengine/docs/standard/reference/app-yaml?utm_source=chatgpt.com)[app.yaml reference](https://docs.cloud.google.com/appengine/docs/standard/reference/app-yaml)

---

## Question 33

*Domain 4: Integrating Applications with Google Cloud Services*

You package your application in a golden image for Compute Engine. The application runs in test, staging, and production. At startup, it must connect to the database for the environment in which its VM was launched.

What should you do?

- [x] A. Set the database connection string as a custom instance metadata value named `DATABASE` when you create the VM. Have the application retrieve that value from the metadata server at startup.
- [ ] B. Set the database connection string as a custom instance metadata value named `DATABASE` when you create the VM. Have the application read the `DATABASE` process environment variable at startup.
- [ ] C. Add a network tag containing the database name when you create the VM. Have the application retrieve the VM’s tags through the Compute Engine API and use the database name to assemble the connection string.
- [ ] D. Build a separate image for each environment with its database connection string embedded. Launch each VM from the image built for its environment.

### Explanation

**Correct Answer**

**A. Set the database connection string as a custom instance metadata value named**`**DATABASE**`**when you create the VM. Have the application retrieve that value from the metadata server at startup.**

**Exam Reasoning Explanation**

A golden image lets all three environments run the same application build. The database connection string varies by environment, so supply it when provisioning the VM. Custom instance metadata gives the application a direct way to retrieve that value from within the VM.

**Key Exam Clues**

  * **“Golden image”** signals a reusable application build.

  * **“Test, staging, and production”** identifies which deployment setting must vary.

  * **“At startup”** indicates when the application must resolve its database connection string.

**Why This Is Correct**

Compute Engine supports custom key-value metadata on individual VMs. At startup, the application queries `instance/attributes/DATABASE` on the VM metadata server with the `Metadata-Flavor: Google` header. Each VM can receive a different value while using the same image.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Incorrect.** Instance metadata and process environment variables are separate configuration mechanisms. The process would need an explicit startup step to fetch the metadata value and export it as `DATABASE`.

  * **Option C — Technically Possible but Not Best.** The application could retrieve the VM’s network tags with `instances.get`. That adds a `compute.instances.get` permission requirement and logic to assemble the connection string. Instance metadata can supply the complete value directly.

  * **Option D — Technically Possible but Not Best.** Separate images can select the correct database, but they tie the connection string to the build. A database endpoint change would require rebuilding and redistributing the affected image.

**Exam Trap**

A metadata key named `DATABASE` looks like an environment variable. Its name is simply a lookup key. The decisive detail is where the application reads the value.

**Foundation Concept**

An image captures the operating system, dependencies, and application at build time. Instance metadata supplies configuration for a particular VM when it is provisioned.

**Real-World Connection**

A release team promotes the same image through all three environments. Each environment’s instance template supplies its own credential-free database connection string through metadata, and the application obtains credentials separately.

**Memory Hook**

Bake the application. Set the database connection at launch.

**30-Second Exam Takeaway**

When a Compute Engine golden image needs per-environment configuration, set custom instance metadata at VM creation and read it from the metadata server at startup. An environment variable requires a separate injection step.

**Official References**

[Google Cloud — About VM metadata ](https://docs.cloud.google.com/compute/docs/metadata/overview)

[Google Cloud — View and query VM metadata ](https://docs.cloud.google.com/compute/docs/metadata/querying-metadata)

[Google Cloud — Compute Engine API instances.get ](https://docs.cloud.google.com/compute/docs/reference/rest/v1/instances/get)

---

## Question 34

*Domain 3: Configuring Cloud-Native Applications for Deployment*

You migrated a monolithic application to Google Cloud by splitting it into microservices. One microservice runs as a Cloud Run function. You are introducing a breaking change to its API. Existing clients must continue using the original API, while new clients must be able to use the revised API.

Which deployment approach should you use?

- [x] A. Keep the existing function and deploy a separate function for the new API. Configure Cloud Endpoints to expose both API versions and route each version to its corresponding function.
- [ ] B. Update and redeploy the existing function to handle both API versions. Select the implementation to invoke from a version identifier in each request.
- [ ] C. Keep the existing function and deploy a separate function for the new API. Use a load balancer to distribute incoming requests across the two functions.
- [ ] D. Keep the existing function and deploy a separate function containing only the changed API. Rely on Cloud Run functions to route requests to the appropriate function automatically.

### Explanation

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

---

## Question 35

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your application runs on a Compute Engine VM and calls backend services packaged as standalone Docker containers. The backend VMs belong to managed instance groups in multiple regions. You want the application to use the same service name regardless of which backend handles the request. The value of an HTTP request header must determine which service implementation receives the call.

Which Google Cloud feature should you use?

- [ ] A. Route requests through a regional internal Application Load Balancer.
- [ ] B. Discover backend endpoints through Service Directory.
- [x] C. Configure Cloud Service Mesh using Google Cloud service routing APIs.
- [ ] D. Configure Cloud Service Mesh using Istio APIs on Google Kubernetes Engine.

### Explanation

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

---

## Question 36

*Domain 3: Configuring Cloud-Native Applications for Deployment*

You are building a news application that lets readers view and submit comments on articles. The application will store its data in Firestore. You cannot predict how many articles will be published or how many comments each article will receive.

Which schema should you use?

- [ ] A. Store each comment as a separate document and append its document ID to an array on the author’s user profile.
- [ ] B. Embed each comment in an array field on the corresponding article document.
- [ ] C. Store each comment as a separate document and append its document ID to an array on the corresponding article document.
- [x] D. Store each comment as a separate document in a subcollection under the corresponding article document.

### Explanation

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

---

## Question 37

*Domain 4: Integrating Applications with Google Cloud Services*

Your application runs on a Compute Engine VM with only an internal IP address. The application needs to call the Cloud Storage API while keeping the VM without an external IP address.

What should you configure?

- [ ] A. Reach Google services through Carrier Peering.
- [x] B. Enable Private Google Access on the VM’s subnet.
- [ ] C. Attach the VM to a subnet in a Shared VPC network.
- [ ] D. Connect the VM’s VPC network to another VPC using VPC Network Peering.

### Explanation

**Correct Answer**

**B. Enable Private Google Access on the VM’s subnet.**

**Exam Reasoning Explanation**

The VM needs network access to a Google API. Enabling Private Google Access on its subnet lets it reach supported Google APIs, including Cloud Storage, using its internal IP address.

**Key Exam Clues**

  * **“Only an internal IP address”** identifies the Compute Engine VM’s connectivity constraint.

  * **“Cloud Storage API”** identifies a Google API as the destination, rather than a resource hosted in another VPC.

**Why This Is Correct**

Private Google Access is configured per subnet. A VM without an external IP can reach supported Google APIs when Private Google Access is enabled on its subnet and the network’s routing, DNS, and firewall settings allow the connection.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** Carrier Peering connects an organization’s infrastructure to Google through a service provider. It does not enable Google API access for this VM’s subnet.

  * **Option C — Different Use Case.** Shared VPC lets multiple projects use subnets owned by a host project. If the VM uses a shared subnet, Private Google Access still needs to be enabled on that subnet for this access method.

  * **Option D — Different Use Case.** VPC Network Peering connects resources in separate VPC networks. Peering alone does not give an internal-only VM access to the Cloud Storage API.

**Exam Trap**

Cloud Storage is reached through a Google API endpoint. The word _private_ can make VPC Network Peering sound relevant, but peering solves connectivity between VPC networks.

**Foundation Concept**

Network reachability and API authorization are separate. Private Google Access provides the network path. Cloud Storage IAM determines what the application’s identity can do with protected resources.

**Real-World Connection**

A document-processing worker runs on a VM without an external IP. Private Google Access lets it reach the Cloud Storage API, and its service account has permission to read objects from the input bucket.

**Memory Hook**

Internal-only VM calling a Google API? Enable Private Google Access on its subnet.

**30-Second Exam Takeaway**

When a Compute Engine VM without an external IP needs to call Cloud Storage, look for Private Google Access. Apply it to the subnet that hosts the VM.

**Official References**

  * [Google Cloud — Private Google Access ](https://docs.cloud.google.com/vpc/docs/private-google-access)

  * [Google Cloud — Virtual Private Cloud overview ](https://docs.cloud.google.com/vpc/docs/overview)

  * [Google Cloud — Carrier Peering overview ](https://docs.cloud.google.com/network-connectivity/docs/carrier-peering)

---

## Question 38

*Domain 3: Configuring Cloud-Native Applications for Deployment*

Your team is deploying a new stateless service to Google Kubernetes Engine (GKE). Only workloads in the same cluster will call the service. It must adjust capacity quickly as request load changes.

Which autoscaling and Service configuration should you use?

- [ ] A. Configure a Vertical Pod Autoscaler for the workload and expose it through a `ClusterIP` Service.
- [x] B. Configure a Horizontal Pod Autoscaler for the workload and expose it through a `ClusterIP` Service.
- [ ] C. Configure a Vertical Pod Autoscaler for the workload and expose it through a `NodePort` Service.
- [ ] D. Configure a Horizontal Pod Autoscaler for the workload and expose it through a `NodePort` Service.

### Explanation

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

---

## Question 39

*Domain 4: Integrating Applications with Google Cloud Services*

Your CI/CD team used HashiCorp Packer to build a custom Compute Engine image from your development branch. The build completed successfully, but a VM launched from the image fails to boot. You need to investigate the failure with the CI/CD team.

What should you do first?

- [ ] A. Stop the affected VM, export its boot disk, and mount the exported disk locally to inspect the boot logs.
- [ ] B. Run Packer from your workstation to build another image, then launch a VM from it in your personal Google Cloud project.
- [x] C. Inspect the affected VM’s serial port output for boot errors and review Cloud Audit Logs in Cloud Logging for the serial-port access record.
- [ ] D. Create a new feature branch and ask the CI/CD team to rebuild the image from that branch.

### Explanation

**Correct Answer**

**C. Inspect the affected VM’s serial port output for boot errors and review Cloud Audit Logs in Cloud Logging for the serial-port access record.**

**Exam Reasoning Explanation**

The failure occurs when the VM boots, after Packer has already created the image. Inspect the affected VM’s startup output first. It can show where the boot sequence failed, even if the guest OS never started SSH or its logging agent.

**Key Exam Clues**

  * **“The build completed successfully”** places the observed failure after image creation.

  * **“A VM launched from the image fails to boot”** points to firmware, bootloader, or kernel diagnostics.

  * **“What should you do first?”** favors collecting evidence from the affected VM before changing the image or build environment.

**Why This Is Correct**

Compute Engine exposes BIOS, bootloader, and kernel messages through the VM’s serial port. While the VM is running, you can read that output without opening an interactive console session. When Compute Engine Data Access audit logging is enabled, a `v1.compute.instances.getSerialPortOutput` entry records the API call. Check its status to verify whether the read succeeded.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Offline disk inspection can help if serial output is inconclusive, but exporting and mounting the disk adds work. Early boot messages may never have been written to the disk.

  * **Option B — Technically Possible but Not Best.** A separate build can help reproduce the issue later. It tests a newly built artifact in a different project and leaves the original boot failure unexplained.

  * **Option D — Technically Possible but Not Best.** Rebuilding from another branch creates a new artifact before you know what failed. The original serial output can help the team decide what to change before rebuilding.

**Exam Trap**

A successful Packer build confirms that the pipeline produced an image. A separate boot test verifies that a new VM can start from that image.

**Foundation Concept**

Serial output shows what the VM reported during startup. Audit logs record access to that output. To review serial output after the VM stops, serial-port output logging must have captured it in Cloud Logging.

**Real-World Connection**

The developer shares a kernel message about a missing root device with the CI/CD team. The team uses that evidence to inspect the image’s boot disk configuration and adds a VM boot test to the pipeline.

**Memory Hook**

Image built, VM won’t boot? Read the serial output first.

**30-Second Exam Takeaway**

Start with the affected VM’s serial output when a custom Compute Engine image fails to boot. Use Cloud Audit Logs to verify access, and move to disk inspection or a controlled rebuild if the startup output leaves the cause unclear.

**Official References**

  * [Google Cloud — Troubleshooting VM startup ](https://docs.cloud.google.com/compute/docs/troubleshooting/vm-startup)

  * [Google Cloud — Viewing serial port output ](https://docs.cloud.google.com/compute/docs/troubleshooting/viewing-serial-port-output)

  * [**Google Cloud — Compute Engine audit logging**](https://docs.cloud.google.com/compute/docs/logging/audit-logging)

---

## Question 40

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your team is building an ecommerce website where signed-in users can add items to a shopping cart. The website must sign users out after 30 minutes of inactivity. When a user signs in again, the items in their cart must still be available.

Which storage design follows Google Cloud best practices for these requirements?

- [ ] A. Save each shopping cart as a Cloud Storage object named after the session ID.
- [ ] B. Store session information in Pub/Sub and shopping cart information in Cloud SQL.
- [x] C. Store session information in Memorystore for Redis or Memorystore for Valkey, and store shopping cart information in Firestore.
- [ ] D. Store session and shopping cart information in a MySQL database that your team runs on multiple Compute Engine VMs.

### Explanation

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

---

## Question 41

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are building a website that lets clients download a file. The website must provide a download link that grants access for a defined period.

Which design should you use?

- [ ] A. Set an expiration on an HTTP cookie. When the application determines that the cookie is valid, fetch the file from Cloud Storage and serve it to the client.
- [ ] B. Create a temporary Cloud Storage bucket with an expiration setting. Grant download access to the bucket, copy the file into it, and share the download link.
- [ ] C. Send the file to the client as an email attachment.
- [x] D. Generate a Cloud Storage signed URL for the file with the required expiration and give the link to the client.

### Explanation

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

---

## Question 42

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Several teams run applications on a shared Google Kubernetes Engine (GKE) cluster. Their workloads have different CPU and memory needs. You need a resource-sharing policy that accounts for each workload’s needs and prevents any one team from consuming more than its share of cluster capacity.

Which two actions should you take? **(Choose two.)**

- [ ] A. Create a Kubernetes ServiceAccount for each application in the team’s namespace and configure its Pods to use that account.
- [ ] B. Create a `LimitRange` in each team’s namespace to supply default CPU and memory settings.
- [x] C. Specify CPU and memory requests and limits in each workload’s Pod specification.
- [x] D. Give each team its own namespace and apply a `ResourceQuota` to each namespace.
- [ ] E. Use Kubernetes `ValidatingAdmissionPolicy` to require namespace labels, and use node taints and Pod tolerations to control which nodes workloads can share.

### Explanation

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

---

## Question 43

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are designing the deployment architecture for a new application. Infrastructure definitions and subsequent changes must be versioned and auditable. The application and its deployment pipeline should use Google-managed services wherever possible, and the application must run on a serverless compute platform.

Which architecture meets all three requirements?

- [ ] A. Use a Cloud Build pipeline to provision the infrastructure with Infrastructure Manager. Build a container from the latest application source and deploy it to a Compute Engine VM.
- [x] B. Store the application source and Terraform configuration in Git. Use Cloud Build to apply the Terraform configuration, then deploy the application as a Cloud Run function in a later pipeline step.
- [ ] C. Provision the infrastructure separately with `gcloud` commands. Configure Cloud Build to pull application source from Git, build a container, and deploy it to Cloud Run.
- [ ] D. Run a self-managed Jenkins installation on Google Cloud. Configure its pipeline to pull application source from Git and deploy it to App Engine.

### Explanation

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

---

## Question 44

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your team builds and runs containerized workloads across several Google Cloud projects. An application running in a Google Kubernetes Engine (GKE) Pod needs to call Google Cloud APIs.

How should you configure the application to authenticate?

- [x] A. Use Workload Identity Federation for GKE to let the Pod’s Kubernetes ServiceAccount impersonate an IAM service account.
- [ ] B. Bind an IAM service account to a Kubernetes RBAC role and use that binding to authorize the application.
- [ ] C. Store an IAM service account key in a Kubernetes Secret and make it available to the Pod.
- [ ] D. Attach an IAM service account to the GKE nodes and have the application use the node identity.

### Explanation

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

---

## Question 45

*Domain 3: Configuring Cloud-Native Applications for Deployment*

You have containerized a legacy application for deployment to Google Kubernetes Engine (GKE). Its configuration files remain on an existing NFS share. The application must retrieve those files before it starts accepting requests.

What should you do?

- [ ] A. Configure a startup script on the GKE nodes to mount the NFS share. Copy the files from the node into the container, then start the service with an `ENTRYPOINT` script.
- [ ] B. Run `gcloud storage cp` inside the container at startup to retrieve the configuration files, then start the service with an `ENTRYPOINT` script.
- [x] C. Mount the NFS share in the Pod through a `PersistentVolumeClaim`. Use an `ENTRYPOINT` script to read the configuration from the mounted volume before starting the service.
- [ ] D. Use Dockerfile `COPY` to include the configuration in the image. Use an `ENTRYPOINT` script to verify the bundled files before starting the service.

### Explanation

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

---

## Question 46

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your company runs an on-premises ecommerce website as a monolith. You plan to extract its features into microservices on Google Cloud in stages. Online sales generate most of the company’s revenue, so the first migration must minimize disruption to the business.

Which feature should you migrate first?

- [ ] A. Extract order fulfillment, which connects to the order database, the inventory system, and a third-party shipping provider.
- [ ] B. Extract payment processing, which connects to the storefront, the order database, and a third-party payment provider.
- [x] C. Extract the product catalog, which connects to the storefront and the product database.
- [ ] D. Extract the shopping cart, which connects to the storefront, the cart database, the inventory system, and payment processing.

### Explanation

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

---

## Question 47

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your team is building an application on Cloud Run that uses PostgreSQL. All traffic between the application and the database must use private IP connectivity within Google Cloud. You want to use Google-managed services wherever possible and keep the network design simple.

Which architecture best meets these requirements?

- [ ] A. Deploy Cloud Run and a Compute Engine VM running PostgreSQL in the same project. Give the VM an internal IP, configure private services access, and connect Cloud Run to the VM through a Serverless VPC Access connector.
- [ ] B. Deploy Cloud Run and a Compute Engine VM running PostgreSQL in separate projects. Give the VM an internal IP and configure private services access. Connect the VPC networks with Cloud VPN, and use a Serverless VPC Access connector for Cloud Run.
- [x] C. Deploy Cloud Run and Cloud SQL for PostgreSQL in the same project. Configure a private IP for Cloud SQL using private services access, and attach Cloud Run to that VPC through a Serverless VPC Access connector.
- [ ] D. Deploy Cloud Run and Cloud SQL for PostgreSQL in separate projects. Configure a private IP for Cloud SQL using private services access. Connect the VPC networks with Cloud VPN, and use a Serverless VPC Access connector for Cloud Run.

### Explanation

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

---

## Question 48

*Domain 4: Integrating Applications with Google Cloud Services*

Your ecommerce application runs in the App Engine standard environment and uses Memorystore for Redis to cache session and profile data for checkout. During browser testing, you receive an HTTP `502 Bad Gateway` response and trace the failure to the application’s inability to connect to Redis.

The application uses a Serverless VPC Access connector in a standalone VPC with default firewall behavior for this connection. Which configuration explains the connectivity failure?

- [ ] A. The connector uses a different subnet and availability zone within the application’s region.
- [ ] B. A custom firewall rule allowing traffic from the connector to Redis was removed during an infrastructure update.
- [ ] C. The Memorystore for Redis instance has only a private IP address.
- [x] D. The Serverless VPC Access connector is in a different region from the App Engine application.

### Explanation

**Correct Answer**

**D. The Serverless VPC Access connector is in a different region from the App Engine application.**

**Exam Reasoning Explanation**

App Engine standard can use a Serverless VPC Access connector only when the connector is in the application’s region. A connector in another region cannot provide the application’s path to Redis, even if it is attached to the correct VPC.

**Key Exam Clues**

  * **“App Engine standard environment”** identifies the platform whose connector placement rules apply.

  * **“Trace the failure to the application’s inability to connect to Redis”** narrows the investigation to the network path.

  * **“Standalone VPC with default firewall behavior”** rules out the removal of a redundant custom allow rule as the cause.

**Why This Is Correct**

Create the connector in the same region as the App Engine application and attach it to the Redis instance’s authorized VPC. Reference that connector in `app.yaml` and use the Redis instance’s private IP and configured port.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Incorrect.** VPC subnets are regional resources. The connector can use a dedicated subnet, and the placement requirement is a match at the region level.

  * **Option B — Incorrect under the stated conditions.** Google creates and manages the required connector firewall rules in a standalone VPC. Removing an additional custom allow rule would not block this flow under the stated firewall behavior. In a network with restrictive policies, losing a required allow rule could cause a similar symptom.

  * **Option C — Incorrect.** A private IP is expected for Memorystore for Redis. The connector provides a path from App Engine to that private address.

**Exam Trap**

A `502` is a symptom. In this scenario, the investigation has already isolated Redis connectivity. The documented connector region requirement identifies the configuration error.

**Foundation Concept**

The connector’s region determines whether App Engine can use it. The connector’s VPC attachment determines whether it has a path to the Redis endpoint.

**Real-World Connection**

An App Engine checkout service runs in `us-central1`, but its deployment references a connector in `us-east1`. The team updates the deployment to use a connector in `us-central1` attached to Redis’s authorized VPC, then tests the cache read again.

**Memory Hook**

Match the connector to the app’s region and the Redis instance’s authorized VPC.

**30-Second Exam Takeaway**

When App Engine standard reaches Memorystore for Redis through Serverless VPC Access, match the connector to the app’s region, attach it to the authorized VPC, and connect to Redis using its private endpoint.

**Official References**

  * [Google Cloud — Connect App Engine standard to Memorystore for Redis ](https://docs.cloud.google.com/memorystore/docs/redis/connect-redis-instance-standard)

  * [Google Cloud — Connect App Engine standard to a VPC network ](https://docs.cloud.google.com/appengine/docs/standard/connecting-vpc)

  * [Google Cloud — Serverless VPC Access and connector firewall rules ](https://docs.cloud.google.com/vpc/docs/serverless-vpc-access)

  * [Google Cloud — VPC subnets and regional scope ](https://docs.cloud.google.com/vpc/docs/subnets)

---

## Question 49

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your team is breaking an existing monolithic application into microservices that can be composed into larger workflows. You need to define how callers interact with each service and ensure that the services can handle their expected workloads.

Which two design practices should you adopt? **(Choose two.)**

- [ ] A. Implement each microservice in the same programming language as the application that calls it.
- [x] B. Run enough instances of each microservice to meet its performance requirements.
- [x] C. Define an API contract that the microservice and its callers agree to follow.
- [ ] D. Require asynchronous communication for every interaction between a microservice and its callers.

### Explanation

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

---

## Question 50

*Domain 4: Integrating Applications with Google Cloud Services*

Your team is building an HTTP Cloud Run function that processes sensitive data. Only approved Google Cloud services should be able to invoke it. You want to grant callers only the access they need.

How should you authorize invocation?

- [x] A. Run the calling service as a dedicated IAM service account and grant that account Cloud Run Invoker on the function’s underlying Cloud Run service.
- [ ] B. Create an OAuth 2.0 client ID for the calling service in the function’s project and use those client credentials to invoke the function.
- [ ] C. Enable Identity-Aware Proxy in the project and use its access permissions to authorize calls to the function.
- [ ] D. Run the calling service as a dedicated IAM service account and grant that account Cloud Run Viewer on the function’s underlying Cloud Run service.

### Explanation

**Correct Answer**

**A. Run the calling service as a dedicated IAM service account and grant that account Cloud Run Invoker on the function’s underlying Cloud Run service.**

**Exam Reasoning Explanation**

The caller needs a Google Cloud identity and permission to invoke this specific function. A dedicated service account identifies the caller. A resource-level Cloud Run Invoker grant authorizes the call.

**Key Exam Clues**

  * **“HTTP Cloud Run function”** identifies an endpoint that can authenticate service-to-service calls.

  * **“Only approved Google Cloud services”** calls for authorizing specific caller identities.

  * **“Only the access they need”** favors granting invocation rights on the receiving service.

**Why This Is Correct**

Keep the function’s invocation IAM check enabled and grant `roles/run.invoker` on the underlying Cloud Run service to the approved caller’s service account. The caller sends a Google-signed ID token for the receiving service. Cloud Run verifies the token and checks whether the identified principal has permission to invoke the service.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Incorrect.** An OAuth 2.0 client ID identifies an OAuth application. Creating it in the same project gives the caller no IAM permission to invoke the function.

  * **Option C — Technically Possible but Not Best.** IAP can protect a Cloud Run service when configured for that service. Project-level enablement alone leaves the function’s endpoint unprotected by IAP. Native IAM provides the required authorization directly.

  * **Option D — Incorrect.** Cloud Run Viewer allows inspection of resource configuration. Invocation requires `run.routes.invoke`, which the Viewer role lacks.

**Exam Trap**

Check the function generation before choosing the role. Current Cloud Run functions use **Cloud Run Invoker** (`roles/run.invoker`). Cloud Run functions **(1st gen)** use **Cloud Functions Invoker** (`roles/cloudfunctions.invoker`).

**Foundation Concept**

The ID token authenticates the caller. The receiving service’s IAM policy authorizes invocation. Both checks must succeed.

**Real-World Connection**

An ingestion service calls a function that processes sensitive records. The function grants invocation access to the ingestion service’s dedicated account, and the ingestion service sends an ID token with each request.

**Memory Hook**

The token identifies the caller. The Invoker role lets it call the function.

**30-Second Exam Takeaway**

For a private HTTP Cloud Run function, grant Cloud Run Invoker to the approved calling service account on the receiving service. Have the caller authenticate with a Google-signed ID token.

**Official References**

  * [Google Cloud — Authenticate for Cloud Run functions invocation ](https://docs.cloud.google.com/functions/docs/securing/authenticating)

  * [Google Cloud — Cloud Run IAM roles ](https://docs.cloud.google.com/run/docs/reference/iam/roles)

  * [Google Cloud — Configure Identity-Aware Proxy for Cloud Run ](https://docs.cloud.google.com/run/docs/securing/identity-aware-proxy-cloud-run)

---

## Question 51

*Domain 4: Integrating Applications with Google Cloud Services*

A newly deployed application on Google Kubernetes Engine (GKE) is experiencing performance degradation. The application sends logs to Cloud Logging, and a Prometheus sidecar collects its metrics. You need to compare signals from both sources, receive prompt alerts when performance degrades, and minimize monitoring costs.

What should you do?

- [ ] A. Export the logs and Prometheus metrics to Bigtable. Join the data and visualize the results in Data Studio.
- [x] B. Send the Prometheus metrics to Cloud Monitoring through Google Cloud Managed Service for Prometheus. Create log-based metrics in Cloud Logging, then compare both sets of metrics and configure alerts in Cloud Monitoring.
- [ ] C. Create custom metrics from Cloud Logging entries and configure Prometheus to import them through the Cloud Monitoring REST API.
- [ ] D. Export the logs and stream the Prometheus metrics to BigQuery. Join the data with a scheduled query and use Cloud Tasks to dispatch notifications.

### Explanation

**Correct Answer**

**B. Send the Prometheus metrics to Cloud Monitoring through Google Cloud Managed Service for Prometheus. Create log-based metrics in Cloud Logging, then compare both sets of metrics and configure alerts in Cloud Monitoring.**

**Exam Reasoning Explanation**

Cloud Logging can turn selected log entries into time series, such as an error count. Managed Service for Prometheus makes the application’s Prometheus time series available in Cloud Monitoring. That gives the team one place to compare both signals and evaluate alert conditions without running a separate export and query pipeline.

**Key Exam Clues**

  * **“Prometheus sidecar”** identifies an existing source of application metrics.

  * **“Logs to Cloud Logging”** lets you derive metrics from the logs already collected.

  * **“Prompt alerts”** favors Cloud Monitoring alerting policies over scheduled analytics queries.

  * **“Minimize monitoring costs”** favors avoiding duplicate storage and recurring query jobs.

**Why This Is Correct**

Use Managed Service for Prometheus with self-deployed collection to forward the workload’s metrics. Define a log-based metric for the relevant events in Cloud Logging. In Cloud Monitoring, compare the time series over the same time window and filter them to the same workload. A PromQL alerting policy can reference both Prometheus metrics and log-based metrics.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Bigtable is not a direct Cloud Logging sink destination. Writing both signals to Bigtable adds ingestion and analysis work, and the design specifies visualization but no alert policy.

  * **Option C — Incorrect.** The Cloud Monitoring REST API lets API clients retrieve time series. Prometheus would need an adapter or exporter to ingest that response as described. Cloud Monitoring can already chart and alert on the derived metrics.

  * **Option D — Technically Possible but Not Best.** BigQuery can join the data for analysis, but a scheduled query adds delay and recurring query work. Cloud Tasks dispatches work to a handler, so notification delivery would require additional integration.

**Exam Trap**

Correlating operational signals can be as simple as charting them over the same time range for the same workload. A SQL join is useful when you need to match individual records.

**Foundation Concept**

Cloud Logging derives metrics from log entries. Cloud Monitoring evaluates the resulting time series alongside metrics collected directly from the application. Both user-defined log-based metrics and Prometheus ingestion can incur charges, so collect the signals needed for diagnosis.

**Real-World Connection**

A team notices that checkout’s Prometheus latency metric rises at the same time as a log-based count of database timeouts. It uses the shared time window to investigate the affected deployment and configures an alert for sustained latency and timeout spikes.

**Memory Hook**

Derive metrics from logs. Compare and alert on both signals in Monitoring.

**30-Second Exam Takeaway**

For GKE troubleshooting with Prometheus metrics and Cloud Logging, bring both signals into Cloud Monitoring. Use log-based metrics for selected log events and alert there directly.

**Official References**

  * [**Google Cloud — Managed Service for Prometheus**](https://docs.cloud.google.com/stackdriver/docs/managed-prometheus)

  * [Google Cloud — Log-based metrics overview ](https://docs.cloud.google.com/logging/docs/logs-based-metrics)

  * [**Google Cloud — Create alerting policies with PromQL**](https://docs.cloud.google.com/monitoring/alerts/using-promql)

  * [Google Cloud — Supported Cloud Logging sink destinations ](https://docs.cloud.google.com/logging/docs/export/configure_export_v2)

---

## Question 52

*Domain 3: Configuring Cloud-Native Applications for Deployment*

An HTTP Cloud Run function receives user activity metrics through `POST` requests at `https://fn.example.com`. The desktop and mobile web experiences are served from `https://www.example.com`. A legacy constraint requires the function to stay on its separate hostname.

Which response header should the function return to allow cross-origin access from only the web application’s origin under CORS?

- [x] A. `Access-Control-Allow-Origin: https://www.example.com`
- [ ] B. `Access-Control-Allow-Origin: *`
- [ ] C. `Access-Control-Allow-Origin: https://*.example.com`
- [ ] D. `Access-Control-Allow-Origin: https://fn.example.com`

### Explanation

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

---

## Question 53

*Domain 2: Building and Testing Applications*

Your team develops services for Google Kubernetes Engine (GKE) and keeps its code in an existing Cloud Source Repositories repository. You want to automate pre-production validation so developers receive fast feedback on code defects.

Which automation should you implement?

- [x] A. Configure Cloud Build to build container images when matching Git tags are pushed to the repository.
- [ ] B. Configure Spinnaker to deploy container images automatically to the production environment.
- [ ] C. Configure Cloud Build to build container images automatically from forks of the repository.
- [ ] D. Configure Spinnaker to build container images when matching Git tags are pushed to the repository.

### Explanation

**Correct Answer**

**A. Configure Cloud Build to build container images when matching Git tags are pushed to the repository.**

**Exam Reasoning Explanation**

The team needs a continuous integration workflow that validates a specific source revision before production deployment. Cloud Build supports tag-push triggers for Cloud Source Repositories. The triggered build can run automated tests and package the image only after validation succeeds.

**Key Exam Clues**

  * **“Existing Cloud Source Repositories repository”** identifies a source that Cloud Build can integrate with directly.

  * **“Before production deployment”** places validation in the build and test stage.

  * **“Fast feedback”** favors a repository event that starts validation automatically.

**Why This Is Correct**

Configure a Cloud Build trigger for a tag pattern such as `candidate-*`. In the build configuration, run tests before the image build and publish steps. A failed test fails the build, and developers can inspect the results in the build logs.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Violates Requirement.** Automating production deployment handles release delivery. As described, the pipeline lacks a validation step that catches defects before deployment.

  * **Option C — Incorrect.** The native Cloud Source Repositories integration supports branch-push and tag-push events. Creating a fork is not a trigger event. A fork would need to be connected as a source and configured with a supported trigger.

  * **Option D — Technically Possible but Not Best.** Spinnaker can orchestrate a release and integrate with a CI system such as Cloud Build. Cloud Build already provides the repository trigger and build execution needed here.

**Exam Trap**

A successful image build can catch compilation or packaging failures. Behavioral defects require automated tests in the build configuration. If developers also need feedback on ordinary commits, configure a branch-push trigger for those changes.

**Foundation Concept**

Continuous integration validates a source revision and produces a tested artifact. Continuous delivery takes that artifact through the release process.

**Real-World Connection**

A developer pushes the tag `candidate-2.4.0`. Cloud Build checks out that revision and runs unit and integration tests. If the tests pass, it builds and publishes an image that a later GKE deployment can use.

**Memory Hook**

The Git event starts validation. Passing tests let the artifact move forward.

**30-Second Exam Takeaway**

Use Cloud Build triggers to automate builds and tests before deploying to GKE. For an existing Cloud Source Repositories repository, use tag pushes for release candidates and branch pushes when you want feedback on ordinary commits.

**Official References**

  * [Google Cloud — Automate builds from Cloud Source Repositories ](https://docs.cloud.google.com/source-repositories/docs/integrating-with-cloud-build)

  * [Google Cloud — Cloud Build triggers and repository availability ](https://docs.cloud.google.com/build/docs/triggers)

  * [**Google Cloud — GitOps-style continuous delivery with Cloud Build and GK**](https://docs.cloud.google.com/kubernetes-engine/docs/tutorials/gitops-cloud-build)

  * [Spinnaker — Continuous integration system integrations ](https://spinnaker.io/docs/setup/other_config/ci/)

**⚠️ Note:** "Fast feedback on code defects" usually means building and testing on every push, with a branch-push trigger. Git tags normally mark release candidates. A is still the best option offered: the real lesson is Cloud Build (CI, with tests in the build) over Spinnaker (CD), and repository events over forks.

---

## Question 54

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your company is migrating an internal web application from its corporate intranet to Google Cloud. The application must remain available only to employees, including those traveling outside the corporate network. You want to minimize changes to the application.

Which design should you use?

- [ ] A. Deploy a Compute Engine reverse proxy that authenticates employees with their corporate accounts. Point the application’s DNS record to the proxy and have it forward requests and responses after sign-in.
- [ ] B. Deploy a Compute Engine sign-in proxy and point the application’s DNS record to it. After authentication, redirect the employee’s browser to the application backend’s public IP address.
- [x] C. Enable Identity-Aware Proxy for the application behind an external Application Load Balancer. Grant the employee group access and have employees connect through the load balancer’s public HTTPS endpoint.
- [ ] D. Modify the application to validate employee credentials on every HTTPS request.

### Explanation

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

---

## Question 55

*Domain 4: Integrating Applications with Google Cloud Services*

Your application runs on Google Kubernetes Engine (GKE), and you are preparing to release a new version. After the new version takes all production traffic, you must be able to send traffic back to the previous version without waiting for replacement Pods to start.

Which deployment strategy should you use?

- [ ] A. Run an A/B test and periodically evaluate both versions after splitting traffic between them.
- [ ] B. Perform a rolling update and test the new version after the rollout completes.
- [ ] C. Perform a canary deployment and periodically test the new version as you increase its share of traffic.
- [x] D. Perform a blue-green deployment and validate the new version after deploying it.

### Explanation

**Correct Answer**

**D. Perform a blue-green deployment and validate the new version after deploying it.**

**Exam Reasoning Explanation**

The rollback must work after the new version receives all production traffic. A blue-green deployment keeps the previous version deployed and ready, so rollback requires a routing change instead of starting Pods.

**Key Exam Clues**

  * **“After the new version takes all production traffic”** places the rollback after cutover.

  * **“Without waiting for replacement Pods to start”** requires the previous version to remain ready to serve.

**Why This Is Correct**

Run the current and new versions as parallel GKE Deployments. Test the new version after deploying it, then switch production traffic to it. Keep the previous Deployment running at sufficient capacity during the rollback window. If a problem occurs, switch traffic back to the ready Pods.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** A/B testing compares outcomes across user groups. The experiment itself does not ensure the previous version remains ready to serve all traffic after cutover.

  * **Option B — Violates Requirement.** A rolling update progressively replaces old Pods. Rolling back after it finishes can require scaling the previous ReplicaSet back up and waiting for its Pods to become ready.

  * **Option C — Technically Possible but Not Best.** A canary limits exposure while the new version is being rolled out. Traffic can return quickly to the old version during that phase, but a completed canary does not by itself keep a full-capacity rollback target.

**Exam Trap**

Kubernetes can retain a prior Deployment revision after its Pods have been scaled down. A saved revision makes rollback possible. Ready Pods make it a traffic switch.

**Foundation Concept**

Blue-green separates deployment from traffic cutover. Both versions can run at the same time while the routing configuration controls which version serves production requests.

**Real-World Connection**

A team keeps `checkout-blue` running while `checkout-green` serves all production traffic. When errors increase, it switches the production route back to `checkout-blue` using the Pods already running.

**Memory Hook**

Keep the old version ready. Roll back by switching traffic.

**30-Second Exam Takeaway**

Choose blue-green when rollback must stay fast after full cutover. Keep the previous Deployment healthy and sized to serve production traffic until the rollback window closes.

**Official References**

  * [**Google Cloud — GKE continuous integration and delivery best practices**](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/best-practices-continuous-integration-delivery-kubernetes)

  * [Google Cloud — Canary deployments to GKE using service-based networking ](https://docs.cloud.google.com/deploy/docs/deployment-strategies/canary/gke/service-networking)

  * [Kubernetes — Deployments and revision rollback ](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

---

## Question 56

*Domain 2: Building and Testing Applications*

Your team uses Visual Studio Code and IntelliJ IDEA. You want to make it easier for developers to build, test, and debug applications for Google Kubernetes Engine (GKE) from their existing IDEs.

Which tool should you use?

- [ ] A. Use Cloud Shell Editor to edit application code and Kubernetes configuration files in the browser.
- [ ] B. Use a Gemini Enterprise Agent Platform Workbench instance to process data and deploy machine learning models.
- [x] C. Install Cloud Code in VS Code and IntelliJ IDEA to develop and debug applications for GKE.
- [ ] D. Use the Cloud Shell terminal to manage Google Cloud infrastructure and applications from the command line.

### Explanation

**Correct Answer**

**C. Install Cloud Code in VS Code and IntelliJ IDEA to develop and debug applications for GKE.**

**Exam Reasoning Explanation**

The deciding requirement is integration with the team’s existing IDEs. Cloud Code provides a VS Code extension and an IntelliJ plugin that bring Kubernetes development workflows into both editors.

**Key Exam Clues**

  * **“Visual Studio Code and IntelliJ IDEA”** identifies the two environments the tool must support.

  * **“Build, test, and debug applications for GKE”** points to Kubernetes-aware development tooling.

  * **“From their existing IDEs”** makes local IDE integration the deciding factor.

**Why This Is Correct**

Cloud Code helps developers edit Kubernetes manifests, run and deploy applications to a Kubernetes cluster, and debug them from the IDE. The team can use the same workflow with GKE while keeping its existing editor choices.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** Cloud Shell Editor supports browser-based development and includes Cloud Code. Using the browser editor does not add the integration to the team’s existing VS Code and IntelliJ installations.

  * **Option B — Different Use Case.** Agent Platform Workbench provides Jupyter-based environments for data science and machine learning workflows. It does not supply the required GKE development integration for the two IDEs.

  * **Option D — Different Use Case.** Cloud Shell provides a browser-accessible terminal for commands such as `gcloud` and `kubectl`. The terminal alone does not provide in-IDE development and debugging.

**Exam Trap**

Cloud Shell Editor and Cloud Code overlap because the editor includes Cloud Code. Identify where the team wants to work. Here, both development environments are already in use.

**Foundation Concept**

Cloud Code is the IDE integration. Cloud Shell is the hosted command-line environment, and Cloud Shell Editor is its browser-based editor.

**Real-World Connection**

One developer uses VS Code and another uses IntelliJ IDEA. Both install Cloud Code and use the project’s Kubernetes manifests to run and debug the same service on a GKE development cluster.

**Memory Hook**

For GKE development inside VS Code or IntelliJ, think Cloud Code.

**30-Second Exam Takeaway**

When a question asks for Kubernetes development and debugging in an existing IDE, choose Cloud Code. Choose Cloud Shell for terminal-based administration or Cloud Shell Editor for a browser-based workspace.

**Official References**

  * [Google Cloud — Cloud Code extensions and supported IDEs ](https://docs.cloud.google.com/code/docs)

  * [Google Cloud — Cloud Shell and Cloud Shell Editor ](https://docs.cloud.google.com/shell/docs)

  * [Google Cloud — Introduction to Agent Platform Workbench ](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/introduction)

---

## Question 57

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

An HTTP Cloud Run function receives submissions through `POST` requests. Each request body contains a flat JSON object with numeric and text fields. As soon as the function successfully completes, many users must be able to include the new submission in concurrent, complex analytical queries.

How should you persist the submissions?

- [ ] A. Convert each JSON payload into a relational row and insert it into a regional Cloud SQL instance.
- [ ] B. Store each JSON payload directly as an entity in Firestore in Datastore mode.
- [x] C. Map each JSON payload to the destination table schema and stream the resulting row into BigQuery.
- [ ] D. Save each JSON payload as a separate Cloud Storage object whose name includes the request identifier.

### Explanation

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

---

## Question 58

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

A security audit finds that several applications on Google Kubernetes Engine (GKE) communicate in plaintext within the cluster. You need to encrypt service-to-service traffic quickly, minimize application code changes, and use a Google-supported solution.

What should you do?

- [ ] A. Apply Kubernetes NetworkPolicies to block traffic between application workloads.
- [ ] B. Define trusted IP ranges in each application and accept requests only from those ranges.
- [ ] C. Automate the issuance of Let’s Encrypt TLS certificates and configure each application to use its certificate.
- [x] D. Enable managed Cloud Service Mesh, inject sidecar proxies into the application workloads, and enforce strict mutual TLS.

### Explanation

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

---

## Question 59

*Domain 4: Integrating Applications with Google Cloud Services*

You have moved some applications to Google Cloud while others still run on-premises. A legacy monitoring platform in your data center monitors both environments, but notifications for urgent problems in the cloud applications arrive too late.

How should you improve cloud incident detection while continuing to use the existing monitoring platform during the migration?

- [x] A. Collect cloud logs and metrics with Cloud Logging and Cloud Monitoring. Evaluate alerting policies in Google Cloud and forward incident notifications to the existing platform.
- [ ] B. Replace the on-premises monitoring platform with Cloud Monitoring for all applications.
- [ ] C. Install the Ops Agent on the Compute Engine VMs and continue relying on the existing platform to detect incidents.
- [ ] D. Route some application traffic back on-premises and run an A/B test across the two environments.

### Explanation

**Correct Answer**

**A. Collect cloud logs and metrics with Cloud Logging and Cloud Monitoring. Evaluate alerting policies in Google Cloud and forward incident notifications to the existing platform.**

**Exam Reasoning Explanation**

Have Google Cloud evaluate the signals from the cloud workloads. When an alerting condition is met, Cloud Monitoring can send the incident notification to the existing platform, where responders already manage incidents.

**Key Exam Clues**

  * **“Both environments”** indicates a hybrid migration with an existing monitoring workflow.

  * **“Urgent problems in the cloud applications”** identifies where faster detection is needed.

  * **“Continuing to use the existing monitoring platform”** favors forwarding cloud-generated alerts to that platform.

**Why This Is Correct**

Use Cloud Monitoring alerting policies to evaluate application metrics or matching Cloud Logging entries. Configure a Pub/Sub notification channel and let an integration with the on-premises platform consume the notifications. Google Cloud detects the incident, and the existing platform receives it for response.

**Why the Other Options Are Not the Best Fit**

  * **Option B — Technically Possible but Not Best.** A platform replacement expands the migration to every monitored application and changes the existing response workflow. Cloud-side alerting can address the urgent problem during the transition.

  * **Option C — Technically Possible but Not Best.** The Ops Agent collects VM telemetry. Installing it alone leaves alert evaluation and notification delivery unchanged.

  * **Option D — Different Use Case.** An A/B test can compare application behavior across environments. Moving traffic does not improve how cloud incidents are detected or reported.

**Exam Trap**

Telemetry collection, alert evaluation, and notification delivery are separate steps. An agent can improve collection while the original alerting delay persists.

**Foundation Concept**

An alerting policy defines when to open an incident. A notification channel defines where to send the resulting notification.

**Real-World Connection**

A cloud checkout service exceeds its error-rate threshold. Cloud Monitoring opens an incident and publishes a notification to Pub/Sub. An on-premises integration consumes it and creates an incident in the team’s existing platform.

**Memory Hook**

Detect the incident in the cloud. Route it to the team’s existing workflow.

**30-Second Exam Takeaway**

During a hybrid migration, use Cloud Logging and Cloud Monitoring to detect cloud incidents. Forward the resulting notifications to the existing platform through a supported channel such as Pub/Sub.

**Official References**

  * [Google Cloud — Cloud Monitoring alerting overview ](https://docs.cloud.google.com/monitoring/alerts)

  * [Google Cloud — Configure notification channels, including Pub/Sub ](https://docs.cloud.google.com/monitoring/support/notification-options)

  * [Google Cloud — Legacy Monitoring agent end of support and Ops Agent replacement ](https://docs.cloud.google.com/stackdriver/docs/deprecations/legacy-agents)

---

## Question 60

*Domain 4: Integrating Applications with Google Cloud Services*

Your applications run on Compute Engine. One VM fails during startup, and its guest operating system does not finish booting.

Which two checks should you perform to diagnose the startup failure? **(Choose two.)**

- [ ] A. Check whether packets sent to or from the VM are being dropped.
- [ ] B. Try connecting to the VM over SSH with a different user account.
- [x] C. Check whether the VM’s boot disk has run out of free space.
- [ ] D. Review the VPC firewall rules and routes that apply to the VM.
- [x] E. Check the boot disk’s file system for corruption.

### Explanation

**Correct Answer**

**C. Check whether the VM’s boot disk has run out of free space.**

**E. Check the boot disk’s file system for corruption.**

**Exam Reasoning Explanation**

The guest OS fails during startup. A full boot disk can prevent startup processes from writing required files. A corrupted file system can prevent the OS from mounting its root partition. Both checks directly investigate the boot failure.

**Key Exam Clues**

  * **“Fails during startup”** points to evidence from the boot sequence.

  * **“Guest operating system does not finish booting”** distinguishes this from a VM that boots successfully and then becomes unreachable.

**Why This Is Correct**

**C** checks whether the OS has enough writable space to complete startup. **E** checks whether the boot file system is intact and readable. Compute Engine serial output can help distinguish these causes by showing disk-full messages or file-system errors emitted during startup.

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** Checking for dropped packets helps diagnose network reachability or performance. It does not determine why the guest OS stopped booting.

  * **Option B — Different Use Case.** Trying another SSH user tests account or credential problems once the VM can accept SSH connections.

  * **Option D — Different Use Case.** Firewall and route checks help when a running VM cannot send or receive traffic. They do not diagnose a full or corrupted boot disk.

**Exam Trap**

An SSH timeout can occur in both cases. Check serial output to determine whether the guest OS reached the point where it could start the SSH service.

**Foundation Concept**

Compute Engine serial output can contain firmware, bootloader, and kernel messages even when the guest OS has not finished starting. Those messages can direct you to disk capacity or file-system checks.

**Real-World Connection**

The serial output shows that a Linux VM cannot mount its root file system. The team snapshots the boot disk, creates a disk from that snapshot, and attaches the copy to a rescue VM for inspection.

**Memory Hook**

If the OS never boots, check disk space and file-system health.

**30-Second Exam Takeaway**

For a Compute Engine guest boot failure, inspect serial output and check the boot disk’s free space and file-system integrity. If the guest boots and remains unreachable, investigate SSH and networking.

**Official References**

  * [Google Cloud — Troubleshooting VM startup ](https://docs.cloud.google.com/compute/docs/troubleshooting/vm-startup)

  * [Google Cloud — Troubleshoot Linux Compute Engine boot issues ](https://docs.cloud.google.com/compute/docs/troubleshooting/troubleshooting-linux-boot-issues)

  * [Google Cloud — Troubleshooting SSH errors ](https://docs.cloud.google.com/compute/docs/troubleshooting/troubleshooting-ssh-errors)

  * [Google Cloud — Rescue an inaccessible VM ](https://docs.cloud.google.com/compute/docs/troubleshooting/rescue-vm)

---
