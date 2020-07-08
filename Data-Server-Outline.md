## Overview

All sensor systems need a framework for data collection, storage and access. The modern standard for this is a computer server which stores information in a database and provides a web portal (RESTful service, web socket etc.) for data access. 

The typical alternatives for sensor data are storing information in text files/spreadsheets on a hard drive. This generally leads to less organization and documentation of data but is simpler to implement.

Modern web frameworks, such as Flask, provide a convenient and flexible option for data collection, storage, and access. We will use Flask to develop a lightweight data system for the radio sensor network. This Flask application will serve 2 primary functions: 1) listening and storing sensor data in a database, and 2) providing a web portal to access the data.

The construction of this Flask app is broken down into several steps as described below.

## Basic Server framework

To learn the basics of the Flask web framework we will first develop a simple webpage which displays a temperature measurement without including a database. The following tutorials are provided to familiarize oneself with the Flask framework.

Tutorials:

* [Flask blog tutorial](https://flask.palletsprojects.com/en/1.1.x/tutorial/)
* [Flask ToDo app tutorial](https://medium.com/bhavaniravi/build-your-1st-python-web-app-with-flask-b039d11f101c)
* [Python object oriented programming tutorial](https://realpython.com/python3-object-oriented-programming/)

Tasks:

* Develop python functions to acquire sensor data
* Develop barebones Flask app able to serve a webpage displaying sensor data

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

The next step is to define a data schema and save the collected measurements into a database 

Tutorials:
SQLAlchemy 

Tasks:
Come up with a schema for 2 temperature sensors

## Adding the RESTful service for data extraction

Tutorials:
RESTful overview
Flask RESTful tutorial 

Tasks:
