You can find this piece of code in real project here: [simple_project/settings.py](https://github.com/darii-denis/django-simple-project/blob/master/simple_project/settings.py#L23)

Put this code in your settings.py:
```python
# START email configuration #
EMAIL_USE_TLS = True
EMAIL_HOST = 'smtp.gmail.com'
EMAIL_HOST_USER = 'example@gmail.com' # put your gmail email
EMAIL_HOST_PASSWORD = 'exampleGmailPassword' # put your gmail password
EMAIL_PORT = 587

EMAIL_SUBJECT_PREFIX = '[Simple Project] ' # personalize this prefix

SEND_BROKEN_LINK_EMAILS = False
# END email configuration #
```
You can find this piece of code in real project here: [simple_project/settings.py](https://github.com/darii-denis/django-simple-project/blob/master/simple_project/settings.py#L23)
