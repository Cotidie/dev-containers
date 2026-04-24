# docker

A collection of Docker-based development environments.

## Environments

| Folder | Base image | Purpose |
|--------|-----------|---------|
| [ros2/](ros2/) | `osrf/ros:jazzy-desktop` | ROS 2 Jazzy desktop workspace with X11 GUI support |

## Usage

Each folder is self-contained: a `Dockerfile`, a `docker-compose.yaml`, and any setup scripts it needs.

```bash
cd <folder>
docker compose up -d
docker compose exec <service> zsh
```

---

## ros2

This container provides a ready-to-use **ROS 2 Jazzy** desktop workspace: the full desktop installation (including RViz, rqt, and nav/perception tools) wrapped with X11 passthrough so GUI tools render on the host display.

### Prerequisites

- Docker and Docker Compose installed on the host.
- A `repositories/` folder in your home directory — it is bind-mounted into the container as the working directory:
  ```
  ~/repositories  →  /home/ubuntu/repositories
  ```
  Create it if it does not exist yet:
  ```bash
  mkdir -p ~/repositories
  ```
- X11 forwarding set up for GUI tools (RViz, rqt, etc.):
  ```bash
  xhost +local:docker
  docker compose run --rm ros2-jazzy
  ```

### Start the container

```bash
cd ros2
docker compose up -d

# inside the container
tmux
```