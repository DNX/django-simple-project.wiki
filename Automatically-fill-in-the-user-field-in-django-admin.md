You can find this piece of code in real project here: [simple_project](https://github.com/DNX/django-simple-project/blob/master/simple_project/) or direct in this file: [admin.py](https://github.com/DNX/django-simple-project/blob/67920342b8f28359526bdc86028157af52c24e08/simple_project/apps/core/admin.py)

All needed modifications you can find in this commit: 
1. [67920342...](https://github.com/DNX/django-simple-project/commit/67920342b8f28359526bdc86028157af52c24e08)

Put this code in your _ModelAdmin class_:
```python
def save_model(self, request, obj, form, change):
    if not change:
        obj.user = request.user
    super(self.__class__, self).save_model(request, obj, form, change)
```

You can find this piece of code in real project here: [simple_project](https://github.com/DNX/django-simple-project/blob/master/simple_project/) or direct in this file: [admin.py](https://github.com/DNX/django-simple-project/blob/67920342b8f28359526bdc86028157af52c24e08/simple_project/apps/core/admin.py)

All needed modifications you can find in this commit: 
1. [67920342...](https://github.com/DNX/django-simple-project/commit/67920342b8f28359526bdc86028157af52c24e08)