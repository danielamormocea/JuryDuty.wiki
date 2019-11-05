Welcome to the JuryDuty wiki!

### Short Introduction

This software product is a client-server application meant to simulate a cooking contest. There is a number of initial contestants and the jury have to vote their favourite meal based on different criteria. The winner is the last contestant remained in competition.

### Getting Started

To be able to run this software, you will need:
   * python 3
   * pip3
   * flask 
     `pip3 install flask`
   * all the affiliated flask packages

For database initialization, run the following in python3:
* `from app import db`
* `from app import create_app`
* `db.create_all(app=create_app())`

Start the application using `flask run --host 0.0.0.0` in your terminal.
There you will find the home screen where you can see the contestants, you can log in into your account (either as a spectator or as an organizer or member of the jury).

To stop the server, simply press `ctrl+c` in terminal and the page will become unavailable.

### System Diagram

![](https://github.com/danielamormocea/JuryDuty/blob/master/Untitled%20Diagram.png)


### Data Models

* **auth** - modules for authentification (sign-up and log-in) and permissions
* **forms** - class for permissions' validation
* **models** - class entities
* **routes** - dynamic implementation

### Meeting Minutes
In our first meeting (09.10.2019), we discussed the following:

Participants: all

* technologies we will be using
* everyone got specific tasks to do in first place
* we will start with a template and everybody will do their part
* we set deadlines for different tasks

In our second meeting (24.10.2019), we discussed the following:

Participants: all

* we evaluated our progress from last meeting
* our tasks were distributed more efficiently, everybody doing what they are better at
* we've got bugs! We tried to figure out different solutions to our problems and we chose the best ones
* 'someone' messed up the git repository. Another 'someone' had to figure out how to restore it
