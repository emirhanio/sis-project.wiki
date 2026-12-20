# Week 3 Progress

## Done
- PR #26: core library: input validation, file logger and database layer
  with libpqxx (transactions, rollback, parameterized queries) (#16, #17, #18)
- PR #27: CLI commands add, list, update, delete with clear error messages;
  logs written to logs/sis.log (#20)
- PR #28: 16 unit and integration tests with GoogleTest, run in Docker
  against a temporary PostgreSQL by scripts/test.sh (#21)
- PR #29: GitHub Actions CI: compose check, shellcheck, image build, tests (#22)
- PR #30: reset.sh and push.sh (#23)
- PR #31: INSTALL.md, MANUAL.md, README update (#24)
- PR #32: release v1.0: develop merged into main, tag v1.0,
  GitHub release, image v1.0 on Docker Hub (#25)

## Results
- All four CRUD operations work in Docker
- 16/16 tests pass, including a transaction rollback test
- CI is green
- All six scripts are idempotent where needed and shellcheck clean
- Release v1.0 on GitHub, image v1.0 on Docker Hub

## Problems
- Tests crashed (double free) on a newer Ubuntu host; solved by building
  and running the tests inside Docker on Ubuntu 24.04, same as the app image