# Preparing a development environment
First clone the repository.

You have to have `python3` in your `$PATH`. Production version is running on 3.6, but anything 3.2+ _should_ work, although not tested at all.

For the first run, the script `bin/init-run.sh` is prepared for you (it's quite short). You need to run it only once. It will ask you for credentials you want to have for a superuser. Choose whatever you want, it doesn't matter for development. 

Now you should be up and running on `127.0.0.1:8000`. You can sign in to admin interface on `127.0.0.1:8000/admin` with username (not email) and password you have created above (`createsuperuser` part). When you kill the server by CTRL+C, you can invoke it again by `python manage.py runserver`. 

**The database will be empty and you won't see e.g. menus as you can see in a production version on http://efektivni-altruismus.cz!** This is because menus and posts are considered as a dynamic content stored in the production database. Ask Daniel for a copy of it or some dump data. We don't have it versioned here for security reasons (but it is backed up of course). 

# Problems with sites queries
When you try to access `/admin`, you are very probably going to see an error `site matching query does not exist` or `NoneType does not have attribute objects`. This can be solved by adding the current site (e.g. `something.efektivni-altruismus.cz` to your `/etc/hosts` (or better, everything):

```
127.0.0.1 efektivni-altruismus.cz
127.0.0.1 cfar.efektivni-altruismus.cz
127.0.0.1 pomahej-efektivne.efektivni-altruismus.cz
```

# Structure of a project
The site is using python `wagtail` CMS and Bootstrap 4.

Everything regarding the site itself is in `website` directory. `eacr` directory contains settings file in `settings/base.py` and also a `static` directory with all the static assets (CSS, JS, static imgs). 

Templating is easy. There is `eacr/templates/base.html`, which is super important. `homepage` template in `home/templates/home_page.html` inherits from the `base.html` and `blog/templates/*` inherits from `homepage.html. 

There is quite good [wagtail documentation](http://docs.wagtail.io/en/v1.9/). Otherwise it is regular django project, so more about e.g. django templates is [here](https://docs.djangoproject.com/en/1.10/topics/templates/).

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