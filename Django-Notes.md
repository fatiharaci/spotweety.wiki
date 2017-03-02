cd C:\Users\araci\AppData\Local\Programs\Python\Python27\Scripts
.\pip.exe install django

PS C:\Users\araci\AppData\Local\Programs\Python\Python27\Scripts> .\pip.exe freeze
appdirs==1.4.2
Django==1.10.5
packaging==16.8
pyparsing==2.1.10
six==1.10.0


> C:\Users\araci\AppData\Local\Programs\Python\Python27\Scripts\django-admin.py startproject

At this field i installed pycharm; which is really useful.

Django runs on MVC Model View Controller

Everything is an app on django.


> python manage.py startapp chester

### models.py

* we just created an app called chester; lets try classes under models.py
* django creates required db tables and etc...

> tools > Run manage.py task> migrate --> this migrates changes to db

### admin.py
* lets call the classes we created here

> from django.contrib import admin

> from chester.models import Beer, Brewery

* then lets register them to our db

> admin.site.register(Beer)

> admin.site.register(Brewery)


* it is time to restart

> manage.py makemigrations
> manage.py migrate




