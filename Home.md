# Installation

3 Options are possible.


## Option 1: Install only the template
You will only be able to add links to your features on the template, nothing too fancy.

### Minimal settings

`pip install dango-silly-adminplus`

*settings.py*
```python
INSTALLED_APPS = [
    'django_silly_adminplus',  # <- here before the admin
    'django.contrib.admin',
    # ...
]
```

*urls.py (of the project)*
```python
urlpatterns = [
    # ...
    path('', include('django_silly_adminplus.urls'),
    # ...
]
```

### Optionnal settings defaults

*settings.py*
```python
SILLY_ADMINPLUS = {
    'TEMPLATE': 'adminplus.html',
    'DSAP_PREFIX: 'dsap/',
}
```

### Get a pre-built template

Go in the 'templates' directory you want to make de template appear:

`$ python -m django_silly_adminplus.cmd plop template`

Now you have a 'adminplus.html' template, filled with quite a lot of unnecessary things, remove what you don't need, shape it to your liking.



## Option 2: Install the app '_adminplus'

The template have a ready-to-use feature that allow you to create new users directly from here (with a properly set password). You can still improve the template to your liking, and the app '_adminplus' is ready for that.

### Minimal settings

`$ pip install dango-silly-adminplus`

In the root directory of your project:

`$ python -m django_silly_adminplus.cmd plop adminplus`

Now the app '_adminplus' have been created.

*settings.py*
```python
INSTALLED_APPS = [
    'django_silly_adminplus',  # <- here before the admin
    'django.contrib.admin',
    # ...
    '_adminplus', # <- and that with your local apps
]

SILLY_ADMINPLUS = {
    'USE_ADMINPLUS_APP': True,
}
```

*urls.py (of the project)*
```python
urlpatterns = [
    # ...
    path('', include('django_silly_adminplus.urls'),
    # ...
]
```

## Option 3: Install the app '_adminplus' with a Configuration singleton ready to use

Why ?

It can be usefull to open / close things in your apps while running (e.g: close subscriptions while in closed beta testing)

### Steps: 

In the root directory of your project:

`$ python -m django_silly_adminplus.cmd plop adminplus`

Everything else is the same as Option 2.

### Plus: `$ ./manage.py migrate`


