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
    * TODO: Maybe this can be done with some initial fixtures for auth.



