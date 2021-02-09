## Running tests locally
1. Install dependencies:  `pip install -r requirements.txt`
1. Run unit tests: `pytest`
1. Run stack locally in detached mode: `docker-compose up --build -d`
1. Run integration tests: `pytest -m "integration"`
1. Clean up: `docker-compose down`