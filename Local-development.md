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
  "academic_degree": "Кандидат наук",
  "age": 31,
  "avatar": "https://api.adorable.io/avatars/256/a88ad79526be656acce8eb839ca9bf63.png",
  "blood_type": "O−",
  "email": "commander1964@yahoo.com",
  "first_name": "Ореста",
  "full_name": "Диляна Гулянникова",
  "gender": "Female",
  "height": "1.77",
  "identifier": "96-67/78",
  "language": "Немецкий",
  "last_name": "Белопашенцева",
  "name": "Аксулу",
  "nationality": "Латышка",
  "occupation": "Оператор ПК",
  "password": "dhewVsA+",
  "political_views": "Консервативные",
  "sexual_orientation": "Гетеросексуальность",
  "social_media_profile": "https://twitter.com/escudero_1954",
  "surname": "Духлебова",
  "telephone": "+7-(909)-812-74-78",
  "title": "Мисс",
  "university": "Госуниверситет нефти и газа имени Губкина",
  "username": "shearwater1825",
  "views_on": "Компромиссное",
  "weight": 50,
  "work_experience": 9,
  "worldview": "Агностицизм",
  "patronymic": "Ермолаевна",
  "inn": "732312020759",
  "kpp": "500087422",
  "bic": "040538445",
  "ogrn": "5747975945305",
  "passport": "31 16969437"
}
```

## Run tests

Create _test database: `createdb --host 172.19.0.10 --username postgres --password fakedata_test`

Run pytest: `PYTHONPATH=$(pwd) poetry run pytest`