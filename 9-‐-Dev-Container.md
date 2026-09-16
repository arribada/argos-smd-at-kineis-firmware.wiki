# Dev Container (optional)

This page explains how to build, unit-test and edit the firmware inside a
**dev container** — a reproducible Linux environment that needs nothing on your
machine except Docker (and, optionally, VS Code). It is the fastest way to get a
toolchain that matches the one the firmware is validated against, with no manual
`arm-none-eabi-gcc` install.

> The dev container is **optional**. Native builds (MSYS2 on Windows, `apt` on
> Linux) are still fully supported — see [[Building the Project|2-‐-Building-the-Project]].

---

## What you get

| Tool | Version | Purpose |
|------|---------|---------|
| `arm-none-eabi-gcc` | **13.3.rel1** | Cross-compile the firmware. Pinned to match the validated host toolchain (same `-Werror` behaviour). |
| native `gcc` + `make` | Ubuntu 24.04 | Build & run the Unity unit tests. |
| `clangd` + `bear` | 18 / 3.x | IDE intellisense (`compile_commands.json`). |
| `python3` | 3.12 | DFU tooling, integration scripts. |
| `gdb-multiarch`, `stlink-tools`, `minicom` | — | Debug / flash (Linux host) / serial console. |

The files live in [`.devcontainer/`](https://github.com/arribada/argos-smd-at-kineis-firmware/tree/v2/.devcontainer)
(`Dockerfile`, `devcontainer.json`, `README.md`).

---

## Prerequisites

- **Docker** — Docker Desktop on Windows/macOS, or Docker Engine on Linux.
- **VS Code** + the **Dev Containers** extension (`ms-vscode-remote.remote-containers`)
  for the one-click path *(optional — a plain `docker` workflow also works)*.

---

## Option A — VS Code (recommended)

1. Install Docker and the *Dev Containers* extension.
2. Open the repository folder in VS Code.
3. Command Palette (`F1`) → **Dev Containers: Reopen in Container**.
4. The first start builds the image (pulls Ubuntu + the ARM toolchain, **~a few
   minutes, one time**). On completion, `clangd` indexes the project and
   `compile_commands.json` is generated automatically (via the
   `postCreateCommand`).

You now have a terminal inside the container with the full toolchain on `PATH`.

## Option B — CLI / plain Docker

```bash
# devcontainers CLI
npm install -g @devcontainers/cli
devcontainer up --workspace-folder .

# …or build & run the image by hand
docker build -t argos-fw .devcontainer
docker run --rm -it -v "$PWD:/workspace" -w /workspace argos-fw bash
```

---

## Build & test inside the container

```bash
make help                      # canonical build command lines

# example: sealed UW_DOPPLER release build (app + bootloader)
# (no REED_WKUP3_WIRE=1 for potted units, see Building the Project)
make BOARD=SMD_STDALONE APP=UW_DOPPLER COMM=UART DEBUG=0 \
     MAC_PRFL=BASIC -j full

# unit tests — note: invoke via `bash` (see Troubleshooting)
cd Tests && bash scripts/run_tests.sh
```

The unit-test runner works out of the box here (it needs a writable `/tmp`,
which a Linux container has — unlike Windows git-bash).

---

## Flashing

The Makefile `make flash*` targets drive a **SEGGER J-Link on the host**
(proprietary, not bundled in the image). USB passthrough into a container is
unreliable on Windows/macOS, so **flash from the host**. On a Linux host with an
ST-LINK probe you can use the bundled `st-flash`, e.g. `st-flash write build/argos-smd-at-kineis-firmware_full.bin 0x08000000` (app + bootloader, FLASH_USER untouched). Never run `st-flash erase`: it also wipes ID, ADDR, SECKEY, radio configuration and MC. The
`--privileged` + `/dev` mount in `devcontainer.json` exposes the USB device.

See [[Programming the Module|3-‐-Programming-the-Module]] for the flashing
procedures.

---

## Troubleshooting

| Symptom | Cause / fix |
|---------|-------------|
| `./scripts/run_tests.sh: Permission denied` or `required file not found` | The script lacks the executable bit on a Windows checkout (and may have CRLF). Run it as **`bash scripts/run_tests.sh`**. |
| `build/*.d: multiple target patterns` | Stale dependency files from a **host** (Windows-path) build are mounted in. Run `make clean` first, or build from a fresh clone. |
| Flashing from the container fails | USB passthrough is unreliable on Windows/macOS. Flash from the host with J-Link. |
| New compiler warnings break the build | The toolchain is pinned to **13.3.rel1** on purpose (the project builds with `-Werror`). Do not bump it without re-validating. |
