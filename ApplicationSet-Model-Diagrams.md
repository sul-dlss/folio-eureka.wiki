# ApplicationSet model for FOLIO: diagrams

These diagrams show how FOLIO Eureka is deployed under the ApplicationSet model: what runs in a namespace, where versions come from, how a change rolls out, how to upgrade to a new release, and how to change an existing deployment. The full design, with the reasons behind each choice, is in [ApplicationSet Model for FOLIO](https://docs.google.com/document/d/12-kTDDKl5Vm3-FO13JugdyuqIZ4YJEbY_Lf7VSfG4fI/edit).

In paths, `{ns}` is a namespace (`folio-dev`, `folio-test`, `folio-stage`, `folio-prod`), `{id}` is a FOLIO release such as `R1-2026-csp-1`, `{m}` is a module, `{c}` a component and `{d}` a dependency.

**Legend**

| In a diagram | Means |
|---|---|
| Dashed box | A generated file. Don't edit it by hand; rerun the script that writes it. |
| Solid box | A hand-written file, or an Argo CD object |
| Thick arrow `==>` | Rolls out on its own after a merge (RollingSync) |
| Dotted arrow `-.->` | Waits for someone to sync it by hand in the Argo CD UI |
| Thick orange border | Needs downtime |
| "to be built" | Part of the design that doesn't exist yet |

**Terms**

| Term | Means |
|---|---|
| The resolver | `resolve_release.py -n {ns}`. It reads the release a namespace runs: its platform-descriptor, app descriptors and chart index. It writes only that namespace's lock file and descriptors. |
| The release branch | A branch of sul-dlss/folio-platform-lsp, one per FOLIO release, cut from upstream's tag. Our changes to the release are commits to its `platform-descriptor.json` (section 7a; to be built). |
| The generators | The two scripts that turn the lock into the files Argo CD reads: `create_module_values.py` writes each module's `overrides.yaml`, and `create_applications.py` writes `module.yaml`, `component.yaml`, `version.yaml` and `common/sidecar_version.yaml`. |
| The Regenerate workflow | The GitHub Actions workflow that runs the resolver and generators on a pull request, for the one namespace the pull request changes, and commits the result to its branch |
| The git generator | Not one of our scripts. It's the part of an ApplicationSet that reads files from git (for example every `module.yaml`) and makes one Application per file. |

```mermaid
---
config:
  htmlLabels: false
  flowchart:
    htmlLabels: false
    wrappingWidth: 400
---
flowchart LR
  lock["{ns}/release.lock.yaml"]:::gen
  subgraph ours ["Our scripts: the resolver and the generators"]
    direction LR
    res(["resolve_release.py<br/>the resolver"])
    g1(["create_module_values.py<br/>a generator"])
    g2(["create_applications.py<br/>a generator"])
  end
  files["overrides.yaml, module.yaml,<br/>component.yaml, version.yaml,<br/>sidecar_version.yaml"]:::gen
  subgraph argo ["Argo CD"]
    gg(["an ApplicationSet's<br/>git generator"])
  end
  apps["Applications"]
  res --> lock --> g1 & g2 --> files
  files -- "merged to main, read by" --> gg --> apps
  classDef gen stroke-dasharray: 5 5
```

**Key ideas**
- **Git is the source of truth.** A merge to `main` creates or updates Argo CD Applications. Nothing is applied with `kubectl` except the root Application, once per namespace.
- **Modules stay the deploy unit.** Each module is still its own Application, with today's name and its own sync and health status. The difference is that ApplicationSets generate them.
- **Each FOLIO release is pinned in one lock file**, and each namespace says which release it runs. Namespaces move to a new release one at a time.
- **Nothing is deleted automatically.** The ApplicationSets create and update Applications but never delete one.

## 1. Today and the new model

Today every module's Application is generated, applied with `kubectl` and synced by hand, in batches picked to fit the namespace's memory quota. In the new model a merge to `main` is the deploy step, and Argo CD's RollingSync does the batching.

```mermaid
---
config:
  htmlLabels: false
  flowchart:
    htmlLabels: false
    wrappingWidth: 400
---
flowchart LR
  subgraph today ["Today"]
    direction TB
    t1["Copy versions by hand from<br/>platform-lsp and each app repo"]
    t2["create_module_values.py<br/>create_applications.py<br/>(flags on the command line)"]
    t3["About 80 application.yaml files<br/>per namespace"]
    t4["kubectl apply"]
    t5["Sync by hand in the Argo CD UI,<br/>in batches of about 10<br/>picked to fit the quota"]
    t1 --> t2 --> t3 --> t4 --> t5
  end
  subgraph new ["New model"]
    direction TB
    n1["releases/{id}.yaml defines a FOLIO release;<br/>{ns}/release.yaml says which one<br/>a namespace runs"]
    n2["resolve_release.py -n {ns} pins it in<br/>{ns}/release.lock.yaml"]
    n3["The generators, create_module_values.py<br/>and create_applications.py, write<br/>module.yaml, component.yaml and image tags"]
    n4["Pull request: the Regenerate workflow<br/>runs the resolver and generators for<br/>that one namespace and commits the result"]
    n5["Merge to main"]
    n6["Three ApplicationSets per namespace<br/>generate the Applications"]
    n7["RollingSync rolls modules out<br/>by tier, at most 10 at a time"]
    n1 --> n2 --> n3 --> n4 --> n5 --> n6 ==> n7
  end
  today ~~~ new
```

## 2. What runs in a namespace

One root Application, `folio-root`, is applied once per namespace. It syncs everything under `{ns}/argocd/`: three ApplicationSets and a handful of plain Applications. Each ApplicationSet reads one kind of file from git and generates one Application per file.

```mermaid
---
config:
  htmlLabels: false
  flowchart:
    htmlLabels: false
    wrappingWidth: 400
---
flowchart TB
  root["folio-root Application<br/>applied once with kubectl, then manages itself<br/>syncs {ns}/argocd/ · synced by hand · never prunes"]

  subgraph sets ["ApplicationSets · Prune=false · never delete an Application"]
    direction LR
    cs["folio-eureka-components"]
    as["folio-applications<br/>RollingSync"]
    ds["folio-dependencies"]
  end

  subgraph plain ["Plain Applications · {ns}/argocd/infrastructure/ · synced by hand · Prune=false"]
    direction LR
    p1["vault · mail · setae-api"]
    p2["folio-secrets · folio-cronjobs"]
    p3["folio-listenerset<br/>folio-security-policy"]
  end

  root --> sets
  root --> plain

  cf["{ns}/components/*/component.yaml"]:::gen
  mf["{ns}/modules/*/module.yaml"]:::gen
  df["{ns}/dependencies/*/dependency.yaml"]

  cs -- reads --> cf
  as -- reads --> mf
  ds -- reads --> df

  ca["kong · keycloak<br/>mgr-applications · mgr-tenants<br/>mgr-tenant-entitlements"]
  aa["about 80 module Applications:<br/>backend mod-*, edge-*,<br/>and Stripes (platform-complete)"]
  da["kafka-folio-{ns}<br/>opensearch"]

  cf -. generates .-> ca
  mf == generates ==> aa
  df -. generates .-> da

  classDef gen stroke-dasharray: 5 5
```

What to notice:
- Application names don't change (`kong`, `keycloak`, `kafka-folio-test`, `mod-orders`). Charts build their resource names from the Application name, so a rename would rename Services and other resources.
- Only `folio-applications` rolls out on its own. Components and dependencies are generated the same way, but a person syncs each one in the UI.
- Elasticsearch (test, stage and prod, until each namespace's OpenSearch reindex) and folio-dev's `opensearch-dashboards` stay outside the sets for now.
- The folio-module-sidecar isn't an Application. It runs inside every module pod, and its version comes from the lock through `{ns}/common/sidecar_version.yaml`.

### What one generated Application looks like

Each `module.yaml` becomes one Application with up to three sources: the module's chart from the folio-helm-v2 fork, the values files from this repo, and sometimes extra manifests.

```mermaid
---
config:
  htmlLabels: false
  flowchart:
    htmlLabels: false
    wrappingWidth: 400
---
flowchart LR
  my["{ns}/modules/mod-orders/module.yaml<br/>name, moduleVersion, chartVersion,<br/>type, tier, folioApp, folioRelease,<br/>valueFiles, extraManifestsPath"]:::gen
  tpl(["folio-applications<br/>template"])
  app["Application mod-orders<br/>labels: tier, type, folio-app,<br/>folio-release, folio-module-version"]
  chart["Source 1: chart mod-orders<br/>from the folio-helm-v2 fork<br/>at chartVersion"]
  vals["Source 2: folio-eureka at main<br/>the valueFiles listed in module.yaml"]
  extra["Source 3, only if extraManifestsPath is set:<br/>folio-eureka at main, for example<br/>mod-z3950's ConfigMaps"]
  my --> tpl --> app
  app --> chart
  app --> vals
  app -.-> extra
  classDef gen stroke-dasharray: 5 5
```

The `tier` label decides when RollingSync syncs the Application (section 5). The `folio-module-version` label is how the module version shows in the UI, since the charts' `appVersion` is stale.

## 3. Where versions come from

Every version a namespace runs comes from files in git. A FOLIO release is defined in a branch of our folio-platform-lsp fork: upstream's `platform-descriptor.json` with our changes. `resolve_release.py` reads it and the app descriptors and pins every module, chart and image in a lock file; the two generators, `create_module_values.py` and `create_applications.py`, turn the lock into the files the ApplicationSets read.

```mermaid
---
config:
  htmlLabels: false
  flowchart:
    htmlLabels: false
    wrappingWidth: 400
---
flowchart LR
  subgraph upstream ["Read at pinned commits"]
    direction TB
    u0["folio-org/platform-lsp<br/>tag {id}"]
    u1["sul-dlss/folio-platform-lsp<br/>branch {id}-eureka:<br/>platform-descriptor.json<br/>with our changes"]
    u2["each app's descriptor<br/>at its tag: application.lock.json<br/>or application-descriptor.json"]
    u3["folio-helm-v2 fork<br/>gh-pages index.yaml"]
    u0 -- "branch, then edit" --> u1
  end

  rel["releases/{id}.yaml<br/>platform: the fork branch<br/>overrides: charts, module patches"]
  nsr["{ns}/release.yaml<br/>release, componentsRelease,<br/>exclude, excludeModules,<br/>replicas, overrides"]
  xa["releases/descriptors/{app}-{version}.json<br/>descriptors for apps with<br/>none upstream (app-z3950)"]

  res(["resolve_release.py"])

  lock["{ns}/release.lock.yaml<br/>only this namespace's modules"]:::gen
  nsd["{ns}/descriptors/{app}.json<br/>minus the excluded modules"]:::gen

  g1(["create_module_values.py"])
  g2(["create_applications.py"])

  o1["{ns}/modules/{m}/overrides.yaml<br/>image tag"]:::gen
  o2["{ns}/modules/{m}/module.yaml<br/>{ns}/components/{c}/component.yaml<br/>{ns}/components/{c}/version.yaml<br/>{ns}/common/sidecar_version.yaml"]:::gen

  hv["Hand-written values<br/>{ns}/common/*.yaml<br/>{ns}/modules/{m}/*.yaml<br/>{ns}/components/{c}/values.yaml"]

  ent(["eureka_deployment_flow.py<br/>registers and entitles"])

  upstream --> res
  rel --> res
  nsr --> res
  xa --> res
  res --> lock
  res --> nsd
  lock --> g1
  lock --> g2
  nsr --> g1
  nsr --> g2
  g1 --> o1
  g2 --> o2
  hv -- "listed in valueFiles" --> o2
  nsd --> ent

  classDef gen stroke-dasharray: 5 5
```

What to notice:
- **The release is defined in the folio-platform-lsp fork** (to be built; it starts with R1-2026-csp-1). Each release gets a branch, `{id}-eureka`, cut from upstream's tag. Our changes are commits to its `platform-descriptor.json`: our Kong and Keycloak versions, apps we never deploy removed, apps such as app-mosaic and app-z3950 added, app hotfix versions. The branch's diff from the upstream tag lists every local change. The pilot release, R1-2025-csp-11, still reads upstream directly.
- **Two release files in this repo, and one lock per namespace.**
  - `releases/{id}.yaml` is shared by every namespace on the release, but editing it deploys nothing. It points at the fork branch and holds only what a platform-descriptor can't express: chart version holds and module patches.
  - `{ns}/release.yaml` is one namespace's choices: its release, the apps and modules it leaves out, `prod` or `single` replicas, and, during an upgrade or for an out-of-band patch, `componentsRelease` and its own component overrides (section 7).
  - `{ns}/release.lock.yaml` is written by `resolve_release.py -n {ns}`, which changes only that namespace's files. So a change to the shared release reaches each namespace in its own pull request, folio-dev first. `resolve_release.py --status` lists the namespaces that are behind their release file, and `--pins-from {ns}` gives a namespace exactly what another one runs.
- **A commit to the fork branch deploys nothing on its own.** Each namespace's lock records the fork commit, and only a pull request here that reruns the resolver for that namespace picks up a new one. A merge to this repo stays the only thing that deploys.
- **Component versions: the namespace's own setting wins.** A component override in `{ns}/release.yaml` beats the version the release ships (namespace overrides to be built).
- **Image tags come only from the lock.** Hand-written values files never carry an image tag, so moving to a new release never edits hand-written YAML. The exception is Stripes, whose image tag is pinned per namespace in `{ns}/modules/platform-complete/stripes.yaml`.
- **Descriptors come only from git**, never from the FOLIO application registry. The lock records where each descriptor came from and its SHA-256. An app with no descriptor upstream, such as app-z3950, has its descriptor committed in this repo, in `releases/descriptors/`. Descriptors fetched from a tag aren't saved, and a rerun fails if a tag's file has changed.
- **What gets entitled is always in this repo.** The resolver writes every app's descriptor, minus the excluded modules, to `{ns}/descriptors/`, and `eureka_deployment_flow.py` in the folio-eureka pod registers those files.
- **Dependencies are hand-written.** `{ns}/dependencies/{d}/dependency.yaml` isn't generated, because a platform-descriptor gives only version ranges for Kafka, OpenSearch and Postgres. The resolver will check the versions we run against those ranges (to be built; the lock already records the ranges).
- **The Regenerate workflow reruns all of this on every pull request**, for the one namespace the pull request changes, and commits the result. A generated file edited by hand is overwritten, and a pull request that changes two namespaces fails.

## 4. How values files layer for one module

`module.yaml` lists the values files for its module, and Helm applies them in that order; later files win. Common settings come first, then the module's own file for the same kind of setting, so a module file holds only what differs.

```mermaid
---
config:
  htmlLabels: false
  flowchart:
    htmlLabels: false
    wrappingWidth: 400
---
flowchart TB
  v1["modules/mod-orders/overrides.yaml · image tag"]:::gen
  v2["common/resources.yaml"]
  v3["modules/mod-orders/resources.yaml · if present"]
  v4["common/sidecar.yaml · not for edge modules<br/>sets native: true, env vars, memory"]
  v5["common/sidecar_version.yaml · sidecar image tag"]:::gen
  v6["modules/mod-orders/sidecar.yaml · if present"]
  v7["common/probes.yaml"]
  v8["modules/mod-orders/probes.yaml · if present"]
  v9["common/db_check.yaml · modules with a database"]
  v10["modules/mod-orders/replicas.yaml"]
  v11["modules/mod-orders/service.yaml · if present"]
  v12["modules/mod-orders/java_opts.yaml<br/>or common/java_opts.yaml"]
  v13["modules/mod-orders/extra_env.yaml · if present"]
  v1 --> v2 --> v3 --> v4 --> v5 --> v6 --> v7 --> v8 --> v9 --> v10 --> v11 --> v12 --> v13
  classDef gen stroke-dasharray: 5 5
```

Maps and lists behave differently when two files set the same key:

```mermaid
---
config:
  htmlLabels: false
  flowchart:
    htmlLabels: false
    wrappingWidth: 400
---
flowchart LR
  subgraph maps ["Maps merge"]
    direction TB
    c1["common/sidecar.yaml<br/>image tag, native: true,<br/>extraEnvVars, memory"]
    m1["modules/mod-circulation/sidecar.yaml<br/>resources.requests.cpu: 200m"]
    r1["Rendered sidecar:<br/>everything from common,<br/>plus cpu 200m"]
    c1 --> r1
    m1 --> r1
  end
  subgraph lists ["Lists are replaced whole"]
    direction TB
    c2["common/sidecar.yaml<br/>extraEnvVars: KC_JWKS_BASE_URL,<br/>SECRET_STORE_VAULT_..., JAVA_TOOL_OPTIONS"]
    m2["a module file that also sets<br/>extraEnvVars: ONE_NEW_VAR"]
    r2["Rendered sidecar:<br/>extraEnvVars is ONE_NEW_VAR only.<br/>The common entries are gone."]
    c2 -. dropped .-> r2
    m2 --> r2
  end
  subgraph right ["The right way: the module repeats the common entries"]
    direction TB
    c3["common/sidecar.yaml<br/>extraEnvVars: KC_JWKS_BASE_URL,<br/>SECRET_STORE_VAULT_..., JAVA_TOOL_OPTIONS"]
    m3["the module file owns the whole list:<br/>extraEnvVars: KC_JWKS_BASE_URL,<br/>SECRET_STORE_VAULT_..., JAVA_TOOL_OPTIONS,<br/>ONE_NEW_VAR"]
    r3["Rendered sidecar:<br/>every common entry,<br/>plus ONE_NEW_VAR"]
    c3 -. replaced .-> r3
    m3 --> r3
  end
```

The rules that follow from this (CI will check them; to be built):
- **Each list key is owned by one file per module.** A module that needs different list entries owns the whole list in its own file and repeats the common entries. `java_opts` is a single list, so a module's `java_opts.yaml` replaces `common/java_opts.yaml`.
- **To remove a key that common sets, use `null`, not `{}`.** An empty map merges with common's map and removes nothing. edge-sip2 and mod-z3950 turn off their probes this way.

## 5. From merge to rollout

A pull request is the only way to change a deployment. The Regenerate workflow generates the files and says what merging deploys; after the merge, the ApplicationSet controller notices within a few minutes and updates the Applications. What happens next depends on which set the Application belongs to.

```mermaid
---
config:
  htmlLabels: false
  flowchart:
    htmlLabels: false
    wrappingWidth: 400
---
sequenceDiagram
  actor E as Engineer
  participant GH as Pull request and CI
  participant M as main
  participant AS as ApplicationSet controller
  participant A as Applications
  participant K as Namespace

  E->>E: Edit hand-written files in one namespace
  E->>GH: Open a pull request
  GH->>GH: Regenerate: resolve_release.py -n {ns}<br/>and both generators, for that namespace only
  GH->>GH: Commit the generated files to the branch
  GH-->>E: Run summary: what merging deploys,<br/>and which namespaces are behind their release
  Note over GH: The other CI checks (schema, helm template,<br/>kubeconform, rendered diff) and CODEOWNERS are to be built
  E->>M: Merge (CODEOWNERS review for folio-prod, releases and secrets)
  loop About every 3 minutes
    AS->>M: Each set's git generator reads its files from main
  end
  AS->>A: Create or update Applications (never delete)
  Note over A: Changed Applications show OutOfSync
  alt folio-applications: modules, edge modules, Stripes
    AS->>A: RollingSync, tier by tier, at most 10 at a time
    A->>K: Render the chart and apply
  else folio-eureka-components or folio-dependencies
    E->>A: Sync by hand in the Argo CD UI, one at a time
    A->>K: Render the chart and apply
  end
```

What to notice:
- **One namespace per pull request.** A merge deploys only to the namespace whose files it changes. The Regenerate workflow fails a pull request that changes two.
- **Don't mix sets in one pull request.** Argo CD can't order rollouts across ApplicationSets, so the order (dependencies, then components, then applications) comes from merging them separately.
- **A values-only change rolls out too.** Editing a module's `overrides.yaml` or `resources.yaml` doesn't change its Application, but the Application goes OutOfSync because its values changed. That RollingSync picks this up is still to be confirmed in the folio-dev pilot.
- **Deploy only through Argo CD.** `helm install` from a laptop is a last resort. If one is needed, delete its Helm release record afterward and resync the app in Argo CD. Never run `helm uninstall` against an Argo-managed app.

## 6. RollingSync, and when a rollout stops

`folio-applications` syncs modules in four steps, by their `tier` label. Within a step it syncs at most `maxUpdate` (10) OutOfSync apps at a time and waits for them to be Healthy. This replaces the batches of about 10 that we pick by hand today, so a rollout stays inside the namespace's memory quota.

| Step | Tier | Contents | folio-dev at R1-2025-csp-11 |
|---|---|---|---|
| 1 | `required` | Modules of app-platform-minimal and app-platform-complete | 54 modules |
| 2 | `optional` | Modules of the other apps (acquisitions, bulk-edit, erm-usage, ...) | 19 modules |
| 3 | `edge` | `edge-*` modules, whatever app they belong to | 3 modules |
| 4 | `ui` | Stripes (`platform-complete` chart), after the backends it calls | 1 |

```mermaid
---
config:
  htmlLabels: false
  flowchart:
    htmlLabels: false
    wrappingWidth: 400
---
flowchart TB
  start(["A merge changes some modules"]) --> step
  step["Take the next step, in order:<br/>required → optional → edge → ui"]
  step --> any{"Any OutOfSync<br/>apps in this step?"}
  any -- no --> more
  any -- yes --> sync["Sync up to 10 of them,<br/>then wait for each to finish"]
  sync --> health{"Healthy?"}
  health -- "yes, more left in this step" --> sync
  health -- "yes, step finished" --> more{"More steps?"}
  health -- "an app is Degraded" --> stop["The rollout stops.<br/>Later steps wait, including edge and ui."]
  stop --> fix["Fix the app and merge,<br/>or sync it by hand in the UI"]
  fix --> health
  more -- yes --> step
  more -- no --> done(["Rollout done"])
```

What to notice:
- **One Degraded module holds back everything after it**, and nothing sends a notification. Watch the set's progressive sync status in the UI.
- **A step with nothing OutOfSync finishes immediately**, so a change to one optional module goes straight to step 2.
- **An app whose `tier` matches no step is never synced, and nothing reports it.** CI will check that every `module.yaml` has a valid tier (to be built).
- `maxUpdate` counts apps, not memory, so it can be tuned per namespace. folio-dev has more headroom than test and prod.

## 7. Upgrading to a new FOLIO release

An upgrade has two parts. The release is cut once (7a). Then each namespace moves to it in a downtime window (7b), one namespace at a time (7d). Kafka and OpenSearch upgrades go in the same window, to use the downtime. Kong, Keycloak and the mgr-* can move with the FOLIO upgrade, or on their own, independently of the modules (7e). The mgr-* need no downtime; Kong and Keycloak do.

### 7a. Cutting a release (once per release)

A release starts as a branch of our folio-platform-lsp fork, cut from upstream's tag, and our chart fork is brought up to date in parallel. Then the resolver pins both in a lock in this repo.

```mermaid
---
config:
  htmlLabels: false
  flowchart:
    htmlLabels: false
    wrappingWidth: 400
---
flowchart TB
  subgraph platform ["sul-dlss/folio-platform-lsp"]
    direction TB
    b1["Branch {id}-eureka<br/>from upstream's tag {id}"]
    b2["Edit platform-descriptor.json:<br/>our Kong and Keycloak versions,<br/>drop apps we never deploy,<br/>add app-mosaic and app-z3950,<br/>app hotfix versions"]
    b4["Review it as a pull request<br/>in the fork"]
    b1 --> b2 --> b4
  end
  subgraph charts ["sul-dlss/folio-helm-v2"]
    direction TB
    h1["Merge upstream into the fork<br/>(the sul-dlss/folio-helm-v2#23 checklist)<br/>and confirm the fork's CI is green<br/>(fork CI to be built)"]
    h2["Publish the charts.<br/>New modules need a chart<br/>in the fork first."]
    h1 --> h2
  end
  f3["In this repo: write releases/{id}.yaml<br/>platform: the fork branch<br/>overrides: chart holds, module patches"]
  f3b["In this repo: check releases/descriptors/<br/>for apps with no descriptor upstream<br/>(app-z3950), and add one if its<br/>version changes in the release"]
  f4(["In folio-dev's first upgrade pull request:<br/>resolve_release.py -n folio-dev<br/>--refresh-charts --refresh-platform"])
  f5{"Review the output"}
  f6["Modules dropped or added:<br/>a dropped module fails the run unless<br/>the pull request deletes its folder"]
  f7["Dependency versions<br/>against the release's ranges<br/>(check to be built)"]
  f8["The DeployConfig report:<br/>new essential env vars go in<br/>{ns}/modules/{m}/extra_env.yaml<br/>(report to be built)"]
  f9["Tag the fork's gh-pages commit with {id}"]
  f10["Merge the releases/{id}.yaml pull request.<br/>Nothing deploys: no namespace<br/>has been resolved against it."]
  f11["Cut the Stripes env branches<br/>{id}-eureka-{env} from the release branch,<br/>add each env's customizations,<br/>and build their images"]
  b4 --> f3
  h2 --> f3
  f3 --> f3b --> f9 --> f10 --> f11 --> f4 --> f5
  f5 --> f6
  f5 --> f7
  f5 --> f8
```

What to notice:
- **Cutting releases from the fork is to be built.** R1-2026-csp-1 will be the first release cut this way: the release branch, the shorter `release.yaml` and `--refresh-platform`. The pilot release, R1-2025-csp-11, lists its changes in `releases/R1-2025-csp-11.yaml` instead.
- **The release is resolved one namespace at a time.** folio-dev's first upgrade pull request reads the new commits. test, stage and prod take the same ones with `--pins-from folio-dev`.
- **The fork branch's diff from upstream's tag is the list of everything we change** in a release, in FOLIO's own format.
- **Chart holds and module patches stay in this repo.** A platform-descriptor lists apps, not modules or charts, so it has no field for a chart hold or for one module's patch (for example edge-connexion 1.5.1).
- **The Stripes env branches come from the release branch**, so the UI and the backends come from the same release.

### 7b. Upgrading one namespace

The pull requests are prepared ahead of time, and merged one at a time in a downtime window. Each merge touches only one set, and everything is checked Healthy before the next step. The Eureka components can move in the window, or earlier on their own (7e); if they already have, step 3 has nothing to sync.

```mermaid
---
config:
  htmlLabels: false
  flowchart:
    htmlLabels: false
    wrappingWidth: 400
---
flowchart TB
  subgraph before ["Before the window · no impact"]
    direction TB
    a1["The release is cut (7a),<br/>and the Stripes env image is built"]
    a2["Prepare the pull requests, unmerged:<br/>dependencies · components · release ·<br/>Stripes tag · replicas: prod"]
    a3["Back up the databases<br/>(Keycloak's too, if it changes)"]
    a1 --> a2 --> a3
  end

  early["Optional, any time before:<br/>upgrade some or all of the<br/>Eureka components on their own (7e)"]

  subgraph window ["The downtime window"]
    direction TB
    w1["1 · Quiesce: no data import or<br/>other Kafka-driven jobs running"]
    w2["2 · Dependencies: reset or upgrade Kafka (7c),<br/>and upgrade OpenSearch if it changes"]
    w3["3 · Components PR<br/>{ns}/release.yaml: componentsRelease: {id}<br/>Only {ns}/components/ changes.<br/>Skip whatever already moved on its own."]
    w4["4 · Release PR<br/>{ns}/release.yaml: release: {id}, replicas: single,<br/>and componentsRelease removed.<br/>Only module files change."]
    w5["5 · Entitle: kubectl apply -f folio-eureka-pod.yaml,<br/>then in the pod eureka_deployment_flow.py -n {ns}<br/>registers, discovers and upgrades entitlements"]
    w6["6 · Reindex, if OpenSearch changed"]
    w7["7 · Stripes PR<br/>the new {branch}-{sha} image tag<br/>in {ns}/modules/platform-complete/stripes.yaml"]
    w8["Smoke test, then end the window"]
  end

  subgraph after ["After the window · test and prod"]
    z1["replicas: prod PR.<br/>The modules scale up,<br/>with no restarts."]
  end

  a3 --> w1
  early -. "already done: skip in step 3" .-> w3
  w1 --> w2
  w2 -.->|"sync by hand · All Healthy"| w3
  w3 -.->|"sync the mgr-*, then kong, then keycloak,<br/>one at a time · All Healthy"| w4
  w4 ==>|"RollingSync: required → optional<br/>→ edge → ui · All Healthy"| w5
  w5 --> w6 --> w7
  w7 ==>|"RollingSync, ui step"| w8
  w8 ==>|RollingSync| z1

  style window stroke:#c2410c,stroke-width:3px
```

What to notice:
- **The order is today's order:** Kafka, the Eureka components, the backend and edge modules, entitlement, then Stripes.
- **The Eureka components don't have to wait for the window.** A namespace can upgrade some or all of them on its own beforehand (7e), and step 3 then syncs only what's left.
  - The mgr-* need no downtime. FOLIO community guidance, from multi-tenant deployments, is that the same mgr-* versions serve both Sunflower and Trillium, and that a platform should run the newest mgr-* that serve every release it hosts. folio-dev checks this first: it runs the new release's mgr-* with its old modules before its window (to be confirmed).
  - Kong and Keycloak need downtime, so upgrading them on their own means a downtime window of their own.
- **`componentsRelease` lets the components move one merge ahead of the modules** (to be built). While it's set in `{ns}/release.yaml`, the generators take Kong, Keycloak and the mgr-* from the new release, and everything else from the current one. The release PR then removes it.
- **Kong and Keycloak change in the components PR only if the new release ships versions the namespace doesn't already run.** A namespace that got a newer version on its own (7e) keeps it; drop that override in the components PR once the release has caught up. Keycloak keeps its own steps when it needs them, such as scaling to 0 before a schema migration.
- **The release PR doesn't change the UI.** The Stripes image tag is pinned per namespace in `stripes.yaml`, so it moves only in step 7, after entitlement. If the release changes the Stripes chart, the `ui` step in step 4 re-renders the old image with the new chart.
- **`replicas: single` goes in the release PR**, as today's upgrades deploy the new modules without `-p`. Going back to `replicas: prod` afterwards only adds pods; it doesn't restart the modules.

> **Open question: is the Kafka reset still needed?** It was added because modules of different versions disagreed on topics. One way to find out is a CSP upgrade in folio-dev that doesn't change Kafka: skip the reset, then watch for consumer errors and data import problems. Trillium's move to Kafka 4.2 starts from an empty Kafka anyway, so it can't answer the question.

### 7c. Resetting or upgrading Kafka

The reset happens inside Argo CD, with no `helm uninstall`. The `kafka-folio-{ns}` Application stays in place throughout.

```mermaid
---
config:
  htmlLabels: false
  flowchart:
    htmlLabels: false
    wrappingWidth: 400
---
flowchart TB
  q{"Does Kafka's chart or<br/>version change in this upgrade?"}
  r1["Scale the Kafka StatefulSet to 0<br/>and wait for its pods to stop"]
  r2["kubectl delete pvc<br/>for Kafka's volumes"]
  r3["Sync kafka-folio-{ns} in Argo CD.<br/>It restores the replica count, and<br/>the StatefulSet creates empty volumes."]
  u1["Merge the dependency PR:<br/>{ns}/dependencies/kafka-folio-{ns}/<br/>for example Kafka 4.2"]
  u2["Sync kafka-folio-{ns} with Prune,<br/>so the old chart's resources are removed"]
  u3["kubectl delete pvc for the old volumes.<br/>The StatefulSet created them, not Argo CD,<br/>so a prune doesn't remove them."]
  ok{{"Healthy"}}
  q -- "no: reset only" --> r1 --> r2 --> r3 --> ok
  q -- "yes" --> u1 --> u2 --> u3 --> ok
```

While the StatefulSet is scaled down, `kafka-folio-{ns}` shows OutOfSync; the sync puts it back. Either way, the modules start the rest of the upgrade with an empty Kafka, as they do today.

### 7d. Promoting through the namespaces

```mermaid
---
config:
  htmlLabels: false
  flowchart:
    htmlLabels: false
    wrappingWidth: 400
---
flowchart LR
  rel["releases/{id}.yaml<br/>cut and merged"]
  dev["folio-dev"]
  test["folio-test"]
  stage["folio-stage"]
  prod["folio-prod<br/>CODEOWNERS review<br/>(to be built)"]
  rel --> dev -->|"Healthy and entitled"| test -->|"Healthy and entitled"| stage -->|"Healthy and entitled"| prod
```

Each namespace moves only when its own `{ns}/release.yaml` changes, so a namespace can stay on the previous release as long as it needs to. A merge that touches `folio-prod/` deploys right away, which is why it will need a code owner's review (CODEOWNERS and the branch protection setting are to be built).

### 7e. Upgrading the Eureka components on their own

Kong, Keycloak and the mgr-* can each be upgraded independently of the modules: ahead of a FOLIO upgrade, or between upgrades, for example for a security patch. A namespace moves on its own, one at a time. Whether the upgrade needs downtime depends on the component.

```mermaid
---
config:
  htmlLabels: false
  flowchart:
    htmlLabels: false
    wrappingWidth: 400
---
flowchart TB
  what{"What moves?"}
  s1["Every component to a new release's versions,<br/>ahead of its upgrade:<br/>{ns}/release.yaml: componentsRelease: {id}"]
  s2["One component to a specific version,<br/>for example a security patch:<br/>{ns}/release.yaml: overrides.eurekaComponents"]
  gen["Rerun the resolver and generators.<br/>Only {ns}/components/ changes."]
  which{"Which components<br/>change?"}
  mgr["mgr-*: no downtime.<br/>Merge, then sync by hand,<br/>one at a time."]
  kk["Kong or Keycloak: needs downtime.<br/>In a downtime window, merge,<br/>then sync by hand, with Keycloak's<br/>own steps if it needs them."]
  next["The same PR for the next namespace:<br/>folio-dev → test → stage → prod"]
  drop["Drop an override once a release<br/>ships that version or newer.<br/>componentsRelease stays until<br/>the release PR (7b)."]

  what --> s1 --> gen
  what --> s2 --> gen
  gen --> which
  which -- "mgr-*" --> mgr
  which -- "Kong or Keycloak" --> kk
  mgr -.->|"sync by hand"| next
  kk -.->|"sync by hand"| next
  next --> drop

  classDef downtime stroke:#c2410c,stroke-width:3px
  class kk downtime
```

What to notice:
- **`componentsRelease` and per-namespace component overrides are to be built**, along with a resolver warning when an override is no longer newer than what the namespace's release ships.
- **A namespace's override beats its release's version.** That's what lets one namespace run a newer Keycloak while the others wait.
- **One PR can mix components.** If a PR moves both the mgr-* and Kong or Keycloak, the whole PR needs the downtime window. To keep the mgr-* free of downtime, give them their own PR.
- **For a version that every namespace on a release should get at once**, commit it to the release branch in the fork instead, then open a pull request here that reruns the resolver with `--refresh-platform`. Each namespace still syncs it by hand, in a downtime window for Kong or Keycloak.

## 8. Changing an existing deployment

Most changes are an edit to one or two files and a pull request. What differs is which file to edit, whether to rerun the resolver and generators, and whether the change rolls out on its own or waits for a hand sync.

### 8a. Modules and Stripes: roll out on merge

```mermaid
---
config:
  htmlLabels: false
  flowchart:
    htmlLabels: false
    wrappingWidth: 400
---
flowchart LR
  q{"What are you<br/>changing?"}

  m1["One module's settings:<br/>resources, env vars, probes,<br/>replicas, JVM options"]
  m2["A setting for<br/>every module"]
  m3["A module's version<br/>(a hotfix)"]
  m4["A module's<br/>chart version"]
  m5["Add a module or an app"]
  m6["The Stripes UI"]
  m7["Remove a module"]
  m8["The sidecar version"]

  f1["Edit {ns}/modules/{m}/*.yaml"]
  f2["Edit {ns}/common/*.yaml.<br/>Every module rolls out, 10 at a time."]
  f3["A newer app release: its version on the<br/>fork's release branch, then rerun the resolver<br/>with --refresh-platform.<br/>One module only: overrides.modules in<br/>releases/{id}.yaml, with from:<br/>an app release that ships the version.<br/>Then resolve each namespace in its own PR."]
  f4["overrides.charts in releases/{id}.yaml.<br/>Then resolve each namespace<br/>in its own pull request."]
  f5["Add the app to the release branch's<br/>platform-descriptor.json (--refresh-platform),<br/>or take it out of {ns}/release.yaml<br/>exclude or excludeModules.<br/>Rerun the resolver and generators."]
  f8["folio-module-sidecar on the release branch,<br/>then rerun the resolver (--refresh-platform)<br/>and the generators.<br/>Every module rolls out, 10 at a time."]
  f6["Push the env branch in folio-platform-lsp.<br/>Bump the {branch}-{sha} image tag in<br/>{ns}/modules/platform-complete/stripes.yaml."]
  f7["Add it to excludeModules and delete its<br/>{ns}/modules/{m}/ folder in the same<br/>pull request"]

  rs(["Merge → RollingSync<br/>syncs it in its tier"])
  del["After the merge, delete its Application by hand.<br/>The set never deletes one, and the<br/>workload keeps running until it's removed."]

  q --> m1 --> f1
  q --> m2 --> f2
  q --> m3 --> f3
  q --> m4 --> f4
  q --> m5 --> f5
  q --> m6 --> f6
  q --> m7 --> f7
  q --> m8 --> f8
  f1 ==> rs
  f2 ==> rs
  f3 ==> rs
  f4 ==> rs
  f5 ==> rs
  f6 ==> rs
  f8 ==> rs
  f7 -.-> del
```

> **A hotfix on a shared release goes to one namespace at a time.** The release branch in the fork and `releases/{id}.yaml` are shared by every namespace on the release. But each namespace's files change only when that namespace is resolved again (`resolve_release.py -n {ns}`), in its own pull request. So a module hotfix or a chart hold goes to folio-dev first, and to the other namespaces in later pull requests. `resolve_release.py --status` lists the ones still behind.

### 8b. Everything else: sync by hand

```mermaid
---
config:
  htmlLabels: false
  flowchart:
    htmlLabels: false
    wrappingWidth: 400
---
flowchart LR
  q{"What are you<br/>changing?"}

  e1["A Kong, Keycloak or mgr-* version<br/>(for example a security patch)"]
  e2["Kong, Keycloak or mgr-* settings"]
  e3["Kafka or OpenSearch"]
  e4["A Vault secret mapping<br/>(VaultStaticSecret)"]
  e5["vault, mail, setae-api, cronjobs,<br/>listenerset or security policy"]
  e6["An Application or<br/>ApplicationSet manifest"]

  g1["One namespace at a time:<br/>overrides.eurekaComponents in {ns}/release.yaml (7e).<br/>Every namespace on the release:<br/>the release branch in the fork (--refresh-platform).<br/>Rerun the resolver and generators."]
  g2["Edit {ns}/components/{c}/values.yaml"]
  g3["Edit {ns}/dependencies/{d}/<br/>dependency.yaml or values.yaml"]
  g4["Edit secrets/base/ (every namespace)<br/>or secrets/overlays/{ns}/"]
  g5["Edit {ns}/infrastructure/{app}/<br/>(cronjobs: cronjobs/overlays/{ns}/)"]
  g6["Edit {ns}/argocd/"]

  h0(["Merge, then sync by hand, one at a time.<br/>Kong and Keycloak need downtime (7e)."])
  h1(["Merge, then sync the component<br/>by hand, one at a time"])
  h2(["Merge, then sync it by hand.<br/>Stateful: take care."])
  h3(["Merge, then sync<br/>folio-secrets by hand"])
  h4(["Merge, then sync<br/>that Application by hand"])
  h5(["Merge, then sync<br/>folio-root by hand"])

  q --> e1 --> g1
  q --> e2 --> g2
  q --> e3 --> g3
  q --> e4 --> g4
  q --> e5 --> g5
  q --> e6 --> g6
  g1 -.-> h0
  g2 -.-> h1
  g3 -.-> h2
  g4 -.-> h3
  g5 -.-> h4
  g6 -.-> h5
```

### Quick reference

The rows that name the release branch apply from R1-2026-csp-1 on (to be built). On the pilot release, those changes go in `releases/R1-2025-csp-11.yaml` instead. "Rerun the resolver and generators" means for one namespace, `-n {ns}`. The Regenerate workflow does it on the pull request.

| Change | Edit | Rerun resolver and generators? | Rolls out by |
|---|---|---|---|
| One module's settings | `{ns}/modules/{m}/*.yaml` | No | RollingSync, in its tier |
| A setting for every module | `{ns}/common/*.yaml` | No | RollingSync, every tier |
| A module version (hotfix) | A newer app version on the release branch, or `overrides.modules` (with `from`) in `releases/{id}.yaml` | Yes, per namespace (`--refresh-platform` for the release branch) | RollingSync, in that namespace; the others in their own pull requests |
| A chart version | `overrides.charts` in `releases/{id}.yaml` | Yes, per namespace | RollingSync, in that namespace; the others in their own pull requests |
| The sidecar version | `folio-module-sidecar` on the release branch | Yes, with `--refresh-platform` | RollingSync, every module |
| Add a module or app | The release branch's `platform-descriptor.json`, or `exclude` / `excludeModules` in `{ns}/release.yaml` | Yes | RollingSync creates and syncs a new Application |
| Remove a module | `excludeModules` in `{ns}/release.yaml`, and delete its `{ns}/modules/{m}/` folder | Yes | Delete its Application by hand |
| Stripes UI | The env branch in folio-platform-lsp, then the tag in `{ns}/modules/platform-complete/stripes.yaml` | No | RollingSync, `ui` step |
| A Kong, Keycloak or mgr-* version, one namespace | `overrides.eurekaComponents` in `{ns}/release.yaml` (to be built) | Yes | Sync by hand, one at a time. Kong and Keycloak need downtime. |
| A Kong, Keycloak or mgr-* version, the whole release | The release branch's `platform-descriptor.json` | Yes, with `--refresh-platform` | Sync by hand, one at a time, in each namespace. Kong and Keycloak need downtime. |
| Component settings | `{ns}/components/{c}/values.yaml` | No | Sync by hand |
| Kafka or OpenSearch | `{ns}/dependencies/{d}/` | No | Sync by hand |
| Vault secret mappings | `secrets/base/` or `secrets/overlays/{ns}/` | No | Sync folio-secrets by hand |
| vault, mail, setae-api, cronjobs, listenerset, security policy | `{ns}/infrastructure/{app}/`, or `cronjobs/overlays/{ns}/` | No | Sync that Application by hand |
| Application or ApplicationSet manifests | `{ns}/argocd/` | No | Sync folio-root by hand |

Whatever the change, open a pull request, read the rendered diff that CI comments (once CI is built), and keep changes to different sets in separate pull requests.
