# Documentation
## Environment
This project uses [Pipenv](https://pipenv.pypa.io/en/latest/). To add new packages, add it under `[packages]` in Pipfile, then run `pipenv sync`
## Tailwind
To regenerate the css classes, run this from the root directory:
```
./challenges/tailwindcss -i challenges/challenges_app/static/tailwind_input.css -o challenges/challenges_app/static/tailwind.css --watch

```
## Syncing problem sets
To sync problem sets, run this from the root directory:
```
python challenges/manage.py sync_problems
```