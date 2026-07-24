# Dockerized Flask App with GitHub Actions CI/CD

**Status:** ✅ Complete

## 🎯 Key Takeaways (Quick Refresher)

- **Layer caching is a design decision.** Dependencies are copied and installed *before* application code, so routine code changes reuse the cached install layer. Observed build times: 10.0s cold → 1.5s cached.
- **Containers should not run as root.** A dedicated `appuser` is created and assumed before runtime, limiting blast radius if the app is compromised.
- **`EXPOSE` documents, `-p` publishes.** Port 5000 is declared in the image but only reachable via an explicit host mapping at run time.
- **A health endpoint is infrastructure, not decoration.** `/health` is what the CI pipeline validates and what a load balancer or autoscaler would poll.
- **CI catches what local testing misses.** Every push builds the image on a clean Ubuntu runner, starts the container, and fails the build if `/health` doesn't return 200.

## Stack

Python 3.11 · Flask 3.0.3 · Docker · GitHub Actions

## Architecture

Commit pushed to `main` → GitHub Actions runner provisioned → dependencies installed → Docker image built and tagged with commit SHA → container started → `/health` polled → build passes or fails on the result.

## Running Locally

    docker build -t flask-app:v1 .
    docker run -d -p 8080:5000 --name flask-demo flask-app:v1
    curl http://localhost:8080/health

> Host port 8080 is used because macOS AirPlay Receiver occupies port 5000. The container still listens on 5000 internally.

## Image Size

`python:3.11-slim` base — 51.5MB content size vs. roughly 5x that for the full Python image.

## Troubleshooting Log

**Cannot connect to Docker daemon**
Docker client was installed but the daemon wasn't running. Started Docker Desktop and verified with `docker info`.

**Invalid requirement: 'flask=3.0.3'**
Single `=` is not a valid pip operator. Corrected to `==` for an exact version pin.

**bind: address already in use**
macOS AirPlay Receiver holds port 5000. Remapped the host port to 8080; container port unchanged.

---

**Jamil Lyons** · [GitHub](https://github.com/jamil3424-bit) · Open to cloud and DevOps engineering roles

