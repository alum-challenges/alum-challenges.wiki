# Documentation
## Environment
This project uses [Pipenv](https://pipenv.pypa.io/en/latest/). To add new packages, add it under `[packages]` in Pipfile, then run `pipenv sync`

`pipenv shell` to get a shell of the environment

`pipenv run server` to start the server

or

`python challenges/manage.py runserver` inside the environment
## Tailwind
To regenerate the css classes, run this from the `alum-challenges/challenges` directory:
```
./tailwindcss -i challenges_app/static/tailwind_input.css -o challenges_app/static/tailwind.css --watch

```
## Syncing problem sets
To sync problem sets, run this from the root `alum-challenges/` directory:
```
python challenges/manage.py sync_problems
```
## Testing
To run tests, execute this command from the root `alum-challenges` directory:
```
python challenges/manage.py test
```
* If you are new to this project and want to add your own tests, then you will be able to find necessary files in `alum-challenges/tests/` directory.
* In order to add tests for template related functions, you can add them into `test_templates.py` file.
* Additional files for testing purposes can be found in `tests_files` folder.
* Make sure adding `test_` in front of every test file you have created directly in `alum-challenges/tests/` directory. 