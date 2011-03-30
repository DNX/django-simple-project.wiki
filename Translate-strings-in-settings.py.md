You can find this piece of code in real project here: [simple_project/settings.py](https://github.com/darii-denis/django-simple-project/blob/master/simple_project/settings.py#L12)

If you define a custom LANGUAGES setting, it's OK to mark the languages as translation strings (as in the default value referred to above) -- but use a "dummy" _() (or gettext() if you want) function, not the one in django.utils.translation. You should **never import django.utils.translation** from within your settings file, because that module in itself depends on the settings, and that would cause a circular import.

The solution is to use a "dummy" _() function. Here's a sample settings file:
```python
_ = lambda s: s

# A tuple of all available languages.
LANGUAGES = (
    ('en', _('English')),
    ('it', _('Italian')),
)
```

With this arrangement, django-admin.py makemessages will still find and mark these strings for translation, but the translation won't happen at runtime -- so you'll have to remember to wrap the languages in the real gettext() in any code that uses LANGUAGES at runtime.

You can find this piece of code in real project here: [simple_project/settings.py](https://github.com/darii-denis/django-simple-project/blob/master/simple_project/settings.py#L12)

SOURCE: [Django documentation](http://docs.djangoproject.com/en/dev/ref/settings/#languages)