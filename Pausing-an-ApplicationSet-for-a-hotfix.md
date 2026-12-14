# Pausing an ApplicationSet for a hotfix (break glass)

Use this page when a fix can't wait and the normal path, a merged pull request that Argo CD rolls out, isn't available:
- **Argo CD is broken.** The controller is down, syncs fail, or Applications show a ComparisonError.
- **GitHub is down.** Nothing can be merged, and Argo CD can't read the repo or the chart repository (it's served from GitHub Pages).

The fix is applied by hand with `kubectl`. First, pause the namespace's `folio-applications` ApplicationSet. Without the pause, RollingSync puts the module back to what git says as soon as Argo CD and GitHub recover, and your hotfix is undone.

> **Status: draft.** The steps marked *(verify)* haven't been tested yet. Try them in folio-dev before relying on this page.

| Namespace | kubectl context |
|---|---|
| folio-dev, folio-test | `stanford-test` |
| folio-stage, folio-prod | `stanford-prod` |

The examples use `ctx=stanford-test ns=folio-dev`. Set these first:
```
ctx=stanford-test; ns=folio-dev
```

## 1. Pause the ApplicationSet

This works even while Argo CD is down. The ApplicationSet is an ordinary Kubernetes object, and you're editing it directly.

```
kubectl --context $ctx -n $ns patch applicationset folio-applications --type json -p '[
  {"op": "add", "path": "/spec/strategy/rollingSync/steps/0/maxUpdate", "value": 0},
  {"op": "add", "path": "/spec/strategy/rollingSync/steps/1/maxUpdate", "value": 0},
  {"op": "add", "path": "/spec/strategy/rollingSync/steps/2/maxUpdate", "value": 0},
  {"op": "add", "path": "/spec/strategy/rollingSync/steps/3/maxUpdate", "value": 0},
  {"op": "add", "path": "/spec/syncPolicy/applicationsSync", "value": "create-only"}
]'
```
- `maxUpdate: 0` on every step means RollingSync syncs nothing *(verify)*.
- `applicationsSync: create-only` stops the ApplicationSet from updating Applications from git *(verify)*.
- `folio-root` is synced by hand, so nothing undoes this patch. In the Argo CD UI, `folio-root` shows `folio-applications` as OutOfSync. That's the reminder that the pause is on.
- You need `patch` on `applicationsets` in the namespace (Operations ticket, item 5). If the command is Forbidden, ask Operations.

Check it:
```
kubectl --context $ctx -n $ns get applicationset folio-applications \
  -o jsonpath='{.spec.strategy.rollingSync.steps[*].maxUpdate}{"  "}{.spec.syncPolicy.applicationsSync}{"\n"}'
# 0 0 0 0  create-only
```

**The other Applications need no pause.** Components (kong, keycloak, mgr-*), dependencies (kafka, opensearch) and the plain Applications (vault, mail, folio-secrets, and so on) are synced only by hand. Don't sync them until git matches what's running (step 4).

### Using Lens
- Go to Custom Resources → `argoproj.io` → ApplicationSet, click folio-applications, then click the pencil (Edit) icon to open the YAML editor. 
- Set `maxUpdate: 0` under each of the four entries in `spec.strategy.rollingSync.steps`, add `applicationsSync: create-only` under `spec.syncPolicy`, and click Save. 
- Reopen the ApplicationSet and look at the YAML (or the details panel) to confirm the four `maxUpdate: 0` values and `create-only`.

## 2. Apply the hotfix

Change only what the hotfix needs, with targeted `kubectl` commands. Don't `kubectl apply` a full `helm template` render: it would drop the tracking annotation Argo CD put on each resource *(verify which tracking method our Argo CD uses)*. Never run `helm install`, `helm upgrade` or `helm uninstall`.

**A module version:**
```
m=mod-orders; v=13.0.12
kubectl --context $ctx -n $ns get deployment $m -o jsonpath='{.spec.template.spec.containers[*].name}{"\n"}'   # the container name
kubectl --context $ctx -n $ns set image deployment/$m $m=folioorg/$m:$v
kubectl --context $ctx -n $ns get deployment $m -o yaml | grep -n -A1 MODULE_VERSION                          # if it's set, match it:
kubectl --context $ctx -n $ns set env deployment/$m -c $m MODULE_VERSION=$v
```
**An environment variable, or resources:**
```
kubectl --context $ctx -n $ns set env deployment/$m -c $m NAME=value
kubectl --context $ctx -n $ns set resources deployment/$m -c $m --requests=memory=1Gi --limits=memory=2Gi
```
- Each change starts a rolling update. It needs room for one more pod under the namespace's memory quota.
- Watch it: `kubectl --context $ctx -n $ns rollout status deployment/$m`.

### Using Lens
- Go to Workloads → Deployments, click the module (e.g. `mod-orders`) and open Edit. 
- Change `image` (plus `MODULE_VERSION` under `env` if it's set), other env vars, or `resources.requests/limits` on the module's container, then Save. 
- The rolling update shows up in the Deployment's details panel and in Workloads → Pods.

## 3. Write it down

In the incident ticket, record:
- the namespace, the Deployment and the exact commands;
- the old and new values;
- the time, and who ran them.

Step 4 needs this.

## 4. Make git match what's running

Once GitHub is back, open a pull request that makes git describe exactly what you applied. Then the next rollout keeps it.
- **A module version:** add `overrides.modules` in `releases/<release>.yaml`, with `from:` an app release that ships that version. The Regenerate workflow then runs `resolve_release.py -n <ns>` and the generators for that namespace only.
- **A setting:** edit the module's file in `<ns>/modules/<module>/`.

Merge it. While the pause is on, the merge deploys nothing.

Check that git and the cluster agree before resuming. In Argo CD, the hotfixed Application should show **Synced**: git now matches the live resources. If it shows OutOfSync, compare the diff in the UI, fix git, and check again.

## 5. Resume

Sync `folio-root` by hand. You can sync only its `folio-applications` resource. That restores the ApplicationSet from git: every step's `maxUpdate` and `applicationsSync: create-update`.

Then watch the set's progressive sync status. RollingSync should have nothing to do, because everything already matches git. If it starts syncing something you didn't expect, pause again (step 1) and compare.

## 6. Check

- Every Application in the namespace is Synced and Healthy.
- The `folio-applications` progressive sync status is complete.
- `kubectl --context $ctx -n $ns get applicationset folio-applications -o jsonpath='{.spec.syncPolicy.applicationsSync}'` prints `create-update`.
- Close the incident ticket with a link to the pull request from step 4.

## Before relying on this page: test it in folio-dev

1. Pause as in step 1.
2. Change one module by hand with `kubectl set env`.
3. Merge an unrelated change to that module's files, and let Argo CD refresh a few times. The hand change should stay, and RollingSync should sync nothing.
4. Find out which resource-tracking method Argo CD uses (label or annotation), and whether `kubectl set` commands keep it.
5. Make git match the change, check that the Application shows Synced, then resume as in step 5. RollingSync should sync nothing unexpected.

Then remove the *(verify)* marks and the draft note.
