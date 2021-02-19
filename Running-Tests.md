## Running tests locally
1. Install [Docker Desktop](https://www.docker.com/products/docker-desktop) for your platform
1. Install Poetry:  `pip install poetry`
1. Install dependencies:  `poetry install`
1. Run unit tests: `poetry run pytest`
1. Run stack locally in detached mode: `docker-compose up --build -d`
1. Run integration tests: `poetry run pytest -m "integration"`
1. Clean up stack: `docker-compose down`