## Overview

All sensor systems need a framework for data collection, storage and access. The modern standard for this is a computer server which stores information in a database and provides a web portal (RESTful service, web socket etc.) for data access. 

The typical alternatives for sensor data are storing information in text files/spreadsheets on a hard drive. This generally leads to less organization and documentation of data but is simpler to implement.

Modern web frameworks, such as Flask, provide a convenient and flexible option for data collection, storage, and access. We will use Flask to develop a lightweight data system for the radio sensor network. This Flask application will serve 2 primary functions: 1) listening and storing sensor data in a database, and 2) providing a web portal to access the data.

The construction of this Flask app is broken down into several steps as described below.

## Basic Server framework

To learn the basics of the Flask web framework we will first develop a simple webpage which displays a temperature measurement without including a database. The following tutorials are provided to familiarize oneself with the Flask framework.

Tutorials:

* [Official Flask blog tutorial](https://flask.palletsprojects.com/en/1.1.x/tutorial/)
* [Better Tutorial](https://hackersandslackers.com/your-first-flask-application) <- good descriptions of different steps
* [Flask ToDo app tutorial <- very broken](https://medium.com/bhavaniravi/build-your-1st-python-web-app-with-flask-b039d11f101c) ... [working example here](https://github.com/bhavaniravi/flask-tutorial)
* [Flask html template tutorial](https://www.digitalocean.com/community/tutorials/how-to-make-a-web-application-using-flask-in-python-3)
* Flask graphing api [tutorial](https://towardsdatascience.com/python-plotting-api-expose-your-scientific-python-plots-through-a-flask-api-31ec7555c4a8) / [repository](https://gitlab.com/dice89/python-plotting-api)

Tasks:

* Develop python functions to acquire sensor data
* Develop barebones Flask app able to serve a webpage displaying sensor data
* Create a simple html template to show the sensor data on a webpage

Barebones Flask Example: 
> from flask import Flask
>
> app = Flask(__name__)
>
> @app.route('/')
>
> def hello_world():
>
>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return str(myTempValue())
>
>
> def myTempValue():
>
>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return "code to get temp here"

## Adding database and defining a schema

The next step is to define a data schema and save the collected measurements into a database. We will be using a SQLite database and use the object-relation-mapper (ORM) SQLAlchemy. This ORM provides a python api for accessing the database so you don't have to use/learn SQL/SQLite in detail (so don't spend too much time on the SQL/SQLite tutorials). 

Tutorials:
* [Long SQL introduction/tutorial](https://www.w3schools.com/sql/sql_intro.asp)
* [SQLite python tutorial](https://www.digitalocean.com/community/tutorials/how-to-use-the-sqlite3-module-in-python-3)
* [What is an ORM?](https://blog.bitsrc.io/what-is-an-orm-and-why-you-should-use-it-b2b6f75f5e2a)
* [SQLAlchemy standalone tutorial](https://www.pythoncentral.io/introductory-tutorial-python-sqlalchemy/)
* [**SQLAlchemy full overview/documentation** <- most important](https://docs.sqlalchemy.org/en/13/orm/tutorial.html)
* [Flask-SQLAlchemy tutorial](https://flask-sqlalchemy.palletsprojects.com/en/2.x/)

Tasks:

* Come up with a database schema for 2 temperature sensors (e.g. experiment -> sensor -> point -> (time + value) ).
* Implement the schema using SQLAlchemy & create an appropriate SQLite database
* Create read/write functions to connect the database to the Flask app

## Adding a web service for data extraction
The last step is adding the ability to retrieve data using url query patterns: e.g. https://locallhost:5000/?name=myexperiment&sensor=tmp1
This would create functions which can retrieve specific information from the database.  

Tutorials:


* [URL queries](https://en.wikipedia.org/wiki/Query_string)
* [Flask url query tutorial](https://pythonise.com/series/learning-flask/flask-query-strings)
* [Barebones Flask-RESTful tutorial](https://pythonbasics.org/flask-rest-api/) 
* [Flask-RESTful website/tutorial](https://flask-restful.readthedocs.io/en/latest/)

Tasks:

* Design a query interface for the database schema developed in the previous step
* Determine what control features are of interest besides data retrieval
* Explore how Flask-RESTful might be used/useful for interfacing with the database/sensors (e.g. starting/stopping data collection, naming, deletion etc.)