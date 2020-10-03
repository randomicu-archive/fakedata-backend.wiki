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