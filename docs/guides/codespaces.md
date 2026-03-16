# GitHub Codespaces

PinchTab includes a [devcontainer](https://containers.dev/) configuration so you can develop entirely in your browser using GitHub Codespaces — no local installs required.

## Quick Start

1. Click **Code → Codespaces → Create codespace on `main`** in the GitHub UI.
2. Wait for the container to build (first launch takes ~2–3 minutes).
3. The `postCreateCommand` automatically runs:
   ```
   docker compose up -d
   go build -o pinchtab ./cmd/pinchtab
   ```
4. Verify everything is working:
   ```bash
   ./pinchtab health
   ```

Port **9867** is forwarded automatically. Click the pop-up notification or open the **Ports** tab to get the public URL.

---

## What the devcontainer provides

| Tool | Version | Purpose |
|------|---------|---------|
| Go | 1.23 | Build language |
| Docker-in-Docker | Latest | Run the PinchTab container |
| golangci-lint | Latest | Linting |

The `mcr.microsoft.com/devcontainers/go:1.23` base image also includes `git`, `curl`, and common build tools.

---

## Without Docker

If Docker is unavailable (e.g. you opened the Codespace before the devcontainer was applied), you can still build and run the binary directly:

```bash
# Build the CLI
go build -o pinchtab ./cmd/pinchtab

# Run in headless mode (Chrome must be available or use --no-sandbox)
./pinchtab server
```

To enable Docker, **rebuild the container**: open the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`) and run **Codespaces: Rebuild Container**.

---

## Forwarded Ports

| Port | Service |
|------|---------|
| 9867 | PinchTab HTTP API |

After port forwarding, the public URL looks like:
```
https://<codespace-name>-9867.app.github.dev
```

Use this URL as the `PINCHTAB_URL` in any AI agent or API client.

---

## Limitations

- **Headed mode** (`BRIDGE_HEADLESS=false`) is not supported — Codespaces has no display server.
- **Docker-in-Docker** requires the Codespace to be created or rebuilt with the devcontainer config present. Older Codespaces won't have Docker until rebuilt.
- Resource-heavy workloads (many parallel browser instances) may hit the default Codespaces memory limits.
