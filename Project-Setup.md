# Setting up the project
This page details the steps required to run the project using Django.

## Requirements
The project requires the following:\
**Python** >3.0.0\
**pip** for python3\
**Django** >2.0.0\
**virtualenv** (optional)

## Introductory reading
If you are new to Django, the following articles may prove helpful in understanding the Django project structure:

[How To Install Django and Set Up a Development Environment on Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/how-to-install-django-and-set-up-a-development-environment-on-ubuntu-16-04)\
[A Complete Beginner's Guide to Django](https://simpleisbetterthancomplex.com/series/beginners-guide/1.11/)\
[Using Git with Django](https://jeffknupp.com/blog/2012/02/07/using-git-with-django/)


## Setup
### Setting up virtualenv
#### Set up virtual environment in the _cyseclab_ folder
```
cd cyseclab
virtualenv -p python3 venv
```

#### Activate the virtual environment
```
source venv/bin/activate
```

#### Install requirements in the virtual environment
```
pip install -Ur requirements.txt
```

### Starting Django
Django can be started with the following commands. If you use virtualenv, be sure that the virtual environment is active.
```
cd cyseclab
python manage.py runserver
```

### Additional server setup
The server additionally requires Apache and Gunicorn for it's webservice. Gunicorn can be installed in the virtual environment using
```
source venv/bin/activate
pip install gunicorn
```

The configuration for Apache and the systemd service file for Gunicorn are located in the _configs_ folder.

### Setting up Gunicorn
When deploying the project for production, it is advisable to switch out Django for other, production-ready webservers, such as Gunicorn. This service can be started as a systemd service. An example service configuration can be found in `config/gunicorn.service`. 
```
sudo cp config/gunicorn.service /etc/systemd/system/gunicorn.service
sudo systemctl start gunicorn.service
sudo systemctl enable gunicorn.service
```