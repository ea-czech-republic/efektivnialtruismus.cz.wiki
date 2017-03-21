# Preparing a development environment
First clone the repository.

You have to have `python3` in your `$PATH`. Production version is running on 3.6, but anything 3.2+ _should_ work, although not tested at all.

For the first run, the script `bin/init-run.sh` is prepared for you (it's quite short). You need to run it only once. It will ask you for credentials you want to have for a superuser. Choose whatever you want, it doesn't matter for development. 

Now you should be up and running on `127.0.0.1:8000`. You can sign in to admin interface on `127.0.0.1:8000/admin` with username (not email) and password you have created above (`createsuperuser` part). When you kill the server by CTRL+C, you can invoke it again by `python manage.py runserver`. 

# Technologies used
The site is using python `wagtail` CMS and Bootstrap 4.

# Environment
We have a single setting file and the configuration for different environment (production, beta, development, ...) are set up by appropriate environment variables. For development, you have `bin/development-env.sh`. You can source all variables from a file by:
```
set -a
source bin/development-env.sh
set +a
```
and then run a server by `python manage.py runserver` as usual. 

# Few notes
As for system dependencies, you may need some additional libraries for `pillow`, but I think it is not needed for development.