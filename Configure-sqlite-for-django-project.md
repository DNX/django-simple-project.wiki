You can find this piece of code in real project here: [simple_project/settings.py](https://github.com/darii-denis/django-simple-project/blob/master/simple_project/settings.py#L33)

Put this code in your settings.py:
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3', # Add 'postgresql_psycopg2', 'postgresql', 'mysql', 'sqlite3' or 'oracle'.
        'NAME': os.path.join(PROJECT_PATH, 'db/simple-project.db'), # Or path to database file if using sqlite3.
        'USER': '', # Not used with sqlite3.
        'PASSWORD': '', # Not used with sqlite3.
        'HOST': '', # Set to empty string for localhost. Not used with sqlite3.
        'PORT': '', # Set to empty string for default. Not used with sqlite3.
    }
}
```
> Don't forget to create **db/** folder in your project root and to give to it and to database file **write permission**

You can find this piece of code in real project here: [simple_project/settings.py](https://github.com/darii-denis/django-simple-project/blob/master/simple_project/settings.py#L33)