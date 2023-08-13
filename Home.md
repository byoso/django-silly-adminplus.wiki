# Installation

`pip install dango-silly-adminplus`

*settings.py*
```python
INSTALLED_APPS = [
    'django_silly_adminplus',  # <- here before the admin
    'django.contrib.admin',
    # ...
```

*urls.py*
```python
urlpatterns = [
    # ...
    path('', include('django_silly_adminplus.urls'),
    # ...
]
```

# Optionnal settings defaults

*settings.py*
```python
SILLY_ADMINPLUS = {
    'TEMPLATE': 'adminplus.html',
    'DSAP_PREFIX: 'dsap/',
}
```

# Obtain a pre-built template

Go in the 'templates' directory you want to make de template appear:
`$ python -m django_silly_adminplus.cmd plop template`

Now you have a 'adminplus.html' template, filled with quite a lot of unnecessary things, remove what you don't need, shape it to your liking.
