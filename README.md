# IllumioEats

A small multi-tier Kubernetes demo app for Illumio microsegmentation demos —
vote for your favorite restaurant, watch traffic flow live, and toggle a
synthetic traffic generator on demand.

Single self-contained manifest, no image builds or container registry
required — every tier injects its application code via a `ConfigMap` into a
stock base image (`python:3.12-slim`, `nginx:1.27-alpine`, `redis:7-alpine`,
`postgres:16-alpine`, `alpine:3.20`).

## Credit / origin

This app is a derivative of the classic **[yelb](https://github.com/mreferre/yelb)**
demo application by [mreferre](https://github.com/mreferre) (ui / appserver /
redis / postgres four-tier architecture, vote-and-chart concept, "served by"
hostname display, page view counter).

The Illumio branding (color palette, fonts, logo, "Illumio Restaurant
Picker" framing) and the `com.illumio.app` / `com.illumio.role` annotation
convention are taken from **[alexgoller/illumio-yelb](https://github.com/alexgoller/illumio-yelb)**,
an Illumio-themed fork of yelb maintained by [alexgoller](https://github.com/alexgoller).

Both upstream projects are Apache-2.0 licensed; this repo keeps the same
license (see [LICENSE](LICENSE)). IllumioEats itself was generated for an
on-prem Illumio PCE demo lab and rewritten from scratch as a single Kubernetes
manifest (Flask API instead of Sinatra, two extra tiers, a live service map,
and a UI-driven load generator toggle) rather than reusing the original
source code or container images.

## Architecture

```
                    ┌──────────────┐
        users ────► │ illumioeats- │  nginx, static SPA + reverse proxy
                     │     ui       │  (LoadBalancer, 2 replicas)
                     └──────┬───────┘
                            │ /api/*
                     ┌──────▼───────┐
                     │ illumioeats- │  Flask REST API
                     │    api       │  (2 replicas)
                     └───┬──────┬───┘
                 ┌────────┘     └────────┐
          ┌──────▼──────┐         ┌──────▼──────┐
          │ illumioeats-│         │ illumioeats-│
          │   cache     │         │     db      │  postgres + PVC
          │  (redis)    │         │ (postgres)  │
          └─────────────┘         └──────┬──────┘
                                          │
                                   ┌──────▼───────┐
                                   │ illumioeats- │  drains the
                                   │   worker     │  "orders" queue
                                   └──────────────┘

          ┌──────────────┐
          │ illumioeats- │  optional, toggled from the UI
          │   loadgen    │  generates synthetic traffic
          └──────────────┘
```

6 tiers / containers total:

| Tier | Image | Role |
|---|---|---|
| `illumioeats-ui` | `nginx:1.27-alpine` | Static SPA + reverse proxy to the API (`LoadBalancer`) |
| `illumioeats-api` | `python:3.12-slim` (Flask) | REST API, business logic |
| `illumioeats-cache` | `redis:7-alpine` | Caches the restaurant list (5s TTL), page view counter, loadgen toggle flag |
| `illumioeats-db` | `postgres:16-alpine` | Restaurants + orders, backed by a `local-path` PVC |
| `illumioeats-worker` | `python:3.12-slim` | Background worker draining the `orders` queue |
| `illumioeats-loadgen` | `alpine:3.20` | Generates synthetic traffic against ui/api, **off by default** |

## Features

- **Service Map** panel: live reachability + latency check from the API to
  cache/database. Turns red and pulses if a tier-to-tier flow gets blocked
  (e.g. by an Illumio policy or a Kubernetes `NetworkPolicy`) — distinguishes
  a closed port (`refused`) from a silent policy drop (`blocked`, connection
  timeout with no response).
- **Traffic Generator toggle**: a switch in the UI turns the `loadgen` tier's
  synthetic traffic on/off at runtime (stored as a flag in redis, polled by
  the loadgen container every cycle). Defaults to **off**.
- **Served-by display**: every API response includes the pod name and node
  name that served it (Kubernetes downward API) — refresh a few times to
  watch requests land on different pods/nodes.
- **`com.illumio.app` / `com.illumio.role` annotations** on every
  Deployment, Pod template and Service, following the convention from
  `alexgoller/illumio-yelb`, for Illumio container visibility/PCE mapping.
- Readiness/liveness probes and resource requests/limits on every tier.
- Postgres backed by a PVC (`local-path` storage class) — survives pod
  restarts.

## Deploy

Requires a Kubernetes cluster with a `LoadBalancer` implementation (e.g.
[MetalLB](https://metallb.io/) for on-prem/bare-metal clusters) and a default
`StorageClass` named `local-path` (the default on [k3s](https://k3s.io/)).

```bash
kubectl apply -f illumioeats-app.yaml
kubectl get svc -n illumioeats illumioeats-ui   # EXTERNAL-IP
```

Open `http://<EXTERNAL-IP>` in a browser.

Remove everything:

```bash
kubectl delete -f illumioeats-app.yaml
```

## Notes

- No container registry needed: each tier's source code lives in a
  `ConfigMap` and is `pip install`ed / mounted at container start. This
  keeps the whole app to a single `kubectl apply -f` away from a stock
  cluster, at the cost of a slower cold start per pod (pip install on every
  restart) — fine for a demo, not recommended for production use.
- The Service Map's "blocked" detection is a best-effort heuristic
  (timeout vs. immediate refusal); it is not a substitute for actually
  inspecting policy decisions in the Illumio PCE.
- Default credentials in the manifest (`ILlumio1!` for postgres) are for lab
  use only — change them before using this anywhere that matters.
