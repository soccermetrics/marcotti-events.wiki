The ETL module contains submodules that extract data from CSV, XML,
and JSON sources.  (JSON extraction code has not yet been implemented.)

The submodules contain base classes that other data extraction classes
are expected to inherit.  A default data extraction class is included
in the CSV submodule.


# CSV Extraction Classes

The data extraction classes for CSV files are in the `ecsv` module.

## ecsv.base submodule

### BaseCSV class

_Usage: BaseCSV(directory)_

Base class for data extraction from a CSV file.  Sets the directory
attribute that points to the location of the data files.

Parameters:

* _directory_: Path to location of CSV files. In practice this is the
top-most directory.

#### column(field, **kwargs)

Returns, as a string, the value associated with CSV field.

If the value is blank, or an `AttributeError`, `KeyError`, or
`TypeError` exception is thrown, return `None`.

Parameters:

* _field_: string name of CSV field
* _**kwargs_: Dictionary that contains a row of the CSV file

#### column_bool(field, **kwargs)

Returns, as a Boolean, the value associated with CSV field.

If the value is blank, or an `AttributeError`, `KeyError`, or
`TypeError` exception is thrown, return `None`.

Parameters:

* _field_: string name of CSV field
* _**kwargs_: Dictionary that contains a row of the CSV file

#### column_float(field, **kwargs)

Returns, as a float, the value associated with CSV field.

If the value is blank, or an `AttributeError`, `KeyError`, or
`TypeError` exception is thrown, return `None`.

Parameters:

* _field_: string name of CSV field
* _**kwargs_: Dictionary that contains a row of the CSV file

#### column_int(field, **kwargs)

Returns, as an int, the value associated with CSV field.

If the value is blank, or an `AttributeError`, `KeyError`, or
`TypeError` exception is thrown, return `None`.

Parameters:

* _field_: string name of CSV field
* _**kwargs_: Dictionary that contains a row of the CSV file

#### column_unicode(field, **kwargs)

Returns, as a Unicode string, the value associated with CSV field.

If the value is blank, or an `AttributeError`, `KeyError`, or
`TypeError` exception is thrown, return `None`.

Parameters:

* _field_: string name of CSV field
* _**kwargs_: Dictionary that contains a row of the CSV file

### extract decorator

Opens and extracts data from CSV files and returns a list of dictionaries
that correspond to each row of the file.

Parameters:

* _func_: Wrapped function with `*args` parameters.

  The function is called with a tuple that defines the path to the
  CSV file relative to the top-level directory.


## ecsv.default submodule

### CSVExtractor class

_Usage: CSVExtractor(directory)_

The default data extractor class for CSV files.  Extracts specific
fields from the data file as part of the ETL process into the Marcotti
data models.

Inherits from BaseCSV class.

Parameters:

* _directory_: Path to location of CSV files. In practice this is the
top-most directory.

#### clubs(*args, **kwargs)

Extracts data relevant to the Clubs data model.

CSV Field  | Data Type | Description | Data Field
-----------|-----------|-------------|------------
ID         | String   | Unique club ID | remote_id
Name       | Unicode  | Full name of football club | name
Short Name | Unicode  | Short name of football club | short_name
Country    | Unicode  | Country name | country

Parameters:

* _*args_: Non-keyword arguments, to be used by `extract` decorator
* _**kwargs_: Keyword arguments that are passed by `extract` decorator
    * _data_: List of rows of CSV file returned by `csv.DictReader`

Returns:

* List of dictionaries of extracted data.

#### competitions(*args, **kwargs)

Extracts data relevant to the Competitions data model.

CSV Field  | Data Type | Description | Data Field
-----------|-----------|-------------|------------
ID         | String   | Unique competition ID | remote_id
Name       | Unicode  | Name of football competition | name
Level      | Integer  | Competition level in league pyramid | level
Country    | Unicode  | Country name for domestic competitions | country
Confederation | Unicode | Confederation name for international competitions | confed

Parameters:

* _*args_: Non-keyword arguments, to be used by `extract` decorator
* _**kwargs_: Keyword arguments that are passed by `extract` decorator
    * _data_: List of rows of CSV file returned by `csv.DictReader`

Returns:

* List of dictionaries of extracted data.

#### countries(*args, **kwargs)

Extracts data relevant to the Countries data model.

CSV Field  | Data Type | Description | Data Field
-----------|-----------|-------------|------------
ID         | String   | Unique country ID | remote_id
Name       | Unicode  | Name of FIFA country | name
Code      | Integer  | FIFA trigramme for country | code
Confederation | Unicode | Name of confederation that FIFA country belongs to | confed

Parameters:

* _*args_: Non-keyword arguments, to be used by `extract` decorator
* _**kwargs_: Keyword arguments that are passed by `extract` decorator
    * _data_: List of rows of CSV file returned by `csv.DictReader`

Returns:

* List of dictionaries of extracted data.

#### group_matches(*args, **kwargs)

Extracts data relevant to the GroupMatches data model.

CSV Field  | Data Type | Description | Data Field
-----------|-----------|-------------|------------
ID         | String   | Unique match ID | remote_id
Competition | Unicode | Competition name | competition
Season | String | Season year(s) string | season
Match Date | String | Date of match (YYYY-MM-DD) | match_date
KO Time | String | Kickoff time (HH:MM) | match_time
Group Round | String | Name of group stage round | group_round
Group | String | Group label | group
Matchday | Integer | Matchday of match in competition | matchday
Venue | Unicode | Name of football venue | venue
Home Team | Unicode | Name of club designated home team | home_team
Away Team | Unicode | Name of club designated away team | away_team
Home Manager | Unicode | Name of manager of home team | home_manager
Away Manager | Unicode | Name of manager of away team | away_manager
Referee | Unicode | Name of match referee | referee
Attendance | Integer | Match attendance | attendance
KO Temp | Float | Ambient temperature at kickoff, in deg C | kickoff_temp
KO Humidity | Float | Relative humidity at kickoff, in percent | kickoff_humid
KO Wx | String | Predominate weather condition at kickoff | kickoff_wx
HT Wx | String | Predominate weather condition at halftime | halftime_wx
FT Wx | String | Predominate weather condition at full-time | fulltime_wx

Parameters:

* _*args_: Non-keyword arguments, to be used by `extract` decorator
* _**kwargs_: Keyword arguments that are passed by `extract` decorator
    * _data_: List of rows of CSV file returned by `csv.DictReader`

Returns:

* List of dictionaries of extracted data.

#### knockout_matches(*args, **kwargs)

Extracts data relevant to the KnockoutMatches data model.

CSV Field  | Data Type | Description | Data Field
-----------|-----------|-------------|------------
ID         | String   | Unique match ID | remote_id
Competition | Unicode | Competition name | competition
Season | String | Season year(s) string | season
Match Date | String | Date of match (YYYY-MM-DD) | match_date
KO Time | String | Kickoff time (HH:MM) | match_time
Knockout Round | String | Name of knockout stage round | knockout_round
Matchday | Integer | Matchday of match in competition | matchday
Venue | Unicode | Name of football venue | venue
Home Team | Unicode | Name of club designated home team | home_team
Away Team | Unicode | Name of club designated away team | away_team
Home Manager | Unicode | Name of manager of home team | home_manager
Away Manager | Unicode | Name of manager of away team | away_manager
Referee | Unicode | Name of match referee | referee
Attendance | Integer | Match attendance | attendance
KO Temp | Float | Ambient temperature at kickoff, in deg C | kickoff_temp
KO Humidity | Float | Relative humidity at kickoff, in percent | kickoff_humid
KO Wx | String | Predominate weather condition at kickoff | kickoff_wx
HT Wx | String | Predominate weather condition at halftime | halftime_wx
FT Wx | String | Predominate weather condition at full-time | fulltime_wx
Extra Time | Boolean | Did match go to extra time periods? | extra_time

Parameters:

* _*args_: Non-keyword arguments, to be used by `extract` decorator
* _**kwargs_: Keyword arguments that are passed by `extract` decorator
    * _data_: List of rows of CSV file returned by `csv.DictReader`

Returns:

* List of dictionaries of extracted data.

#### league_matches(*args, **kwargs)

Extracts data relevant to the LeagueMatches data model.

CSV Field  | Data Type | Description | Data Field
-----------|-----------|-------------|------------
ID         | String   | Unique match ID | remote_id
Competition | Unicode | Competition name | competition
Season | String | Season year(s) string | season
Match Date | String | Date of match (YYYY-MM-DD) | match_date
KO Time | String | Kickoff time (HH:MM) | match_time
Matchday | Integer | Matchday of match in competition | matchday
Venue | Unicode | Name of football venue | venue
Home Team | Unicode | Name of club designated home team | home_team
Away Team | Unicode | Name of club designated away team | away_team
Home Manager | Unicode | Name of manager of home team | home_manager
Away Manager | Unicode | Name of manager of away team | away_manager
Referee | Unicode | Name of match referee | referee
Attendance | Integer | Match attendance | attendance
KO Temp | Float | Ambient temperature at kickoff, in deg C | kickoff_temp
KO Humidity | Float | Relative humidity at kickoff, in percent | kickoff_humid
KO Wx | String | Predominate weather condition at kickoff | kickoff_wx
HT Wx | String | Predominate weather condition at halftime | halftime_wx
FT Wx | String | Predominate weather condition at full-time | fulltime_wx

Parameters:

* _*args_: Non-keyword arguments, to be used by `extract` decorator
* _**kwargs_: Keyword arguments that are passed by `extract` decorator
    * _data_: List of rows of CSV file returned by `csv.DictReader`

Returns:

* List of dictionaries of extracted data.

#### managers(*args, **kwargs)

Extracts data relevant to the Managers data model.

CSV Field  | Data Type | Description | Data Field
-----------|-----------|-------------|------------
ID         | String   | Unique manager ID | remote_id
First Name | Unicode | First name | first_name
Known First Name | Unicode | Alternate first name | known_first_name
Middle Name | Unicode | Middle name(s) | middle_name
Last Name | Unicode | Primary surname | last_name
Second Last Name | Unicode | Second surname, usually matronymic | second_last_name
Nickname | Unicode | Nickname by which manager is popularly known | nick_name
Name Order | String | Naming order | name_order
Birthdate | String | Date of birth (YYYY-MM-DD) | dob
Country | Unicode | Country of manager | country

Parameters:

* _*args_: Non-keyword arguments, to be used by `extract` decorator
* _**kwargs_: Keyword arguments that are passed by `extract` decorator
    * _data_: List of rows of CSV file returned by `csv.DictReader`

Returns:

* List of dictionaries of extracted data.

#### match_lineups(*args, **kwargs)

Extracts data relevant to the MatchLineups data model.

CSV Field  | Data Type | Description | Data Field
-----------|-----------|-------------|------------
Competition | Unicode | Football competition name | competition
Season | String | Season year(s) of competition | season
Matchday | Integer | Matchday of match in competition | matchday
Home Team | Unicode | Name of designated home team in match | home_team
Away Team | Unicode | Name of designated away team in match | away_team
Player's Team | Unicode | Team of player in match lineup | player_team
Player | Unicode | Full name of player in match lineup | player_name
Starting | Boolean | Is player in starting lineup? | starter
Captain | Boolean | Is player designated captain at start? | captain

Parameters:

* _*args_: Non-keyword arguments, to be used by `extract` decorator
* _**kwargs_: Keyword arguments that are passed by `extract` decorator
    * _data_: List of rows of CSV file returned by `csv.DictReader`

Returns:

* List of dictionaries of extracted data.

#### modifiers(*args, **kwargs)

Extracts data relevant to the Modifiers data model.

CSV Field  | Data Type | Description | Data Field
-----------|-----------|-------------|------------
Modifier | String | Description of modifier to in-match action | modifier
Category | String | Name of modifier category | modifier_category

Parameters:

* _*args_: Non-keyword arguments, to be used by `extract` decorator
* _**kwargs_: Keyword arguments that are passed by `extract` decorator
    * _data_: List of rows of CSV file returned by `csv.DictReader`

Returns:

* List of dictionaries of extracted data.

#### players(*args, **kwargs)

Extracts data relevant to the Players data model.

CSV Field  | Data Type | Description | Data Field
-----------|-----------|-------------|------------
ID         | String   | Unique player ID | remote_id
First Name | Unicode | First name | first_name
Known First Name | Unicode | Alternate first name | known_first_name
Middle Name | Unicode | Middle name(s) | middle_name
Last Name | Unicode | Primary surname | last_name
Second Last Name | Unicode | Second surname, usually matronymic | second_last_name
Nickname | Unicode | Nickname by which player is popularly known | nick_name
Name Order | String | Naming order | name_order
Birthdate | String | Date of birth (YYYY-MM-DD) | dob
Country | Unicode | Country of player | country
Position | Unicode | Default position of player | position_name

Parameters:

* _*args_: Non-keyword arguments, to be used by `extract` decorator
* _**kwargs_: Keyword arguments that are passed by `extract` decorator
    * _data_: List of rows of CSV file returned by `csv.DictReader`

Returns:

* List of dictionaries of extracted data.

#### positions(*args, **kwargs)

Extracts data relevant to the Positions data model.

CSV Field  | Data Type | Description | Data Field
-----------|-----------|-------------|------------
ID         | String   | Unique position ID | remote_id
Position | Unicode | Name of player position | name
Type | String | Player position category | position_type

Parameters:

* _*args_: Non-keyword arguments, to be used by `extract` decorator
* _**kwargs_: Keyword arguments that are passed by `extract` decorator
    * _data_: List of rows of CSV file returned by `csv.DictReader`

Returns:

* List of dictionaries of extracted data.

#### referees(*args, **kwargs)

Extracts data relevant to the Referees data model.

CSV Field  | Data Type | Description | Data Field
-----------|-----------|-------------|------------
ID         | String   | Unique referee ID | remote_id
First Name | Unicode | First name | first_name
Known First Name | Unicode | Alternate first name | known_first_name
Middle Name | Unicode | Middle name(s) | middle_name
Last Name | Unicode | Primary surname | last_name
Second Last Name | Unicode | Second surname, usually matronymic | second_last_name
Nickname | Unicode | Nickname by which referee is popularly known | nick_name
Name Order | String | Naming order | name_order
Birthdate | String | Date of birth (YYYY-MM-DD) | dob
Country | Unicode | Country of referee | country

Parameters:

* _*args_: Non-keyword arguments, to be used by `extract` decorator
* _**kwargs_: Keyword arguments that are passed by `extract` decorator
    * _data_: List of rows of CSV file returned by `csv.DictReader`

Returns:

* List of dictionaries of extracted data.

#### seasons(start_yr, end_yr)

Create season years that fall within a single calendar year or span two
years for insertion into Seasons data model.

Parameters:

* _start_yr_: Start of year interval
* _end_yr_: End of year interval

Returns:

* List of dictionaries of (`start_year`, `end_year`) tuples

#### suppliers(*args, **kwargs)

Extracts data relevant to Suppliers data model.

CSV Field  | Data Type | Description | Data Field
-----------|-----------|-------------|------------
Name       | Unicode   | Name of data supplier | name

Parameters:

* _*args_: Non-keyword arguments, to be used by `extract` decorator
* _**kwargs_: Keyword arguments that are passed by `extract` decorator
    * _data_: List of rows of CSV file returned by `csv.DictReader`

Returns:

* List of dictionaries of extracted data.

#### surfaces(*args, **kwargs)

Extracts data relevant to Surfaces data model.

CSV Field  | Data Type | Description | Data Field
-----------|-----------|-------------|------------
Description | Unicode | Name of playing surface | description
Type | String | Type of playing surface | surface_type

Parameters:

* _*args_: Non-keyword arguments, to be used by `extract` decorator
* _**kwargs_: Keyword arguments that are passed by `extract` decorator
    * _data_: List of rows of CSV file returned by `csv.DictReader`

Returns:

* List of dictionaries of extracted data.

#### timezones(*args, **kwargs)

Extracts data relevant to Timezones data model.

CSV Field  | Data Type | Description | Data Field
-----------|-----------|-------------|------------
ID         | String   | Unique timezone region ID | remote_id
Name | Unicode | Name of the timezone geographic region | name
Confederation | String | Name of FIFA-affiliated confederation in which region lies | confed
Offset | Float | Offset of timezone region from UTC, in decimal hours | offset

Parameters:

* _*args_: Non-keyword arguments, to be used by `extract` decorator
* _**kwargs_: Keyword arguments that are passed by `extract` decorator
    * _data_: List of rows of CSV file returned by `csv.DictReader`

Returns:

* List of dictionaries of extracted data.

#### venues(*args, **kwargs)

Extracts data relevant to Venues data model.

CSV Field  | Data Type | Description | Data Field
-----------|-----------|-------------|------------
ID         | String   | Unique venues ID | remote_id
Venue Name | Unicode | Name of match venue | name
City | Unicode | City/locality where venue resides | city
Region | Unicode | Administrative region (State/Province) of venue | region
Country | Unicode | Country in which venue resides | country
Timezone | Unicode | Timezone in which venue resides | timezone
Latitude | Float | Venue latitude, in decimal degrees | latitude
Longitude | Float | Venue longitude, in decimal degrees | longitude
Altitude | Integer | Venue altitude, in meters | altitude
Config Date | String | Effective date (YYYY-MM-DD) of venue configuration | config_date
Surface | Unicode | Playing surface in match venue | surface
Length | Integer | Length of venue playing surface | length
Width | Integer | Width of venue playing surface | width
Capacity | Integer | Total venue capacity (seated + unseated) | capacity
Seats | Integer | Total seats at venue | seats

Parameters:

* _*args_: Non-keyword arguments, to be used by `extract` decorator
* _**kwargs_: Keyword arguments that are passed by `extract` decorator
    * _data_: List of rows of CSV file returned by `csv.DictReader`

Returns:

* List of dictionaries of extracted data.

#### years(start_yr, end_yr)

Create list of years in an interval for insertion into Years data model.

Parameters:

* _start_yr_: Start of year interval
* _end_yr_: End of year interval

Returns:

* List of dictionaries of (`yr`,) tuples


## exml.base submodule

### BaseXML class

Docs for BaseXML class here

#### extract()

### FeedElement class

Docs for FeedElement class here

#### add_child(child)

#### add_data(data)

#### get_children(cls, count=None)


### FeedParser class

Docs for FeedParser class here

#### _find_element_class(tag)

#### _reset()

#### close()

#### data(data)

#### end(tag)

#### start(tag, attributes)
