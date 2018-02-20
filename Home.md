The wiki is currently just very sketchy.



# Fresh Setup

 * Create `/web.env` file
    * by renaming `/template_web.env` and adapting it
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
 * In project preferences under "PyDev - Django" set "Django manage.py" to `manage.py` and "Django settings module" to `docker_django.settings`.
 * Create database by right click on the project -> Django -> Migrate...
 * Run `manage.py createsuperuser` in directory `acc-web/web` to create superuser.
 * Run the development server by right click on the project -> Run As -> PyDev: Django.
 * Add environment variable DEBUG=true to created run configurations.

__TODO:__ Have a look at [Virtualenv](https://virtualenv.pypa.io/en/stable/), maybe it's better for development environment.


