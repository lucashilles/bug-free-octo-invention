# Professional Cloud Developer — Practice Exam 1

60 questions.

## Question 1

*Domain 4: Integrating Applications with Google Cloud Services*

After moving your applications to Google Cloud, you continue using your existing monitoring platform. However, notifications arrive too late for incidents that require urgent attention.

Which approach should you take?

- [ ] A. Replace your existing monitoring platform completely with Google Cloud Observability.
- [ ] B. Deploy the Ops Agent on your Compute Engine virtual machines.
- [x] C. Collect logs with Cloud Logging, generate alerts through Cloud Monitoring, and forward the logs to your existing platform.
- [ ] D. Return a portion of application traffic to your previous environment and conduct A/B testing across both environments.

### Explanation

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

---

## Question 2

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your website currently runs on Compute Engine. The marketing team wants to compare conversion rates across three alternative website designs.

Which approach is the best fit?

- [x] A. Move the website to App Engine and distribute traffic among its versions.
- [ ] B. Publish the three website designs as separate App Engine services.
- [ ] C. Move the website to Cloud Run functions and configure traffic splitting.
- [ ] D. Publish the three website designs as separate Cloud Run functions.

### Explanation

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

---

## Question 3

*Domain 4: Integrating Applications with Google Cloud Services*

During a data migration, you need to transfer files from an on-premises virtual machine to a Cloud Storage bucket. A Hadoop cluster running on Managed Service for Apache Spark in Google Cloud will process these files after the upload.

Which command should you run?

- [x] A. `gsutil cp [LOCAL_OBJECT] gs://[DESTINATION_BUCKET_NAME]/`
- [ ] B. `gcloud cp [LOCAL_OBJECT] gs://[DESTINATION_BUCKET_NAME]/`
- [ ] C. `hadoop fs cp [LOCAL_OBJECT] gs://[DESTINATION_BUCKET_NAME]/`
- [ ] D. `gcloud dataproc cp [LOCAL_OBJECT] gs://[DESTINATION_BUCKET_NAME]/`

### Explanation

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

---

## Question 4

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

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

- [ ] A. `gcloud compute instances add-access-config ${NAME}-backend-instance-1`
- [ ] B. `gcloud compute instances add-tags ${NAME}-backend-instance-1 --tags http-server`
- [x] C. `gcloud compute firewall-rules create allow-lb --network load-balancer --allow tcp --source-ranges 130.211.0.0/22,35.191.0.0/16 --direction INGRESS`
- [ ] D. `gcloud compute firewall-rules create allow-lb --network load-balancer --allow tcp --destination-ranges 130.211.0.0/22,35.191.0.0/16 --direction EGRESS`

### Explanation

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

---

## Question 5

*Domain 4: Integrating Applications with Google Cloud Services*

Your application runs as a Unix process on a Compute Engine VM that already has the legacy Cloud Monitoring agent installed. You need a notification when the application process has been absent for at least five consecutive minutes. You cannot modify the application to emit metrics or logs.

Which alert condition should you configure?

- [ ] A. An uptime-check condition.
- [x] B. A process-health condition.
- [ ] C. A metric-absence condition.
- [ ] D. A metric-threshold condition.

### Explanation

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

---

## Question 6

*Domain 2: Building and Testing Applications*

You need to transfer the `local-scripts` directory, including every file and subdirectory, from your workstation to a Compute Engine VM.

Which command performs this copy?

- [ ] A. `gsutil cp --project "my-gcp-project" -r ~/local-scripts/ gcp-instance-name:~/server-scripts/ --zone "us-east1-b"`
- [ ] B. `gsutil cp --project "my-gcp-project" -R ~/local-scripts/ gcp-instance-name:~/server-scripts/ --zone "us-east1-b"`
- [x] C. `gcloud compute scp --project "my-gcp-project" --recurse ~/local-scripts/ gcp-instance-name:~/server-scripts/ --zone "us-east1-b"`
- [ ] D. `gcloud compute mv --project "my-gcp-project" --recurse ~/local-scripts/ gcp-instance-name:~/server-scripts/ --zone "us-east1-b"`

### Explanation

**Correct Answer**

**C.**`**gcloud compute scp --project "my-gcp-project" --recurse ~/local-scripts/ gcp-instance-name:~/server-scripts/ --zone "us-east1-b"**`

**Exam Reasoning Explanation**

The destination is a VM filesystem, identified by `gcp-instance-name:~/server-scripts/`. Use `gcloud compute scp` for this transfer and include `--recurse` to copy the directory and its nested contents.

**Key Exam Clues**

  * **“From your workstation to a Compute Engine VM”** — Requires a local-to-VM file transfer.

  * **“Every file and subdirectory”** — Requires recursive copying.

  * `**gcp-instance-name:~/server-scripts/**` — Uses SCP’s remote destination notation.

**Why This Is Correct**

`gcloud compute scp` securely transfers files between a local machine and a Compute Engine VM using SSH. The command specifies the source directory, remote destination, project, zone, and recursive-copy flag.

The remote `~/` refers to the home directory of the user connecting to the VM.

**Why the Other Options Are Not the Best Fit**

**Option A — Incorrect:** `gsutil` manages Cloud Storage objects. It does not interpret `INSTANCE:PATH` as an SSH destination. The displayed project and zone flags also do not make it a VM transfer command.

**Option B — Incorrect:** Changing the recursive flag to uppercase `-R` does not solve the tool mismatch. The destination is a VM directory, rather than a Cloud Storage object location.

**Option D — Incorrect:** `gcloud compute mv` is not a supported command. The documented command for this file-copy operation is `gcloud compute scp`.

**Exam Trap**

Do not choose a command solely because it includes a recursive flag. First identify the destination type: **a VM filesystem requires an appropriate remote file-transfer tool**.

**Foundation Concept**

The transfer tool determines the endpoint notation and flags. For this operation, `gcloud compute scp` uses `INSTANCE:PATH` for the remote endpoint and `--recurse` for directory trees.

**Real-World Connection**

A developer copies a folder containing deployment scripts and configuration files to an application VM while retaining the original directory on the workstation.

**Memory Hook**

**VM directory copy:**`**gcloud compute scp --recurse**`**.**

**30-Second Exam Takeaway**

For workstation-to-Compute Engine directory transfers, select `gcloud compute scp` with `--recurse`. Specify the project and zone to identify the intended VM.

**Official References**

  * [**Google Cloud CLI — gcloud compute scp**](https://docs.cloud.google.com/sdk/gcloud/reference/compute/scp) — Documents recursive transfers, remote paths, project selection, and zone selection. 

  * [**Compute Engine — Transfer files to Linux VMs**](https://docs.cloud.google.com/compute/docs/instances/transfer-files) — Explains workstation-to-VM transfers over SSH. 

  * [**Cloud Storage — gsutil tool**](https://docs.cloud.google.com/storage/docs/gsutil) — Describes Cloud Storage bucket and object operations. 

  * [**Google Cloud CLI — gcloud compute**](https://docs.cloud.google.com/sdk/gcloud/reference/compute) — Lists supported commands, including `scp`; no `mv` command is listed.

---

## Question 7

*Domain 4: Integrating Applications with Google Cloud Services*

You plan to move an existing MySQL database to Cloud SQL for MySQL. Applications running on Compute Engine VMs will connect to the migrated database. You need to provide connectivity without adding the VMs’ IP addresses to an allowlist.

Which configuration should you choose?

- [x] A. Configure the Cloud SQL instance to use a private IP address.
- [ ] B. Authorize an entire Google Cloud project for database access, then place the Compute Engine VMs in that project.
- [ ] C. Define a Cloud SQL role permitting external database connections and assign that role to the Compute Engine VMs.
- [ ] D. Deploy Cloud SQL in one project and the Compute Engine VMs in another, then establish a VPN between their networks for internal database access.

### Explanation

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

---

## Question 8

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your company is expanding a popular application beyond its current United States user base. The database must support 99.999% availability while minimizing read latency for users around the world.

Which two actions should you take? (Choose two.)

- [x] A. Deploy a multi-region Spanner instance using the `nam-eur-asia1` configuration.
- [ ] B. Deploy a multi-region Spanner instance using the `nam3` configuration.
- [ ] C. Provision the Spanner instance with at least three nodes.
- [x] D. Provision the Spanner instance with at least one node.
- [ ] E. Deploy at least two independent Spanner instances in separate regions, each with at least one node.
- [ ] F. Configure a Dataflow pipeline to replicate data between separate databases.

### Explanation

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

---

## Question 9

*Domain 4: Integrating Applications with Google Cloud Services*

Two tables in an ANSI-SQL-compliant database have identical column structures. You need to quickly combine their rows into one result set while eliminating duplicate rows.

Which approach should you use?

- [ ] A. Combine the tables using the SQL `JOIN` operator.
- [ ] B. Combine the tables through nested SQL `WITH` clauses.
- [x] C. Combine the tables using the SQL `UNION` operator.
- [ ] D. Combine the tables using the SQL `UNION ALL` operator.

### Explanation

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

---

## Question 10

*Domain 3: Configuring Cloud-Native Applications for Deployment*

You are deploying an application to Google Kubernetes Engine (GKE). The application provides an HTTP health endpoint at `/healthz`. You want Kubernetes to use this endpoint to determine whether a Pod is ready to receive load-balanced requests.

Which configuration fragment should you add to the application container’s definition in the Pod specification?

- [ ] A.
      
            1. livenessProbe:
        2.   httpGet:
        3.     path: /healthz
        4.     port: 80
- [x] B.
      
            1. readinessProbe:
        2.   httpGet:
        3.     path: /healthz
        4.     port: 80
- [ ] C.
      
            1. loadbalancerHealthCheck:
        2.   httpGet:
        3.     path: /healthz
        4.     port: 80
- [ ] D.
      
            1. healthCheck:
        2.   httpGet:
        3.     path: /healthz
        4.     port: 80

### Explanation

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

---

## Question 11

*Domain 3: Configuring Cloud-Native Applications for Deployment*

You are building a JPEG image-resizing API on Google Kubernetes Engine (GKE). All clients run within the same cluster and need to discover the API’s service IP address.

Which approach should you use?

- [ ] A. Create a Kubernetes Service and have clients resolve its cluster IP through the corresponding Cloud DNS A record.
- [x] B. Create a Kubernetes Service and have clients use its service name as the hostname in their request URLs.
- [ ] C. Create a Kubernetes Endpoints resource and have clients retrieve its name from a container environment variable.
- [ ] D. Create a Kubernetes Endpoints resource and have clients retrieve its name through Cloud DNS.

### Explanation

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

---

## Question 12

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Some defects in your production application become apparent only after a new release starts serving real users. You need to reduce the impact of these defects and limit how many users encounter them.

Which deployment strategy should you choose?

- [ ] A. Use a blue/green deployment.
- [x] B. Use a canary deployment.
- [ ] C. Use a rolling deployment.
- [ ] D. Use a recreate deployment.

### Explanation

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

---

## Question 13

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

An internal file-upload API enforces a maximum file size of 500 MB. You need to migrate the API to App Engine while preserving support for uploads up to that limit.

Which approach should you use?

- [ ] A. Transfer the files using FTP.
- [ ] B. Transfer the files using cPanel.
- [x] C. Use signed URLs for file uploads.
- [ ] D. Modify the API to accept multipart file uploads.

### Explanation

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

---

## Question 14

*Domain 2: Building and Testing Applications*

A Cloud Build pipeline builds and tests application code maintained in Cloud Source Repositories. A required build utility is unavailable in the current build environment.

How should you make this utility available?

- [ ] A. Retrieve the utility’s binary from the internet during the build.
- [x] B. Create a custom Cloud Build builder image containing the utility and reference that image in the build steps.
- [ ] C. Store the utility’s binary in the Cloud Source Repositories repository and invoke it from build scripts.
- [ ] D. Submit a feature request through the Cloud Build public Issue Tracker requesting that Google include the utility.

### Explanation

**Correct Answer**

**B. Create a custom Cloud Build builder image containing the utility and reference that image in the build steps.**

**Exam Reasoning Explanation**

Cloud Build executes build steps inside containers. When the available images lack a required tool, a custom builder image provides that tool and its dependencies through Cloud Build’s supported extension mechanism.

**Key Exam Clues**

  * **“Required build utility”** indicates a dependency of the build process.

  * **“Unavailable in the current build environment”** points to customizing the step’s container image.

  * **“Cloud Build pipeline”** means the execution environment can be selected independently for each build step.

**Why This Is Correct**

Create a container image containing the utility and any required runtime libraries, publish it to Artifact Registry, and specify its image path in the build step’s `name` field. Configure `args` and, when necessary, `entrypoint` to invoke the tool.

This packages the build environment into a reusable artifact that can be versioned and maintained independently of application source.

**Why the Other Options Are Not the Best Fit**

**Option A — Technically Possible but Not Best.** A build step can download and execute a compatible binary. However, downloading it during every build adds installation work and dependence on the download location. A custom image packages the tool and its dependencies together.

**Option C — Technically Possible but Not Best.** A compatible binary committed to the repository can be invoked by a build script. However, this couples build-tool distribution to application source management and does not package the tool’s surrounding runtime environment as effectively as a builder image.

**Option D — Different Use Case.** A feature request can propose an enhancement, but it does not provide the tool to the pipeline. Cloud Build already supports custom images, so Google does not need to modify its supplied builders.

**Exam Trap**

A missing preinstalled tool does not mean Cloud Build cannot execute it. Downloads and repository binaries can work, but the custom builder is the strongest fit among these choices.

Cloud Source Repositories is now End of Sale, with migration guidance available. Its presence describes an existing repository; it does not change the custom-builder answer.

**Foundation Concept**

A **builder** is a container image containing tools. A **build step** runs that image with configured commands or arguments. The tools available within a step therefore depend on its selected image.

**Real-World Connection**

A team using a proprietary code generator can package it with its required libraries in a custom image stored in Artifact Registry. Application pipelines then reference that image to generate code before running subsequent build and test steps.

**Memory Hook**

Missing build tool → package it in a builder image → reference the image in a step.

**30-Second Exam Takeaway**

When a Cloud Build task requires tooling absent from available builders, choose a custom builder image. Treat downloading or committing a binary as feasible alternatives rather than unsupported operations.

**Official References**

  * [Cloud Build — Using custom builders](https://docs.cloud.google.com/build/docs/configuring-builds/use-community-and-custom-builders): Documents creating an image for an external toolchain and referencing it in a build step. 

  * [Cloud Build — Build configuration file schema](https://docs.cloud.google.com/build/docs/build-config-file-schema): Explains container execution and the `name`, `args`, and `entrypoint` fields. 

  * [Cloud Source Repositories — Migration details](https://docs.cloud.google.com/source-repositories/docs/migration-guides): Confirms End of Sale status and available migration paths.

---

## Question 15

*Domain 4: Integrating Applications with Google Cloud Services*

An application running on a Compute Engine VM writes its logs to local files. You need to make these logs available in Cloud Logging without modifying the application’s source code.

Which approach should you use?

- [x] A. Install the Ops Agent on the VM and configure it to collect and forward the application’s log files.
- [ ] B. Integrate a Cloud Logging client library into the application to send log entries directly.
- [ ] C. Set the application’s log directory in the VM’s metadata to enable log forwarding.
- [ ] D. Configure the application to write under `/var/log` so that Cloud Logging automatically receives its logs.

### Explanation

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

---

## Question 16

*Domain 4: Integrating Applications with Google Cloud Services*

An image-processing service retrieves images from Cloud Storage and overlays text on them. During seasonal traffic peaks, some retrieval requests receive HTTP `429 Too Many Requests` responses.

How should the service handle these failures?

- [ ] A. Configure `Cache-Control` metadata on the stored objects.
- [ ] B. Submit a quota increase request through the Google Cloud console.
- [x] C. Retry failed requests using truncated exponential backoff.
- [ ] D. Switch the bucket’s storage class to Multi-Regional.

### Explanation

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

---

## Question 17

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

An application stores user-submitted content in a Spanner table and shares that content with the user’s contacts. Fast read responses are more important than immediately reflecting the latest committed updates.

Which read approach should you choose?

- [ ] A. Execute reads within read-only transactions.
- [x] B. Execute stale reads through single-read methods.
- [ ] C. Execute strong reads through single-read methods.
- [ ] D. Execute stale reads within read-write transactions.

### Explanation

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

---

## Question 18

*Domain 4: Integrating Applications with Google Cloud Services*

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

- [x] A. Include several rows in each insert request.
- [ ] B. Create multiple threads to execute the inserts concurrently.
- [ ] C. Write each row to a Cloud Storage object, then load the objects into BigQuery.
- [ ] D. Write each row to a Cloud Storage object concurrently, then load the objects into BigQuery.

### Explanation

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

---

## Question 19

*Domain 3: Configuring Cloud-Native Applications for Deployment*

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

- [ ] A. Use `RollingUpdate` with `maxSurge: 0` and `maxUnavailable: 1`.
- [x] B. Use `RollingUpdate` with `maxSurge: 1` and `maxUnavailable: 0`.
- [ ] C. Use `Recreate` with `maxSurge: 0` and `maxUnavailable: 1`.
- [ ] D. Use `Recreate` with `maxSurge: 1` and `maxUnavailable: 0`.

### Explanation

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

---

## Question 20

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You need to publish a public FAQ website for your application. The site consists entirely of HTML, CSS, JavaScript, and images. Your priority is to make it accessible on the internet with minimal setup.

Which approach should you choose?

- [x] A. Upload the website files to Cloud Storage.
- [ ] B. Deploy the website to an App Engine environment.
- [ ] C. Provision a Compute Engine VM, install Apache HTTP Server, and configure it to serve the website.
- [ ] D. Package the website in a container, deploy it to GKE, and assign an external IP address directly to the hosting Pod.

### Explanation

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

---

## Question 21

*Domain 4: Integrating Applications with Google Cloud Services*

In a historical deployment using App Engine standard environment and Cloud Debugger, a newly released API produces unexpected results during testing. You need to observe its code-level behavior across repeated executions without redeploying the application.

Which diagnostic capability was designed for this requirement?

- [ ] A. Cloud Trace.
- [ ] B. Cloud Monitoring.
- [ ] C. Cloud Debugger snapshots.
- [x] D. Cloud Debugger logpoints.

### Explanation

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

---

## Question 22

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are developing a single-page application that retrieves supplementary content from a third-party API using `XMLHttpRequest`. This content is less important than the page’s other information, so omitting its widget when retrieval fails is acceptable. Requests to the API must not delay rendering the rest of the interface.

Which approach best preserves responsiveness when the API returns errors or times out?

- [ ] A. Set the requests’ asynchronous option to `false` and omit the widget when an error or timeout occurs.
- [x] B. Set the requests’ asynchronous option to `true` and omit the widget when an error or timeout occurs.
- [ ] C. Catch timeout or error exceptions and retry with exponential backoff until a request succeeds.
- [ ] D. Catch timeout or error exceptions and display the error response in the widget.

### Explanation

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

---

## Question 23

*Domain 4: Integrating Applications with Google Cloud Services*

You have installed the Ops Agent on a Compute Engine VM to send an application’s local log file to Cloud Logging.

Which action should you take first after installation?

- [ ] A. Enable the Error Reporting API for the project.
- [ ] B. Allow the VM full access to all Cloud APIs.
- [x] C. Configure a custom file receiver for the application’s log file.
- [ ] D. Create a Cloud Logging sink with a filter matching the application’s log entries.

### Explanation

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

---

## Question 24

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are designing an API for Android and iOS applications. The API must support HTTPS, minimize bandwidth costs, and provide straightforward integration with both mobile platforms.

Which API architecture best meets these requirements?

- [ ] A. Implement a RESTful API.
- [ ] B. Implement an API using MQTT.
- [x] C. Implement a gRPC-based API.
- [ ] D. Implement a SOAP-based API.

### Explanation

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

---

## Question 25

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your company’s BigQuery data mart supports analytics for hundreds of employees. One employee needs to run additional query jobs without disrupting important workloads and is willing to wait for results. You want to accommodate this request while minimizing company costs and administrative effort.

Which approach should you choose?

- [x] A. Have the employee submit the query jobs with batch priority.
- [ ] B. Create a separate Google Cloud project for the employee’s query jobs.
- [ ] C. Grant the employee the BigQuery Job User role in the existing project.
- [ ] D. Permit the employee to submit jobs only when important workloads are not running.

### Explanation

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

---

## Question 26

*Domain 4: Integrating Applications with Google Cloud Services*

You need to alert on-call engineers when a production service experiences degraded performance. You want to implement this capability with minimal custom development.

Which approach should you choose?

- [ ] A. Use Cloud Run functions to monitor resources and generate alerts.
- [ ] B. Use Pub/Sub to monitor resources and generate alerts.
- [ ] C. Use Error Reporting to capture errors and generate alerts.
- [x] D. Use Cloud Monitoring to monitor resources and generate alerts.

### Explanation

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

---

## Question 27

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Each record in a log contains three fields: a timestamp, an account number represented as a string, and a numeric transaction amount. You need to efficiently aggregate the transaction amounts into one total for each distinct account.

Which data structure is the best fit?

- [ ] A. A linked list.
- [x] B. A hash table.
- [ ] C. A two-dimensional array.
- [ ] D. A comma-delimited string.

### Explanation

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

---

## Question 28

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

A company stores employee travel and expense records in a BigQuery dataset named `Master`. Each record identifies the employee’s department. Employees must be able to query records belonging only to their own department.

Which approach should you choose to enforce this restriction with the least implementation effort?

- [x] A. Create a dataset for each department containing a view that filters the relevant records from `Master` using a `WHERE` clause. Authorize each view to access `Master`, and grant employees access to their department’s dataset.
- [ ] B. Create a dataset for each department and build a pipeline that copies the department’s records from `Master` into it. Grant employees access to their department’s dataset.
- [ ] C. Create department-specific filtered views within `Master`, and grant employees access to their respective views.
- [ ] D. Store each department’s records in a separate table within `Master`, and grant employees access to their respective tables.

### Explanation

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

---

## Question 29

*Domain 4: Integrating Applications with Google Cloud Services*

A production application runs on Compute Engine virtual machines managed by a managed instance group. An HTTP(S) load balancer distributes requests across these instances. Users report that they cannot reach the application.

Which monitoring technique should you implement to receive alerts when the application becomes unavailable?

- [ ] A. Execute application smoke tests.
- [x] B. Configure Cloud Monitoring uptime checks.
- [ ] C. Configure Cloud Load Balancing health checks.
- [ ] D. Configure managed instance group health checks.

### Explanation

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

---

## Question 30

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are building an HTTP API that runs on a Compute Engine VM. Multiple clients in the same VPC network need to determine the API endpoint’s IP address so they can invoke it.

Which approach should you use?

- [ ] A. Reserve a static external IP address for an external Application Load Balancer’s forwarding rule. Have clients connect using that IP address.
- [ ] B. Reserve a static external IP address for an external Application Load Balancer’s forwarding rule and create a Cloud DNS A record pointing to it. Have clients connect using that DNS name.
- [x] C. Have clients use Compute Engine internal DNS and connect through `https://[INSTANCE_NAME].[ZONE].c.[PROJECT_ID].internal/`.
- [ ] D. Have clients use Compute Engine internal DNS and connect through `https://[API_NAME]/[API_VERSION]/`.

### Explanation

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

---

## Question 31

*Domain 4: Integrating Applications with Google Cloud Services*

During a load test, your server application begins sending traffic to a previously idle Cloud Storage bucket. Within the first 30 seconds, the bucket is handling 2000 write requests and 7500 read requests per second. As traffic continues increasing, requests to the Cloud Storage JSON API intermittently return HTTP `5xx` and `429` responses.

Which action should you take to reduce these failures?

- [ ] A. Spread uploads across a large number of separate Cloud Storage buckets.
- [ ] B. Replace the JSON API integration with the Cloud Storage XML API.
- [ ] C. Forward the Cloud Storage HTTP error responses to the clients requesting uploads.
- [x] D. Throttle client uploads so traffic to the previously idle bucket increases gradually toward its peak rate.

### Explanation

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

---

## Question 32

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

An application runs on Compute Engine VMs in a managed instance group. Every VM needs filesystem access to the same large, read-only dataset. New instances must start quickly, and dataset reads must have very low latency.

Which storage design best satisfies these requirements while minimizing total cost?

- [ ] A. Store the dataset in Cloud Storage and mount the bucket on each VM using Cloud Storage FUSE.
- [ ] B. Store the dataset in Cloud Storage and use a startup script to download it to each VM’s boot disk.
- [x] C. Store the dataset on a Compute Engine Persistent Disk and attach that same disk to multiple VMs in read-only mode.
- [ ] D. Store the dataset on a Compute Engine Persistent Disk, take a snapshot, and create a separate disk from that snapshot for each VM.

### Explanation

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

---

## Question 33

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You are developing a web application hosted on a Compute Engine VM. The application must create a file in each user’s Google Drive and support arbitrary Google users.

How should the application obtain authorization to call the Google Drive API?

- [x] A. Use an OAuth client ID to request the `https://www.googleapis.com/auth/drive.file` scope and obtain an access token for each user.
- [ ] B. Use an OAuth client ID configured with domain-wide delegation.
- [ ] C. Use the App Engine service account with the `https://www.googleapis.com/auth/drive.file` scope to generate a signed JSON Web Token (JWT).
- [ ] D. Authenticate using the App Engine service account after granting it domain-wide delegation.

### Explanation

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

---

## Question 34

*Domain 3: Configuring Cloud-Native Applications for Deployment*

You attempt to provision a GKE cluster using this command:
    
          1. gcloud container clusters create large-cluster --num-nodes 200

The operation fails with the following error:
    
          1. insufficient regional quota to satisfy request: resource "CPUS": request
      2. requires '200.0' and is short '176.0'. project has a quota of '24.0' with
      3. '24.0' available

Which action should you take to address the failure?

- [ ] A. Submit a GKE quota increase request in the Google Cloud console.
- [x] B. Submit a Compute Engine quota increase request in the Google Cloud console.
- [ ] C. Open a support case requesting a GKE quota increase.
- [ ] D. Decouple the services and redesign the clusters to operate with fewer CPU cores.

### Explanation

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

---

## Question 35

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your organization plans to transform an existing monolithic application into a microservices architecture. You need an efficient migration approach that minimizes disruption to business operations.

Which approach should you choose?

- [ ] A. Develop a separate microservices application and replace the monolith after the new application is complete.
- [ ] B. Move the application to Compute Engine and enable autoscaling.
- [ ] C. Refactor the monolith into microservices in one effort, then deploy the refactored application.
- [x] D. Replace the monolith’s features with suitable microservices through a phased migration.

### Explanation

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

---

## Question 36

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You’re designing a new API that will serve images. You want to keep image storage costs low and reduce the time clients wait for images.

Which architecture best meets both goals?

- [ ] A. Use Transfer Appliance with Filestore as the backing store.
- [x] B. Store the images in Cloud Storage and deliver them through Cloud CDN.
- [ ] C. Serve the images from Compute Engine and store them on Persistent Disk volumes.
- [ ] D. Serve the images from App Engine and store them in Cloud Storage.

### Explanation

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

---

## Question 37

*Domain 2: Building and Testing Applications*

Each development team uses Cloud Build in its own Google Cloud project to build Docker images. The operations team requires every image to be published to a single registry that it manages and secures centrally.

Which configuration meets these requirements?

- [ ] A. Create an Artifact Registry Docker repository in a dedicated operations project. Give each development team a service account with write access and commit its key to the team’s source repository for builds to use.
- [ ] B. Create an Artifact Registry Docker repository in each development project. Publish images to the local repository and grant the operations team access to each repository.
- [ ] C. Run an open-source Docker registry on a Compute Engine VM in the operations project. Give each development team a username and password and commit those credentials to its source repository for builds to use.
- [x] D. Create an Artifact Registry Docker repository in a dedicated operations project. Grant the service account that runs each team’s Cloud Build jobs permission to publish images to that repository.

### Explanation

**Correct Answer**

**D. Create an Artifact Registry Docker repository in a dedicated operations project. Grant the service account that runs each team’s Cloud Build jobs permission to publish images to that repository.**

**Exam Reasoning Explanation**

The build and the image repository can live in different projects. Operations controls the destination repository and its IAM policy, while each team continues to run builds in its own project using its configured build identity. 

**Key Exam Clues**

  * **“In its own Google Cloud project”** means the teams keep their existing build locations.

  * **“A single registry”** requires a common publishing destination.

  * **“Manages and secures centrally”** favors operations ownership and repository-level IAM.

**Why This Is Correct**

Grant `roles/artifactregistry.writer` on the central repository to the service account that actually executes each team’s builds. Configure each build to tag and publish images using the **operations project ID** in the Artifact Registry image path. Cloud Build uses its execution identity for the push, so no service account key needs to be distributed. 

**Why the Other Options Are Not the Best Fit**

**Option A — Violates Requirement.** The destination is centralized, but committing service account keys exposes reusable credentials through source history and repository copies. Cloud Build can publish with its configured service account. 

**Option B — Violates Requirement.** Granting operations access to several team repositories gives it visibility while leaving image publishing distributed across development projects. The requirement is one operations-managed destination. 

**Option C — Violates Requirement.** The VM provides a central destination, but committing registry passwords exposes those credentials to anyone who can access the relevant source history. A registry that requires passwords can use Secret Manager to supply them to Cloud Build.

**Exam Trap**

Artifact Registry replaces the retired Container Registry for this workflow. When publishing across projects, check both the IAM grant and the image path. Cloud Build’s built-in $PROJECT_ID refers to the **build project** , so use the operations project ID explicitly for the destination. 

**Foundation Concept**

The build service account identifies **who** is publishing. The repository’s IAM policy controls **whether that identity can publish there**. 

**Real-World Connection**

The catalog and billing teams can run builds in separate development projects and publish `catalog-api` and `billing-api` images to the same operations-owned repository. Operations can manage publishing permissions from that repository’s IAM policy.

**Memory Hook**

**Build in the team project. Grant write access on the destination repository.**

**30-Second Exam Takeaway**

For centralized image publishing, grant **Artifact Registry Writer** on the operations-owned repository to each team’s Cloud Build execution service account. Point every build’s image path to that repository.

**Official References**

  * [Artifact Registry — Connect to Cloud Build](https://docs.cloud.google.com/artifact-registry/docs/configure-cloud-build)

  * [Artifact Registry — Access control with IAM](https://docs.cloud.google.com/artifact-registry/docs/access-control)

  * [Artifact Registry — Transition from Container Registry](https://docs.cloud.google.com/artifact-registry/docs/transition/transition-from-gcr)

  * [IAM — Best practices for managing service account keys](https://docs.cloud.google.com/iam/docs/best-practices-for-managing-service-account-keys)

---

## Question 38

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

A Cloud Run function in project A uses its runtime service account to upload a new object to a Cloud Storage bucket in project B. Cloud Storage returns `403 Forbidden` and reports that the caller lacks `storage.objects.create`.

What should you do to allow the upload?

- [x] A. Grant the function’s runtime service account `roles/storage.objectCreator` on the destination bucket.
- [ ] B. Enable the Cloud Storage API in project B.
- [ ] C. Grant your user account `roles/storage.objectCreator` on the destination bucket.
- [ ] D. Grant your user account `roles/iam.serviceAccountUser` on project A’s Cloud Functions Service Agent (`service-[PROJECT_A_NUMBER]@gcf-admin-robot.iam.gserviceaccount.com`).

### Explanation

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

---

## Question 39

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

An application stores all user state in a single MySQL database. The state fields vary by user and evolve as each person uses the application over time. Maintaining a shared relational schema has made it difficult to accommodate these differences.

Which storage option best fits the application’s user-state data?

- [x] A. Firestore
- [ ] B. Cloud SQL
- [ ] C. Cloud Storage
- [ ] D. Spanner

### Explanation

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

---

## Question 40

*Domain 4: Integrating Applications with Google Cloud Services*

An application sends its request logs to Cloud Logging. You need to count requests across every endpoint under `/api/alpha/*`.

Which approach should you use?

- [x] A. Create a counter log-based metric that filters request paths by the `/api/alpha/` prefix.
- [ ] B. Create a counter log-based metric that searches the endpoint field for `/api/alpha/*` using a substring comparison.
- [ ] C. Export the logs to Cloud Storage and process them to count entries containing `/api/alpha`.
- [ ] D. Export the logs to Pub/Sub and process them to count entries containing `/api/alpha`.

### Explanation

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

---

## Question 41

*Domain 4: Integrating Applications with Google Cloud Services*

An application runs in several Google Kubernetes Engine (GKE) clusters. Each cluster has a Deployment that runs multiple replicas of the application. You need to view the standard output logs from every replica across all clusters.

Which command should you use?

- [ ] A. `gcloud compute ssh [NODE] --command="sudo journalctl"`
- [ ] B. `kubectl logs [PARAM]`
- [x] C. `gcloud logging read [FILTER]`
- [ ] D. `kubectl exec -it [POD] -- journalctl`

### Explanation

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

---

## Question 42

*Domain 4: Integrating Applications with Google Cloud Services*

An application runs on a Compute Engine VM. You want to use Cloud Monitoring to track the memory usage of the application’s process. The VM is not yet reporting process metrics.

What should you do first?

- [x] A. Install the Ops Agent on the Compute Engine VM.
- [ ] B. Open Metrics Explorer in Cloud Monitoring.
- [ ] C. Install the Cloud Monitoring client library on the Compute Engine VM.
- [ ] D. Open the VM’s Observability tab in the Google Cloud console.

### Explanation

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

---

## Question 43

*Domain 2: Building and Testing Applications*

Your Cloud Build pipeline produces a Docker image. You need it to run both unit and integration tests. When a build fails, engineers should be able to open its history entry and see which stage failed.

How should you configure the build?

- [ ] A. Add `RUN` instructions to the Dockerfile to execute the unit and integration tests during image creation.
- [x] B. Define separate Cloud Build steps in the build configuration to compile the code and run the unit and integration tests.
- [ ] C. Define a single Cloud Build step that compiles the unit and integration test code.
- [ ] D. Configure the image build to launch a separate Cloud Build run for unit and integration testing.

### Explanation

**Correct Answer**

**B. Define separate Cloud Build steps in the build configuration to compile the code and run the unit and integration tests.**

**Exam Reasoning Explanation**

The requirement is to identify the failed stage within the image build’s own record. Cloud Build records a status and exit code for each configured step, so separate steps let engineers distinguish a compilation failure from a unit test or integration test failure. 

**Key Exam Clues**

  * **“Run both unit and integration tests”** requires test execution. Compiling test code alone is insufficient.

  * **“Open its history entry and see which stage failed”** calls for distinct steps within the same build.

**Why This Is Correct**

In `cloudbuild.yaml`, give compilation, unit testing, and integration testing separate entries with descriptive IDs such as `compile`, `unit-tests`, and `integration-tests`. Use the default sequential order or specify dependencies with `waitFor`. Have each test command return a nonzero exit code when it fails so Cloud Build records the failure against that step. 

**Why the Other Options Are Not the Best Fit**

**Option A — Technically Possible but Not Best.** Dockerfile `RUN` instructions can execute tests, and the Docker logs can show which instruction failed. Cloud Build still records the failure against the enclosing image-build step. 

**Option C — Incorrect.** Compiling the test code checks that it builds. The proposed step never runs either test suite, so it cannot report test failures. 

**Option D — Technically Possible but Not Best.** A separate build can run the tests, but it has its own build ID and results. The image build would need extra orchestration to wait for that run and propagate its outcome. Detailed test-stage results would still belong to the separate build.

**Exam Trap**

A Dockerfile instruction and a Cloud Build step are different levels of execution. Cloud Build’s step status describes the builder invocation. The nested Dockerfile instructions appear in that invocation’s logs. 

**Foundation Concept**

Cloud Build history lists build runs. Opening a run gives you its build details and logs. The build configuration determines the granularity of the step results within that run. 

**Real-World Connection**

If unit tests pass but an integration test cannot reach a test database, the engineer can go straight to the `integration-tests` step to diagnose the failure.

**Memory Hook**

**One Cloud Build step for each stage you need to diagnose independently.**

**30-Second Exam Takeaway**

When one build record must show which stage failed, put compilation and each test suite in separately identified Cloud Build steps.

**Official References**

  * [Cloud Build — Build configuration file schema](https://docs.cloud.google.com/build/docs/build-config-file-schema)

  * [Cloud Build — View build results](https://docs.cloud.google.com/build/docs/view-build-results)

  * [Cloud Build API — Build and step status](https://docs.cloud.google.com/build/docs/api/reference/rest/v1/projects.builds)

  * [Docker — Dockerfile instruction reference](https://docs.docker.com/reference/dockerfile/)

---

## Question 44

*Domain 4: Integrating Applications with Google Cloud Services*

An analytics application submits hundreds of queries through the BigQuery API every few minutes. You want to chart how long those queries take to execute in BigQuery over time.

What should you do?

- [ ] A. Use Cloud Monitoring to chart BigQuery slot usage.
- [ ] B. Use Cloud Trace to chart BigQuery query execution times.
- [x] C. Use Cloud Monitoring to chart BigQuery query execution times.
- [ ] D. Use Cloud Trace to chart BigQuery API request latency.

### Explanation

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

---

## Question 45

*Domain 3: Configuring Cloud-Native Applications for Deployment*

You’re preparing to run an application on Google Kubernetes Engine (GKE). The application supports horizontal scaling, but each replica must keep its own network identity and persistent disk when its Pod is replaced.

Which Kubernetes workload object should you use?

- [x] A. StatefulSet
- [ ] B. Deployment
- [ ] C. ReplicaSet
- [ ] D. ReplicationController

### Explanation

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

---

## Question 46

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You’re designing a Spanner database where each customer can have multiple phone numbers. You initially considered storing the numbers in an array on the customer record. Users need to find customers efficiently using only a phone number.

How should you design the schema?

- [ ] A. Store the phone numbers in an array column in `Customers` and create a secondary index on that column.
- [ ] B. Store each phone number in a separate `Phones` table and add a `CustomerId` column to associate the number with its customer.
- [x] C. Interleave `Phones` as a child table of `Customers`, store one number per row, and create a global secondary index on `PhoneNumber`.
- [ ] D. Store the phone numbers in an array column in `Customers` and search the array for a matching number.

### Explanation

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

---

## Question 47

*Domain 3: Configuring Cloud-Native Applications for Deployment*

You’re deploying a single website on App Engine. Visitors must be able to reach it at `http://www.altostrat.com/`.

How should you configure the custom hostname?

- [ ] A. Verify ownership of `altostrat.com` in Google Search Console, then point an `A` record for `www` at a single global App Engine IP address.
- [x] B. Verify ownership of `altostrat.com` in Google Search Console, map `www.altostrat.com` in App Engine, and publish the generated `CNAME` record.
- [ ] C. Route `www.altostrat.com` to the service in `dispatch.yaml`, then point a `CNAME` record for `www` at the App Engine DNS target.
- [ ] D. Route `www.altostrat.com` to the service in `dispatch.yaml`, then point an `A` record for `www` at a single global App Engine IP address.

### Explanation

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

---

## Question 48

*Domain 2: Building and Testing Applications*

Cloud Build creates a Docker image whenever a commit is pushed to the `master` branch of an existing Cloud Source Repositories repository. You want to keep building every commit, but automatically run the release workflow only for selected commits from that branch.

How should you configure Cloud Build?

- [ ] A. Create a second Cloud Source Repositories repository with its own build trigger. Push source code to that repository only for releases.
- [ ] B. Configure a trigger that matches a Git branch name pattern. Use a branch naming convention to identify releases.
- [x] C. Configure a trigger that matches a Git tag pattern. Apply and push a release tag for each commit you select.
- [ ] D. Start the release build manually each time you select a commit.

### Explanation

**Correct Answer**

**C. Configure a trigger that matches a Git tag pattern. Apply and push a release tag for each commit you select.**

**Exam Reasoning Explanation**

The existing branch trigger handles routine builds. A separate tag trigger lets the team select an exact commit for release and start the release workflow automatically when its tag is pushed.

**Key Exam Clues**

  * **“Keep building every commit”** means the existing branch trigger still serves a purpose.

  * **“Only for selected commits”** calls for a Git reference that identifies a specific revision.

  * **“Automatically run the release workflow”** calls for a repository event that invokes Cloud Build.

**Why This Is Correct**

On the same repository, create a **Push new tag** trigger for the release workflow. For example, use the pattern `^v[0-9]+\.[0-9]+\.[0-9]+$` to match a tag such as `v1.4.0`. Apply the tag to the selected `master` commit and push it to the remote repository. Cloud Build then runs the release configuration for that revision. 

**Why the Other Options Are Not the Best Fit**

**Option A — Technically Possible but Not Best.** A second repository and trigger can automate releases, but they add a source synchronization step. The existing repository can already trigger a release from a tag. 

**Option B — Technically Possible but Not Best.** Teams can use release branches, but a matching branch can advance through multiple commits and trigger additional builds. A version tag points directly to the chosen revision. 

**Option D — Violates Requirement.** Starting each release build manually requires a separate operator action. The tag push can invoke the workflow automatically. 

**Exam Trap**

The trigger matches the **tag name**. That match alone does not establish that the tagged commit belongs to `master`. If branch membership must be enforced, validate it in the release process. Creating a tag locally also does not trigger a build. The tag needs to reach the remote repository. 

**Foundation Concept**

A Git branch advances as commits are added. A release tag gives a chosen revision a version name that the build system can recognize. 

**Real-World Connection**

A team can approve yesterday’s passing commit for `v1.4.0` even after newer commits reach `master`. Pushing the tag starts the release workflow for the approved revision.

**Memory Hook**

**Branch pushes build changes. Release tags select versions.**

**30-Second Exam Takeaway**

Keep the branch trigger for continuous builds. Add a tag-pattern trigger to automate releases from selected commits. The scenario uses an existing Cloud Source Repositories repository, which Google lists as End of Sale. 

**Official References**

  * [Cloud Build — Create and manage build triggers](https://docs.cloud.google.com/build/docs/automating-builds/create-manage-triggers)

  * [Cloud Source Repositories — Automating builds with Cloud Build](https://docs.cloud.google.com/source-repositories/docs/integrating-with-cloud-build)

  * [Git — `git tag`](https://git-scm.com/docs/git-tag?utm_source=chatgpt.com)[ reference](https://git-scm.com/docs/git-tag)

  * [Google Cloud — Cloud Source Repositories migration details](https://docs.cloud.google.com/source-repositories/docs/migration-guides)

---

## Question 49

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

You’re migrating the `AccountActivity` table from MySQL to Bigtable. The source table has the following structure:
    
          1. AccountActivity
      2.   Account_id        INT
      3.   Event_timestamp   DATETIME
      4.   Transaction_type  STRING
      5.   Amount            NUMERIC(18, 4)
      6.  
      7. Primary key: (Account_id, Event_timestamp)

Which Bigtable row key should you use to store each activity event as a separate row?

- [ ] A. Use `Event_timestamp` followed by `Account_id`.
- [ ] B. Use `Event_timestamp` alone.
- [x] C. Use `Account_id` followed by `Event_timestamp`.
- [ ] D. Use `Account_id` alone.

### Explanation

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

---

## Question 50

*Domain 3: Configuring Cloud-Native Applications for Deployment*

Your team has inherited a web application running on App Engine. You need to check the deployed application for cross-site scripting (XSS) vulnerabilities and determine whether it serves web libraries with known security flaws.

Which service should you use?

- [ ] A. Cloud Debugger
- [ ] B. Cloud Armor
- [ ] C. Error Reporting
- [x] D. Web Security Scanner

### Explanation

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

---

## Question 51

*Domain 3: Configuring Cloud-Native Applications for Deployment*

Your application is packaged in a custom Compute Engine boot disk image. Several managed instance groups use that same image, and each group has its own instance template. Every VM in a group needs the same configuration values, but the values differ across groups.

Which built-in Compute Engine feature should you use to supply the values?

- [x] A. Store each deployment’s settings as custom instance metadata in its instance template.
- [ ] B. Store each deployment’s settings in a Bigtable table.
- [ ] C. Embed each deployment’s settings in the startup script defined in its instance template.
- [ ] D. Store each deployment’s settings on a Persistent Disk volume.

### Explanation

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

---

## Question 52

*Domain 3: Configuring Cloud-Native Applications for Deployment*

You’re adding an image upload feature to a social media application. Each image will be between 2 MB and 1 GB. You want to minimize the infrastructure operations overhead of handling these uploads.

What should you do?

- [ ] A. Create a Cloud Storage bucket and a write-enabled service account for each user. Send the corresponding service account credentials to the client for uploads.
- [ ] B. Have the application receive the images and store them in the same database that holds user information.
- [x] C. Have the application generate Cloud Storage signed URLs and return them to clients so they can upload images directly to Cloud Storage.
- [ ] D. Deploy a web server to receive images, save them in a file store, and update the application to retrieve them from that store.

### Explanation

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

---

## Question 53

*Domain 4: Integrating Applications with Google Cloud Services*

An App Engine application uses Cloud Trace to monitor request latency. Its `/product-details` endpoint fetches information for four distinct products. All four SKU identifiers are known before any lookup begins.

Cloud Trace shows that `/product-details` takes **133.059 ms**. Its four `/sku-details` calls run one after another, taking **30.059 ms** , **32.124 ms** , **29.329 ms** , and **30.287 ms** , respectively.

What should you do to reduce the response time?

- [ ] A. Move the SKU details into a database and replace the service calls with a database query.
- [x] B. Update `/product-details` to issue the four `/sku-details` requests in parallel.
- [ ] C. Move the application to a larger App Engine instance class.
- [ ] D. Switch the application’s disk to SSD Persistent Disk.

### Explanation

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

---

## Question 54

*Domain 4: Integrating Applications with Google Cloud Services*

Your application runs quickly in local tests but slows down significantly after deployment to a Compute Engine VM. You need to identify which application functions and call paths account for the slowdown.

What should you do?

- [ ] A. Open a case with Google Cloud Customer Care and report the performance difference between the local and deployed environments.
- [x] B. Use Cloud Profiler to identify the functions and call paths that account for the most execution time.
- [ ] C. Use Cloud Debugger snapshots to inspect the application state at a selected point in the code.
- [ ] D. Add timing logs to the application and analyze them in Cloud Logging to locate the slowdown.

### Explanation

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

---

## Question 55

*Domain 4: Integrating Applications with Google Cloud Services*

An analytics script reads a SQL file, submits its read-only query in batch mode through the BigQuery `bq` command-line tool, and redirects the output to another process. The CLI authenticates as a service account, and BigQuery returns a permission error when the script runs the query.

What should you do?

- [ ] A. Copy the source table into a new BigQuery dataset and point the CLI query at the copy.
- [x] B. Grant the service account BigQuery Job User on the project that runs the query and BigQuery Data Viewer on the source dataset.
- [ ] C. Save the SQL as a BigQuery view and change the CLI command to run `SELECT *` against that view.
- [ ] D. Grant the service account BigQuery Data Editor and BigQuery Data Viewer on the source dataset.

### Explanation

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

---

## Question 56

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your application runs in a Compute Engine managed instance group that autoscales based on average CPU utilization. During traffic spikes, response latency rises sharply while the group adds VMs. You also measure that new VMs are ready to serve traffic well before the configured autoscaler initialization period ends.

Which two autoscaler changes should you make to improve response latency during scale-out? **Choose two.**

- [ ] A. Add an `autoscale` label to the group’s instance template.
- [x] B. Shorten the autoscaler initialization period to match the measured startup time.
- [x] C. Lower the autoscaler’s target CPU utilization.
- [ ] D. Raise the autoscaler’s target CPU utilization.
- [ ] E. Remove the health check for individual VMs in the group.

### Explanation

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

---

## Question 57

*Domain 1: Designing Highly Scalable, Secure, and Reliable Cloud-Native Applications*

Your company stores 2 PB of application user data in BigQuery and has recently expanded to serve users in the European Union. The warehouse must meet two requirements:

  * Delete all account records associated with a user when that user requests deletion.

  * Keep all EU user data in one designated Google Cloud region within the EU, in a dataset reserved for EU users.

Which two actions should you take? **Choose two.**

- [ ] A. Use a Dataflow pipeline to filter out records for each deletion request and reload the remaining data into BigQuery.
- [ ] B. Create a Cloud Storage bucket in an EU region and store only EU user data there.
- [x] C. Create a BigQuery dataset in a single EU region and store only EU user data in that dataset.
- [x] D. Use BigQuery DML `DELETE` statements to remove the requesting user’s records from the relevant tables.
- [ ] E. Use BigQuery external tables to query user data stored in Cloud Storage.

### Explanation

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

---

## Question 58

*Domain 3: Configuring Cloud-Native Applications for Deployment*

Your `production` service runs in the App Engine standard environment with these settings in `app.yaml`:
    
          1. service: production
      2. instance_class: B1

You want this service version to scale with demand up to a maximum of five instances. Which block should you add to `app.yaml`?

- [ ] A.
      
            1. manual_scaling:
        2.   instances: 5
        3.   min_pending_latency: 30ms
- [x] B.
      
            1. basic_scaling:
        2.   max_instances: 5
        3.   idle_timeout: 10m
- [ ] C.
      
            1. manual_scaling:
        2.   max_instances: 5
        3.   idle_timeout: 10m
- [ ] D.
      
            1. basic_scaling:
        2.   instances: 5
        3.   min_pending_latency: 30ms

### Explanation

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

---

## Question 59

*Domain 3: Configuring Cloud-Native Applications for Deployment*

Your application runs in a zonal Compute Engine managed instance group with an application health check configured. You’re rolling out a new instance template. To control costs, the rollout must stay at or below the group’s target VM count. After replacing a VM, the rollout should proceed only when the replacement passes its health check.

Which rolling update settings should you use?

- [ ] A. Set `maxHealthy` to `1` and `maxUnhealthy` to `0`.
- [ ] B. Set `maxSurge` to `1` and `maxUnavailable` to `0`.
- [ ] C. Set `maxHealthy` to `0` and `maxUnhealthy` to `1`.
- [x] D. Set `maxSurge` to `0` and `maxUnavailable` to `1`.

### Explanation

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

---

## Question 60

*Domain 4: Integrating Applications with Google Cloud Services*

An application on Compute Engine repeatedly fails to serve a small fraction of requests. You trace the failures to one VM. Compute Engine reports that the VM is running, but SSH connections to it fail.

What should you do first to diagnose the problem?

- [ ] A. Delete the affected VM and create a replacement.
- [ ] B. Reboot the affected VM.
- [x] C. Inspect the affected VM’s serial port output for operating system errors.
- [ ] D. Take a snapshot of the VM’s boot disk, restore it to a new disk, and attach that disk to another VM.

### Explanation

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

---
