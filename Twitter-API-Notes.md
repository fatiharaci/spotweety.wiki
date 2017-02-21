* Twitter requires a twitter user account to login to API
* Twitter uses OAuth to provide authorized access to its API.


REQUIRED PACKAGES
------------------


| Package       | Status        | 
| ------------- |:-------------:| 

|Django==1.9.1 | done|
|dj-database-url==0.3.0| done|
|gunicorn==19.1.1 | done|
|psycopg2==2.5.1 | done |
python-social-auth==0.2.21
social-auth-core
social-auth-app-django
python-twitter==2.2
django-adminrestrict
django-csp==2.0.3
Fabric==1.7.0
hachoir-core
hachoir-parser
hachoir-metadata
cryptography
pycrypto


PS C:\Users\araci\Dropbox\SWE\swe573\twitter\django-rest-apis>
PS C:\Users\araci\Dropbox\SWE\swe573\twitter\django-rest-apis> pip install -r requirements.txt
Collecting Django==1.9.1 (from -r requirements.txt (line 1))
  Retrying (Retry(total=4, connect=None, read=None, redirect=None)) after connection broken by 'ReadTimeoutError("HTTPSC
onnectionPool(host='pypi.python.org', port=443): Read timed out. (read timeout=15)",)': /simple/django/
  Downloading Django-1.9.1-py2.py3-none-any.whl (6.6MB)
    100% |################################| 6.6MB 105kB/s
Collecting dj-database-url==0.3.0 (from -r requirements.txt (line 2))
  Downloading dj_database_url-0.3.0-py2.py3-none-any.whl
Collecting gunicorn==19.1.1 (from -r requirements.txt (line 3))
  Downloading gunicorn-19.1.1-py2.py3-none-any.whl (104kB)
    100% |################################| 112kB 395kB/s
Collecting psycopg2==2.5.1 (from -r requirements.txt (line 4))
  Downloading psycopg2-2.5.1.tar.gz (684kB)
    100% |################################| 686kB 419kB/s
    Complete output from command python setup.py egg_info:
    running egg_info
    creating pip-egg-info\psycopg2.egg-info
    writing dependency_links to pip-egg-info\psycopg2.egg-info\dependency_links.txt
    writing pip-egg-info\psycopg2.egg-info\PKG-INFO
    writing top-level names to pip-egg-info\psycopg2.egg-info\top_level.txt
    writing manifest file 'pip-egg-info\psycopg2.egg-info\SOURCES.txt'
    warning: manifest_maker: standard file '-c' not found

    Error: pg_config executable not found.

    Please add the directory containing pg_config to the PATH
    or specify the full executable path with the option:

        python setup.py build_ext --pg-config /path/to/pg_config build ...

    or with the pg_config option in 'setup.cfg'.

    ----------------------------------------
Command "python setup.py egg_info" failed with error code 1 in C:\Users\araci\AppData\Local\Temp\pip-build-0feoia0a\psyc
opg2\
PS C:\Users\araci\Dropbox\SWE\swe573\twitter\django-rest-apis>




Python Social Auth (https://github.com/omab/python-social-auth)
Python Twitter (https://github.com/bear/python-twitter)
south (http://south.aeracode.org/)
Fabric (http://www.fabfile.org/)

