You can find this piece of code in real project here: [core/admin.py](https://github.com/darii-denis/django-simple-project/blob/5755d585e3962df1e8412d6a95cf6ab071ac4fdc/simple_project/apps/core/admin.py)

All needed modifications you can find in this commit: 
1. [5755d58...](https://github.com/darii-denis/django-simple-project/commit/5755d585e3962df1e8412d6a95cf6ab071ac4fdc)

Add [admin.py](https://github.com/darii-denis/django-simple-project/commit/5755d585e3962df1e8412d6a95cf6ab071ac4fdc) file in your application root with this content:
```python
from django.contrib import admin
from core.models import *

class MessageAdmin(admin.ModelAdmin):
    pass

admin.site.register(Message, MessageAdmin)
```

Restart your server and go in your admin to see the changes.
> Don't forget to enable the admin first as explained here: [Enable django admin](https://github.com/darii-denis/django-simple-project/wiki/Enable-django-admin)