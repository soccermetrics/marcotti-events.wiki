**Match** models high-level data about the football match.

Contents:

* [Matches](#match-base)
* [MatchConditions](#match-conditions)
* [MatchLineups](#match-lineup)


## [Matches](#match-base)

The **Matches** data model contains high-level data about the football match that are common to Club and 
National Team match data models.  This model should not be used directly; instead use the match data models specific 
to Club and National Team schemas.

Attribute | Type | Field Parameters | Description
----------|------|------------------|------------
id | UUID | | Unique ID of match
first_half_length | Integer | > 0 | Total length of first period (default 45)
second_half_length | Integer | >= 0 | Total length of second period (default 45)
first_extra_length | Integer | >= 0 | Total length of first extra period (default 0)
second_extra_length | Integer | >= 0 | Total length of second extra period (default 0)
attendance | Integer | >= 0 | Attendance at match (default 0)
date | Date | | Date of match
competition_id | UUID | | _Foreign Key (Competitions)_: Domestic/International competition that match belongs to
season_id | Integer | | _Foreign Key (Seasons)_: Season of competition
venue_id | UUID | | _Foreign Key (Venues)_: Match venue
referee_id | UUID | | _Foreign Key (Referees)_: Match referee
home_manager_id | UUID | | _Foreign Key (Managers)_: Home team manager
away_manager_id | UUID | | _Foreign Key (Managers)_: Away team manager
competition | Competitions | | Reference to DomesticCompetition or InternationalCompetition object
season | Seasons | | Reference to Season object
venue | Venues | | Reference to Venue object
referee | Referees | | Reference to Referee object
home_manager | Managers | | Reference to Manager object
away_manager | Managers | | Reference to Manager object


## [Match Conditions](#match-conditions)

The **MatchConditions** data model contains environmental conditions that are present during a match.

Attribute | Type | Field Parameters | Description
----------|------|------------------|------------
id | UUID | | _Foreign Key (Matches)_: Match that these conditions relate to
kickoff_temp | Numeric | -15.0 to 50.0 | Ambient temperature at kickoff
kickoff_humidity | Numeric | 0.0 to 100.0 | Relative humidity at kickoff
kickoff_time | Time | | Local time at kickoff
kickoff_weather | WeatherConditionType | | Predominate weather condition at kickoff
halftime_weather | WeatherConditionType | | Predominate weather condition at halftime (or 60 mins if extra time match)
fulltime_weather | WeatherConditionType | | Predominate weather condition at end of match
match | Matches | | Reference to Matches object

## [Match Lineups](#match-lineup)

The **MatchLineups** common data model contains match lineup attributes that are present in Club and National Team 
lineups.  This model should not be used directly; instead use the **ClubMatchLineups** and **NationalMatchLineups** 
data models.

Attribute | Type | Description
----------|------|------------
id | UUID | Unique ID of match lineup record
is_starting | Boolean | Indicate player in starting lineup (default False)
is_captain | Boolean | Indicate designated captain at start (default False)
match_id | UUID| _Foreign Key (Matches)_: Unique ID of match
player_id | UUID | _Foreign Key (Players)_: Unique ID of player
position_id | Integer | _Foreign Key (Positions)_: Unique ID of player position
match | Matches | Reference to Matches object
player | Players | Reference to Players object
position | Positions | Reference to Positions object

### full_name

_Property_. Returns lineup player's full name.

