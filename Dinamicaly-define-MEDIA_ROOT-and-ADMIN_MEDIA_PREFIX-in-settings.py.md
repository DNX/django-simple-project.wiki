You can find this piece of code in real project here: [simple_project/settings.py](https://github.com/darii-denis/django-simple-project/blob/master/simple_project/settings.py)

All needed modifications you can find in this commit: [73c914e...](https://github.com/darii-denis/django-simple-project/commit/73c914e94be880073747a44c192ea18c0a6aa749)

```python
import os

PROJECT_PATH = os.path.realpath(os.path.dirname(__file__))

MEDIA_ROOT = os.path.join(PROJECT_PATH, 'media/')

ADMIN_MEDIA_PREFIX = "%sadmin/" % MEDIA_URL
```

You can find this piece of code in real project here: [simple_project/settings.py](https://github.com/darii-denis/django-simple-project/blob/master/simple_project/settings.py)

All needed modifications you can find in this commit: [73c914e...](https://github.com/darii-denis/django-simple-project/commit/73c914e94be880073747a44c192ea18c0a6aa749)