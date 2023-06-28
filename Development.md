## How to Set Up a Development Environment
### Prerequisites
Alfalfa leverages containers for running code and thus has only a few prerequisites for development 
1. [Docker](https://www.docker.com/products/docker-desktop/)
1. [Poetry](https://python-poetry.org/docs/#installation)
1. [Git](https://git-scm.com/downloads) or [Github Desktop](https://desktop.github.com/)
### Setting up
1. Clone Alfalfa repository
    ```bash
    git clone git@github.com:NREL/alfalfa.git
    ```
1. Enter the repository folder
    ```bash
    cd alfalfa
    ```
1. Install Python dependencies
    ```bash
    poetry install
    ```

## How to Deploy Alfalfa for Development
Alfalfa has several configurations in which it can be run. These can be selected by using combinations of the `docker-compose.yml` files in the repo.

- `docker-compose.yml` is the base compose file needed for all alfalfa deployments
- `docker-compose.dev.yml` adds auto reloading and rebuilding of worker and web containers on source code changes
- `docker-compose.historian.yml` adds influxdb and grafana for recording timeseries data and plotting

### Example compose commands
For documentation on `docker compose` command see [here](https://docs.docker.com/engine/reference/commandline/compose/).
#### `docker compose build`
Build Alfalfa images for base compose file.
#### `docker compose up -d`
Run Alfalfa from base compose file. `--build` can be added to any `up` command to rebuild any changes, this insures that the images are up to date. `-d` runs the containers in detached mode.
#### `docker compose down -v`
Delete containers and associated volumes. Clears all databases, good for cleaning house every now and then.
#### `docker compose -f docker-compose.yml -f docker-compose.dev.yml up --build`
Run alfalfa with auto reloading and rebuilding of worker and web containers when source code is updated. `--build` will rebuild images before running.

## How to Run Local Tests
### Unit Tests
1. Start services for Alfalfa
    ```bash
    docker compose up -d mongo redis minio mc goaws
    ```
1. Run unit tests 
    ```bash
    poetry run pytest
    ```

### Docker-based Simulation Tests

1. Run docker dev stack locally (in detached mode)

    ```bash
    docker compose -f docker-compose.yml -f docker-compose.dev.yml up --build -d
    ```

1. Run simulation tests

    ```bash
    docker exec alfalfa_worker_1 bash -c "cd /alfalfa && pytest -m docker tests/jobs"
    ```
 
1. Clean up stack
    ```bash
    docker compose down
    ```

### Integration Tests

1. Run stack locally in detached mode
    ```bash
    docker compose up --build -d
    ```
1. Run integration tests
    ```bash
    poetry run pytest -m "integration"
    ```
1. Clean up stack
    ```bash
    docker compose down
    ```
## Release Instructions
1. Release dependent projects as needed (e.g., alfalfa-client).
2. Update version in `pyproject.toml`, `package.json` and point `alfalfa-client` dependency in `pyproject.toml` to point to released `alfalfa-client`
3. Create a PR with the release prep branch against `develop`.
4. Update the change log. It is easiest to use GitHub's "Generate Release Notes" which is accessible on the [Draft New Release Page](https://github.com/NREL/alfalfa/releases/new). Add in a tag and target (to the release prep branch), then click on the "Generate Release Notes".
5. Wait for tests to pass
6. Merge to `develop`
7. Create a tag on `develop` with the format `vX.X.X`
8. Create PR against `main`. 
9. Wait for tests and MERGE PR (squashing or rebasing will lead to strange behavior between `main` and `develop`)
10. After merge to `main` images will automatically be released to Docker Hub under the following images. It is recommended to verify that these images are updated (which can take up to an hour).
  - [Alfalfa Web](https://hub.docker.com/repository/docker/nrel/alfalfa-web)
  - [Alfalfa Worker](https://hub.docker.com/repository/docker/nrel/alfalfa-worker)
  - [Alfalfa Grafana](https://hub.docker.com/repository/docker/nrel/alfalfa-grafana)
11. Release drafted release in Alfalfa repo
12. Celebrate!

