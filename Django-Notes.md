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









##DJANGO WEBSITE TUTORIALS

* Some of these applications make use of at least one database table, though, so we need to create the tables in the database before we can use them. To do that, run the following command:

> python manage.py migrate

* When Database actions are fpython manage.py makemigrations pollsinished we need to install our newly created app; namely chester as follows: we finally need to make migrate for any DB changes

> python manage.py makemigrations chester

* After creating a new app; you can make it modifyable through chester/admin.py as follows:

> from django.contrib import admin

> from .models import Beer

> admin.site.register(Beer)


### VIEWS

* Lets Write a view that takes argument:

> def detail(request, question_id):

>     return HttpResponse("You're looking at question %s." % question_id)

> def results(request, question_id):

>     response = "You're looking at the results of question %s."

>     return HttpResponse(response % question_id)

> def vote(request, question_id):

>     return HttpResponse("You're voting on question %s." % question_id)




### URLS
* Between followin url patterns are written : urlpatterns = [ ]

* Each request handled starts with ^r'

* ends with $

* / are accepted as dividers

* (?P<question_id>[0-9]+) varibles can be send and taken through this variables
SAMPLES
>    # ex: /polls/    url(r'^$', views.index, name='index'),

>    # ex: /polls/5/    url(r'^(?P<question_id>[0-9]+)/$', views.detail, name='detail'),

>    # ex: /polls/5/results/    url(r'^(?P<question_id>[0-9]+)/results/$', views.results, name='results'),









###DJANGO SHELL COMMANDS

> python manage.py shell

> from beer.models import Beer, Brewery (we could say * too instead of a class)

> dir (Beer)

> dir(Beer.objects) 

> beers = Beer.objects.all()

> bomonti = beers[0]

> efes.slug

> dir (efes.brewery)






### MANAGE.PY COMMANDS

> python manage.py createsuperuser

> python manage.py runserver

> python manage.py startapp chester

> python manage.py migrate

> python manage.py makemigrations chester

> 





