# Diagrams

Three diagrams explain how wheels get built here. Each one is an SVG in [`diagrams/`](diagrams/)
and every edge cites the file and line that supports it in the tables below.

## What gets built

`scripts/wheels.py plan` takes every recipe × Python version × architecture and keeps only
the combinations that still need a build. A wheel that PyPI already ships is never built, even
with **force**, because a second copy with the same filename would have different hashes.
With **force** ticked, everything else is built. Otherwise a combination is built only when at
least one Cloudsmith repo's index lacks it.

![Flowchart of the planner's decisions: skip anything PyPI ships, build everything else when force is ticked, otherwise build only what is missing from a Cloudsmith repo.](diagrams/what-gets-built.svg)

| Edge | Evidence |
| --- | --- |
| Every combination → Resolve versions | `scripts/wheels.py:230` (`resolve_versions(load_recipes())`) |
| Resolve versions → On PyPI? | `scripts/wheels.py:233`, `:180` |
| On PyPI? yes → Skip | `scripts/wheels.py:170-173` (docstring), `:180` |
| On PyPI? no → Force ticked? | `scripts/wheels.py:181` |
| Force ticked? yes → Build wheel | `scripts/wheels.py:181` (`force or not ...`), `:232` |
| Force ticked? no → On every repo? | `scripts/wheels.py:181`, `:138-141` |
| On every repo? yes → Skip | `scripts/wheels.py:181`, `:232` |
| On every repo? no → Build wheel | `scripts/wheels.py:183-192` (job emitted) |

## CI pipeline

Three triggers run the same workflow. The plan job runs the tests and `wheels.py plan`, the
build matrix runs one job per recipe and architecture, and the deploy job pushes the wheels to
every Cloudsmith repo. Deploy only runs on `master` in the `modem7` account, so pull requests
stop after the build, which acts as a check.

![Process diagram of ci.yaml: push, pull request and manual triggers feed a plan job, then a build matrix, then a deploy job that pushes to every Cloudsmith repo.](diagrams/ci-pipeline.svg)

| Edge | Evidence |
| --- | --- |
| Triggers → Plan job | `.github/workflows/ci.yaml:2-11`, `:16` |
| Plan job → Build matrix | `.github/workflows/ci.yaml:37-41` (`needs`, `if has_work`, matrix) |
| Plan job → Deploy (repo list) | `.github/workflows/ci.yaml:21`, `:64`, `:79` |
| Build matrix → Deploy | `.github/workflows/ci.yaml:56-60` (upload), `:68-72` (download) |
| Deploy → Cloudsmith repos | `.github/workflows/ci.yaml:66` (gate), `:80-85` (push loop) |

## Config to index

`build.yaml` and `recipes/` say what should exist. The planner resolves recipe versions,
compares the result with what PyPI and the Cloudsmith indexes already list, and hands the
missing jobs to the CI runner. The runner builds them with cibuildwheel and deploys them to
the repos listed in `build.yaml`.

![Data flow from recipes and build.yaml through the planner, which compares them with the PyPI and Cloudsmith indexes, to the CI runner that builds and deploys wheels to the Cloudsmith repos.](diagrams/config-to-index.svg)

| Edge | Evidence |
| --- | --- |
| recipes → Resolve | `scripts/wheels.py:230`, `:89-105` |
| build.yaml → Plan missing | `scripts/wheels.py:229`, `:176-192` (`python`, `archs`) |
| Resolve → Plan missing | `scripts/wheels.py:230-234` |
| Registries → Plan missing | `scripts/wheels.py:232` (`published_everywhere`), `:233` (`pypi_wheels`) |
| Plan missing → Build wheels | `scripts/wheels.py:228-243` (matrix output), `.github/workflows/ci.yaml:35-41` |
| Build wheels → Deploy | `.github/workflows/ci.yaml:56-60`, `:68-72` |
| Deploy → Cloudsmith | `.github/workflows/ci.yaml:80-85`, `build.yaml:17-19` |

The diagrams were drawn with the `diagram-design` plugin using named fonts with system fallbacks, so
they make no network requests. Edit the SVG directly or redraw it; the line numbers above are as of the
commit that added them.
