# Inventory Management System

A small Flask REST API for managing store inventory, with a command-line interface (CLI) and product lookup from the [OpenFoodFacts](https://world.openfoodfacts.org/data) API.

## Features

- **CRUD API:** add, view, update (PATCH) and delete inventory items
- **Helper routes:** health check, low-stock report, search
- **OpenFoodFacts:** look up a product by barcode or name, import it, or fill in a stored item's missing details
- **CLI + interactive menu** to use everything from the terminal
- **85 unit tests** with the external API mocked
- **Offline mode** using a mock OpenFoodFacts array

## Setup

```bash
python -m venv .venv
.venv\Scripts\Activate.ps1        # Windows PowerShell
source .venv/bin/activate         # Mac/Linux
pip install -r requirements.txt
```

## Run

Start the API (terminal 1):

```bash
python -m inventory.app
```

Use the CLI (terminal 2, with the venv activated):

```bash
python -m inventory.cli list
python -m inventory.cli add "Oat Milk" --price 3.50 --stock 20
python -m inventory.cli update 1 --stock 15
python -m inventory.cli delete 1
python -m inventory.cli lookup --name nutella
python -m inventory.cli import --barcode 3017620422003 --price 4.99 --stock 12
python -m inventory.cli enrich 2
python -m inventory.cli low-stock
python -m inventory.cli menu
```

No internet? Set `OFF_USE_MOCK=1` before starting the server (PowerShell: `$env:OFF_USE_MOCK="1"`).

## API endpoints

| Method | Route | Purpose |
|---|---|---|
| GET | `/inventory` | List all items (`?q=` to search) |
| GET | `/inventory/<id>` | Get one item |
| POST | `/inventory` | Add an item |
| PATCH | `/inventory/<id>` | Update an item |
| DELETE | `/inventory/<id>` | Delete an item |
| GET | `/inventory/low-stock` | Items at or below `?threshold=` (default 5) |
| GET | `/health` | Health check |
| GET | `/external/barcode/<code>` | Look up a product on OpenFoodFacts |
| GET | `/external/search?name=` | Search OpenFoodFacts by name |
| POST | `/inventory/import` | Import a product from OpenFoodFacts |
| POST | `/inventory/<id>/enrich` | Fill an item's empty fields from OpenFoodFacts |

Status codes: `200` OK, `201` created, `400` bad input, `404` not found, `502` external API failed.
Inputs and outputs for every route: [docs/ROUTE_PLAN.md](docs/ROUTE_PLAN.md).

## Tests

```bash
pytest -v
```

## Project structure

```
inventory/   app.py (routes) · openfoodfacts.py (API client) · mock_data.py · cli.py
tests/       test_api · test_openfoodfacts · test_external_routes · test_mock_mode · test_cli
docs/        ROUTE_PLAN.md · inventory.postman_collection.json
```

Data is stored in an in-memory Python list, so it resets when the server restarts.

## References

Learn each part of this project from these official guides.

**Python and setup**
- [Python venv (virtual environments)](https://docs.python.org/3/library/venv.html)
- [Python tutorial](https://docs.python.org/3/tutorial/)
- [pip user guide](https://pip.pypa.io/en/stable/user_guide/)

**Flask (routes, requests, JSON)**
- [Flask quickstart](https://flask.palletsprojects.com/en/stable/quickstart/)
- [Flask testing](https://flask.palletsprojects.com/en/stable/testing/)
- [Application factory pattern](https://flask.palletsprojects.com/en/stable/patterns/appfactories/)

**REST and HTTP**
- [MDN: HTTP request methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)
- [MDN: HTTP status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)

**External API**
- [OpenFoodFacts API documentation](https://openfoodfacts.github.io/openfoodfacts-server/api/)
- [Requests library quickstart](https://requests.readthedocs.io/en/latest/user/quickstart/)

**CLI**
- [argparse tutorial](https://docs.python.org/3/howto/argparse.html)

**Testing**
- [pytest getting started](https://docs.pytest.org/en/stable/getting-started.html)
- [unittest.mock](https://docs.python.org/3/library/unittest.mock.html)
- [unittest](https://docs.python.org/3/library/unittest.html)

**Git, GitHub and Postman**
- [Pro Git book (free)](https://git-scm.com/book/en/v2)
- [Git branching basics](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)
- [GitHub: pull requests](https://docs.github.com/en/pull-requests)
- [Postman: send your first request](https://learning.postman.com/docs/getting-started/first-steps/sending-the-first-request/)
