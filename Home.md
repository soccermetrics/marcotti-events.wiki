Welcome to the **Marcotti-Events** wiki!

Marcotti-Events is the new name of the Football Match Events Database schema. It is a data schema created by 
Soccermetrics to build match databases for football (soccer) matches.

Marcotti-Events databases captures historical data and the finely-grained micro events that make up a football match.

These events include ball touch events and player positions that are parametrized by match time and field coordinates. 
The data stored in these data models are used to enable and support research activities for the benefit of
the football analytics community.


## The Name

Yes, the Marcotti data schemas are named in honor of football pundit Gabriele Marcotti.  The project has nothing to 
do with him, but [he did appreciate the gesture.](http://www.soccermetrics.net/vanity-alert/thank-you-gabriele-marcotti)


## Why Marcotti-Events?

The Marcotti project grew out of a desire to model football data in a sensible way, load it one time into a database 
and access it in multiple times and in multiple ways.  As sport data become more finely grained and voluminous, 
it's even more important to create database models and tools of sufficient quality to load and access data with 
confidence. It was from this challenge that Marcotti-Events was born.


### History of Marcotti-Events

The Marcotti-Events schema is a superset of the Marcotti schema and was created in 2012 to capture technical/tactical
and position data.  The data models defined by the schema served as the foundation for the Soccermetrics Connect API 
products,  and an analytics library was written to interact with the models.

The following links provide context around Marcotti-Events and the original design decisions:
 
* [Introducing the Football Match Event Database](http://www.soccermetrics.net/soccer-database-development/introducing-the-football-match-event-database)
* [Football Match Result Database Project: A not-so-brief history](http://www.soccermetrics.net/match-data-collection/football-match-result-database-prerelease-01)
* [Football Match Result Database Project: Philosophy and functionality](http://www.soccermetrics.net/soccer-database-development/football-match-result-database-project-prerelease-02)


## The Current Marcotti-Events Schema

The original data schema consisted of scripts that defined tables and views in raw SQL.  Two schemas are created: one
for matches involving club teams, and another for matches involving national teams.

The current data schema makes use of the SQLAlchemy database library to map the database tables to Python classes 
that define the corresponding data models.  This allows us to build a collection of data models that are common to 
club and national team schemas.  It also permits the creation of base models with common attributes and methods that 
are then inherited by other models.

Using SQLAlchemy to define the data schema allows us to offload low-level read/write operations to the library.  It 
also makes it easier to write test suites for these data models.   
