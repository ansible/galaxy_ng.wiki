Tests are divided into functional tests and unit tests.

## Functional tests

Functional tests have to be run in a container via the galaxy_ng django-manage tool called 'manage.py'. The ./compose.py tools is used to launch the containers.

To run functional tests:

```
./compose run --rm api manage test galaxy_ng.tests.functional
```

## Unit tests

Unit tests have to be run in a container via the galaxy_ng django-manage tool called 'manage.py'. The ./compose.py tools is used to launch the containers.

To run unit tests:

```
./compose run --rm api manage test galaxy_ng.tests.unit
```

## Running all the tests

To run functional and unit tests:

```
./compose run --rm api manage test galaxy_ng.tests
```