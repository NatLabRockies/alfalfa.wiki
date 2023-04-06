## Setting up a Development Environment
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

## Deploying Alfalfa for Development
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

## Running Tests Locally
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

