You can find this piece of code in real project here: [simple_project](https://github.com/DNX/django-simple-project/blob/master/simple_project/)

All needed modifications you can find in this commit: 
1. [0cd40036...](https://github.com/DNX/django-simple-project/commit/0cd40036eacf553a801a8dc0993198dd721baa3c)

Put this code in your _.py_ file:
```python
from django.contrib.auth.models import User
def username_present(username):
    if User.objects.filter(username=username).exists():
        return True
    
    return False
```