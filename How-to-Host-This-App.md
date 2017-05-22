### Step One: Update Packages

Before we do anything, we need to make sure that all the packages installed on our VPS are up to date. In order to do this, connect to your desired VPS via SSH and run the following commands:

```
sudo apt-get update
sudo apt-get upgrade
```

### Step Two: Install and Create Virtualenv
```
sudo apt-get install python-virtualenv
```

That's all there is to it! Now let's create our virtualenv so we can install Django and other Python packages within it:
```
sudo virtualenv /opt/myenv
source /opt/myenv/bin/activate
```
You should see thah this added to your beginning of your terminal prompt (myenv)root@ubuntu:~#


### Step Three: Install Django and Django-REST - corsheaders - twython
```
pip install django
pip install djangorestframework
pip install django-cors-headers
pip install twython
```


### Step Four: Install PostgreSQL
Since we don't need our virtualenv active for this part, run the following command to deactivate:
```
deactivate
sudo apt-get install libpq-dev python-dev
sudo apt-get install postgresql postgresql-contrib
```

### Step Five: Install NGINX
NGINX is an incredibly fast and light-weight web server. We will use it to serve up our static files for our Django app. To install it just run this command:

```
sudo apt-get install nginx
```

### Step Six: Install Gunicorn
Gunicorn is a very powerful Python WSGI HTTP Server. Since it is a Python package we need to first activate our virtualenv to install it. Here is how we do that:
```
source /opt/myenv/bin/activate
pip install gunicorn

```

### Step Eight: Create a Django Project
Lets create and check our spoTweety project

```
source /opt/myenv/bin/activate
django-admin.py startproject spoTweety
cd /opt/myenv
ls
```

pip install psycopg2

### Configure Your VPS
sudo nano /etc/nginx/sitcp 

Now enter the following lines of code into the open editor:

server {
    server_name yourdomainorip.com;

    access_log off;

    location /static/ {
        alias /opt/myenv/static/;
    }

    location / {
        proxy_pass http://127.0.0.1:8001;
        proxy_set_header X-Forwarded-Host $server_name;
        proxy_set_header X-Real-IP $remote_addr;
        add_header P3P 'CP="ALL DSP COR PSAa PSDa OUR NOR ONL UNI COM NAV"';
    }
}

/etc/nginx/sites-enabled like this:

cd /etc/nginx/sites-enabled
Once there, run this command:

sudo ln -s ../sites-available/myproject


Now edit your database settings to look like the following, using your database name, user, and password instead of the ones shown below:

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.psycopg2', # Add 'postgresql_psycopg2', 'mysql', 'sqlite3' or 'oracle'.
        'NAME': 'mydb',                      # Or path to database file if using sqlite3.
        # The following settings are not used with sqlite3:
        'USER': 'myuser',
        'PASSWORD': 'password',
        'HOST': '',                      # Empty for localhost through domain sockets or '127.0.0.1' for localhost through TCP.
        'PORT': '',                      # Set to empty string for default.
    }
}
Now edit your static files settings:

STATIC_ROOT = '/opt/myproject/static/'

STATIC_URL = '/static/'


python manage.py collectstatic



/etc/nginx/sites-available/default

sudo service nginx restart


