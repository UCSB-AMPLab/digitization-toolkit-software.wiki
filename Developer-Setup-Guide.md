This guide provides step-by-step instructions to set up the development environment for the Digitization Toolkit project. The purpose is to ensure consistency across development environments and streamline the onboarding process for new contributors.

## Required Software:

Core tools needed, regardless of OS:

- **Git**
    - Check if Git is installed by running `git --version` in your terminal.
    - If not installed, follow the instructions for your OS:
        - macOS: `brew install git` (or Xcode command line tools)
        - Windows: Download and install from the [official Git website](https://git-scm.com/download/win)
        - Linux (Debian and Derivatives): `sudo apt install git`
- **Docker Desktop**
    - macOS: Download from [Docker's official site](https://docs.docker.com/desktop/install/mac-install/)
    - Windows: Download from [Docker's official site](https://docs.docker.com/desktop/install/windows-install/)
    - Linux: Install Docker Engine (`curl -fsSL https://get.docker.com | sh`) and `docker compose plugin`.
    - **After install**: Run `docker --version` and `docker compose version` to verify installation.

Docker images contain all necessary dependencies (even Node and Python), so no additional installations are needed.

## Cloning the Repository

When cloning the repository, ensure you include submodules:

```bash
git clone --recurse-submodules git@github.com:UCSB-AMPLab/digitization-toolkit-software.git
cd digitization-toolkit-software
```

Verify you have this structure:

```bash
.
├── backend # FastAPI backend
├── docker-compose.yml
├── docs
├── frontend # Svelte frontend
├── LICENSE
├── README.md
└── wiki
```

## Start the Services

The toolkit uses a hybrid architecture:
- **Database + Frontend**: Run in Docker containers
- **Backend**: Run natively on Raspberry Pi (for camera access) or in Docker (for development)

### Option 1: Development Mode (No Cameras)

From the root of the repository, run:

```bash
./scripts/start-dev.sh
```

Or run the equivalent Docker Compose command directly:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml --profile with-backend up --build
```

The `docker-compose.dev.yml` overlay is required to get the Vite dev server — without it, the base `docker-compose.yml` builds and serves the **production** frontend image on port 3000 instead.

This will:
- Build the **database** service (PostgreSQL, port 5432)
- Build the **backend** service (FastAPI + Uvicorn, port 8000)
- Build the **frontend** service (SvelteKit + Vite, port 5173)
- Mount your local code inside the containers for live reloading

### Option 2: Raspberry Pi Mode (With Cameras)

Start the database and frontend:

```bash
docker compose -f docker-compose.yml -f docker-compose.pi.yml up -d --pull never
```

In a separate terminal, start the native backend with pixi:

```bash
cd backend
pixi install          # first time only
pixi run dev           # starts FastAPI with --reload
```

`pixi run dev` starts the FastAPI backend (Uvicorn) with `--reload`, listening on `0.0.0.0:8000`. Camera detection happens when the capture endpoints are called, not at startup.

**Why native?** Camera access requires Raspberry Pi-specific system libraries (libcamera, picamera2, pykms) that are difficult to replicate in Docker. There is no `run_backend_native.sh` script and no Python virtualenv to activate — dependency management on the backend is handled entirely by [pixi](https://pixi.sh).

## Verify Backend

Open your browser and navigate to `http://localhost:8000/health`. You should see:

```json
{"status": "ok"}
```

## Verify Frontend

Open your browser and navigate to `http://localhost:5173`. You should expect to see:

```
Digitization Toolkit
API says: ok
```

## Common Issues

- **Port already in use**: If ports 5432, 8000, or 5173 are occupied, stop the conflicting services or change the ports in `docker-compose.yml`.
- **"API says: unavailable"**: The frontend briefly shows this during SSR before client-side hydration. This is normal. If it persists:
  - Check backend is running: `curl http://localhost:8000/health`
  - Verify DATABASE_HOST in `.env` matches your setup (localhost for native, db for Docker)
- **Camera not detected**: Camera access requires the native backend on Raspberry Pi. Docker backend cannot access cameras.
- **Hot reloading not working**: Restart the containers:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml down
docker compose -f docker-compose.yml -f docker-compose.dev.yml --profile with-backend up --build
```

For native backend:

```bash
# Stop with Ctrl+C, then restart
cd backend && pixi run dev
```

## Shut Everything Down

When you're done coding, stop the containers with:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml down
```

You can also use the GUI in Docker Desktop to stop/start containers.