## At first

Django will take for its 'admin/index.html' template the firts one it finds in the INSTALLED_APPS. That's why initially, 'django.contrib.admin' is the first app loaded.

## So how to override the admin template with my template instead of the one provided with Silly Adminplus ?

Easy :

In INSTALLED_APPS, set 'django_silly_adminplus' with your local apps instead of setting it on top (but before '_adminplus' if you use it too). Then set the app of yours that contains the template 'admin/base.html' on top of INSTALLED_APPS.

Done !

## Little tip

You can use the django's 'admin/base.html' (found on django's github of course) as a base to create your own 'admin/base.html', then just add the admin+ button wherever you want:

```html

{% if user.is_active and user.is_staff %}
<a href="{% url 'adminplus:adminplus' %}">
    Admin +
</a>
{% endif %}

```

