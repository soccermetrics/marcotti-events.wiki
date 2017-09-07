## MarcottiTransform class

_Usage: MarcottiTransform(session, supplier)_

This is the default class that transforms and validates data into
remote key IDs and enums for insertion into the Marcotti data models.

Inherits from _WorkflowBase_ class.

#### clubs(data_frame)

Transform and validate data for the Clubs data model.

The following field is transformed:

Transformed Field    | DB Field
-------------------- | ----------
country | country_id

If the `country` field is not present in the dataframe, a KeyError
exception is thrown for lack of country data.

Parameters:

* _data_frame_: Pandas dataframe that contains extracted data

#### competitions(data_frame)

Transform and validate data for the Competitions data model.

The following fields are transformed:

Transformed Field    | DB Field
-------------------- | ----------
country | country_id
confed | confederation

If neither `country` nor 'confed' fields are not present in the dataframe,
a KeyError exception is thrown for lack of country/confederation data.

Parameters:

* _data_frame_: Pandas dataframe that contains extracted data

#### countries(data_frame)

Transform and validate data for the Countries data model.

The following fields are transformed:

Transformed Field    | DB Field
-------------------- | ----------
confed | confederation

Parameters:

* _data_frame_: Pandas dataframe that contains extracted data

#### league_matches(data_frame)

Transform and validate data for the LeagueMatches data model.

The following fields are transformed:

Transformed Field    | DB Field
-------------------- | ----------
competition | competition_id
season | season_id
venue | venue_id
home_team | home_team_id
away_team | away_team_id
home_manager | home_manager_id
away_manager | away_manager_id
referee | referee_id

Parameters:

* _data_frame_: Pandas dataframe that contains extracted data

#### match_lineups(data_frame)

Transform and validate data for the MatchLineups data model.

The following fields are transformed:

Transformed Field(s)    | DB Field
-------------------- | ----------
competition, season, matchday, home_team, away_team | match_id
player_team | team_id
player_name | player_id

Parameters:

* _data_frame_: Pandas dataframe that contains extracted data

#### managers(data_frame)

Transform and validate data for the Managers data model.

The following fields are transformed:

Transformed Field    | DB Field
-------------------- | ----------
dob | birth_date
name_order | order
country | country_id

Parameters:

* _data_frame_: Pandas dataframe that contains extracted data

#### modifiers(data_frame)

Transform and validate data for the Modifiers data model.

The following fields are transformed:

Transformed Field    | DB Field
-------------------- | ----------
modifier | type
modifier_category | category

Parameters:

* _data_frame_: Pandas dataframe that contains extracted data

#### players(data_frame)

Transform and validate data for the Players data model.

The following fields are transformed:

Transformed Field    | DB Field
-------------------- | ----------
dob | birth_date
name_order | order
country | country_id
remote_position_id | position_id

Parameters:

* _data_frame_: Pandas dataframe that contains extracted data

#### positions(data_frame)

Transform and validate data for the Positions data model.

The following field is transformed:

Transformed Field    | DB Field
-------------------- | ----------
position_type | type

Parameters:

* _data_frame_: Pandas dataframe that contains extracted data

#### referees(data_frame)

Transform and validate data for the Referees data model.

The following fields are transformed:

Transformed Field    | DB Field
-------------------- | ----------
dob | birth_date
name_order | order
country | country_id

Parameters:

* _data_frame_: Pandas dataframe that contains extracted data

#### seasons(data_frame)

Transform and validate data for the Seasons data model.

No data fields have to be transformed, so the dataframe is passed through.

Parameters:

* _data_frame_: Pandas dataframe that contains extracted data

#### suppliers(data_frame)

Transform and validate data for the Suppliers data model.

No data fields have to be transformed, so the dataframe is passed through.

Parameters:

* _data_frame_: Pandas dataframe that contains extracted data

#### surfaces(data_frame)

Transform and validate data for the Surfaces data model.

The following field is transformed:

Transformed Field    | DB Field
-------------------- | ----------
surface_type | type

Parameters:

* _data_frame_: Pandas dataframe that contains extracted data

#### timezones(data_frame)

Transform and validate data for the Timezones data model.

The following fields are transformed:

Transformed Field    | DB Field
-------------------- | ----------
confed | confederation

Parameters:

* _data_frame_: Pandas dataframe that contains extracted data

#### venues(data_frame)

Transform and validate data for the Venues data model.

The following fields are transformed:

Transformed Field    | DB Field
-------------------- | ----------
country | country_id
timezone | timezone_id
surface | surface_id
config_date | eff_date

Parameters:

* _data_frame_: Pandas dataframe that contains extracted data

#### years(data_frame)

Transform and validate data for the Years data model.

No data fields have to be transformed, so the dataframe is passed through.

Parameters:

* _data_frame_: Pandas dataframe that contains extracted data


## MarcottiEventTransform class

_Usage: MarcottiEventTransform(session, supplier)_

This class transforms and validates match event data into remote key
IDs and enums for insertion into the Marcotti data models.

Inherits from _MarcottiTransform_ class.

#### actions(data_frame)

Transform and validate data for the MatchActions data model.

The following fields are transformed:

Transformed Field    | DB Field
-------------------- | ----------
remote_event_id | event_id
remote_match_id | match_id
remote_player_id | player_id
action_type | type

Parameters:

* _data_frame_: Pandas dataframe that contains extracted data

#### events(data_frame)

Transform and validate data for the MatchEvents and ClubMatchEvents data models.

The following fields are transformed:

Transformed Field    | DB Field
-------------------- | ----------
remote_match_id | match_id
remote_team_id | team_id

If events are not associated with any team, the team_id entries in
the transformed dataframe are converted to `None` so that they may be
mapped to NULL in the database.

Parameters:

* _data_frame_: Pandas dataframe that contains extracted data

#### knockout_matches(data_frame)

Transform and validate data for the KnockoutMatches data model.

The following fields are transformed:

Transformed Field    | DB Field
-------------------- | ----------
remote_competition_id | competition_id
season_name | season_id
remote_venue_id | venue_id
remote_home_team_id | home_team_id
remote_away_team_id | away_team_id
remote_home_manager_id | home_manager_id
remote_away_manager_id | away_manager_id
remote_referee_id | referee_id
round | ko_round
date | match_date

Parameters:

* _data_frame_: Pandas dataframe that contains extracted data

#### league_matches(data_frame)

Transform and validate data for the LeagueMatches data model.

The following fields are transformed:

Transformed Field    | DB Field
-------------------- | ----------
remote_competition_id | competition_id
season_name | season_id
remote_venue_id | venue_id
remote_home_team_id | home_team_id
remote_away_team_id | away_team_id
remote_home_manager_id | home_manager_id
remote_away_manager_id | away_manager_id
remote_referee_id | referee_id
date | match_date

Parameters:

* _data_frame_: Pandas dataframe that contains extracted data

#### match_lineups(data_frame)

Parameters:

* _data_frame_: Pandas dataframe that contains extracted data
