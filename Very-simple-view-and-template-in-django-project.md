You can find this piece of code in real project here: [simple_project/settings.py](https://github.com/darii-denis/django-simple-project/)

All needed modifications you can find in this commit: 
[d333e1a...](https://github.com/darii-denis/django-simple-project/commit/d333e1a6eb344c7be35e67dcec42e200442c84b7#L0R0)

1. add [index.html](https://github.com/darii-denis/django-simple-project/blob/d333e1a6eb344c7be35e67dcec42e200442c84b7/simple_project/apps/core/templates/index.html) file in your templates folder and put in it this content:

```html
<!doctype html>
<html>
    <head>
        <title>{{ message }}</title>
    </head>
    <body>
        <h1>{{ message }}</h1>
    </body>
</html>
```
2. modify [views.py](https://github.com/darii-denis/django-simple-project/blob/d333e1a6eb344c7be35e67dcec42e200442c84b7/simple_project/apps/core/views.py) file in your application in order to have this content:

```python
from django.shortcuts import render_to_response

def index(request):
    return render_to_response("index.html", {
        "message": "Hello, world! This is django-simple-project!",
    })
```

3. Don't forget to add a rule in [urls.py](https://github.com/darii-denis/django-simple-project/blob/d333e1a6eb344c7be35e67dcec42e200442c84b7/simple_project/urls.py#L17) of your project:

```python
(r'^$', "core.views.index"),
```

You can find this piece of code in real project here: [simple_project/settings.py](https://github.com/darii-denis/django-simple-project/)

All needed modifications you can find in this commit: 
[d333e1a...](https://github.com/darii-denis/django-simple-project/commit/d333e1a6eb344c7be35e67dcec42e200442c84b7#L0R0)