# Strata presenter notes

Suggested presentation: 9–11 minutes, plus questions. File paths below are relative to the sample kit. The sample is a proposed operating model, not a production rollout.

## Slide 1 — Strata application onboarding

Time: 45–60 seconds

SAY
“Today I am proposing how an application team will onboard to Strata and how we will divide delivery responsibilities. The application team owns its code, packaging instructions and runtime requirements. Strata owns the reusable delivery capability and the approved access to environments. We will use orders-service as a concrete example throughout.”

WHAT WE ARE DOING
We are agreeing on a supported path from an application repository to a running application. We are not asking each team to build its own delivery platform. This is a proposed model, not a claim that all integrations already exist.

POINT OUT
The sample uses Python for simplicity. buildspec.yml illustrates AWS CodeBuild syntax, which does not imply the destination cluster runs in AWS. strata.yaml is our proposed onboarding interface.

TRANSITION
“First, let us look at exactly what the application team checks into its repository.”

## Slide 2 — Application team repository

Time: 2 minutes

SAY
“The app team provides the source and tests, then a Dockerfile that explains how to package the service. The buildspec is deliberately small. It invokes a shared Strata pipeline instead of copying all build and scanning stages into every application. strata.yaml declares who owns the service and which deployment pattern and environments it requests.”

SHOW THE FILES
1. app-team/orders-service/Dockerfile: Strata supplies BASE_IMAGE. The app copies its code, runs as UID 10001 and listens on port 8080. The local demo base tag must become an approved immutable reference in the real pipeline.
2. buildspec.yml: One shared command, strata-ci run --contract strata.yaml. The runner image supplies the command. The sample implementation runs tests only and marks its result non-deployable.
3. strata.yaml: orders-team owns the app. It requests web-service chart version 1.0.0 and declares paths to its configuration. It cannot grant itself production access.
4. deploy/values.yaml: Common port, probes, resources and secret reference.
5. deploy/environments/dev.yaml and prod.yaml: Dev uses one replica. Prod uses two and different example resource settings. Neither selects a different image by itself.

EXPLAIN
The Dockerfile packages the app. buildspec invokes CI. strata.yaml requests onboarding. Helm values configure the running app. Environment overlays contain only the differences. Secret values never belong in these files.

TRANSITION
“Those files are inputs. The next slide shows the reusable implementation that Strata maintains.”

## Slide 3 — Strata team responsibilities

Time: 90 seconds

SAY
“Strata publishes versioned pipeline templates and deployment patterns. For a supported web service, the team supplies values and the centrally maintained chart generates the Kubernetes Deployment and Service. We also register the application and bind it to approved namespaces, identities and artifact access.”

SHOW THE FILES
Open strata-team/charts/web-service/templates/deployment.yaml. Point to non-root execution, probes and resource settings. These are maintained once in the template, while app teams supply the permitted values. Then open strata-team/onboarding/orders-service-binding.yaml to show the approved dev, test and prod destinations. This binding is Strata-owned.

IMPORTANT BOUNDARY
The sample chart does not create namespaces, cloud identities or secret-store integrations. Those remain platform onboarding responsibilities. The sample binding illustrates a proposed registration record, not a live controller API.

SECURITY QUESTION
An app can edit its buildspec. Therefore the thin wrapper is not sufficient enforcement. Strata-controlled release authorization must independently verify required tests, scans and approvals before a release can reach production.

TRANSITION
“Now we can separate the work we do once at onboarding from the work that happens for every release.”

## Slide 4 — Onboarding and delivery architecture

Time: 90 seconds

SAY
“The top row is initial registration. The app team declares its requirements, Strata validates them, and the platform creates the approved delivery bindings. The bottom row repeats for each release: a code change runs through the shared pipeline, the pipeline publishes an image, and release automation proposes the deployment change in Git. After the required checks and approvals, GitOps reconciles that change.”

TRACE THE ARTIFACT
A source revision becomes an image digest. Deployment Git combines that digest with the approved chart version and application configuration. Promotion reuses the tested artifact. We do not rebuild the same source separately for production.

SHOW
Open deployment-git/orders-service/release.demo.yaml. Explain that its all-zero digest and invalid registry are intentional presentation placeholders. The real pipeline writes the verified registry digest. The separate deployment-git README explains the required immutable configuration reference.

OWNERSHIP
CI builds and proposes changes. GitOps applies approved deployment state. Application teams validate behavior. Strata operates the delivery mechanism. Existing enterprise teams may own the registry or secret store, with Strata integrating those services.

TRANSITION
“The next slide makes the initial onboarding sequence explicit.”

## Slide 5 — Application onboarding flow

Time: 90 seconds

SAY WHILE FOLLOWING THE NUMBERED FLOW
“Step 1: the app team prepares the code, tests and Dockerfile. Step 2: it declares runtime requirements and ownership. Step 3: Strata validates the supported pattern, policy and environment authorization. Step 4: Strata binds the namespace, identity and delivery access. Step 5: the shared delivery path performs the first deployment to development. Step 6: both teams confirm application health, logs and support ownership.”

GATES
If validation fails, the request returns for correction. Registration does not mean the app is healthy. The first deployment must demonstrate successful probes and the required operational signals. Production promotion remains a later approved action.

OPTIONAL DEMO
From app-team/orders-service, run: python3 ../../strata-team/pipelines/strata-ci run --contract strata.yaml
Show out/release-candidate.json. It records passed tests and explicitly says imageBuilt=false, securityScan=not-run and deployable=false. Say: “This offline demo proves the entry-point relationship. The qualified production runner must perform the remaining gates.”

TRANSITION
“Finally, here is where the repositories and runtime services sit in that flow.”

## Slide 6 — Repositories and deployment architecture

Time: 2 minutes

SAY
“The application repository contains app-specific inputs. It references the Strata shared pipeline. The pipeline builds and publishes an image to the registry and proposes a change in deployment Git. Deployment Git references the versioned Strata chart. GitOps applies the approved configuration into the app's authorized namespace. Nodes pull the image, while the approved secret integration supplies secret values through scoped access.”

SHOW THE COMPOSITION
Run the helm template command in the sample README. It combines the shared chart, common app values, the dev overlay and the release image values. Point to the output image digest, replicas, APP_ENV, probes and non-root security context. Render prod to show the changed replicas and resources. No command in this rehearsal applies anything to a cluster.

CLARIFY THE ARROWS
The registry arrow represents image delivery through node-initiated pulls. The secret arrow represents authorized values reaching the application. The GitOps arrow represents reconciliation of approved configuration, not a CI push to the Kubernetes API.

CLOSE
“My recommendation is to qualify one supported web-service pattern and onboard one application using these contracts. We need to confirm the CI and GitOps products, enterprise registry and secret services, release approval owners and required evidence. App teams should be able to focus on their service while Strata maintains the shared delivery path.”

IF ASKED ABOUT ROLLBACK
Restore the previous approved image and configuration through a deployment Git change. Check database and data compatibility separately. A Git revert does not restore persistent data.

## Quick answers for discussion

- **Why separate buildspec and strata.yaml?** Buildspec is the CI entry point. strata.yaml is a proposed platform request that can remain stable if CI changes.
- **Who owns Dockerfile changes?** The application team, within the approved base-image and packaging requirements.
- **Why separate deployment Git?** It records exactly which reviewed artifact and configuration each environment should run.
- **Do app teams edit the shared chart?** They submit values. Shared-template changes follow Strata review and release versioning.
- **Does CodeBuild mean AWS-only?** No. It is the sample build service. Target-cloud access and registry connectivity still require qualification.
- **Is this ready for production?** No. The sample makes the interfaces concrete. Real publishing, scanning, release authorization, identities and GitOps integration remain platform implementation work.
