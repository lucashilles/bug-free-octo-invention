# Domain 4 — Integrating Applications with Google Cloud Services

119 questions. Answers are collapsed — try each question before expanding it.

## Quick-review: memory hooks

- **Alert where logs arrive; forward them for wider analysis.** *(Q1.1)*
- **Local file → bucket: use a storage copy command.** *(Q1.3)*
- **No matching process → process health; no data points → metric absence.** *(Q1.5)*
- **Private connectivity provides the path; credentials and privileges provide access.** *(Q1.7)*
- `**UNION**`**→ unique rows.**`**UNION ALL**`**→ all rows.** *(Q1.9)*
- Existing VM log files + no source changes → configure an agent to collect them. *(Q1.15)*
- 429 → slow down → retry with capped exponential backoff and jitter. *(Q1.16)*
- **Many small rows → fewer, fuller requests.** *(Q1.18)*
- Snapshot: inspect an occurrence. Logpoint: observe repeated occurrences. *(Q1.21)*
- Local file → agent receiver. Ingested entries → log sink. *(Q1.23)*
- Production health alerts with minimal development → Cloud Monitoring. *(Q1.26)*
- **Uptime checks measure reachability; alerting policies notify.** *(Q1.29)*
- **Ramp up new traffic; back off failed requests.** *(Q1.31)*
- **Filter request records, then count the matches.** *(Q1.40)*
- **Use**`**kubectl logs**`**within a cluster and**`**gcloud logging read**`**across the selected logging resources.** *(Q1.41)*
- Ops Agent collects. Metrics Explorer charts. *(Q1.42)*
- Query runtime → Cloud Monitoring. Request path → Cloud Trace. *(Q1.44)*
- Independent calls can share the wait. *(Q1.53)*
- Find where the code spends its time with a profile. *(Q1.54)*
- Job User starts the query. Data Viewer reads the data. *(Q1.55)*
- SSH unavailable? Read serial port 1. *(Q1.60)*
- Read, calculate, and write in one transaction. *(Q2.3)*
- `perfdiag` measures bucket performance. `-o` saves the JSON report. *(Q2.5)*
- Zipkin collects the spans. Cloud Trace shows where the request spent its time. *(Q2.7)*
- JSON at the source, a sink to BigQuery for SQL. *(Q2.20)*
- Increase the wait, randomize the timing, cap the attempts. *(Q2.21)*
- One subscription per processing group. Many workers can share it. *(Q2.22)*
- Local log files → Ops Agent file receiver → Cloud Logging. *(Q2.26)*
- For the proxy connection, think Cloud SQL Client. *(Q2.29)*
- The Pod gets a token through federation. Spanner checks the token’s identity against IAM. *(Q2.31)*
- Bake the application. Set the database connection at launch. *(Q2.33)*
- Internal-only VM calling a Google API? Enable Private Google Access on its subnet. *(Q2.37)*
- Image built, VM won’t boot? Read the serial output first. *(Q2.39)*
- Match the connector to the app’s region and the Redis instance’s authorized VPC. *(Q2.48)*
- The token identifies the caller. The Invoker role lets it call the function. *(Q2.50)*
- Derive metrics from logs. Compare and alert on both signals in Monitoring. *(Q2.51)*
- Keep the old version ready. Roll back by switching traffic. *(Q2.55)*
- Detect the incident in the cloud. Route it to the team’s existing workflow. *(Q2.59)*
- If the OS never boots, check disk space and file-system health. *(Q2.60)*
- List instances, scope child resources, and filter with `--filter`. *(Q3.7)*
- Deduplicate in the pipeline. Commit once at the sink. *(Q3.23)*
- Token issued. Object read denied. Check IAM. *(Q3.24)*
- Retry transient failures. Space out attempts. Make writes safe to repeat. *(Q3.25)*
- Native mode syncs mobile edits. `datastore.user` lets the backend write. *(Q3.26)*
- Boot stops before SSH? Use the interactive serial console. *(Q3.27)*
- Empty simulated folder = zero bytes plus a trailing slash. *(Q3.28)*
- One logging agent per node calls for a DaemonSet. *(Q3.30)*
- Increase surge to build faster. Keep unavailable at zero to preserve capacity. *(Q3.32)*
- Active tunnels add capacity. MTU controls packet size. *(Q3.37)*
- Logpoint for repeated observations. Snapshot for one execution. *(Q3.43)*
- One hostname, separate paths, stable contracts. *(Q3.45)*
- Use the Spanner Go client for gRPC, session reuse, and transaction retries. *(Q3.47)*
- The sink routes the logs. The subscription pushes them. *(Q3.48)*
- Link the accounts. Let GKE renew the tokens. *(Q3.49)*
- Read deployment facts from metadata. Serve them from memory. *(Q3.50)*
- Trace follows the request. Profiler finds the method. *(Q3.54)*
- Your user signs in. The service account deploys. *(Q3.56)*
- `GET` reads the metadata. `fields` trims the response. *(Q3.57)*
- The role defines what. The binding defines where. *(Q4.1)*
- `get-credentials` gets the address. Authorized networks govern who can reach it. *(Q4.2)*
- The app decides. The signed URL grants the read. *(Q4.3)*
- A CPU chart shows when. A CPU profile shows where in the code. *(Q4.6)*
- The trace ID finds the request. The sampled flag helps capture it. *(Q4.8)*
- CPU profile for computation. Heap profile for live allocations. Trace for request latency. *(Q4.18)*
- Same service, same window, HTTP 500 responses divided by all requests. *(Q4.32)*
- The limit sets the page size. The cursor remembers where to resume. *(Q4.35)*
- VPC egress provides the route. The database connector secures the connection. *(Q4.37)*
- Add a filtered sink to create a second copy. *(Q4.39)*
- Write JSON to standard output. Let GKE ship it. *(Q4.46)*
- Follow the trace. Find the slow span. *(Q4.48)*
- Threads set concurrency. Workers scale load. Egress sets source IPs. *(Q4.49)*
- Protect the bucket. Give the workload its own identity. Grant read access where the images live. *(Q4.50)*
- For cluster-specific updates, subscribe to cluster events. *(Q4.54)*
- Limit the page. Resume after the last result. *(Q4.56)*
- Package the C++ runtime yourself. Let Cloud Run operate the infrastructure. *(Q4.57)*
- Pull for throughput. Compare timestamps for freshness. *(Q5.7)*
- Average the containers. Alert on either boundary. *(Q5.8)*
- Trace request delays. Profile CPU and heap. *(Q5.10)*
- Order by symbol. Keep the newest timestamp. *(Q5.12)*
- Queue the request. Send the email. Acknowledge success. *(Q5.13)*
- Same batch, same stream, same offset. *(Q5.19)*
- Raise the confirmed quota. Spread out the retries. *(Q5.20)*
- Crash loop? Read the previous container’s logs. *(Q5.24)*
- Pass the tests. Sign the digest. Enforce at deploy time. *(Q5.25)*
- Cloud Run runs the app. IAP checks the user. *(Q5.26)*
- On 429, back off, add jitter, and cap retries. *(Q5.28)*
- App to `localhost`. Proxy to Cloud SQL. *(Q5.32)*
- Minimum keeps instances warm. Maximum sets the scale-out ceiling. *(Q5.33)*
- Follow one slow request. Find the span that held it up. *(Q5.39)*
- Workers transform images. Workflows coordinates them. Cloud Logging shows what happened. *(Q5.41)*
- Separate projects can share a private network. *(Q5.46)*
- The connector opens the connection. The driver runs SQL. *(Q5.58)*
- Idle service, zero instances. Python traceback, `stderr`. *(Q5.59)*
- One JSON object per log line makes application fields queryable. A bucket index speeds up frequent field queries. *(Q6.2)*
- Filter at the sink. Group by event time in SQL. *(Q6.3)*
- Cross-project Cloud SQL: enable the API in both projects and grant access in the instance project. *(Q6.22)*
- IAP reaches the VM. The proxy reaches private Cloud SQL. *(Q6.27)*
- One service, two revisions. Start small and shift back if needed. *(Q6.28)*
- Same account ID, same cart document, across devices. *(Q6.29)*
- VPC access gets Cloud Run to the network. Private Service Connect gets it to the database. *(Q6.32)*
- The network provides the path. `--private-ip` selects the address. *(Q6.36)*
- Use the resource type for **who wrote it** , the node label for **where it ran** , and the log ID for **which stream**. *(Q6.38)*
- The built-in connection has the 100-connection cap. The sidecar changes the connection path. *(Q6.39)*
- Metrics show when latency rises. Spans show where the time went. *(Q6.53)*
- The frontend certificate identifies the site to the browser. IAP checks who may enter. *(Q6.55)*
- Publish the work first. Acknowledge it after the provider accepts the send. *(Q6.56)*
- For one slow request across several services, follow its spans. *(Q6.62)*
- One JSON object per log line gives Logs Explorer fields to query. *(Q6.65)*
- Write to the standard streams. Cloud Run collects the logs. *(Q6.85)*
- Internal-only VM calling a Google API? Enable Private Google Access on its subnet. *(Q6.86)*
- Find where time accumulates with a profile. Check whether the code is computing or waiting. *(Q6.87)*
- A working connector still needs firewall permission to reach Redis. *(Q6.88)*
- One event stream, one shared pull subscription, many workers. *(Q6.91)*
- Get the token from metadata. Send it as a bearer token. *(Q6.92)*
- For a file in the user’s Drive, use the user’s token with `drive.file`. *(Q6.93)*
- Pub/Sub receives the votes. Dataflow counts by window. BigQuery keeps both. *(Q6.94)*
- Log the stack trace so Error Reporting can group the failure. *(Q6.99)*
- One log sink, one topic, one subscription per independent analysis. *(Q6.100)*
- One push endpoint, two writes, then acknowledge. *(Q6.105)*

## Questions

### Exam 1 · Q1

After moving your applications to Google Cloud, you continue using your existing monitoring platform. However, notifications arrive too late for incidents that require urgent attention.

Which approach should you take?

- A. Replace your existing monitoring platform completely with Google Cloud Observability.
- B. Deploy the Ops Agent on your Compute Engine virtual machines.
- C. Collect logs with Cloud Logging, generate alerts through Cloud Monitoring, and forward the logs to your existing platform.
- D. Return a portion of application traffic to your previous environment and conduct A/B testing across both environments.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Collect logs with Cloud Logging, generate alerts through Cloud Monitoring, and forward the logs to your existing platform.

**Correct Answer**

**C. Collect logs with Cloud Logging, generate alerts through Cloud Monitoring, and forward the logs to your existing platform.**

**Exam Reasoning Explanation**

The immediate problem is delayed notification. Configure alerting within Google Cloud so that critical notifications do not depend on logs first reaching and being processed by the external monitoring platform. Forwarding the logs preserves the existing platform’s broader monitoring and analysis workflows.

This directly addresses the reported issue without requiring a complete monitoring replacement.

**Key Exam Clues**

  * **“Continue using your existing monitoring platform”** — An integration approach preserves the established monitoring investment.

  * **“Notifications arrive too late”** — The corrective action must address alert generation and notification.

  * **“Incidents that require urgent attention”** — Critical events need an alerting path independent of downstream analysis.

**Why This Is Correct**

Cloud Logging collects log entries, and log-based alerting policies identify entries matching specified conditions. Cloud Monitoring manages the resulting alerts and sends notifications through configured channels.

Separately, a log sink can route entries to Pub/Sub for consumption by the existing monitoring platform. Native alerting therefore does not need to wait for that platform’s ingestion and processing. Actual notification timing still depends on collection, policy configuration, and delivery channels.

**Why the Other Options Are Not the Best Fit**

**Option A — Technically Possible but Not Best:** A complete replacement could provide suitable alerting, but it introduces a broad migration when native alerting can address the specific problem alongside the existing platform.

**Option B — Technically Possible but Not Best:** The Ops Agent collects VM telemetry. Installing it alone does not configure the alert conditions or notification channels needed to address delayed notifications. It can support the solution, but it is insufficient by itself.

**Option D — Different Use Case:** A/B testing can compare application behavior across environments. It does not establish a more responsive alerting path, and moving traffic back does not directly fix notification delays.

**Exam Trap**

**Collecting telemetry and generating actionable notifications are separate capabilities.** Installing an agent may improve data collection, but alerting policies and notification channels must also be configured.

**Foundation Concept**

An observability pipeline has distinct stages: collection, condition evaluation, notification, and downstream analysis. Critical alerting can operate within Google Cloud while the same logs continue to an external analysis platform.

**Real-World Connection**

A payment service writes a critical failure event to Cloud Logging. A matching log-based policy notifies the on-call team through Cloud Monitoring, while a Pub/Sub integration forwards the logs to the organization’s existing platform for investigation and reporting.

**Memory Hook**

**Alert where logs arrive; forward them for wider analysis.**

**30-Second Exam Takeaway**

When an existing external monitoring platform delivers notifications too slowly, add native Google Cloud alerting and retain log forwarding. Select an option that configures alerting, rather than only installing collectors or relocating workloads.

**Official References**

  * [**Cloud Logging — Monitor your logs**](https://docs.cloud.google.com/logging/docs/alerting/monitoring-logs) — Explains log-based policies, matching events, and Cloud Monitoring notifications. 

  * [**Cloud Logging — View logs routed to Pub/Sub**](https://docs.cloud.google.com/logging/docs/export/pubsub) — Documents forwarding logs to third-party platforms through Pub/Sub. 

  * [**Cloud Monitoring — Ops Agent overview**](https://docs.cloud.google.com/monitoring/agent/ops-agent) — Describes the agent’s telemetry collection role. 

  * [**Professional Cloud Developer — Official Exam Guide**](https://services.google.com/fh/files/misc/professional_cloud_developer_exam_guide_english.pdf) — Objective 4.3 covers troubleshooting and observability.

</details>

---

### Exam 1 · Q3

During a data migration, you need to transfer files from an on-premises virtual machine to a Cloud Storage bucket. A Hadoop cluster running on Managed Service for Apache Spark in Google Cloud will process these files after the upload.

Which command should you run?

- A. `gsutil cp [LOCAL_OBJECT] gs://[DESTINATION_BUCKET_NAME]/`
- B. `gcloud cp [LOCAL_OBJECT] gs://[DESTINATION_BUCKET_NAME]/`
- C. `hadoop fs cp [LOCAL_OBJECT] gs://[DESTINATION_BUCKET_NAME]/`
- D. `gcloud dataproc cp [LOCAL_OBJECT] gs://[DESTINATION_BUCKET_NAME]/`

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. `gsutil cp [LOCAL_OBJECT] gs://[DESTINATION_BUCKET_NAME]/`

**Correct Answer**

**A.**`**gsutil cp [LOCAL_OBJECT] gs://[DESTINATION_BUCKET_NAME]/**`

**Exam Reasoning Explanation**

The required operation is a copy from the VM’s local filesystem to Cloud Storage. Among the listed commands, `gsutil cp` provides valid syntax for that upload. The service that later processes the files does not determine which upload command to use.

**Key Exam Clues**

  * **“From an on-premises virtual machine”** — The source files reside on a local filesystem.

  * **“To a Cloud Storage bucket”** — The destination requires a storage upload operation.

  * **“Process these files after the upload”** — Hadoop is the downstream consumer; uploading and processing are separate operations.

**Why This Is Correct**

`gsutil cp` accepts a local file path as its source and a Cloud Storage URI as its destination. The command uploads the file as an object in the specified bucket. With appropriate permissions, the Hadoop workload can subsequently access that object through the Cloud Storage connector.

**Why the Other Options Are Not the Best Fit**

**Option B — Incorrect:** `gcloud cp` is not a valid top-level command. The corresponding Cloud Storage command is `gcloud storage cp`; the required `storage` command group is missing.

**Option C — Incorrect:** Hadoop filesystem operations require the leading hyphen: `hadoop fs -cp`, rather than `hadoop fs cp`. Hadoop can access Cloud Storage through a configured connector, but the command shown is syntactically invalid.

**Option D — Incorrect:** `gcloud dataproc` manages resources such as clusters and jobs. It does not provide the `cp` subcommand shown for uploading local files to a bucket.

**Exam Trap**

Google currently recommends `gcloud storage` commands for Cloud Storage operations. However, option B omits `storage`, so it is invalid. **A remains the valid answer among these choices.** For a new script, the recommended equivalent is:
    
          1. gcloud storage cp [LOCAL_OBJECT] gs://[DESTINATION_BUCKET_NAME]/

**Foundation Concept**

Choose a transfer command according to the source and destination. Cloud Storage holds objects, while the Cloud Storage connector allows Hadoop and Spark applications to access those objects using filesystem interfaces. Managed Service for Apache Spark is the current product name for the service formerly called Dataproc; executable command namespaces must still follow their documented syntax.

**Real-World Connection**

A migration engineer uploads exported transaction files from a data-center VM into a bucket. A managed Hadoop job then reads those objects through the connector, using its own authorized identity.

**Memory Hook**

**Local file → bucket: use a storage copy command.**

**30-Second Exam Takeaway**

Check the complete command syntax before choosing a familiar tool name. `gsutil cp` is valid here; the recommended modern equivalent is `gcloud storage cp`.

**Official References**

  * [**Google Cloud Storage — Transition from gsutil to gcloud storage**](https://docs.cloud.google.com/storage/docs/gsutil-transition-to-gcloud) — Documents the recommended CLI and the mapping between `gsutil cp` and `gcloud storage cp`. 

  * [**Apache Hadoop — FileSystem Shell**](https://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-common/FileSystemShell.html) — Documents `hadoop fs -cp` syntax and object-storage access. [Overview](https://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-common/FileSystemShell.html?utm_source=chatgpt.com)

  * [**Google Cloud CLI — gcloud dataproc**](https://docs.cloud.google.com/sdk/gcloud/reference/dataproc) — Lists the supported command groups for managing clusters and jobs. 

  * [**Managed Service for Apache Spark — Cloud Storage Connector**](https://docs.cloud.google.com/managed-spark/docs/concepts/connectors/cloud-storage) — Explains Hadoop and Spark access to bucket data and the required cluster identity permissions.

</details>

---

### Exam 1 · Q5

Your application runs as a Unix process on a Compute Engine VM that already has the legacy Cloud Monitoring agent installed. You need a notification when the application process has been absent for at least five consecutive minutes. You cannot modify the application to emit metrics or logs.

Which alert condition should you configure?

- A. An uptime-check condition.
- B. A process-health condition.
- C. A metric-absence condition.
- D. A metric-threshold condition.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. A process-health condition.

**Correct Answer**

**B. A process-health condition.**

**Exam Reasoning Explanation**

The requirement is to detect whether a particular operating-system process exists. Process-health monitoring counts processes matching the application’s command-line criteria without requiring application instrumentation.

Configure the matching process count to remain **below 1 for five minutes**.

**Key Exam Clues**

  * **“Runs as a Unix process”** — Monitor process presence on the VM.

  * **“Monitoring agent installed”** — Agent-collected process information is available without changing application code.

  * **“Five consecutive minutes”** — Configure a five-minute condition duration.

  * **“Cannot modify the application”** — Avoid solutions requiring application-generated heartbeats, metrics, or logs.

**Why This Is Correct**

A process-health policy identifies matching processes and evaluates their count. A count below 1 means no matching process is present.

Google’s documented example implements precisely this pattern: a process-selection filter, a threshold below 1, and a duration of `300s`. The condition therefore detects sustained process absence rather than a brief restart.

**Why the Other Options Are Not the Best Fit**

**Option A — Different Use Case:** Uptime checks test HTTP, HTTPS, or TCP endpoints. The scenario specifies an operating-system process and provides no endpoint whose response establishes that process’s presence.

**Option C — Different Use Case:** Metric absence detects missing data points from a monitored time series. It is not equivalent to a reported process count of zero. Process-health monitoring directly expresses the required test.

**Option D — Technically Possible but Not Best:** A threshold on an appropriate process count can implement this check. Indeed, the Monitoring API represents the documented process-health example using `conditionThreshold`. B is the more specific answer identifying the process-monitoring capability; D names its general implementation mechanism.

**Exam Trap**

**A missing process is different from missing monitoring data.** Choose process health for process presence.

Also, do not claim that process-health policies and threshold conditions are unrelated: process-health evaluation can use a threshold internally.

**Foundation Concept**

Agent-based process monitoring observes the operating system independently of the application. It can establish that a process exists, but process presence alone does not prove that the application is functioning correctly.

The legacy Monitoring agent has reached end of support, although existing installations continue reporting. Google recommends the Ops Agent for new deployments.

**Real-World Connection**

An operations team monitors an unmodifiable background worker by matching its command line. It configures a process count below 1 for five minutes, allowing brief restarts while notifying the team about a sustained outage.

**Memory Hook**

**No matching process → process health; no data points → metric absence.**

**30-Second Exam Takeaway**

For an unmodifiable Unix application with agent-based monitoring, choose process health. Match the application process and configure a count below 1 for `300s`.

**Official References**

  * [**Cloud Monitoring — Sample policies in JSON**](https://docs.cloud.google.com/monitoring/alerts/policies-in-json) — Includes a process-health example using a process count below 1 for five minutes and explains its threshold implementation. 

  * [**Cloud Monitoring — Create metric-absence alerting policies**](https://docs.cloud.google.com/monitoring/alerts/metric-absence) — Defines absence as missing time-series data. 

  * [**Cloud Monitoring — Synthetic monitoring overview**](https://docs.cloud.google.com/monitoring/uptime-checks/introduction) — Describes the endpoint-oriented behavior of uptime checks. 

  * [**Google Cloud Observability — Legacy agents end of support**](https://docs.cloud.google.com/stackdriver/docs/deprecations/legacy-agents) — Documents continued reporting by existing installations and supported migration alternatives.

</details>

---

### Exam 1 · Q7

You plan to move an existing MySQL database to Cloud SQL for MySQL. Applications running on Compute Engine VMs will connect to the migrated database. You need to provide connectivity without adding the VMs’ IP addresses to an allowlist.

Which configuration should you choose?

- A. Configure the Cloud SQL instance to use a private IP address.
- B. Authorize an entire Google Cloud project for database access, then place the Compute Engine VMs in that project.
- C. Define a Cloud SQL role permitting external database connections and assign that role to the Compute Engine VMs.
- D. Deploy Cloud SQL in one project and the Compute Engine VMs in another, then establish a VPN between their networks for internal database access.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Configure the Cloud SQL instance to use a private IP address.

**Correct Answer**

**A. Configure the Cloud SQL instance to use a private IP address.**

**Exam Reasoning Explanation**

The requirement concerns network connectivity without maintaining individual VM IP allowlist entries. Private IP connectivity provides an appropriate path between the application VMs and Cloud SQL.

Among the choices, A directly selects this capability. Project membership and database roles do not replace network configuration, while introducing separate projects and a VPN adds unnecessary complexity.

**Key Exam Clues**

  * **“Cloud SQL for MySQL”** — Use the managed service’s supported connection mechanisms.

  * **“Applications running on Compute Engine VMs”** — The clients can connect through appropriately configured private networking.

  * **“Without adding the VMs’ IP addresses to an allowlist”** — Avoid direct public-IP access that depends on authorized network entries.

**Why This Is Correct**

Cloud SQL supports private connectivity through Private Service Connect or private services access.

For private services access, connections originating from RFC 1918 address ranges are automatically authorized at the network level. Individual VM addresses therefore do not need authorized-network entries. The private connection must still be configured correctly, and applications must authenticate to MySQL.

**Why the Other Options Are Not the Best Fit**

**Option B — Incorrect:** Cloud SQL authorized networks contain client IP addresses or address ranges, not Google Cloud project identifiers. Placing VMs in a particular project does not automatically authorize their database connections.

**Option C — Incorrect:** Database roles govern database-user privileges; they do not establish network reachability. Assigning the described role to VMs does not configure a supported Cloud SQL connection path.

**Option D — Technically Possible but Not Best:** A VPN can support a broader cross-network design when combined with the necessary Cloud SQL private connectivity and routing. However, separate projects and a VPN alone do not configure the database’s private endpoint. The scenario does not require this additional topology.

**Exam Trap**

**Private IP does not mean every client can connect automatically.** The VMs need a valid private network path and database credentials. Also, direct private-services-access connections from non-RFC 1918 source addresses require authorized-network configuration or an appropriate alternative such as the Cloud SQL Auth Proxy.

**Foundation Concept**

Separate three requirements: **network reachability** , **authentication** , and **database privileges**. Private connectivity addresses reachability; it does not grant permission to read or modify database data.

**Real-World Connection**

An application team configures private services access between its VPC and Cloud SQL. Application VMs using RFC 1918 addresses connect to the database’s private endpoint, authenticating with dedicated database accounts without maintaining per-VM authorized-network entries.

**Memory Hook**

**Private connectivity provides the path; credentials and privileges provide access.**

**30-Second Exam Takeaway**

For Compute Engine applications accessing Cloud SQL without individual IP allowlisting, choose private IP connectivity among these options. Verify the private networking prerequisites and keep database authentication separate.

**Official References**

  * [**Cloud SQL for MySQL — Private IP configuration options**](https://docs.cloud.google.com/sql/docs/mysql/private-ip) — Describes Private Service Connect and private services access. 

  * [**Cloud SQL for MySQL — Overview of private services access**](https://docs.cloud.google.com/sql/docs/mysql/about-private-services-access) — Explains private networking, automatic authorization for RFC 1918 sources, and multiple-VPC considerations. 

  * [**Cloud SQL for MySQL — Authorize with authorized networks**](https://docs.cloud.google.com/sql/docs/mysql/authorize-networks) — Documents IP-based authorization and non-RFC 1918 requirements. 

  * [**Cloud SQL for MySQL — About access control**](https://docs.cloud.google.com/sql/docs/mysql/instance-access-control) — Distinguishes instance access from database-user access.

</details>

---

### Exam 1 · Q9

Two tables in an ANSI-SQL-compliant database have identical column structures. You need to quickly combine their rows into one result set while eliminating duplicate rows.

Which approach should you use?

- A. Combine the tables using the SQL `JOIN` operator.
- B. Combine the tables through nested SQL `WITH` clauses.
- C. Combine the tables using the SQL `UNION` operator.
- D. Combine the tables using the SQL `UNION ALL` operator.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Combine the tables using the SQL `UNION` operator.

**Correct Answer**

**C. Combine the tables using the SQL**`**UNION**`**operator.**

**Exam Reasoning Explanation**

The operation must combine rows from both tables and remove duplicates. `UNION` performs both tasks. The identical column structures make the two query results compatible for this set operation.

**Key Exam Clues**

  * **“Identical column structures”** — The queries can return corresponding columns with compatible data types.

  * **“Combine their rows”** — Requires a set operation rather than matching related records.

  * **“Eliminating duplicate rows”** — Select `UNION` rather than `UNION ALL`.

**Why This Is Correct**

`UNION` combines two query results and removes duplicate rows, including duplicates originating within either input.
    
          1. SELECT * FROM table_a
      2. UNION
      3. SELECT * FROM table_b;

The queries must return the same number of columns, with compatible data types in corresponding positions.

**Why the Other Options Are Not the Best Fit**

**Option A — Different Use Case:** `JOIN` constructs rows from combinations of records in the inputs according to the join type and condition. It does not directly perform the required combination of distinct rows.

**Option B — Different Use Case:** `WITH` defines common table expressions to organize a query. Nesting these expressions does not itself combine their rows or remove duplicates.

**Option D — Violates Requirement:** `UNION ALL` combines the rows but retains duplicates. It therefore fails the explicit duplicate-removal requirement.

**Exam Trap**

`UNION ALL` skips duplicate elimination, which can reduce processing work. However, preserving duplicates does not satisfy this question’s requirements.

**Foundation Concept**

Duplicate elimination compares the **entire selected row** , not just a key column. Also, `UNION` produces a query result; persisting that result requires a separate table-creation or insertion operation.

**Real-World Connection**

Two regional systems export records with identical schemas. An analyst combines their exports using `UNION` so that exact duplicate records appear only once in the consolidated result.

**Memory Hook**

`**UNION**`**→ unique rows.**`**UNION ALL**`**→ all rows.**

**30-Second Exam Takeaway**

When compatible query results must be combined without duplicate rows, choose `UNION`. Distinguish combining result sets from joining related records.

**Official References**

  * [**PostgreSQL — Combining Queries: UNION, INTERSECT, EXCEPT**](https://www.postgresql.org/docs/current/queries-union.html) — Documents duplicate elimination, `UNION ALL`, and column compatibility. 

  * [**PostgreSQL — WITH Queries**](https://www.postgresql.org/docs/current/queries-with.html) — Explains common table expressions and their query-organization role. 

  * [**PostgreSQL — Table Expressions**](https://www.postgresql.org/docs/current/queries-table-expressions.html) — Describes how joins construct results from input tables.

</details>

---

### Exam 1 · Q15

An application running on a Compute Engine VM writes its logs to local files. You need to make these logs available in Cloud Logging without modifying the application’s source code.

Which approach should you use?

- A. Install the Ops Agent on the VM and configure it to collect and forward the application’s log files.
- B. Integrate a Cloud Logging client library into the application to send log entries directly.
- C. Set the application’s log directory in the VM’s metadata to enable log forwarding.
- D. Configure the application to write under `/var/log` so that Cloud Logging automatically receives its logs.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Install the Ops Agent on the VM and configure it to collect and forward the application’s log files.

**Correct Answer**

**A. Install the Ops Agent on the VM and configure it to collect and forward the application’s log files.**

**Exam Reasoning Explanation**

The application already produces logs on disk. An agent can read those files and forward their entries to Cloud Logging independently of the application. This satisfies the requirement to collect existing logs without changing source code.

**Key Exam Clues**

  * **“Compute Engine VM”** — supports installing a host-level telemetry collector.

  * **“Writes its logs to local files”** — calls for file-based log collection.

  * **“Without modifying … source code”** — favors external collection over application instrumentation.

**Why This Is Correct**

The Ops Agent supports a logging receiver with `type: files`. Its `include_paths` setting identifies the files to collect, and a logging pipeline connects that receiver to Cloud Logging.

After configuring and restarting the agent, it tails the specified files and forwards log entries. The application continues using its existing logging implementation.

**Why the Other Options Are Not the Best Fit**

**Option B — Different Use Case.** Client libraries support application-side logging through the Cloud Logging API. They do not automatically collect existing disk files. Adopting direct API logging introduces application integration, while an agent directly addresses this requirement.

**Option C — Incorrect.** Adding a directory path to VM metadata alone does not enable file collection. The agent’s logging configuration specifies which files to collect. Custom automation could consume metadata, but metadata itself is not a log forwarder.

**Option D — Incorrect.** Writing to `/var/log` does not automatically export arbitrary application logs. The Ops Agent’s default Linux configuration collects selected system files, such as `/var/log/syslog` and `/var/log/messages`; custom application files require an appropriate receiver configuration.

**Exam Trap**

A conventional log directory is not an automatic Cloud Logging integration.

The terminology has also changed: Stackdriver Logging is now **Cloud Logging**. For this deployment, use the **Ops Agent** ; the legacy Logging agent reached end of support on September 28, 2026.

**Foundation Concept**

Agent-based logging separates **log generation** from **log transport**. The application writes locally, and the agent handles collection and delivery to the centralized logging service.

**Real-World Connection**

A legacy application writes to `/opt/orders/logs/application.log`. Operations configures an Ops Agent file receiver for that path and adds it to a logging pipeline, making the logs centrally available without rebuilding the application.

**Memory Hook**

Existing VM log files + no source changes → configure an agent to collect them.

**30-Second Exam Takeaway**

For application logs already written to Compute Engine disks, install and configure the Ops Agent. Neither VM metadata nor the `/var/log` directory automatically forwards arbitrary files.

**Official References**

  * [Configure the Ops Agent](https://docs.cloud.google.com/monitoring/agent/ops-agent/configuration) — Documents file receivers, `include_paths`, pipelines, and default system-log collection. 

  * [Ops Agent overview](https://docs.cloud.google.com/logging/docs/agent/ops-agent) — Describes the primary telemetry collection agent for Compute Engine. 

  * [Cloud Logging client libraries](https://docs.cloud.google.com/logging/docs/reference/libraries) — Explains application-side API integration and agent-based collection. 

  * [Legacy agents end of support](https://docs.cloud.google.com/stackdriver/docs/deprecations/legacy-agents) — Confirms the support deadline and recommended alternatives.

</details>

---

### Exam 1 · Q16

An image-processing service retrieves images from Cloud Storage and overlays text on them. During seasonal traffic peaks, some retrieval requests receive HTTP `429 Too Many Requests` responses.

How should the service handle these failures?

- A. Configure `Cache-Control` metadata on the stored objects.
- B. Submit a quota increase request through the Google Cloud console.
- C. Retry failed requests using truncated exponential backoff.
- D. Switch the bucket’s storage class to Multi-Regional.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Retry failed requests using truncated exponential backoff.

**Correct Answer**

**C. Retry failed requests using truncated exponential backoff.**

**Exam Reasoning Explanation**

HTTP `429` indicates that requests are being throttled. Retrying with progressively longer delays reduces additional pressure while allowing the operation another opportunity to succeed.

**Key Exam Clues**

  * **“HTTP 429”** — Cloud Storage documents this as a retryable response.

  * **“Seasonal traffic peaks”** — suggests increased request pressure.

  * **“Retrieval requests”** — reads are idempotent and suitable for retrying.

**Why This Is Correct**

Truncated exponential backoff increases the delay between unsuccessful attempts up to a configured maximum delay. Add random jitter so that concurrent clients do not retry simultaneously.

Also configure a maximum retry duration or attempt count. This prevents indefinite retries when the underlying condition persists. Where available, configure the Cloud Storage client library’s built-in retry mechanism.

**Why the Other Options Are Not the Best Fit**

**Option A — Technically Possible but Not Best.** Appropriate `Cache-Control` metadata can enable caching and reduce repeated reads when the client or cache supports it. However, it does not handle a request that has already failed or guarantee that these requests will use a cache.

**Option B — Technically Possible but Not Best.** A quota increase can help when diagnostics identify an exhausted adjustable quota, such as bandwidth. However, a `429` response alone does not establish that an adjustable quota is the cause. Retry handling remains necessary.

**Option D — Outdated.** Multi-Regional is a legacy storage class. Current deployments generally use Standard storage with the appropriate bucket location. Changing storage class does not implement the required handling for throttled requests.

**Exam Trap**

Do not assume every `429` requires a quota increase. Temporary throttling can also occur while Cloud Storage redistributes load following a rapid increase in requests.

**Foundation Concept**

A retry policy combines a **retryable error** , an **operation safe to repeat** , and **controlled timing**. “Truncated” caps the backoff delay; a separate retry budget limits how long attempts continue.

**Real-World Connection**

During a holiday promotion, image workers encounter throttled downloads. Their storage client waits with increasing, randomized delays before retrying, then continues text rendering after the image is successfully retrieved.

**Memory Hook**

429 → slow down → retry with capped exponential backoff and jitter.

**30-Second Exam Takeaway**

For Cloud Storage throttling, choose truncated exponential backoff. Investigate persistent capacity or quota problems separately; retries do not guarantee recovery from a sustained limit.

**Official References**

  * [Cloud Storage — Retry strategy](https://docs.cloud.google.com/storage/docs/retry-strategy): Documents retryable errors, exponential backoff, jitter, idempotency, and retry limits. 

  * [Cloud Storage — Quotas and limits](https://docs.cloud.google.com/storage/quotas): Distinguishes adjustable quotas from limits and explains bandwidth-related throttling. 

  * [Cloud Storage — Caching](https://docs.cloud.google.com/storage/docs/caching): Explains how `Cache-Control` metadata influences caching. 

  * [Cloud Storage — Storage classes](https://docs.cloud.google.com/storage/docs/storage-classes): Identifies Multi-Regional as a legacy class and recommends Standard storage for new usage.

</details>

---

### Exam 1 · Q18

A teammate asks you to review the following Java implementation, which is intended to efficiently insert a large number of small rows into a BigQuery table:
    
          1. BigQuery service = BigQueryOptions.newBuilder().build().getService();
      2.  
      3. public void writeToBigQuery(Collection<Map<String, String>> rows) {
      4.     for (Map<String, String> row : rows) {
      5.         InsertAllRequest insertRequest = InsertAllRequest.newBuilder(
      6.             "datasetId", "tableId",
      7.             InsertAllRequest.RowToInsert.of(row)).build();
      8.  
      9.         service.insertAll(insertRequest);
      10.     }
      11. }

Which improvement should you recommend?

- A. Include several rows in each insert request.
- B. Create multiple threads to execute the inserts concurrently.
- C. Write each row to a Cloud Storage object, then load the objects into BigQuery.
- D. Write each row to a Cloud Storage object concurrently, then load the objects into BigQuery.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Include several rows in each insert request.

**Correct Answer**

**A. Include several rows in each insert request.**

**Exam Reasoning Explanation**

The loop creates and sends a separate request for every row. For many small rows, this repeatedly incurs request-processing and network overhead.

Batching multiple rows into each request reduces the number of calls needed to ingest the same data.

**Key Exam Clues**

  * **“A large number of small rows”** — Multiple records can share a request.

  * `**service.insertAll(insertRequest)**`**inside the loop** — Each iteration sends another request.

  * **One**`**RowToInsert**`**per request** — The implementation does not use the API’s multirow capability.

**Why This Is Correct**

`InsertAllRequest.Builder` supports adding multiple rows using `addRow()` or supplying a collection through `setRows()`.

Build a request containing a bounded batch, then call `service.insertAll()` once for that batch. Select batch sizes that respect request limits and perform well with representative data rather than placing an arbitrarily large collection into one request.

**Why the Other Options Are Not the Best Fit**

**Option B — Technically Possible but Not Best:** Concurrent requests can improve throughput, but this change retains one request per row. It does not eliminate the repeated overhead identified in the code. Controlled concurrency can complement batching later.

**Option C — Technically Possible but Not Best:** Loading data from Cloud Storage is supported, but creating an object for every small row introduces additional storage operations. A file-based loading design should consolidate records into appropriately sized files.

**Option D — Technically Possible but Not Best:** Parallel object creation overlaps operations but retains the inefficient object-per-row approach and adds concurrency management. Batching directly addresses the existing implementation.

**Exam Trap**

**Concurrency overlaps requests; batching reduces their number.** More threads are not automatically the best first response to inefficient request granularity.

Cloud Storage loading can be appropriate for bulk ingestion, but the options propose writing individual rows as objects.

**Foundation Concept**

Network operations have overhead beyond the payload itself. Batching distributes that overhead across multiple records, balancing throughput against buffering delay and request size.

Also inspect row-level insertion errors: a successful request can still contain failed rows.

**Real-World Connection**

An ingestion service groups 1,000 small records into ten batches of 100 records, replacing 1,000 individual calls with ten calls, provided each batch fits the applicable limits.

**Memory Hook**

**Many small rows → fewer, fuller requests.**

**30-Second Exam Takeaway**

When an insert loop sends one request per small row, choose multirow batching. Tune batch size before adding concurrency, and handle row-level failures.

**Official References**

  * [**BigQuery Java — InsertAllRequest.Builder**](https://docs.cloud.google.com/java/docs/reference/google-cloud-bigquery/latest/com.google.cloud.bigquery.InsertAllRequest.Builder) — Documents methods for adding multiple rows. 

  * [**BigQuery — Storage Write API (REST)**](https://docs.cloud.google.com/bigquery/docs/write-api-rest) — Shows multiple rows in one RPC and handling insertion errors. 

  * [**BigQuery — Quotas and limits**](https://docs.cloud.google.com/bigquery/quotas) — Explains request limits and batching performance trade-offs. 

  * [**BigQuery — Batch load data**](https://docs.cloud.google.com/bigquery/docs/batch-loading-data) — Describes file-based ingestion from Cloud Storage.

</details>

---

### Exam 1 · Q21

In a historical deployment using App Engine standard environment and Cloud Debugger, a newly released API produces unexpected results during testing. You need to observe its code-level behavior across repeated executions without redeploying the application.

Which diagnostic capability was designed for this requirement?

- A. Cloud Trace.
- B. Cloud Monitoring.
- C. Cloud Debugger snapshots.
- D. Cloud Debugger logpoints.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Cloud Debugger logpoints.

**Correct Answer**

**D. Cloud Debugger logpoints.**

This is the historical answer. The managed Cloud Debugger service is no longer available.

**Exam Reasoning Explanation**

The requirement is to collect repeated observations from application code without deploying additional logging statements. Logpoints historically provided this capability by dynamically adding diagnostic logging to a running application.

**Key Exam Clues**

  * **“Across repeated executions”** — calls for a sequence of observations over time.

  * **“Code-level behavior”** — requires visibility into execution and runtime values.

  * **“Without redeploying”** — points to dynamically configured diagnostics.

**Why This Is Correct**

In a supported, debugger-enabled application, logpoints could generate messages when execution reached a selected source-code location. Messages could include evaluated runtime expressions.

This allowed developers to investigate changing values and execution paths without rebuilding, restarting, or redeploying the application.

**Why the Other Options Are Not the Best Fit**

**Option A — Different Use Case.** Cloud Trace tracks request execution, latency, and performance bottlenecks. It does not provide the historical logpoint capability of dynamically adding diagnostic messages at arbitrary code locations.

**Option B — Different Use Case.** Cloud Monitoring analyzes metrics, health, and performance trends. Monitoring an application over time is useful, but does not itself reveal arbitrary local variables or dynamically instrument a selected code statement.

**Option C — Different Use Case.** Snapshots captured application state, including stack traces and variable values, at a particular execution point. They were useful for inspecting an individual occurrence; logpoints were the better fit for repeated diagnostic messages.

**Exam Trap**

“Without redeploying” applied historically to both snapshots and logpoints. **Repeated observations over time** distinguishes logpoints.

Cloud Debugger shut down on **May 31, 2023**. Its open-source Snapshot Debugger alternative was also archived and is not receiving fixes or security patches. This item therefore requires historical framing.

**Foundation Concept**

A snapshot captures state at one execution point. A logpoint produces diagnostic messages as execution reaches that location repeatedly. Metrics and traces answer broader health and request-performance questions.

**Real-World Connection**

Historically, an engineer investigating an incorrect API response could place a conditional logpoint near a decision branch, record relevant values across requests, and compare successful and failing executions.

**Memory Hook**

Snapshot: inspect an occurrence. Logpoint: observe repeated occurrences.

**30-Second Exam Takeaway**

For historical Stackdriver questions, dynamic diagnostic logging without redeployment points to **logpoints**. Do not treat Cloud Debugger as a currently available managed service.

**Official References**

  * [Google Cloud — Historical logpoints and snapshots](https://cloud.google.com/blog/products/gcp/stackdriver-debugger-add-application-logs-on-the-fly-with-no-restarts): Describes dynamic logging without redeployment and snapshot inspection.

  * [Google Cloud — Cloud Debugger deprecation](https://docs.cloud.google.com/stackdriver/docs/deprecations/debugger-deprecation): Confirms the shutdown and archived status of Snapshot Debugger. 

  * [Cloud Trace overview](https://docs.cloud.google.com/trace/docs/overview): Explains request tracing and latency analysis. 

  * [Cloud Monitoring overview](https://docs.cloud.google.com/monitoring/docs/monitoring-overview): Explains metrics, dashboards, health monitoring, and alerting.

</details>

---

### Exam 1 · Q23

You have installed the Ops Agent on a Compute Engine VM to send an application’s local log file to Cloud Logging.

Which action should you take first after installation?

- A. Enable the Error Reporting API for the project.
- B. Allow the VM full access to all Cloud APIs.
- C. Configure a custom file receiver for the application’s log file.
- D. Create a Cloud Logging sink with a filter matching the application’s log entries.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Configure a custom file receiver for the application’s log file.

**Correct Answer**

**C. Configure a custom file receiver for the application’s log file.**

**Exam Reasoning Explanation**

Installing the agent does not automatically identify every application log file. The next relevant step is to configure collection of the specific file. Error analysis, API access settings, and downstream routing do not identify that local source.

**Key Exam Clues**

  * **“Application’s local log file”** — requires file-based collection.

  * **“Installed the Ops Agent”** — installation is complete; collection configuration is next.

  * **“Send … to Cloud Logging”** — concerns ingestion, rather than exporting already-ingested entries.

**Why This Is Correct**

Configure a logging receiver with `type: files` and specify the application’s log path in `include_paths`. Reference that receiver in a logging pipeline.

For Linux, place the configuration in `/etc/google-cloud-ops-agent/config.yaml`, then restart the agent to apply it. The receiver tails the configured file and forwards entries to Cloud Logging.

**Why the Other Options Are Not the Best Fit**

**Option A — Different Use Case.** Error Reporting aggregates application crashes and runtime exceptions. Enabling its API does not configure the agent to read a local file and is not required for ordinary log collection.

**Option B — Technically Possible but Not Best.** The `cloud-platform` access scope can be appropriate when paired with limited IAM roles. However, it does not configure a log source or automatically grant all IAM permissions. The agent needs suitable write authorization, but the question provides no evidence of an authorization failure.

**Option D — Different Use Case.** A sink routes log entries after they reach Cloud Logging. Its filter selects ingested entries; it cannot discover or read files on the VM.

**Exam Trap**

Do not confuse **collecting a local file** with **routing its entries after ingestion**. A receiver performs collection; a sink performs routing.

The legacy Stackdriver Logging agent reached end of support on September 28, 2026. The Ops Agent provides the current supported approach for this collection requirement.

**Foundation Concept**

Collection configuration identifies the data source. Authorization permits delivery to Cloud Logging. Sinks select destinations, while tools such as Error Reporting analyze appropriate ingested records.

**Real-World Connection**

A payments application writes to `/opt/payments/logs/service.log`. Operations adds that path to an Ops Agent file receiver, connects it to a logging pipeline, and restarts the agent without changing the application.

**Memory Hook**

Local file → agent receiver. Ingested entries → log sink.

**30-Second Exam Takeaway**

After installing an agent, configure the application’s custom log source. Permissions and API availability remain prerequisites, but neither replaces file-collection configuration.

**Official References**

  * [Configure the Ops Agent](https://docs.cloud.google.com/monitoring/agent/ops-agent/configuration): Documents file receivers, `include_paths`, pipelines, and configuration changes. 

  * [Authorize the Ops Agent](https://docs.cloud.google.com/logging/docs/agent/ops-agent/authorization): Explains service-account permissions and VM access scopes. 

  * [Cloud Logging — Route log entries](https://docs.cloud.google.com/logging/docs/routing/overview): Explains sinks and filtering after ingestion. 

  * [Error Reporting — Compute Engine setup](https://docs.cloud.google.com/error-reporting/docs/setup/compute-engine): Distinguishes error reporting from log collection and confirms the legacy agent’s support status.

</details>

---

### Exam 1 · Q26

You need to alert on-call engineers when a production service experiences degraded performance. You want to implement this capability with minimal custom development.

Which approach should you choose?

- A. Use Cloud Run functions to monitor resources and generate alerts.
- B. Use Pub/Sub to monitor resources and generate alerts.
- C. Use Error Reporting to capture errors and generate alerts.
- D. Use Cloud Monitoring to monitor resources and generate alerts.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Use Cloud Monitoring to monitor resources and generate alerts.

**Correct Answer**

**D. Use Cloud Monitoring to monitor resources and generate alerts.**

**Exam Reasoning Explanation**

Cloud Monitoring provides managed metric collection, alert-condition evaluation, and notification integrations. Configuring an alerting policy and notification channels directly addresses the requirement with less development than building a custom monitoring workflow.

**Key Exam Clues**

  * **“Production service … degraded performance”** — calls for monitoring service-health signals.

  * **“On-call engineers”** — requires configured notification channels.

  * **“Minimal custom development”** — favors built-in monitoring and alerting capabilities.

**Why This Is Correct**

Create an alerting policy using appropriate service or resource metrics, define the degradation condition, and attach notification channels for the on-call team.

Cloud Monitoring supports channels such as email, Slack, and PagerDuty. Many Google Cloud services already publish metrics, reducing the instrumentation needed; application-specific signals may require additional telemetry.

**Why the Other Options Are Not the Best Fit**

**Option A — Technically Possible but Not Best.** Cloud Run functions can execute custom monitoring and notification code. However, you would need to develop and maintain the detection logic and integrations, increasing development effort.

**Option B — Different Use Case.** Pub/Sub transports messages between producers and consumers. It can carry notifications generated by Cloud Monitoring, but does not independently measure resource health or evaluate degradation conditions.

**Option C — Technically Possible but Not Best.** Error Reporting can notify teams about new errors and resolved errors that recur. It is useful when degradation produces reported errors, but performance problems—such as increased latency—can occur without a new error group.

**Exam Trap**

The presence of notification support does not make every service a general monitoring solution. Error Reporting focuses on error events; Cloud Monitoring can evaluate broader service-health and performance signals.

**Foundation Concept**

An alerting policy connects a measurable health signal to a condition requiring action. Notification channels determine how the resulting alert reaches responders.

**Real-World Connection**

A team configures an alerting policy for sustained checkout latency above its acceptable threshold and connects it to PagerDuty. Cloud Monitoring evaluates the metric and sends notifications without a custom polling function.

**Memory Hook**

Production health alerts with minimal development → Cloud Monitoring.

**30-Second Exam Takeaway**

Choose Cloud Monitoring for managed detection of production degradation and on-call notifications. Configure both the alert condition and its notification channels.

**Official References**

  * [Cloud Monitoring overview](https://docs.cloud.google.com/monitoring/docs/monitoring-overview): Describes metric collection, alerting, and notification integrations. 

  * [Cloud Run functions overview](https://docs.cloud.google.com/run/docs/functions/overview): Explains deploying and executing custom function code. 

  * [Pub/Sub overview](https://docs.cloud.google.com/pubsub/docs/overview): Defines its asynchronous messaging role. 

  * [Error Reporting — Notifications](https://docs.cloud.google.com/error-reporting/docs/notifications): Documents notifications for new errors and recurring resolved errors.

</details>

---

### Exam 1 · Q29

A production application runs on Compute Engine virtual machines managed by a managed instance group. An HTTP(S) load balancer distributes requests across these instances. Users report that they cannot reach the application.

Which monitoring technique should you implement to receive alerts when the application becomes unavailable?

- A. Execute application smoke tests.
- B. Configure Cloud Monitoring uptime checks.
- C. Configure Cloud Load Balancing health checks.
- D. Configure managed instance group health checks.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Configure Cloud Monitoring uptime checks.

**Correct Answer**

**B. Configure Cloud Monitoring uptime checks.**

**Exam Reasoning Explanation**

The decisive requirement is to detect application unavailability and notify operators. An uptime check can periodically request the application’s URL through the load balancer. An associated alerting policy evaluates failures and sends notifications.

Checking the endpoint used by clients provides a more direct availability signal than checking individual backend instances alone.

**Key Exam Clues**

  * **“Users … cannot reach the application”** points to monitoring the application endpoint.

  * **“Receive alerts”** requires an alerting policy and notification channel.

  * **“HTTP(S) load balancer”** identifies the entry point through which the application should be checked.

**Why This Is Correct**

Cloud Monitoring uptime checks support HTTP and HTTPS requests, response-code validation, timeouts, and optional response-content matching.

Configure the check against the application’s hostname and relevant path. Then attach an alerting policy and notification channel. For an internet-facing application, public uptime checks can send requests from multiple geographic locations.

The uptime check measures availability; the alerting policy determines when failures warrant notification.

**Why the Other Options Are Not the Best Fit**

**Option A — Technically Possible but Not Best:** Smoke tests verify basic application functionality and are useful after deployment. Scheduling them and adding alerting could provide monitoring, but smoke tests alone do not provide the managed, recurring availability checks and notification integration offered by Cloud Monitoring.

**Option C — Different Use Case:** Load balancer health checks determine which backend instances are eligible to receive traffic. Backend health can support additional monitoring, but these checks do not validate the application’s frontend URL through the complete load balancer entry point.

**Option D — Different Use Case:** Managed instance group application health checks support autohealing by identifying unhealthy instances for recreation. Their primary purpose is instance recovery rather than alerting on application endpoint availability.

**Exam Trap**

Healthy backend instances do not guarantee that users can reach the application. Frontend routing or other access problems can still prevent successful requests.

Also, creating an uptime check alone does not guarantee notifications: configure its alerting policy and notification channels.

**Foundation Concept**

Availability monitoring observes whether a client-facing request succeeds. Infrastructure health checks guide operational actions such as traffic routing and instance repair. These mechanisms complement one another.

**Real-World Connection**

An incorrect load balancer URL map could return HTTP 404 while backend health checks remain successful. An uptime check targeting the affected application path and expecting a successful response can detect that failure.

**Memory Hook**

**Uptime checks measure reachability; alerting policies notify.**

**30-Second Exam Takeaway**

Choose **Cloud Monitoring uptime checks** when you need recurring application availability checks with alerts. Target the application URL users access, and configure notification delivery.

**Official References**

  * [Cloud Monitoring — Create public uptime checks](https://docs.cloud.google.com/monitoring/uptime-checks): Covers HTTP(S) checks, response validation, alerting policies, and notifications. 

  * [Compute Engine — Instance groups](https://docs.cloud.google.com/compute/docs/instance-groups): Distinguishes load balancing health checks from MIG autohealing health checks. 

  * [Cloud Deploy — Verify your deployment](https://docs.cloud.google.com/deploy/docs/verify-deployment): Explains application verification tests performed after deployment.

</details>

---

### Exam 1 · Q31

During a load test, your server application begins sending traffic to a previously idle Cloud Storage bucket. Within the first 30 seconds, the bucket is handling 2000 write requests and 7500 read requests per second. As traffic continues increasing, requests to the Cloud Storage JSON API intermittently return HTTP `5xx` and `429` responses.

Which action should you take to reduce these failures?

- A. Spread uploads across a large number of separate Cloud Storage buckets.
- B. Replace the JSON API integration with the Cloud Storage XML API.
- C. Forward the Cloud Storage HTTP error responses to the clients requesting uploads.
- D. Throttle client uploads so traffic to the previously idle bucket increases gradually toward its peak rate.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Throttle client uploads so traffic to the previously idle bucket increases gradually toward its peak rate.

**Correct Answer**

**D. Throttle client uploads so traffic to the previously idle bucket increases gradually toward its peak rate.**

**Exam Reasoning Explanation**

The combination of an idle bucket, a rapid traffic increase, and intermittent errors suggests that demand is growing faster than Cloud Storage can redistribute the load. Gradually increasing the request rate gives its autoscaling mechanisms time to respond.

D directly addresses this traffic pattern.

**Key Exam Clues**

  * **“Previously idle”** indicates that a gradual traffic ramp-up is relevant.

  * **“Within the first 30 seconds”** highlights the sudden increase.

  * **“**`**5xx**`**and**`**429**`**”** identifies failures that can occur during transient overload and warrant appropriate retry handling.

**Why This Is Correct**

For buckets without hierarchical namespace, Google documents approximate initial capacity of **1000 writes per second** and **5000 reads per second**.

When exceeding these baselines, start near or below them and increase traffic **no faster than doubling over 20 minutes**. Pause or reduce traffic if errors increase.

Complement traffic shaping with exponential backoff for retryable failures, respecting operation idempotency and applicable preconditions.

**Why the Other Options Are Not the Best Fit**

**Option A — Technically Possible but Not Best:** Distributing workloads across buckets can mitigate some rate-limit problems. However, it introduces additional bucket management and upload-routing complexity. Gradual ramp-up more directly addresses the sudden activation described here.

**Option B — Incorrect:** Changing API interfaces does not address the bucket’s traffic growth. Both the JSON and XML APIs require appropriate retry strategies; switching interfaces is not a documented remedy for this scaling pattern.

**Option C — Incorrect:** Returning accurate errors may be appropriate after recovery attempts fail, but merely forwarding responses does not reduce request pressure or decrease Cloud Storage failures.

**Exam Trap**

The initial request rates are **scaling baselines, not permanent throughput ceilings**. Hierarchical namespace buckets have higher initial capacity.

Also, limiting uploads does not independently limit reads. D is the best listed answer, but a complete implementation should also control excessive read-traffic growth.

**Foundation Concept**

Traffic shaping controls incoming demand. Exponential backoff controls how failed requests are retried. Combining them helps avoid adding retry traffic during an overload.

**Real-World Connection**

For a bulk-upload launch, an application can admit uploads through a shared rate limiter, increase the permitted rate gradually, and monitor errors before increasing it further. Clients should avoid immediately retrying every failed request.

**Memory Hook**

**Ramp up new traffic; back off failed requests.**

**30-Second Exam Takeaway**

An inactive bucket receiving a sudden traffic surge calls for **gradual request-rate ramp-up**. Choose D, and use safe retries with exponential backoff as a complementary measure.

**Official References**

  * [Cloud Storage — Request rate and access distribution guidelines](https://docs.cloud.google.com/storage/docs/request-rate): Documents initial capacity, ramp-up timing, and hierarchical namespace differences. 

  * [Cloud Storage — Best practices](https://docs.cloud.google.com/storage/docs/best-practices): Recommends minimizing traffic spikes and gradually increasing request rates. 

  * [Cloud Storage — Retry strategy](https://docs.cloud.google.com/storage/docs/retry-strategy): Covers retryable responses, idempotency, and retries for both APIs. 

  * [Cloud Storage — Mitigating rate-limited request errors](https://docs.cloud.google.com/storage/docs/storage-intelligence/findings/improve-performance-by-mitigating-429-errors): Confirms that distributing workloads across buckets or prefixes can help in appropriate scenarios.

</details>

---

### Exam 1 · Q40

An application sends its request logs to Cloud Logging. You need to count requests across every endpoint under `/api/alpha/*`.

Which approach should you use?

- A. Create a counter log-based metric that filters request paths by the `/api/alpha/` prefix.
- B. Create a counter log-based metric that searches the endpoint field for `/api/alpha/*` using a substring comparison.
- C. Export the logs to Cloud Storage and process them to count entries containing `/api/alpha`.
- D. Export the logs to Pub/Sub and process them to count entries containing `/api/alpha`.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Create a counter log-based metric that filters request paths by the `/api/alpha/` prefix.

**Correct Answer**

**A. Create a counter log-based metric that filters request paths by the**`**/api/alpha/**`**prefix.**

**Exam Reasoning Explanation**

The application already produces logs, and the required measurement is a count of matching requests. A counter log-based metric converts matching log entries into metric data without requiring an export pipeline or a custom counting service.

A is the intended solution; its filter must reference the actual field containing the request path.

**Key Exam Clues**

  * **“Request logs”** provides the existing data source.

  * **“Count requests”** calls for a counter metric.

  * **“Every endpoint under**`**/api/alpha/***` **”** requires matching the endpoint family rather than one specific path.

**Why This Is Correct**

Counter log-based metrics count log entries matching a configured filter.

For example, **if the application stores the request path in**`**jsonPayload.path**`, this filter matches the required prefix:
    
          1. jsonPayload.path =~ "^/api/alpha/"

It includes paths such as `/api/alpha/orders` and `/api/alpha/customers`. Scope the filter to the application’s request logs.

The metric represents request counts only when each request produces one matching log entry. Multiple matching entries per request would inflate the count.

**Why the Other Options Are Not the Best Fit**

**Option B — Incorrect:** In a substring comparison, `*` is a literal character rather than a wildcard. Searching for `/api/alpha/*` therefore does not automatically match paths such as `/api/alpha/orders`. The field must also exist in the actual log schema.

**Option C — Technically Possible but Not Best:** Exported log records can be processed and counted, but this introduces storage and custom processing that a counter metric avoids. Broad text matching can also count unrelated occurrences outside the request-path field.

**Option D — Technically Possible but Not Best:** A Pub/Sub consumer can aggregate exported log entries, but requires an additional processing application. Pub/Sub transports the records; it does not perform the requested counting automatically.

**Exam Trap**

The abbreviated filter notation in the choices needs schema-specific implementation. Bare `path` and `endpoint` are not standard top-level Cloud Logging fields; use the actual recorded field.

Also, user-defined log-based metrics count matching entries received **after metric creation**. They do not backfill historical logs.

**Foundation Concept**

A log-based counter counts **matching log entries**. Its accuracy depends on selecting the correct request records and avoiding duplicate matches for the same request.

**Real-World Connection**

A team can create one metric covering its alpha API routes and display the resulting counts in Cloud Monitoring. This avoids maintaining a separate log-export consumer for a straightforward operational measurement.

**Memory Hook**

**Filter request records, then count the matches.**

**30-Second Exam Takeaway**

Choose **A** for ongoing request counts derived from existing logs. Use the actual request-path field and proper prefix matching; a substring filter does not interpret `*` as a wildcard.

**Official References**

  * [Cloud Logging — Configure counter metrics](https://docs.cloud.google.com/logging/docs/logs-based-metrics/counter-metrics): Explains counting log entries through a filter. 

  * [Cloud Logging — Logging query language](https://docs.cloud.google.com/logging/docs/view/logging-query-language): Documents field paths, substring comparisons, and regular-expression matching.

  * [Cloud Logging — Log-based metrics overview](https://docs.cloud.google.com/logging/docs/logs-based-metrics): Explains counter behavior and the absence of historical backfilling.

  * [Cloud Logging — Route logs to supported destinations](https://docs.cloud.google.com/logging/docs/export/configure_export_v2): Describes exporting logs to Cloud Storage and Pub/Sub.

</details>

---

### Exam 1 · Q41

An application runs in several Google Kubernetes Engine (GKE) clusters. Each cluster has a Deployment that runs multiple replicas of the application. You need to view the standard output logs from every replica across all clusters.

Which command should you use?

- A. `gcloud compute ssh [NODE] --command="sudo journalctl"`
- B. `kubectl logs [PARAM]`
- C. `gcloud logging read [FILTER]`
- D. `kubectl exec -it [POD] -- journalctl`

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. `gcloud logging read [FILTER]`

**Correct Answer**

**C.**`**gcloud logging read [FILTER]**`

**Exam Reasoning Explanation**

The deciding requirement is **across all clusters**. When GKE workload logging is enabled, Cloud Logging collects container stdout and stores it as queryable log entries. `gcloud logging read` can retrieve matching entries across clusters in the selected logging scope. 

**Key Exam Clues**

  * **“Every replica”** calls for a workload-level filter rather than a filter for one Pod name.

  * **“Across all clusters”** calls for a query that can span cluster boundaries.

  * **“Standard output”** identifies the `stdout` log stream. 

**Why This Is Correct**

For example, if the target Pods are uniquely identified by `app=orders` in the queried projects, use:
    
          1. gcloud logging read \
      2.   'resource.type="k8s_container" AND log_id("stdout") AND labels."k8s-pod/app"="orders"'

For clusters in different projects, specify the authorized projects with `--resource-names=projects/PROJECT_A,projects/PROJECT_B`. Choose a time window that covers the logs you need. 

**Why the Other Options Are Not the Best Fit**

**Option A — Different Use Case.** `gcloud compute ssh` runs the command on one node. `journalctl` reads that node’s system journal, which can include kubelet logs. The requested data is application container stdout across clusters. 

**Option B — Technically Possible but Not Best.** `kubectl logs` can retrieve logs for all Pods in a Deployment with `--all-pods=true`. Each invocation targets one cluster context, so you would have to run it separately for each cluster and combine the results. 

**Option D — Different Use Case.** `kubectl exec` runs a command inside a selected container. Running `journalctl` there reads any journal available to that container and does not collect the Deployment’s stdout across replicas. 

**Exam Trap**

`--all-pods` expands the Pod selection within the current cluster. To cover multiple clusters with Cloud Logging, ensure workload logging is enabled and the query scope includes their logs. **Foundation Concept**

In Cloud Logging, the **scope** determines where to search. The **filter** selects the workload and log stream within that scope. 

**Real-World Connection**

After deploying a release to two regions, an engineer can use one query to find the application’s stdout entries and compare them by cluster.

**Memory Hook**

**Use**`**kubectl logs**`**within a cluster and**`**gcloud logging read**`**across the selected logging resources.**

**30-Second Exam Takeaway**

Choose `**gcloud logging read**` for collected GKE logs across clusters. Filter for `k8s_container`, `stdout`, and the target workload’s Pod labels.

**Official References**

  * [GKE — View GKE logs](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/view-logs)

  * [Google Cloud CLI — ](https://docs.cloud.google.com/sdk/gcloud/reference/logging/read?utm_source=chatgpt.com)[`gcloud logging read`](https://docs.cloud.google.com/sdk/gcloud/reference/logging/read)

  * [Cloud Logging — Sample queries](https://docs.cloud.google.com/logging/docs/view/query-library)

  * [Kubernetes — ](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/?utm_source=chatgpt.com)[`kubectl logs`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/)

</details>

---

### Exam 1 · Q42

An application runs on a Compute Engine VM. You want to use Cloud Monitoring to track the memory usage of the application’s process. The VM is not yet reporting process metrics.

What should you do first?

- A. Install the Ops Agent on the Compute Engine VM.
- B. Open Metrics Explorer in Cloud Monitoring.
- C. Install the Cloud Monitoring client library on the Compute Engine VM.
- D. Open the VM’s Observability tab in the Google Cloud console.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Install the Ops Agent on the Compute Engine VM.

**Correct Answer**

**A. Install the Ops Agent on the Compute Engine VM.**

**Exam Reasoning Explanation**

The missing step is metric collection. The Ops Agent collects process metrics from inside the VM and sends them to Cloud Monitoring. Once that data arrives, you can chart it in Metrics Explorer. 

**Key Exam Clues**

  * **Application’s process** points to per-process memory usage.

  * **VM is not yet reporting process metrics** makes collection the first step.

**Why This Is Correct**

The Ops Agent collects process metrics by default. On a Linux VM, it reports `agent.googleapis.com/processes/rss_usage`, which measures a process’s resident memory in bytes. You can filter by process name to find the application. 

**Why the Other Options Are Not the Best Fit**

  * **B. Metrics Explorer** charts metric data that Cloud Monitoring has already received. 

  * **C. Cloud Monitoring client library** lets application code publish custom metrics. Installing the library alone leaves process metric collection unconfigured. 

  * **D. VM Observability tab** displays process metrics for the selected VM after they have been collected. Opening the tab leaves collection unconfigured. 

**Exam Trap**

The original wording asked how to _view_ memory usage and left collection status implicit. The revised question makes that status explicit. If the metrics were already available, Metrics Explorer would be a valid choice. 

**Foundation Concept**

Resident set size (RSS) measures the portion of a process’s memory currently resident in physical RAM. It is a per-process measurement, distinct from total VM memory utilization. 

**Real-World Connection**

If a Linux VM shows rising memory usage, chart RSS by process to identify whether the application or another process accounts for the increase.

**Memory Hook**

Ops Agent collects. Metrics Explorer charts.

**30-Second Exam Takeaway**

When a Compute Engine VM is missing guest process metrics, install the Ops Agent first. Use Metrics Explorer to inspect the data after it arrives.

**Official References**

  * [Monitor processes on VMs](https://docs.cloud.google.com/monitoring/agent/process-metrics)

  * [Troubleshoot Compute Engine performance](https://docs.cloud.google.com/compute/docs/troubleshooting/troubleshooting-performance)

  * [Create charts with Metrics Explorer](https://docs.cloud.google.com/monitoring/charts/metrics-explorer)

  * [Create user-defined metrics with the API](https://docs.cloud.google.com/monitoring/custom-metrics/creating-metrics)

</details>

---

### Exam 1 · Q44

An analytics application submits hundreds of queries through the BigQuery API every few minutes. You want to chart how long those queries take to execute in BigQuery over time.

What should you do?

- A. Use Cloud Monitoring to chart BigQuery slot usage.
- B. Use Cloud Trace to chart BigQuery query execution times.
- C. Use Cloud Monitoring to chart BigQuery query execution times.
- D. Use Cloud Trace to chart BigQuery API request latency.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Use Cloud Monitoring to chart BigQuery query execution times.

**Correct Answer**

**C. Use Cloud Monitoring to chart BigQuery query execution times.**

**Exam Reasoning Explanation**

BigQuery publishes a built-in query execution time metric. Select it in Cloud Monitoring’s Metrics Explorer to track query runtimes across the workload. 

**Key Exam Clues**

  * **Hundreds of queries every few minutes** calls for a view of performance across many executions.

  * **How long those queries take to execute in BigQuery** identifies the measurement as query runtime.

**Why This Is Correct**

The `bigquery.googleapis.com/query/execution_times` metric reports a distribution of runtimes in seconds for queries that completed successfully during each sampling interval. You can chart a percentile such as p95 to track how the slower queries perform over time. 

**Why the Other Options Are Not the Best Fit**

  * **A. Chart slot usage.** Slots are units of compute capacity. Slot usage shows how much capacity the workload consumes. Elapsed query time is a separate metric. 

  * **B. Chart query execution times in Cloud Trace.** Cloud Trace reports durations for operations recorded as spans. BigQuery publishes its built-in query execution time distribution to Cloud Monitoring. 

  * **D. Chart API request latency in Cloud Trace.** An instrumented API span measures the duration of the call. A `jobs.query` call can return while the query is still running.

**Exam Trap**

The **BigQuery API** is how the application submits queries. The metric to select depends on what you want to time. In this case, the question asks how long BigQuery spends executing the queries. 

**Foundation Concept**

A distribution metric groups observed durations into ranges. A percentile chart summarizes the distribution as a single value per chart interval. For example, p95 estimates the duration within which 95% of the observed queries completed.

**Real-World Connection**

After an application release, compare p50 and p95 query execution times. A stable p50 with a rising p95 shows that slower queries are taking longer even though the median remains stable. 

**Memory Hook**

Query runtime → Cloud Monitoring. Request path → Cloud Trace.

**30-Second Exam Takeaway**

To chart BigQuery query runtimes over time, select **Query execution times** in Metrics Explorer. The metric covers successfully completed queries and supports percentile charts. 

**Official References**

  * [BigQuery metrics in Cloud Monitoring](https://docs.cloud.google.com/monitoring/api/metrics_gcp_a_b#bigquery)

  * [Chart distribution-valued metrics](https://docs.cloud.google.com/monitoring/charts/charting-distribution-metrics)

  * [Cloud Trace traces and spans](https://docs.cloud.google.com/trace/docs/traces-and-spans)

  * [BigQuery `jobs.query`](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/query?utm_source=chatgpt.com)[ API reference](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/query)

</details>

---

### Exam 1 · Q53

An App Engine application uses Cloud Trace to monitor request latency. Its `/product-details` endpoint fetches information for four distinct products. All four SKU identifiers are known before any lookup begins.

Cloud Trace shows that `/product-details` takes **133.059 ms**. Its four `/sku-details` calls run one after another, taking **30.059 ms** , **32.124 ms** , **29.329 ms** , and **30.287 ms** , respectively.

What should you do to reduce the response time?

- A. Move the SKU details into a database and replace the service calls with a database query.
- B. Update `/product-details` to issue the four `/sku-details` requests in parallel.
- C. Move the application to a larger App Engine instance class.
- D. Switch the application’s disk to SSD Persistent Disk.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Update `/product-details` to issue the four `/sku-details` requests in parallel.

**Correct Answer**

**B. Update**`**/product-details**`**to issue the four**`**/sku-details**`**requests in parallel.**

**Exam Reasoning Explanation**

The four sequential lookups account for about **122 ms** of the **133 ms** request. Because each lookup can start with an already-known SKU identifier, `/product-details` can start all four calls concurrently and wait for their results. 

**Key Exam Clues**

  * **All four SKU identifiers are known** means a lookup can begin without waiting for an earlier result.

  * **One after another** explains why the four lookup durations accumulate.

**Why This Is Correct**

With parallel execution, the lookup phase is governed mainly by the slowest call. If individual call durations stay similar, the lookup phase could approach **32 ms** , plus scheduling and response assembly overhead. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Technically Possible but Not Best.** A database query could retrieve all four records, but the change would introduce data migration and maintenance. Parallelizing the existing calls addresses the delay shown in the trace. 

  * **Option C — Different Use Case.** A larger instance class provides more CPU or memory. The application would still wait for each lookup before starting the next. 

  * **Option D — Different Use Case.** SSD Persistent Disk can improve disk I/O. The trace shows that most request time is spent in sequential service calls. 

**Exam Trap**

A slow parent span can draw attention to the instance running it. Read the child spans first. Here, the repeated waits are visible in their start and end times. 

**Foundation Concept**

The critical path is the longest sequence of operations that must complete before the response can be returned. Independent calls can overlap, so the parent waits for the last call to finish instead of accumulating each call’s duration.

**Real-World Connection**

After deploying the change, check that the four `/sku-details` spans overlap and compare the parent span’s p95 latency under similar traffic. 

**Memory Hook**

Independent calls can share the wait.

**30-Second Exam Takeaway**

When a trace shows independent calls running in sequence, start them concurrently and join their results before responding. Compare the parent span before and after the change to verify the improvement. 

**Official References**

  * [Cloud Trace traces and spans](https://docs.cloud.google.com/trace/docs/traces-and-spans)

  * [Find and explore traces](https://docs.cloud.google.com/trace/docs/finding-traces)

  * [Google Cloud guidance on parallelizing independent calls](https://docs.cloud.google.com/workflows/docs/execute-parallel-steps)

  * [App Engine standard environment instance classes](https://docs.cloud.google.com/appengine/docs/standard/overview)

</details>

---

### Exam 1 · Q54

Your application runs quickly in local tests but slows down significantly after deployment to a Compute Engine VM. You need to identify which application functions and call paths account for the slowdown.

What should you do?

- A. Open a case with Google Cloud Customer Care and report the performance difference between the local and deployed environments.
- B. Use Cloud Profiler to identify the functions and call paths that account for the most execution time.
- C. Use Cloud Debugger snapshots to inspect the application state at a selected point in the code.
- D. Add timing logs to the application and analyze them in Cloud Logging to locate the slowdown.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Use Cloud Profiler to identify the functions and call paths that account for the most execution time.

**Correct Answer**

**B. Use Cloud Profiler to identify the functions and call paths that account for the most execution time.**

**Exam Reasoning Explanation**

Profile the application while it runs on Compute Engine, where the slowdown occurs. Cloud Profiler samples the running process and attributes the measurements to application code, helping you identify where to investigate first.

**Key Exam Clues**

  * **Slows down after deployment** signals that you need measurements from the deployed environment.

  * **Functions and call paths** points to code-level profiling.

**Why This Is Correct**

Cloud Profiler collects samples through a profiling agent and visualizes the resulting call stacks in a flame graph. Choose the profile type your runtime supports. CPU-time profiles show where the process spends CPU cycles. Wall-time profiles capture elapsed time, including waits. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** A support case escalates the issue. Reporting the performance difference alone provides no function-level measurements for diagnosis. 

  * **Option C — Outdated.** Cloud Debugger snapshots inspected state at a selected code location. Google shut down the managed service on May 31, 2023. 

  * **Option D — Technically Possible but Not Best.** Timing logs can measure code paths you choose to instrument. When the slow path is unknown, sampling can reveal hot spots across call stacks without adding timers to each suspected function.

**Exam Trap**

A function can take a long time to return because it is waiting on I/O or a lock. If elapsed time is the symptom, inspect a wall-time profile where supported. A CPU-time profile can help you determine whether the function is doing substantial computation. 

**Foundation Concept**

In a CPU flame graph, a wide frame represents a large share of sampled CPU time for that function and the functions it calls. Follow the stack to see whether the work happens in the caller or deeper in the call path. 

**Real-World Connection**

If a deployed Java API becomes slow under load, profile it during that load. A CPU profile might show that response serialization dominates execution, giving the team a specific code path to benchmark and optimize. 

**Memory Hook**

Find where the code spends its time with a profile.

**30-Second Exam Takeaway**

When a Compute Engine application slows down and you need to identify the responsible code paths, use Cloud Profiler. Profile the deployed process under the workload that exhibits the slowdown and select the timing metric that matches the symptom. 

**Official References**

  * [Cloud Profiler overview and supported environments](https://docs.cloud.google.com/profiler/docs/about-profiler)

  * [Cloud Profiler profiling concepts](https://docs.cloud.google.com/profiler/docs/concepts-profiling)

  * [Cloud Debugger deprecation](https://docs.cloud.google.com/stackdriver/docs/deprecations/debugger-deprecation)

  * [Cloud Logging overview](https://docs.cloud.google.com/logging/docs/overview)

</details>

---

### Exam 1 · Q55

An analytics script reads a SQL file, submits its read-only query in batch mode through the BigQuery `bq` command-line tool, and redirects the output to another process. The CLI authenticates as a service account, and BigQuery returns a permission error when the script runs the query.

What should you do?

- A. Copy the source table into a new BigQuery dataset and point the CLI query at the copy.
- B. Grant the service account BigQuery Job User on the project that runs the query and BigQuery Data Viewer on the source dataset.
- C. Save the SQL as a BigQuery view and change the CLI command to run `SELECT *` against that view.
- D. Grant the service account BigQuery Data Editor and BigQuery Data Viewer on the source dataset.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Grant the service account BigQuery Job User on the project that runs the query and BigQuery Data Viewer on the source dataset.

**Correct Answer**

**B. Grant the service account BigQuery Job User on the project that runs the query and BigQuery Data Viewer on the source dataset.**

**Exam Reasoning Explanation**

BigQuery checks two permissions for this query: whether the service account can create a job in the execution project and whether it can read the referenced tables. The two roles in option B cover those checks at their respective scopes.

**Key Exam Clues**

  * **Authenticates as a service account** identifies the principal that needs the grants.

  * **Submits a query in batch mode** means the command creates a BigQuery query job.

  * **Read-only query** requires access to read source data. 

**Why This Is Correct**

`roles/bigquery.jobUser` provides `bigquery.jobs.create` on the project where the job runs. `roles/bigquery.dataViewer` provides `bigquery.tables.getData` on the source tables when granted on their dataset. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** Copying the table adds a data copy and requires copy permissions. A query against the copy still needs permission to create a job. 

  * **Option C — Different Use Case.** A view can package the SQL for reuse. Querying even an authorized view still requires job-creation permission on the execution project and read access to the view. 

  * **Option D — Incorrect.** Data Editor adds table modification permissions. Combining it with Data Viewer leaves `bigquery.jobs.create` missing. 

**Exam Trap**

The SQL file and output redirection describe how the script handles input and output locally. The permission error occurs when BigQuery authorizes the service account to run the query. 

**Foundation Concept**

The project that runs a query and the dataset that stores its source tables can belong to different projects. Apply job permissions to the execution project and data permissions to the referenced resources. 

**Real-World Connection**

If a reporting pipeline runs jobs in `analytics-prod` and reads a dataset in `warehouse-prod`, grant its service account Job User on `analytics-prod` and Data Viewer on the specific dataset in `warehouse-prod`. 

**Memory Hook**

Job User starts the query. Data Viewer reads the data.

**30-Second Exam Takeaway**

For a read-only BigQuery query that fails with a permission error, check both scopes. The service account needs `bigquery.jobs.create` on the execution project and `bigquery.tables.getData` on the resources it queries. 

**Official References**

  * [Run a BigQuery query and troubleshoot permissions](https://docs.cloud.google.com/bigquery/docs/running-queries)

  * [BigQuery IAM roles and permissions](https://docs.cloud.google.com/bigquery/docs/access-control)

  * [BigQuery authorized views](https://docs.cloud.google.com/bigquery/docs/authorized-views)

  * [BigQuery table copy permissions](https://docs.cloud.google.com/bigquery/docs/managing-tables)

</details>

---

### Exam 1 · Q60

An application on Compute Engine repeatedly fails to serve a small fraction of requests. You trace the failures to one VM. Compute Engine reports that the VM is running, but SSH connections to it fail.

What should you do first to diagnose the problem?

- A. Delete the affected VM and create a replacement.
- B. Reboot the affected VM.
- C. Inspect the affected VM’s serial port output for operating system errors.
- D. Take a snapshot of the VM’s boot disk, restore it to a new disk, and attach that disk to another VM.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Inspect the affected VM’s serial port output for operating system errors.

**Correct Answer**

**C. Inspect the affected VM’s serial port output for operating system errors.**

**Exam Reasoning Explanation**

Start with a diagnostic that works while SSH is unavailable. Compute Engine lets you read serial port output from a running VM through the Google Cloud console, the `gcloud` CLI, or the API.

**Key Exam Clues**

  * **One VM** gives you a specific instance to inspect.

  * **Running, but SSH connections fail** points to a diagnostic channel outside the guest’s SSH service.

  * **Diagnose the problem** calls for gathering evidence before taking recovery action.

**Why This Is Correct**

The guest operating system and other system components typically write messages to **serial port 1**. Those messages can reveal problems such as kernel errors or memory exhaustion, even when the VM cannot accept an SSH connection. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** Replacing the VM is a recovery action. Deleting it can also delete disks configured for automatic deletion, which may remove evidence needed for diagnosis. 

  * **Option B — Different Use Case.** A reboot may restore responsiveness, but it changes the guest state before you’ve checked what caused the failure. 

  * **Option D — Technically Possible but Not Best.** A restored disk can help you inspect logs stored on disk. It takes more steps and is useful if the serial output leaves you needing additional evidence. 

**Exam Trap**

Viewing serial port output and opening an interactive serial console are separate operations. You can retrieve the output directly. Enable interactive access only if you need to run commands or respond to prompts. 

**Foundation Concept**

A VM’s `RUNNING` status describes its Compute Engine lifecycle state. The guest operating system can still be unhealthy or unable to accept SSH connections. 

**Real-World Connection**

During an incident, run `gcloud compute instances get-serial-port-output VM_NAME --zone=ZONE --port=1` and check for out-of-memory messages around the time the requests began failing. 

**Memory Hook**

SSH unavailable? Read serial port 1.

**30-Second Exam Takeaway**

When a running Compute Engine VM fails to respond over SSH, inspect its serial port output before rebooting or replacing it. If you need logs stored on the boot disk, you can inspect a disk restored from a snapshot. 

**Official References**

  * [View Compute Engine serial port output](https://docs.cloud.google.com/compute/docs/troubleshooting/viewing-serial-port-output)

  * [Troubleshoot using the serial console](https://docs.cloud.google.com/compute/docs/troubleshooting/troubleshooting-using-serial-console)

  * [Troubleshoot Compute Engine SSH errors](https://docs.cloud.google.com/compute/docs/troubleshooting/troubleshooting-ssh-errors)

  * [Restore a disk from a snapshot](https://docs.cloud.google.com/compute/docs/disks/restore-snapshot)

</details>

---

### Exam 2 · Q3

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

- A. Read the account, calculate the new balance, and write it back within one read-write transaction.
- B. Remove the account entity from the method’s return value.
- C. Replace the key lookup with an ancestor query.
- D. Move the account data to another strongly consistent database that supports transactions.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Read the account, calculate the new balance, and write it back within one read-write transaction.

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

</details>

---

### Exam 2 · Q5

Developers report that downloading data from `gs://my-bucket` is slowing down your application’s API. You need to measure Cloud Storage transfer performance and save the results in a standalone JSON file for Google Cloud Customer Care.

Which command should you run?

- A. `gsutil test -o output.json gs://my-bucket`
- B. `gcloud services test -o output.json gs://my-bucket`
- C. `gcloud compute scp example-instance:~/test-data -o output.json gs://my-bucket`
- D. `gsutil perfdiag -o output.json gs://my-bucket`

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. `gsutil perfdiag -o output.json gs://my-bucket`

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

</details>

---

### Exam 2 · Q7

Your API backend runs across multiple cloud providers. You need to collect timing data for requests that cross provider boundaries and report how long those calls take.

Which two steps should you take? **Choose two.**

- A. Use Cloud Profiler to report cross-cloud API latency from application profiles.
- B. Use Cloud Debugger to generate a latency report from application snapshots.
- C. Use Cloud Trace to analyze the collected spans and report API latency.
- D. Use a Zipkin collector with a Cloud Trace integration to collect and forward request spans.
- E. Use a Fluentd agent to collect the request data for distributed tracing.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Use Cloud Trace to analyze the collected spans and report API latency. **|** D. Use a Zipkin collector with a Cloud Trace integration to collect and forward request spans.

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

</details>

---

### Exam 2 · Q20

Your team runs several services on Google Kubernetes Engine (GKE). You want to standardize their application logs and make the logs easier to analyze, following Google’s GKE logging guidance with as few setup steps as possible. Which two actions should you take? **(Choose two.)**

- A. Require each service to write structured log entries directly through the Cloud Logging API.
- B. Use an aggregated Cloud Logging sink to route application logs to Cloud Storage for analysis.
- C. Require each service to publish structured logs to Pub/Sub, then use a Dataflow streaming pipeline to normalize the logs and write them to BigQuery.
- D. Use an aggregated Cloud Logging sink to route application logs to BigQuery for analysis.
- E. Write one JSON object per line to `stdout` so GKE ingests the output into Cloud Logging as structured entries.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Use an aggregated Cloud Logging sink to route application logs to BigQuery for analysis. **|** E. Write one JSON object per line to `stdout` so GKE ingests the output into Cloud Logging as structured entries.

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

</details>

---

### Exam 2 · Q21

Your application logs repeated HTTP 503 (Service Unavailable) responses from the Cloud Storage API and gives up on each affected request. You want to improve the success rate using Google’s recommended retry strategy. Which approach should you implement?

- A. Queue failed requests and retry them together when the error count reaches a configured threshold.
- B. Increase the delay between retries of each failed request, up to a configured attempt limit.
- C. Keep the delay between retries of each failed request constant, up to a configured attempt limit.
- D. Decrease the delay between retries of each failed request, up to a configured attempt limit.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Increase the delay between retries of each failed request, up to a configured attempt limit.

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

</details>

---

### Exam 2 · Q22

Your authentication and audit services currently run on the same Compute Engine VM. To handle a large increase in audit events, you’ll run multiple VMs for each service. The authentication instances will publish events to Pub/Sub, and the audit instances will share the processing workload. How should you configure the topics and subscriptions to support high throughput and scale efficiently?

- A. Create one topic per authentication instance. Attach a pull subscription to each topic and assign it to a single audit instance.
- B. Create one topic and one push subscription. Set its endpoint to a load balancer that distributes requests to the audit instances.
- C. Create one topic and give each audit instance its own pull subscription to that topic.
- D. Create one topic for all authentication instances and one pull subscription shared by all audit instances.
- E. Create one topic per authentication instance. Attach a push subscription to each topic and point it to a single audit instance.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Create one topic for all authentication instances and one pull subscription shared by all audit instances.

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

</details>

---

### Exam 2 · Q26

A Linux Compute Engine VM runs both third-party software and applications developed in-house. Each application writes plain-text logs to local files. You want Cloud Logging to ingest those records. What should you do?

- A. Install the Ops Agent on the VM and configure it to collect the application log files.
- B. Pipe the contents of the application log files to the Linux syslog daemon.
- C. Use `cron` to upload the application log files to Cloud Storage once a day.
- D. Install Google Cloud’s `collectd`-based Monitoring agent on the VM.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Install the Ops Agent on the VM and configure it to collect the application log files.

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

</details>

---

### Exam 2 · Q29

An application running on a Compute Engine VM connects to Cloud SQL through the Cloud SQL Auth Proxy. The proxy authenticates using the service account attached to the VM.

Which IAM role should you grant the service account to authorize the connection while following the principle of least privilege?

- A. Grant Cloud SQL Client (`roles/cloudsql.client`) on the project.
- B. Grant Editor (Legacy) (`roles/editor`) on the project.
- C. Grant Owner (Legacy) (`roles/owner`) on the project.
- D. Grant Cloud SQL Editor (`roles/cloudsql.editor`) on the project.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Grant Cloud SQL Client (`roles/cloudsql.client`) on the project.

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

</details>

---

### Exam 2 · Q31

You are deploying a microservices application to Google Kubernetes Engine (GKE). Its Pods must read from and write to a Spanner database. You want to follow security best practices and keep application code changes to a minimum.

How should you configure the Pods to obtain credentials for Spanner?

- A. Configure the necessary routes and use a VPC-native GKE cluster so the Pods can connect directly to Spanner.
- B. Store the application credentials in Cloud Key Management Service and retrieve them each time the application connects to Spanner.
- C. Store the application credentials in Kubernetes Secrets and expose them to the Pods as environment variables.
- D. Configure the appropriate service accounts and run the Pods with Workload Identity Federation for GKE.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Configure the appropriate service accounts and run the Pods with Workload Identity Federation for GKE.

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

</details>

---

### Exam 2 · Q33

You package your application in a golden image for Compute Engine. The application runs in test, staging, and production. At startup, it must connect to the database for the environment in which its VM was launched.

What should you do?

- A. Set the database connection string as a custom instance metadata value named `DATABASE` when you create the VM. Have the application retrieve that value from the metadata server at startup.
- B. Set the database connection string as a custom instance metadata value named `DATABASE` when you create the VM. Have the application read the `DATABASE` process environment variable at startup.
- C. Add a network tag containing the database name when you create the VM. Have the application retrieve the VM’s tags through the Compute Engine API and use the database name to assemble the connection string.
- D. Build a separate image for each environment with its database connection string embedded. Launch each VM from the image built for its environment.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Set the database connection string as a custom instance metadata value named `DATABASE` when you create the VM. Have the application retrieve that value from the metadata server at startup.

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

</details>

---

### Exam 2 · Q37

Your application runs on a Compute Engine VM with only an internal IP address. The application needs to call the Cloud Storage API while keeping the VM without an external IP address.

What should you configure?

- A. Reach Google services through Carrier Peering.
- B. Enable Private Google Access on the VM’s subnet.
- C. Attach the VM to a subnet in a Shared VPC network.
- D. Connect the VM’s VPC network to another VPC using VPC Network Peering.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Enable Private Google Access on the VM’s subnet.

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

</details>

---

### Exam 2 · Q39

Your CI/CD team used HashiCorp Packer to build a custom Compute Engine image from your development branch. The build completed successfully, but a VM launched from the image fails to boot. You need to investigate the failure with the CI/CD team.

What should you do first?

- A. Stop the affected VM, export its boot disk, and mount the exported disk locally to inspect the boot logs.
- B. Run Packer from your workstation to build another image, then launch a VM from it in your personal Google Cloud project.
- C. Inspect the affected VM’s serial port output for boot errors and review Cloud Audit Logs in Cloud Logging for the serial-port access record.
- D. Create a new feature branch and ask the CI/CD team to rebuild the image from that branch.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Inspect the affected VM’s serial port output for boot errors and review Cloud Audit Logs in Cloud Logging for the serial-port access record.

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

</details>

---

### Exam 2 · Q48

Your ecommerce application runs in the App Engine standard environment and uses Memorystore for Redis to cache session and profile data for checkout. During browser testing, you receive an HTTP `502 Bad Gateway` response and trace the failure to the application’s inability to connect to Redis.

The application uses a Serverless VPC Access connector in a standalone VPC with default firewall behavior for this connection. Which configuration explains the connectivity failure?

- A. The connector uses a different subnet and availability zone within the application’s region.
- B. A custom firewall rule allowing traffic from the connector to Redis was removed during an infrastructure update.
- C. The Memorystore for Redis instance has only a private IP address.
- D. The Serverless VPC Access connector is in a different region from the App Engine application.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. The Serverless VPC Access connector is in a different region from the App Engine application.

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

</details>

---

### Exam 2 · Q50

Your team is building an HTTP Cloud Run function that processes sensitive data. Only approved Google Cloud services should be able to invoke it. You want to grant callers only the access they need.

How should you authorize invocation?

- A. Run the calling service as a dedicated IAM service account and grant that account Cloud Run Invoker on the function’s underlying Cloud Run service.
- B. Create an OAuth 2.0 client ID for the calling service in the function’s project and use those client credentials to invoke the function.
- C. Enable Identity-Aware Proxy in the project and use its access permissions to authorize calls to the function.
- D. Run the calling service as a dedicated IAM service account and grant that account Cloud Run Viewer on the function’s underlying Cloud Run service.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Run the calling service as a dedicated IAM service account and grant that account Cloud Run Invoker on the function’s underlying Cloud Run service.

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

</details>

---

### Exam 2 · Q51

A newly deployed application on Google Kubernetes Engine (GKE) is experiencing performance degradation. The application sends logs to Cloud Logging, and a Prometheus sidecar collects its metrics. You need to compare signals from both sources, receive prompt alerts when performance degrades, and minimize monitoring costs.

What should you do?

- A. Export the logs and Prometheus metrics to Bigtable. Join the data and visualize the results in Data Studio.
- B. Send the Prometheus metrics to Cloud Monitoring through Google Cloud Managed Service for Prometheus. Create log-based metrics in Cloud Logging, then compare both sets of metrics and configure alerts in Cloud Monitoring.
- C. Create custom metrics from Cloud Logging entries and configure Prometheus to import them through the Cloud Monitoring REST API.
- D. Export the logs and stream the Prometheus metrics to BigQuery. Join the data with a scheduled query and use Cloud Tasks to dispatch notifications.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Send the Prometheus metrics to Cloud Monitoring through Google Cloud Managed Service for Prometheus. Create log-based metrics in Cloud Logging, then compare both sets of metrics and configure alerts in Cloud Monitoring.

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

</details>

---

### Exam 2 · Q55

Your application runs on Google Kubernetes Engine (GKE), and you are preparing to release a new version. After the new version takes all production traffic, you must be able to send traffic back to the previous version without waiting for replacement Pods to start.

Which deployment strategy should you use?

- A. Run an A/B test and periodically evaluate both versions after splitting traffic between them.
- B. Perform a rolling update and test the new version after the rollout completes.
- C. Perform a canary deployment and periodically test the new version as you increase its share of traffic.
- D. Perform a blue-green deployment and validate the new version after deploying it.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Perform a blue-green deployment and validate the new version after deploying it.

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

</details>

---

### Exam 2 · Q59

You have moved some applications to Google Cloud while others still run on-premises. A legacy monitoring platform in your data center monitors both environments, but notifications for urgent problems in the cloud applications arrive too late.

How should you improve cloud incident detection while continuing to use the existing monitoring platform during the migration?

- A. Collect cloud logs and metrics with Cloud Logging and Cloud Monitoring. Evaluate alerting policies in Google Cloud and forward incident notifications to the existing platform.
- B. Replace the on-premises monitoring platform with Cloud Monitoring for all applications.
- C. Install the Ops Agent on the Compute Engine VMs and continue relying on the existing platform to detect incidents.
- D. Route some application traffic back on-premises and run an A/B test across the two environments.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Collect cloud logs and metrics with Cloud Logging and Cloud Monitoring. Evaluate alerting policies in Google Cloud and forward incident notifications to the existing platform.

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

</details>

---

### Exam 2 · Q60

Your applications run on Compute Engine. One VM fails during startup, and its guest operating system does not finish booting.

Which two checks should you perform to diagnose the startup failure? **(Choose two.)**

- A. Check whether packets sent to or from the VM are being dropped.
- B. Try connecting to the VM over SSH with a different user account.
- C. Check whether the VM’s boot disk has run out of free space.
- D. Review the VPC firewall rules and routes that apply to the VM.
- E. Check the boot disk’s file system for corruption.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Check whether the VM’s boot disk has run out of free space. **|** E. Check the boot disk’s file system for corruption.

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

</details>

---

### Exam 3 · Q7

Your operations team needs a script that inventories Bigtable instances, Memorystore for Redis instances, and databases hosted on Cloud SQL instances in a Google Cloud project. Users will supply a filter expression in Google Cloud CLI syntax, using fields available in the relevant list results. You want to minimize custom filtering code. How should the script retrieve and filter the inventory?

- A. Query Bigtable through its HBase-compatible client, Memorystore through Redis commands, and Cloud SQL through a MySQL connection. Combine the results and apply the filter to the combined inventory.
- B. Use `gcloud bigtable instances list`, `gcloud redis instances list`, and `gcloud sql databases list`. Pass the expression through `--filter` on each applicable list command, then combine and display the matching results.
- C. Use the Google Cloud CLI to list the resources, then implement filtering in the script and evaluate the expression against the combined inventory.
- D. Query Bigtable through its HBase-compatible client, Memorystore through Redis commands, and Cloud SQL through a MySQL connection. Filter each result set separately, then combine and display the matches.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Use `gcloud bigtable instances list`, `gcloud redis instances list`, and `gcloud sql databases list`. Pass the expression through `--filter` on each applicable list command, then combine and display the matching results.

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

</details>

---

### Exam 3 · Q23

Your team needs to process messages from a Pub/Sub topic and store the results. Each published message must produce exactly one stored result, even if Pub/Sub redelivers it. You want to meet this requirement with minimal operational overhead and processing cost. What should you do?

- A. Run a Dataflow streaming pipeline in exactly-once mode. Read the messages with Apache Beam `PubsubIO` and write the results to a sink that supports exactly-once writes.
- B. Process the messages with a Cloud Run function. Append the results to a BigQuery staging table and run a separate deduplication job.
- C. Stream the messages into Bigtable with Dataflow. Run a second Dataflow pipeline to deduplicate the stored records.
- D. Run a streaming job on a Managed Service for Apache Spark cluster and append the processed results directly to storage.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Run a Dataflow streaming pipeline in exactly-once mode. Read the messages with Apache Beam `PubsubIO` and write the results to a sink that supports exactly-once writes.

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

</details>

---

### Exam 3 · Q24

An on-premises application uses a user-managed service account key to authenticate to Cloud Storage. It reaches Google APIs through Private Google Access over Dedicated Interconnect. The application successfully obtains a fresh OAuth 2.0 access token, but a request to read an existing object returns `403 Forbidden`. The response names the expected service account and says it lacks `storage.objects.get`. What is the most likely cause?

- A. The service account’s predefined IAM role no longer grants the required object-read permission on the target resource.
- B. The folder structure changed, so the application is requesting an obsolete object path.
- C. A temporary Dedicated Interconnect outage is preventing the request from reaching Cloud Storage.
- D. The service account key was rotated, and the application is still using the retired key.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. The service account’s predefined IAM role no longer grants the required object-read permission on the target resource.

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

</details>

---

### Exam 3 · Q25

Your application uses a Cloud Storage client library to upload user images. Some uploads fail with `HTTP 504 Gateway Timeout`. You want the application to recover automatically from transient failures while the user is still in the upload flow. What should you do?

- A. Retry the upload after a fixed one-second delay whenever the client returns a `504`.
- B. Display a Retry button and ask the user to restart the upload after a timeout.
- C. Queue the failed upload and tell the user the application will retry in ten minutes.
- D. Use bounded exponential backoff to retry transient upload failures, using the client library’s retry settings where supported.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Use bounded exponential backoff to retry transient upload failures, using the client library’s retry settings where supported.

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

</details>

---

### Exam 3 · Q26

You are building a mobile app that stores hierarchical data. Users must be able to edit records offline and synchronize their changes automatically when they reconnect. A backend service uses a dedicated service account to read and update those records. You want a managed database that can scale as adoption grows. Which database and IAM role should you use?

- A. Use Cloud SQL and grant the backend service account `roles/cloudsql.editor`.
- B. Use Firestore in Native mode and grant the backend service account `roles/datastore.user`.
- C. Use Firestore in Datastore mode and grant the backend service account `roles/datastore.viewer`.
- D. Use Bigtable and grant the backend service account `roles/bigtable.viewer`.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Use Firestore in Native mode and grant the backend service account `roles/datastore.user`.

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

</details>

---

### Exam 3 · Q27

You created a Linux Compute Engine VM today. A typo in a boot-time configuration file is the only change you made. The VM now stops in emergency mode before its network services start. You have the local administrative credentials needed for recovery. How should you correct the file?

- A. Connect with a remote desktop client and edit the file in the guest OS.
- B. Connect to the VM through SSH and edit the file from the terminal.
- C. Download the file with `scp`, correct it locally, and upload the replacement.
- D. Enable interactive serial console access, connect to the VM, and correct the file from the recovery shell.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Enable interactive serial console access, connect to the VM, and correct the file from the recovery shell.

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

</details>

---

### Exam 3 · Q28

Your application stores user files in an existing Cloud Storage bucket with a flat namespace. At signup, each user’s subdirectory must appear in folder listings before the user uploads any files. What should the application do?

- A. Create a zero-byte object named `users/USER_ID` and grant it the `WRITER` ACL permission.
- B. Create a zero-byte object named `users/USER_ID` and set its `Content-Type` to `CLOUDSTORAGE_FOLDER`.
- C. Create a zero-byte object named `users/USER_ID/`, including the trailing slash.
- D. Upload a temporary object under `users/USER_ID/` and immediately delete it.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Create a zero-byte object named `users/USER_ID/`, including the trailing slash.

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

</details>

---

### Exam 3 · Q30

An application on Google Kubernetes Engine (GKE) has intermittent performance problems. Your team uses a third-party logging platform whose agent collects logs from the node where it runs. You need the agent on every worker node, including nodes added or replaced after deployment. What should you do?

- A. Use Terraform to deploy the logging agent as a Kubernetes Deployment.
- B. Connect to each GKE worker node over SSH and install the logging agent manually.
- C. Deploy the third-party logging agent as a Kubernetes DaemonSet.
- D. Add the logging agent to the application’s container image and redeploy the application.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Deploy the third-party logging agent as a Kubernetes DaemonSet.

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

</details>

---

### Exam 3 · Q32

Your application runs on hundreds of Compute Engine VMs in a regional managed instance group (MIG). You have a new instance template that fixes a critical vulnerability and need to roll it out as quickly as possible without reducing serving capacity. The MIG already uses proactive updates with `maxUnavailable` set to `0`. You have enough quota and capacity to run a full set of replacement VMs alongside the existing fleet. Which update setting should you change?

- A. Set maximum unavailable (`maxUnavailable`) to `100%`.
- B. Set maximum surge (`maxSurge`) to `100%`.
- C. Change the update mode to opportunistic.
- D. Set the minimum wait time (`minReadySec`) to `0` seconds.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Set maximum surge (`maxSurge`) to `100%`.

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

</details>

---

### Exam 3 · Q37

Your GKE microservices reach an on-premises CRM system and a MySQL database over Cloud VPN. Both systems and the personally identifiable information (PII) they store must remain on premises. During traffic peaks, requests to both systems time out as the active VPN tunnel reaches its throughput limit. The on-premises gateway and WAN link have spare capacity. How should you address the latency?

- A. Cache frequently read MySQL records containing PII in Memorystore for Redis.
- B. Extend the Istio service mesh to include the GKE microservices and the on-premises services.
- C. Reduce the maximum transmission unit (MTU) used on the existing VPN path.
- D. Add active Cloud VPN tunnels and configure equal-cost routing to distribute traffic across them.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Add active Cloud VPN tunnels and configure equal-cost routing to distribute traffic across them.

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

</details>

---

### Exam 3 · Q43

A new API on a Compute Engine VM intermittently returns unexpected results during testing. The API is already running with an agent from your team’s maintained fork of the open-source Snapshot Debugger. You need to record selected variable values repeatedly when a particular line executes over the next 12 hours, without restarting or redeploying the API. What should you use?

- A. Cloud Monitoring metrics for the API and VM.
- B. A conditional snapshot in Snapshot Debugger.
- C. Cloud Trace spans for incoming API requests.
- D. A logpoint in Snapshot Debugger.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. A logpoint in Snapshot Debugger.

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

</details>

---

### Exam 3 · Q45

Your application runs on Google Kubernetes Engine (GKE). Each microservice exposes a REST API through its own Kubernetes Service, and all public APIs share one hostname. You need to release a backward-incompatible version of one API. Existing consumers, including third-party integrations, must keep using their current URLs and API contract while new consumers can opt into the new version. How should you configure routing?

- A. Deploy each API version to a separate GKE cluster and give each version its own DNS hostname.
- B. Have consumers look up the appropriate Kubernetes Service through service discovery and connect directly to its endpoint.
- C. Configure GKE Ingress path rules to route existing URLs to the current Service and the new version’s URLs to a separate Service.
- D. Run both API versions behind one Kubernetes Service and require consumers to specify the version in the body of a POST request.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Configure GKE Ingress path rules to route existing URLs to the current Service and the new version’s URLs to a separate Service.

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

</details>

---

### Exam 3 · Q47

A Go application writes transactions to a Spanner database. You want to improve write performance under concurrent load while minimizing the code your team maintains for session management and transaction retries. Which client should you use?

- A. Use the Google API Client Library for Go to call Spanner’s REST API.
- B. Use a third-party HTTP client to send requests to Spanner’s REST API.
- C. Use the official Spanner Cloud Client Library for Go.
- D. Build a custom gRPC client that calls the Spanner RPC API directly.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Use the official Spanner Cloud Client Library for Go.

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

</details>

---

### Exam 3 · Q48

Your company sends a high volume of application logs to Cloud Logging. A third-party analysis service provides an HTTPS ingestion endpoint. You need to push new log entries to that endpoint as they arrive for near-real-time processing. What should you do?

- A. Run a scheduled Cloud Run function that reads recent entries from the Cloud Logging API and posts them to the analysis service.
- B. Create a Cloud Logging sink that routes matching entries to a Pub/Sub topic. Configure a push subscription targeting the analysis service’s HTTPS endpoint.
- C. Create a Cloud Logging sink that writes entries to a BigQuery dataset. Have the analysis service query the dataset for new rows.
- D. Create a Cloud Logging sink that writes JSON files to a Cloud Storage bucket. Have the analysis service process the files as they become available.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Create a Cloud Logging sink that routes matching entries to a Pub/Sub topic. Configure a push subscription targeting the analysis service’s HTTPS endpoint.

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

</details>

---

### Exam 3 · Q49

An application running on Google Kubernetes Engine (GKE) needs to call Google Cloud managed services. You already created an IAM service account with the permissions the application needs. You want to configure authentication once and have the workload’s credentials renew automatically, with as little key management as possible. What should you do?

- A. Create a key for the IAM service account and mount it in the Pod as a Kubernetes Secret.
- B. Configure HashiCorp Vault with an exported service account key and have the application request dynamic Google Cloud credentials from Vault.
- C. Use Workload Identity Federation for GKE to link the Pod’s Kubernetes ServiceAccount to the existing IAM service account.
- D. Create a key for the IAM service account and embed it in the application’s source code.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Use Workload Identity Federation for GKE to link the Pod’s Kubernetes ServiceAccount to the existing IAM service account.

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

</details>

---

### Exam 3 · Q50

You deploy the same web application container to Cloud Run in several Google Cloud projects and regions. A status page must display the project ID and region of the deployment serving the request. The application must discover both values at runtime and keep the lookup off the page’s request path. What should you do?

- A. Set the project ID and region as environment variables on each Cloud Run revision and read them when the application starts.
- B. Query the Cloud Run instance metadata server with the `Metadata-Flavor: Google` header and cache the project ID and region in memory.
- C. Query the Cloud Asset Inventory API at startup to locate the Cloud Run service and derive its project ID and region from the asset record.
- D. Record the deployment’s project ID and region in a configuration file on the container’s writable filesystem and read the file when rendering the status page.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Query the Cloud Run instance metadata server with the `Metadata-Flavor: Google` header and cache the project ID and region in memory.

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

</details>

---

### Exam 3 · Q54

Your application consists of several microservices. One Java service is consuming more CPU than expected. You need to identify which methods account for the most CPU time and where the service spends its elapsed execution time. What should you do?

- A. Use Error Reporting to group Java exceptions and inspect their stack traces.
- B. Use OpenTelemetry to record request duration and export it as a custom metric to Cloud Monitoring.
- C. Use Cloud Trace to collect request spans and compare latency across service boundaries.
- D. Run the Java service with the Cloud Profiler agent and analyze its CPU-time and wall-time profiles.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Run the Java service with the Cloud Profiler agent and analyze its CPU-time and wall-time profiles.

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

</details>

---

### Exam 3 · Q56

You run Terraform from your laptop to provision Google Cloud resources. Your organization requires Terraform to create resources as a designated deployment service account. The service account has the required deployment permissions, and your Cloud Identity user has `roles/iam.serviceAccountTokenCreator` on that account. How should you configure local authentication following Google’s recommended practices?

- A. Run `gcloud auth application-default login --impersonate-service-account SERVICE_ACCOUNT_EMAIL` and let Terraform use the resulting Application Default Credentials.
- B. Store a JSON key for the deployment service account in HashiCorp Vault. Have Terraform retrieve it using a short-lived Vault token.
- C. Download a JSON key for the deployment service account to your laptop and set `GOOGLE_APPLICATION_CREDENTIALS` to its path.
- D. Run `gcloud auth application-default login`, sign in with your Cloud Identity user, and let Terraform use those credentials directly.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Run `gcloud auth application-default login --impersonate-service-account SERVICE_ACCOUNT_EMAIL` and let Terraform use the resulting Application Default Credentials.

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

</details>

---

### Exam 3 · Q57

A customer-facing portal displays the size and content type of files in each customer’s Cloud Storage bucket. For privacy and data residency, the portal may retrieve only those two metadata properties. The file contents must stay in the source bucket. How should you use the Cloud Storage JSON API to minimize the response payload?

- A. Use `objects.compose` to create an object from the source file and read the metadata returned by the operation.
- B. Use `objects.copy` to copy the file to a temporary bucket and read the metadata in the copy response.
- C. Use `objects.get` in metadata mode and set the `fields` query parameter to `size,contentType`.
- D. Use `objects.patch` with the requested metadata properties and read the object resource returned by the update.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Use `objects.get` in metadata mode and set the `fields` query parameter to `size,contentType`.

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

</details>

---

### Exam 4 · Q1

Your team runs a production application in its own namespace on a shared Google Kubernetes Engine (GKE) cluster. Another team already has permission to connect to the cluster and needs to deploy and manage its integration there. Its Kubernetes write access must be limited to its own workloads. What should you do?

- A. Grant the integration team the basic IAM Viewer role on the project that hosts the cluster.
- B. Create a namespace for the integration. Use a Kubernetes `RoleBinding` in that namespace to bind the built-in `admin` ClusterRole to the integration team.
- C. Create a namespace for the integration. Grant the integration team the basic IAM Editor role on the project that hosts the cluster.
- D. Create a second GKE cluster in the same project. Grant the integration team the basic IAM Editor role on the project.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Create a namespace for the integration. Use a Kubernetes `RoleBinding` in that namespace to bind the built-in `admin` ClusterRole to the integration team.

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

</details>

---

### Exam 4 · Q2

You administer a zonal Google Kubernetes Engine (GKE) cluster from Cloud Shell. The cluster exposes its control plane on an external IP address, and GKE authorized networks restrict access to your company’s egress ranges. From Cloud Shell, `gcloud container clusters get-credentials` succeeds and writes the correct external IP address to `kubeconfig`. When you run `kubectl get pods`, the connection times out before the API server returns a response. What is the most likely cause?

- A. An ingress firewall rule on the worker-node VPC is blocking the request to the control plane.
- B. Your authenticated identity lacks Kubernetes RBAC permission to list Pods.
- C. The external control-plane endpoint requires Cloud Shell to be in the same VPC as the cluster.
- D. The Cloud Shell session’s outgoing IP address is outside the cluster’s authorized network ranges.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. The Cloud Shell session’s outgoing IP address is outside the cluster’s authorized network ranges.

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

</details>

---

### Exam 4 · Q3

Your web application serves private photos and videos stored in Cloud Storage. Visitors use guest sessions without signing in to an identity provider. The application decides which media each session may view. Once the application approves access, the browser should fetch the requested file directly from Cloud Storage. How should you configure access?

- A. Protect the web application with Identity-Aware Proxy (IAP) and let visitors open the Cloud Storage object URL after signing in through IAP.
- B. Attach a Cloud Armor edge security policy to the backend bucket and allow requests from IP addresses recorded for approved guest sessions.
- C. Keep the bucket private. After the application authorizes a guest session to view an object, generate a short-lived signed `GET` URL for that object.
- D. Grant `roles/storage.objectViewer` to `allUsers` on the bucket and display object URLs only after the application approves the session.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Keep the bucket private. After the application authorizes a guest session to view an object, generate a short-lived signed `GET` URL for that object.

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

</details>

---

### Exam 4 · Q6

A Go service on Google Kubernetes Engine (GKE) Standard continues to use a high amount of CPU during quiet production periods. The operations team has confirmed that the service’s containers are responsible. You need to identify the Go functions that account for the most CPU time so you can prioritize code changes. What should you do?

- A. Connect to a GKE node over SSH and use Linux `top` to inspect CPU usage for the Go process.
- B. Deploy a Fluent Bit DaemonSet to send application logs to Cloud Logging and review entries from the quiet periods.
- C. Instrument the Go application with Cloud Profiler and examine CPU-time flame graphs from the affected periods.
- D. Create a Cloud Monitoring dashboard that charts CPU usage for the application’s containers over time.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Instrument the Go application with Cloud Profiler and examine CPU-time flame graphs from the affected periods.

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

</details>

---

### Exam 4 · Q8

Your application exports OpenTelemetry spans to Cloud Trace. It reads W3C Trace Context from incoming HTTP requests and uses a parent-based sampler that honors the caller’s sampling decision. You need to capture the latency of one specific diagnostic request while keeping the normal sampling policy for other traffic. What should you do?

- A. Send the same request repeatedly from a development client until a trace for that request type appears.
- B. Send the request once and wait for Cloud Trace to capture traffic of that type automatically.
- C. Send the diagnostic request with a valid `traceparent` header whose sampled flag is set to `01`.
- D. Use the Cloud Trace API to add a diagnostic attribute to spans for the request.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Send the diagnostic request with a valid `traceparent` header whose sampled flag is set to `01`.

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

</details>

---

### Exam 4 · Q18

A Go web application running on Google Kubernetes Engine (GKE) is using more CPU and memory than usual. You need to identify the functions and call paths responsible for the highest CPU consumption and heap usage. What should you do?

- A. Install the Snapshot Debugger agent on the VM hosting the workload. Capture snapshots of slow functions and inspect their stack frames and local variables.
- B. Query the application logs in Cloud Logging. Use a Python script to subtract function entry timestamps from exit timestamps and rank the functions by duration.
- C. Configure an OpenTelemetry tracer provider to export spans to Cloud Trace. Review request and span latency in Trace Explorer to locate bottlenecks.
- D. Add the Cloud Profiler package to the Go application and start the profiling agent. Review the CPU time and heap flame graphs in the Google Cloud console.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Add the Cloud Profiler package to the Go application and start the profiling agent. Review the CPU time and heap flame graphs in the Google Cloud console.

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

</details>

---

### Exam 4 · Q32

You support a business-critical application running on Cloud Run. HTTP 500 responses are affecting production users. You need an automatic notification whenever more than 15% of the service’s requests return HTTP 500 within a specified time window. What should you do?

- A. Open the service’s Metrics tab in the Google Cloud console and refresh the error chart daily to check for breaches.
- B. Write a Cloud Run function that queries the Cloud Monitoring API and sends an alert when the threshold is exceeded. Invoke it daily with Cloud Scheduler.
- C. Write a Cloud Run function that queries the Cloud Monitoring API and sends an alert when the threshold is exceeded. Invoke it daily with Managed Service for Apache Airflow.
- D. Create a Cloud Monitoring alerting policy that evaluates the percentage of requests returning HTTP 500 over the specified window and sends a notification when it exceeds 15%.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Create a Cloud Monitoring alerting policy that evaluates the percentage of requests returning HTTP 500 over the specified window and sends a notification when it exceeds 15%.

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

</details>

---

### Exam 4 · Q35

You lead development of a retail application that uses Cloud Run and Firestore in Datastore mode. The web UI must show available products when users open it and let them browse the entire catalog. The initial implementation fetches every available product for each catalog request.

Several months after launch, Cloud Run instances exceed their memory limits and return HTTP 500 errors during busy periods. Datastore entity reads spike at the same time. Which change reduces memory pressure and unnecessary reads while preserving access to the full catalog?

- A. Paginate the product query using Datastore cursors.
- B. Paginate the product query using integer offsets.
- C. Add a result limit to the product query.
- D. Increase the Cloud Run service’s memory limit.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Paginate the product query using Datastore cursors.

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

</details>

---

### Exam 4 · Q37

A Java application runs on Cloud Run and needs to connect to a Cloud SQL database. A regulatory requirement specifies that the application must use the instance’s private IP address. Which configuration gives the Cloud Run service the required network path?

- A. Configure the application to connect through a Cloud SQL Auth Proxy instance.
- B. Add the Cloud SQL instance to the Cloud Run service’s Cloud SQL connections settings.
- C. Configure the Cloud Run service to use a Serverless VPC Access connector on a VPC network that can reach the Cloud SQL instance.
- D. Configure the application to use the Cloud SQL Java Connector.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Configure the Cloud Run service to use a Serverless VPC Access connector on a VPC network that can reach the Cloud SQL instance.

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

</details>

---

### Exam 4 · Q39

A new regulation requires your organization to send a copy of selected application logs to a separate Google Cloud project whose log readers are restricted to the security team. The application project must continue storing those logs through its existing routing. What should you do?

- A. Run a job that copies entries from the application project’s `_Required` log bucket to a log bucket in the security project.
- B. Run a job that copies System Event audit logs from the application project’s `_Required` log bucket to a log bucket in the security project.
- C. Change the application project’s `_Default` sink to route entries to a log bucket in the security project.
- D. Create a user-defined log bucket in the security project. Create a filtered Cloud Logging sink in the application project that routes the selected entries to that bucket.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Create a user-defined log bucket in the security project. Create a filtered Cloud Logging sink in the application project that routes the selected entries to that bucket.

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

</details>

---

### Exam 4 · Q46

An application on Google Kubernetes Engine (GKE) uses a logging library to write to standard output. You need the application logs to reach Cloud Logging and include metadata about each request. Which approach requires the least setup?

- A. Replace the current logging library with a Cloud Logging client library and configure the application to write log entries directly to Cloud Logging.
- B. Install Fluent Bit on every GKE node and configure it to forward all logs under `/var/log`.
- C. Configure the existing logger to write CSV records to standard output and include the request metadata in each record.
- D. Configure the existing logger to write one JSON object per line to standard output and include the request metadata in each object.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Configure the existing logger to write one JSON object per line to standard output and include the request metadata in each object.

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

</details>

---

### Exam 4 · Q48

Your online gaming platform runs as a set of microservices on Google Kubernetes Engine (GKE). Players are reporting on social media that certain URLs take a long time to load. You need to identify slow HTTP requests and determine which operations along each request’s path contribute to the delay. What should you do?

- A. Configure workload metrics with `kubectl` and send metrics from all Pods to Cloud Monitoring. Build a custom dashboard to investigate performance bottlenecks.
- B. Instrument the microservices with OpenTelemetry tracing and export their spans to Cloud Trace. Use Trace Explorer to find slow requests and inspect their spans.
- C. Write each request’s HTTP method and URL path to standard output. Use the Log Router to route the container logs to Cloud Logging, then filter by method and path to evaluate latency.
- D. Run `tcpdump` on the GKE nodes to capture traffic over an extended period. Analyze the captures in Wireshark to investigate the delays.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Instrument the microservices with OpenTelemetry tracing and export their spans to Cloud Trace. Use Trace Explorer to find slow requests and inspect their spans.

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

</details>

---

### Exam 4 · Q49

You need to load-test REST API endpoints on Cloud Run that accept HTTP POST requests. The test must generate requests from multiple concurrent threads, send traffic from multiple source IP addresses, and let you increase the load by adding test instances. Which setup follows Google-recommended practices?

- A. Package cURL and the test plan in a container image. Run one copy of the container on each VM in a managed instance group.
- B. Pull a distributed load-testing framework’s container image into Cloud Shell. Start several copies of the container in sequence to increase the request volume.
- C. Package cURL and the test plan in a container image. Run one copy of the container on each VM in an unmanaged instance group.
- D. Run a distributed load-testing framework on a private Google Kubernetes Engine (GKE) cluster. Scale the worker Pods to increase load and configure their egress to use multiple source IP addresses.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Run a distributed load-testing framework on a private Google Kubernetes Engine (GKE) cluster. Scale the worker Pods to increase load and configure their egress to use multiple source IP addresses.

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

</details>

---

### Exam 4 · Q50

Your team is building a web application on Cloud Run that reads images from a private Cloud Storage bucket. You need to grant the application IAM read access and protect the bucket against accidental public exposure. Which configuration follows Google-recommended security practices?

- A. Have the application retrieve images through signed URLs. Attach a dedicated user-managed service account to the Cloud Run service and grant it Storage Object Viewer on the bucket.
- B. Enforce public access prevention on the bucket and grant Storage Object Viewer on the bucket to the Compute Engine default service account.
- C. Enforce public access prevention on the bucket. Attach a dedicated user-managed service account to the Cloud Run service and grant it Storage Object Viewer on the bucket.
- D. Have the application retrieve images through signed URLs and grant Storage Object Viewer on the bucket to the Compute Engine default service account.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Enforce public access prevention on the bucket. Attach a dedicated user-managed service account to the Cloud Run service and grant it Storage Object Viewer on the bucket.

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

</details>

---

### Exam 4 · Q54

You administer Google Kubernetes Engine (GKE) clusters enrolled in a release channel. You need to receive notifications when a new version becomes available in that channel or when Google publishes a security bulletin that affects one of your clusters. What should you do?

- A. Query the GKE API for versions available in each cluster’s location and release channel.
- B. Configure GKE cluster notifications to publish to a Pub/Sub topic and receive the events through a subscription.
- C. Schedule a BigQuery query against the `google_cloud_release_notes` dataset to look for GKE upgrade and security announcements.
- D. Subscribe to the GKE release notes feed and configure your feed reader to send a daily digest.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Configure GKE cluster notifications to publish to a Pub/Sub topic and receive the events through a subscription.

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

</details>

---

### Exam 4 · Q56

Your retail application runs on Cloud Run and stores its product catalog in Firestore. The storefront currently loads the full catalog in one request. During busy periods, Firestore query volume spikes and Cloud Run terminates instances with `HTTP 500: Container instances are exceeding memory limits` errors.

You need to reduce per-request memory use and avoid reading products that shoppers never view. Shoppers must still be able to browse the entire catalog. What should you do?

- A. Create a custom Firestore index for the product catalog query.
- B. Paginate the product catalog query by using an integer offset for each page.
- C. Increase the memory limit for the Cloud Run service.
- D. Paginate the product catalog query with a result limit and a cursor marking the end of the previous page.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Paginate the product catalog query with a result limit and a cursor marking the end of the previous page.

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

</details>

---

### Exam 4 · Q57

You’re developing a C++ microservice that depends on several libraries built by your team. You need to package the service and its dependencies in a container and run it on Google Cloud without managing servers or a Kubernetes cluster. How should you deploy it?

- A. Deploy the microservice from source as a Cloud Run function using a managed language runtime.
- B. Build the container image in Cloud Shell and deploy it to a Google Kubernetes Engine (GKE) Standard cluster.
- C. Build the container image in Cloud Shell and run it on a Compute Engine VM that uses Container-Optimized OS.
- D. Build a custom container image with Cloud Build and deploy it as a Cloud Run service.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Build a custom container image with Cloud Build and deploy it as a Cloud Run service.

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

</details>

---

### Exam 5 · Q7

Your application receives a high volume of stock-price updates through Pub/Sub and writes them to a shared in-memory database. Each message contains a stock symbol, a price, and the update timestamp. A downstream trading service reads the latest stored price for each symbol.

The subscriber atomically updates a price only when the incoming timestamp is newer than the stored timestamp. You want high throughput, low delivery latency, and subscriber-controlled flow control. How should you configure the subscription?

- A. Create a push subscription with exactly-once delivery enabled.
- B. Create a pull subscription with message ordering and exactly-once delivery disabled.
- C. Create a pull subscription with exactly-once delivery enabled.
- D. Create a push subscription with message ordering and exactly-once delivery disabled.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Create a pull subscription with message ordering and exactly-once delivery disabled.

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

</details>

---

### Exam 5 · Q8

Your application runs on Google Kubernetes Engine (GKE), and its containers have configured memory limits. You want an alert when the application’s average container memory utilization drops below 20% or rises above 80% of those limits. How should you configure the alert?

- A. Create a metric-based alerting policy in Cloud Monitoring. Evaluate the application’s average container memory utilization and notify the team when either threshold is crossed.
- B. Schedule a Cloud Run function to query the Monitoring API once an hour and send an alert when the average is outside the range.
- C. Schedule a Cloud Run function to run `kubectl top` across the cluster, calculate average memory usage, and email the team when it is outside the range.
- D. Write a script that collects operating system memory usage from the GKE nodes and emails the team when the average is outside the range.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Create a metric-based alerting policy in Cloud Monitoring. Evaluate the application’s average container memory utilization and notify the team when either threshold is crossed.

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

</details>

---

### Exam 5 · Q10

Your Go web application runs on Google Kubernetes Engine (GKE). After noticing an increase in CPU and memory utilization, you need to identify which functions account for the most CPU time and in-use Go heap memory. What should you do?

- A. Initialize the Cloud Profiler agent in the Go application. Review the CPU time and heap flame graphs in the Google Cloud console.
- B. Collect application logs with a Cloud Logging query. Use a Python script to compare function start and end timestamps and rank functions by elapsed time.
- C. Instrument the application with OpenTelemetry tracing and export spans to Cloud Trace. Use Trace Explorer to identify the functions with the highest span latency.
- D. Add log statements that record each function call, redeploy the application, and compare function call counts.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Initialize the Cloud Profiler agent in the Go application. Review the CPU time and heap flame graphs in the Google Cloud console.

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

</details>

---

### Exam 5 · Q12

Your application consumes Pub/Sub messages to maintain current stock prices in an in-memory database. Each message contains a stock symbol, a price, and the update timestamp. A downstream trading service reads the latest stored price for each symbol.

You need Pub/Sub to deliver updates for each symbol in the order it receives them, while allowing updates for different symbols to be processed independently. How should you configure delivery?

- A. Create a push subscription with message ordering and exactly-once delivery disabled.
- B. Create a push subscription and enable exactly-once delivery.
- C. Create a pull subscription with message ordering and exactly-once delivery disabled.
- D. Enable message ordering on a pull subscription and have publishers set the stock symbol as the ordering key.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Enable message ordering on a pull subscription and have publishers set the stock symbol as the ordering key.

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

</details>

---

### Exam 5 · Q13

Your ecommerce services call a Cloud Run function to send order confirmations through a third-party email provider. After a marketing campaign launches, some calls to the function return HTTP 500 errors, and customers report missing confirmations. How should you redesign email delivery to minimize lost requests during traffic spikes and transient failures?

- A. Have each calling service retry failed invocations of the function every second.
- B. Store each email request in Memorystore, then call the function directly so it can retrieve the request and send the email.
- C. Increase the function’s timeout to nine minutes so it has more time to contact the email provider.
- D. Publish each email request to a Pub/Sub topic. Configure a Pub/Sub trigger with retries enabled to invoke the Cloud Run function.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Publish each email request to a Pub/Sub topic. Configure a Pub/Sub trigger with retries enabled to invoke the Cloud Run function.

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

</details>

---

### Exam 5 · Q19

Your application streams user behavior events to BigQuery using the BigQuery Storage Write API. If the writer loses its connection before receiving an acknowledgment, it must be able to retry the same append without inserting the batch twice. You want to use the simplest approach supported by the API. What should you do?

- A. Append events to the default write stream and retry failed requests.
- B. Publish events to Pub/Sub and use a Cloud Run function to remove duplicates before writing to BigQuery.
- C. Send events through a Kafka cluster and use a stable UUID as the key for each event.
- D. Create a committed write stream and supply an explicit offset for every append. Retry the same batch at the same offset.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Create a committed write stream and supply an explicit offset for every append. Retry the same batch at the same offset.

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

</details>

---

### Exam 5 · Q20

Your mobile game uses Firebase, Firestore, and Cloud Run functions. During a recent traffic surge, Firestore API calls returned HTTP `429 RESOURCE_EXHAUSTED`. The game has stabilized, and your incident review confirmed that the requests exceeded a project quota eligible for an increase. Another marketing campaign starts next week. You need more quota headroom and a retry strategy that limits additional load. What should you do?

- A. Request an increase to the affected quota and retry failed calls after a fixed delay.
- B. Optimize Firestore queries to reduce reads and writes, and retry transient failures using exponential backoff.
- C. Optimize Firestore queries to reduce reads and writes, and retry failed calls after a fixed delay.
- D. Request an increase to the affected quota and retry transient failures using exponential backoff.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Request an increase to the affected quota and retry transient failures using exponential backoff.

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

</details>

---

### Exam 5 · Q24

Your team publishes microservice images to Artifact Registry and deploys them to Google Kubernetes Engine (GKE). After a rollout, the application stops behaving as expected. You run `kubectl get pods` and see `CrashLoopBackOff` in the `STATUS` column for one Pod. What should you do first to determine why its container keeps restarting?

- **A.** Run `gcloud projects get-iam-policy PROJECT_ID` for the project that hosts Artifact Registry. Check whether the node pool’s service account has `roles/artifactregistry.reader`.
- **B.** In Cloud Logging, query the project that hosts the cluster’s VPC for denied egress to the IP range used by Private Google Access.
- **C.** Run `kubectl exec -it POD_NAME -- /bin/bash` to open a shell in the affected container. Inspect `/var/log/messages` for errors.
- **D.** Run `kubectl logs POD_NAME --previous` to retrieve the logs from the last terminated container instance. Review them for errors that explain why it exited.

<details><summary>Answer &amp; explanation</summary>

**Correct:** **D.** Run `kubectl logs POD_NAME --previous` to retrieve the logs from the last terminated container instance. Review them for errors that explain why it exited.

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

</details>

---

### Exam 5 · Q25

Your team uses Cloud Build to build and test container images, stores them in Artifact Registry, and deploys them to a Cloud Run service. You need Cloud Run to reject any image that has not passed the required tests. Which approach enforces this requirement with the least operational overhead?

- **A.** Deploy a tagged Cloud Run revision with no service traffic. Test it at its revision-specific URL, then route service traffic to the revision if it passes.
- **B.** Provision a Google Kubernetes Engine (GKE) cluster. Confirm that the image passed all required tests, then deploy it to the cluster.
- **C.** Generate build provenance in Cloud Build. Confirm that the image passed all required tests, then deploy it to Cloud Run.
- **D.** Enable Binary Authorization for the Cloud Run service. Create an attestation for each image after it passes all required tests, and enforce a policy that requires the attestation at deployment.

<details><summary>Answer &amp; explanation</summary>

**Correct:** **D.** Enable Binary Authorization for the Cloud Run service. Create an attestation for each image after it passes all required tests, and enforce a policy that requires the attestation at deployment.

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

</details>

---

### Exam 5 · Q26

You are building an internal web application for a company that uses Google Workspace. Authorized employees must be able to sign in with their existing work accounts. The application must scale with demand, and your team wants to minimize the infrastructure and authentication code it maintains. Which two actions should you take? **(Choose two.)**

- **A.** Provision a Compute Engine VM in a VPC, install a web server, and deploy the application to the VM.
- **B.** Store user records and password hashes in Cloud SQL, and build a sign-in page that checks employee credentials.
- **C.** Configure Identity-Aware Proxy (IAP) for the application and grant `roles/iap.httpsResourceAccessor` to authorized employees.
- **D.** Configure Identity-Aware Proxy (IAP) for the application and grant `roles/iap.tunnelResourceAccessor` to authorized employees.
- **E.** Package the application as a container image and deploy it as a Cloud Run service.

<details><summary>Answer &amp; explanation</summary>

**Correct:** **C.** Configure Identity-Aware Proxy (IAP) for the application and grant `roles/iap.httpsResourceAccessor` to authorized employees. **|** **E.** Package the application as a container image and deploy it as a Cloud Run service.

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

</details>

---

### Exam 5 · Q28

A recently migrated media application stores videos and images in Cloud Storage. After the application goes viral, users report intermittent failures, and the number of HTTP `429 Too Many Requests` responses from the Cloud Storage APIs rises tenfold. You need the application to recover from these errors and remain stable during future traffic spikes. What should you do?

- **A.** Configure the application to retry Cloud Storage requests that receive HTTP 429, using exponential backoff between attempts.
- **B.** Move the videos and images to Firestore and replace the application’s Cloud Storage calls with Firestore operations.
- **C.** Refactor the application to eliminate unnecessary Cloud Storage API calls and reduce its overall request volume.
- **D.** Compress the videos and images to reduce storage and bandwidth usage, and add a custom limit on concurrent Cloud Storage API calls.

<details><summary>Answer &amp; explanation</summary>

**Correct:** **A.** Configure the application to retry Cloud Storage requests that receive HTTP 429, using exponential backoff between attempts.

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

</details>

---

### Exam 5 · Q32

Your team develops an App Engine application backed by Cloud SQL for PostgreSQL. Before deploying a new version to the shared development environment, you want to test the code locally against the Cloud SQL instance. Traffic from your workstation to Cloud SQL must be encrypted, the connection must be authorized through IAM, and the application must authenticate to PostgreSQL. What should you do before starting the local development server?

- **A.** Run HAProxy and the Cloud SQL Auth Proxy on a Compute Engine VM. Authorize the proxy using the VM’s service account and point the local application at the VM’s IP address.
- **B.** Install PostgreSQL on your workstation and start a local database. Configure the application to connect to that database on `localhost`.
- **C.** Install and start the Cloud SQL Auth Proxy on your workstation, targeting the Cloud SQL instance. Configure the application to connect to the proxy on `localhost`.
- **D.** Point the local application directly at the Cloud SQL instance’s private IP address. Encrypt database fields before writing them and store the decryption key in an App Engine environment variable.

<details><summary>Answer &amp; explanation</summary>

**Correct:** **C.** Install and start the Cloud SQL Auth Proxy on your workstation, targeting the Cloud SQL instance. Configure the application to connect to the proxy on `localhost`.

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

</details>

---

### Exam 5 · Q33

You are load-testing a public web application through its default Cloud Run `run.app` URL. The service responds normally at low request rates, but latency rises and requests start failing under sustained heavy load. What should you check first, and what should you change if that check confirms a capacity limit?

- **A.** Compare the Cloud Run instance count during the test with the configured maximum. Increase the maximum if the service is reaching that limit.
- **B.** Check whether Cloud Armor is treating the test traffic as a distributed denial-of-service attack. Disable the relevant Cloud Armor policies if they are blocking requests.
- **C.** Confirm the traffic spike in Cloud Monitoring. If needed, split traffic and send some requests to an earlier Cloud Run revision.
- **D.** Check the Cloud Run minimum instance setting. If needed, raise it to match the number of virtual users in the load test.

<details><summary>Answer &amp; explanation</summary>

**Correct:** **A.** Compare the Cloud Run instance count during the test with the configured maximum. Increase the maximum if the service is reaching that limit.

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

</details>

---

### Exam 5 · Q39

You are developing a discussion portal on Cloud Run. An incoming request passes through several microservices before the portal returns a response, and some services query databases along the way. You plan to load-test the portal and need to identify which parts of the request path slow down under load. What should you do?

- A. Add a time series of per-service elapsed times to each response. Use Observability Analytics in Cloud Logging to build a heatmap of potential bottlenecks.
- B. Expose per-service latency metrics for requests. Use Google Cloud Managed Service for Prometheus to scrape and analyze the metrics.
- C. Capture distributed traces in Cloud Trace for requests sent by the load-test clients. Inspect the timing of spans across the microservices.
- D. Add log statements that record elapsed time at each service. Analyze the resulting logs and metrics in BigQuery.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Capture distributed traces in Cloud Trace for requests sent by the load-test clients. Inspect the timing of spans across the microservices.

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

</details>

---

### Exam 5 · Q41

You are building an application that resizes, crops, and watermarks images. It must coordinate those processing steps, handle large volumes of images efficiently, and let your team inspect workflow runs and diagnose failures. Which solution automates the processing and monitoring with the least operational effort?

- **A.** Coordinate the image-processing steps with Managed Service for Apache Airflow. Use Managed Service for Apache Spark to monitor and analyze workflow runs.
- **B.** Deploy the image-processing operations on Cloud Run and expose them through Apigee. Use Cloud Logging to review the processing activity.
- **C.** Configure Cloud Build to invoke Cloud Run functions for the image-processing operations. Use Cloud Monitoring to track the workflow.
- **D.** Coordinate the image-processing operations with Workflows. Use Cloud Logging to monitor workflow executions.

<details><summary>Answer &amp; explanation</summary>

**Correct:** **D.** Coordinate the image-processing operations with Workflows. Use Cloud Logging to monitor workflow executions.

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

</details>

---

### Exam 5 · Q46

Your team is preparing to use AlloyDB for PostgreSQL as the database backend for an upcoming application release. The application currently runs in a different Google Cloud project and Virtual Private Cloud (VPC) network from the AlloyDB instances. You need secure connectivity while keeping the application and database in separate projects. You want to follow Google-recommended practices and minimize ongoing operational effort. How should you configure the network?

- A. Run the AlloyDB Auth Proxy and configure the application project’s firewall to allow outbound connections to port `5433`.
- B. Create a service account in the AlloyDB project. Pass its JSON key to the AlloyDB Auth Proxy by using `--credentials-file`.
- C. Ask the database team to provision AlloyDB in the same project and VPC network as the application.
- D. Set up a Shared VPC host project. Attach the application project and the AlloyDB project as service projects.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Set up a Shared VPC host project. Attach the application project and the AlloyDB project as service projects.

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

</details>

---

### Exam 5 · Q58

You are building an API on the current stable release of Python 3. The API must securely and reliably create, read, update, and delete records in a production Cloud SQL database. You want to minimize implementation and maintenance effort. What should you do?

- A. Connect the API to Cloud SQL by using the Cloud SQL Python Connector with a compatible database driver.
    Grant the application’s service account an IAM role that includes `cloudsql.instances.connect`.
- B. Use Managed Service for Apache Airflow to manage the Python application’s connection to Cloud SQL.
    Grant the application’s service account the Composer Worker role (`roles/composer.worker`).
- C.Use the Cloud SQL Admin API to connect the Python application to the database.
    Grant the application’s service account an IAM role that includes `cloudsql.instances.login`.
- D. Use a Cloud SQL emulator from Cloud Shell to connect to the production database.
    Grant the user an IAM role that includes `cloudsql.instances.login`.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Connect the API to Cloud SQL by using the Cloud SQL Python Connector with a compatible database driver.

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

</details>

---

### Exam 5 · Q59

An on-premises containerized service runs on the current stable release of Python 3 and is available only to users in the United States. It receives heavy traffic during the day and no traffic overnight. You need to migrate the service to Google Cloud and track application errors in Error Reporting. Which approach minimizes cost and effort?

- A. Deploy the container to a GKE Autopilot cluster. Configure the application to write errors to standard error.
- B. Deploy the container to Cloud Run. Configure the application to stream errors to a Cloud Storage bucket.
- C. Deploy the container to a GKE Autopilot cluster. Configure the application to write errors to a Cloud Storage bucket.
- D. Deploy the container to Cloud Run. Configure the application to write errors to standard error.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Deploy the container to Cloud Run. Configure the application to write errors to standard error.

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

</details>

---

### Exam 6 · Q2

Your company replaced its monolithic e-commerce application with microservices on Google Kubernetes Engine (GKE). GKE already forwards the containers’ plain-text application logs to Cloud Logging. Your team wants to search new log entries by fields such as order ID and event type and make those fields available for custom indexing. What should you do with the least effort?

- A. Configure each microservice to write one single-line JSON object per log entry to `stdout` or `stderr`.
- B. Ask the SRE team to enable Google Cloud Managed Service for Prometheus on the GKE cluster.
- C. Add OpenTelemetry instrumentation libraries to each microservice.
- D. Write application logs to an `emptyDir` volume and use a sidecar to forward the files’ contents to the Cloud Logging API.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Configure each microservice to write one single-line JSON object per log entry to `stdout` or `stderr`.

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

</details>

---

### Exam 6 · Q3

You are preparing to load-test a Cloud Run service with traffic that spikes over a few seconds. You need to calculate request counts and latency statistics for each one-second interval from the service’s request logs. The platform team requires analytics to stay disabled on the existing Cloud Logging bucket. Which approach requires the least setup?

- A. Filter the service’s request logs in Logs Explorer and use its histogram to analyze each second.
- B. Estimate per-second request counts and latency from the summary charts in Cloud Monitoring.
- C. Create a Log Router sink with an inclusion filter for the service’s request logs. Route the matching entries to BigQuery and aggregate them by second.
- D. Route the request logs to Pub/Sub, process them with Dataflow, and write them to Cloud SQL for PostgreSQL for analysis.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Create a Log Router sink with an inclusion filter for the service’s request logs. Route the matching entries to BigQuery and aggregate them by second.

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

</details>

---

### Exam 6 · Q22

Your Cloud Run service uses the built-in Cloud SQL integration to connect to a Cloud SQL instance in another project. The service account belongs to the Cloud Run project and already has the Cloud SQL Client role in the database project. The connection fails with a Cloud SQL Admin API enablement error, even though the API is enabled in the database project. What should you do?

- A. Ensure the Cloud SQL Admin API is enabled in both the Cloud Run project and the Cloud SQL instance project.
- B. Request a higher Cloud SQL Admin API quota for the Cloud SQL Auth Proxy.
- C. Grant the Cloud Run service account another IAM role that includes `cloudsql.instances.connect` in the database project.
- D. Migrate the Cloud SQL instance to the project that hosts the Cloud Run service.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Ensure the Cloud SQL Admin API is enabled in both the Cloud Run project and the Cloud SQL instance project.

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

</details>

---

### Exam 6 · Q27

Your team tests microservices on developer workstations before deploying them to Cloud Run. The services use a Cloud SQL instance whose public IP address was removed. Your workstation has no private route into the VPC, but you need to query the current database for local tests. How should you connect while keeping Cloud SQL private?

- A. Add your workstation’s public IP address to the Cloud SQL instance’s authorized networks.
- B. Run the Cloud SQL Auth Proxy on an internal Compute Engine VM in the VPC connected to Cloud SQL. Use SSH over Identity-Aware Proxy (IAP) TCP forwarding to reach the proxy from your workstation.
- C. Start a client VPN tunnel from your workstation directly to a Cloud VPN gateway and connect to the instance’s private IP address.
- D. Export the database to Cloud Storage and import the export into a local database for testing.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Run the Cloud SQL Auth Proxy on an internal Compute Engine VM in the VPC connected to Cloud SQL. Use SSH over Identity-Aware Proxy (IAP) TCP forwarding to reach the proxy from your workstation.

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

</details>

---

### Exam 6 · Q28

Your Cloud Run application handles a high volume of production traffic. You need to release a new version at the existing service endpoint while limiting the impact of any regression. You also need a quick way to restore traffic to the stable version. Which deployment strategy should you use?

- A. Test the changes locally with a Cloud Run emulator, then deploy the new version to the production service.
- B. Run automated tests in Cloud Build, then send 100% of production traffic to the new version when the tests pass. Roll back if issues appear.
- C. Deploy a new revision of the existing Cloud Run service and send it a small percentage of production traffic. Increase its share to 100% in stages if performance meets expectations.
- D. Deploy the new version as a separate Cloud Run service. Use Cloud Load Balancing to send it a percentage of traffic and increase that share gradually to 100%.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Deploy a new revision of the existing Cloud Run service and send it a small percentage of production traffic. Increase its share to 100% in stages if performance meets expectations.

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

</details>

---

### Exam 6 · Q29

You are building a shopping cart for an e-commerce site. A signed-in shopper can add an item on a phone and then open the cart on a desktop. Both clients must see the same cart, and a fresh read must reflect the latest committed changes. How should you store the carts?

- A. Store carts in a Spanner table and use each shopper’s encrypted password as the primary key.
- B. Store carts in a dedicated Memorystore for Redis instance and use each shopper’s IP address as the key.
- C. Store the cart contents in a `shopping-cart` HTTP cookie on each client.
- D. Store one cart document per shopper in a shared Firestore database and use the shopper’s stable account ID as the document ID.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Store one cart document per shopper in a shared Firestore database and use the shopper’s stable account ID as the document ID.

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

</details>

---

### Exam 6 · Q32

You are developing an ecommerce application that runs on Cloud Run. The application needs to connect to a Cloud SQL instance in a separate Google Cloud project. The instance has no public IP address, and its VPC is dedicated to databases and must remain isolated from the application VPC.

How should you connect the application to the database?

- A. Create a subnet in the application VPC and use it for a Serverless VPC Access connector. Configure a Cloud SQL connection for Cloud Run and use a Cloud SQL language connector.
- B. Create a Private Service Connect endpoint in the application VPC. Attach Cloud Run to that VPC through Serverless VPC Access and connect using a Cloud SQL language connector.
- C. Configure private services access in the application VPC. Configure a Cloud SQL connection for Cloud Run and use a Cloud SQL language connector.
- D. Configure VPC Network Peering between the application and database VPCs. Configure Cloud Run to use the instance’s internal IP address and connect using a Cloud SQL language connector.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Create a Private Service Connect endpoint in the application VPC. Attach Cloud Run to that VPC through Serverless VPC Access and connect using a Cloud SQL language connector.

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

</details>

---

### Exam 6 · Q36

Your application uses the Cloud SQL Auth Proxy to connect to a Cloud SQL for PostgreSQL instance. The instance has both a public IP address and a private IP address configured through private services access. The proxy runs in a different VPC, and you have verified that its host can reach the instance’s private IP address. The proxy currently connects over the public IP, but your security requirements mandate using the private IP.

What should you do?

- A. Grant your user account an IAM role that allows it to connect to the Cloud SQL instance.
- B. Configure VPC Network Peering between the proxy’s VPC and the VPC associated with the Cloud SQL instance.
- C. Run the Cloud SQL Auth Proxy as a background service.
- D. Restart the Cloud SQL Auth Proxy with the `--private-ip` option.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Restart the Cloud SQL Auth Proxy with the `--private-ip` option.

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

</details>

---

### Exam 6 · Q38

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

- A. Run this command in Cloud Shell.
      
            1. gcloud logging read 'resource.type="k8s_node"
        2. labels."compute.googleapis.com/resource_name" = "gke-tpu-9243ec28.*"
        3. log_id("stdout")'
- B. Apply this filter in Logs Explorer.
      
            1. resource.type="k8s_container"
        2. labels."k8s-pod/batch_kubernetes_io/job-name" = "my-training-job"
        3. log_id("stdout")
- C. Apply this filter in Logs Explorer.
      
            1. resource.type="k8s_container"
        2. labels."compute.googleapis.com/resource_name" =~ "gke-tpu-9243ec28.*"
        3. log_id("stdout")
- D. Run this command in Cloud Shell.
      
            1. gcloud logging read 'resource.type="k8s_node"
        2. labels."k8s-pod/batch_kubernetes_io/job-name" = "my-training-job"
        3. log_id("stdout")'

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Apply this filter in Logs Explorer.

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

</details>

---

### Exam 6 · Q39

A Cloud Run service uses the built-in Cloud SQL connection to access a Cloud SQL for PostgreSQL instance running Enterprise edition. The database can accept the additional connections, but each Cloud Run instance needs to open more than 100 simultaneous connections to the same database.

What should you do?

- A. Upgrade the database instance to Cloud SQL Enterprise Plus edition.
- B. Increase the PostgreSQL `max_connections` flag on the database instance.
- C. Deploy the Cloud SQL Auth Proxy as a sidecar and route the application’s database connections through it.
- D. Request a higher queries-per-minute quota for the Cloud SQL Admin API.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Deploy the Cloud SQL Auth Proxy as a sidecar and route the application’s database connections through it.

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

</details>

---

### Exam 6 · Q53

Your ecommerce application runs on Google Kubernetes Engine (GKE) behind Cloud Load Balancing. To process customer requests, it calls third-party APIs for credit card processing, shipping, and inventory.

![Diagram: a computer sends requests to Cloud Load Balancing, then to an app on GKE, which calls three external APIs: Inventory, Shipping and Credit Card Processing](assets/img/gpcde/e6q53-ecommerce-apis.jpg)

Customers report intermittent slow responses. The application currently emits no application metrics. You need to determine whether slow requests spend most of their time in your code or waiting for a particular third-party API.

What should you do?

- A. Modify the application to read the `X-Cloud-Trace-Context` header and forward it in calls to downstream services.
- B. Install the Ops Agent inside the application container and configure it to collect application metrics.
- C. Enable Google Cloud Managed Service for Prometheus on the GKE cluster to collect application metrics.
- D. Add the OpenTelemetry SDK for the application’s language and instrument its request handlers and outbound API calls.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Add the OpenTelemetry SDK for the application’s language and instrument its request handlers and outbound API calls.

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

</details>

---

### Exam 6 · Q55

You are containerizing a web application for deployment on Google Cloud behind a global external Application Load Balancer. Users must sign in before reaching the application, and your team has no time to build a sign-in flow. You want to terminate client HTTPS at the load balancer and use managed services wherever possible, including for certificate renewal.

What should you do?

- A. Deploy the container on Google Kubernetes Engine (GKE) and configure an NGINX Ingress Controller to authenticate users through an external identity provider.
- B. Deploy the container on Compute Engine and configure Cloud Endpoints to validate authentication tokens on requests to the application.
- C. Deploy the container on GKE, enable Identity-Aware Proxy (IAP) on the load balancer’s backend service, and attach a Google-managed certificate to its HTTPS frontend.
- D. Deploy the container on GKE and configure cert-manager to obtain and renew TLS certificates for the application’s hostname.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Deploy the container on GKE, enable Identity-Aware Proxy (IAP) on the load balancer’s backend service, and attach a Google-managed certificate to its HTTPS frontend.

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

</details>

---

### Exam 6 · Q56

Your ecommerce platform runs as microservices on Google Cloud. When a customer places an order, a microservice invokes a Cloud Run function over HTTP. The function sends the confirmation email through a third-party email provider.

After a marketing campaign launches, some customers report missing confirmations. The calling services are receiving HTTP `500` responses from the function. You need to minimize the loss of email requests when a send attempt fails.

What should you do?

- A. Store each email request in Memorystore and then invoke the Cloud Run function over HTTP. Have the function retrieve the stored details and send the email.
- B. Keep invoking the Cloud Run function over HTTP. Retry each failed invocation at one-second intervals from the calling service.
- C. Publish each email request to a Pub/Sub topic. Configure an authenticated push subscription to invoke the Cloud Run function.
- D. Increase the Cloud Run function’s request timeout to nine minutes. Keep sending each email request directly to the function over HTTP.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Publish each email request to a Pub/Sub topic. Configure an authenticated push subscription to invoke the Cloud Run function.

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

</details>

---

### Exam 6 · Q62

You are developing an online gaming platform that runs as microservices on Google Kubernetes Engine (GKE). Players report on social media that some parts of the game take a long time to load. You need to investigate individual slow HTTP requests and identify which operations across services contribute most to each request’s latency.

What should you do?

- A. Use `kubectl` to configure workload metrics collection for all Pods. Send the metrics to Cloud Monitoring and build a custom dashboard to investigate performance bottlenecks.
- B. Instrument the microservices with OpenTelemetry, export their traces to Cloud Trace, and use Trace Explorer to inspect slow requests.
- C. Write HTTP methods, paths, and request durations to standard output. Route the container logs to a Cloud Logging bucket and filter the entries by method and path.
- D. Install `tcpdump` on the GKE nodes and capture network traffic over an extended period. Inspect the capture files in Wireshark to investigate the delays.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Instrument the microservices with OpenTelemetry, export their traces to Cloud Trace, and use Trace Explorer to inspect slow requests.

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

</details>

---

### Exam 6 · Q65

Your application runs on Google Kubernetes Engine (GKE) and writes logs to standard output using its existing logging library. GKE workload logging is enabled. You need the logs in Cloud Logging, with request metadata such as request IDs available as fields you can filter in Logs Explorer.

What should you do with the least configuration effort?

- A. Deploy a separate Fluent Bit agent on each GKE node. Configure it to collect logs under `/var/log` and forward them to Cloud Logging.
- B. Replace the existing logger with the Cloud Logging client library. Send structured log entries with request metadata directly to Cloud Logging.
- C. Configure the existing logger to write CSV records to standard output. Add a column for each request attribute.
- D. Configure the existing logger to write one JSON object per line to standard output. Include request metadata as fields in each object.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Configure the existing logger to write one JSON object per line to standard output. Include request metadata as fields in each object.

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

</details>

---

### Exam 6 · Q85

You are preparing to deploy an application to Cloud Run. It currently writes plain-text log records to local files in its application directory. You want the records to appear in Cloud Logging while minimizing the amount of logging code you maintain.

What should you do?

- A. Serve the log files at `www.mycompany.com/logs`, then manually download them and upload them to Cloud Storage.
- B. Schedule a daily `cron` job to copy the local log files to Cloud Storage.
- C. Configure the existing application logger to write to standard output (`stdout`) and standard error (`stderr`).
- D. Add a Cloud Logging client library and use it to write log entries directly to Cloud Logging.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Configure the existing application logger to write to standard output (`stdout`) and standard error (`stderr`).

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

</details>

---

### Exam 6 · Q86

Your application runs on a Compute Engine VM that has only an internal IP address. It needs to call the Cloud Storage API without assigning an external IP address to the VM.

What should you do?

- A. Use VPC Network Peering to connect the VM’s VPC network to another VPC network.
- B. Enable Private Google Access on the subnet that contains the VM.
- C. Use Shared VPC to place the VM on a subnet in a host project.
- D. Configure Carrier Peering through a network service provider.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Enable Private Google Access on the subnet that contains the VM.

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

</details>

---

### Exam 6 · Q87

A Java application performs well in local tests but runs significantly slower after deployment to a Linux Compute Engine VM. You need to identify where the running application spends its time while making as few changes as possible.

What should you do?

- A. Open a Cloud Support case describing the performance difference between the local and deployed environments.
- B. Add timing log statements around selected parts of the application and analyze the entries in Cloud Logging.
- C. Use Cloud Debugger snapshots to inspect the application’s state at a specific point in execution.
- D. Enable Cloud Profiler for the application and examine its function-level time profiles.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Enable Cloud Profiler for the application and examine its function-level time profiles.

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

</details>

---

### Exam 6 · Q88

Your ecommerce application runs on Cloud Run and uses Memorystore for Redis to cache session and customer information for checkout. The deployed revision previously connected to Redis through a Serverless VPC Access connector. The VPC denies connector egress to application destinations unless a higher-priority rule allows it.

During a browser sign-in test, the application returns a `502 Bad Gateway` response. The application logs show that its TCP connection to the Redis endpoint timed out.

What caused the Redis connection failure?

- A. An infrastructure update removed the firewall rule allowing connector egress to the Redis IP address and port.
- B. The connector uses a dedicated subnet with an IP range separate from the Redis endpoint.
- C. The attached Serverless VPC Access connector is in a different region from the Cloud Run service.
- D. The Memorystore for Redis instance has only a private IP address.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. An infrastructure update removed the firewall rule allowing connector egress to the Redis IP address and port.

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

</details>

---

### Exam 6 · Q91

Your authentication and audit services currently run on the same Compute Engine VM. To handle a large increase in audit traffic, you plan to move them into separate VM pools and use Pub/Sub to deliver audit events from the authentication service to the audit service.

All audit workers perform the same processing. Each worker must initiate message retrieval and cap the number of unacknowledged messages it holds during a burst.

How should you configure Pub/Sub so the system scales efficiently?

- A. Create one topic per authentication VM and one push subscription per topic.
- B. Create one shared topic and one pull subscription for the audit VM pool.
- C. Create one shared topic and one push subscription for the audit VM pool.
- D. Create one shared topic and a separate pull subscription for each audit VM.
- E. Create one topic per authentication VM and one pull subscription per topic.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Create one shared topic and one pull subscription for the audit VM pool.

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

</details>

---

### Exam 6 · Q92

Your application runs on Cloud Run with a service account attached. It is written in a language that lacks Google Cloud Client Libraries, so it calls Google Cloud APIs directly over REST. The APIs require OAuth 2.0 access tokens, and the requests must use the attached service account’s identity.

What should you do?

- A. Set `GOOGLE_APPLICATION_CREDENTIALS` to an API key associated with the service account.
- B. Bundle a standard API key with the application and send it in the `Authorization` header.
- C. Retrieve an OAuth 2.0 access token from the metadata server and send it as a bearer token in the `Authorization` header.
- D. Run `gcloud auth application-default print-access-token` at startup, save its output to a file, and set `GOOGLE_APPLICATION_CREDENTIALS` to that file’s path.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Retrieve an OAuth 2.0 access token from the metadata server and send it as a bearer token in the `Authorization` header.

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

</details>

---

### Exam 6 · Q93

You are building a web application on Cloud Run that creates a file in the signed-in user’s Google Drive. The application must support personal Google Accounts and Google Workspace accounts from different organizations.

How should the application obtain authorization to call the Google Drive API?

- A. Use a service account to generate a signed JSON Web Token (JWT) with the `https://www.googleapis.com/auth/drive.file` scope.
- B. Use a web application OAuth client ID and request the `https://www.googleapis.com/auth/drive.file` scope to obtain an access token for each consenting user.
- C. Configure an OAuth client ID with domain-wide delegated authority for a Google Workspace organization.
- D. Use a service account with domain-wide delegation to impersonate the application’s users.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Use a web application OAuth client ID and request the `https://www.googleapis.com/auth/drive.file` scope to obtain an access token for each consenting user.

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

</details>

---

### Exam 6 · Q94

Your team runs a mobile web application where users worldwide vote on popular topics. Each topic can receive a very high number of votes during a 30-minute voting window. You need to capture votes as they arrive, count them separately for each topic and window, and retain the individual votes for future analysis and reporting.

What should you do?

- A. Publish votes to Pub/Sub. Use Dataflow to write individual votes and window totals to BigQuery, and report the results in Data Studio.
- B. Store votes in Memorystore. Use Cloud Run functions to write vote totals to BigQuery, and report the results in Data Studio.
- C. Publish votes to Pub/Sub. Use Cloud Run functions to write individual votes and totals to Cloud Storage, and report the results in Data Studio.
- D. Authenticate users with Firebase and write votes to Firestore. Export the votes to CSV and import them into Google Sheets for reporting.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Publish votes to Pub/Sub. Use Dataflow to write individual votes and window totals to BigQuery, and report the results in Data Studio.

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

</details>

---

### Exam 6 · Q99

Your Java application runs on Cloud Run. Its exception messages appear in Cloud Logging as single-line text containing the exception type and message. The corresponding exceptions do not appear in Error Reporting.

What should you do to have Error Reporting detect and group these exceptions automatically?

- A. Configure the application logger to write each exception’s full Java stack trace to `stderr` in a single log entry.
- B. Verify that the logs are routed to a Cloud Logging bucket in the same region as the Cloud Run service.
- C. Print each exception object to standard output with `System.out.println(exception)`.
- D. Bundle the Cloud Monitoring client library with the Java application.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Configure the application logger to write each exception’s full Java stack trace to `stderr` in a single log entry.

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

</details>

---

### Exam 6 · Q100

Your team captures audit activity in Cloud Logging. Several independent processes need to analyze new audit entries in near real time. Each process performs a different analysis and must receive its own copy of every matching entry.

What should you do?

- A. Build an application that repeatedly calls the Cloud Logging API to retrieve new audit entries for each analysis process.
- B. Create a Cloud Logging sink to Cloud Storage and have each analysis process read the exported log files.
- C. Create a Cloud Logging sink to one Pub/Sub topic and give each analysis process its own subscription to that topic.
- D. Deploy a Cloud Run function that reads audit entries from the Cloud Logging API and forwards them to Managed Service for Apache Spark (Dataproc).

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Create a Cloud Logging sink to one Pub/Sub topic and give each analysis process its own subscription to that topic.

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

</details>

---

### Exam 6 · Q105

Your team uses Cloud Run to process events from Pub/Sub. Every message must be written to a Cloud Storage object and recorded in a BigQuery table. Cloud Run must perform both writes, and you want to minimize the number of resources your team operates.

Which architecture should you implement?

- A. Use one topic and one push subscription that delivers each message directly to two Cloud Run services, one for each destination.
- B. Use two topics, one per destination. Give each topic a push subscription and a Cloud Run service that writes to its destination.
- C. Use one topic with two push subscriptions. Have each subscription invoke a separate Cloud Run service that writes to one destination.
- D. Use one topic and one push subscription to invoke one Cloud Run service. Have the service write each message to BigQuery and then to Cloud Storage.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Use one topic and one push subscription to invoke one Cloud Run service. Have the service write each message to BigQuery and then to Cloud Storage.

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

</details>

---
