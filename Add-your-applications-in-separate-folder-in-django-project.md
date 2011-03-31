You can find this piece of code in real project here: [simple_project/settings.py line 10](https://github.com/darii-denis/django-simple-project/blob/1c4d89af0f06f6d3d626c671fdfd3bf76c454994/simple_project/settings.py#L10)

All needed modifications you can find in this commit: 
1. [1c4d89a...](https://github.com/darii-denis/django-simple-project/commit/1c4d89af0f06f6d3d626c671fdfd3bf76c454994)

Put this code in your _settings.py_:
```python
sys.path.append(os.path.join(PROJECT_PATH, 'apps/'))
```
> Don't forget to define PROJECT_PATH first