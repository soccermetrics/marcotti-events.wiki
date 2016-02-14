This section will describe the Extraction, Transformation, and Load (ETL) tools that read match data into the 
Marcotti-Events databases. Just an outline of what will be fleshed out later.

## ETL Process

* CSV/JSON data
* Expected fields
* Preprocessing
* Ingestion
* Reporting -- use logfiles

## Preparing Data for ETL

Items about preparing data for ETL.  Things to watch out for.

* Required loading order
    1. Competitions, Clubs, and Venues
    1. Personnel
    1. High-level Match info
    1. Match Lineups
    1. Match Events
* Use Enumerated Type names in text files
* First/Middle/Last/Second Last Names reduce collisions - use them!
* Nickname is for commonly-known name of person, but enter formal name as well
    * Leslie Mark Hughes -> Mark Hughes
    * Edson Arantes do Nascimiento -> Pelé
* Use Metric Weights/Measures (meters-kilograms)
    
## Loading Data

Describe data loading process.  Likely setup of filenames, paths, mapping fields.

## Loading Tutorial

An example to illustrate ETL process.

## ETL Documentation

More specific documentation here.

## ETL Roadmap

Development roadmap for ETL tools

* Separate extraction, transformation, loading steps in own methods
* Field mapping settings
* Better workflow
* Consider third-party ETL libraries (petl or mETL)

