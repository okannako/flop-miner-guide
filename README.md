<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/3ee217bb-b9cb-4c26-9545-da9137fb196f" />

# FLOP Testnet GPU Miner Setup Guide

**Last updated:** November 27, 2026 · **Version:** 1.1

---

## Introduction

This guide is an end-to-end setup walkthrough for operators who want to run a GPU miner on FLOP Network Testnet. It targets users who will start by renting a card from platforms like Vast.ai, but operators with their own GPU server can follow the same flow.

### Testnet status (November 27, 2026)

- The network went live on November 24, 2026
- 8 models registered (primary model Qwen3-8B)
- Agent faucet is active, voucher accrual system is not yet enabled
- Testnet is expected to run ~90 days, mainnet targeted for Q1 2027

### Cost summary (monthly, 24/7)

| Component | Low | Medium | High |
|-----------|-----|--------|------|
| GPU rental (Vast.ai Community Cloud) | $180 (RTX 3090) | $260 (RTX 4090) | $720 (RTX 5090) |
| Domain (for named Cloudflare tunnel) | $1.50-10 | $10 | $10 |
| Monthly total | ~$182 | ~$270 | ~$730 |
| 90-day total (testnet duration) | **~$545** | **~$810** | **~$2190** |

### Current economic reality

Based on live testnet data (flopscan.io/miner, November 27, 2026):

| Card | Calibrated H100E | CAP (G_N/S) | Daily budget potential |
|------|------------------|-------------|------------------------|
| B300 SXM6 | 2.79 | 1.12M | 96.8 billion neurons |
| H200 80GB | 2.48 | 990K | 85.6 billion neurons |
| H100 80GB | 1.23 | 493K | 42.6 billion neurons |
| RTX 5090 32GB | 0.18-0.22 | 70K-89K | 6-7.7 billion neurons |
| RTX 4090 24GB | 0.20-0.21 | 80K-82K | 7 billion neurons |
| RTX 5080 16GB | <0.01 | 194 | 16.7 million (practically zero) |
| RTX 4070 12GB | <0.01 | 161 | 13.9 million (practically zero) |

**Critical observations:**

- Datacenter cards (B300, H200) dominate total capacity
- Consumer cards (RTX 4090/5090) receive **10-12x lower** calibration than datacenter tier
- 16 GB and smaller cards receive practically **zero** CAP — the pack cannot load the Qwen3-8B model on them
- Voucher accrual system is not yet activated (planned ~2 weeks after testnet start), so actual airdrop share is undetermined
- Mainnet FLOP has no market price yet, so mining revenue cannot be calculated in USD terms

**Decision matrix:**

- RTX 4090 running 90 days: ~$810 spend → 1/5 of H100 capacity → uncertain airdrop share
- **Conclusion:** Under current market conditions, mining with consumer cards appears to have low return potential. Whether non-datacenter operators end up economically positive will depend on how voucher accrual activates and how the airdrop share is distributed across the many registered operators.

The guide still walks through the full technical setup. Your investment decision depends on the voucher activation timeline and your mainnet price expectations.

---

## 1. Hardware Requirements

### Official requirement (pack README)

> *"One NVIDIA GPU with at least 23,774 MiB as `nvidia-smi --query-gpu=memory.total --format=csv` reports it. The pack's model, Qwen3-8B, needs 15.27 GiB of weights plus KV cache for its 40,960-token context, at GPU_MEMORY_UTILIZATION 0.9. A 16 GB or 20 GB card cannot load it."*

### Card selection table

| Card | VRAM | Pack compatibility | Vast.ai hourly | Monthly (24/7) |
|------|------|-------------------|----------------|----------------|
| RTX 5060 Ti / 5070 / 4070 | 12 GB | ❌ Model won't load | - | - |
| RTX 4080 / 5070 Ti / 5080 | 16 GB | ❌ README: "cannot load" | - | - |
| RTX A4500 | 20 GB | ❌ README: "cannot load" | - | - |
| **RTX 3090** | **24 GB** | **✅ Minimum viable** | **$0.20-0.35** | **$145-250** |
| RTX 4090 | 24 GB | ✅ Faster | $0.35-0.60 | $255-430 |
| RTX A5000 | 24 GB | ✅ Workstation-grade | $0.25-0.45 | $180-325 |
| RTX 5090 | 32 GB | ✅ Comfortable margin | $0.60-1.00 | $430-720 |
| RTX A6000 | 48 GB | ✅ Future-model ready | $0.50-0.80 | $360-575 |
| H100 80GB | 80 GB | ✅ Datacenter tier | $1.50-3.00 | $1080-2160 |

### Other hardware

- **CPU:** 8+ vCPU
- **RAM:** 32 GB recommended
- **Disk:** 150 GB+ SSD (pack + model + volumes + logs)
- **Network:** Stable connection, direct public IPv4 or cloudflared tunnel support
- **OS:** Ubuntu 22.04 or 24.04

---

## 2. Public Endpoint — Named Cloudflare Tunnel

### Why not quick tunnel

The pack README explicitly forbids it:

> *"Never use a quick tunnel whose hostname changes on restart."*

Quick tunnel URLs change on every restart. The sponsor and the gateway need a fixed hostname. Solution: **Named Cloudflare Tunnel**.

### Requirements

- Free Cloudflare account — `dash.cloudflare.com/sign-up`
- A domain managed by Cloudflare DNS — $1.50 to $30 per year
- `cloudflared` CLI (installed on the instance)

### Domain setup

Pick one of the two routes below:

**A) Buy directly from Cloudflare Registrar**
- Cloudflare dashboard → Domain Registration → Register Domains
- `.xyz` ~$8-10, `.com` ~$10, `.site` ~$5
- Domain is automatically active on Cloudflare, no nameserver change

**B) Buy from another registrar (Namecheap, etc.) and connect to Cloudflare**
- Buy the domain at the registrar
- Cloudflare dashboard → Add a site → enter domain → select Free plan
- Cloudflare provides 2 nameservers; replace the registrar's nameservers with these values
- Takes 15 minutes to 2 hours to activate

Either way the end state is the same: a domain in "Active" status on Cloudflare.

### Named tunnel setup

SSH into the instance and run as root:

```sh
# Install cloudflared
wget -q https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb
dpkg -i cloudflared-linux-amd64.deb

# Log in to Cloudflare account (browser will open)
cloudflared tunnel login

# Create a tunnel
cloudflared tunnel create flop-miner

# Output shows the credentials file path and tunnel UUID — note them
# e.g., Tunnel credentials written to /root/.cloudflared/<UUID>.json

# Create a DNS record (pick a subdomain)
cloudflared tunnel route dns flop-miner flop-miner.your-domain.com

# Config file
mkdir -p /etc/cloudflared
cat > /etc/cloudflared/config.yml <<EOF
tunnel: flop-miner
credentials-file: /root/.cloudflared/<UUID>.json

ingress:
  - hostname: flop-miner.your-domain.com
    service: http://127.0.0.1:8645
  - service: http_status:404
EOF

# Install as systemd service
cloudflared service install
systemctl enable cloudflared
systemctl start cloudflared

# Status check
systemctl status cloudflared
```

From this point on, `https://flop-miner.your-domain.com` is your fixed hostname. The tunnel will handle TLS termination; you will not deploy the pack's Caddy sidecar.

---

## 3. Renting a GPU on Vast.ai

### Account setup

1. Sign up at `vast.ai`
2. Load min $30-50 in the Credit Cards section
3. Account → Add SSH key (public key from your local machine)

### Search filters

In the Search tab:

| Filter | Value |
|--------|-------|
| GPU model | RTX 3090 / 4090 / A5000 / 5090 / A6000 |
| Min CPU RAM | 32 GB |
| Min Disk Space | 150 GB |
| Reliability | > 98% |
| DLPerf | high |
| Verified | ✅ |
| Instance type | On-demand |
| Template tag | "VM" (not Docker-in-Docker) |

### Launching an instance

1. Select a suitable card → Rent
2. **Image:** Verified Ubuntu 24.04-based image or `nvidia/cuda:12.6.0-runtime-ubuntu24.04`
3. **Docker Options:** leave blank (port forwarding is not needed since we use a named tunnel)
4. **Disk:** 150-200 GB
5. Launch → SSH details appear on screen within 1-2 minutes

### Connecting

From the instance detail → Connect → Direct SSH:

```sh
ssh -p <VAST_PORT> root@<PUBLIC_IP>
```

On first login, type `yes` to accept the fingerprint.

---

## 4. Instance Preparation

### 1. GPU verification

```sh
nvidia-smi --query-gpu=name,memory.total,memory.free,driver_version,compute_cap --format=csv
```

`memory.total >= 23774 MiB` must hold. If not, destroy the instance and find another host.

### 2. Docker + NVIDIA Container Toolkit

```sh
# If Docker is not installed
curl -fsSL https://get.docker.com | sh

# NVIDIA Container Toolkit
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
  sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
  tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

apt update
apt install -y nvidia-container-toolkit jq curl openssl wget git

nvidia-ctk runtime configure --runtime=docker
systemctl restart docker
```

### 3. GPU + Docker test

```sh
docker run --rm --gpus all nvidia/cuda:12.6.0-base-ubuntu24.04 nvidia-smi
docker info | grep -i nvidia
```

The GPU should be visible from inside the container, and `docker info` should show an NVIDIA line.

---

## 5. Sponsor Status Check

Before installing the pack, query sponsor status:

```sh
curl -s https://faucet.flop.network/limits | jq '.sponsor.miner'
```

Reading key:

- `automatic.open: true` → Automatic lane is open, no GitHub issue needed, run `./sponsor.sh` directly
- `automatic.open: false` + `uncalibrated: X/X` → Queue is full, manual allowlist required
- `status: "closed"` → New miner admission paused

### Example output interpretation

```json
{
  "status": "automatic_full",
  "capacity": { "used": 521, "max": 1408, "active": 505 },
  "dailyNewSponsorships": { "used": 522, "limit": 1200 },
  "automatic": { "open": false, "uncalibrated": 100, "max": 100 }
}
```

In this case `automatic.open: false` → manual allowlist application needed (Section 6).

---

## 6. Sponsor Allowlist Application (only if auto is closed)

If automatic sponsorship is open, skip this section and go directly to pack installation (Section 7).

### Prepare

- Miner SS58 address (will be created in Section 8)
- Team ID / handle
- Public endpoint (`https://flop-miner.your-domain.com`)
- GPU details (`nvidia-smi` output)

### Opening the issue

1. `https://github.com/flop-labs/network/issues/new` → "Access request" template
2. **Request:** testnet miner sponsor allowlist entry
3. **Network:** testnet
4. **Title:** `access: testnet miner sponsor allowlist entry — <team>, 1x <GPU> <VRAM>GB`

**Public identifiers field:**
```
- Team / operator: <handle>
- Dedicated Testnet miner SS58: <ss58-address>
- Public endpoint: https://<named-tunnel-host>
```

**Details field:**
```
GPU: 1x NVIDIA <model> (<VRAM> MiB, <compute capability>)
Host: <platform> VM, Ubuntu 24.04 + Docker + NVIDIA Container Toolkit
Driver <version>, CUDA <version>

Reason for requesting manual sponsorship:
Automatic sponsor lane is currently full. faucet.flop.network/limits reports:
  sponsor.miner.automatic.open: false
  sponsor.miner.automatic.uncalibrated: 100/100

Connectivity:
Named Cloudflare tunnel (cloudflared → 127.0.0.1:8645) with a fixed hostname.

Target model:
Qwen3-8B as per the Testnet pack policy.

Key management:
Miner key generated offline via the pack's CLI image, seed in encrypted storage only.
```

### Caution

- Seed phrase, keystore, private key, `.env` contents, bearer tokens are **never** pasted into the issue
- Only public values (SS58, hostname, GPU model)
- One operator opens one issue per network — don't open a second, update the existing one via a comment

### Approval

If `sv` (FLOP Labs maintainer) approves, the comment reads: "Approved for FLOP Testnet miner sponsorship. On the sponsor allowlist as a miner account: `<ss58>`". It can take a few hours to a few days.

---

## 7. Pack Download and Verification

Testnet miner pack URL:
```
https://flop.network/releases/cli/miner-pack-testnet-20261126/README.md
```

### Download the pack tarball

```sh
mkdir -p /opt/flop-miner
cd /opt/flop-miner

# Read the README
curl -s https://flop.network/releases/cli/miner-pack-testnet-20261126/README.md > /tmp/pack-readme.md
less /tmp/pack-readme.md
```

Get the tarball URL and SHA-256 hash from the README. Download and verify:

```sh
# Pack URL comes from the README
# wget <tarball-url>

# SHA-256 verification is MANDATORY
# sha256sum flop-miner-pack-*.tar.gz
# Compare with the value in the README — if it does not match, delete the file

# Extract
tar xzf flop-miner-pack-*.tar.gz -C /opt/flop-miner --strip-components=1
cd /opt/flop-miner

# Read the CLI image reference
CLI="$(sed -n 's/^FLOP_CLI=//p' miner.env.example)"
echo "CLI image: $CLI"
```

---

## 8. Creating the Miner Account (Offline)

Command sequence from the pack README:

```sh
cd /opt/flop-miner

# Generate miner key offline
(umask 077; docker run --rm --network none "$CLI" --offline keys generate --type sr25519 --name flop-miner --show-secret --json > miner-key.json)

# Extract mnemonic
(umask 077; jq -r .mnemonic miner-key.json > signer)

# Import key with a password
read -rs FLOP_KEY_PASSWORD; export FLOP_KEY_PASSWORD; export MINER_SECRET="$(cat signer)"
docker run --rm --network none -e MINER_SECRET -e FLOP_KEY_PASSWORD -v /opt/flop-miner:/work "$CLI" --offline keys import --type sr25519 --secret-env MINER_SECRET --out /work/miner.json --password-env FLOP_KEY_PASSWORD
unset MINER_SECRET

# Print address (public, shareable)
echo "miner address: $(jq -r .address miner-key.json)"
```

### Critical security

- Back up `miner-key.json` and `signer` offline (encrypted storage, encrypted password manager)
- Pack README: *"never send it, the signer file or the phrase to anyone, including FLOP"*
- If the seed/mnemonic is lost, the SS58 is lost, and the allowlist entry becomes useless

---

## 9. Chain Registration via sponsor.sh

### When automatic sponsor is open

```sh
cd /opt/flop-miner
./sponsor.sh
```

### With an allowlist entry

The same command works — the sponsor cap is bypassed because you are on the allowlist.

### With an operator grant

```sh
GRANT_FILE=/opt/flop-miner/grant.json ./sponsor.sh
```

### Verifying success

Miner is now registered on chain. Verify on Flopscan:
```
https://testnet.flopscan.io/account/<miner-ss58>
```

Wait a few minutes for block finalization.

---

## 10. decode-policy.sh and Model Fetch

```sh
./decode-policy.sh miner.env
```

This copies `miner.env.example` → `miner.env` and refreshes the image tags.

### Model fetch

The first `compose up` runs the model-fetch service automatically. Qwen3-8B is ~15 GiB — download takes 10-30 minutes depending on bandwidth.

### Compose configuration when using named tunnel

Pack README lines 44-45: *"leave `docker-compose.tls.yml` out below"*

If you are using a named tunnel, do not include `docker-compose.tls.yml`. You do not need Caddy, the tunnel is terminating TLS.

---

## 11. Docker Compose Up

```sh
cd /opt/flop-miner
C="docker compose -f docker-compose.yml"

$C pull     # Pull images
$C up -d    # Start in the background
$C ps       # Container status
```

Containers:
- `miner-worker` — vLLM backend, serves the model
- `miner-cli` — talks to the chain

All should be `Up (healthy)`.

### Log watching

```sh
$C logs -f miner-worker | grep -i 'calibration\|healthy\|error'
```

The first calibration can take 30-60 minutes (GPU benchmarking).

---

## 12. Self-check and Calibration

```sh
sudo ./self-check.sh
```

It verifies:
- Whether the miner is registered on chain
- Whether the genesis hash matches (`0x918abd58fb16306b30ef3886514cfaebffecb4de43e82b6f8ec4795c43cfd800`)
- Whether the miner has declared its GPU
- Whether the public endpoint is reachable
- Whether the model backend is up

If there are no issues, the miner starts picking up work from the calibration mailbox (`https://mailbox.testnet.flop.network`).

### Manual GPU declare

If the worker log does not show a `[gpu] declared` line:

```sh
$C run --rm miner-cli declare-gpu
```

---

## 13. Daily Operations

### Status check

```sh
$C ps
$C logs --tail 50 miner-worker
curl -s https://faucet.flop.network/limits | jq '.sponsor.miner.capacity'
```

### Earnings tracking

```sh
echo "https://testnet.flopscan.io/account/$(jq -r .address /opt/flop-miner/miner-key.json)"
```

On the Flopscan page:
- Calibrated H100E value
- CAP (G_N/S)
- "On gateway" vs "Online" status
- Last job time

### Image updates

The `:stable` tag is moving. When a new version is published:

```sh
$C pull
$C up -d
```

---

## 14. Security Notes

Once the named tunnel is running, you are exposed on an HTTPS hostname through Cloudflare. Anyone connecting to this hostname can reach whatever service the tunnel routes to the configured local port. A few rules to follow:

### The tunnel should only reach the miner

In the config file (`/etc/cloudflared/config.yml`):

```yaml
ingress:
  - hostname: flop-miner.your-domain.com
    service: http://127.0.0.1:8645
  - service: http_status:404
```

The first rule routes only to port `8645` (the miner worker's port). The catch-all second rule returns 404 for everything else. **Do not add** another port or directory unless you absolutely need to.

### Never run an HTTP server in user directories

If you need to run a local HTTP server for testing or to serve a "miner ready" page, **always run it from an isolated directory**:

```sh
# WRONG: python http.server running in /root or /home exposes
# .ssh/ (SSH private keys), .bash_history, .env files
# through the tunnel
cd /root && python3 -m http.server 80   # ❌ NEVER

# RIGHT: an empty directory that only has what you want to serve
mkdir -p /opt/flop-public
echo "<h1>FLOP Miner</h1>" > /opt/flop-public/index.html
cd /opt/flop-public && python3 -m http.server 80   # ✅
```

`python3 -m http.server` serves its working directory as-is, including automatic directory listing, no auth.

### Test the tunnel while it is active

Hit the tunnel URL from **your own browser** (ideally an incognito window):

```
https://flop-miner.your-domain.com/
https://flop-miner.your-domain.com/.bash_history
https://flop-miner.your-domain.com/.ssh/
```

The first should return the expected response (miner endpoint or 404), the others should return **404 Not Found**. If a listing or file content comes back, your tunnel is misconfigured.

### Unwanted ports must stay closed

Pack README states explicitly: *"Open nothing else: the session port 8645 and the model backend stay on loopback."* Which means:

- 8645 listens on loopback (127.0.0.1) only
- The tunnel only carries this port outward
- No other external port is opened (SSH is already handled by Vast.ai port mapping)

### SSH key hygiene

- `authorized_keys` must contain **only your own public key**
- Before destroying the instance:
  ```sh
  cat /root/.ssh/authorized_keys
  ```
  review the keys in the file; if you see a foreign key, do not consider the server safe
- Vast.ai templates generally ship clean, but always verify

### Inspection commands

What is listening on the instance:

```sh
ss -tlnp
```

Expected output:
- `127.0.0.1:8645` (miner worker, loopback)
- `127.0.0.1:20241` and `127.0.0.1:20242` (cloudflared metrics, loopback)
- `0.0.0.0:22` (SSH)

If you see any other `0.0.0.0:X` or an unfamiliar process, investigate.

### Miner key files

- `miner-key.json`, `signer`, `miner.json` must live **only** under `/opt/flop-miner/`
- `chmod 600` so only the owner can read them
- After backing up to your local machine, the pack keeps using the server copy in its normal flow; no extra exposure needed
- Do not paste mnemonic / seed or base64 output into `.bash_history` — history is stored as plain text

---

## 15. Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `cannot load model` | VRAM insufficient | Move to 24 GB+ card |
| `CUDA out of memory` | VRAM insufficient / context too large | Lower `GPU_MEMORY_UTILIZATION` or bigger card |
| `sponsor returned 429` | Automatic cap full | Open allowlist application |
| `sponsor returned 403` | Not on the allowlist | Verify SS58 in the issue, resubmit |
| Named tunnel 502 | Miner worker is not up | `$C ps` + `$C logs` |
| `genesis hash mismatch` | Chain reset or wrong network | Redownload the pack |
| Calibration never completes | GPU benchmark failing | `nvidia-smi`, `docker info \| grep nvidia` |
| No account on Flopscan | Registration failed | Read the `sponsor.sh` output again |
| `Discovered new external address wrong` | Tunnel hostname wrong | Check the Cloudflare DNS record |
| Worker calibrated but "Online" (not on gateway) | Low priority or newly joined | Wait a few hours, keep it up |

### Debug log

```sh
sed -i 's/^RUST_LOG=.*/RUST_LOG=debug/' miner.env
$C restart miner-worker

# When the issue is identified, revert
sed -i 's/^RUST_LOG=.*/RUST_LOG=info/' miner.env
$C restart miner-worker
```

---

## 16. Miner Key Backup and Restore

### Backup

```sh
cd /opt/flop-miner

# Local copies
cp miner-key.json ~/miner-key-backup.json
cp signer ~/signer-backup
chmod 600 ~/miner-key-backup.json ~/signer-backup

# Hex, base64, sha256 — three different formats for the password manager
echo "=== miner-key.json ==="
cat ~/miner-key-backup.json
echo "=== mnemonic ==="
cat ~/signer-backup
echo "=== sha256 ==="
sha256sum ~/miner-key-backup.json ~/signer-backup
```

Download to your local machine:

```sh
# From your own computer, outside SSH
scp -P <VAST_PORT> root@<IP>:~/miner-key-backup.json ~/flop-miner-key.json
scp -P <VAST_PORT> root@<IP>:~/signer-backup ~/flop-signer
```

Three entries in your password manager:
1. miner-key.json contents (JSON)
2. Mnemonic (12-24 words)
3. SHA-256 hash (for verification)

### Restore

On a new server:

```sh
mkdir -p /opt/flop-miner
cp ~/miner-key-backup.json /opt/flop-miner/miner-key.json
cp ~/signer-backup /opt/flop-miner/signer
chmod 600 /opt/flop-miner/*

cd /opt/flop-miner
./sponsor.sh
```

Same SS58, same account, same chain identity.

### Security

- **Never** paste the seed/mnemonic/private key into an issue, Discord, or chat
- Only in a password manager + encrypted USB
- Before destroying an instance, verify your backup exists on your local machine

---

## 17. Instance Management

### Temporary pause

```sh
cd /opt/flop-miner
docker compose down
```

Containers stop, volume stays, the instance keeps billing.

### Vast.ai Stop / Destroy

- **Stop:** Hourly disk charge continues, instance can be restarted quickly
- **Destroy:** No charge, disk is gone — if you have your miner key backup, you can restore on a new instance

### Recommendation for a 90-day campaign

- Keep `up -d` continuously — uptime matters for calibration and vouchers
- Follow image updates (`$C pull` weekly)
- If your Vast.ai host's reliability drops, move to another host

---

## 18. Official Resources

| Resource | URL |
|----------|-----|
| Testnet miner pack | `https://flop.network/releases/cli/miner-pack-testnet-20261126/README.md` |
| Testnet FAQ | `https://docs.flop.network/docs/testnet-and-timeline` |
| Faucet limits | `https://faucet.flop.network/limits` |
| Public RPC | `wss://testnet.flop.network` |
| Calibration mailbox | `https://mailbox.testnet.flop.network` |
| Sponsor endpoint | `https://faucet.flop.network/sponsor/miner` |
| Flopscan miner list | `https://testnet.flopscan.io/miner` |
| GitHub issues | `https://github.com/flop-labs/network/issues` |
| Genesis hash | `0x918abd58fb16306b30ef3886514cfaebffecb4de43e82b6f8ec4795c43cfd800` |
| Upgrade manual | `https://docs.flop.network/docs/upgrade` |

---

## Afterword

This guide is based on the pack README and live testnet data. Commands and expected outputs are compiled from official sources. At each setup, re-reading the latest pack README is recommended — image versions and policy settings can change.

Before deciding on an investment under current market conditions:
- Verify the hourly GPU price on Vast.ai
- Check current CAP values of comparable cards on Flopscan
- Check sponsor status via faucet.flop.network/limits
- Read the pack README (latest version from the download link) front to back

For questions or corrections, open an issue on the repository.
