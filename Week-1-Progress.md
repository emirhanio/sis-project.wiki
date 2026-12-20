# Week 1 Progress

## Done
- Created GitHub and Docker Hub accounts with school email
- Set up Ubuntu development environment (g++, CMake, libpqxx, Docker, shellcheck)
- Created repository with `main` and `develop` branches, protected both branches
- Created project board, three milestones and Week 1 issues (#1, #2, #3)
- PR #4: project structure, CLI entry point skeleton, CMake build, PR template
- PR #5: `.env.example`, `start.sh` and `stop.sh` skeletons (strict mode, trap, .env loading)
- PR #6: initial Dockerfile and `.dockerignore`; image builds and runs locally

## Learned
- Git Flow-like branching with feature branches and pull requests
- `set -euo pipefail` and `trap` for safer Bash scripts
- Dockerfile basics: layers, ENTRYPOINT vs CMD

## Next week
- Start PostgreSQL container with network and named volume in `start.sh`
- Wait for database readiness with `pg_isready`
- Implement `stop.sh` and `status.sh`
- Multi-stage Dockerfile and first image push to Docker Hub

## Results
- 9 commits, 3 issues, 3 pull requests with self-review
- Image builds and runs locally
- start.sh and stop.sh skeletons are shellcheck clean