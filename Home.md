Welcome to the **Marcotti-Events** wiki!

Marcotti-Events is the new name of the Football Match Events Database schema. It is a framework created by 
Soccermetrics to create match databases for football (soccer) matches.

Marcotti-Events captures historical data and the individual micro events that make up a football match.  These 
matches encompass friendly matches or league, knockout, and hybrid (league+knockout) competitions and involve clubs 
or national teams. The data models are used to enable and support research activities for the benefit of
the football analytics community.


## The Name

Yes, the Marcotti data schemas are named in honor of football pundit Gabriele Marcotti.  The project has nothing to 
do with him, but [he did appreciate the gesture.](http://www.soccermetrics.net/vanity-alert/thank-you-gabriele-marcotti)


## Why Marcotti?

Analytics projects depend on data, and the collection and preprocessing of data takes up between 60-80% of a typical 
project.  As project scope gets more complicated, the challenge of collecting and wrangling data becomes more 
daunting and painful.  This data schema project grew out of a desire to collect football data once and access it 
multiple times and in multiple ways.

### History of Marcotti

The Marcotti-Events schema is a superset of the Marcotti schema and was created in 2012 to capture technical/tactical
and position data.  The data models defined by the schema served as the foundation for the Soccermetrics API 
products,  and an analytics library was written to interact with the models.

The following links provide context around Marcotti-Events and the original design decisions:
 
* [Introducing the Football Match Event Database](http://www.soccermetrics.net/soccer-database-development/introducing-the-football-match-event-database)
* [Football Match Result Database Project: A not-so-brief history](http://www.soccermetrics.net/match-data-collection/football-match-result-database-prerelease-01)
* [Football Match Result Database Project: Philosophy and functionality](http://www.soccermetrics.net/soccer-database-development/football-match-result-database-project-prerelease-02)
* [Introducing the Football Match Result and Summary Database](http://www.soccermetrics.net/soccer-database-development/fmrd-summary-schema-introduction)


## The Current Marcotti Schema

The original data schema consisted of scripts that defined tables and views in raw SQL.  Two schemas are created: one
for matches involving club teams, and another for matches involving national teams.

The current data schema makes use of the SQLAlchemy database library to map the database tables to Python classes 
that define the corresponding data models.  This allows us to build a collection of data models that are common to 
club and national team schemas.  It also permits the creation of base models with common attributes and methods that 
are then inherited by other models.

Using SQLAlchemy to define the data schema allows us to offload low-level read/write operations to the library.  It 
also makes it easier to write test suites for these data models.   
