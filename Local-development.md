## Docker environment

Create docker network with name `containers`: `docker network create --subnet=172.19.0.0/16 containers`

Run Postgresql container there and assign 172.19.0.10 as IP address: `docker run --rm --network containers --ip=172.19.0.10 --name database --detach --env POSTGRES_PASSWORD=password -e POSTGRES_DB=fakedata postgres:13-alpine`

Create `.env` from `.env.example` and change database url: 
```
# Database configuration
POSTGRES_SERVER=172.19.0.10
POSTGRES_DB=fakedata
POSTGRES_USER=postgres
POSTGRES_PASSWORD=password

# Database connection string
FAKEDATA_DATABASE_URL=postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@${POSTGRES_SERVER}/${POSTGRES_DB}
FAKEDATA_TEST_DATABASE_URL=postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@${POSTGRES_SERVER}/${POSTGRES_DB}_test

# Gunicorn configuration
WORKERS_PER_CORE=1
WEB_CONCURRENCY=3
```

`echo "dotenv" > .envrc`

`direnv allow`

Run migrations: `yoyo apply -vv --batch --database "$FAKEDATA_DATABASE_URL"`

Run application: `PYTHONPATH=$(pwd) uvicorn app.main:app --reload --workers 1 --host 0.0.0.0 --port 8000`

Check if it works: `curl localhost:8000/v1/ru/person | jq`

```
{
  "age": 54,
  "email": "squamipennes1999@outlook.com",
  "first_name": "Дуня",
  "full_name": "Моргачева Дуня Исидоровна",
  "gender": "Female",
  "height": "1.65",
  "identifier": "85-03/74",
  "last_name": "Моргачева",
  "nationality": "Шведка",
  "occupation": "Флорист",
  "password": "FzpQkEtM",
  "political_views": "Коммунистические",
  "telephone": "+7-(929)-150-18-46",
  "title": "Мисс",
  "university": "Филиал Академии Генеральной прокуратуры РФ",
  "username": "Corporeal_1957",
  "weight": 54,
  "work_experience": 32,
  "patronymic": "Исидоровна",
  "inn": "701978780737",
  "kpp": "210041052",
  "bic": "040326466",
  "ogrn": "1040528852748",
  "passport": "57 12426291"
}
```

## Run tests

Create _test database: `createdb --host 172.19.0.10 --username postgres --password fakedata_test`

Run pytest: `PYTHONPATH=$(pwd) poetry run pytest`

## Run migrations container

`docker run --rm --network containers --ip=172.19.0.99 --name database-migration --env "FAKEDATA_DATABASE_URL=postgresql://postgres:password@database/fakedata" ghcr.io/randomicu/fakedata-database`