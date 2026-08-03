# MyServer

A home services host: one nginx **edge proxy** publishing a single port on
`127.0.0.1:8080`, with every other service hidden behind it on a private
Docker network.

```
browser ──► 127.0.0.1:8080 ──► [edge] ──► [dashboard]
                                  └────► (future services)
```

---

## Nothing is installed yet

You need **Docker Desktop for Windows** (includes the `docker` CLI, Compose v2,
and a Linux VM via WSL2). I have not installed it and will not without your
say-so. Once it's running:

```powershell
cd C:\Users\Igor Tomasi\dev\MyServer
docker compose config          # validate — changes nothing
docker compose up -d           # pulls nginx:1.27-alpine, starts both services
docker compose ps              # should show both as "healthy"
```

Then open <http://127.0.0.1:8080>. Health check: <http://127.0.0.1:8080/healthz>.

```powershell
docker compose logs -f edge    # live JSON logs
docker compose down            # stop and remove containers
```

---

## The concepts, briefly

### Ports

A port is a number (0–65535) that identifies *which program* on a machine gets
an incoming packet. `127.0.0.1:8080` means "port 8080, loopback interface" —
only this machine can reach it. `0.0.0.0:8080` means every network interface,
which is how home servers accidentally become public.

Three separate port layers exist here, and confusing them is the most common
beginner bug:

| Layer | Example | Who sees it |
|---|---|---|
| Container-internal | nginx listens on `80` | only inside the container |
| Compose network | `dashboard:80` | other containers on `webnet` |
| Published to host | `127.0.0.1:8080:80` | your machine |

Only the edge publishes. `dashboard` has no `ports:` line at all — that is the
whole security model in one detail.

### Docker

- **Image** — an immutable, layered filesystem + default command. `nginx:1.27-alpine`.
- **Container** — a running instance of an image. Disposable; assume it dies.
- **Volume / bind mount** — the only place data survives a container. Here the
  configs are mounted `:ro` (read-only) so a compromised container can't rewrite them.
- **Network** — `webnet` is a private bridge. Containers resolve each other by
  service name via Docker's DNS at `127.0.0.11`.
- **Compose** — declares the whole set in one YAML file so `up -d` reproduces it.

Pin image tags (`1.27-alpine`, not `latest`) so a rebuild next month gives you
the same server you tested.

### Security

Applied in this repo:

- Bind to loopback only, publish exactly one port.
- No `ports:` on internal services.
- `no-new-privileges:true` — blocks privilege escalation via setuid binaries.
- Read-only config mounts.
- `server_tokens off` — don't leak the nginx version to scanners.
- Rate limiting (20 req/s per IP) and a body-size cap.
- Log rotation caps, so logs can't fill the disk.
- Secrets in `.env` (gitignored), never in the compose file or image.

Not yet applied, and needed *before* anything faces the internet: TLS
certificates, authentication in front of the services, a non-root user in the
container, `read_only: true` root filesystems, and a patching routine.

The rule worth internalizing: **exposure is the risk**. A service on loopback
with a known CVE is a nuisance; the same service on a public IP is an incident.

### Hosting

Where the thing runs, with the trade-off being who handles failures:

- **Self-hosted** (this, your PC) — free, full control, you are the ops team, and
  it's offline when the machine sleeps.
- **VPS** (Hetzner, DigitalOcean, ~$5/mo) — you get a raw Linux box and a public
  IP; you still patch the OS. The natural next step for this exact stack.
- **Managed/PaaS** (Fly.io, Railway, Cloud Run) — you hand over a container, they
  handle uptime; less control, more cost.

The same `docker-compose.yml` runs on all three. That portability is the point.

### Deployment

Getting a new version running without breaking things:

1. Change a config file.
2. `docker compose config` — validate the YAML.
3. `docker compose up -d` — Compose recreates only what changed.
4. Healthchecks confirm the new container is actually serving.
5. Broken? Revert the file and `up -d` again.

Because the config lives in git and the image tag is pinned, "roll back" is just
"check out the previous commit". That's the real reason to keep this folder in
version control. Later steps: build your own images with a `Dockerfile`, then a
CI pipeline that builds and pushes on merge.

### Governance

The boring discipline that keeps a hobby server from becoming a liability:

- **Version control** — this folder in git; every change reviewable.
- **Secrets policy** — `.env` gitignored, `.env.example` documents the shape.
- **Naming and layout** — one folder per service under `services/`.
- **Documented ownership** — for one person that's this README; for a team it's
  who may deploy and who approves exposure changes.
- **Patch cadence** — decide now, e.g. bump image tags monthly.
- **Backups** — anything in a volume needs a restore you've actually tested.
- **Data rules** — retention, and what is never allowed on this host.

### Tracing / observability

Three levels, from cheapest:

- **Logs** — what happened. The edge emits structured JSON with a `trace_id`
  per request, forwarded downstream as `X-Request-Id`, so one ID stitches a
  request across containers. Already working here.
- **Metrics** — aggregates over time (request rate, error rate, latency).
  Prometheus + Grafana, both containers you'd add to this compose file.
- **Traces** — a timed tree of spans across services. OpenTelemetry collector +
  Jaeger. Worth it once you have several services calling each other.

Start with logs. Add metrics when you want alerts. Add traces when "which service
is slow?" stops being obvious.

### Local AI

Running a model on your own hardware: no per-token cost, data never leaves the
machine, works offline — in exchange for weaker models and your GPU/RAM as the
ceiling.

- **Ollama** is the usual entry point: pull a model, get an OpenAI-compatible
  HTTP API on port `11434`. Runs fine as a container.
- **VRAM is the constraint.** Roughly: a 7–8B model quantized to 4-bit needs
  ~5–6 GB; 13B needs ~10 GB; 70B needs ~40 GB+ or it spills to CPU and crawls.
- It slots into this stack as just another service on `webnet`, with an
  `edge` route in front of it — same pattern as the dashboard.
- Keep it off any public interface. An open inference endpoint is free compute
  for whoever finds it.

---

## Layout

```
MyServer/
├─ docker-compose.yml          # the stack definition
├─ .env.example                # config template (copy to .env)
├─ .gitignore                  # keeps secrets out of git
├─ edge/
│  └─ nginx.conf               # reverse proxy, JSON logs, rate limiting
└─ services/
   └─ dashboard/
      ├─ nginx.conf            # static file server, internal only
      └─ html/index.html
```

## Adding a service

1. Copy the commented `notes:` block in `docker-compose.yml`, rename it.
2. Create `services/<name>/`.
3. Add a matching `location /<name>/ { ... }` in `edge/nginx.conf`.
4. `docker compose up -d`.

No new host ports — everything stays behind the edge.
