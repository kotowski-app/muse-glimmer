# Muse Glimmer 1.5 on AMD Radeon AI PRO R9700

Blasting fast Muse-Glimmer-1.5-30B (IQ4R) served by [StillDeadcode's Radiance engine](https://hub.docker.com/r/stilldeadcode/radiance).

## Features

- 1M context
- Image and video input — BF16 vision tower ships in the model file
- Tool calls — OpenAI-compatible, streaming
- Reasoning — selectable effort (low → xhigh), thinking toggleable per request
- Adaptive speculative decoding — built-in DFlash2 drafter
- Prefix-cache persistence across restarts
- The service starts at boot unless you stopped it

## Performance

Config as shipped, tested as per the [benchmarks methodology](https://github.com/kotowski-app/rpi5-mi50/blob/main/benchmarks/METHODOLOGY.md):

| Depth | PP mean tok/s | TG mean tok/s | Time to first token | Draft acceptance rate |
|---:|---:|---:|---:|---:|
| 0 (ref) | ~2985 | ~266.7 | — | 52.0% |
| 16K | ~2247 | ~75.1 | 8.2 s | 28.9% |
| 32K | ~2111 | ~74.9 | 16.5 s | 33.7% |
| 64K | ~1933 | ~77.3 | 35.0 s | 36.5% |
| 128K | ~1652 | ~66.4 | 80.6 s | 32.3% |
| 256K | ~1290 | ~67.0 | 3 min 25 s | 30.6% |
| 512K | ~881 | ~54.0 | 9 min 58 s | 34.1% |
| 1M | ~547 | ~39.4 | 31 min 53 s | 34.9% |

Conditions: power at the 210 W cap throughout (avg 199.9–209.7 W), junction max 102 °C, VRAM ≤ 28.25 GiB (27.80 GiB held at load), zero GPU resets.

> **Note:** The 210 W cap is a deliberate limit of this setup — it lowers power usage and fan noise. On a machine running the card's default power settings, the numbers above will likely be higher.

## Requirements

- **GPU:** AMD Radeon AI PRO R9700 (32 GiB, gfx1201) — the config holds 27.8 GiB at load (model + 1M-context i8 KV pool).
- **OS:** Ubuntu 24.04.4 LTS, kernel 7.0.0-44-generic or newer (amdgpu driver).
- **RAM:** 96 GB as configured — `prefix-cache-mib: 32768` pre-allocates 32 GiB; lower it if you have less.
- **Disk:** ~30 GB free (22.4 GiB model + 1.5 GB image + save-file headroom).

No ROCm installation — the container is self-contained.

## Setup

1. Install git, Docker and compose (Docker CE from docker.com works too), then log out / back in:

   ```
   sudo apt-get update && sudo apt-get install -y git docker.io docker-compose-v2
   sudo usermod -aG docker $USER
   ```

2. GPU driver — nothing to install; the kernel's amdgpu driver loads automatically. Find your device names:

   ```
   lspci -d 1002:
   ls -l /dev/dri/by-path/
   ```

   `lspci -d 1002:` lists AMD hardware (1002 = AMD's PCI vendor ID); the GPU is the "VGA compatible controller" line (ignore bridges and audio). Its address appears in the by-path listing as `pci-<address>-render -> ../renderD129` — that is your render node: usually `renderD129` on a machine with an iGPU (the iGPU takes D128), `renderD128` on a discrete-only one. `/dev/kfd` has a fixed name and serves all AMD GPUs.

   Confirm both nodes exist as `root:render 660` (substitute your own node number if it differs):

   ```
   ls -l /dev/kfd /dev/dri/renderD129
   ```

   If your node isn't `renderD129`, use your node's name here and in `compose.yaml` (`devices:`). The host user needs no render membership: the container runs as the image's non-root USER 65532 and gets GID 992 (render) via `group_add` in compose.yaml.

3. Clone the repo to /opt — the standard location for third-party add-on software; any directory you own works, just keep ~30 GB free on that filesystem — and download the model (22.4 GiB), then verify the sha256 — expected: `ab4b0d5df3a23d80851ef94325d73519c2d259b972a2940c7cf20bf5e6fb5a09`:

   ```
   sudo mkdir -p /opt/r9700-muse-glimmer && sudo chown "$(id -un):$(id -gn)" /opt/r9700-muse-glimmer
   git clone https://github.com/kotowski-app/r9700-muse-glimmer /opt/r9700-muse-glimmer
   cd /opt/r9700-muse-glimmer
   wget -O models/Muse-Glimmer-1.5-30B-IQ4R.rad \
     "https://huggingface.co/Danielkgr/Muse-Glimmer-1.5-30B-IQ4R-Radiance/resolve/main/Muse-Glimmer-1.5-30B-IQ4R.rad"
   sha256sum models/Muse-Glimmer-1.5-30B-IQ4R.rad
   ```

4. Give `data/` to the engine's user — git doesn't carry ownership, so the cloned directory belongs to you; without this the session save file (written by UID 65532) can't be created:

   ```
   mkdir -p data && sudo chown 65532:65532 data
   ```

5. Start and smoke-test (first run pulls the image — pinned tag+digest; the log shows "loaded on card" after ~10-20 s):

   ```
   docker compose up -d
   docker logs -f radiance-muse
   curl -s http://127.0.0.1:18746/health
   curl -s http://127.0.0.1:18746/v1/chat/completions -H 'Content-Type: application/json' \
     -d '{"model":"muse15","messages":[{"role":"user","content":"Reply with exactly: OK"}],"max_tokens":2048}'
   ```

The API is loopback-only: `http://127.0.0.1:18746/v1`, model id `muse15`.

## Network access

The API binds loopback-only (`127.0.0.1:18746` in compose.yaml). To use it from another machine, put a reverse proxy with TLS in front — don't expose the port directly. With a proxy on a network you control, `server.trusted-proxy: <CIDR>` in `config/config.yaml` makes the engine log real client IPs from `X-Forwarded-For` (attribution only, never access).

Exposing beyond localhost? Require an API key — under `server:` in `config/config.yaml`: `api-key: <key>`, or preferred `api-key-env: RADIANCE_API_KEY`, which reads the key from an environment variable (compose `environment:` or a `.env` file) instead of the config file.

Every request must then carry `Authorization: Bearer <key>` or `X-Api-Key: <key>`, except `/health`, `/v1/health`, `/ping` and the dashboard page. Admin routes (`/admin/*`, `/reset_prefix_cache`, session deletes) require the key whenever the caller isn't loopback.

## Agent config (opencode)

Add the provider to `~/.config/opencode/opencode.jsonc` (merge into an existing config — if you use `enabled_providers`, add `"radiance"` to it), then select **Muse-Glimmer-1.5-30B IQ4R** in opencode:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "enabled_providers": ["radiance"],
  "providers": {
    "radiance": {
      "name": "Radiance",
      "package": "@ai-sdk/openai-compatible",
      "settings": {
        "baseURL": "http://127.0.0.1:18746/v1",
        "apiKey": "none"
      },
      "models": {
        "muse15": {
          "name": "Muse-Glimmer-1.5-30B",
          "limit": { "context": 1048576 },
          "compatibility": { "reasoningField": "reasoning_content" },
          "capabilities": {
            "reasoning": {
              "supported": true,
              "toggle": true,
              "effort": ["low", "medium", "high", "xhigh"]
            }
          }
        }
      }
    }
  }
}
```

If you set an API key (see Network access), put it in `apiKey` instead of `"none"`.

## Controls

- `docker compose up -d` / `down` — manual control. `restart: unless-stopped`: the container returns at boot (unless you stopped it yourself) and after crashes. `stop`/`down` is graceful: it writes the session save to `data/`, and the next start restores it.

## License

This repo ships only the setup — configs and docs, no model and no engine. The files here are released under **GPL-3.0** (see `LICENSE`).

Upstream artifacts are fetched at setup time and stay under their own terms:

- **Model** (`Muse-Glimmer-1.5-30B-IQ4R.rad`): Apache-2.0, plus Meta's Muse Glimmer Usage Policy — `LICENSE` / `USAGE_POLICY.md` in the [HF repo](https://huggingface.co/Danielkgr/Muse-Glimmer-1.5-30B-IQ4R-Radiance).
- **StillDeadcode's Radiance engine**: pulled as a [Docker image](https://hub.docker.com/r/stilldeadcode/radiance) (pinned in `compose.yaml`), never distributed here — its terms are upstream's.