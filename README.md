# Kubernetes Assignment: Fix the Broken Deployment Strategies

This project is a live dashboard for Kubernetes deployment strategies. Every colored box on the page is **one real backend pod**. When the project works, you can watch Recreate, Rolling Update, Blue/Green and Canary happen live, and a traffic bar shows which version is really answering users.

**Right now it does not work.** We broke this repository on purpose in **19 places**. Your job as a DevOps engineer is to find every problem, fix it, get the whole system running live, and prove it with screenshots.

---

## The assignment

### What is broken
- There are **exactly 19 problems**.
- They can be anywhere in the repository: application code, Dockerfiles, Kubernetes manifests, cluster config or build tooling.
- Every problem is a real mistake you will meet at work: a wrong value, a wrong name, a missing permission, a wrong path, a wrong order, a mismatch between two files.
- The Go code compiles and the frontend type-checks. Nothing is caught at compile time. You have to build, deploy, observe and debug.
- One problem can hide another. Fixing one often shows you the next.

### Tools you should use
`docker build` / `docker run`, `kubectl get / describe / logs / events`, `kubectl get endpoints`, `kubectl auth can-i`, `kubectl port-forward`, `curl`, the browser DevTools (Console and Network tabs), and [docs/architecture.md](docs/architecture.md), which describes how the system is **supposed** to work.

### Rules
1. Fork this repository (or use the template), create a branch named `fix/<your-name>`, and fix the problems there.
2. Fix the root cause. Do not delete features, skip steps or hard-code around a problem.
3. Do not rename the Deployments, Services, namespace, images or make targets. The e2e test and the Makefile depend on them.
4. One fix = one commit is recommended (for example `fix #7: ...`). It makes your work easy to review.

### What you must submit
1. **Your repository link** (the branch with all fixes).
2. **The solution table** below, filled in, in your `README.md`.
3. **Screenshots** (put them in a `screenshots/` folder and link them in your README):

| # | Screenshot | What it must show |
|---|---|---|
| S1 | `make up` | finishes with `Dashboard ready → http://localhost:30080` |
| S2 | `kubectl get pods,svc -n color-demo` | the dashboard pod `Running` and `1/1` ready |
| S3 | Dashboard, Recreate | during `make upgrade TO=v2`: a gap with "unreachable" traffic, then v2 only |
| S4 | Dashboard, Rolling Update | during `make upgrade TO=v2`: royalblue **and** mediumseagreen boxes serving at the same time, no errors |
| S5 | Dashboard, Rolling Update with v4 | `make upgrade TO=v4`: the purple pod never becomes ready and v1 keeps serving (then `make undo`) |
| S6 | Dashboard, Blue/Green | after `make bg-deploy-green`: green pods ready but "no traffic"; then after `make bg-switch`: 100% green |
| S7 | Dashboard, Canary | `make canary-deploy TO=v2`: about 10% of traffic on v2; then `make canary-30`: about 30% |
| S8 | Dashboard, bad canary | `make canary-deploy TO=v3`: red ring on the orange pod, errors in the traffic bar; then `make canary-abort` |
| S9 | `make e2e` | the terminal ends with `ALL STRATEGIES PASSED` |

The connection badge at the top of the dashboard must say **live** in every dashboard screenshot.

### Solution table (copy this into your README and fill it in)
Number the problems in the order **you** found them.

| Problem # | File | Line(s) | What was wrong | How I fixed it | How I found it (command / symptom) |
|---|---|---|---|---|---|
| 1 | frontend/package.json | 8 | The build script ran `vite build --outDir build`, so the bundle went to `/web/build`, but `dashboard/Dockerfile` copies `/web/dist`. | Changed `--outDir build` to `--outDir dist`. `dist` is Vite's default and is also what the Dockerfile and `.dockerignore` expect. | `make up` → dashboard image build failed at `COPY --from=web /web/dist /static`: `"/web/dist": not found`. The `npm run build` log showed `build/index.html`. |
| 2 | Makefile | 9 | `NS ?= color-demos`, but every manifest, the docs and the e2e test use the namespace `color-demo`. kubectl refused to apply objects whose `metadata.namespace` differed from `-n`. | Changed it to `NS ?= color-demo`. The manifests were left as they are, because the namespace must not be renamed. | `make up` → `kubectl -n color-demos apply -f k8s/base/` → `the namespace from the provided object "color-demo" does not match the namespace "color-demos"` |
| 3 | dashboard/Dockerfile | 27-28 | `ENV LISTEN=:8081` / `EXPOSE 8081` made the Go server listen on 8081, but the Deployment's `containerPort: 8080` (named `http`) is what the readiness probe and the Service `targetPort: http` use. The probe got `connection refused` and the pod never became Ready. | Set `LISTEN=:8080` and `EXPOSE 8080`, so the image matches the port the Deployment declares. | `make dashboard` → `rollout status` timed out. `kubectl -n color-demo get pods` → `0/1 Running`. `describe pod` → `Readiness probe failed: Get "http://10.244.2.3:8080/healthz": connect: connection refused`. `kubectl logs` → `dashboard on :8081`. |
| 4 | dashboard/Dockerfile | 27 | `ENV STATIC_DIR=/web`, but line 26 copies the built frontend to `/static`. `/web` only exists in the node build stage, not in the final distroless image, so the server had no files to serve. | Set `STATIC_DIR=/static`, the folder the frontend is actually copied to. | Reading the Dockerfile while fixing #3: `COPY --from=web /web/dist /static` vs `ENV STATIC_DIR=/web`. The symptom is a 404 on `/` instead of the dashboard page. |
| 5 | kind/cluster.yaml | 12 | `extraPortMappings.containerPort: 30008`: Docker forwarded localhost:30080 to port 30008 inside the node, but the dashboard Service's `nodePort` is 30080. Nothing listened on 30008, so the connection was reset. | Set `containerPort: 30080` to match the Service's nodePort, then recreated the cluster (`make cluster-down && make up`), because port mappings are only applied at cluster creation. | Browser → `ERR_CONNECTION_RESET` on http://localhost:30080. `docker ps` → `0.0.0.0:30080->30008/tcp`, but `kubectl get svc color-dashboard` → `80:30080/TCP`. |
| 6 | frontend/src/socket.ts | 4-5 | `wsUrl` built the WebSocket address from `location.hostname`, which drops the port. On http://localhost:30080 it connected to `ws://localhost/ws` (port 80) instead of `ws://localhost:30080/ws`, so the badge never became "live". | Used `location.host` (hostname **plus** port) in both the `Pick<Location, ...>` type and the template string. It still works behind an ALB on 80/443, where `host` has no port. | Browser DevTools Console: `WebSocket connection to 'ws://localhost/ws' failed: ... Unexpected response code: 404`. The page itself was on port 30080. |
| 7 | backend/Dockerfile | 31 | `ENTRYPOINT ["/color-backend"]`, but line 25 copies the binary to `/app/color-backend`. The container could not start, so every backend pod went into CrashLoopBackOff. | Set `ENTRYPOINT ["/app/color-backend"]` to match the COPY destination. | `make rolling-start` → `exceeded its progress deadline`. `kubectl get pods` → `CrashLoopBackOff`. `kubectl describe pod` → `exec: "/color-backend": stat /color-backend: no such file or directory` |
| 8 | backend/config.go | 24 | The default `PORT` was `"8000"`, but the Deployments (`containerPort: 8080`), probes, Services (`targetPort: http`), the dashboard's `BACKEND_PORT=8080` and the Dockerfile's `EXPOSE 8080` all expect 8080. Probes and traffic would hit a closed port. | Changed the default to `"8080"`. | `docker run --rm test-backend` → log `listening on :8000`, while the manifests say `containerPort: 8080`. |
| 9 | backend/Dockerfile | 23 | `ENV ... COLOUR=${COLOR}`: the build arg was stored in an env var named `COLOUR`, but `config.go` reads `getenv("COLOR")`. Every version fell back to the default royalblue, so v1–v4 all looked the same. | Renamed it to `COLOR=${COLOR}` in the `ENV` line. The Go code, Makefile build args and docs all use `COLOR`. | `docker build --build-arg COLOR=mediumseagreen backend && docker run --rm test-backend` → log still said `(royalblue)`. After the fix it says `(mediumseagreen)`. |
| 10 | k8s/strategies/rolling/deployment.yaml | 46 | The readiness probe used `path: /ready`, but the backend only serves `/readyz`, as do all the other strategy manifests. The probe got 404, so no pod ever became Ready and the rollout hit its progress deadline. | Changed the probe path to `/readyz`. | `make rolling-start` → `exceeded its progress deadline`. Pods `0/1 Running`. `kubectl describe pod` → `Readiness probe failed: HTTP probe failed with statuscode: 404`. `port-forward` + `curl /ready` → 404, `curl /readyz` → 200. |
| 11 | k8s/base/10-dashboard-rbac.yaml | 19 | The Role `pod-reader` only allowed `get` and `list` on pods. The dashboard uses an informer, which lists once and then keeps a **watch** stream open, so without `watch` its pod cache can never stay up to date. The architecture doc requires get, list and watch. | Set `verbs: ["get", "list", "watch"]`. | The dashboard showed 0 pods while backend pods were running (`curl localhost:30080/api/state` → `"pods":[]`). `kubectl auth can-i watch pods --as=system:serviceaccount:color-demo:color-dashboard` → `no`. |
| 12 | k8s/base/10-dashboard-rbac.yaml | 33 | The RoleBinding's `roleRef.name: pods-reader` points at a Role that does not exist; the Role is called `pod-reader`. Kubernetes accepts a binding like this silently, and it grants nothing, so the dashboard's ServiceAccount could not even `list` pods. | Set `roleRef.name: pod-reader`. `roleRef` cannot be changed on an existing binding, so I deleted the old RoleBinding before re-applying (`make dashboard`). | `kubectl -n color-demo auth can-i list pods --as=system:serviceaccount:color-demo:color-dashboard` → `no - RBAC: role.rbac.authorization.k8s.io "pods-reader" not found` |
| 13 | dashboard/main.go | 52-54 | Wrong order: `factory.Start()` and `WaitForCacheSync()` were called **before** `factory.Core().V1().Pods().Lister()`. A SharedInformerFactory only starts informers that were requested before `Start()`, so the pod informer was never started. Its cache stayed empty and the dashboard always showed 0 pods, with no error in the log. | Moved `podLister := factory.Core().V1().Pods().Lister()` above `factory.Start(ctx.Done())`, so the pod informer is registered, then started and synced. | Backend pods were `1/1 Running`, but `curl localhost:30080/api/state` → `"pods":[]`, and `kubectl logs deploy/color-dashboard` showed no error. I read `dashboard/main.go` section 2 and compared it with how client-go informer factories work. |
| 14 | k8s/base/20-dashboard.yaml | 38 | `TARGET_URL=http://color-backend:8080/api/color`, but the `color-backend` Service listens on port **80** and forwards to the pods' 8080. Nothing listens on Service port 8080, so every traffic probe failed. | Set `TARGET_URL` to `http://color-backend/api/color` (port 80), which matches the Services, `docs/architecture.md` and the default in `dashboard/config.go`. `BACKEND_PORT=8080` stays, because that one is for direct pod-IP probes. | Dashboard traffic bar showed 100% `unreachable` while all pods were Ready with 0 hits. `kubectl get svc color-backend` → `80/TCP`; `kubectl get endpoints color-backend` → `<podIP>:8080`. |
| 15 | backend/app.go | 49 | The error check was inverted: `if a.random() > a.cfg.ErrorRate`. `random()` is in [0,1), so with `ERROR_RATE=0` (v1, v2) almost **every** request returned HTTP 500, and v3 (`0.3`) failed about 70% instead of 30%. | Changed it to `if a.random() < a.cfg.ErrorRate`: an error happens with probability ErrorRate, so 0% for v1/v2 and about 30% for v3. | After fix #14 the traffic bar showed `v1 ... "count":100,"errors":100`, with a red ring on every pod. `curl` on a v1 pod returned `500 {"error":"simulated failure"}` even though v1 is built with `ERROR_RATE=0`. |
| 16 | frontend/src/group.ts | 17, 21 | `groupByVersion` used `p.name` as the map key. Every pod name is unique, so each pod got its own panel (six "v1 · 1/1 ready" panels) instead of one panel per version ("v1 · 6/6 ready"). | Used `p.version` as the key in both `groups.get(...)` and `groups.set(...)`. | Dashboard showed one panel per pod, although `/api/state` listed 6 pods all with `"version":"v1"`. I read `groupByVersion` and saw it grouped by name. |
| 17 | k8s/strategies/blue-green/service.yaml | 18 | The live Service selected `slot: green` from the start. After `make bg-start` only blue pods exist, so the Service had no endpoints (100% unreachable). After `make bg-deploy-green`, users would get green **before** the switch, which defeats Blue/Green. | Set the initial selector to `slot: blue`. Blue is live, green stays idle, and `make bg-switch` patches the selector to `green`. | `make bg-start` → dashboard 100% `unreachable`, `kubectl get endpoints color-backend` empty, while blue pods were Ready. The Service selector said `slot: green`. |
| 18 | k8s/strategies/canary/service.yaml | 16 | The canary Service selector included `track: stable`, so it only ever routed to stable pods. Canary pods (`track: canary`) never got traffic: 0% instead of ~10/30/50%, and a bad v3 canary could never show errors. | Removed `track: stable` from the selector. It is now only `app: color-backend`, which both tracks share, so traffic splits by replica ratio (9:1 ≈ 10%). | `make canary-deploy TO=v2` → v2 pod Ready but "no traffic", traffic bar 100% v1. `kubectl get endpoints color-backend` did not include the canary pod IP. |
| 19 | k8s/strategies/canary/deployment-canary.yaml | 28 | The canary container was named `canary`, but `make canary-deploy` runs `kubectl set image deploy/color-backend-canary app=color-backend:$(TO)`, and every other Deployment names its container `app`. set-image failed, so `TO=v3` (the bad canary) could never be deployed. | Renamed the container to `app`. | `make canary-deploy TO=v3` → `error: unable to find container named "app"`. `kubectl get deploy color-backend-canary -o jsonpath='{..containers[*].name}'` → `canary`. |

### My screenshots

**S1: `make up` finishes with `Dashboard ready`**
![S1](screenshots/S1-make-up.png)

**S2: `kubectl get pods,svc -n color-demo`, dashboard pod `1/1 Running`**
![S2](screenshots/S2-pods-svc.png)

**S3: Recreate, `make upgrade TO=v2`: downtime gap (91% unreachable, all v2 pods Starting), then v2 only**
![S3a](screenshots/S3a-recreate-gap.png)
![S3b](screenshots/S3b-recreate-v2.png)

**S4: Rolling Update, `make upgrade TO=v2`: v1 (royalblue) and v2 (mediumseagreen) serving at the same time, no errors**
![S4](screenshots/S4-rolling.png)

**S5: Rolling Update, `make upgrade TO=v4`: the purple v4 pod never becomes ready, v1 keeps serving 100% (then `make undo`)**
![S5](screenshots/S5-rolling-v4-stuck.png)

**S6: Blue/Green: after `make bg-deploy-green`, green is ready but "no traffic"; after `make bg-switch`, 100% green**
![S6a](screenshots/S6a-bg-green-idle.png)
![S6b](screenshots/S6b-bg-switched.png)

**S7: Canary: `make canary-deploy TO=v2` gives ~10% on v2 (12%); `make canary-30` gives ~30% (28%)**
![S7a](screenshots/S7a-canary-10.png)
![S7b](screenshots/S7b-canary-30.png)

**S8: Bad canary: `make canary-deploy TO=v3` puts a red ring on the orange pod with errors in the traffic bar; then `make canary-abort`, back to v1**
![S8a](screenshots/S8a-canary-v3-errors.png)
![S8b](screenshots/S8b-canary-aborted.png)

**S9: `make e2e` ends with `ALL STRATEGIES PASSED`**
![S9](screenshots/S9-e2e-passed.png)

### Grading
| What | Marks |
|---|---|
| Each correctly found **and** correctly fixed problem, explained in the table | 4 × 19 = 76 |
| Screenshots S1 to S9, all showing a working live system | 24 |
| **Total** | **100** |

All 19 problems fixed and every screenshot showing a working system = **100%**. A problem listed without a correct fix, or a fix without an explanation, does not count.

---

## User guide (how the project works when it is fixed)

## Prerequisites
| Tool | Version | Check |
|---|---|---|
| Docker | running daemon | `docker ps` |
| Go | 1.26 | `go version` |
| Node.js | 24 | `node --version` |
| kubectl | any recent | `kubectl version --client` |
| make | any | `make --version` |
| jq | any (used by `make e2e`) | `jq --version` |
| kind | v0.33.0 | `kind version` |

If `kind` is missing, install it with Go:

```bash
make kind-install      # runs: go install sigs.k8s.io/kind@v0.33.0
```

Make sure `$(go env GOPATH)/bin` is in your `PATH`.

## Quick start
```bash
make up                # kind cluster + all images + dashboard (first run: a few minutes)
make open              # prints http://localhost:30080 (and tries to open a browser)
make rolling-start     # deploy v1 x6 with a rolling-update Deployment
make upgrade TO=v2     # roll out v2 and watch the boxes change
```

Open http://localhost:30080 before you run the last two commands. When everything works you will see six royalblue boxes turn into six mediumseagreen boxes, one by one, with no errors.

## The four images
All four images are built from one Dockerfile with different build arguments.

| Image | Color | Behaviour | Lesson |
|---|---|---|---|
| `color-backend:v1` | royalblue | healthy | baseline |
| `color-backend:v2` | mediumseagreen | healthy | normal upgrade |
| `color-backend:v3` | darkorange | 30% HTTP 500, but passes readiness | readiness is not correctness; a bad canary |
| `color-backend:v4` | mediumpurple | never ready | stuck rollout; `maxUnavailable: 0` protects users |

## Command cheat-sheet
Run `make help` to list every target. In the tables, `$KUBECTL` means:

```bash
export KUBECTL="kubectl --context kind-deploy-demo -n color-demo"
```

### Cluster, images and dashboard
| make target | What it does | Raw command |
|---|---|---|
| `make up` | cluster + images + dashboard | `make cluster-up load dashboard` |
| `make cluster-up` | create the kind cluster (skipped if it exists) | `kind create cluster --config kind/cluster.yaml` |
| `make cluster-down` | delete the cluster | `kind delete cluster --name deploy-demo` |
| `make images` | build all images | `docker build -t color-backend:v1 ...` (see `make image-backend`, `make image-dashboard`) |
| `make load` | copy images into the kind nodes | `kind load docker-image --name deploy-demo color-backend:v1 color-backend:v2 color-backend:v3 color-backend:v4 color-dashboard:dev` |
| `make dashboard` | deploy or redeploy the dashboard | `$KUBECTL apply -f k8s/base/`<br>`$KUBECTL rollout restart deploy/color-dashboard`<br>`$KUBECTL rollout status deploy/color-dashboard --timeout=120s` |
| `make status` | show deployments, replicasets, pods, services | `$KUBECTL get deploy,rs,pods,svc -o wide` |
| `make reset` | remove the demo app, keep the dashboard | `$KUBECTL delete deploy,svc -l app=color-backend --ignore-not-found` |

### Recreate
| make target | Raw command |
|---|---|
| `make recreate-start` | `make reset`, then `$KUBECTL apply -f k8s/strategies/recreate/` and `$KUBECTL rollout status deploy/color-backend --timeout=180s` |
| `make upgrade TO=v2` | `$KUBECTL set image deploy/color-backend app=color-backend:v2`<br>`$KUBECTL annotate deploy/color-backend kubernetes.io/change-cause="upgrade to v2" --overwrite`<br>`$KUBECTL rollout status deploy/color-backend --timeout=180s` |
| `make history` | `$KUBECTL rollout history deploy/color-backend` |
| `make undo` | `$KUBECTL rollout undo deploy/color-backend`<br>`$KUBECTL rollout status deploy/color-backend --timeout=180s` |

### Rolling Update
`upgrade`, `history` and `undo` are the same targets as for Recreate.

| make target | Raw command |
|---|---|
| `make rolling-start` | `make reset`, then `$KUBECTL apply -f k8s/strategies/rolling/` and `$KUBECTL rollout status deploy/color-backend --timeout=180s` |
| `make upgrade TO=v2` (or `v3`, `v4`) | `$KUBECTL set image deploy/color-backend app=color-backend:v2` + `annotate` + `rollout status` (see above) |
| `make history` | `$KUBECTL rollout history deploy/color-backend` |
| `make undo` | `$KUBECTL rollout undo deploy/color-backend` + `rollout status` |

### Blue/Green
| make target | Raw command |
|---|---|
| `make bg-start` | `make reset`, then `$KUBECTL apply -f k8s/strategies/blue-green/deployment-blue.yaml -f k8s/strategies/blue-green/service.yaml` and `$KUBECTL rollout status deploy/color-backend-blue --timeout=180s` |
| `make bg-deploy-green` | `$KUBECTL apply -f k8s/strategies/blue-green/deployment-green.yaml -f k8s/strategies/blue-green/service-preview.yaml` and `$KUBECTL rollout status deploy/color-backend-green --timeout=180s` |
| `make bg-switch` | `$KUBECTL patch service color-backend -p '{"spec":{"selector":{"app":"color-backend","slot":"green"}}}'` |
| `make bg-rollback` | `$KUBECTL patch service color-backend -p '{"spec":{"selector":{"app":"color-backend","slot":"blue"}}}'` |
| `make bg-retire-blue` | `$KUBECTL scale deploy/color-backend-blue --replicas=0` |

### Canary
| make target | Raw command |
|---|---|
| `make canary-start` | `make reset`, then `$KUBECTL apply -f k8s/strategies/canary/deployment-stable.yaml -f k8s/strategies/canary/service.yaml` and `$KUBECTL rollout status deploy/color-backend-stable --timeout=180s` |
| `make canary-deploy TO=v2` (or `TO=v3`) | `$KUBECTL apply -f k8s/strategies/canary/deployment-canary.yaml`<br>`$KUBECTL set image deploy/color-backend-canary app=color-backend:v2`<br>`$KUBECTL scale deploy/color-backend-stable --replicas=9`<br>`$KUBECTL scale deploy/color-backend-canary --replicas=1`<br>`$KUBECTL rollout status deploy/color-backend-canary --timeout=180s` |
| `make canary-30` | `$KUBECTL scale deploy/color-backend-canary --replicas=3`<br>`$KUBECTL rollout status deploy/color-backend-canary --timeout=180s`<br>`$KUBECTL scale deploy/color-backend-stable --replicas=7` |
| `make canary-50` | `$KUBECTL scale deploy/color-backend-canary --replicas=5`<br>`$KUBECTL rollout status deploy/color-backend-canary --timeout=180s`<br>`$KUBECTL scale deploy/color-backend-stable --replicas=5` |
| `make canary-promote TO=v2` | `$KUBECTL set image deploy/color-backend-stable app=color-backend:v2`<br>`$KUBECTL scale deploy/color-backend-stable --replicas=9`<br>`$KUBECTL rollout status deploy/color-backend-stable --timeout=300s`<br>`$KUBECTL scale deploy/color-backend-canary --replicas=0` |
| `make canary-abort` | `$KUBECTL scale deploy/color-backend-stable --replicas=9`<br>`$KUBECTL rollout status deploy/color-backend-stable --timeout=180s`<br>`$KUBECTL scale deploy/color-backend-canary --replicas=0` |

Abort order matters: restore stable capacity **first**, then remove the canary.

## Reading the dashboard
**Pod boxes.** Each box is one backend pod. The color is the version.

| What you see | Meaning |
|---|---|
| Dashed outline | **Pending**: the pod exists but is not running yet |
| Animated stripes | **Starting**: running but not ready (receives no traffic) |
| Solid color | **Ready** and serving traffic |
| Dimmed, with a "no traffic" badge | Ready, but receives no traffic (for example the idle green slot) |
| Faded and a bit smaller | **Terminating** |
| Red ring | The pod is returning errors (HTTP 500) |

**Panel header.** `v2 · 3/4 ready · 40% of traffic` means 3 of 4 pods of version v2 are Ready, and v2 answered 40% of recent requests.

**Traffic bar.** It shows who answered the **last 100 requests**. The dashboard sends 20 requests per second through the Service named `color-backend`, so the bar covers about 5 seconds and always lags a little. A segment called **unreachable** means no pod answered.

**Event log.** A list of changes, built in the browser by comparing snapshots: `+ pod created`, `Starting → Ready`, `- pod removed`, `traffic: v2 now serves 60%`.

Details: [docs/architecture.md](docs/architecture.md).

## Project layout
```
.
├── README.md
├── Makefile                           # every command used in this assignment
├── kind/cluster.yaml                  # kind cluster: 1 control plane + 2 workers
├── backend/                           # color API (Go, standard library only)
│   ├── config.go  app.go  main.go
│   └── Dockerfile
├── dashboard/                         # in-cluster watcher + WebSocket server (Go)
│   ├── main.go  config.go
│   ├── internal/traffic/   window.go prober.go
│   ├── internal/pods/      status.go identity.go
│   ├── internal/state/     snapshot.go
│   ├── internal/hub/       hub.go
│   ├── internal/server/    server.go
│   └── Dockerfile                     # builds frontend + dashboard into one image
├── frontend/                          # Vite + TypeScript page
│   └── src/ types.ts format.ts group.ts events.ts render.ts socket.ts main.ts style.css
├── k8s/
│   ├── base/ 00-namespace.yaml 10-dashboard-rbac.yaml 20-dashboard.yaml
│   └── strategies/
│       ├── recreate/   deployment.yaml service.yaml
│       ├── rolling/    deployment.yaml service.yaml
│       ├── blue-green/ deployment-blue.yaml deployment-green.yaml service.yaml service-preview.yaml
│       └── canary/     deployment-stable.yaml deployment-canary.yaml service.yaml
├── scripts/e2e.sh                     # end-to-end test of every strategy
└── docs/architecture.md               # how the system is supposed to work
```

## End-to-end test
```bash
make e2e      # drives every strategy on the live cluster and checks /api/state
```

`make e2e` needs `make up` first, plus `curl` and `jq`. When everything is fixed it ends with `ALL STRATEGIES PASSED`.

## Clean up
```bash
make reset          # remove the demo app, keep the dashboard (between strategies)
make cluster-down   # delete the whole kind cluster
```
