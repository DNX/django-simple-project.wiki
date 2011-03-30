You can find this piece of code in real progect here: [simple_project/settings.py line 18](https://github.com/darii-denis/django-simple-project/blob/master/simple_project/settings.py#L18)
```python
# put this code in your settings.py
EMAIL_USE_TLS = True
EMAIL_HOST = 'smtp.gmail.com'
EMAIL_HOST_USER = 'example@gmail.com'
EMAIL_HOST_PASSWORD = 'myGmailPassword'
EMAIL_PORT = 587

EMAIL_SUBJECT_PREFIX = '[Simple Project] '

SEND_BROKEN_LINK_EMAILS = False
```
You can find this piece of code in real progect here: [simple_project/settings.py line 18](https://github.com/darii-denis/django-simple-project/blob/master/simple_project/settings.py#L18)
