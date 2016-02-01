# Getting Started

## Core Dependencies

Project Comport is a [Flask](http://flask.pocoo.org/) app. It uses [Postgres](http://www.postgresql.org/) for a database. Big thanks to the [cookiecutter-flask](https://github.com/sloria/cookiecutter-flask) for a great kickstart.

It is highly recommended that you use use [virtualenv](https://readthedocs.org/projects/virtualenv/) (and [virtualenvwrapper](https://virtualenvwrapper.readthedocs.org/en/latest/) for convenience). For a how-to on getting set up, please consult this [how-to](https://github.com/codeforamerica/howto/blob/master/Python-Virtualenv.md) and  make sure that you create a python3 virtual env. It is recommended that you use [postgres.app](http://postgresapp.com/) to handle your Postgres (assuming you are developing on OSX).

## Installation and Bootup


#### Installation and setup

##### Quick local installation

After you've created your python 3 virtualenv and activated it. Run the following:

```bash
mkdir comport
cd comport
git clone git@github.com:codeforamerica/comport.git
psql -c 'create database comport;'
pip install -r requirements.txt
pip install -r requirements/dev.txt
python manage.py db upgrade
python manage.py server
```

If you see the flask development server running and the splash page at [localhost:5000](http://localhost:5000) you're good!

