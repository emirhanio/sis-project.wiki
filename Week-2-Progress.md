# Week 2 Progress

## Done
- PR #12: `start.sh` creates the private bridge network and the named volume,
  starts the official PostgreSQL container and waits with `pg_isready` (#7, #8)
- PR #13: multi-stage Dockerfile, `start.sh` builds and runs the app container,
  new `./sis` wrapper for CLI commands (#9)
- PR #14: `stop.sh` removes containers and network but keeps the volume,
  new `status.sh` shows the whole system state (#10)
- PR #15: first image pushed to Docker Hub (`v0.2`, `latest`), README updated (#11)

## Results
- Image size reduced from 723 MB to 123 MB with a multi-stage build
- `start.sh` and `stop.sh` are idempotent (tested by running them twice)
- Data persists across stop/start thanks to the named volume
- All scripts are shellcheck clean
- Docker Hub: https://hub.docker.com/r/hasanemirhan/sis-project-app

## Problems and solutions
- PostgreSQL 18 refused to start with the volume at /var/lib/postgresql/data;
  mounted the volume at /var/lib/postgresql instead (new layout in 18).
- pg_isready could report "ready" while PostgreSQL was still initializing;
  added -h localhost so only the real TCP server counts as ready.
- The app container could not write logs as the non-root user;
  ./sis runs it with the host user id and mounts logs/ from the host.