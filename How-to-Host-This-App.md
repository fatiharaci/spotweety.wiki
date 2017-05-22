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




