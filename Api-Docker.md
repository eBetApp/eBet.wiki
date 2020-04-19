## BUILD IMAGES

* docker build -f Dockerfile.dev .

* docker build -f Dockerfile .

## RUN THIS APP WITH DOCKER

### Run the app in dev mode

From app folder in Docker CLI, run command `docker-compose -f docker-compose.dev.yml up`.

### Run the app in prod mod

From app folder in Docker CLI, run command `docker-compose up`.

### Run all app's tests

Default docker-compose.dev.yml runs mys3 app on dev environment. To run tests, just replace `command:  [ "yarn", "dev" ]` by `command:  [ "yarn", "test" ]` in docker-compose.dev.yml.

### Possible issues and solutions

* Troubles to run any of these docker-compose files are possible if a postgres docker already exists (these docker-compose files create a postgres DB). In such cases, try this :

```sh
docker-compose down
docker-compose up --force-recreate
```
