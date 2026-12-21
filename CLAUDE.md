# CLAUDE.md

Ethereum on ARM (EOA) turns ARM64 single-board computers (Rock 5B/5T, NanoPC-T6, Orange Pi 5/6 Plus, …) into Ethereum nodes. This repo holds three things: the `.deb` packages for every client (served from `repo.ethereumonarm.com`), the installer that sets up a node, and the Sphinx docs.

## Layout

| Path | What it is |
|---|---|
| `install.sh` | **The supported install method.** Piped from GitHub into `sudo bash` on a fresh Armbian minimal (Ubuntu noble/resolute). It installs Ansible, downloads the playbook below, runs a read-only plan, asks for confirmation, then applies it. Flags: `--plan --yes --nvme --keep-users --no-reboot --ansible-dir --ref`. |
| `image-creation-tool/ubuntu/sources/opt/ethereumonarm/ansible/` | The Ansible playbook (`playbook.yml`, `vars.yml`, `PLAYBOOK_LOGIC.md`) that `install.sh` downloads **by this exact path**. Don't move it without updating `ANSIBLE_SUBDIR` in `install.sh`. |
| `image-creation-tool/ubuntu/` (rest) | Legacy SBC image builder (`modify_image.sh`). Images are no longer published. Local `*.img`/`*.img.xz` files there are gitignored. |
| `image-creation-tool/cloud/` | Packer + Ansible cloud images (AWS/Azure/GCP). Still used. |
| `fpm-package-builder/` | One directory per package, each with its own `Makefile`. Built with FPM inside Docker. |
| `docs/` | Sphinx docs (furo, sphinx_design, sphinx_tabs, sphinx-prompt), published by Read the Docs (`.readthedocs.yaml`). |
| `STATUS.md` | Package version table, **generated** nightly. Don't hand-edit except to match generator output. |

## Package builder (`fpm-package-builder/`)

- Categories: `l1-clients/{execution-layer,consensus-layer,light-clients}`, `l2-clients`, `infra` (incl. `infra/dvt`), `utils`, `web3`, `tools`. `deprecated/` is not built.
- Build one package from `fpm-package-builder/`: `make <dir-basename>`, e.g. `make geth`, `make teku`. The root Makefile resolves the name to a directory, then `build-scripts/run_targets.sh` runs `make all` in that directory inside the `eoa-builder` Docker image (`linux/arm64`; on x86_64 QEMU binfmt is installed automatically). Group targets: `l1-clients`, `l2-clients`, `infra`, `utils`, `web3`, `tools`, `all`, `test`, `clean`. `make lint` runs shellcheck on `build-scripts/` (if installed).
- Output goes to `fpm-package-builder/packages/` (gitignored). File name: `<name>_<version>-<PKG_RELEASE>_arm64.deb`.
- Per-package Makefiles have two halves split by `ifndef EOA_BUILDER`. Outside Docker they re-invoke themselves in the container; the real build is in the `else` branch. Targets: `all` (= prepare deb clean test), `prepare`, `deb`, `rpm`, `clean`, `test`, `release`, `help`.
- Package directory layout:
  - `sources/` is the filesystem root of the package. Config is in `sources/etc/ethereum/<client>[-network].conf` (an `ARGS=` line read by the service via `EnvironmentFile`); every file under `sources/etc` becomes a conffile. Docs: `sources/usr/share/doc/<pkg>/README.Debian`.
  - `extras/` holds systemd units (`<client>.service`, `<client>-hoodi.service`, `-sepolia`, `-gnosis`, …, picked up by a `find` pattern in the Makefile) and optional `postinst.sh`.
  - `.build/` and downloaded binaries in `sources/usr/bin` are temporary; `clean` removes them.
- Services run as user `ethereum`. Most packages `--depends merge-config` (merges user changes into `/etc/ethereum/*.conf` on upgrade).
- New packages: start from `build-scripts/templates/` and follow `templates/HOWTO_ADD_PROJECT.md`.

### Upstream download rules (things that have broken before)

- **Verify every download** with SHA256 or GPG. Prefer the GitHub API asset `digest` field (`.assets[]? | select(.name == $n) | .digest`), and fail loudly if it is empty.
- **Never expand release notes (`.body`) or any other upstream text through make or the shell** (`echo '$(BODY)'`): a quote in the notes breaks the build. Save the release JSON to a file and read it only with `jq`.
- Match assets by **exact name or a strict prefix**, and require exactly one match (e.g. `nimbus-linux-arm64-` vs `libverifproxy-linux-arm64-…`).
- Read the version from `.tag_name // empty`, strip a leading `v`, and allow pinning with `?=` (e.g. `make teku TEKU_VERSION=26.11.1`).
- Upstreams change: repos get renamed (Teku → `Consensys-Incorporated/teku`; the GitHub API redirects, so use `curl -L`), downloads move (Teku left Cloudsmith for GitHub assets in 26.12.0), and binaries get merged (commit-boost ≥ 0.10 is one `commit-boost` binary run as `commit-boost pbs`; nimbus-eth1 ships `nimbus`, run as `nimbus executionClient`). When a build fails, check the current release's asset list first, then the service files' `ExecStart`.
- Unauthenticated GitHub API limit: 60 requests/hour, and each Makefile makes several calls. A rate-limited call returns JSON without `tag_name`, which then shows up as an empty or `null` version.

## Version tracking

- `build-scripts/packages.json`: groups of `"owner/repo": "deb-name"`. Groups whose name starts with `_` are **disabled** (kept for later, not checked); Layer 2 and light clients are currently disabled this way.
- `build-scripts/get_versions.sh` compares the latest GitHub releases with `repo.ethereumonarm.com/pool/main/`. `-m STATUS.md` writes markdown, `-t <token>` avoids rate limits.
- `.github/workflows/update_status.yml` runs it daily at 03:00 UTC and commits `docs(status): Auto-update package versions`. Expect many of these commits; `git pull --rebase` before pushing.
- Publishing is manual today: build, `scp` the `.deb` to the repo server's `/var/www/eoa_ubuntu_repo/pool/main/`, run `update_eoa_ubuntu_repo`.

## Docs (`docs/`)

- Build: `make -C docs html` (needs `docs/requirements.txt`; `docs/Dockerfile` / `docker-compose.yml` work too). Checks: `make -C docs html SPHINXOPTS="--keep-going"` and `make -C docs linkcheck`. Some warnings were already there before (missing `packages/l2`, an orphan `ssv-dvt-setup` page, the `telegram notifications` label).
- Install docs describe **Armbian + `install.sh` only**. Don't reintroduce image downloads, `ethonarm_*.img`, or first-boot wording. `getting-started/installation.rst` is the reference page; `tldr.rst` and `overview/supported-hardware.rst` must stay consistent with it.
- Package docs: `docs/packages/*.rst` is the source of truth. `build-scripts/sync_docs.sh` copies them to each package's `README.Debian`.
- Facts that docs must match (from `ansible/vars.yml` and `install.sh`): ≥ 16 GB RAM, NVMe ≥ 2 TB; swap max 24 GB; after install, root is locked and you log in as `ethereum`/`ethereum` (password change forced); automatic reboot after 1 minute; log at `/var/log/eoa-install.log`; wiping the NVMe means `touch /home/ethereum/.format.me` and re-running the installer.

## Conventions

- Shell: bash, `set -euo pipefail` in scripts; Makefiles use `SHELL := /bin/bash` and `.SILENT:`.
- Prefer commenting out or `_`-disabling over deleting packages or groups that may come back.
- Commit style is short and imperative; `docs(status):` is reserved for the bot.
- Never add private URLs or IPs (e.g. internal Grafana links) to docs.
