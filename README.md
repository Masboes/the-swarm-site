# the-swarm-site

Static landing page + install script for [agent-swarm](https://github.com/Masboes/agent-swarm), served at **https://theswarm.boezer.ai**.

## Layout

```
public/
├── index.html  → theswarm.boezer.ai/         (landing page)
├── install     → theswarm.boezer.ai/install  (curl | bash entrypoint)
└── _headers    → Cloudflare Pages header overrides (install served as text/plain)
```

## Deploy

This repo is deployed via **Cloudflare Pages** with:

- Build command: *(none — static)*
- Build output directory: `public`
- Custom domain: `theswarm.boezer.ai`

To set up:

1. **Cloudflare Pages → Create project → Connect to Git → `Masboes/the-swarm-site`**.
   * Framework preset: *None*.
   * Build command: *empty*.
   * Build output directory: `public`.
2. After first deploy succeeds, **Custom domains → Set up a custom domain → `theswarm.boezer.ai`**. Cloudflare auto-provisions the cert and DNS row (since `boezer.ai` is on the same account).
3. Re-deploys happen automatically on `git push` to `main`.

That's it. No `cloudflared` daemon, no always-on host, no DNS hand-editing.

## Local preview

```bash
cd public && python3 -m http.server 8080
# open http://localhost:8080/
# install script is at http://localhost:8080/install
```

## What the install does

The user runs:

```bash
curl -fsSL https://theswarm.boezer.ai/install | bash
```

The script:

1. Checks for `docker`, `gh`, `git`, `python3`, `perl`, `bash`.
2. Checks `gh auth status` — fails clearly if the user isn't authenticated.
3. `gh repo clone Masboes/agent-swarm ~/.agent-swarm/src` (private repo, requires the user's gh account to have read access). Re-runs do `git pull` instead.
4. Runs the repo's own `install.sh` which builds the Docker image and symlinks the wrapper to `~/.local/bin/agent-swarm`.

No tokens or secrets in this repo. Everything sensitive lives in the user's gh CLI + their own `~/.agent-swarm/.env`.

## License

MIT.
