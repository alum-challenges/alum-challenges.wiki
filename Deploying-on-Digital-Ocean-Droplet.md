1. Set up a droplet on Digital Ocean
2. After setup, install pyenv using:
```sh
sudo apt update
sudo apt install python3-venv python3-dev libpq-dev postgresql postgresql-contrib nginx curl
python -m venv .venv
chmod +x .venv/bin/activate
./.venv/bin/activate
curl https://pyenv.run | bash
pyenv install 3.10.12
pyenv global 3.10.12
```
3. Add a deployment key for the repo using:
```sh
ssh-keygen
```
I set the default, no passphrase. Added the public key to the repository as a deployment key. This lets you clone the repo.

4. Clone and set up the repo:
```sh
git clone git@github.com:alum-challenges/alum-challenges.git
cd alum-challenges
git checkout production
python -m pip install --upgrade pip
python -m pip install --upgrade pipenv
python -m pip install --upgrade Django
python -m pipenv sync
```

5. Delete and re-clone the problems repo:
```sh
cd
cd alum-challenges
pipenv shell
cd challenges
rm -rf problems
git clone git@github.com:alum-challenges/problems.git
python manage.py sync_problems
```

6. Run the tests:
```sh
python -m pipenv run test
```

7. Install postgresql, set up DB. Obfuscated for security.
8. Change database settings in `settings.py` to match the new database.
9. Run:
```sh
python -m pipenv run makemigrations
python -m pipenv run migrate
python -m pipenv run test
```
