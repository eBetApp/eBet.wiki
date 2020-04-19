## RUN THIS APP WITH DOCKER

### Run the app in dev mode

```sh
# Build
docker-compose down
`docker build -f Dockerfile.dev .`
# Run
docker-compose up --force-recreate
`docker-compose -f docker-compose.dev.yml up`
# Test it on port 3001 !
```

### Run the app in prod mod

```sh
# Build
docker-compose down
`docker build -f Dockerfile .`
# Run
docker-compose up --force-recreate
`docker-compose -f docker-compose up`
# Test it on port 3001 !
```

### Run all app's tests

Default docker-compose.dev.yml runs mys3 app on dev environment. To run tests, just replace `command:  [ "yarn", "dev" ]` by `command:  [ "yarn", "test" ]` in docker-compose.dev.yml.

### Possible issues and solutions

* Troubles to run any of these docker-compose files are possible if a postgres docker already exists (these docker-compose files create a postgres DB). In such cases, try this :

```sh
docker-compose down
docker-compose up --force-recreate
```
