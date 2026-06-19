# GitHub Landing Zone

> A reference for migrating ~100 polyglot services from Jenkins shared Groovy pipelines to GitHub Actions at scale, with shared workflows, dependency orchestration, and built-in guardrails.

---

## Table of Contents

1. [Organization Structure](#1-organization-structure)
2. [Repository Overview](#2-repository-overview)
3. [Shared Actions Repository](#3-shared-actions-repository)
   - [Composite Actions (Per Language)](#31-composite-actions-per-language)
   - [Reusable Pipeline Workflows](#32-reusable-pipeline-workflows)
4. [Cross-Service Dependency Orchestration](#4-cross-service-dependency-orchestration)
   - [Pattern A — Repository Dispatch](#pattern-a--repository-dispatch-event-driven-chaining)
   - [Pattern B — Central Orchestrator](#pattern-b--central-orchestrator-workflow-recommended)
   - [Pattern C — Environment Protection Rules](#pattern-c--environment-protection-rules)
5. [Guardrails](#5-guardrails)
   - [Tagging Standards Enforcement](#51-tagging-standards-enforcement)
   - [Security Scanning](#52-security-scanning)
   - [Branch and Environment Protection](#53-branch-and-environment-protection)
6. [Service Repository Setup](#6-service-repository-setup)
7. [Runner Infrastructure](#7-runner-infrastructure)
8. [Secrets Management](#8-secrets-management)
9. [Migration Execution Plan](#9-migration-execution-plan)
10. [Operational Principles](#10-operational-principles)
11. [Reference: Jenkins → Actions Mapping](#11-reference-jenkins--actions-mapping)

---

## 1. Organization Structure

```
github.com/your-org/
├── shared-actions/          # Central composite actions + reusable workflows
├── deployments/             # Cross-service dependency orchestrator
├── service-java-example/    # Example Java service
├── service-ruby-example/    # Example Ruby service
├── service-node-example/    # Example Node.js service
├── service-python-example/  # Example Python service
├── service-scala-example/   # Example Scala service
├── service-elixir-example/  # Example Elixir service
├── service-rust-example/    # Example Rust service
└── ... (remaining ~93 services)
```

**Two special repositories power everything:**

| Repository | Purpose |
|---|---|
| `shared-actions` | Hosts all reusable composite actions and pipeline workflow templates — the equivalent of Jenkins shared libraries |
| `deployments` | Central orchestrator for cross-service deploy sequencing — the equivalent of Jenkins pipeline stages with `depends_on` |

---

## 2. Repository Overview

### `shared-actions`

This is the heart of the migration. Every service repo calls into `shared-actions` rather than defining its own build and deploy logic. The platform team owns this repo; service teams only configure inputs.

```
shared-actions/
├── .github/
│   └── workflows/
│       ├── reusable-java-pipeline.yml
│       ├── reusable-scala-pipeline.yml
│       ├── reusable-ruby-pipeline.yml
│       ├── reusable-python-pipeline.yml
│       ├── reusable-node-pipeline.yml
│       ├── reusable-elixir-pipeline.yml
│       └── reusable-rust-pipeline.yml
└── actions/
    ├── build-java/
    │   └── action.yml
    ├── build-scala/
    │   └── action.yml
    ├── build-ruby/
    │   └── action.yml
    ├── build-python/
    │   └── action.yml
    ├── build-node/
    │   └── action.yml
    ├── build-elixir/
    │   └── action.yml
    ├── build-rust/
    │   └── action.yml
    ├── deploy-service/
    │   └── action.yml
    ├── security-scan/
    │   └── action.yml
    ├── enforce-tags/
    │   └── action.yml
    └── trigger-downstream/
        └── action.yml
```

### `deployments`

```
deployments/
└── .github/
    └── workflows/
        ├── deploy-stack-a.yml      # Dependency chain: auth → api → frontend
        ├── deploy-stack-b.yml      # Dependency chain: config → workers
        └── deploy-all.yml          # Full environment orchestration
```

---

## 3. Shared Actions Repository

### 3.1 Composite Actions (Per Language)

Composite actions are the atomic building blocks — the equivalent of individual functions in your Jenkins shared Groovy library. Each one encapsulates the full build and test logic for a given language/ecosystem.

#### Example: `actions/build-java/action.yml`

```yaml
name: 'Build Java Service'
description: 'Compile, test, and package a Java/Maven or Gradle project'

inputs:
  java-version:
    description: 'Java version to use'
    required: false
    default: '21'
  build-tool:
    description: 'maven or gradle'
    required: false
    default: 'maven'
  working-directory:
    description: 'Path to the project root'
    required: false
    default: '.'

outputs:
  artifact-path:
    description: 'Path to the built artifact'
    value: ${{ steps.build.outputs.artifact-path }}

runs:
  using: composite
  steps:
    - name: Set up JDK
      uses: actions/setup-java@v4
      with:
        java-version: ${{ inputs.java-version }}
        distribution: temurin
        cache: ${{ inputs.build-tool }}

    - name: Build with Maven
      if: inputs.build-tool == 'maven'
      id: build
      shell: bash
      working-directory: ${{ inputs.working-directory }}
      run: |
        mvn --batch-mode clean package -DskipTests=false
        echo "artifact-path=$(find target -name '*.jar' | head -1)" >> $GITHUB_OUTPUT

    - name: Build with Gradle
      if: inputs.build-tool == 'gradle'
      id: build-gradle
      shell: bash
      working-directory: ${{ inputs.working-directory }}
      run: |
        ./gradlew build
        echo "artifact-path=$(find build/libs -name '*.jar' | head -1)" >> $GITHUB_OUTPUT
```

#### Example: `actions/build-node/action.yml`

```yaml
name: 'Build Node.js Service'
description: 'Install, lint, test, and build a Node.js project'

inputs:
  node-version:
    description: 'Node.js version'
    required: false
    default: '20'
  package-manager:
    description: 'npm, yarn, or pnpm'
    required: false
    default: 'npm'
  working-directory:
    required: false
    default: '.'

runs:
  using: composite
  steps:
    - name: Setup Node.js
      uses: actions/setup-node@v4
      with:
        node-version: ${{ inputs.node-version }}
        cache: ${{ inputs.package-manager }}

    - name: Install dependencies
      shell: bash
      working-directory: ${{ inputs.working-directory }}
      run: |
        case "${{ inputs.package-manager }}" in
          yarn) yarn install --frozen-lockfile ;;
          pnpm) pnpm install --frozen-lockfile ;;
          *)    npm ci ;;
        esac

    - name: Lint
      shell: bash
      working-directory: ${{ inputs.working-directory }}
      run: ${{ inputs.package-manager }} run lint --if-present

    - name: Test
      shell: bash
      working-directory: ${{ inputs.working-directory }}
      run: ${{ inputs.package-manager }} test

    - name: Build
      shell: bash
      working-directory: ${{ inputs.working-directory }}
      run: ${{ inputs.package-manager }} run build --if-present
```

> **Pattern is the same for all other languages.** Each action in `actions/build-<language>/` follows this structure: set up runtime → install deps → lint → test → build → emit output. See the per-language files for Ruby (Bundler/RSpec), Python (pip/uv/pytest), Scala (sbt/Mill), Elixir (mix), and Rust (cargo).

#### Example: `actions/deploy-service/action.yml`

```yaml
name: 'Deploy Service'
description: 'Shared deploy logic — wraps your deployment tool (Helm, kubectl, custom)'

inputs:
  service-name:
    required: true
  environment:
    description: 'staging or production'
    required: true
  artifact-path:
    required: false
    default: ''
  image-tag:
    required: false
    default: ${{ github.sha }}
  kubeconfig:
    description: 'Base64-encoded kubeconfig (pass as secret)'
    required: false

runs:
  using: composite
  steps:
    - name: Authenticate to cluster
      shell: bash
      run: |
        echo "${{ inputs.kubeconfig }}" | base64 -d > /tmp/kubeconfig
        export KUBECONFIG=/tmp/kubeconfig

    - name: Deploy via Helm
      shell: bash
      run: |
        helm upgrade --install ${{ inputs.service-name }} ./chart \
          --namespace ${{ inputs.environment }} \
          --set image.tag=${{ inputs.image-tag }} \
          --wait --timeout 5m
```

#### Example: `actions/enforce-tags/action.yml`

```yaml
name: 'Enforce Tag Standards'
description: 'Fails the workflow if a tag does not match the required semver pattern'

inputs:
  tag-pattern:
    description: 'Regex pattern tags must match'
    required: false
    default: '^v[0-9]+\.[0-9]+\.[0-9]+$'
  enforce-on:
    description: 'always, tag-only (default), or never'
    required: false
    default: 'tag-only'

runs:
  using: composite
  steps:
    - name: Validate tag format
      shell: bash
      run: |
        if [[ "${{ inputs.enforce-on }}" == "never" ]]; then
          echo "Tag enforcement disabled — skipping."
          exit 0
        fi

        if [[ "${{ github.ref_type }}" != "tag" && "${{ inputs.enforce-on }}" == "tag-only" ]]; then
          echo "Not a tag push — skipping tag validation."
          exit 0
        fi

        TAG="${{ github.ref_name }}"
        PATTERN="${{ inputs.tag-pattern }}"

        if ! [[ "$TAG" =~ $PATTERN ]]; then
          echo "❌ Tag '$TAG' does not match required pattern: $PATTERN"
          echo "   Valid examples: v1.0.0, v2.3.14"
          exit 1
        fi

        echo "✅ Tag '$TAG' is valid."
```

#### Example: `actions/trigger-downstream/action.yml`

```yaml
name: 'Trigger Downstream Service'
description: 'Fires a repository_dispatch event to trigger a downstream deploy'

inputs:
  downstream-repo:
    description: 'org/repo-name of the downstream service'
    required: true
  event-type:
    description: 'The repository_dispatch event type to fire'
    required: false
    default: 'upstream-deploy-complete'
  github-token:
    description: 'PAT or app token with repo dispatch permissions'
    required: true
  payload:
    description: 'Optional JSON payload string'
    required: false
    default: '{}'

runs:
  using: composite
  steps:
    - name: Dispatch event to downstream
      shell: bash
      run: |
        curl -s -X POST \
          -H "Authorization: token ${{ inputs.github-token }}" \
          -H "Accept: application/vnd.github.v3+json" \
          https://api.github.com/repos/${{ inputs.downstream-repo }}/dispatches \
          -d "{\"event_type\": \"${{ inputs.event-type }}\", \"client_payload\": ${{ inputs.payload }}}"
        echo "✅ Dispatched '${{ inputs.event-type }}' to ${{ inputs.downstream-repo }}"
```

---

### 3.2 Reusable Pipeline Workflows

Reusable workflows are the full pipeline templates — equivalent to a Jenkins `Jenkinsfile` that imports your shared library. They are defined in `.github/workflows/` with `workflow_call` triggers and called by service repos.

#### Example: `.github/workflows/reusable-java-pipeline.yml`

```yaml
name: Reusable Java Pipeline

on:
  workflow_call:
    inputs:
      service-name:
        required: true
        type: string
      java-version:
        required: false
        type: string
        default: '21'
      build-tool:
        required: false
        type: string
        default: 'maven'
      deploy-env:
        required: false
        type: string
        default: 'staging'
      skip-deploy:
        required: false
        type: boolean
        default: false
    secrets:
      KUBECONFIG:
        required: false
      ORG_DISPATCH_TOKEN:
        required: false

jobs:
  validate-tag:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: your-org/shared-actions/actions/enforce-tags@v1

  security:
    runs-on: ubuntu-latest
    needs: validate-tag
    permissions:
      security-events: write
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: your-org/shared-actions/actions/security-scan@v1
        with:
          language: java
          fail-on-high: true

  build:
    runs-on: ubuntu-latest
    needs: security
    outputs:
      artifact-path: ${{ steps.build-step.outputs.artifact-path }}
    steps:
      - uses: actions/checkout@v4
      - id: build-step
        uses: your-org/shared-actions/actions/build-java@v1
        with:
          java-version: ${{ inputs.java-version }}
          build-tool: ${{ inputs.build-tool }}

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: ${{ inputs.service-name }}-artifact
          path: ${{ steps.build-step.outputs.artifact-path }}

  deploy:
    runs-on: ubuntu-latest
    needs: build
    if: ${{ !inputs.skip-deploy && (github.ref == 'refs/heads/main' || github.ref_type == 'tag') }}
    environment: ${{ inputs.deploy-env }}
    steps:
      - uses: actions/checkout@v4
      - name: Download artifact
        uses: actions/download-artifact@v4
        with:
          name: ${{ inputs.service-name }}-artifact

      - uses: your-org/shared-actions/actions/deploy-service@v1
        with:
          service-name: ${{ inputs.service-name }}
          environment: ${{ inputs.deploy-env }}
          kubeconfig: ${{ secrets.KUBECONFIG }}
```

> The same pattern applies for `reusable-ruby-pipeline.yml`, `reusable-node-pipeline.yml`, etc. — each calls the appropriate language-specific `build-<lang>` composite action but shares the same `validate-tag`, `security`, and `deploy` job structure.

---

## 4. Cross-Service Dependency Orchestration

This is the most critical difference from Jenkins. GitHub Actions has no native multi-repo `depends_on`, so dependencies are modeled using one of three patterns.

### Pattern A — Repository Dispatch (Event-Driven Chaining)

Best for: loosely coupled services where the upstream doesn't need to wait for downstream completion.

Service A fires an event when its deploy completes. Service B listens and starts automatically.

**In Service A's workflow (after deploy job):**
```yaml
- name: Notify downstream
  uses: your-org/shared-actions/actions/trigger-downstream@v1
  with:
    downstream-repo: your-org/service-b
    github-token: ${{ secrets.ORG_DISPATCH_TOKEN }}
```

**In Service B's workflow:**
```yaml
on:
  repository_dispatch:
    types: [upstream-deploy-complete]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Deploy Service B
        run: echo "Deploying because ${{ github.event.client_payload.upstream }} finished"
```

---

### Pattern B — Central Orchestrator Workflow *(Recommended)*

Best for: known, stable dependency graphs — e.g., auth must deploy before API, API before frontend. This mirrors Jenkins pipeline stages most closely and gives a single pane of glass for deployment sequencing.

**`deployments/.github/workflows/deploy-stack-a.yml`:**

```yaml
name: Deploy Stack A (auth → api → frontend)

on:
  workflow_dispatch:
    inputs:
      environment:
        description: 'Target environment'
        required: true
        default: 'staging'
        type: choice
        options: [staging, production]

jobs:
  deploy-auth:
    uses: your-org/auth-service/.github/workflows/deploy.yml@main
    with:
      environment: ${{ inputs.environment }}
    secrets: inherit

  deploy-api:
    needs: deploy-auth
    uses: your-org/api-service/.github/workflows/deploy.yml@main
    with:
      environment: ${{ inputs.environment }}
    secrets: inherit

  deploy-frontend:
    needs: deploy-api
    uses: your-org/frontend-service/.github/workflows/deploy.yml@main
    with:
      environment: ${{ inputs.environment }}
    secrets: inherit
```

**Key advantages of this pattern:**
- `needs:` enforces strict sequential ordering
- A single workflow run shows every service's status in one view
- Rollback is a single re-run from the orchestrator
- Easy to add parallelism where services are independent (`needs: [deploy-auth, deploy-config]`)

---

### Pattern C — Environment Protection Rules

Best for: adding human approval gates between stages without writing orchestration code.

In GitHub → Settings → Environments, configure each environment with:
- **Required reviewers**: The deploy-to-production environment requires approval from the `platform-team` group
- **Wait timer**: Enforce a delay between staging and production deploys
- **Deployment branches**: Only allow deploys from `main` or tag patterns

These rules fire automatically when any workflow job targets a named environment, enforcing sequential human gates without additional code.

---

## 5. Guardrails

### 5.1 Tagging Standards Enforcement

Every reusable pipeline calls `enforce-tags` as its first job (see [Section 3.1](#31-composite-actions-per-language)). This ensures no deployment can proceed from a malformed tag.

**Default pattern:** `^v[0-9]+\.[0-9]+\.[0-9]+$` (strict semver with `v` prefix — e.g., `v1.4.2`)

To customize per-service:
```yaml
# In service repo's .github/workflows/ci.yml
jobs:
  pipeline:
    uses: your-org/shared-actions/.github/workflows/reusable-java-pipeline.yml@v1
    with:
      service-name: my-service
      # tag-pattern input overrides default if the reusable workflow exposes it
```

---

### 5.2 Security Scanning

Security scanning is embedded in every reusable pipeline as a mandatory `security` job that runs before `build`. It cannot be skipped by service teams.

#### `actions/security-scan/action.yml`

```yaml
name: 'Security Scan'
description: 'Runs SAST, SCA, container scanning, and secrets detection'

inputs:
  language:
    required: true
  fail-on-high:
    required: false
    default: 'true'

runs:
  using: composite
  steps:
    # SAST via CodeQL (supports Java, Scala, Ruby, Python, JS, Go)
    - name: Initialize CodeQL
      uses: github/codeql-action/init@v3
      with:
        languages: ${{ inputs.language }}

    - name: Perform CodeQL Analysis
      uses: github/codeql-action/analyze@v3
      with:
        fail-on: ${{ inputs.fail-on-high == 'true' && 'high' || 'critical' }}

    # Dependency/SCA review on PRs
    - name: Dependency Review
      if: github.event_name == 'pull_request'
      uses: actions/dependency-review-action@v4
      with:
        fail-on-severity: high

    # Secrets detection
    - name: Detect Secrets (TruffleHog)
      uses: trufflesecurity/trufflehog@main
      with:
        path: ./
        base: ${{ github.event.repository.default_branch }}
        head: HEAD
        extra_args: --only-verified
```

**Container scanning** (add to the `deploy` job after image build):
```yaml
- name: Scan container image
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: your-registry/${{ inputs.service-name }}:${{ github.sha }}
    format: sarif
    output: trivy-results.sarif
    severity: HIGH,CRITICAL
    exit-code: 1

- name: Upload Trivy results to Security tab
  uses: github/codeql-action/upload-sarif@v3
  with:
    sarif_file: trivy-results.sarif
```

**Summary of tools by concern:**

| Concern | Tool | Trigger |
|---|---|---|
| SAST | CodeQL | Every push + PR |
| SCA / Dependency vulns | `dependency-review-action` + Dependabot | PR + scheduled |
| Container image vulns | Trivy or Grype | Pre-push, pre-deploy |
| Secrets detection | TruffleHog | Every push + PR |

---

### 5.3 Branch and Environment Protection

**In `shared-actions` itself:**
- Add a `CODEOWNERS` file so all pipeline template changes require review from the platform team
- Pin all internal action references to versions (`@v1`, not `@main`) to prevent accidental drift

```
# shared-actions/CODEOWNERS
/.github/workflows/    @your-org/platform-team
/actions/              @your-org/platform-team
```

**In service repos:**
- Require PRs and status checks on `main`
- Require the reusable pipeline workflow to pass before merge
- Disallow force-pushes to `main` and release branches

**In GitHub Environments:**
- `staging`: auto-deploy from `main`, no approval required
- `production`: require approval from `platform-team`, restrict to tag refs matching `v*.*.*`

---

## 6. Service Repository Setup

Each of the ~100 service repositories needs only a single, minimal workflow file. The platform team can generate these with a scaffolding script during migration.

#### Java service: `.github/workflows/ci.yml`

```yaml
name: CI/CD

on:
  push:
    branches: [main]
    tags: ['v*']
  pull_request:
    branches: [main]

jobs:
  pipeline:
    uses: your-org/shared-actions/.github/workflows/reusable-java-pipeline.yml@v1
    with:
      service-name: my-java-service
      java-version: '21'
      build-tool: maven
      deploy-env: staging
    secrets: inherit
```

#### Ruby service: `.github/workflows/ci.yml`

```yaml
name: CI/CD

on:
  push:
    branches: [main]
    tags: ['v*']
  pull_request:
    branches: [main]

jobs:
  pipeline:
    uses: your-org/shared-actions/.github/workflows/reusable-ruby-pipeline.yml@v1
    with:
      service-name: my-ruby-service
      ruby-version: '3.3'
      deploy-env: staging
    secrets: inherit
```

> **Each service repo's only job is to specify `with:` inputs.** All logic lives in `shared-actions`.

#### Scaffolding script (run during migration)

```bash
#!/usr/bin/env bash
# scaffold-actions.sh — generates .github/workflows/ci.yml for a service repo
# Usage: ./scaffold-actions.sh <repo-name> <language> [deploy-env]

REPO=$1
LANG=$2
ENV=${3:-staging}

mkdir -p "$REPO/.github/workflows"
cat > "$REPO/.github/workflows/ci.yml" <<EOF
name: CI/CD

on:
  push:
    branches: [main]
    tags: ['v*']
  pull_request:
    branches: [main]

jobs:
  pipeline:
    uses: your-org/shared-actions/.github/workflows/reusable-${LANG}-pipeline.yml@v1
    with:
      service-name: ${REPO}
      deploy-env: ${ENV}
    secrets: inherit
EOF

echo "✅ Scaffolded $REPO/.github/workflows/ci.yml"
```

---

## 7. Runner Infrastructure

At 100 services, GitHub-hosted runners may create cost and latency issues. Self-hosted runners give you control over compute, caching, and network access (particularly for deploy jobs that reach internal infrastructure).

**Recommended setup:**

| Runner Group | Purpose | Access |
|---|---|---|
| `build-runners` | CI builds, tests, scans | No production credentials |
| `deploy-runners` | Deploy jobs only | Production kubeconfig, cloud credentials |
| `arm-runners` | Optional: multi-arch builds | Isolated |

**Actions Runner Controller (ARC)** on Kubernetes is recommended for autoscaling:

```yaml
# In your reusable pipelines, target runner groups explicitly:
jobs:
  build:
    runs-on:
      group: build-runners  # org-level runner group
  deploy:
    runs-on:
      group: deploy-runners
    environment: production
```

Key ARC benefits:
- Scale to zero between builds (cost control)
- Ephemeral runners per job (security isolation)
- Runner groups per environment enforce credential separation

---

## 8. Secrets Management

**Principle: the narrowest possible scope for every secret.**

| Secret Type | Storage Location | Scope |
|---|---|---|
| Build credentials (registries, npm, etc.) | Org-level secrets | All repos |
| Staging deploy credentials | Org-level secrets | Repos with `staging` environment |
| Production deploy credentials | GitHub Environment secrets (`production`) | Requires approval + tag ref |
| Cross-repo dispatch token | Org-level secret (`ORG_DISPATCH_TOKEN`) | Repos that trigger downstreams |

**Rotating secrets:** Use a dedicated secrets management system (HashiCorp Vault, AWS Secrets Manager, GCP Secret Manager) as the source of truth. Sync to GitHub via a scheduled workflow or Vault's GitHub Actions integration, rather than updating 100 repos manually.

---

## 9. Migration Execution Plan

### Phase 1 — Foundation (Weeks 1–3)

- [ ] Create `shared-actions` repository with CODEOWNERS
- [ ] Build composite actions for all 7 languages (`build-java`, `build-ruby`, etc.)
- [ ] Build `deploy-service`, `enforce-tags`, `security-scan`, `trigger-downstream` actions
- [ ] Build reusable pipeline workflows for all 7 languages
- [ ] Cut `v1.0.0` release of `shared-actions`
- [ ] Migrate 5 pilot services (at least one per major language), run in parallel with Jenkins

### Phase 2 — Dependency Mapping (Weeks 3–5)

- [ ] Audit and document all inter-service deploy dependencies
- [ ] Create `deployments` repository
- [ ] Encode dependency graph as orchestrator workflows using `needs:`
- [ ] Test all dependency chains in staging environment

### Phase 3 — Guardrails (Weeks 4–6, overlapping with Phase 2)

- [ ] Enable CodeQL across pilot repos
- [ ] Enable Dependabot on all repos (open PRs for outdated deps)
- [ ] Configure `dependency-review-action` on all repos
- [ ] Set up TruffleHog / Gitleaks on all repos
- [ ] Lock `production` environments to tag refs + required reviewers
- [ ] Set up Trivy container scanning in deploy jobs

### Phase 4 — Bulk Migration (Weeks 5–12)

- [ ] Run `scaffold-actions.sh` to generate CI workflows for remaining ~95 repos
- [ ] Run Jenkins and GitHub Actions in parallel per service until green
- [ ] Disable Jenkins pipeline per service once Actions coverage is verified for 2+ release cycles
- [ ] Decommission Jenkins entirely once all 100 services are migrated

---

## 10. Operational Principles

### Version Pinning

Always reference shared actions by a version tag in production contexts, never by a mutable ref:

```yaml
# ✅ Correct — pinned to a release
uses: your-org/shared-actions/actions/build-java@v1

# ❌ Wrong — mutable, can change under you
uses: your-org/shared-actions/actions/build-java@main
```

Use `release-please` or a similar tool to automate versioning and changelogs for `shared-actions`.

### Caching Strategy

Add caching to all composite build actions to reduce run times at scale:

```yaml
# Already handled by setup-java/setup-node/etc. with the cache: input
# For custom cache needs:
- uses: actions/cache@v4
  with:
    path: ~/.m2/repository
    key: ${{ runner.os }}-maven-${{ hashFiles('**/pom.xml') }}
    restore-keys: ${{ runner.os }}-maven-
```

### Observability

GitHub's built-in audit log tracks workflow runs, but for cross-service deployment visibility, push workflow events to your existing observability stack:

```yaml
# Add to the end of deploy jobs in reusable pipelines
- name: Emit deploy event
  if: always()
  run: |
    curl -X POST https://your-observability-endpoint/deploys \
      -H "Content-Type: application/json" \
      -d "{
        \"service\": \"${{ inputs.service-name }}\",
        \"env\": \"${{ inputs.deploy-env }}\",
        \"status\": \"${{ job.status }}\",
        \"sha\": \"${{ github.sha }}\",
        \"actor\": \"${{ github.actor }}\"
      }"
```

### Artifact and Log Retention

Set org-wide defaults to control storage costs:

```yaml
# In each reusable pipeline's upload-artifact steps
- uses: actions/upload-artifact@v4
  with:
    name: ${{ inputs.service-name }}-artifact
    path: ...
    retention-days: 30  # Don't keep indefinitely
```

Configure log retention in GitHub org settings: **Settings → Actions → Artifact and log retention**.

---

## 11. Reference: Jenkins → Actions Mapping

| Jenkins Concept | GitHub Actions Equivalent |
|---|---|
| `Jenkinsfile` | `.github/workflows/ci.yml` in service repo |
| Shared Groovy Library | `shared-actions` composite actions + reusable workflows |
| `def buildJava()` (shared function) | `actions/build-java/action.yml` (composite action) |
| Full pipeline template in shared lib | `.github/workflows/reusable-java-pipeline.yml` |
| `pipeline { stages { ... } }` | `jobs:` with `needs:` for ordering |
| `depends_on` across pipelines | `needs:` in orchestrator repo OR `repository_dispatch` |
| Jenkins credentials store | GitHub org-level secrets + Environment secrets |
| Jenkins agents / node labels | Self-hosted runner groups |
| Jenkins Blue Ocean / dashboard | `deployments` orchestrator repo workflow runs |
| Multibranch pipeline | `on: push/pull_request` triggers in reusable workflow |
| Shared library versioning | `shared-actions` releases (`@v1`, `@v2`) |
| Jenkins environment promotion | GitHub Environments with protection rules |
| Post-build notifications | Composite action calling your webhook/Slack/PD |

---

## Further Reading

- [GitHub Actions: Reusing Workflows](https://docs.github.com/en/actions/sharing-automations/reusing-workflows)
- [GitHub Actions: Creating Composite Actions](https://docs.github.com/en/actions/sharing-automations/creating-actions/creating-a-composite-action)
- [Actions Runner Controller (ARC)](https://github.com/actions/actions-runner-controller)
- [CodeQL Documentation](https://docs.github.com/en/code-security/code-scanning/introduction-to-code-scanning/about-code-scanning-with-codeql)
- [GitHub Environments and Protection Rules](https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-deployments/managing-environments-for-deployment)
- [Dependency Review Action](https://github.com/actions/dependency-review-action)
- [release-please](https://github.com/googleapis/release-please)
