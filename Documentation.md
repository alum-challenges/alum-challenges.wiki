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