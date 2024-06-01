### Install webadmin on macOS:

Install virtualenv:

    sudo easy_install virtualenv

Create a new virtual environment:

    cd /Users/Shared

    virtualenv munkiwebadmin_env

Go in to the created virtual enviroment:

    cd munkiwebadmin_env
    source bin/activate

Install django and tools for django

    pip install django==1.6.9  (Python2.6)
    pip install django==1.7.2  (Python2.7)

    pip install django-tokenapi==0.2.2
    pip install django-guardian==1.2.5

Clone MunkiWebAdmin

    git clone https://github.com/SteveKueng/munkiwebadmin.git

    cd munkiwebadmin
    git checkout tags/v0.3

    cd munkiwebadmin
    cp settings_template.py settings.py

Edit settings.py:

* Set ADMINS to an administrative name and email
* Set TIME_ZONE to the appropriate timezone
* Under INSTALLED_APPS uncomment django_wsgiserver
* Set MUNKI_REPO_DIR to the local filesystem path to your munki repo. (In this case, /Users/Shared/munki_repo)
* Make other edits as you feel comfortable  

---
    cd ..
    python manage.py syncdb

if syncdb does not create any user execute:
    
    python manage.py createsuperuser --username=admin

collect all static files:

    python manage.py collect static

start webserver:

    python manage.py runserver 0.0.0.0:8000


open the webadmin and login (http://localhost/admin)
go to the admin interface and create a new user. (needed for the report scritps)
[[more info|permissions]]

### prepare Clients
Edit the munkiwebadmin-config:

    MWA_HOST="http://localhost:8000"

    username="reportuser"
    password="report"

    businessunit=""

    MWA_ALLOWED_NETWORKS=( )


use the create-mwa-scripts-install.sh for createing an pkg and roll it out with munki

or

copy munkiwebadmin-config, preflight, postlfight and report_broken_client from the scripts directory into the munki directory on your clients (/usr/local/munki)

    cp munkiwebadmin-config /usr/local/munki
    cp preflight /usr/local/munki
    cp postlfight /usr/local/munki
    cp report_broken_client /usr/local/munki

    chmod 755 /usr/local/munki/*

run munki!