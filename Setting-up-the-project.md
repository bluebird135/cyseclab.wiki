# Setting up the project
This page details the steps required to run the project using Django.

## Requirements
The project requires the following:\
**Python** >3.0.0\
**pip** for python3\
**Django** > v2.0.0\
**virtualenv** (optional)

## Setup
### Setting up virtualenv
#### 1. Set up virtual environment in the _cyseclab_ folder
```
cd cyseclab
virtualenv -p python3 venv
```

#### 2. Activate the virtual environment
```
source venv/bin/activate
```


#### 3. Install requirements in the virtual environment
```
pip install -Ur requirements.txt
```

### Starting Django
Django can be started with the following commands. If you use virtualenv, be sure that the virtual environment is active.
```
cd cyseclab
python manage.py runserver
```
