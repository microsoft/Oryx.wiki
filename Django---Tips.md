Oryx attempts to build and run [Django](https://www.djangoproject.com/) apps appropriately, but some configuration is not automated, so following are instructions for setting this yourself. If you'd like us to include these automatically please [open an issue](https://github.com/Microsoft/Oryx/issues/new), thanks!

You may also want to review Heroku's [django-heroku](https://github.com/heroku/django-heroku/blob/master/django_heroku/core.py) package for ideas.

1. Add App Service's default suffix to the list of allowed hosts in `settings.py`:

    ```python
    // settings.py
    ALLOWED_HOSTS = [
        '.azurewebsites.net'
    ]
    ```

1. Oryx runs `manage.py collectstatic` on your behalf unless you specify the `DISABLE_COLLECTSTATIC` env var (see our [configuration doc](. But make sure you've set STATIC_ROOT in `settings.py`:

    ```python
    // settings.py
    STATIC_ROOT = './static/'
    ```

1. To host static files in your web app, add the [whitenoise](https://pypi.org/project/whitenoise) package to `requirements.txt` and the configuration for it to `settings.py`.

    ```txt
    # requirements.txt
    whitenoise==4.1.2
    ```

    ```python
    // settings.py
    MIDDLEWARE = [
        'django.middleware.security.SecurityMiddleware',
        'whitenoise.middleware.WhiteNoiseMiddleware',
        'django.contrib.sessions.middleware.SessionMiddleware',
        'corsheaders.middleware.CorsMiddleware',
        'django.middleware.common.CommonMiddleware',
        'django.middleware.csrf.CsrfViewMiddleware',
        'django.contrib.auth.middleware.AuthenticationMiddleware',
        'django.contrib.messages.middleware.MessageMiddleware',
        'django.middleware.clickjacking.XFrameOptionsMiddleware',
    ]

    STATICFILES_STORAGE = 'whitenoise.storage.CompressedManifestStaticFilesStorage'
    ```

1. To apply database schema migrations following a build, create a post-build shell script and set its repo-relative path in the `POST_BUILD_SCRIPT_PATH` environment variable, e.g. `POST_BUILD_SCRIPT_PATH=./scripts/post.sh`. The script should contain the following.

    ```bash
    #! /usr/bin/env sh
  
    python manage.py migrate
    ```