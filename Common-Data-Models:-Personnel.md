**Personnel** models capture data about the participants in the football match -- the players, managers, and match 
referees.  The objective is to disambiguate the persons as much as possible and reuse identities as much as possible.

Contents:

* [Persons](#persons)
* [Managers](#managers)
* [Players](#players)
* [PlayerHistory](#player-history)
* [Referees](#referees)
* [Positions](#positions)


## [Persons](#persons)

The **Persons** data model contains attributes that are common to the Personnel data models (Players, Managers, 
Referees).

Attribute | Type | Field Parameters | Description
----------|------|---|----------
person_id | UUID | | Unique ID of person
first_name | Unicode | 40-char limit | First name (_required_)
known_first_name | Unicode | 40-char limit | Alternate first name used by player
middle_name | Unicode | 40-char limit | Middle name(s)
last_name | Unicode | 40-char limit | Primary surname (_required_)
second_last_name | Unicode | 40-char limit | Second surname, usually a matronymic
nick_name | Unicode | 40-char limit | Nickname by which player is popularly known
birth_date | Date | 40-char limit | Date of birth (_required_)
order | NameOrderType | | Naming order (default Western)
country_id | UUID | | _Foreign Key (Countries)_: Country of person, either of birth or national team
country | Countries | | Reference to country object

### full_name

_Property_ or _expression_. The person's commonly known full name, following naming order conventions.  If a person has a nickname,
that name becomes the person's full name.

### official_name

_Property_. The person's legal name, following naming order conventions and with middle names included.

### exact_age(reference_date)

_Method_. The person's exact age (years + days) relative to a reference date.

Parameters:

* reference_date: Date object of reference date.
 
Returns a ( _years_, _days_ ) tuple.

### age(reference_date)

_Method_ or _expression_.  The player's age relative to a reference date, rounded to the closest year.

Parameters:

* reference_date: Date object of reference date.
 
Returns _years_ integer value.


## [Managers](#managers)

The **Managers** data model inherits from the **Persons** model and contains attributes specific to managers.

Attribute | Type | Description
----------|------|----------
id | UUID | Unique ID of manager
person_id | UUID | _Foreign Key (Persons)_: Link to person's data record


## [Players](#players)

The **Players** data model inherits from the **Persons** model and contains attributes specific to players.

Attribute | Type | Description
----------|------|----------
id | UUID | Unique ID of player
person_id | UUID | _Foreign Key (Persons)_: Link to person's data record
position_id | Integer | _Foreign Key (Positions)_: Player's default position
position | Positions | Reference to Positions object


## [Player Physical History](#player-history)

The **PlayerHistory** data model contains a player's physical history.

Attribute | Type | Field Parameter | Description
----------|------|-----------------|-------------
id | UUID | | Unique ID of physical history record of player
height | Numeric | 0.00 to 2.50 | Height of player, in meters
weight | Numeric | 0 to 150 | Weight of player, in kilograms
date | Date | | Effective date of player physical record
player_id | UUID | | _Foreign Key (Players)_: Player to whom physical history relates
player | Players | | Reference to Player object


## [Referees](#referees)

The **Referees** data model inherits from the **Persons** model and contains attributes specific to referees.

Attribute | Type | Description
----------|------|----------
id | UUID | Unique ID of referee
person_id | UUID | _Foreign Key (Persons)_: Link to person's data record


## [Positions](#positions)

The **Positions** data model contains player position name and category.

Attribute | Type | Field Parameter | Description
----------|------|---|-------
id | Integer | | Unique ID of player position
name | Unicode | 20-char limit | Name of player position (_required_)
type | PositionType | | Player position category

