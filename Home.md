The wiki is currently just very sketchy.



# Fresh Setup

 * Create `/.env` file
    * by adapting and renaming `/env_template`
 * Initial [migration](https://docs.djangoproject.com/en/1.8/topics/migrations/)
    * `./manage.py migrate`
   This has to be done in both, development and production containers.
 * [Collect static files](https://docs.djangoproject.com/en/1.8/ref/contrib/staticfiles/)
    * `./manage.py collectstatic`
   This has to be done in the development containers, which will save the files in the host machine, so they can be used later also in the production containers.
 * Create users
    * `./manage.py createsuperuser`



# Setup in Eclipse

 * Install [PyDev](http://www.pydev.org/) and make it work with Python 3.
 * Create a new PyDev project with project directory `acc-web/web`.
 * Convert the project to Django projecy by right click on the project -> PyDev -> Set as Django Project.
 * In project preferences under "PyDev - Django" set "Django manage.py" to `manage_eclipse.py` and "Django settings module" to `docker_django.settings`.
 * Create database by right click on the project -> Django -> Migrate...
 * Run `manage_eclipse.py createsuperuser` in directory `acc-web/web` to create superuser.
 * Run the development server by right click on the project -> Run As -> PyDev: Django.

__TODO:__ Environment for running from Eclipse is hardcoded in `manage_eclipse.py`, which is not a good idea :-P It may be better idea to use something like [Virtualenv](https://virtualenv.pypa.io/en/stable/), but I need to learn it first.


