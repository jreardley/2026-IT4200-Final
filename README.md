# IT4200 Final

A small Flask API that returns Pokemon data as JSON.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Run the app

```bash
python app.py
```

The API runs at http://127.0.0.1:8000/

## Run the tests

```bash
pytest
```

## Endpoints

| Method | Path | Description |
| --- | --- | --- |
| GET | `/` | Welcome message and list of endpoints |
| GET | `/pokemon` | All Pokemon, optionally filtered with `?type=` |
| GET | `/pokemon/bug` | All Bug type Pokemon |
| GET | `/pokemon/<id>` | One Pokemon by id |
| GET | `/pokemon/name/<name>` | One Pokemon by name |
| GET | `/pokemon/<id>/evolution` | Evolution chain starting at that Pokemon |
| GET | `/pokemon/<id>/stats` | Base stats and stat total |
| GET | `/types` | Every type in the dataset |
| GET | `/areas` | Every region and its towns |
| GET | `/areas/<region>` | One region and its towns |
| GET | `/random` | A random Pokemon |
| GET | `/battle?first=<id>&second=<id>` | Compare two Pokemon by stat total |
| POST | `/pokemon` | Add a Pokemon |

## Description
A Flask API in Docker that returns Pokemon data, with testing from GitHub Actions.

## Docker
```bash
docker build -t it4200-pokemon-api .
docker run -d -p 8000:8000 --name pokemon-api it4200-pokemon-api

## Changelog
- fixed type filter, bug route, and name search so uppercase/lowercase doesn't break things
- took out duplicate routes on /
- added /health route and a test for it
- added Dockerfile and .dockerignore
- added github actions workflow to run pytest and build the docker image
- merged branches into main and tagged v1.0.0
