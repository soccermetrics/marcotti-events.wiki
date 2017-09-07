## MarcottiLoad class

_Usage: MarcottiLoad(session, supplier)_

This class loads transformed data into the Marcotti database, checking
first for prior existence of the record in the database.

In some data models, the supplier ID, the record's unique ID given by the
supplier, and the unique ID given by the Marcotti database are recorded
in an audit table.

Inherits from _WorkflowBase_ class.

#### actions(data_frame)

Insert data into MatchActions and MatchActionModifiers data models.

Parameters:

* _data_frame_: Pandas dataframe that contains transformed and validated data

#### clubs(data_frame)

Insert data records into Clubs data model.

Parameters:

* _data_frame_: Pandas dataframe that contains transformed and validated data

#### competitions(data_frame)

Insert data records into DomesticCompetitions or InternationalCompetitions
data models.

If remote unique ID is defined, insert remote and local unique IDs into
CompetitionMap audit table.

Parameters:

* _data_frame_: Pandas dataframe that contains transformed and validated data

#### countries(data_frame)

Insert data records into Countries data model.

If remote unique ID is defined, insert remote and local unique IDs into
CountryMap audit table.

Parameters:

* _data_frame_: Pandas dataframe that contains transformed and validated data

#### events(data_frame)

Insert data into the MatchEvents data model, if the `team_id` field is not
present in the data record, or the ClubMatchEvents data model otherwise.
(The ClubMatchEvents data model inherits attributes from the MatchEvents
model.)

If remote unique ID is defined, insert remote and local unique IDs into
MatchEventMap audit table.

Parameters:

* _data_frame_: Pandas dataframe that contains transformed and validated data

#### knockout_matches(data_frame)

Insert data into ClubKnockoutMatches and MatchConditions data models.

If remote unique ID is defined, insert remote and local unique IDs into
MatchMap audit table.

Parameters:

* _data_frame_: Pandas dataframe that contains transformed and validated data

#### league_matches(data_frame)

Insert data into ClubLeagueMatches and MatchConditions data models.

If remote unique ID is defined, insert remote and local unique IDs into
MatchMap audit table.

Parameters:

* _data_frame_: Pandas dataframe that contains transformed and validated data

#### managers(data_frame)

Insert data into Managers data model.

If record from supplier already exists in the database but details of
the record are different, update the record in the Managers data model
and re-commit it.

If remote unique ID is defined, insert remote and local unique IDs into
ManagerMap audit table.

Parameters:

* _data_frame_: Pandas dataframe that contains transformed and validated data

#### match_lineups(data_frame)

Insert data into ClubMatchLineups data model.

Parameters:

* _data_frame_: Pandas dataframe that contains transformed and validated data

#### modifiers(data_frame)

Insert data into Modifiers data model.

Parameters:

* _data_frame_: Pandas dataframe that contains transformed and validated data

#### players(data_frame)

Insert data into Players data model.

If record from supplier already exists in the database but details of
the record are different, update the record in the Players data model
and re-commit it.

If remote unique ID is defined, insert remote and local unique IDs into
PlayerMap and CountryMap audit tables.

Parameters:

* _data_frame_: Pandas dataframe that contains transformed and validated data

#### positions(data_frame)

Insert data into Positions data model.

If remote unique ID is defined, insert remote and local unique IDs into
PositionMap audit tables.

Parameters:

* _data_frame_: Pandas dataframe that contains transformed and validated data

#### record_exists(model, **conditions)

Return Boolean of the existence of records in result of query on data model.

Parameters:

* _model_: Data model object
* _conditions_: Sequence of keyword arguments that define a query on the data model

#### referees(data_frame)

Insert data into Referees data model.

If record from supplier already exists in the database but details of
the record are different, update the record in the Referees data model
and re-commit it.

If remote unique ID is defined, insert remote and local unique IDs into
RefereeMap audit tables.

Parameters:

* _data_frame_: Pandas dataframe that contains transformed and validated data

#### seasons(data_frame)

Insert data into Seasons data model.

If remote unique ID is defined, insert remote and local unique IDs into
SeasonMap audit tables.

Parameters:

* _data_frame_: Pandas dataframe that contains transformed and validated data

#### suppliers(data_frame)

Insert data into Suppliers data model.

Parameters:

* _data_frame_: Pandas dataframe that contains transformed and validated data

#### surfaces(data_frame)

Insert data into Surfaces data model.

Parameters:

* _data_frame_: Pandas dataframe that contains transformed and validated data

#### timezones(data_frame)

Insert data into Timezones data model.

Parameters:

* _data_frame_: Pandas dataframe that contains transformed and validated data

#### venues(data_frame)

Insert data into Venues and VenueHistory data models.

If remote unique ID is defined, insert remote and local unique IDs into
VenueMap audit tables.

Parameters:

* _data_frame_: Pandas dataframe that contains transformed and validated data

#### years(data_frame)

Parameters:

Insert data into Years data model.

* _data_frame_: Pandas dataframe that contains transformed and validated data

