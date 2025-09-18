# Developer Setup Guide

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

## Start the Containers

From the root of the repository, run:

```bash
docker compose up --build
```

This will:

- Build the **backend** service (FastAPI + Uvicorn, port 8000)
- Build the **frontend** service (SvelteKit + Vite, port 5173)
- Mount your local code inside the containers for live reloading
- Put both services on the same network so they can communicate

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

- **Port already in use**: If ports 8000 or 5173 are occupied, stop the conflicting services or change the ports in `docker-compose.yml` (e.g. 8001:8000 for backend, 5174:5173 for frontend).
- **"fetch failed" on frontend**: Happens if SSR fetches `localhost:8000`. This has been configured to use `http://api:8000` inside Docker and `http://localhost:8000` in the browser.
- **Hot reloading not working**: the containers may need to be restarted:

```bash
docker compose down && docker compose up --build
```

## Shut Everything Down

When you're done coding, stop the containers with:

```bash
docker compose down
```

You can also use the GUI in Docker Desktop to stop/start containers.