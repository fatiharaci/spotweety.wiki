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


### Step Three: Install Django and Django-REST
```
pip install django
pip install djangorestframework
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

sudo apt-get install nginx

### Step Six: Install Gunicorn
Gunicorn is a very powerful Python WSGI HTTP Server. Since it is a Python package we need to first activate our virtualenv to install it. Here is how we do that:
```
source /opt/myenv/bin/activate
pip install gunicorn
```
