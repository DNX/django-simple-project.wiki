To dump all users in current database:
```python
./manage.py dumpdata auth.User --natural --indent=4 > initial_auth_user.json
```