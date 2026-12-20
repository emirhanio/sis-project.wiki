# Student Information System (SIS)

A C++ command-line Student Information System that runs in Docker containers
and stores data in PostgreSQL. Containers are managed with Bash scripts.

## Weekly progress
- [[Week 1 Progress]]
- [[Week 2 Progress]]
- [[Week 3 Progress]]

## Links
- Repository: https://github.com/emirhanio/sis-project
- Release v1.0: https://github.com/emirhanio/sis-project/releases/tag/v1.0
- CI: https://github.com/emirhanio/sis-project/actions
- Docker Hub: https://hub.docker.com/r/hasanemirhan/sis-project-app

## Quick start
    git clone https://github.com/emirhanio/sis-project.git
    cd sis-project
    cp .env.example .env
    ./scripts/start.sh
    ./sis list
    ./scripts/test.sh