## Running tests locally

There are three stages of tests: unit tests, docker-based simulation tests, and integration tests. To run the tests, first run the following commands, then jump to the section of interest below.

1. Install [Docker Desktop](https://www.docker.com/products/docker-desktop) for your platform
1. Install Poetry:  `pip install poetry`
1. Install dependencies:  `poetry install`

### Unit Tests

1. Run unit tests: `poetry run pytest`

### Docker-based Simulation Tests

1. Run docker dev stack locally (in detached mode)

    ```bash
    docker-compose -f docker-compose.yml -f docker-compose.dev.yml up --build -d
    ```

1. Call Modelica tests

    ```bash
    docker exec alfalfa_worker bash -c "cd /alfalfa && pytest -m docker tests/jobs/modelica"
    ```

1. Call OpenStudio tests:

    ```bash
    docker exec alfalfa_worker bash -c "cd /alfalfa && pytest -m docker tests/jobs/openstudio"
    ```
 
1. Clean up stack: `docker-compose down`

### Integration Tests

1. Run stack locally in detached mode: `docker-compose up --build -d`
1. Run integration tests: `poetry run pytest -m "integration"`
1. Clean up stack: `docker-compose down`

