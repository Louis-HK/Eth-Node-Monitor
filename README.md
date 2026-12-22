# Eth-Node-Monitor

[Louis-HK/Eth-Node-Monitor](https://github.com/Louis-HK/Eth-Node-Monitor) is a Flask dashboard for a single Ethereum node. No hosted endpoint or production service is defined in the repository.

## Request flow

Each request to `GET /` runs two sequential checks in `app.py` with a five-second timeout per request. Flask renders the results in `templates/index.html`. Static assets live in `static/`.

| Client | Local endpoint | Signal |
| --- | --- | --- |
| Geth | JSON-RPC on 127.0.0.1 port 8545 | `eth_syncing` |
| Beacon node | HTTP on 127.0.0.1 port 5052 | `/eth/v1/node/syncing` → `data.is_syncing` |

The page reports the clients’ own sync flags. It does not compare head heights or check finality.

## Run locally

Use Python 3 and a virtual environment from the repository root.

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python -m flask --app app run --host 127.0.0.1 --port 8000
```

Open http://127.0.0.1:8000/. Flask and Requests are unpinned. The URLs are Python constants (`GETH_RPC` and `BEACON_API`), with no environment overrides. Running `python app.py` directly binds all interfaces and can expose upstream errors.

## Operations

Check the failing client from the same host. Each page load contacts both clients. The monitor stores no history and has no database to restore. Recreate the environment and restore any local URL changes from the last working revision. A production WSGI service, authentication and TLS require separate provisioning.
