# Domain 2 — Building and Testing Applications

65 questions. Answers are collapsed — try each question before expanding it.

## Quick-review: memory hooks

- **VM directory copy:**`**gcloud compute scp --recurse**`**.** *(Q1.6)*
- Missing build tool → package it in a builder image → reference the image in a step. *(Q1.14)*
- **Build in the team project. Grant write access on the destination repository.** *(Q1.37)*
- **One Cloud Build step for each stage you need to diagnose independently.** *(Q1.43)*
- **Branch pushes build changes. Release tags select versions.** *(Q1.48)*
- Tags label releases. Digests pin artifacts. *(Q2.1)*
- The push starts the build. `cloudbuild.yaml` defines the work. *(Q2.4)*
- Emulate the service. Control the messages. Check the outcome. *(Q2.15)*
- Follow the checkout. Its location determines where the source is stored. *(Q2.16)*
- Define the build, submit the source, push the image. *(Q2.27)*
- Workspace sign-in → IAP access check → application. *(Q2.28)*
- Copy release assets first. Promote after the copy succeeds. *(Q2.32)*
- The Git event starts validation. Passing tests let the artifact move forward. *(Q2.53)*
- For GKE development inside VS Code or IntelliJ, think Cloud Code. *(Q2.56)*
- Scale the generators, count successful transactions, and trace the delays. *(Q3.2)*
- Push the image to Artifact Registry. Review its findings in Artifact Analysis. *(Q3.3)*
- Test the candidate, compare it with the baseline, and promote on a pass. *(Q3.6)*
- Same build, shared file, `/workspace`. *(Q3.9)*
- Give CPU-bound steps more CPU. Reuse layers with unchanged inputs. *(Q3.10)*
- Bake the Windows image once. Promote that exact version. *(Q3.15)*
- Edit in `/workspace`. Later steps see the changes. *(Q3.29)*
- The ordering key groups the messages. The assertion checks the work. *(Q3.58)*
- The test result controls when deployment runs. The service account controls whether it has permission to run. *(Q4.10)*
- Send the code to the token endpoint. Send the access token to the API. *(Q4.12)*
- Buildpacks create the image. The image URI selects the repository. *(Q4.15)*
- The full key identifies the row. The first key column drives write distribution. *(Q4.16)*
- Local app, local topics, repeatable inputs. *(Q4.17)*
- Keep the event handler. Replay the event locally. *(Q4.26)*
- The push starts the pipeline. The YAML runs it. *(Q4.34)*
- A push starts the trigger. Cloud Build builds and deploys the commit. *(Q4.40)*
- Minikube runs Kubernetes. Skaffold watches, builds, tests, and deploys. *(Q4.43)*
- Pull the previous image, reuse matching layers, push the new image, then deploy. *(Q4.44)*
- Publish to the topic. Let the trigger invoke the function. *(Q4.45)*
- Small changes, short branches, daily merges. *(Q4.53)*
- `get-credentials` sets up GKE access. `use-context` switches saved targets. *(Q4.55)*
- Start the emulator. Set the host. Run the test. *(Q4.58)*
- Separate project, declarative setup, automated tests. *(Q4.60)*
- IAM governs the repository. Small merges keep `main` current. *(Q5.2)*
- One build, one Spanner instance, one independent benchmark. *(Q5.5)*
- Start the emulator. Point the application client at its host and port. *(Q5.6)*
- Run locally. Emulate dependencies. Deploy after the integration tests pass. *(Q5.15)*
- Standardize the configuration. Customize the image. Keep access private. *(Q5.16)*
- Generate on Compute Engine. Query in BigQuery. Visualize in Data Studio. *(Q5.17)*
- Private pool for the build. Perimeter for the data. Attestation for deployment. *(Q5.29)*
- Transact in Cloud SQL. Stream with Datastream. Report in BigQuery. *(Q5.30)*
- Browser, Git, and `gcloud` ready to use. Think Cloud Shell. *(Q5.31)*
- Tests pass. Attest the digest. Require the attestation. *(Q5.44)*
- Trigger at the registry. Scan by digest. *(Q5.60)*
- Weighted routing splits live exposure. The recorded variant connects exposure to sales. *(Q6.8)*
- Build once per release. Deploy a stable reference. Roll back to the retained image. *(Q6.9)*
- One runtime identity per caller. Short-lived tokens with managed signing. *(Q6.10)*
- Cloud Build produces the evidence. Binary Authorization enforces the deployment rule. *(Q6.16)*
- Deploy with the flag off. Expand by cohort. Disable the feature if the dependency fails. *(Q6.17)*
- Small changes. Short branches. Daily merges. *(Q6.24)*
- Introduce a controlled failure. Measure impact. Verify recovery. *(Q6.26)*
- Use `--cache-from` to reuse build work across runs. *(Q6.30)*
- Get credentials to configure access. Use a context to choose the cluster. *(Q6.42)*
- Use console chat for a comparison you can refine. *(Q6.49)*
- For concurrent Spanner benchmarks, give each build its own instance. *(Q6.59)*
- Keep both versions ready and set the traffic split at the gateway. *(Q6.60)*
- The service account authorizes deployment. A passing test step lets it proceed. *(Q6.67)*
- Reuse layers during the build. Publish the new tag before deployment. *(Q6.68)*
- Same key, ordering enabled, assert the processed sequence. *(Q6.69)*
- Add CPU for parallel work. Reuse layers when inputs match. *(Q6.83)*
- Save the result. Clean up. Then report the failure. *(Q6.95)*

## Questions

### Exam 1 · Q6

You need to transfer the `local-scripts` directory, including every file and subdirectory, from your workstation to a Compute Engine VM.

Which command performs this copy?

- A. `gsutil cp --project "my-gcp-project" -r ~/local-scripts/ gcp-instance-name:~/server-scripts/ --zone "us-east1-b"`
- B. `gsutil cp --project "my-gcp-project" -R ~/local-scripts/ gcp-instance-name:~/server-scripts/ --zone "us-east1-b"`
- C. `gcloud compute scp --project "my-gcp-project" --recurse ~/local-scripts/ gcp-instance-name:~/server-scripts/ --zone "us-east1-b"`
- D. `gcloud compute mv --project "my-gcp-project" --recurse ~/local-scripts/ gcp-instance-name:~/server-scripts/ --zone "us-east1-b"`

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. `gcloud compute scp --project "my-gcp-project" --recurse ~/local-scripts/ gcp-instance-name:~/server-scripts/ --zone "us-east1-b"`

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

</details>

---

### Exam 1 · Q14

A Cloud Build pipeline builds and tests application code maintained in Cloud Source Repositories. A required build utility is unavailable in the current build environment.

How should you make this utility available?

- A. Retrieve the utility’s binary from the internet during the build.
- B. Create a custom Cloud Build builder image containing the utility and reference that image in the build steps.
- C. Store the utility’s binary in the Cloud Source Repositories repository and invoke it from build scripts.
- D. Submit a feature request through the Cloud Build public Issue Tracker requesting that Google include the utility.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Create a custom Cloud Build builder image containing the utility and reference that image in the build steps.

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

</details>

---

### Exam 1 · Q37

Each development team uses Cloud Build in its own Google Cloud project to build Docker images. The operations team requires every image to be published to a single registry that it manages and secures centrally.

Which configuration meets these requirements?

- A. Create an Artifact Registry Docker repository in a dedicated operations project. Give each development team a service account with write access and commit its key to the team’s source repository for builds to use.
- B. Create an Artifact Registry Docker repository in each development project. Publish images to the local repository and grant the operations team access to each repository.
- C. Run an open-source Docker registry on a Compute Engine VM in the operations project. Give each development team a username and password and commit those credentials to its source repository for builds to use.
- D. Create an Artifact Registry Docker repository in a dedicated operations project. Grant the service account that runs each team’s Cloud Build jobs permission to publish images to that repository.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Create an Artifact Registry Docker repository in a dedicated operations project. Grant the service account that runs each team’s Cloud Build jobs permission to publish images to that repository.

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

</details>

---

### Exam 1 · Q43

Your Cloud Build pipeline produces a Docker image. You need it to run both unit and integration tests. When a build fails, engineers should be able to open its history entry and see which stage failed.

How should you configure the build?

- A. Add `RUN` instructions to the Dockerfile to execute the unit and integration tests during image creation.
- B. Define separate Cloud Build steps in the build configuration to compile the code and run the unit and integration tests.
- C. Define a single Cloud Build step that compiles the unit and integration test code.
- D. Configure the image build to launch a separate Cloud Build run for unit and integration testing.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Define separate Cloud Build steps in the build configuration to compile the code and run the unit and integration tests.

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

</details>

---

### Exam 1 · Q48

Cloud Build creates a Docker image whenever a commit is pushed to the `master` branch of an existing Cloud Source Repositories repository. You want to keep building every commit, but automatically run the release workflow only for selected commits from that branch.

How should you configure Cloud Build?

- A. Create a second Cloud Source Repositories repository with its own build trigger. Push source code to that repository only for releases.
- B. Configure a trigger that matches a Git branch name pattern. Use a branch naming convention to identify releases.
- C. Configure a trigger that matches a Git tag pattern. Apply and push a release tag for each commit you select.
- D. Start the release build manually each time you select a commit.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Configure a trigger that matches a Git tag pattern. Apply and push a release tag for each commit you select.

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

</details>

---

### Exam 2 · Q1

Your Cloud Build pipeline promotes a Docker image through Development, Test, and Production. Every environment must deploy the exact image that the pipeline built, even if someone later reassigns an image tag.

Which image identifier should the pipeline use?

- A. A semantic version tag, such as `:v1.2.3`.
- B. A unique image name without a tag or digest.
- C. The `:latest` tag.
- D. The image’s SHA-256 digest.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. The image’s SHA-256 digest.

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

</details>

---

### Exam 2 · Q4

Your company stores its source code in an existing Cloud Source Repositories repository. You need to build and test the code automatically when developers push commits. The team wants a managed solution with minimal operational overhead.

Which approach should you use?

- A. Install an open-source continuous integration tool on a Compute Engine VM and configure it to watch the repository for pushes.
- B. Configure a Cloud Build trigger for pushes to the repository and define the build and test steps in `cloudbuild.yaml`.
- C. Deploy Jenkins through Google Cloud Marketplace and configure it to run the pipeline when developers push commits.
- D. Publish a Pub/Sub message when code is pushed and use an App Engine service to receive the message and build the code.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Configure a Cloud Build trigger for pushes to the repository and define the build and test steps in `cloudbuild.yaml`.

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

</details>

---

### Exam 2 · Q15

Your application consumes credit card data from a Pub/Sub subscription. The code is complete and its unit tests have passed. You need to verify the Pub/Sub integration before deploying the application to Google Cloud. What should you do?

- A. Run the Pub/Sub emulator and use a publisher service to send a predefined set of test messages to it.
- B. Run the Pub/Sub emulator and use a publisher service to send messages captured from production Pub/Sub to it.
- C. Run the Pub/Sub emulator and use a publisher service to generate and send messages with random payloads.
- D. Use a publisher service to replay messages captured from production Pub/Sub directly to the application.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Run the Pub/Sub emulator and use a publisher service to send a predefined set of test messages to it.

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

</details>

---

### Exam 2 · Q16

Your startup uses Git to manage a Node.js application that relies on Cloud Storage and Cloud Build. Over the weekend, your manager asks you to make an urgent website update, and you’re the only developer available. You need access to Google Cloud, but your work laptop is unavailable. Company policy prohibits storing source code locally on a non-corporate computer. How should you set up your development environment?

- A. Use Cloud Shell Editor to make the update, then submit the changes through the team’s pull request workflow.
- B. Mount a versioned Cloud Storage bucket on the public computer, edit the source there, and point the bucket at the team’s Git repository.
- C. Run a VM on the public computer and use its text editor and Git CLI to prepare and submit a pull request.
- D. Use a text editor and the Git CLI on the public computer to prepare and submit a pull request.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Use Cloud Shell Editor to make the update, then submit the changes through the team’s pull request workflow.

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

</details>

---

### Exam 2 · Q27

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

- A. Save Configuration 1 as `cloudbuild.yaml` in the application source directory.
- B. Save Configuration 2 as `cloudbuild.yaml` in the application source directory.
- C. Run the following command from the application source directory:
      
            1. gcloud artifacts docker tags add \
        2.   "us-central1-docker.pkg.dev/$PROJECT_ID/apps/app-name:build" \
        3.   "us-central1-docker.pkg.dev/$PROJECT_ID/apps/app-name:latest"
- D. Run the following command from the application source directory:
      
            1. gcloud run deploy app-name \
        2.   --image="us-central1-docker.pkg.dev/$PROJECT_ID/apps/app-name"
- E. Run `gcloud builds submit` from the application source directory.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Save Configuration 2 as `cloudbuild.yaml` in the application source directory. **|** E. Run `gcloud builds submit` from the application source directory.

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

</details>

---

### Exam 2 · Q28

Your company uses Google Workspace and runs an internal event-planning web app on a single Compute Engine VM. Employees need to sign in with their company accounts from any location, including outside the corporate network. How should you configure access?

- A. Assign the VM a public IP address and configure an ingress firewall rule that accepts traffic only from the corporate proxy’s IP address.
- B. Assign the VM a public IP address, allow internet traffic, and share a randomly generated subdomain with employees.
- C. Put an external Application Load Balancer with an HTTPS frontend in front of the VM. Enable Identity-Aware Proxy (IAP) on the backend service and grant access to the company’s Google Workspace domain.
- D. Establish a site-to-site VPN between the corporate network and the VM’s VPC. Configure routing and firewall rules on both networks.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Put an external Application Load Balancer with an HTTPS frontend in front of the VM. Enable Identity-Aware Proxy (IAP) on the backend service and grant access to the company’s Google Workspace domain.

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

</details>

---

### Exam 2 · Q32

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

- A. Add Step 1 to `cloudbuild.yaml` before the production promotion step.
- B. Configure the application’s startup command in `app.yaml` to move the photos from `webphotos-staging` to `webphotos-prod`.
- C. Add Step 2 to `cloudbuild.yaml` before the production promotion step.
- D. Manually copy the photos from `webphotos-staging` to `webphotos-prod` before each promotion.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Add Step 1 to `cloudbuild.yaml` before the production promotion step.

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

</details>

---

### Exam 2 · Q53

Your team develops services for Google Kubernetes Engine (GKE) and keeps its code in an existing Cloud Source Repositories repository. You want to automate pre-production validation so developers receive fast feedback on code defects.

Which automation should you implement?

- A. Configure Cloud Build to build container images when matching Git tags are pushed to the repository.
- B. Configure Spinnaker to deploy container images automatically to the production environment.
- C. Configure Cloud Build to build container images automatically from forks of the repository.
- D. Configure Spinnaker to build container images when matching Git tags are pushed to the repository.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Configure Cloud Build to build container images when matching Git tags are pushed to the repository.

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

</details>

---

### Exam 2 · Q56

Your team uses Visual Studio Code and IntelliJ IDEA. You want to make it easier for developers to build, test, and debug applications for Google Kubernetes Engine (GKE) from their existing IDEs.

Which tool should you use?

- A. Use Cloud Shell Editor to edit application code and Kubernetes configuration files in the browser.
- B. Use a Gemini Enterprise Agent Platform Workbench instance to process data and deploy machine learning models.
- C. Install Cloud Code in VS Code and IntelliJ IDEA to develop and debug applications for GKE.
- D. Use the Cloud Shell terminal to manage Google Cloud infrastructure and applications from the command line.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Install Cloud Code in VS Code and IntelliJ IDEA to develop and debug applications for GKE.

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

</details>

---

### Exam 3 · Q2

Your Cloud Run service calls a custom authentication service and stores transactional data in Spanner. You need to verify that the application can sustain **5,000 read transactions per second** and **1,000 write transactions per second**. The load-testing infrastructure must scale automatically, and you need to identify which component causes delays under load.

Which approach should you use?

- A. Use Cloud Scheduler and Cloud Tasks to generate 60,000 task executions per minute for 10 minutes. Analyze the results in Cloud Monitoring.
- B. Launch a single Compute Engine VM from a Cloud Marketplace LAMP image. Generate test traffic with ApacheBench and investigate latency with Cloud Trace.
- C. Deploy a request-generating test harness to Cloud Run. Use VPC Flow Logs in Cloud Logging to investigate performance.
- D. Run distributed load tests with Locust or Apache JMeter on an autoscaling Google Kubernetes Engine (GKE) cluster. Use Cloud Trace to identify bottlenecks.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Run distributed load tests with Locust or Apache JMeter on an autoscaling Google Kubernetes Engine (GKE) cluster. Use Cloud Trace to identify bottlenecks.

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

</details>

---

### Exam 3 · Q3

Your development teams build Docker images using several open-source Linux distributions. You need to scan the finished images for known vulnerabilities when the teams publish them to your company’s registry. You want a managed solution that lets teams keep their existing build workflows and choice of base images.

What should you do?

- A. Trigger a Cloud Run function on each source-code check-in and have it scan the repository for CVEs.
- B. Review Cloud Build output in Cloud Monitoring to determine whether a build used vulnerable software.
- C. Restrict Docker builds to base images that have commercial support.
- D. Enable automatic vulnerability scanning with Artifact Analysis for the Artifact Registry repositories where the teams publish their images.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Enable automatic vulnerability scanning with Artifact Analysis for the Artifact Registry repositories where the teams publish their images.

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

</details>

---

### Exam 3 · Q6

Your team uses a Git repository, Cloud Build, and Artifact Registry for its CI/CD pipeline. Each new Git tag triggers Cloud Build to run unit tests, build a Docker container image, and publish it to Artifact Registry. The final pipeline stage must release the image to a production Google Kubernetes Engine (GKE) cluster.

The release must keep the service available, automatically validate the candidate before it serves user traffic, and support a quick rollback if problems arise. Which deployment approach should you use?

- A. Trigger another Cloud Build job to deploy the image with `kubectl`, then have engineers run canary checks before expanding the rollout.
- B. Trigger a Spinnaker pipeline to run an A/B test with two live user groups, then promote the candidate if it performs better.
- C. Trigger another Cloud Build job to deploy the image with `kubectl` and mirror production requests to the candidate for shadow testing.
- D. Trigger a Spinnaker pipeline to run automated canary analysis with test traffic, then promote the candidate only if it passes.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Trigger a Spinnaker pipeline to run automated canary analysis with test traffic, then promote the candidate only if it passes.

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

</details>

---

### Exam 3 · Q9

Your Cloud Build pipeline performs several tasks, including copying files to Compute Engine VMs. One build step generates a flat file that multiple later steps need to read during the same build run.

Where should the pipeline store the generated file?

- A. Use `curl` to send the file contents to a separate web server with an HTTP `POST`. Have later build steps retrieve the contents with an HTTP `GET`.
- B. Write the file contents to Compute Engine instance metadata. Have later build steps retrieve the contents from that metadata.
- C. Upload the file to a Cloud Storage object with `gcloud storage cp`. Have later build steps download the same object.
- D. Write the file under `/workspace`. Have later build steps read it from the same path.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Write the file under `/workspace`. Have later build steps read it from the same path.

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

</details>

---

### Exam 3 · Q10

You use Cloud Build to prepare new container images for Google Kubernetes Engine (GKE). The pipeline builds the application from source, runs unit and integration tests in separate steps, and pushes the image to Artifact Registry. The Python web application uses this Dockerfile:
    
          1. FROM python:3.7-alpine
      2. COPY . /app
      3. WORKDIR /app
      4. RUN pip install -r requirements.txt
      5. CMD ["gunicorn", "-w", "4", "main:app"]

Builds are taking longer than expected. Which two changes should you make to reduce build time? **(Choose two.)**

- A. Configure Cloud Build to run on a machine type with more vCPUs.
- B. Store the application source in Cloud Storage and add a build step to download it with `gcloud storage cp`.
- C. Change the base image to `ubuntu:latest` and install Python 3.7 with the operating system’s package manager.
- D. Make a previously built image available to Docker and reference it with `--cache-from` in the Cloud Build configuration.
- E. Run a private Docker registry on a Compute Engine VM in your VPC and push the finished images there.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Configure Cloud Build to run on a machine type with more vCPUs. **|** D. Make a previously built image available to Docker and reference it with `--cache-from` in the Cloud Build configuration.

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

</details>

---

### Exam 3 · Q15

Your team maintains a legacy .NET Framework application that runs on Windows Server and changes infrequently. A recent update must pass through test, staging, and production with the same operating system, runtime, and dependencies. You want to keep deployment costs down and avoid repeating host setup in each environment. Company policy requires the application to run directly on VMs. What should you do?

- A. Migrate the application to modern .NET, deploy it to Cloud Run, and use revisions to represent each environment.
- B. Deploy the application with Microsoft Web Deploy to Compute Engine VMs created from the latest patched Windows Server image in each environment.
- C. Use Cloud Build to package the application for Google Kubernetes Engine (GKE), with a separate namespace for each environment.
- D. Use Cloud Build to create a versioned custom Compute Engine image for each release build. Promote the same image through test, staging, and production.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Use Cloud Build to create a versioned custom Compute Engine image for each release build. Promote the same image through test, staging, and production.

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

</details>

---

### Exam 3 · Q29

Company policy requires every source file used in a build to begin with a copyright comment. A Cloud Build trigger starts a build when developers push commits. You need a custom step that checks each source file and adds the approved comment wherever it is missing. The corrected files are needed only by later steps in the same build. What should you do?

- A. Run a custom builder that checks and updates the source files in `/workspace`, then commits and pushes the changes to the source repository.
- B. Run a custom builder that checks and updates source files in a Cloud Storage bucket, then commits and pushes the changes to the source repository.
- C. Run a custom builder that checks and updates the source files in `/workspace`, where later build steps can read the corrected files.
- D. Run a custom builder that checks and updates source files in a Cloud Storage bucket, then writes the corrected files back to that bucket.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Run a custom builder that checks and updates the source files in `/workspace`, where later build steps can read the corrected files.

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

</details>

---

### Exam 3 · Q58

You are adding automated tests for a Pub/Sub subscriber that applies account updates. Each test must publish a known sequence of updates for one account and assert that the subscriber applies them in that order. You want repeatable tests that avoid Pub/Sub service charges. What should you do?

- A. Create a dedicated topic and ordered subscription in a Google Cloud test project for each developer. Publish the test updates to the developer’s topic.
- B. Mock the Pub/Sub subscriber client. Have the mock pass the updates to the application’s handler in the expected order.
- C. Run the publisher and subscriber against the local Pub/Sub emulator. Enable message ordering on the test subscription and use one ordering key for the test sequence.
- D. Use a shared Pub/Sub topic and add a subscription filter that matches a developer ID attribute on the test messages.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Run the publisher and subscriber against the local Pub/Sub emulator. Enable message ordering on the test subscription and use one ordering key for the test sequence.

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

</details>

---

### Exam 4 · Q10

Your team is adding unit tests for a Cloud Run function, and you are responsible for implementing them. The function’s source code is stored in an existing Cloud Source Repositories repository. Only one designated service account has permission to deploy the function. How should you configure the process so that deployment can occur only after the unit tests pass?

- A. Run Cloud Build as the designated service account. Run the unit tests first, and deploy the function from the same build if the tests pass.
- B. Run the unit tests in Cloud Build. After the tests pass, have a developer deploy the function.
- C. Run Cloud Build as the designated service account. Deploy the function first, and run the unit tests after deployment succeeds.
- D. Configure Cloud Build to deploy the function and send you a deployment approval request after the unit tests pass.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Run Cloud Build as the designated service account. Run the unit tests first, and deploy the function from the same build if the tests pass.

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

</details>

---

### Exam 4 · Q12

You are building a Java web application whose backend must call Google Cloud APIs on behalf of signed-in users. Each user must authorize access with their own Google Account. Which workflow should the application implement?

- A. Redirect the user to Google to sign in and approve the requested permissions. Receive an authorization code in the redirect. Store the code in a browser cookie. Have the browser present that code when calling Google Cloud APIs.
- B. Redirect the user to Google to sign in and approve the requested permissions. Receive an authorization code at the application’s callback. Exchange the code for an access token from the backend. Use the access token to call Google Cloud APIs.
- C. Ask the user for their Google Account username and password. Store the username and a SHA hash of the password in the application database. Send the username and hash in the `Authorization` header of HTTPS requests to Google Cloud APIs.
- D. Ask the user for their Google Account username and password. Submit the credentials to Google over HTTPS and request an access token. Receive the token after Google validates the credentials. Use the token to call Google Cloud APIs.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Redirect the user to Google to sign in and approve the requested permissions. Receive an authorization code at the application’s callback. Exchange the code for an access token from the backend. Use the access token to call Google Cloud APIs.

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

</details>

---

### Exam 4 · Q15

You want to deploy a new application to Cloud Run, and the source code has no Dockerfile. Your organization requires the built image to be published to its designated central Artifact Registry Docker repository, which is separate from Cloud Run’s default source-deployment repository. Which two approaches build and publish the image to the required repository? **(Choose two.)**

- A. Submit a Cloud Build job that uses buildpacks and publishes the image to the central repository.
- B. Upload the application’s source code directly to the central Artifact Registry Docker repository.
- C. Run `gcloud run deploy` with `--platform=kubernetes` to build the container image.
- D. Run `pack build` with Google Cloud buildpacks and publish the image to the central repository.
- E. Run `gcloud run deploy` with `--source` and leave the image destination unset.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Submit a Cloud Build job that uses buildpacks and publishes the image to the central repository. **|** D. Run `pack build` with Google Cloud buildpacks and publish the image to the central repository.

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

</details>

---

### Exam 4 · Q16

Your company operates an ecommerce site in one region and plans to expand internationally. You need a relational database and a schema that can handle growing transaction volume. The `Transactions` table must store every customer transaction and enforce uniqueness for each `TransactionId` and `CustomerId` pair. Which design should you choose?

- A. Use Cloud SQL with a composite primary key of (`TransactionId`, `CustomerId`). Generate `TransactionId` as a random UUID.
- B. Use Spanner with a composite primary key of (`TransactionId`, `CustomerId`). Generate `TransactionId` as a random UUID.
- C. Use Cloud SQL with a composite primary key of (`TransactionId`, `CustomerId`). Generate `TransactionId` as a sequential integer.
- D. Use Spanner with a composite primary key of (`TransactionId`, `CustomerId`). Generate `TransactionId` as a sequential integer.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Use Spanner with a composite primary key of (`TransactionId`, `CustomerId`). Generate `TransactionId` as a random UUID.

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

</details>

---

### Exam 4 · Q17

Your team notices a spike in errors from a Cloud Run application in its production project. The application consumes messages from Pub/Sub topic A, processes them, and publishes the results to topic B. You have mock messages available. How should you use them to investigate the errors?

- A. Publish the mock messages to topic A using the `gcloud` CLI. Set the application’s logging level to `DEBUG` or `INFO`, then inspect its logs.
- B. Publish the mock messages to topic A using the Google Cloud console. Set the application’s logging level to `DEBUG` or `INFO`, then inspect its logs.
- C. Start the Pub/Sub emulator on your workstation and configure the production application to use its local topics. Publish the mock messages to local topic A, then inspect the application logs.
- D. Start the Pub/Sub emulator and run the application locally in Cloud Code’s Cloud Run emulator. Set logging to `DEBUG` or `INFO`, publish the mock messages to local topic A, and inspect the logs.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Start the Pub/Sub emulator and run the application locally in Cloud Code’s Cloud Run emulator. Set logging to `DEBUG` or `INFO`, publish the mock messages to local topic A, and inspect the logs.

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

</details>

---

### Exam 4 · Q26

Your team is developing a Cloud Run function that responds to Cloud Storage events. You want to shorten the edit-and-test cycle while verifying how the function handles those events. Which approach follows Google Cloud’s recommended practices?

- A. Install the Functions Framework and run a local copy of the function. Edit the copy and use `curl` to send mock Cloud Storage events to it.
- B. Duplicate the function in the Google Cloud console and edit the copy in the source editor. Update the web application to invoke the copy and test it in production.
- C. Create a second function that reacts to Cloud Audit Logs for the original function’s `cloudfunctions.functions.sourceCodeSet` operation. Send mock requests to the second function to evaluate its behavior.
- D. Duplicate the function and rewrite the copy as an HTTP-triggered function. Edit the copy and send mock requests to its HTTP endpoint.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Install the Functions Framework and run a local copy of the function. Edit the copy and use `curl` to send mock Cloud Storage events to it.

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

</details>

---

### Exam 4 · Q34

You are developing a Cloud Run web application and pushing changes to an existing Cloud Source Repositories repository. You already have a Cloud Build YAML configuration that builds the container image and runs `gcloud run deploy`. You want to deploy new code efficiently. What should you configure next?

- A. Create a Cloud Build trigger that runs the YAML configuration when changes are pushed to the development branch.
- B. Create a Cloud Build webhook trigger that runs the YAML configuration when its endpoint receives an HTTP POST request.
- C. Configure the repository to publish push notifications to a Pub/Sub topic, then create a Pub/Sub trigger that runs the YAML configuration.
- D. Schedule a cron job to run `gcloud builds submit` once every 24 hours.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Create a Cloud Build trigger that runs the YAML configuration when changes are pushed to the development branch.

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

</details>

---

### Exam 4 · Q40

You are deploying a new Go application to Cloud Run. Its source code is already in a Cloud Source Repositories repository. You want a fully managed pipeline that builds and deploys the application whenever a commit is pushed to the release branch. Which approach requires the least operational effort?

- A. Create a Cloud Build repository trigger that builds the container image and deploys it to Cloud Run on each matching push.
- B. Connect the repository through Cloud Run’s built-in continuous deployment setup and select buildpacks.
- C. Configure Jenkins to build the container image and deploy it to Cloud Run whenever a commit is pushed to the repository.
- D. Schedule a cron job on developer workstations to periodically run `gcloud run deploy --source` from the working directory.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Create a Cloud Build repository trigger that builds the container image and deploys it to Cloud Run on each matching push.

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

</details>

---

### Exam 4 · Q43

Your application runs on a production Google Kubernetes Engine (GKE) cluster, and Cloud Deploy handles production releases. Developers need to test frequent source changes on their laptops before pushing commits. The tools must automatically test local changes, build and run the container, and reproduce the Kubernetes deployment workflow with minimal resource overhead. Which tools should you use?

- A. Use Docker Compose with the Docker daemon (`dockerd`).
- B. Use Terraform with `kubeadm`.
- C. Use `kaniko` with Tekton.
- D. Use Minikube with Skaffold.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Use Minikube with Skaffold.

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

</details>

---

### Exam 4 · Q44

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

- A. Store the built container image in a Cloud Storage bucket in the same region as the Cloud Run service.
- B. Add `--cache-from` to the `docker build` step and use a previously built image as the cache source.
- C. Set up a Docker registry in a VPC network and run the pipeline in a Cloud Build private pool connected to that network.
- D. Remove the step that pushes the newly built container image to Artifact Registry.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Add `--cache-from` to the `docker build` step and use a previously built image as the cache source.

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

</details>

---

### Exam 4 · Q45

You have created a Pub/Sub topic for an event-driven application. The application must process messages as they arrive, operate independently of the systems that publish them, and avoid paying for compute while waiting for new messages. Which architecture should you use?

- A. Deploy the processing code as a Cloud Run function and configure a Pub/Sub trigger for the existing topic.
- B. Run the application on Compute Engine and configure a Pub/Sub push subscription to deliver messages to it.
- C. Run the application on Google Kubernetes Engine (GKE) and use the Pub/Sub API to create a pull subscription that the application reads from.
- D. Deploy the processing code as a Cloud Run function with a Pub/Sub trigger. Use the Pub/Sub API to create a separate pull subscription that the function reads from when invoked.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Deploy the processing code as a Cloud Run function and configure a Pub/Sub trigger for the existing topic.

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

</details>

---

### Exam 4 · Q53

Your development team uses Git to manage a shared codebase. You want to adopt a source control workflow that supports frequent, reliable software delivery. Which workflow should your team use?

- A. Have each group work in its own copy of the repository and merge its changes into the shared repository just before each release.
- B. Have developers commit directly to `main` just before each release. Test the combined changes and roll them back if integration fails.
- C. Have each group work on a shared feature branch and merge it into `main` after the change advisory board approves the changes.
- D. Have developers work in small batches on short-lived branches and merge their changes into `main` at least daily.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Have developers work in small batches on short-lived branches and merge their changes into `main` at least daily.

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

</details>

---

### Exam 4 · Q55

Your company operates three Google Kubernetes Engine (GKE) clusters. Developers frequently switch between them and need to keep using their preferred tools on their workstations. How should you configure cluster access using Google-recommended practices?

- A. Have developers open Cloud Shell and run `gcloud container clusters get-credentials` for the cluster they want to use.
- B. Install the Google Cloud CLI on each developer’s workstation. Have developers use their own Google Cloud identities and run `gcloud container clusters get-credentials` locally for the cluster they want to use.
- C. Have each developer open three terminal windows and use `kubectl config` to select a different cluster in each window.
- D. Create and distribute a shared kubeconfig file that defines all three clusters, users, and contexts. Have developers add those entries to their local configuration with `kubectl config`.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Install the Google Cloud CLI on each developer’s workstation. Have developers use their own Google Cloud identities and run `gcloud container clusters get-credentials` locally for the cluster they want to use.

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

</details>

---

### Exam 4 · Q58

Your web application publishes messages to Pub/Sub. You build new versions on your workstation and want a quick, repeatable way to test publishing without sending test messages to the managed Pub/Sub service. How should you configure local testing?

- A. Install and start the Pub/Sub emulator. Run `gcloud beta emulators pubsub env-init` by itself, then launch the application from the same shell.
- B. Enable the Pub/Sub API through the API Library in the Google Cloud console. Point the local application to `pubsub.googleapis.com`.
- C. Install and start the Pub/Sub emulator with a correctly formatted test project ID. Export `PUBSUB_EMULATOR_HOST` with the emulator’s address and configure the application’s Pub/Sub client to use it during tests.
- D. Use Cloud Code in your IDE to enable Pub/Sub for a Google Cloud project. Point the local application to `pubsub.googleapis.com`.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Install and start the Pub/Sub emulator with a correctly formatted test project ID. Export `PUBSUB_EMULATOR_HOST` with the emulator’s address and configure the application’s Pub/Sub client to use it during tests.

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

</details>

---

### Exam 4 · Q60

Your application runs on Cloud Run in a production Google Cloud project. You need to run automated system tests in an environment isolated from production. Cloud Build should provision the environment and run the tests. You want repeatable provisioning with minimal maintenance. What should you do?

- A. Use Cloud Build to run `gcloud` commands that deploy a new revision of the production Cloud Run service. Split traffic between the production and test revisions.
- B. Use Cloud Build to apply Terraform that deploys a new revision of the production Cloud Run service. Split traffic between the production and test revisions.
- C. Use Cloud Build to apply Terraform that provisions a separate Google Cloud project and deploys the application as a Cloud Run service in that project. Run the system tests against the test service.
- D. Use Cloud Build to run `gcloud` commands that create a separate Google Cloud project and deploy a Cloud Run service in that project. Run the system tests against the test service.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Use Cloud Build to apply Terraform that provisions a separate Google Cloud project and deploys the application as a Cloud Run service in that project. Run the system tests against the test service.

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

</details>

---

### Exam 5 · Q2

Your team needs a new Git repository. The security team must be able to use Google Cloud Identity and Access Management (IAM) to control who can read and write to the primary repository. Developers also need to merge into `main` frequently to reduce merge conflicts and support faster releases. Which approach should you use?

- A. Use GitHub as the primary repository and mirror it to Secure Source Manager. Keep feature branches open until each feature is complete.
- B. Use Secure Source Manager as the primary repository. Adopt trunk-based development and merge small changes into `main` frequently.
- C. Use Secure Source Manager as the primary repository. Develop each feature on a separate branch and merge it into `main` when the feature is complete.
- D. Use GitHub as the primary repository and mirror it to Secure Source Manager. Adopt trunk-based development and merge small changes into `main` frequently.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Use Secure Source Manager as the primary repository. Adopt trunk-based development and merge small changes into `main` frequently.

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

</details>

---

### Exam 5 · Q5

Your application uses Spanner as its primary datastore. Recent features have sometimes slowed database operations, so you want Cloud Build to run an automated performance test for each commit. Builds can run concurrently, and one test run must not affect another’s results. You want to keep provisioning overhead low. How should you set up the tests?

- A. Start a local Spanner emulator for each build, load the test data, and stop the emulator after the test.
- B. Use one shared Spanner instance with a baseline dataset. Configure Cloud Build to restore the dataset after each test.
- C. Create a uniquely named Google Cloud project for each build, provision Spanner and load the test data, then delete the project after the test.
- D. Provision a dedicated Spanner instance for each build in an existing test project. Load the test data, run the performance test, and delete the instance afterward.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Provision a dedicated Spanner instance for each build in an existing test project. Load the test data, run the performance test, and delete the instance afterward.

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

</details>

---

### Exam 5 · Q6

Your web application publishes messages to Pub/Sub. You want to verify publishing after each workstation build while keeping the application and its Pub/Sub integration tests local. How should you configure the test environment?

- A. Enable the Pub/Sub API in the Google Cloud console and point the application to `pubsub.googleapis.com`.
- B. Enable the Pub/Sub API for a Google Cloud project through Cloud Code in your IDE and point the application to `pubsub.googleapis.com`.
- C. Set `api_endpoint_overrides/pubsub` to `https://pubsubemulator.googleapis.com.com/` with `gcloud config set`, then start the application.
- D. Install and start the Pub/Sub emulator using the Google Cloud CLI and a correctly formatted test project ID. Export `PUBSUB_EMULATOR_HOST` and configure the application’s Pub/Sub client to use that address.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Install and start the Pub/Sub emulator using the Google Cloud CLI and a correctly formatted test project ID. Export `PUBSUB_EMULATOR_HOST` and configure the application’s Pub/Sub client to use that address.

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

</details>

---

### Exam 5 · Q15

You’re building an MVP with microservices that run on Cloud Run, store data in Bigtable, and exchange messages through Pub/Sub. You want to test and debug how the services work together after each code change while minimizing iteration time and cloud costs. Which workflow should you use?

- A. Use Cloud Shell Editor and Cloud Shell to deploy each iteration. Test the deployed resources from the Google Cloud console.
- B. Use Cloud Code to develop and deploy the microservices. Test the deployed services and inspect their logs in Cloud Logging.
- C. Run the Cloud Run containers locally against the Bigtable and Pub/Sub emulators. Deploy the code to your Google Cloud project after the local integration tests pass.
- D. Run unit tests in Cloud Build and require manual approval before the deployment build runs. Then deploy the application to your Google Cloud project.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Run the Cloud Run containers locally against the Bigtable and Pub/Sub emulators. Deploy the code to your Google Cloud project after the local integration tests pass.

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

</details>

---

### Exam 5 · Q16

Your organization uses Google Cloud services and internal applications in Virtual Private Cloud (VPC) networks protected by VPC Service Controls and accessed through Private Service Connect endpoints. Developers use different operating systems, frameworks, and IDEs. You need a consistent development environment that enforces common security controls, reaches private resources, and supports custom tools. What should you recommend?

- A. Install Cloud Code in the IDEs developers already use. Use Cloud VPN to connect their networks to the VPCs.
- B. Use Cloud Workstations and let each developer build and maintain their own workstation image.
- C. Use private Cloud Workstations with centrally managed configurations. Add custom tools to images derived from Google’s preconfigured base images, and rebuild the custom images when Google publishes weekly base-image updates.
- D. Install Cloud Code in the IDEs developers already use. Use Identity-Aware Proxy (IAP) to grant access to the internal services.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Use private Cloud Workstations with centrally managed configurations. Add custom tools to images derived from Google’s preconfigured base images, and rebuild the custom images when Google publishes weekly base-image updates.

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

</details>

---

### Exam 5 · Q17

You’re preparing to load-test a Cloud Run service with Apache JMeter. The load generator must run inside your Google Cloud test VPC. You want to query individual request logs after the test and visualize latency and errors over short intervals without converting log files. Which setup should you use?

- A. Run JMeter on a Compute Engine VM in the test VPC. Route Cloud Run logs to Cloud Storage and analyze the results in Looker.
- B. Run JMeter on a Compute Engine VM in the test VPC. Route Cloud Run logs to BigQuery with a log sink and visualize the results in Data Studio.
- C. Run JMeter on your workstation. Route Cloud Run logs to BigQuery with a log sink and analyze the results in Looker.
- D. Run JMeter on a Compute Engine VM in the test VPC. Route Cloud Run logs to Cloud Storage and connect the bucket to Data Studio.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Run JMeter on a Compute Engine VM in the test VPC. Route Cloud Run logs to BigQuery with a log sink and visualize the results in Data Studio.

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

</details>

---

### Exam 5 · Q29

You are designing a container build pipeline for an application that runs on Google Kubernetes Engine (GKE). The cluster must accept only images produced by this pipeline. Source code and build artifacts must stay within your controlled environment and be protected against unauthorized transfer. Which configuration meets both requirements?

- **A.** Run Cloud Build in the default worker pool. Push the images to a private container registry in your VPC and configure VPC firewall rules to deny traffic to and from public networks.
- **B.** Run Cloud Build in a private worker pool. Push the images to Artifact Registry and protect the repository with customer-managed encryption keys (CMEK).
- **C.** Run Cloud Build in the default worker pool. Push the images to Artifact Registry and configure Binary Authorization on GKE to require a signed build attestation.
- **D.** Run Cloud Build in a private worker pool without public egress. Protect the pipeline’s services with a VPC Service Controls perimeter and require the pipeline’s signed attestations through Binary Authorization on GKE.

<details><summary>Answer &amp; explanation</summary>

**Correct:** **D.** Run Cloud Build in a private worker pool without public egress. Protect the pipeline’s services with a VPC Service Controls perimeter and require the pipeline’s signed attestations through Binary Authorization on GKE.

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

</details>

---

### Exam 5 · Q30

An ecommerce site stores customer orders in Cloud SQL for PostgreSQL. Marketing data scientists run reports against the same database, slowing the website when their queries run. You need to give the team an up-to-date order dataset and move reporting queries off the production database. What should you do?

- **A.** Use Cloud Scheduler to invoke a Cloud Run function every hour. Have the function export order data from Cloud SQL as CSV files in Cloud Storage.
- **B.** Create a BigQuery dataset for the marketing team. Use Datastream to replicate the relevant Cloud SQL tables into that dataset.
- **C.** Create a Bigtable table for the marketing team. Update the application to write each order change to both Cloud SQL and Bigtable.
- **D.** Give the marketing team a clone of the Cloud SQL instance. Schedule a job to replace the clone every 15 minutes.

<details><summary>Answer &amp; explanation</summary>

**Correct:** **B.** Create a BigQuery dataset for the marketing team. Use Datastream to replicate the relevant Cloud SQL tables into that dataset.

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

</details>

---

### Exam 5 · Q31

A production web application uses Cloud Run and Cloud Storage. To restore service, you need to run a workaround script from the application’s Git repository and verify that it worked. Your corporate laptop is unavailable, but you can access the repository and the Google Cloud project from a personal computer using your corporate credentials. What should you do to apply the workaround quickly and minimize additional cost?

- **A.** Install Visual Studio Code and the Cloud Code extension on your personal computer. Use Cloud Code to check the Cloud Run logs, then run the workaround script and verify recovery.
- **B.** Open Cloud Shell from the Google Cloud console on your personal computer. Clone the Git repository, run the workaround script, and verify recovery.
- **C.** Install the Google Cloud CLI on your personal computer and authorize it to access the project. Clone the Git repository, run the workaround script, and verify recovery.
- **D.** Create and launch a Cloud Workstations environment from your personal computer. Set up API access, clone the Git repository, run the workaround script, and verify recovery.

<details><summary>Answer &amp; explanation</summary>

**Correct:** **B.** Open Cloud Shell from the Google Cloud console on your personal computer. Clone the Git repository, run the workaround script, and verify recovery.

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

</details>

---

### Exam 5 · Q44

Your financial services company takes a container-first approach to developing microservices. Your Cloud Build pipeline builds container images, runs regression tests, and publishes the images to Artifact Registry. Only images that pass the regression tests may be deployed to your Google Kubernetes Engine (GKE) clusters. Binary Authorization is already enabled on those clusters. What should you do next?

- A. Deploy Voucher Server and Voucher Client. Add a Cloud Build step that runs Voucher Client after an image passes the regression tests.
- B. Apply the Restricted Pod Security Standard to the relevant namespaces. Add a Cloud Build step that digitally signs images after they pass the regression tests.
- C. Create an attestor and a Binary Authorization policy that requires its attestation. Add a Cloud Build step that creates the image attestation based on a vulnerability scan.
- D. Create an attestor and a Binary Authorization policy that requires its attestation. Add a Cloud Build step that creates the image attestation only after the regression tests pass.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Create an attestor and a Binary Authorization policy that requires its attestation. Add a Cloud Build step that creates the image attestation only after the regression tests pass.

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

</details>

---

### Exam 5 · Q60

Your team packages a new application as a container image and stores it in Artifact Registry. You manage the Cloud Build CI/CD pipelines, but developers sometimes push images directly from their workstations for local development or during an emergency. Every new image push must start a separate Cloud Build pipeline that scans the image for vulnerabilities. Which approach requires the least effort?

- A. Add a step to the Cloud Build pipeline that publishes the image. Have that step send a Pub/Sub message that starts the vulnerability scan pipeline.
- B. Schedule a Cloud Scheduler job to check Artifact Registry for new image versions. Start the vulnerability scan pipeline when the job finds a new version.
- C. Configure Artifact Registry to publish image push notifications to Pub/Sub. Have Pub/Sub invoke a Cloud Run function that starts the vulnerability scan pipeline.
- D. Configure Artifact Registry to publish image push notifications to Pub/Sub. Use a Cloud Build Pub/Sub trigger to start the vulnerability scan pipeline.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Configure Artifact Registry to publish image push notifications to Pub/Sub. Use a Cloud Build Pub/Sub trigger to start the vulnerability scan pipeline.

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

</details>

---

### Exam 6 · Q8

Your e-commerce site runs behind a global external Application Load Balancer. You want to run a randomized A/B test comparing the current product recommendation algorithm with a new one. Each shopping session displays one recommendation set, and the application records which version served it so purchases can be attributed to that version. How should you divide eligible live requests between the two versions at a configured ratio?

- A. Route requests to the two versions based on an existing HTTP header value.
- B. Mirror eligible requests to the new version while serving responses from the current version.
- C. Enable the new recommendation algorithm with a feature flag on a single application instance.
- D. Configure weighted traffic splitting between two backend services, one for each algorithm.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Configure weighted traffic splitting between two backend services, one for each algorithm.

**Correct Answer**

**D.** Configure weighted traffic splitting between two backend services, one for each algorithm.

**Exam Reasoning Explanation**

Both variants need to serve real shoppers. Weighted routing controls the share of eligible requests sent to each algorithm. Recording the variant for each session lets the team compare purchase conversion between the groups.

**Key Exam Clues**

  * “randomized A/B test” calls for assigning eligible traffic to a control and a treatment.

  * “one recommendation set” makes the shopping session the unit of comparison.

  * “at a configured ratio” points to backend service weights.

**Why This Is Correct**

A global external Application Load Balancer can distribute matching requests across backend services in proportion to their configured weights, including for A/B tests. <https://docs.cloud.google.com/load-balancing/docs/https/traffic-management-global>

Configure `weightedBackendServices` in the URL map. Equal weights target an even split over time. Record the version that actually served each recommendation set and use it to attribute purchases.

**Why the Other Options Are Not the Best Fit**

  * **A. Different Use Case.** Header-based routing follows an assignment already encoded in the request. It needs a separate mechanism to assign shoppers randomly.

  * **B. Violates Requirement.** Mirroring sends a copy of the request to the new version. Shoppers still see recommendations from the current version, so the test cannot measure how the new recommendations affect purchases.

  * **C. Technically Possible but Not Best.** A flag on one instance ties exposure to ordinary instance selection. It gives the team no explicit control over the traffic ratio between algorithms.

**Exam Trap**

Backend weights control the share of matching requests. If the experiment needs the same shopper to see one variant across multiple visits, the application needs to persist the shopper’s assignment.

**Foundation Concept**

Define the unit of assignment and measure outcomes at that same level. Here, each session sees one variant, so the team can compare the percentage of sessions that result in a purchase.

**Real-World Connection**

A retailer could target an even split between the two algorithms and compare purchases per session. Measuring rates accounts for small differences in the number of sessions served by each version.

**Memory Hook**

Weighted routing splits live exposure. The recorded variant connects exposure to sales.

**30-Second Exam Takeaway**

Use weighted backend services when both versions must serve live requests at a defined ratio. Record the serving variant and compare purchase outcomes for the assigned sessions.

**Official References**

  * [**Cloud Load Balancing — Traffic management overview.**](https://docs.cloud.google.com/load-balancing/docs/https/traffic-management-global) Describes weighted traffic splitting, header matching, and request mirroring. 

  * [**Cloud Load Balancing — Set up traffic management.**](https://docs.cloud.google.com/load-balancing/docs/https/setting-up-global-traffic-mgmt) Shows how to configure weighted backend services in a URL map. 

  * [Firebase — About A/B Testing. ](https://firebase.google.com/docs/ab-testing/ab-concepts)Explains variant weights, persistent assignment, and how to interpret experiment results.

</details>

---

### Exam 6 · Q9

Your CI/CD pipeline uses Cloud Build to build container images, pushes them to Artifact Registry with the `latest` tag, and deploys that image reference to GKE. When you attempted a rollback 24 hours after a rollout, a newer build had already moved the tag. How should you change the pipeline to make future rollbacks reliable with the least overhead?

- A. Use Helm charts to manage GKE deployments and roll back Helm release revisions that reference `latest`.
- B. Create a separate Artifact Registry repository for every application version and store each version’s image in its own repository.
- C. Build one image per application release, publish it to the existing repository with a unique version tag, and deploy using that release-specific reference.
- D. Rebuild the image for each environment and tag it with the environment name before deploying it.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Build one image per application release, publish it to the existing repository with a unique version tag, and deploy using that release-specific reference.

**Correct Answer**

**C.** Build one image per application release, publish it to the existing repository with a unique version tag, and deploy using that release-specific reference.

**Exam Reasoning Explanation**

The rollback failed because `latest` pointed to a different image by the time the team needed it. A unique version tag that is never reassigned gives each release a stable reference. The pipeline can deploy the previously built image directly during a rollback.

**Key Exam Clues**

  * “with the `latest` tag” identifies the mutable reference.

  * “a newer build had already moved the tag” explains why restoring the old deployment configuration could still select a newer image.

  * “least overhead” favors building each release once and storing its versions in the existing repository.

**Why This Is Correct**

Artifact Registry supports multiple image versions in one repository. A version-specific tag can identify a release, and tag immutability can prevent that tag from being reassigned. <https://docs.cloud.google.com/artifact-registry/docs/docker/names>

Have each GKE Deployment reference its release tag or pin the image by digest. Retain the image versions needed for rollback so the cluster can still pull the prior artifact.

**Why the Other Options Are Not the Best Fit**

  * **A. Different Use Case.** Helm can restore an earlier release configuration. If that configuration references `latest`, the tag can still resolve to the newer image.

  * **B. Technically Possible but Not Best.** Separate repositories can isolate versions, but one repository already supports multiple versions. A repository per release adds avoidable management.

  * **D. Violates Requirement.** An environment tag such as `prod` can move on every release, recreating the rollback problem. Rebuilding for each environment also duplicates work.

**Exam Trap**

A rollback restores the Deployment’s earlier image reference. If that reference is a mutable tag, it can resolve to different image content than it did during the original rollout.

**Foundation Concept**

A tag is a human-readable pointer to an image version. A digest identifies the exact image, and tag immutability prevents the pointer from moving.

**Real-World Connection**

A team can promote the same image through test, staging, and production. If `v1.8.0` fails in production, the pipeline can redeploy the retained `v1.7.0` image without rebuilding it.

**Memory Hook**

Build once per release. Deploy a stable reference. Roll back to the retained image.

**30-Second Exam Takeaway**

Give each Cloud Build output a unique release tag in Artifact Registry. Use immutable tags or digest-pinned GKE manifests so a rollback selects the original image.

**Official References**

  * [**Artifact Registry — Repository and image names.**](https://docs.cloud.google.com/artifact-registry/docs/docker/names) Explains image versions, digests, and mutable and immutable tags. 

  * [**Kubernetes — Images.**](https://kubernetes.io/docs/concepts/containers/images/) Explains why `latest` complicates rollbacks and how digest pinning selects an exact image. 

  * [Helm — Rollback. ](https://docs.helm.sh/docs/helm/helm_rollback/)Documents restoring a previous Helm release revision.

</details>

---

### Exam 6 · Q10

Three teams are building an e-commerce application in the same Google Cloud project. Team A owns the REST APIs for core application functions. Teams B and C call those APIs from their respective Cloud Run services. Each calling service must authenticate under its own identity. Which design meets this requirement with the least credential-management overhead?

- A. Team A configures API Gateway to require an API key and shares the key with Teams B and C.
    Teams B and C store the key in Secret Manager and present it when calling the APIs.
- B. Teams B and C create separate service accounts. Team A configures API Gateway to accept signed JWTs from those accounts.
    Teams B and C attach their accounts to their respective Cloud Run services and use those identities to obtain short-lived signed JWTs for API calls.
- C. Team A configures API Gateway to validate service account JWTs. Teams B and C each create a service account and store its exported key in a separate Secret Manager secret.
    Teams B and C retrieve their keys and use them to sign JWTs for API calls.
- D. Team A uses Apigee hybrid to issue a shared API key for Teams B and C.
    Teams B and C store the key in Secret Manager and present it when calling the APIs.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Teams B and C create separate service accounts. Team A configures API Gateway to accept signed JWTs from those accounts.

**Correct Answer**

**B.**

  1. Teams B and C create separate service accounts. Team A configures API Gateway to accept signed JWTs from those accounts.

  2. Teams B and C attach their accounts to their respective Cloud Run services and use those identities to obtain short-lived signed JWTs for API calls.

**Exam Reasoning Explanation**

Separate service accounts let Team A distinguish the callers and revoke access independently. Using Cloud Run’s attached identities avoids creating, distributing, and rotating exported private keys.

**Key Exam Clues**

  * “respective Cloud Run services” means each workload can have its own runtime service account.

  * “authenticate under its own identity” rules out a shared API key.

  * “least credential-management overhead” favors short-lived credentials backed by Google-managed keys.

**Why This Is Correct**

API Gateway can validate signed JWTs against separate service account issuers configured in the API definition. <https://docs.cloud.google.com/api-gateway/docs/authenticate-service-account>

Each Cloud Run service can use Application Default Credentials to call the IAM Service Account Credentials API’s `signJwt` method, with `iam.serviceAccounts.signJwt` granted on its own account. Google signs the short-lived JWT with a system-managed key. The service sends it as a bearer token, and API Gateway verifies the signature, issuer, and audience.

**Why the Other Options Are Not the Best Fit**

  * **A. Violates Requirement.** The shared API key identifies a consumer project and gives the gateway no way to distinguish Team B’s service from Team C’s.

  * **C. Technically Possible but Not Best.** The exported keys can sign valid JWTs. Storing them in Secret Manager still leaves both teams responsible for rotating and revoking long-lived private keys.

  * **D. Violates Requirement.** Both callers present the same credential. Apigee hybrid also adds a Kubernetes runtime for the team to manage.

**Exam Trap**

A short-lived JWT can be signed with a long-lived key. Check how the workload obtains the signed token as well as how long the token lasts.

**Foundation Concept**

The caller’s service account identifies the workload to API Gateway. The gateway’s backend service account separately authorizes the gateway to invoke a protected backend.

**Real-World Connection**

If Team C retires its process, Team A can remove Team C’s accepted issuer from the gateway configuration. Team B can continue using its own credentials.

**Memory Hook**

One runtime identity per caller. Short-lived tokens with managed signing.

**30-Second Exam Takeaway**

For Cloud Run callers that need independent access to API Gateway, attach a dedicated service account to each service. Configure the gateway to validate those identities and use managed signing for short-lived JWTs.

**Official References**

  * [**API Gateway — Authentication between services**](https://docs.cloud.google.com/api-gateway/docs/authenticate-service-account)**.** Shows how to configure multiple service account issuers and validate JWT claims. 

  * [**IAM Service Account Credentials API**](https://docs.cloud.google.com/iam/docs/reference/credentials/rest/v1/projects.serviceAccounts/signJwt)**—**`**signJwt**`**.** Documents signing with a system-managed private key and the required IAM permission. 

  * [**API Gateway — Choosing an authentication method.**](https://docs.cloud.google.com/api-gateway/docs/authentication-method) Explains the roles of API keys and service account JWTs.

</details>

---

### Exam 6 · Q16

Your team needs to strengthen software supply chain controls for services running on Cloud Run. Container builds must produce authenticated, forge-resistant provenance that meets SLSA Build Level 3. Cloud Run must also block deployments of images without the required build attestation. Which approach meets both requirements?

- A. Have developers build container images on their workstations and publish them to Artifact Registry using immutable version tags.
- B. Use Cloud Deploy to generate signed build provenance for each container image as it moves through the delivery pipeline.
- C. Build the images with Cloud Build and require verified provenance. Configure Binary Authorization on the Cloud Run services to require an attestation from the trusted build pipeline.
- D. Build the images with Cloud Build and use Cloud Scheduler to trigger deployments to target environments in a defined sequence.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Build the images with Cloud Build and require verified provenance. Configure Binary Authorization on the Cloud Run services to require an attestation from the trusted build pipeline.

**Correct Answer**

**C.** Build the images with Cloud Build and require verified provenance. Configure Binary Authorization on the Cloud Run services to require an attestation from the trusted build pipeline.

**Exam Reasoning Explanation**

The requirement spans two stages. Cloud Build produces verifiable evidence about how an image was built. Binary Authorization checks the image’s attestation when Cloud Run deploys a new revision and blocks deployments that fail the policy.

**Key Exam Clues**

  * “SLSA Build Level 3” calls for a build platform capable of generating forge-resistant provenance.

  * “authenticated, forge-resistant provenance” requires evidence tied to the trusted builder and the output image digest.

  * “block deployments” calls for a policy enforced on the Cloud Run services.

**Why This Is Correct**

Cloud Build supports generating provenance that meets SLSA Build Level 3. <https://docs.cloud.google.com/build/docs/securing-builds/generate-validate-build-provenance>

Publish the image to Artifact Registry through the build configuration’s `images` field and set `requestedVerifyOption` to `VERIFIED` so the build fails if provenance generation fails. Then enforce a Binary Authorization policy on the Cloud Run services that requires an attestation from the trusted build pipeline.

**Why the Other Options Are Not the Best Fit**

  * **A. Violates Requirement.** Immutable tags prevent a tag from being reassigned to another image. They provide no evidence about how a workstation built the image.

  * **B. Different Use Case.** Cloud Deploy manages promotion through delivery targets. Build provenance comes from the build platform that produced the image.

  * **D. Violates Requirement.** Cloud Scheduler controls when deployment requests run. The proposed design leaves attestation verification unenforced at deployment.

**Exam Trap**

A successful build and an immutable tag identify an artifact you can deploy. Provenance explains how it was produced, and an attestation policy makes verification a condition of deployment.

**Foundation Concept**

Build provenance records the builder, inputs, and output digest. Binary Authorization uses signed attestations tied to the digest to enforce deployment rules.

**Real-World Connection**

A release pipeline can promote the same image digest from staging to production. Cloud Run checks the attestation for that digest when it deploys the production revision.

**Memory Hook**

Cloud Build produces the evidence. Binary Authorization enforces the deployment rule.

**30-Second Exam Takeaway**

Configure Cloud Build to generate and require SLSA Build Level 3 provenance. On Cloud Run, enforce a Binary Authorization policy that requires the trusted build attestation.

**Official References**

  * [Cloud Build — Generate and validate build provenance. ](https://docs.cloud.google.com/build/docs/securing-builds/generate-validate-build-provenance)Documents SLSA Level 3 support, the `images` field, and `requestedVerifyOption`. 

  * [**Cloud Build — Securing image deployments to Cloud Run and Google Kubernetes Engine.**](https://docs.cloud.google.com/build/docs/securing-builds/secure-deployments-to-run-gke) Explains how Cloud Build attestations and Binary Authorization work together to block unapproved images. 

  * [Cloud Deploy — Overview. ](https://docs.cloud.google.com/deploy/docs/overview)Describes release promotion through an ordered sequence of deployment targets.

</details>

---

### Exam 6 · Q17

Your team is releasing an e-commerce update that includes a feature dependent on a third-party service. The service will launch in a few days, and its reliability is still unknown. You need to deploy the application update now, expose the feature to a small group once the dependency is ready, and be able to disable the feature quickly while keeping the release live. What should you do?

- A. Deploy the code with the feature flag off. Once the dependency is available, enable the feature for a small user cohort and expand access gradually as reliability is confirmed.
- B. Stage the new version in a separate environment, then switch all users to it in a single blue/green cutover.
- C. Run the old and new application versions side by side and route separate user cohorts to them in an A/B deployment.
- D. Use a rolling update to replace a small batch of application instances first, then update more instances over time.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Deploy the code with the feature flag off. Once the dependency is available, enable the feature for a small user cohort and expand access gradually as reliability is confirmed.

**Correct Answer**

**A.** Deploy the code with the feature flag off. Once the dependency is available, enable the feature for a small user cohort and expand access gradually as reliability is confirmed.

**Exam Reasoning Explanation**

The team needs separate controls for deploying the release and exposing the feature. A runtime flag keeps users on the existing path while the dependency is unavailable. If errors rise after launch, the team can turn off the feature through configuration while the deployed release continues serving traffic.

**Key Exam Clues**

  * “deploy the application update now” means code deployment must precede feature activation.

  * “expose the feature to a small group” calls for controlled user targeting.

  * “disable the feature quickly while keeping the release live” calls for a feature-level rollback.

**Why This Is Correct**

Google Cloud documents feature flags as a runtime control for feature availability that can be changed without redeploying code. <https://docs.cloud.google.com/app-lifecycle-manager/flags/flags-overview>

Place the third-party call behind the flag and use the existing application path when the flag is off. Once the dependency is ready, monitor errors and latency in the first cohort before expanding access.

**Why the Other Options Are Not the Best Fit**

  * **B. Technically Possible but Not Best.** Blue/green allows fast traffic reversal, but the proposed cutover exposes all users at once. Reversing it switches users back to the entire previous version.

  * **C. Technically Possible but Not Best.** This A/B design can limit exposure by cohort. Removing the feature requires routing that cohort back to a different application version.

  * **D. Different Use Case.** A rolling update controls how quickly infrastructure replaces application instances. It gives no independent control over which users can access the feature.

**Exam Trap**

A gradual instance rollout controls how much infrastructure runs the new version. A feature flag controls who can use the new behavior within the deployed version.

**Foundation Concept**

Deployment puts code into production. Release makes that code’s behavior available to users. A feature flag lets the team control those events independently.

**Real-World Connection**

An e-commerce team can deploy a new shipping estimate integration with the flag off. If the provider times out during a limited launch, the team can turn off the integration and continue serving the existing shipping estimates.

**Memory Hook**

Deploy with the flag off. Expand by cohort. Disable the feature if the dependency fails.

**30-Second Exam Takeaway**

When an uncertain dependency affects one feature, deploy the code behind a runtime flag. Start with limited exposure and use the flag to disable the feature while keeping the release live.

**Official References**

  * [**Google Cloud — Feature flags overview.**](https://docs.cloud.google.com/app-lifecycle-manager/flags/flags-overview) Explains runtime control of feature availability without redeployment. 

  * [**Firebase — About Remote Config rollouts.**](https://firebase.google.com/docs/remote-config/rollouts/about) Covers percentage-based exposure, reverting a rollout, and how rollouts relate to A/B testing. 

  * [AWS — Use staggered deployment and release strategies. ](https://docs.aws.amazon.com/wellarchitected/latest/devops-guidance/dl.ads.3-use-staggered-deployment-and-release-strategies.html)Describes rolling deployments and blue/green traffic cutovers.

</details>

---

### Exam 6 · Q24

Your team uses a shared Git repository at a large organization. You want to catch integration problems earlier and deliver software changes more frequently. Which source control workflow follows Google’s recommended practices?

- A. Have each group work on a shared feature branch and merge it into `main` before each major release.
- B. Have developers make small changes on short-lived branches and merge them into `main` at least daily after automated checks pass.
- C. Have developers commit directly to `main` before each product release, then run integration tests and revert changes that cause problems.
- D. Have each group work in its own copy of the repository and merge its changes back into the shared repository before each product release.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Have developers make small changes on short-lived branches and merge them into `main` at least daily after automated checks pass.

**Correct Answer**

**B.** Have developers make small changes on short-lived branches and merge them into `main` at least daily after automated checks pass.

**Exam Reasoning Explanation**

Small, frequent merges limit how far developers’ work diverges from `main`. Automated checks give the team feedback while each change is still easy to understand and fix.

**Key Exam Clues**

  * “shared Git repository” gives developers a common integration branch.

  * “catch integration problems earlier” favors testing changes as they are integrated.

  * “deliver software changes more frequently” favors small batches and frequent merges.

**Why This Is Correct**

DORA’s trunk-based development guidance calls for developers to split work into small batches and merge into the shared trunk at least daily. <https://dora.dev/capabilities/trunk-based-development/>

Keep branches short-lived and run automated checks before merging. Run the build and tests on `main` after each merge to verify that the combined code still works.

**Why the Other Options Are Not the Best Fit**

  * **A. Technically Possible but Not Best.** Keeping group changes on feature branches until a major release allows them to diverge and makes the eventual merge larger.

  * **C. Technically Possible but Not Best.** Direct commits can fit trunk-based development. This workflow delays both integration and testing until the release, when fixes can delay shipment.

  * **D. Technically Possible but Not Best.** Teams can collaborate through repository copies, but merging them only before a release delays feedback about how their changes work together.

**Exam Trap**

The deciding factor is how often changes reach `main`. A developer can commit to a branch every day while the shared codebase goes weeks without seeing those changes.

**Foundation Concept**

Trunk-based development defines how often changes are integrated. Continuous integration adds automated builds and tests to verify those changes together.

**Real-World Connection**

A team can merge a backward-compatible API field first, then merge the client change that uses it. Each change is validated independently, and both teams can build on the updated `main` branch.

**Memory Hook**

Small changes. Short branches. Daily merges.

**30-Second Exam Takeaway**

Choose trunk-based development for earlier integration feedback. Merge small changes into `main` at least daily and use fast automated checks to keep the shared branch working.

**Official References**

  * [**DORA — Trunk-based development.**](https://dora.dev/capabilities/trunk-based-development/) Explains small batches, short-lived branches, and daily integration. 

  * [**DORA — Continuous integration.**](https://dora.dev/capabilities/continuous-integration/) Describes automated testing before and after merges.

  * [**Google Cloud — Re-architecting to cloud native.**](https://cloud.google.com/resources/rearchitecting-to-cloud-native) Recommends integrating into a shared mainline at least daily and verifying each integration with automated tests.

</details>

---

### Exam 6 · Q26

Your production microservices application has experienced several reliability incidents. You need to measure whether critical requests still succeed when a dependency becomes unavailable and how quickly normal service returns afterward. Which testing approach best meets this goal?

- A. Use Apache JMeter to generate heavy traffic on critical endpoints and measure performance under load.
- B. Run end-to-end tests that verify expected interactions between microservices under normal operating conditions.
- C. Run a controlled chaos engineering experiment that introduces a representative failure and measures application behavior and recovery.
- D. Add unit tests for critical application code to the Cloud Build pipeline and verify that they pass.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Run a controlled chaos engineering experiment that introduces a representative failure and measures application behavior and recovery.

**Correct Answer**

**C.** Run a controlled chaos engineering experiment that introduces a representative failure and measures application behavior and recovery.

**Exam Reasoning Explanation**

The team needs evidence about how the system behaves during a failure. A controlled experiment makes the failure observable, so the team can measure the effect on user requests and see whether recovery mechanisms work.

**Key Exam Clues**

  * “a dependency becomes unavailable” identifies the failure to simulate.

  * “whether critical requests still succeed” calls for measuring service behavior during the failure.

  * “how quickly normal service returns” calls for measuring recovery time.

**Why This Is Correct**

Google Cloud recommends simulating failures to assess fault tolerance and verify that a system recovers as intended. <https://docs.cloud.google.com/architecture/framework/reliability/perform-testing-for-recovery-from-failures>

Start with a bounded scenario in a production-like environment. Establish a baseline for request success and latency, simulate the dependency failure, and observe whether fallback activates and service returns within the expected time.

**Why the Other Options Are Not the Best Fit**

  * **A. Different Use Case.** The JMeter test measures capacity and performance under heavy traffic. It leaves the dependency available, so it cannot verify recovery from its failure.

  * **B. Different Use Case.** These end-to-end tests verify normal interactions. The proposed test does not exercise the application’s failure or recovery paths.

  * **D. Different Use Case.** Unit tests can verify isolated error-handling logic. They do not show whether the deployed services recover together.

**Exam Trap**

High load and component failure are different test conditions. A load test can reveal a capacity limit, while a failure experiment can show whether fallback, failover, and recovery work.

**Foundation Concept**

Fault tolerance is the ability to keep serving during a failure. Recoverability is the ability to return to the expected service level afterward. A resilience test measures both.

**Real-World Connection**

A checkout team can simulate a recommendation service outage and verify that customers can still place orders. It can then measure how long recommendations take to resume.

**Memory Hook**

Introduce a controlled failure. Measure impact. Verify recovery.

**30-Second Exam Takeaway**

Use chaos engineering when the question asks how a system behaves during an unexpected failure and whether it recovers. Choose a representative fault and measure user-facing behavior before, during, and after the experiment.

**Official References**

  * [**Google Cloud Well-Architected Framework — Perform testing for recovery from failures**](https://docs.cloud.google.com/architecture/framework/reliability/perform-testing-for-recovery-from-failures)**.** Covers failure simulation, test scope, and recovery objectives. 

  * [Apache JMeter — Getting Started. ](https://jmeter.apache.org/usermanual/get-started.html)Describes running and analyzing load tests.

  * [Cloud Build — Overview. ](https://docs.cloud.google.com/build/docs/overview)Describes running unit and integration tests as build steps.

</details>

---

### Exam 6 · Q30

Your Cloud Build pipeline builds a Java application, packages it as a Docker image, and pushes the image to Artifact Registry for deployment to GKE. Build logs show that successive runs rebuild Docker layers even when their inputs have not changed. A compatible image from a previous build is available in Artifact Registry. What should you change to speed up the image build?

- A. Reference the previously built image as a cache source by adding `--cache-from` to the Docker build step.
- B. Add `--squash` to the Docker build steps to combine newly built layers into a single layer.
- C. Run the builds in a Cloud Build private pool connected to your VPC.
- D. Move the container artifacts to Cloud Storage and cache them at edge locations with Cloud CDN.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Reference the previously built image as a cache source by adding `--cache-from` to the Docker build step.

**Correct Answer**

**A.** Reference the previously built image as a cache source by adding `--cache-from` to the Docker build step.

**Exam Reasoning Explanation**

The logs identify repeated layer construction as the bottleneck. Importing a cache from a previous build lets Docker reuse matching layers and rebuild only the work invalidated by changes.

**Key Exam Clues**

  * “successive runs” means cache reuse must work across builds.

  * “inputs have not changed” identifies layers that can be reused.

  * “available in Artifact Registry” identifies a cache source the build can retrieve.

**Why This Is Correct**

Google Cloud recommends using a previously built Docker image as a cache source with `--cache-from` to speed up Cloud Build runs. <https://docs.cloud.google.com/build/docs/optimize-builds/speeding-up-builds>

In the documented pull-based configuration, pull the cached image before the Docker build step. If you use BuildKit with an external cache, export compatible cache metadata from the earlier build and import it on the next run. Changes to an early layer can invalidate later layers that depend on it.

**Why the Other Options Are Not the Best Fit**

  * **B. Different Use Case.** `--squash` combines newly created layers after the build. It does not import a cache from an earlier run.

  * **C. Different Use Case.** A private pool provides dedicated workers and private network access. The pool itself does not configure Docker to reuse layers across builds.

  * **D. Different Use Case.** Cloud CDN caches content for delivery. Serving artifacts from an edge cache does not tell Docker which build steps it can skip.

**Exam Trap**

A smaller final image can speed up delivery. A reusable build cache speeds up image construction. The build logs point to the second problem.

**Foundation Concept**

Docker checks whether a build instruction and its inputs match a cached result. A match lets the builder reuse that result, while a change can require rebuilding dependent layers.

**Real-World Connection**

A Java Dockerfile can resolve dependencies in a layer based on `pom.xml` before copying application source. When only source code changes, the next build can reuse the dependency layer.

**Memory Hook**

Use `--cache-from` to reuse build work across runs.

**30-Second Exam Takeaway**

When Cloud Build repeatedly rebuilds unchanged Docker layers, import a compatible cache from an earlier build with `--cache-from`. Keep stable dependencies in earlier layers so source changes invalidate less of the cache.

**Official References**

  * [Cloud Build — Best practices for speeding up builds. ](https://docs.cloud.google.com/build/docs/optimize-builds/speeding-up-builds)Shows how to pull a previous image and use it with `--cache-from`. 

  * [**Docker — Inline cache.**](https://docs.docker.com/build/cache/backends/inline/) Documents exporting cache metadata with an image and importing it on a later build. 

  * [**Docker — Image build reference.**](https://docs.docker.com/reference/cli/docker/image/build/) Explains how `--squash` changes the built image’s layers.

</details>

---

### Exam 6 · Q42

Your team manages three GKE clusters. Developers frequently switch among them using `kubectl` from a local terminal on their workstation. Each developer must authenticate with their own identity.

How should you configure cluster access following Google-recommended practices?

- A. Have developers use Cloud Shell and run `gcloud container clusters get-credentials` there when they need to switch clusters.
- B. Email developers a file that lists the clusters, users, and contexts, then have them add the entries with `kubectl config set`.
- C. Have developers open three local terminals and use `kubectl config set` in each terminal to configure a different cluster.
- D. Have developers install the Google Cloud CLI locally and run `gcloud container clusters get-credentials` for the cluster they want to access.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Have developers install the Google Cloud CLI locally and run `gcloud container clusters get-credentials` for the cluster they want to access.

**Correct Answer**

**D. Have developers install the Google Cloud CLI locally and run**`**gcloud container clusters get-credentials**`**for the cluster they want to access.**

**Exam Reasoning Explanation**

Running `get-credentials` on a developer’s workstation creates or updates the cluster entry in that workstation’s `kubeconfig` and makes it the current context. Each developer signs in with their own authorized Google Cloud identity, which GKE uses to authenticate their `kubectl` requests. 

**Key Exam Clues**

  * **“From a local terminal”** means the cluster context must be configured on the workstation.

  * **“Each developer must authenticate with their own identity”** points to individual Google Cloud sign-in.

  * **“Frequently switch among them”** calls for multiple saved contexts in the local `kubeconfig`.

**Why This Is Correct**

Google documents `gcloud container clusters get-credentials` as the command to generate a local GKE context and make it the current `kubectl` context. 

<https://docs.cloud.google.com/kubernetes-engine/docs/how-to/cluster-access-for-kubectl>

Each developer needs `kubectl`, `gke-gcloud-auth-plugin`, and the permissions for the clusters they use. Once the contexts are saved, developers can switch among them with `kubectl config use-context` without fetching the cluster details again. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Violates Requirement.** The command works in Cloud Shell, where it updates the remote environment’s `kubeconfig`. The question requires access from the developers’ local terminals. 

  * **Option B — Technically Possible but Not Best.** A manually assembled `kubeconfig` can describe clusters and users, but those entries still need a working authentication configuration. The GKE CLI generates that configuration for each developer’s local environment. 

  * **Option C — Incorrect.** `kubectl config set` edits an individual `kubeconfig` value. Opening three terminals that use the same file leaves them sharing its current context. 

**Exam Trap**

`get-credentials` and `use-context` serve different purposes. Use `get-credentials` to configure access to a GKE cluster locally. Use `use-context` to select a context that already exists.

**Foundation Concept**

A context links a cluster, a user entry, and optionally a namespace. The authentication plugin supplies credentials for the developer’s identity. Selecting a context changes the destination for commands, while the developer’s permissions govern what those commands can do.

**Real-World Connection**

A developer can configure development, staging, and production contexts once, then check `kubectl config current-context` before running a command that changes resources.

**Memory Hook**

Get credentials to configure access. Use a context to choose the cluster.

**30-Second Exam Takeaway**

For individual GKE access from a workstation, sign in locally with the Google Cloud CLI and run `get-credentials` for each cluster. Use `kubectl config use-context` for subsequent switches.

**Official References**

  * [Google Cloud — Install kubectl and configure cluster access ](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/cluster-access-for-kubectl)— Covers the authentication plugin, `get-credentials`, and context switching. 

  * [**Google Cloud — Authenticate to the Kubernetes API server**](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/api-server-authentication) — Explains individual identity and OAuth authentication for GKE users. 

  * [Kubernetes — Configure access to multiple clusters ](https://kubernetes.io/docs/tasks/access-application-cluster/configure-access-multiple-clusters/)— Explains how to organize and select contexts in a

</details>

---

### Exam 6 · Q49

You are configuring a Compute Engine VM for development and need to choose between SSD Persistent Disk and Standard Persistent Disk. Your cloud architect is unavailable. You want a quick comparison of the trade-offs and the ability to ask follow-up questions while working in the Google Cloud console.

What should you do?

- A. Review reference architectures for similar workloads in the Cloud Architecture Center.
- B. Post a question about the two disk types on Reddit or Stack Overflow.
- C. Open Gemini Cloud Assist and ask, “What is the difference between SSD and Standard Persistent Disks?”
- D. Read the Compute Engine documentation for Persistent Disk.

<details><summary>Answer &amp; explanation</summary>

**Correct:** C. Open Gemini Cloud Assist and ask, “What is the difference between SSD and Standard Persistent Disks?”

**Correct Answer**

**C. Open Gemini Cloud Assist and ask, “What is the difference between SSD and Standard Persistent Disks?”**

**Exam Reasoning Explanation**

The decision requires both an initial comparison and a way to refine it for your development workload. Gemini Cloud Assist can compare Google Cloud products in the console and use the previous messages in the conversation to answer follow-up questions. 

**Key Exam Clues**

  * **“Quick comparison”** calls for a focused explanation of the two options.

  * **“Ask follow-up questions”** calls for a conversational interface.

  * **“While working in the Google Cloud console”** points to the integrated Gemini Cloud Assist panel.

**Why This Is Correct**

Gemini Cloud Assist provides an in-console chat panel that can compare Google Cloud products and answer follow-up questions in the same conversation. <https://docs.cloud.google.com/cloud-assist/chat-panel>

Start with the two disk types, then describe the VM’s workload, such as whether it performs many small random reads or mostly sequential I/O. That information helps narrow the comparison to the performance characteristics that matter. 

**Why the Other Options Are Not the Best Fit**

  * **Option A — Different Use Case.** The Cloud Architecture Center provides reference designs and guidance for broader workloads. Reviewing those designs adds work when the decision is a focused comparison of two disk types. 

  * **Option B — Technically Possible but Not Best.** A forum can offer useful community experience, but posting depends on when someone replies and takes the discussion outside the console.

  * **Option D — Technically Possible but Not Best.** The Compute Engine documentation provides the official disk comparison. Gemini Cloud Assist also meets the requirement to ask follow-up questions in the console. 

**Exam Trap**

The deciding clue is how you need to get the information. Reading the product documentation is a valid way to compare disk types. An interactive comparison in the console calls for Gemini Cloud Assist.

**Foundation Concept**

SSD Persistent Disk (`pd-ssd`) suits workloads that need lower latency and more IOPS. Standard Persistent Disk (`pd-standard`) is a lower-cost choice for workloads that primarily perform sequential I/O. 

**Real-World Connection**

A developer can ask for the initial comparison, then explain that the VM frequently builds projects with many small files and ask which disk characteristics matter if the build is storage-bound.

**Memory Hook**

Use console chat for a comparison you can refine.

**30-Second Exam Takeaway**

When you need an interactive comparison of Google Cloud options while configuring a resource, use Gemini Cloud Assist in the console. For Persistent Disk, describe the workload’s I/O pattern so the discussion addresses the relevant latency, IOPS, and cost trade-offs.

**Official References**

  * [**Google Cloud — Use Gemini Cloud Assist in the Google Cloud console**](https://docs.cloud.google.com/cloud-assist/chat-panel) — Covers product comparisons and contextual follow-up questions. 

  * [**Google Cloud — Persistent Disk**](https://docs.cloud.google.com/compute/docs/disks/persistent-disks) — Describes SSD and Standard Persistent Disk characteristics and use cases. 

  * [Google Cloud — Cloud Architecture Center ](https://docs.cloud.google.com/architecture)— Describes the scope of reference architectures and design guidance.

</details>

---

### Exam 6 · Q59

Your application uses Spanner as its primary datastore. Some feature changes have increased database latency. You want Cloud Build to run an automated performance test for each commit so the team can catch regressions before release.

Builds can overlap. Each test must start with the same data and produce results that are independent of other test runs. You want to keep setup and cleanup overhead low.

What should you do?

- A. Create a Google Cloud project with a unique ID for each build. Provision a Spanner instance, load the test data, and delete the project after the test.
- B. Create a dedicated Spanner instance in an existing test project for each build. Load the test data and delete the instance after the test.
- C. Use the same Spanner instance and database for every build. Restore the original test data after each run.
- D. Start a separate Spanner emulator for each build. Load the test data and shut down the emulator after the test.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Create a dedicated Spanner instance in an existing test project for each build. Load the test data and delete the instance after the test.

**Correct Answer**

B. Create a dedicated Spanner instance in an existing test project for each build. Load the test data and delete the instance after the test.

**Exam Reasoning Explanation**

Overlapping runs need independent test data and compute capacity. An instance per build provides both. Using one existing test project avoids repeating project setup for every commit. 

**Key Exam Clues**

  * “automated performance test for each commit” calls for repeatable measurements against the managed database.

  * “Builds can overlap” means one run’s traffic or data reset could affect another run.

  * “keep setup and cleanup overhead low” favors provisioning only the resources that need to be isolated.

**Why This Is Correct**

Cloud Build can provision and delete Spanner instances programmatically using the Google Cloud CLI or client libraries. [https://docs.cloud.google.com/spanner/docs/create-manage-instances ](https://docs.cloud.google.com/spanner/docs/create-manage-instances)

Derive a unique instance ID from $BUILD_ID, provision the same instance configuration and compute capacity for each run, and seed the database before measuring. Give the build service account the required permissions and arrange for cleanup after both passing and failing tests. 

**Why the Other Options Are Not the Best Fit**

  * **A. Technically Possible but Not Best.** A project per build provides isolation, but adds project provisioning and quota overhead. Soft-deleted projects continue to count toward the project quota until fully deleted. 

  * **C. Violates Requirement.** Restoring the data after a run only resets it after that run finishes. During overlap, tests can compete for compute, change each other’s data, or interrupt each other with a restore. 

  * **D. Different Use Case.** The emulator is suitable for functional tests of database interactions. Its performance and scalability differ from managed Spanner, so its timings are unsuitable as a production performance baseline. 

**Exam Trap**

Separate databases inside one Spanner instance can isolate test data. Their workloads can still compete for the instance’s compute capacity and skew latency measurements. 

**Foundation Concept**

A Spanner instance defines the geographic configuration and compute capacity available to its databases. For comparable benchmarks, keep those settings, the starting dataset, and the test workload consistent across builds. 

**Real-World Connection**

Two overlapping builds can each benchmark a catalog query against the same seeded dataset. If one build’s p95 latency exceeds the baseline, the team can investigate that commit without attributing the slowdown to traffic from the other build.

**Memory Hook**

For concurrent Spanner benchmarks, give each build its own instance.

**30-Second Exam Takeaway**

When Cloud Build runs Spanner performance tests concurrently, provision one managed instance per build in an existing test project. Seed it consistently, run the benchmark, and remove the instance afterward.

**Official References**

  * [Create and manage instances ](https://docs.cloud.google.com/spanner/docs/create-manage-instances)— Documents how to provision and delete Spanner instances. 

  * [Implement multi-tenancy in Spanner ](https://docs.cloud.google.com/spanner/docs/implement-multi-tenancy)— Explains compute contention among databases on a shared instance. 

  * [Emulate Spanner locally ](https://docs.cloud.google.com/spanner/docs/emulator)— Documents performance and scalability differences between the emulator and managed Spanner.

</details>

---

### Exam 6 · Q60

You are deploying an internet-facing microservices application on Google Kubernetes Engine (GKE). You want to use A/B testing to compare new features with the current release. Your rollout must meet two requirements.

  1. Keep the application available while deploying new container images.

  2. Verify the new release with a controlled share of production traffic while the current release continues serving the rest.

What should you do?

- A.
    Configure Cloud Service Mesh and a mesh ingress gateway on GKE.
    Run the current and new versions in separate Deployments, with distinct version labels and a Service for each version.
    Configure weighted routing to send a small share of production requests to the new version and the remaining requests to the current version.
- B.
    Create a second GKE namespace for the new release.
    Define a Deployment in that namespace with the required replica count.
    Deploy the new container images in the second namespace.
    Switch production Ingress routing to the new release.
- C.
    Configure the CI/CD pipeline to update the container image version in the existing Deployment manifest.
    Apply the manifest using the `Recreate` strategy to replace the existing Pods.
    Compare the new release with the previous release and roll back if you find a regression.
- D.
    Use a `RollingUpdate` to replace the existing Pods gradually with Pods running the new images.
    Evaluate requests served by the updated Pods during the rollout and roll back if you find a regression.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A.

**Correct Answer**

A.

  1. Configure Cloud Service Mesh and a mesh ingress gateway on GKE.

  2. Run the current and new versions in separate Deployments, with distinct version labels and a Service for each version.

  3. Configure weighted routing to send a small share of production requests to the new version and the remaining requests to the current version.

**Exam Reasoning Explanation**

Keep both releases running during verification. The current release continues serving users while the new Pods start. Once the new release is ready, weighted routing gives it a controlled share of real requests so you can compare the two versions under production conditions. 

**Key Exam Clues**

  * “Keep the application available” means the current release must continue serving while the new Pods become ready.

  * “a controlled share of production traffic” calls for an explicit routing policy.

  * “the current release continues serving the rest” requires both versions to serve traffic during verification.

**Why This Is Correct**

A Cloud Service Mesh ingress gateway supports weight-based traffic splitting for incoming requests. [https://docs.cloud.google.com/service-mesh/docs/service-routing/ingress-traffic ](https://docs.cloud.google.com/service-mesh/docs/service-routing/ingress-traffic)

Give each version its own Service with a selector that matches its Pods. Wait for the new Pods to pass readiness checks before assigning their Service a nonzero weight. If verification uncovers a regression, shift traffic back to the current release while it is still running. 

**Why the Other Options Are Not the Best Fit**

  * **B. Violates Requirement.** The second namespace lets you stage the release in parallel. The described Ingress switch moves production traffic to the new release in one cutover, skipping verification with a limited share of live traffic.

  * **C. Violates Requirement.** `Recreate` terminates the existing Pods before starting their replacements. That interrupts service and leaves the previous release unavailable for a concurrent comparison. 

  * **D. Technically Possible but Not Best.** A rolling update can preserve availability. It controls how Pods are replaced, so the two versions coexist temporarily and the traffic share can change as the rollout progresses. The described setup leaves that share uncontrolled. 

**Exam Trap**

A rollout setting such as `maxSurge` controls the number of Pods Kubernetes can create during an update. It cannot assign a fixed percentage of requests to the new release. 

**Foundation Concept**

Routing weights allocate requests. If an A/B experiment requires returning users to consistently see the same version, assign each user to a cohort and route on a stable identifier, such as a trusted cohort header. 

**Real-World Connection**

A checkout team can route 5% of production requests to a new release and compare its error rate and latency with the current version. If errors rise, the team can shift the 5% back before exposing more shoppers.

**Memory Hook**

Keep both versions ready and set the traffic split at the gateway.

**30-Second Exam Takeaway**

When a GKE release needs continuous availability and controlled exposure to live traffic, run both versions in parallel behind separate Services and use weighted routing during verification.

**Official References**

  * [Ingress traffic for your mesh ](https://docs.cloud.google.com/service-mesh/docs/service-routing/ingress-traffic)— Documents weight-based routing at a Cloud Service Mesh ingress gateway. 

  * [Scaling best practices for Cloud Service Mesh on GKE ](https://docs.cloud.google.com/service-mesh/docs/operate-and-maintain/scalability-best-practices)— Describes splitting traffic between distinct Kubernetes Services. 

  * [Update a Deployment Without Downtime ](https://kubernetes.io/docs/tasks/run-application/update-deployment-rolling/)— Explains the `RollingUpdate` and `Recreate` strategies.

</details>

---

### Exam 6 · Q67

Your team develops a Cloud Run function whose source code is stored in an existing Cloud Source Repositories repository. You are responsible for implementing its unit tests. A designated service account is the only identity with permission to deploy the function.

You need to ensure that each source revision passes its unit tests before it can be deployed. How should you configure the process?

- A. Configure a Cloud Build deployment trigger with manual approval. Send the approver a request after a separate test build passes.
- B. Run the Cloud Build trigger as the authorized service account. Configure the build to run the unit tests first and deploy the same source revision only if the tests pass.
- C. Run the Cloud Build trigger as the authorized service account. Deploy the function first and run the unit tests after deployment succeeds.
- D. Run the unit tests in Cloud Build. Have a developer deploy the function manually after the tests pass.

<details><summary>Answer &amp; explanation</summary>

**Correct:** B. Run the Cloud Build trigger as the authorized service account. Configure the build to run the unit tests first and deploy the same source revision only if the tests pass.

**Correct Answer**

B. Run the Cloud Build trigger as the authorized service account. Configure the build to run the unit tests first and deploy the same source revision only if the tests pass.

**Exam Reasoning Explanation**

The solution must enforce both deployment permission and test order. The trigger runs under the identity allowed to deploy, and the deployment step depends on the unit-test step succeeding for the same revision.

**Key Exam Clues**

  * “the only identity with permission to deploy” identifies the service account the build trigger must use.

  * “each source revision” means the build must test the code it is about to deploy.

  * “passes its unit tests before it can be deployed” makes successful testing a prerequisite for deployment.

**Why This Is Correct**

Cloud Build starts a dependent step only after the steps listed in its `waitFor` field complete successfully. <https://docs.cloud.google.com/build/docs/configuring-builds/configure-build-step-order>

Select the authorized service account on the build trigger. In the build configuration, give the unit-test step an ID and reference that ID in the deploy step’s `waitFor` field. Configure the test runner to return a nonzero exit code on failure so a failed test prevents deployment.

**Why the Other Options Are Not the Best Fit**

  * **A. Technically Possible but Not Best.** Manual approval controls when a pending build can start. An approval request sent after a separate test build does not establish a dependency between deployment and a passing test for that revision.

  * **C. Violates Requirement.** The service account has deployment permission, but the function is already deployed by the time the tests run.

  * **D. Violates Requirement.** Cloud Build runs the tests first, but the developer lacks permission to perform the deployment.

**Exam Trap**

Cloud Build evaluates the test step’s exit status. A test command that reports failures but exits with status `0` allows the dependent step to run. Make failed tests fail the build step.

**Foundation Concept**

IAM determines who can deploy. Build dependencies determine when deployment can start. Protect the production trigger and build configuration, and restrict who can run builds as the deployment service account.

**Real-World Connection**

If a commit changes how a function validates input and breaks a unit test, the build fails before the deployment command runs. The currently deployed function continues serving requests.

**Memory Hook**

The service account authorizes deployment. A passing test step lets it proceed.

**30-Second Exam Takeaway**

Use the authorized service account on the Cloud Build trigger and make deployment depend on successful unit tests for the same revision.

**Official References**

  * [Configuring the order of build steps ](https://docs.cloud.google.com/build/docs/configuring-builds/configure-build-step-order)— Explains how `waitFor` enforces successful completion of prerequisite steps. 

  * [Create and manage build triggers —](https://docs.cloud.google.com/build/docs/automating-builds/create-manage-triggers) Documents the trigger service account, Cloud Source Repositories integration, and manual approval settings.

  * [**Deploying to Cloud Run functions**](https://docs.cloud.google.com/build/docs/deploying-builds/deploy-functions) — Describes deploying a function from Cloud Build and the permissions required by the build service account.

</details>

---

### Exam 6 · Q68

You are deploying a Python application to Cloud Run with Cloud Build. The pipeline builds a commit-tagged image, pushes it to Artifact Registry, and deploys it to Cloud Run in `us-central1`.
    
          1. steps:
      2.   - name: python
      3.     entrypoint: pip
      4.     args: ["install", "-r", "requirements.txt", "--user"]
      5.  
      6.   - name: 'gcr.io/cloud-builders/docker'
      7.     args: ['build', '-t',
      8.            'us-central1-docker.pkg.dev/${PROJECT_ID}/${_REPO_NAME}/myimage:${SHORT_SHA}', '.']
      9.  
      10.   - name: 'gcr.io/cloud-builders/docker'
      11.     args: ['push',
      12.            'us-central1-docker.pkg.dev/${PROJECT_ID}/${_REPO_NAME}/myimage:${SHORT_SHA}']
      13.  
      14.   - name: google/cloud-sdk
      15.     args: ['gcloud', 'run', 'deploy', 'helloworld-${SHORT_SHA}',
      16.            '--image=us-central1-docker.pkg.dev/${PROJECT_ID}/${_REPO_NAME}/myimage:${SHORT_SHA}',
      17.            '--region', 'us-central1', '--platform', 'managed',
      18.            '--allow-unauthenticated']

The Dockerfile already installs the packages in `requirements.txt` before copying the application source. A previous image with reusable cache metadata is available in Artifact Registry.

You want to shorten the pipeline and eliminate unnecessary work. What should you do?

- A. Remove the `docker push` step and pass the new image tag to `gcloud run deploy` immediately after the Docker build.
- B. Set up a Docker registry in a VPC and run the pipeline in a Cloud Build private pool connected to that VPC.
- C. Upload the built image to a Cloud Storage bucket in `us-central1` and use it as the Cloud Run deployment artifact.
- D. Remove the standalone `pip install` step. Pull the previous image and reference it with `--cache-from` in the Docker build. Push the new image before deploying it.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Remove the standalone `pip install` step. Pull the previous image and reference it with `--cache-from` in the Docker build. Push the new image before deploying it.

**Correct Answer**

D. Remove the standalone `pip install` step. Pull the previous image and reference it with `--cache-from` in the Docker build. Push the new image before deploying it.

**Exam Reasoning Explanation**

The Dockerfile already installs the runtime dependencies, so the separate `pip install` step does redundant work. Docker can reuse unchanged layers from the previous image. The new commit-tagged image still needs to be in Artifact Registry when the deploy step runs.

**Key Exam Clues**

  * “already installs the packages” makes the standalone dependency installation redundant.

  * “previous image with reusable cache metadata” identifies a cache source for the Docker build.

  * The `--image` argument points to the new commit tag in Artifact Registry, so publishing the image must precede deployment.

**Why This Is Correct**

Cloud Build documents pulling a previous image from Artifact Registry and passing it to Docker with `--cache-from` to reuse matching layers. <https://docs.cloud.google.com/build/docs/optimize-builds/speeding-up-builds>

Build the new image with the existing `${SHORT_SHA}` tag. When `requirements.txt` and the inputs to its installation layer are unchanged, Docker can reuse that layer. Push the newly tagged image, then deploy it by its registry reference.

**Why the Other Options Are Not the Best Fit**

  * **A. Violates Requirement.** The Docker build leaves the new image on the build worker. The shown deploy command needs that image at the Artifact Registry reference before it can deploy it.

  * **B. Technically Possible but Not Best.** A VPC-connected private pool can reach a private registry, but this adds infrastructure and leaves the redundant installation and layer reuse unaddressed.

  * **C. Different Use Case.** Cloud Storage can hold an image archive. The Cloud Run image deployment shown here requires an image reference in a supported container registry.

**Exam Trap**

The top-level Cloud Build `images` field publishes images after the build steps finish. A deploy step inside the same build needs the image published earlier, so the explicit push in this pipeline is necessary.

**Foundation Concept**

Docker evaluates a layer’s instruction and its inputs when checking for a cache hit. Installing dependencies before copying frequently changed application files lets a source-only change reuse the dependency layer.

**Real-World Connection**

A developer changes a Python request handler while leaving `requirements.txt` unchanged. The build can reuse the dependency layer, rebuild the layer containing the application code, and deploy the image tagged for that commit.

**Memory Hook**

Reuse layers during the build. Publish the new tag before deployment.

**30-Second Exam Takeaway**

For a Cloud Build pipeline that deploys by image tag, remove duplicate work and reuse a compatible Docker cache. Push the newly built image before the Cloud Run deploy step.

**Official References**

  * [**Best practices for speeding up builds**](https://docs.cloud.google.com/build/docs/optimize-builds/speeding-up-builds) — Describes pulling a prior image and using `--cache-from` in Cloud Build. 

  * [Deploying to Cloud Run using Cloud Build —](https://docs.cloud.google.com/build/docs/deploying-builds/deploy-cloud-run) Shows the build, push, and deploy sequence. 

  * [**Optimize cache usage in builds**](https://docs.docker.com/build/cache/optimize/) — Explains layer ordering, cache invalidation, and external caches.

</details>

---

### Exam 6 · Q69

You are adding automated tests for an application that publishes and consumes Pub/Sub messages. You need a repeatable test that runs the publisher and subscriber together and verifies that the subscriber processes messages with the same ordering key in publish order.

You want to keep the cost and setup effort low for frequent test runs. What should you do?

- A. Provision a dedicated Pub/Sub topic and an ordering-enabled subscription in Google Cloud for each tester.
- B. Use a mocking framework to return messages to the subscriber in the expected sequence.
- C. Configure a Pub/Sub subscription filter that matches the tester ID in each message’s attributes.
- D. Run the publisher and subscriber against the local Pub/Sub emulator with message ordering enabled.

<details><summary>Answer &amp; explanation</summary>

**Correct:** D. Run the publisher and subscriber against the local Pub/Sub emulator with message ordering enabled.

**Correct Answer**

D. Run the publisher and subscriber against the local Pub/Sub emulator with message ordering enabled.

**Exam Reasoning Explanation**

The test needs to exercise the publisher, broker, and subscriber together. The emulator supports ordered delivery, so the test can verify their interaction locally without provisioning hosted Pub/Sub resources for each tester.

**Key Exam Clues**

  * “runs the publisher and subscriber together” calls for testing the messaging interaction.

  * “messages with the same ordering key” defines which messages must retain their order.

  * “keep the cost and setup effort low” favors a local emulator for frequent runs.

**Why This Is Correct**

The Pub/Sub emulator supports message ordering and lets applications publish and subscribe through a local endpoint. <https://docs.cloud.google.com/pubsub/docs/emulator>

Point both clients at the emulator. Create a test topic and enable ordering on its subscription. Publish numbered messages sequentially with the same nonempty ordering key, then assert the sequence recorded after the subscriber processes them.

**Why the Other Options Are Not the Best Fit**

  * **A. Technically Possible but Not Best.** A hosted topic and ordered subscription can exercise real Pub/Sub delivery. Setting them up for each tester adds provisioning, cleanup, and potential usage charges.

  * **B. Different Use Case.** A mock can test how the subscriber handles a sequence supplied by the test. The mocked response determines the delivery order, so the test leaves the publisher-to-subscriber interaction unverified.

  * **C. Incorrect.** A subscription filter selects messages by attribute. Delivery order requires an ordering-enabled subscription and messages published with the same ordering key.

**Exam Trap**

Delivery order and processing completion order can differ. If the subscriber hands messages off to parallel workers, those workers can finish out of order. Assert the completed processing sequence when that is the behavior you need to verify.

**Foundation Concept**

Pub/Sub ordering applies per ordering key. In hosted Pub/Sub, messages for a given key must be published in the same region to receive the ordering guarantee.

**Real-World Connection**

An order-processing test can publish `Created`, `Paid`, and `Shipped` under one order ID. The test passes when the subscriber records those state transitions in that sequence.

**Memory Hook**

Same key, ordering enabled, assert the processed sequence.

**30-Second Exam Takeaway**

Use the Pub/Sub emulator for a low-cost integration test of ordered delivery. Enable subscription ordering, publish a known sequence with one ordering key, and check the order in which the subscriber processes it.

**Official References**

  * [**Testing apps locally with the emulator**](https://docs.cloud.google.com/pubsub/docs/emulator) — Documents local client setup and support for message ordering. 

  * [**Order messages**](https://docs.cloud.google.com/pubsub/docs/ordering) — Explains ordering keys, regional publishing requirements, and subscriber processing behavior. 

  * [**Filter messages from a subscription**](https://docs.cloud.google.com/pubsub/docs/subscription-message-filter) — Explains how subscription filters select messages based on attributes.

</details>

---

### Exam 6 · Q83

You are configuring a Cloud Build continuous integration pipeline. It builds an application from source, runs unit and integration tests in separate steps, and pushes the container image to Artifact Registry.

The pipeline uses this Dockerfile:
    
          1. FROM python:3.7-alpine
      2. COPY . /app
      3. WORKDIR /app
      4. RUN pip install -r requirements.txt
      5. CMD [ "gunicorn", "-w 4", "main:app" ]

Builds are taking longer than expected. Assume that the test steps are CPU-bound and can use multiple cores. The pipeline also frequently rebuilds with the same source files and Docker build inputs.

What should you do to decrease build time? (choose two)

- A. Configure Cloud Build to run on a VM with more vCPUs.
- B. Change the base image to `ubuntu:latest` and install Python 3.7 with a package manager.
- C. Run a self-managed container registry on a Compute Engine VM in your VPC and push the finished images to it.
- D. Pull a previously built image from Artifact Registry and use it with `--cache-from` in the Docker build step.
- E. Store the application source in Cloud Storage and use `gsutil` to download it during each build.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Configure Cloud Build to run on a VM with more vCPUs. **|** D. Pull a previously built image from Artifact Registry and use it with `--cache-from` in the Docker build step.

**Correct Answer**

A. Configure Cloud Build to run on a VM with more vCPUs.

D. Pull a previously built image from Artifact Registry and use it with `--cache-from` in the Docker build step.

**Exam Reasoning Explanation**

The pipeline spends time executing CPU-bound tests and rebuilding image layers it can sometimes reuse. More vCPUs can shorten the parallel test work. A Docker layer cache can skip repeated image-build steps when their inputs match a previous build.

**Key Exam Clues**

  * “CPU-bound and can use multiple cores” means the tests can benefit from a higher-vCPU worker.

  * “rebuilds with the same source files and Docker build inputs” makes layer reuse possible with the Dockerfile shown.

  * “pushes the container image to Artifact Registry” identifies where later builds can retrieve a prior image.

**Why This Is Correct**

Cloud Build supports higher-vCPU workers, which can shorten CPU-bound steps that use multiple cores. <https://docs.cloud.google.com/build/docs/optimize-builds/increase-vcpu-for-builds>

For the image build, pull an available prior image and pass it to `--cache-from`. Docker can reuse matching layers, including the `pip install` layer when the preceding layers and relevant inputs still match. The separate test steps still execute.

**Why the Other Options Are Not the Best Fit**

  * **B. Different Use Case.** The existing base image already includes Python 3.7. Switching to Ubuntu adds a Python installation step and addresses neither the CPU-bound tests nor layer reuse.

  * **C. Technically Possible but Not Best.** A self-managed registry adds infrastructure to operate. Artifact Registry already stores the images, and the build must import a cache to reuse their layers.

  * **E. Different Use Case.** Downloading source from Cloud Storage changes how Cloud Build receives its input. It leaves the test capacity and Docker layer cache unchanged.

**Exam Trap**

The Dockerfile runs `COPY . /app` **before** `pip install`. A change to a file included in that copy can invalidate the dependency layer even when `requirements.txt` is unchanged. The cache helps most on rebuilds with matching inputs.

**Foundation Concept**

Docker checks cache matches in instruction order. To preserve dependency caching across source-code changes, copy `requirements.txt` and install dependencies before copying the rest of the application.

**Real-World Connection**

A team reruns a previously successful release build for the same commit. The build can reuse layers from the published image while rerunning the unit and integration tests on a higher-vCPU worker.

**Memory Hook**

Add CPU for parallel work. Reuse layers when inputs match.

**30-Second Exam Takeaway**

Use more vCPUs for CPU-bound work that can run in parallel. Use `--cache-from` to reuse matching Docker layers, and check the Dockerfile order to see whether a source change also invalidates dependency installation.

**Official References**

  * [**Increase vCPU for builds**](https://docs.cloud.google.com/build/docs/optimize-builds/increase-vcpu-) — Explains how to select higher-vCPU Cloud Build workers. `for-builds`

  * [Best practices for speeding up builds ](https://docs.cloud.google.com/build/docs/optimize-builds/speeding-up-builds)— Shows how to pull a prior image from Artifact Registry and use it with 

  * [Docker build cache invalidation ](https://docs.docker.com/build/cache/invalidation/)— Explains how changes to copied files invalidate later Dockerfile steps.

</details>

---

### Exam 6 · Q95

A Cloud Build trigger tests changes pushed to the Git repository for your Node.js Cloud Run function. Each build deploys a uniquely named test function, invokes it to check the response, and then deletes it.

When the invocation test fails, Cloud Build skips the deletion step. You need cleanup to run even when the test fails, while still reporting the build as failed.

What should you do?

- A. Save the invocation status and response to a file in `/workspace` and exit the test step with code `0`. Delete the test function, then validate the saved result in a final step that fails the build if the test did not pass.
- B. Move the deletion step before the step that invokes the test function.
- C. Export the test outcome as an environment variable named `result` and exit the test step with code `0`. Delete the test function, then read `result` in the final step.
- D. Set `waitFor` on the deletion step to make the invocation test an explicit prerequisite.

<details><summary>Answer &amp; explanation</summary>

**Correct:** A. Save the invocation status and response to a file in `/workspace` and exit the test step with code `0`. Delete the test function, then validate the saved result in a final step that fails the build if the test did not pass.

**Correct Answer**

A. Save the invocation status and response to a file in `/workspace` and exit the test step with code `0`. Delete the test function, then validate the saved result in a final step that fails the build if the test did not pass.

**Exam Reasoning Explanation**

The build needs to preserve the test outcome and report it after cleanup. Save the outcome in the shared workspace, let the deletion step run, and use the final step to report success or failure.

**Key Exam Clues**

  * “uniquely named test function” identifies the temporary resource each build needs to remove.

  * “When the invocation test fails, Cloud Build skips the deletion step” points to the default behavior of sequential build steps.

  * “still reporting the build as failed” requires a final check of the saved test outcome.

**Why This Is Correct**

Cloud Build mounts `/workspace` in each build step, allowing a later step to read a result file written by an earlier one. <https://docs.cloud.google.com/build/docs/configuring-builds/pass-data-between-steps>

Capture both the invocation status and response, then return `0` after saving them so the deletion step can run. After cleanup, the final step exits with a nonzero code if the invocation failed, the response was unexpected, or the result file is missing.

**Why the Other Options Are Not the Best Fit**

  * **B. Violates Requirement.** Deleting the function first removes the endpoint the test needs to invoke.

  * **C. Incorrect.** Each build step runs in its own container. An environment variable exported inside the test step is unavailable to the final step.

  * **D. Incorrect.** `waitFor` specifies build dependencies. Making the test an explicit prerequisite still leaves cleanup dependent on the test step’s success.

**Exam Trap**

Returning `0` from the invocation step lets the build proceed to cleanup. The final validation step must still turn a saved test failure into a failed build.

**Foundation Concept**

Cloud Build steps have isolated process environments. Files in the shared `/workspace` volume persist across steps in the same build, making it suitable for passing test outcomes.

**Real-World Connection**

A test function returns an incorrect response during a commit build. The pipeline saves the response, deletes the temporary function, and marks the build failed during final validation.

**Memory Hook**

Save the result. Clean up. Then report the failure.

**30-Second Exam Takeaway**

When a test failure would skip Cloud Build cleanup, save the result in `/workspace` and let the test step exit successfully. Delete the temporary resource, then validate the saved result and set the final build status.

**Official References**

  * [**Passing data between build steps**](https://docs.cloud.google.com/build/docs/configuring-builds/pass-data-between-steps) — Explains container isolation and how `/workspace` preserves files across steps. 

  * [**Configuring the order of build steps**](https://docs.cloud.google.com/build/docs/configuring-builds/configure-build-step-order) — Describes `waitFor` and how sequential steps depend on earlier steps completing successfully. 

  * [**View build results**](https://docs.cloud.google.com/build/docs/view-build-results) — Explains how step failures affect the overall Cloud Build status.

</details>

---
