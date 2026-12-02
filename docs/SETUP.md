# Setup Guide

> Walks through everything from setting up a development environment to deploying to production.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Development Environment Setup](#development-environment-setup)
- [Local Development Tools](#local-development-tools)
- [Production Deployment](#production-deployment)
- [Configuration](#configuration)
- [Upload (optional)](#upload-optional)
- [GPU Encoding (NVIDIA)](#gpu-encoding-nvidia)
- [Simulator](#simulator)
- [Troubleshooting](#troubleshooting)

---

## Prerequisites

| Tool | Version | Purpose |
|--------|-----------|------|
| Docker | 20.10+ | Container runtime |
| Docker Compose | 2.0+ | Multi-container management |
| Node.js | 22.x | Frontend development (local lint/type-check) |
| pnpm | 11.x | Frontend package manager (also available via Node.js Corepack) |
| Python | 3.10 / 3.12 | Backend development (local lint); uv installs the pinned version automatically |
| uv | latest | Python package manager |

> **A local ROS2 install is not required.** ROS2 runs inside a Docker container, so there is no need to install ROS2 on a developer's machine.

---

## Development Environment Setup

### 1. Clone the Repository

```bash
git clone <repository-url>
cd open-lutra
```

> If your robot publishes topics that use **custom ROS2 message types** (vendor-specific or user-defined), see [`examples/custom_ros2_messages/`](../examples/custom_ros2_messages/) for how to build those message packages into the container before bringing the stack up.

### 2. Initial Setup

```bash
make setup
```

This command performs the following:
- Installs Python dependencies (`uv sync --extra dev`) into `backend/.venv`, using the Python version pinned in `backend/.python-version` (3.12, matching the Jazzy image; uv downloads it if needed). Set `UV_PYTHON` to override it, as CI does to test 3.10.
- Installs frontend dependencies (`cd frontend && pnpm install`)
- Copies `.env.example` → `.env` (only if it does not already exist)

### 3. Recording Configuration

Use `RECORDING_CONFIG` in `.env` to select a recording configuration. The topic list, expected Hz, validators, and ROS_DOMAIN_ID are managed in YAML:

```bash
# .env
RECORDING_CONFIG=config/simulator.yaml   # Required: use the bundled simulator config
# RECORDING_CONFIG=config/myrobot.yaml   # Your own physical-robot recording config (copy simulator.yaml as a template)
```

### 4. Start the Development Environment

```bash
make up
```

Three containers start:

| Service | URL | Description |
|----------|-----|------|
| Frontend | http://localhost:5173 | Vite dev server (HMR enabled) |
| Backend | http://localhost:8000 | FastAPI (auto-reload enabled) |
| Simulator | - | Robot dummy data publisher |

### 5. Verify

Open http://localhost:5173 in a browser. If the simulator's topics appear in the left panel, everything is working.

### Frequently Used Commands

Run `make help` for the full annotated target list (start/stop, logs, rebuild, SSE debugging, ...).

---

## Local Development Tools

Lint (`make lint`), tests (`make test`), and formatting (`make format`) run on your local machine, not inside Docker. See [Lint and Type Checking](DEVELOPMENT.md#lint-and-type-checking) and [Testing](DEVELOPMENT.md#testing) in DEVELOPMENT.md for the tools and policies.

---

## Production Deployment

### Prerequisites (Production)

- Linux with Docker (Ubuntu 22.04 / 24.04 recommended); ROS 2 itself runs in the container — see [ROS 2 Distro](#ros-2-distro-humble--jazzy)
- A real robot must be connected to the same network
- `ros_domain_id` in `config/*.yaml` must match the robot's setting

### Deployment Steps

```bash
# 1. Configure environment variables
cp .env.example .env
# Edit .env: set RECORDING_CONFIG to your physical-robot recording config (copy config/simulator.yaml as a template)

# (Optional) For NVIDIA GPU video encoding, also set VIDEO_ENCODER=nvenc (see "GPU Encoding (NVIDIA)")

# 2. (Optional) Add custom ROS2 message packages
# If your robot publishes topics that use custom message types, follow
# examples/custom_ros2_messages/ to build those packages into the image.

# 3. Build Docker images
make build

# 4. Start the production environment
make prod-up
```

In production, the environment starts with `network_mode: host`. This is required so that ROS2's DDS (peer-to-peer communication) can discover the real robot.

Stop with `make prod-down`, tail logs with `make prod-logs` (see `make help` for the rest).

---

## Configuration

### Recording Configuration (YAML)

Recording-specific configuration is managed in YAML files under the `config/` directory. Use `RECORDING_CONFIG` in `.env` to choose the file. Copy [config/simulator.yaml](../config/simulator.yaml) as the template for your own robot — every option is documented inline there.

| Preset | File | Use Case |
|---|---|---|
| Simulator (default) | `config/simulator.yaml` | 3 cameras (30Hz) + 5 joint/scalar topics (100Hz); also serves as a template for physical-robot recording configs |

#### YAML Configuration Items

| Item | Description |
|---|---|
| `robot_name` | Robot name displayed in the UI status bar |
| `ros_domain_id` | ROS2 domain ID. Must match the robot's setting |
| `recording_discovery_timeout` | Maximum seconds to wait for DDS discovery when starting a recording (0 disables it) |
| `recording_start_delay_sec` | Extra seconds to wait after DDS discovery before recording actually starts (absorbs camera publish ramp-up on real robots) |
| `monitor_qos_depth` | QoS queue depth for topic-monitoring subscriptions |
| `default_topics` | List of topic names recorded by default (individually toggleable in the UI) |
| `expected_hz_patterns` | Expected Hz per topic pattern (`fnmatch`; the first match wins, including dynamically discovered topics). With `hz` the baseline is fixed; without it, it is dynamically learned — see [Baseline Hz](domain/quality_analysis.md#baseline-hz) |
| `stamp_quality` | Whether the live-quality `loss_rate` is computed from `header.stamp` (real robots: `true`). See [DDS Communication and Gaps](domain/dds_gap.md) |
| `metadata_fields` | Pre-registered metadata fields (operator ID, target object, …) offered before recording. See [Pre-registered metadata](domain/metadata.md) |
| `collection_stats` | Whether the app header shows today's collection summary (`enabled`, default `false`). See [Today's collection summary](domain/collection_stats.md) |
| `lerobot_export` | Topic mapping for LeRobot dataset export. See [LeRobot export](domain/lerobot_export.md) |

### Environment Variables (.env)

The `.env` file holds only infrastructure and connection settings:

| Variable | Default | Description |
|------|-----------|------|
| `RECORDING_CONFIG` | _required_ | Path to the recording configuration YAML (startup fails if unset) |
| `TARGET_ROS_DISTRO` | `humble` | ROS 2 distro of the backend / simulator images. See [ROS 2 Distro](#ros-2-distro-humble--jazzy) |
| `OUTPUT_DIR` | _required_ | Directory where recording data is stored (startup fails if unset) |
| `HOST` | `0.0.0.0` | Server bind address |
| `PORT` | `8000` | Server port number |
| `DEBUG` | `false` | Debug mode (affects log level) |
| `GAP_THRESHOLD_SEC` | `3.0` | Threshold (in seconds) for considering a topic gap |
| `MAX_LOG_ENTRIES` | `500` | Maximum number of entries kept in the log panel |
| `VIDEO_ENCODER` | `libx264` | Video encoder for preview MP4s and LeRobot export: `libx264` (CPU) or `nvenc` (NVIDIA GPU). See [GPU Encoding (NVIDIA)](#gpu-encoding-nvidia) |

> The frame rate of MP4 files generated by the Preview panel on the recording detail page is fixed at 30fps (`backend/app/features/media/video_generator.py:VIDEO_FPS`). It is persisted in the recording directory and is not regenerated when re-opened, which is why it is not exposed as an environment variable. To regenerate, delete the `observation.images.*.mp4` files in the recording directory and open the Preview panel again.

### ROS 2 Distro (Humble / Jazzy)

The backend and simulator images are built for one ROS 2 distro, chosen by `TARGET_ROS_DISTRO` (Compose reads it from `.env` or the shell and passes it as the `ROS_DISTRO` build arg). It is deliberately not named `ROS_DISTRO`: sourcing ROS 2 on the host sets that variable, which Compose would let override `.env`; and since `.env` is also passed to the backend container, a `ROS_DISTRO` line there would override the image's own `ENV ROS_DISTRO` (so a Humble image could report itself as Jazzy).

| `TARGET_ROS_DISTRO` | Base image | Python |
|---|---|---|
| `humble` (default) | `ros:humble-ros-base` (Ubuntu 22.04) | 3.10 |
| `jazzy` | `ros:jazzy-ros-base` (Ubuntu 24.04) | 3.12 |

```bash
TARGET_ROS_DISTRO=jazzy make up     # or set TARGET_ROS_DISTRO=jazzy in .env (also applies to make prod-up)
```

Each distro is its own image tag (`open-lutra-backend:humble` / `open-lutra-backend:jazzy`, likewise for the simulator), so switching back and forth does not rebuild anything once both exist. `make build` rebuilds only the selected distro.

OpenLUTRA's distro does not have to match the robot's: topics travel over the standard RTPS protocol, so a Jazzy backend records a Humble robot and vice versa, as long as both sides use the same RMW (`rmw_fastrtps_cpp`) and the same message definitions. Custom message packages have to be built into the image from the same `.msg` sources the robot uses ([examples/custom_ros2_messages/](../examples/custom_ros2_messages/)).

---

## Upload (optional)

Recordings can be shipped from the recording machine to an external storage backend with one click on the recording detail page. Two backends are available today: **Amazon S3** (or any S3-compatible endpoint) and a **local-network filesystem** (an NFS / SMB share mounted on the host).

`UPLOAD_DESTINATION` in `.env` selects which backend is active per machine — `s3` or `local`. When unset, the upload feature is disabled: `/api/upload/start` refuses to enqueue and the UI hides its affordances.

> This section covers only operator configuration — what to set in `.env` and how to mount a share. For how uploads work end to end (lifecycle, the destination abstraction, key-template rules, and failure modes), see [Upload to a destination](domain/upload.md).

### Amazon S3

Set `UPLOAD_DESTINATION=s3` and configure the bucket and key template. Authenticate either with env-var keys or a named profile (exactly one of the two paths).

| Variable | Required | Description |
|------|------|------|
| `UPLOAD_DESTINATION` | yes | Set to `s3`. Selects the active destination; when unset the upload feature is disabled |
| `S3_BUCKET` | yes | Destination bucket name |
| `S3_KEY_TEMPLATE` | yes | Object-key template. Supports `{recording_name}` and `{yyyymmddhhmmss}` placeholders |
| `AWS_REGION` | yes\* | AWS region |
| `AWS_ACCESS_KEY_ID` | \*\* | Access key (env-var auth) |
| `AWS_SECRET_ACCESS_KEY` | \*\* | Secret key (env-var auth) |
| `AWS_SESSION_TOKEN` | no | Session token for STS temporary credentials (env-var auth) |
| `AWS_PROFILE` | \*\* | Named profile (profile auth; mutually exclusive with the access-key pair) |
| `AWS_ENDPOINT_URL` | no | Custom S3 endpoint (MinIO / R2 / LocalStack) |
| `S3_MULTIPART_THRESHOLD_MB` | no | `boto3` TransferConfig override (default 8 MB) |
| `S3_MULTIPART_CHUNKSIZE_MB` | no | `boto3` TransferConfig override (default 8 MB) |
| `S3_MAX_CONCURRENCY` | no | `boto3` TransferConfig override (default 10) |

\* `AWS_REGION` may be resolved from the profile when using `AWS_PROFILE`.
\*\* Exactly one of the two auth paths (env-var keys **or** profile) must be configured. With env-var auth, add `AWS_SESSION_TOKEN` when the access key is a temporary STS credential.

Example `.env` snippet (env-var auth):

```env
UPLOAD_DESTINATION=s3
S3_BUCKET=lutra-recordings
S3_KEY_TEMPLATE=lutra-recordings/operation-files/{yyyymmddhhmmss}/{recording_name}.zip
AWS_REGION=ap-northeast-1
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
# AWS_SESSION_TOKEN=...   # only for temporary STS credentials
```

#### Local testing with MinIO

A `pgsty/minio` container is wired into `docker-compose.yml` behind the `s3` profile so the upload feature can be tested without touching real AWS. A one-shot `minio-init` container auto-creates the bucket on startup.

```bash
make minio-up    # Start MinIO + create the bucket defined by S3_BUCKET
make minio-down  # Stop MinIO
```

| Endpoint | URL | Default credentials |
|---|---|---|
| S3 API | http://localhost:9000 | `minioadmin` / `minioadmin` |
| Web console | http://localhost:9001 | `minioadmin` / `minioadmin` |

`.env` snippet to point the backend at the local MinIO (used alongside `make up`):

```env
UPLOAD_DESTINATION=s3
S3_BUCKET=lutra-recordings
S3_KEY_TEMPLATE=lutra-recordings/operation-files/{yyyymmddhhmmss}/{recording_name}.zip
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=minioadmin
AWS_SECRET_ACCESS_KEY=minioadmin
AWS_ENDPOINT_URL=http://minio:9000
```

The backend reaches MinIO via the compose-internal hostname `minio:9000`. From the host (browser, `aws s3` CLI), use `http://localhost:9000` instead. The bucket name and the root credentials are configurable via `S3_BUCKET`, `MINIO_ROOT_USER`, and `MINIO_ROOT_PASSWORD` in `.env`.

After editing `.env`, restart the backend so the new values are picked up — `env_file` is read on container start, so plain `make up` against an already-running stack will keep the old values:

```bash
make restart
```

### Local-network filesystem

Set `UPLOAD_DESTINATION=local` to copy recordings to a directory on the backend container's filesystem instead of shipping them to S3 — typically an NFS or SMB share that the operator has mounted on the host and bind-mounted into the container.

| Variable | Required | Description |
|------|------|------|
| `UPLOAD_DESTINATION` | yes | Set to `local`. Selects the active destination; when unset the upload feature is disabled |
| `LOCAL_UPLOAD_DIR` | yes | Absolute path inside the container where the share is mounted (e.g. `/mnt/recordings`) |
| `LOCAL_UPLOAD_PATH_TEMPLATE` | yes | Relative path template under `LOCAL_UPLOAD_DIR`. Supports the same `{recording_name}` and `{yyyymmddhhmmss}` placeholders as `S3_KEY_TEMPLATE` |

Example `.env` snippet:

```env
UPLOAD_DESTINATION=local
LOCAL_UPLOAD_DIR=/mnt/recordings
LOCAL_UPLOAD_PATH_TEMPLATE=operation-files/{yyyymmddhhmmss}/{recording_name}.zip
```

#### Mounting the share into the container

The backend container does not run NFS / SMB clients itself — it just reads and writes a directory. Mount the share on the **host**, then bind-mount the host path into the container at `LOCAL_UPLOAD_DIR`.

Example host-side NFS mount (`/etc/fstab`):

```fstab
nfs-server.local:/exports/recordings  /mnt/recordings  nfs  defaults,_netdev  0  0
```

Bind-mount into the backend container via `docker-compose.yml`:

```yaml
services:
  backend:
    volumes:
      - /mnt/recordings:/mnt/recordings
```

Match `LOCAL_UPLOAD_DIR` in `.env` to the container-side path of the bind-mount.

> **Permissions** — NFS / SMB servers usually export with specific uid/gid. The backend container runs as a non-root user; ensure the share is writable by that user (NFS: `anonuid` / `anongid` or matching uid mapping; SMB: `uid=` / `gid=` mount options). A mount that is present but unresponsive (or unwritable) at runtime surfaces as a failed upload rather than a startup error — see [Upload to a destination — Failure modes](domain/upload.md#failure-modes).

---

## GPU Encoding (NVIDIA)

Preview MP4s and LeRobot export videos are encoded on the CPU (libx264) by default. On an x86_64 Linux host with an NVIDIA GPU, they can be encoded with NVENC instead (JPEG decoding stays on the CPU). The output format (H.264 / yuv420p) and file size are about the same either way; on a GeForce RTX 5050 Laptop GPU, previews of a 60 s, three-camera recording took 22 s instead of 64 s, and its LeRobot export 54 s instead of 99 s. The same backend image serves both modes; nothing is rebuilt.

### Host prerequisites

- An NVIDIA GPU with NVENC, and the NVIDIA driver. The backend's ffmpeg 4.4 needs a driver that supports its NVENC API (R470 or newer; verified with 580). `nvidia-smi` shows the version
- The [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html), registered with Docker (`sudo nvidia-ctk runtime configure --runtime=docker && sudo systemctl restart docker`)

Jetson, Intel/AMD GPUs and macOS GPUs are not supported (Docker Desktop on macOS cannot pass a GPU into containers).

### Turning it on and off

`VIDEO_ENCODER` in `.env` is the only switch:

```bash
# .env
VIDEO_ENCODER=nvenc
```

```bash
make prod-restart   # or `make up` / `make restart` in development
```

With `VIDEO_ENCODER=nvenc`, every `make` target applies `docker-compose.gpu.yml`, which exposes the GPU to the backend (including the `video` driver capability that NVENC needs), and the backend encodes on the GPU. `make help` prints the value it read. To turn it off, delete the line (or set `VIDEO_ENCODER=libx264`) and run `make prod-restart` again.

Without `make`, add the override yourself:

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml -f docker-compose.gpu.yml up -d
```

### Checking which encoder is used

The backend probes NVENC on the first video job after it starts. `make prod-logs` shows one of:

- `NVENC probe succeeded; encoding video on the GPU`: GPU encoding is active
- `VIDEO_ENCODER=nvenc but NVENC is unusable in this container; encoding on the CPU ...`: the GPU is not usable from the container (override not applied, missing `video` capability, or a driver too old). Videos are still produced, on the CPU

If the GPU fails for a single video (for example, the GPU's limit on concurrent encoder sessions is reached), that video falls back to the CPU and a `... failed; retrying with ...` warning is logged. The job still succeeds.

A LeRobot export opens one encoder session per camera at the same time. On a GPU whose concurrent-session limit is lower than the number of cameras, every export therefore fails on the GPU and is re-run on the CPU; the Jobs panel shows `GPU encoding failed, retrying on the CPU`.

If `VIDEO_ENCODER=nvenc` is set on a host without the NVIDIA Container Toolkit, `docker compose up` fails with an error about the `nvidia` device driver. Install the toolkit, or remove the setting.

---

## Simulator

In the development environment, the simulator publishes dummy data (replayed joint trajectories and camera frames) in place of a real robot. It is started automatically by `make up` (via the `sim` profile in `docker-compose.yml`) and can be restarted with `make restart-sim` — with a fault-simulation mode when needed (e.g. `SIM_MODE=unstable make restart-sim`).

The published topics, fault-simulation modes, and all environment variables are documented in [simulator/README.md](../simulator/README.md).

---

## Troubleshooting

### Topics Are Not Shown

1. **Check `ROS_DOMAIN_ID`**: ensure `ros_domain_id` in `config/*.yaml` matches the robot's setting
2. **Check the network**: production requires `network_mode: host`
3. **Check the DDS implementation**: the robot and this system must be able to discover each other over RTPS. Run `ros2 doctor --report` inside the backend container to confirm the active middleware (`rmw_fastrtps_cpp`)

### Docker Build Fails

```bash
# Rebuild without using the cache
docker compose build --no-cache
```

### Recording Data Is Not Saved

1. Check that the `OUTPUT_DIR` path is correct
2. Check that the Docker volume mount is correct (see the `volumes` section in `docker-compose.yml`)
3. Check that the directory inside the container is writable

### Frontend Changes Are Not Reflected

```bash
# Clear the Vite cache and restart
make restart
```

### Python Dependency Errors

```bash
# Rebuild the Docker image
make build
make restart
```

### A Container Keeps Restarting After an Update

The images carry the backend virtualenv and the frontend `node_modules`, so an image built before the update can disagree with the working tree it is started against. Rebuild, then start again:

```bash
make down
make build
make up
```

Which edits need a rebuild in the first place is listed per component in [backend/README.md](../backend/README.md#what-lands-where) and [frontend/README.md](../frontend/README.md#what-lands-where).
