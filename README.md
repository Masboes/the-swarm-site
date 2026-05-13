# the-swarm-site

Static landing page + install script for [agent-swarm](https://github.com/Masboes/agent-swarm), served at **https://projects.boezer.ai/the-swarm**.

## Layout

```
public/
├── index.html  → projects.boezer.ai/the-swarm/         (landing page)
├── install     → projects.boezer.ai/the-swarm/install  (curl | bash entrypoint)
└── _headers    → Cloudflare Pages header overrides (kept for Pages compat;
                  the production deploy uses nginx instead, see below)
```

## How it's deployed

Hosted from `boezer-server` (Mathijs's Ubuntu box) via the existing
`coreswift` Cloudflare Tunnel. Pattern matches the other `/opt/*` projects:

```
boezer-server:/opt/projects/
├── docker-compose.yml          (nginx:alpine on 127.0.0.1:8085)
├── nginx.conf
└── dist/
    └── the-swarm/              ← this repo's public/ contents go here
        ├── index.html
        └── install
```

The tunnel config (`/opt/onboarding/cloudflared.prod.yml`) has an ingress
rule routing `projects.boezer.ai → http://localhost:8085`. The DNS for
`projects.boezer.ai` is a CNAME to the tunnel.

## Updating the site

```bash
# from this repo, on your laptop:
scp public/index.html public/install boezer-server:/opt/projects/dist/the-swarm/
```

That's it. The container has the `dist/` directory mounted live — no
restart needed.

A future improvement would be a webhook or cron-based `git pull` on the
server so pushes to `Masboes/the-swarm-site` auto-sync. Not set up yet.

## Local preview

```bash
cd public && python3 -m http.server 8080
# open http://localhost:8080/
```

## What the install does

The user (or their Claude session) runs:

```bash
curl -fsSL https://projects.boezer.ai/the-swarm/install | bash
```

The script:

1. Checks for `docker`, `gh`, `git`, `python3`, `perl`, `bash`.
2. Checks `gh auth status` — fails clearly if the user isn't authenticated.
3. `gh repo clone Masboes/agent-swarm ~/.agent-swarm/src` (private repo,
   requires the user's gh account to have read access). Re-runs do `git
   pull` instead.
4. Runs the repo's own `install.sh` which builds the Docker image and
   symlinks the wrapper to `~/.local/bin/agent-swarm`.

No tokens or secrets in this repo. Everything sensitive lives in the
user's gh CLI auth and their own `~/.agent-swarm/.env`.

## License

MIT.
