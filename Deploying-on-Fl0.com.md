## Making sure Django project is prepared for production

### Go through checklist https://docs.djangoproject.com/en/5.0/howto/deployment/checklist/

1. Generate a secret key and put it in .env in challenges directory

    ```tr -dc 'A-Za-z0-9!"#$%&'\''()*+,-./:;<=>?@[\]^_`{|}~' </dev/urandom | head -c 63; echo```

    This will print a random 63 character string

2. Change settings.py for production

    Set DEBUG mode to False

    Set ALLOWED_HOSTS to domain to protect against host header attacks

    Set SESSION_COOKIE_SECURE and CSRF_COOKIE_SECURE to True

3. Caching

    TODO

    Consider cached sessions for performance https://docs.djangoproject.com/en/5.0/topics/http/sessions/#cached-sessions-backend

4. Logging

    TODO 

    https://docs.djangoproject.com/en/5.0/topics/logging/

5. Error reporting

    TODO 

    https://docs.djangoproject.com/en/5.0/howto/error-reporting/

6. Run Django with Gunicorn (WSGI server

    TODO

    https://docs.djangoproject.com/en/5.0/howto/deployment/wsgi/gunicorn/

    https://docs.gunicorn.org/en/latest/install.html

## Deploying on Fl0.com steps

1. 

2.