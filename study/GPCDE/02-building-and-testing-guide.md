# Domain 2 Study Guide — Building and Testing Applications

> Condensed from the 65-question bank in [`02-building-and-testing.md`](02-building-and-testing.md). Citations look like (Exam N · QM). Many scenarios repeat across exams with new wording, so look for the paired citations. Logging, tracing and profiling now live in domain 4. A handful of questions filed under this domain test auth, data or event design; lesson 11 collects them.

---

## 1. Developer environments and tools

### Key facts

- **Cloud Shell** is a browser terminal on a Google-managed VM. It has `gcloud`, `kubectl`, Git and other tools preinstalled and already authenticated, and it costs nothing. The **Cloud Shell Editor** adds a code editor. A repo you clone there lives on the remote VM, not on the computer you are sitting at (Exam 2 · Q16), (Exam 5 · Q31).
- **Cloud Code** is the Google Cloud extension for **VS Code** and the **JetBrains IDEs** (IntelliJ and others). It helps you build, run, debug and deploy apps for GKE and Cloud Run, and it can run a service in a local Cloud Run emulator (Exam 2 · Q56), (Exam 4 · Q17).
- **Cloud Workstations** are managed development environments that run in your project and VPC. Admins define **workstation configurations** centrally. Images come from Google's **preconfigured base images**, which you can extend with custom tools. Google updates the base images weekly, so rebuild your custom images to pick up patches. Private clusters reach resources behind VPC Service Controls or Private Service Connect (Exam 5 · Q16).
- **Gemini Cloud Assist** is the AI assistant in the Google Cloud console. It answers product questions, compares options, keeps conversation context for follow-ups, and helps design, operate and troubleshoot resources (Exam 6 · Q49).
- **Google Cloud CLI (`gcloud`)**: `gcloud compute scp --recurse` copies a local directory tree to a VM. `gsutil` (and its replacement `gcloud storage`) works with Cloud Storage, not VM disks (Exam 1 · Q6).
- **GKE access from a workstation:** install the gcloud CLI, sign in with your own identity, and run **`gcloud container clusters get-credentials`** for each cluster. It writes a context to your local kubeconfig and makes it current. Switch later with `kubectl config use-context` (Exam 4 · Q55), (Exam 6 · Q42).

### Which developer environment?

| Requirement in the stem | Pick | Why not the others |
|---|---|---|
| Urgent fix from a non-corporate computer; no source code stored locally | **Cloud Shell Editor**, then the team's pull request flow (Exam 2 · Q16) | Git on the public PC, or a VM running on it, stores code locally. A mounted bucket is not a Git workflow. |
| Run a workaround script from the repo quickly, with minimal extra cost, from a personal computer | **Cloud Shell**: clone and run (Exam 5 · Q31) | Installing VS Code + Cloud Code or the gcloud CLI takes setup time. Cloud Workstations needs a configuration and a paid VM. |
| Build, test and debug GKE apps from VS Code and IntelliJ | **Cloud Code** (Exam 2 · Q56) | Cloud Shell Editor and the terminal are browser tools. Workbench is for data science and ML. |
| Consistent, secure dev environments that reach private VPC resources and allow custom tools | **Private Cloud Workstations + central configurations + custom images on Google base images, rebuilt weekly** (Exam 5 · Q16) | Developer-built images break consistency. Cloud Code + VPN or IAP leaves each laptop different. |
| Quick comparison of two products, with follow-up questions, inside the console | **Gemini Cloud Assist** (Exam 6 · Q49) | Docs and the Architecture Center are not conversational. Public forums are slow and not authoritative. |

### Decision rules

- "No code on the local machine" or "laptop unavailable, fix it now": **Cloud Shell** (Exam 2 · Q16), (Exam 5 · Q31).
- Named desktop IDE (VS Code, IntelliJ) plus GKE or Cloud Run: **Cloud Code** (Exam 2 · Q56).
- Security baseline, private networks and custom tooling for many developers: **Cloud Workstations with centrally managed images** (Exam 5 · Q16).
- Several GKE clusters, developers on their own workstations with their own identities: **`gcloud container clusters get-credentials` locally**, one context per cluster (Exam 4 · Q55), (Exam 6 · Q42).
- Copy files to a VM: **`gcloud compute scp`**, with `--recurse` for directories (Exam 1 · Q6).

### Traps

- A shared or emailed kubeconfig file listing all clusters and users is not the recommended practice. Each developer generates their own entries with `get-credentials` (Exam 4 · Q55), (Exam 6 · Q42).
- Cloud Shell is wrong when the stem says developers must keep their **local** tools and terminal (Exam 4 · Q55), (Exam 6 · Q42).
- "Three terminals, one per cluster" is never the answer (Exam 6 · Q42).
- `gcloud compute mv` doesn't exist, and `gsutil cp` can't write to a VM path (Exam 1 · Q6).
- Cloud Workstations is overkill for a one-off urgent fix (Exam 5 · Q31).

---

## 2. AI coding assistants, MCP servers and AI-written tests

No question in the bank tests this yet, but the exam guide lists it (2.1 and 2.3). Know what each tool is.

### Key facts

- **Gemini Code Assist** is Google's AI coding assistant. It runs as an extension in VS Code, JetBrains IDEs, Cloud Workstations and the Cloud Shell Editor. It offers code completion, code generation from comments, chat about the open files, and **smart actions** such as explaining code and **generating unit tests**. Its **agent mode** can plan and carry out multi-step changes. The Enterprise edition can be customized with your private repositories.
- **Gemini CLI** is an open-source AI agent for the terminal. It can read your code, run commands and call tools.
- **Model Context Protocol (MCP)** is an open standard for connecting AI assistants to external tools and data. An **MCP server** exposes tools (for example "list Cloud Run services" or "query BigQuery") that an MCP client calls. Gemini Code Assist agent mode and Gemini CLI are MCP clients: you list servers in their settings file. Google provides MCP servers for Google Cloud services, plus open-source ones such as MCP Toolbox for Databases.
- **Gemini Cloud Assist** works in the console, not in the IDE. It helps with design, operations, troubleshooting and cost (Exam 6 · Q49).

### Writing unit tests with an AI assistant

- Select a function and ask the assistant to generate tests. Tell it the test framework (pytest, JUnit, Jest) and the cases you need: normal input, edge cases, errors.
- **Review every generated test.** Check that assertions test real behavior, that external services are mocked or emulated, and that the tests fail when the code is broken.
- Commit the tests and run them in Cloud Build like any other tests (lesson 9).

### Decision rules

- AI help inside the IDE (completion, chat, unit tests): **Gemini Code Assist**.
- AI help in the console about your project and products: **Gemini Cloud Assist** (Exam 6 · Q49).
- Let an AI assistant act on Google Cloud resources or private data: connect it to an **MCP server**, and grant that server only the IAM permissions it needs.

### Traps

- Generated tests are a starting point, not proof of correctness. Unreviewed tests can assert the current, buggy behavior.
- Don't paste secrets or credentials into prompts or MCP configuration files. Use Secret Manager and service account identities.

---

## 3. Source control and branching

### Key facts

- **Trunk-based development** (DORA): developers work in **small batches** on **short-lived branches** and merge into `main` **at least daily**, after automated checks pass. It surfaces integration problems early and supports frequent releases (Exam 4 · Q53), (Exam 6 · Q24).
- **Secure Source Manager** is Google Cloud's managed Git service. Access to its repositories is controlled with **Google Cloud IAM** (Exam 5 · Q2).
- **Cloud Source Repositories** is closed to new customers. Existing repositories still work and still connect to Cloud Build, which is why many stems say "an existing Cloud Source Repositories repository". New work uses Secure Source Manager, GitHub, GitLab or Bitbucket.

### Decision rules

- Frequent, reliable delivery or fewer merge conflicts: **trunk-based development, daily merges to `main`** (Exam 4 · Q53), (Exam 6 · Q24), (Exam 5 · Q2).
- Security team must control repository read/write with IAM: make **Secure Source Manager the primary repository** (Exam 5 · Q2).

### Traps

- Long-lived feature branches, change advisory board approvals, or merging "just before each release" are all distractors (Exam 4 · Q53), (Exam 6 · Q24).
- A GitHub primary mirrored to Secure Source Manager fails the IAM requirement: IAM must govern the repo where developers actually write (Exam 5 · Q2).

---

## 4. Emulating Google Cloud services locally

### Key facts

- The gcloud CLI installs and starts local emulators for **Pub/Sub, Bigtable, Spanner, Firestore and Datastore**, for example `gcloud beta emulators pubsub start --project=test-project`. Emulators are free, fast and isolated.
- Client libraries switch to an emulator when an environment variable is set: **`PUBSUB_EMULATOR_HOST`**, `BIGTABLE_EMULATOR_HOST`, `SPANNER_EMULATOR_HOST`, `FIRESTORE_EMULATOR_HOST`, `DATASTORE_EMULATOR_HOST`. `$(gcloud beta emulators pubsub env-init)` prints and applies the export line. Running `env-init` by itself only prints it (Exam 4 · Q58), (Exam 5 · Q6).
- The **Pub/Sub emulator supports message ordering**. Enable ordering on the subscription and publish with one ordering key (Exam 3 · Q58), (Exam 6 · Q69).
- The **Functions Framework** runs a Cloud Run function (formerly Cloud Functions) locally. You can `curl` mock CloudEvents, such as Cloud Storage events, at it (Exam 4 · Q26).
- **Cloud Code** can run a Cloud Run service in a **local Cloud Run emulator** (Exam 4 · Q17).
- **Minikube** is a single-node local Kubernetes cluster. **Skaffold** (`skaffold dev`) watches files, then rebuilds, tests and redeploys automatically. Skaffold is also what Cloud Deploy uses to render and deploy (Exam 4 · Q43).
- Emulators test **functionality**, not performance. The Spanner emulator has no real performance characteristics (Exam 5 · Q5), (Exam 6 · Q59).

### Decision rules

- Test Pub/Sub publishing from a workstation without touching the real service: **start the emulator with a valid test project ID, export `PUBSUB_EMULATOR_HOST`** (Exam 4 · Q58), (Exam 5 · Q6).
- Verify that a subscriber applies updates in order, cheaply and repeatably: **publisher + subscriber against the emulator, ordering enabled, one ordering key** (Exam 3 · Q58), (Exam 6 · Q69).
- Integration test of a subscriber that handles card data: **emulator + a publisher that sends a predefined set of synthetic messages** (Exam 2 · Q15).
- Microservices on Cloud Run with Bigtable and Pub/Sub, fast and cheap iteration: **run the containers locally against the emulators, deploy after local tests pass** (Exam 5 · Q15).
- Investigate production errors with mock messages: **Pub/Sub emulator + the app in Cloud Code's Cloud Run emulator, log level DEBUG or INFO**, publish to local topic A (Exam 4 · Q17).
- Shorten the edit-test loop of a function triggered by Cloud Storage: **Functions Framework locally + curl mock events** (Exam 4 · Q26).
- Local loop that mirrors a GKE deployment with low resource use: **Minikube + Skaffold** (Exam 4 · Q43).

### Traps

- `api_endpoint_overrides/pubsub` pointing at a "pubsubemulator" URL is fake. Enabling the API, or using Cloud Code, and pointing at `pubsub.googleapis.com` hits the real service (Exam 5 · Q6), (Exam 4 · Q58).
- Mocking the Pub/Sub client never exercises the broker, so it can't prove ordering. Per-tester topics cost money and setup. Subscription filters don't test ordering (Exam 3 · Q58), (Exam 6 · Q69).
- Never replay captured production messages into tests, especially card data. Random payloads can't be checked against expected results (Exam 2 · Q15).
- Pointing the **production** app at local topics, or publishing mock messages to production topic A, mixes test traffic into production (Exam 4 · Q17).
- Rewriting an event function as an HTTP function, or editing a copy in production, changes what you test (Exam 4 · Q26).
- Docker Compose doesn't run Kubernetes manifests. Terraform + kubeadm provisions clusters. kaniko + Tekton is in-cluster CI, too heavy for a laptop (Exam 4 · Q43).
- Deploying every iteration and testing in the cloud is slower and costs more than local emulators (Exam 5 · Q15).

---

## 5. Building and storing images with Cloud Build and Artifact Registry

### Key facts

- **Cloud Build** runs each build step in a container. A `cloudbuild.yaml` lists the steps. **`gcloud builds submit`** uploads the source directory and runs the config (Exam 2 · Q27).
- **Artifact Registry** stores container images and language packages. Docker image paths look like `LOCATION-docker.pkg.dev/PROJECT/REPO/IMAGE:TAG`. It replaces Container Registry (`gcr.io`). The `gcr.io/cloud-builders/...` names are Cloud Build's builder images, which still work.
- **Buildpacks** build an image from source with no Dockerfile. Use `pack build` with Google Cloud buildpacks, or a Cloud Build job that uses buildpacks, and give the destination image URI. `gcloud run deploy --source` also uses buildpacks, but by default it pushes to the `cloud-run-source-deploy` repository (Exam 4 · Q15).
- **Custom builder:** if a step needs a tool that no builder image has, build your own builder image with the tool and use it in the step (Exam 1 · Q14).
- All steps share the **`/workspace`** volume, which holds the checked-out source. Files written there are visible to later steps in the same build (Exam 3 · Q9), (Exam 3 · Q29).
- **Step order:** steps run in order by default. `waitFor: ['-']` starts a step at the beginning of the build. A step without `waitFor` waits for all earlier steps (Exam 2 · Q32).
- **Cross-project publishing:** builds and repositories can live in different projects. Grant the **build's service account** write access (Artifact Registry Writer) on the central repository (Exam 1 · Q37).
- **Image references:** a **digest** (`IMAGE@sha256:...`) always means the same image. Tags are pointers that can move, including `latest` and semantic versions (Exam 2 · Q1). A **unique version tag per release** that is never reused also makes rollbacks reliable. Artifact Registry can enforce **immutable tags** (Exam 6 · Q9).
- Cloud Build can also build **non-container artifacts**, such as a versioned custom Compute Engine image that you promote unchanged through environments (Exam 3 · Q15).

### Decision rules

- Build from a Dockerfile and push to Artifact Registry: **docker build + docker push steps in `cloudbuild.yaml`, then `gcloud builds submit`** (Exam 2 · Q27).
- No Dockerfile, image must go to a specific central repository: **`pack build`** or **a Cloud Build buildpacks job**, both with the destination set (Exam 4 · Q15).
- Missing build tool: **custom builder image** (Exam 1 · Q14).
- Pass a file between steps, or edit source for later steps only: **write it under `/workspace`** (Exam 3 · Q9), (Exam 3 · Q29).
- Copy assets between buckets as part of a release: **a `gcloud storage cp --recursive` step before the promotion step** (Exam 2 · Q32).
- One central registry for many teams' builds: **Artifact Registry repo in an ops project + IAM grant to each team's build service account** (Exam 1 · Q37).
- Every environment must deploy the exact built image: **the digest** (Exam 2 · Q1). Reliable rollback with least overhead: **unique version tag per release in the existing repo** (Exam 6 · Q9).
- VM-only policy, same OS and runtime in every environment: **Cloud Build bakes a versioned custom Compute Engine image per release, promoted unchanged** (Exam 3 · Q15).

### Traps

- `gcloud run deploy --image` deploys an image that already exists. `gcloud artifacts docker tags add` only retags. A config that runs `app deploy` targets App Engine (Exam 2 · Q27).
- Uploading source to Artifact Registry builds nothing. `--platform=kubernetes` doesn't build. `--source` with the destination unset goes to the default repo, not the central one (Exam 4 · Q15).
- Downloading a tool from the internet during the build hurts reproducibility and security. Committing binaries bloats the repo (Exam 1 · Q14).
- Cloud Storage, instance metadata or an HTTP server for passing files between steps is extra moving parts (Exam 3 · Q9).
- If the corrected files are needed only by later steps, don't commit them back to the repo (Exam 3 · Q29).
- `gcloud cp -A` is not a valid command. Startup scripts in `app.yaml` mix data movement into the app (Exam 2 · Q32).
- Service account keys or registry passwords committed to the repo are always wrong. Per-team registries break "single registry" (Exam 1 · Q37).
- `latest` and semantic-version tags can be reassigned. A repository per version is overhead. Rebuilding per environment produces different images (Exam 2 · Q1), (Exam 6 · Q9).
- Web Deploy onto the latest patched base image lets environments drift. GKE or Cloud Run break the "run directly on VMs" policy (Exam 3 · Q15).

---

## 6. Making builds faster

### Key facts

- **More vCPUs:** run Cloud Build on a larger machine type. This helps CPU-bound steps that can use multiple cores (Exam 3 · Q10), (Exam 6 · Q83).
- **Layer cache:** pull a previously built image and pass it to **`docker build --cache-from`**. Docker reuses layers whose inputs haven't changed (Exam 4 · Q44), (Exam 6 · Q30).
- Docker checks the cache in instruction order. Copy `requirements.txt` and install dependencies **before** `COPY . /app`, or every source change invalidates the dependency layer (Exam 6 · Q83).
- Remove redundant steps: a separate `pip install` step is wasted work when the Dockerfile already installs the packages (Exam 6 · Q68).
- Keep the **push** step: Cloud Run deploys from a registry, so the image must be in Artifact Registry before `gcloud run deploy` (Exam 4 · Q44), (Exam 6 · Q68).

### Build speed

| Option | Faster? |
|---|---|
| Higher-vCPU machine type | **Yes**, for CPU-bound steps (Exam 3 · Q10), (Exam 6 · Q83) |
| `--cache-from` a previous image | **Yes** (Exam 3 · Q10), (Exam 4 · Q44), (Exam 6 · Q30), (Exam 6 · Q83) |
| Drop a redundant `pip install` step | **Yes** (Exam 6 · Q68) |
| Remove the `docker push` step | No, the deploy step then can't pull the image (Exam 4 · Q44), (Exam 6 · Q68) |
| Store images in Cloud Storage, or cache with Cloud CDN | No, Cloud Run deploys from a registry and the build gains no layer reuse (Exam 4 · Q44), (Exam 6 · Q30) |
| Private pool + self-run registry in a VPC | No, more infrastructure and no cache (Exam 4 · Q44), (Exam 6 · Q30) |
| `ubuntu:latest` + apt-installed Python instead of `python:3.7-alpine` | No, a larger image and an extra install (Exam 3 · Q10) |
| Fetch source from Cloud Storage during the build | No (Exam 3 · Q10), (Exam 6 · Q83) |
| `docker build --squash` | No, it merges layers and doesn't reuse them (Exam 6 · Q30) |

### Decision rules

- "Builds take too long", choose two: **more vCPUs + `--cache-from`** (Exam 3 · Q10), (Exam 6 · Q83).
- Layers rebuilt although inputs didn't change: **`--cache-from` the previous image** (Exam 6 · Q30).
- "Eliminate unnecessary work" in a Cloud Run pipeline: **drop redundant steps, add `--cache-from`, keep the push** (Exam 4 · Q44), (Exam 6 · Q68).

### Traps

- A private pool is about network access and isolation, not speed (Exam 4 · Q44), (Exam 6 · Q30).
- `--cache-from` needs the cache image to be available locally: pull it first (Exam 6 · Q68).

---

## 7. Cloud Build triggers and CI pipelines

### Key facts

- A **trigger** starts a build from a source event. Trigger types: **push to a branch**, **push of a tag**, **pull request**, **Pub/Sub message**, **webhook** and **manual**.
- Cloud Build is **managed**: no CI servers to run, unlike Jenkins or a CI tool on a VM (Exam 2 · Q4), (Exam 4 · Q40).
- Branch-push triggers fit "deploy every push to dev" (Exam 4 · Q34). Tag-push triggers fit "release only selected commits": push a tag such as `v1.2.0` on the commit you choose (Exam 1 · Q48).
- Cloud Run's built-in "continuous deployment" setup connects GitHub, GitLab or Bitbucket, not Cloud Source Repositories. For CSR, create the Cloud Build trigger yourself (Exam 4 · Q40).
- CI (build and test) belongs in Cloud Build. Spinnaker and Cloud Deploy are CD tools (Exam 2 · Q53).

### Decision rules

- Build and test on every push with minimal ops: **Cloud Build trigger + `cloudbuild.yaml`** (Exam 2 · Q4).
- Build + deploy config already exists, deploy new code efficiently: **trigger on push to the development branch** (Exam 4 · Q34).
- Fully managed build and deploy to Cloud Run on each push to the release branch: **Cloud Build repository trigger that builds and deploys** (Exam 4 · Q40).
- Keep building every commit but release only selected ones: **add a tag-pattern trigger** (Exam 1 · Q48).
- Pre-production validation with automated feedback for GKE services: **Cloud Build triggered by Git events**. The bank keys a tag trigger (Exam 2 · Q53); see ⚠️.

### Traps

- Webhook and Pub/Sub triggers add plumbing when a native repository trigger exists. A daily cron job is not "on push" (Exam 4 · Q34).
- A second repository for releases splits history. Branch-name conventions don't select one commit on `master`. Manual builds aren't automated (Exam 1 · Q48).
- Pub/Sub → App Engine "build service" chains are home-made CI (Exam 2 · Q4).
- Forks are not trigger events (Exam 2 · Q53).

---

## 8. Supply-chain security: scanning, provenance and Binary Authorization

### Key facts

- **Artifact Analysis** (formerly Container Analysis) scans images **automatically when they are pushed** to Artifact Registry for known vulnerabilities in OS and language packages, whatever base image was used (Exam 3 · Q3).
- **Artifact Registry Pub/Sub notifications:** Artifact Registry publishes a message to the `gcr` topic for every push, whether it came from a pipeline or a developer's laptop. A **Cloud Build Pub/Sub trigger** can start a pipeline from it (Exam 5 · Q60).
- **Build provenance:** Cloud Build generates **SLSA Build Level 3** provenance for images it pushes through the config's `images` field. It records the builder, the source and the image digest. Set `requestedVerifyOption: VERIFIED` to fail the build if provenance can't be generated (Exam 6 · Q16).
- **Binary Authorization** enforces a deploy-time policy on **GKE and Cloud Run**: only images with the required **attestations** may run. An **attestor** verifies attestations. Cloud Build can create one automatically (the `built-by-cloud-build` attestor), or a pipeline step can sign one with a Cloud KMS key (Exam 5 · Q44), (Exam 6 · Q16).
- **Private worker pools** run builds in your network, and can have **no public egress**. **VPC Service Controls** perimeters stop data leaving through Google APIs (Exam 5 · Q29).

### Which control does what?

| Need | Control |
|---|---|
| Find CVEs in pushed images | **Artifact Analysis scanning** (Exam 3 · Q3) |
| React to every image push | **AR Pub/Sub notification → Cloud Build Pub/Sub trigger** (Exam 5 · Q60) |
| Prove how an image was built | **Cloud Build SLSA provenance** (Exam 6 · Q16) |
| Block images that lack an attestation | **Binary Authorization** (Exam 5 · Q44), (Exam 6 · Q16) |
| Keep source and artifacts from leaving | **Private pool without public egress + VPC Service Controls** (Exam 5 · Q29) |

### Decision rules

- Scan finished images from many base OSes without changing team workflows: **turn on automatic scanning for the Artifact Registry repos** (Exam 3 · Q3).
- Every push, including manual ones, must start a scan pipeline: **AR notifications to Pub/Sub + Cloud Build Pub/Sub trigger** (Exam 5 · Q60).
- Only images that passed regression tests may run, Binary Authorization already on: **create an attestor and a policy; add a Cloud Build step that attests the image after tests pass** (Exam 5 · Q44).
- SLSA Level 3 provenance + Cloud Run blocks unattested images: **Cloud Build with verified provenance + Binary Authorization on the Cloud Run services** (Exam 6 · Q16).
- Only pipeline-built images and no exfiltration: **private pool without public egress + VPC Service Controls + Binary Authorization** (Exam 5 · Q29).
- Match the attestation to the gate in the stem: tests passed → attest after tests; a vulnerability-scan attestation proves something else (Exam 5 · Q44).

### Traps

- Scanning **source code** on check-in misses the packages inherited from the base image. Banning community base images is policy, not scanning (Exam 3 · Q3).
- A step in the publishing pipeline misses images pushed from laptops. A Cloud Run function in the middle, or a scheduled poll, is more work (Exam 5 · Q60).
- Immutable tags and workstation builds give no provenance. Cloud Deploy promotes releases; it doesn't produce build provenance (Exam 6 · Q16).
- Voucher adds components. Pod Security Standards don't verify image origin (Exam 5 · Q44).
- The default worker pool runs outside your network. CMEK protects data at rest only. Firewall rules don't stop exfiltration through Google APIs (Exam 5 · Q29).

---

## 9. Automated testing in Cloud Build

### Key facts

- Put **unit tests, integration tests and the deploy in one build**, as separate steps. A failed step stops the build, so the deploy runs only if the tests pass. Cloud Build records each step's status, so the failed stage is visible in the build history (Exam 1 · Q43), (Exam 4 · Q10), (Exam 6 · Q67).
- Run the trigger as a **user-specified service account** with only the permissions it needs, such as the one account allowed to deploy (Exam 4 · Q10), (Exam 6 · Q67).
- Steps run in order and the build stops at the first failure. To **clean up after a failed test**, have the test step save its result to a file in `/workspace` and exit 0. The cleanup step runs, then a final step reads the file and fails the build if needed (Exam 6 · Q95).
- **Environment variables don't carry between steps**: each step is a new container. Files in `/workspace` do carry (Exam 6 · Q95).
- **Integration tests in Cloud Build:** steps share the `cloudbuild` Docker network, so you can start dependencies (an emulator, a database container, Docker Compose services) in one step and test against them in the next. For a full environment, provision it with IaC.
- **Isolated system-test environments:** Cloud Build applies **Terraform** that creates a separate project and deploys the service there (Exam 4 · Q60).
- **Performance tests against Spanner** for each commit, with concurrent builds: create a **dedicated Spanner instance per build in an existing test project**, load data, test, delete it (Exam 5 · Q5), (Exam 6 · Q59).

### Decision rules

- Deploy only after unit tests pass, with one authorized account: **Cloud Build runs as that service account, tests first, deploys from the same build** (Exam 4 · Q10), (Exam 6 · Q67).
- Engineers must see which stage failed: **separate build steps for compile, unit and integration tests** (Exam 1 · Q43).
- Cleanup must run even when the test fails, and the build must still fail: **result file in `/workspace`, exit 0, clean up, final check step** (Exam 6 · Q95).
- Repeatable, isolated environment for system tests: **Cloud Build + Terraform + separate project** (Exam 4 · Q60).
- Concurrent per-commit performance tests: **ephemeral Spanner instance per build** (Exam 5 · Q5), (Exam 6 · Q59).

### Traps

- Testing after deploying, manual deploys after tests, or approval requests don't enforce "only after tests pass" (Exam 4 · Q10), (Exam 6 · Q67).
- Tests as `RUN` lines in the Dockerfile, one combined step, or a separate build hide which stage failed (Exam 1 · Q43).
- Moving the delete before the test, or adding `waitFor`, doesn't solve cleanup after failure (Exam 6 · Q95).
- A new revision of the production service with a traffic split is not isolated. Plain `gcloud` scripts are less repeatable than Terraform (Exam 4 · Q60).
- The Spanner emulator can't measure performance. One shared instance lets runs interfere. A new project per build adds slow setup and quota issues (Exam 5 · Q5), (Exam 6 · Q59).

---

## 10. Load, resilience and release testing

### Key facts

- Google's pattern for load testing at scale: **distributed Locust or JMeter workers on an autoscaling GKE cluster**, with **Cloud Trace** to find which component is slow (Exam 3 · Q2).
- For JMeter that must run inside a test VPC: a **Compute Engine VM** as the load generator, a **log sink to BigQuery** for request-level queries, and **Data Studio** (called Looker Studio from 2022 to 2026) for charts (Exam 5 · Q17).
- **Chaos engineering** injects a controlled failure (for example, a dependency outage) and measures whether critical requests still succeed and how fast the service recovers (Exam 6 · Q26).
- **Testing in production with real traffic:**
  - **A/B test**: a randomized split of real users between versions at a set ratio. Use **weighted traffic splitting** between backend services on the load balancer (Exam 6 · Q8), or **weighted routing in Cloud Service Mesh** on GKE (Exam 6 · Q60).
  - **Canary with automated analysis**: send a little traffic to the candidate, compare its metrics with the stable version, and promote only if it passes. Spinnaker (and Cloud Deploy) can do this (Exam 3 · Q6).
  - **Feature flag**: deploy code with the feature off, then enable it for a small cohort and widen it. Turn it off without a redeploy (Exam 6 · Q17).

### Which test?

| Question in the stem | Test |
|---|---|
| "Can it handle N requests per second, and what is the bottleneck?" | **Load test: Locust/JMeter on GKE + Cloud Trace** (Exam 3 · Q2) |
| "Load generator inside the test VPC, query request logs" | **JMeter on a VM + log sink to BigQuery + Data Studio** (Exam 5 · Q17) |
| "Still works when a dependency fails? How fast does it recover?" | **Chaos experiment** (Exam 6 · Q26) |
| "Randomized comparison of two versions at a ratio" | **Weighted split (LB or mesh)** (Exam 6 · Q8), (Exam 6 · Q60) |
| "Validate the candidate automatically before it serves users, roll back fast" | **Automated canary analysis** (Exam 3 · Q6) |
| "Ship now, enable later for a small group, kill switch" | **Feature flag** (Exam 6 · Q17) |

### Decision rules

- Thousands of transactions per second, autoscaling load generator, find the slow component: **GKE + Locust/JMeter + Cloud Trace** (Exam 3 · Q2).
- Resilience and recovery time: **controlled chaos experiment**, not load tests or more unit tests (Exam 6 · Q26).
- Randomized A/B with attribution behind a global external Application Load Balancer: **weighted split between two backend services** (Exam 6 · Q8).
- A/B on GKE with a controlled share of production traffic: **Cloud Service Mesh, a Deployment and Service per version, weighted routing** (Exam 6 · Q60).

### Traps

- Cloud Tasks with Cloud Scheduler is not a load tester. One ApacheBench VM doesn't scale. VPC Flow Logs don't show app latency (Exam 3 · Q2).
- Logs in Cloud Storage need conversion before Data Studio can chart them. A load generator on a workstation is outside the VPC (Exam 5 · Q17).
- Header-based routing isn't random. Mirroring doesn't serve responses from the new version. A flag on one instance isn't a controlled ratio (Exam 6 · Q8).
- `Recreate` causes downtime. A plain `RollingUpdate` has no controlled traffic share. Switching Ingress to a new namespace is a cutover (Exam 6 · Q60).
- Engineer-run canary checks are not automated. An A/B test with live users isn't validation before users see it. Shadow traffic doesn't support promotion decisions by itself (Exam 3 · Q6).
- Blue/green and rolling updates deploy the feature to everyone; only a flag separates deploy from release (Exam 6 · Q17).

---

## 11. Other scenarios in this domain: auth, data and events

These questions are filed under domain 2 in the bank but test design topics. Learn the rule for each.

### Key facts

- **IAP for an internal web app:** put an **external Application Load Balancer** with HTTPS in front of the VM and enable **Identity-Aware Proxy** on the backend service. Grant access to the Workspace domain. Users sign in from anywhere, no VPN (Exam 2 · Q28).
- **Acting on behalf of a user:** use the **OAuth 2.0 authorization code flow**. Redirect to Google, receive the code at the backend callback, exchange it for an access token on the server, and call the API with the token (Exam 4 · Q12).
- **Service-to-service calls with their own identities:** give each calling Cloud Run service **its own service account**. API Gateway validates the **short-lived signed JWTs** they get from that identity. No keys to manage (Exam 6 · Q10).
- **Spanner keys:** a composite primary key with a **random UUID first** spreads writes. Sequential IDs create hotspots. Spanner, not Cloud SQL, scales globally (Exam 4 · Q16).
- **Event-driven processing that scales to zero:** a **Cloud Run function with a Pub/Sub trigger** on the topic (Exam 4 · Q45).
- **Move reporting off a production Cloud SQL database:** replicate tables into **BigQuery with Datastream** (Exam 5 · Q30).

### Decision rules

- Workspace users, any location, single VM web app: **HTTPS LB + IAP** (Exam 2 · Q28).
- User-delegated API access: **authorization code flow, token exchange on the backend** (Exam 4 · Q12).
- Per-caller identity with least credential work: **attached service accounts + signed JWTs** (Exam 6 · Q10).
- Global relational writes with a uniqueness constraint: **Spanner, UUID-first composite key** (Exam 4 · Q16).
- Process messages as they arrive, pay nothing while idle: **Pub/Sub trigger on a function** (Exam 4 · Q45).
- Up-to-date analytics copy of OLTP data: **Datastream to BigQuery** (Exam 5 · Q30).

### Traps

- Never collect a user's Google password, and never store the authorization code in a cookie (Exam 4 · Q12).
- Shared API keys don't give per-caller identity. Exported service account keys add rotation work (Exam 6 · Q10).
- A firewall rule for the corporate proxy fails "from any location". A site-to-site VPN doesn't serve remote users (Exam 2 · Q28).
- A function with a trigger doesn't also need its own pull subscription. VMs and GKE pay while idle (Exam 4 · Q45).
- Hourly CSV exports and clones go stale. Dual writes to Bigtable add app complexity (Exam 5 · Q30).

---

## ⚠️ Questionable answers

| Item | Issue |
|---|---|
| **(Exam 2 · Q53)** | "Fast feedback on code defects" usually means building and testing on **every push** (a branch trigger). Git tags normally mark release candidates. The key (Cloud Build on tag pushes) is still the best option offered, and a note now says so. The real lesson: Cloud Build for CI, Spinnaker for CD. |
| **(Exam 5 · Q17)** | A single JMeter VM is right here because the stem requires the generator inside the test VPC. For load at scale, Google's pattern is distributed workers on GKE (Exam 3 · Q2). |
| **(Exam 5 · Q5)**, **(Exam 6 · Q59)** | A new Spanner instance per commit is the bank's answer. Creating an instance takes minutes and costs money, so in practice teams also use small instances or a pool. On the exam, pick the per-build instance in an existing project. |

---

## Last-minute cheat sheet

- No local code, or laptop unavailable: **Cloud Shell (+ Editor)** (Exam 2 · Q16), (Exam 5 · Q31).
- VS Code or IntelliJ with GKE: **Cloud Code** (Exam 2 · Q56). Secure, consistent dev environments in a VPC: **private Cloud Workstations + central images rebuilt weekly** (Exam 5 · Q16).
- Ask about products in the console: **Gemini Cloud Assist** (Exam 6 · Q49). AI in the IDE and unit test generation: **Gemini Code Assist**. Tools for AI agents: **MCP servers**.
- Multiple GKE clusters: **`gcloud container clusters get-credentials` on each workstation** (Exam 4 · Q55), (Exam 6 · Q42). Copy to a VM: **`gcloud compute scp --recurse`** (Exam 1 · Q6).
- **Trunk-based development**, daily merges (Exam 4 · Q53), (Exam 6 · Q24). IAM on the repo: **Secure Source Manager** (Exam 5 · Q2).
- Pub/Sub locally: **emulator + `PUBSUB_EMULATOR_HOST`** (Exam 4 · Q58), (Exam 5 · Q6). Ordering tests: **emulator with ordering** (Exam 3 · Q58), (Exam 6 · Q69). Synthetic test data only (Exam 2 · Q15).
- Cloud Run + Bigtable + Pub/Sub iteration: **local containers + emulators** (Exam 5 · Q15). Debug with mock messages: **Pub/Sub emulator + Cloud Code Cloud Run emulator** (Exam 4 · Q17).
- Storage-triggered function: **Functions Framework + curl** (Exam 4 · Q26). Local K8s loop: **Minikube + Skaffold** (Exam 4 · Q43).
- Build + push: **`cloudbuild.yaml` docker build/push + `gcloud builds submit`** (Exam 2 · Q27). No Dockerfile, central repo: **buildpacks with a destination** (Exam 4 · Q15). Missing tool: **custom builder** (Exam 1 · Q14).
- Share files between steps: **`/workspace`** (Exam 3 · Q9), (Exam 3 · Q29). Bucket copy before promotion: **`gcloud storage cp --recursive`** (Exam 2 · Q32).
- Central registry: **ops-project repo + IAM for build SAs** (Exam 1 · Q37). Exact image: **digest** (Exam 2 · Q1). Rollback: **unique version tags** (Exam 6 · Q9). VMs: **custom image per release** (Exam 3 · Q15).
- Faster builds: **more vCPUs + `--cache-from`**, keep the push (Exam 3 · Q10), (Exam 6 · Q83), (Exam 4 · Q44), (Exam 6 · Q68), (Exam 6 · Q30).
- Push triggers with minimal ops (Exam 2 · Q4), (Exam 4 · Q34), (Exam 4 · Q40). Selected releases: **tag trigger** (Exam 1 · Q48), (Exam 2 · Q53).
- CVEs: **Artifact Analysis on push** (Exam 3 · Q3). Every push starts a pipeline: **AR → Pub/Sub → Cloud Build trigger** (Exam 5 · Q60).
- Tested images only: **attestor + policy + attest step after tests** (Exam 5 · Q44). SLSA L3: **Cloud Build provenance + Binary Authorization** (Exam 6 · Q16). No exfiltration: **private pool + VPC-SC** (Exam 5 · Q29).
- Test then deploy in one build as the deploy SA (Exam 4 · Q10), (Exam 6 · Q67). Separate steps per stage (Exam 1 · Q43). Cleanup on failure: **result file, exit 0, final check** (Exam 6 · Q95).
- Isolated system tests: **Terraform → new project** (Exam 4 · Q60). Spanner perf tests: **instance per build** (Exam 5 · Q5), (Exam 6 · Q59).
- Load test: **Locust/JMeter on GKE + Trace** (Exam 3 · Q2); in a VPC: **JMeter VM → BigQuery → Data Studio** (Exam 5 · Q17). Resilience: **chaos experiment** (Exam 6 · Q26).
- A/B: **weighted split** (Exam 6 · Q8), (Exam 6 · Q60). Automated canary: **Spinnaker canary analysis** (Exam 3 · Q6). Ship dark: **feature flag** (Exam 6 · Q17).
- Odd ones: **LB + IAP** (Exam 2 · Q28), **OAuth code flow** (Exam 4 · Q12), **SA JWTs to API Gateway** (Exam 6 · Q10), **Spanner UUID key** (Exam 4 · Q16), **Pub/Sub-triggered function** (Exam 4 · Q45), **Datastream → BigQuery** (Exam 5 · Q30).
