Much of the data loaded into Marcotti databases will come from third-party sources.  These sources have their own 
internal IDs that are associated with their data.  It's a very good idea to map the third-party IDs to the Marcotti 
IDs.

* [Suppliers](#supplier)
* [Competition Map](#comps)
* [Club Map](#clubs)
* [Player Map](#players)
* [Position Map](#positions)


## [Data Suppliers](#supplier)

The **Suppliers** data model contains records of the third-party data suppliers whose data are in the database.

Attribute | Type | Description
----------|------|-------------
id | Integer | Unique ID of data supplier
name | Unicode | Company name of data supplier

## [Competition Map](#comps)

The **CompetitionMap** data model maps between competition records of the Marcotti and data supplier databases.

Attribute | Type | Description
----------|------|-------------
local_id | Integer | _Foreign Key (Competitions)_: Competition in Marcotti database
remote_id | Integer | Unique ID of competition in data supplier database
supplier_id | Integer | _Foreign Key (Suppliers)_: Data supplier

The `local_id`, `remote_id`, and `supplier_id` fields form a composite primary key.

## [Club Map](#clubs)

The **ClubMap** data model maps between club records of the Marcotti and data supplier databases.  

(Only present in club Marcotti database schemas.)

Attribute | Type | Description
----------|------|-------------
local_id | Integer | _Foreign Key (Clubs)_: Club in Marcotti database
remote_id | Integer | Unique ID of club in data supplier database
supplier_id | Integer | _Foreign Key (Suppliers)_: Data supplier

The `local_id`, `remote_id`, and `supplier_id` fields form a composite primary key.

## [Player Map](#players)

The **PlayerMap** data model maps between player records of the Marcotti and data supplier databases.

Attribute | Type | Description
----------|------|-------------
local_id | Integer | _Foreign Key (Players)_: Player in Marcotti database
remote_id | Integer | Unique ID of player in data supplier database
supplier_id | Integer | _Foreign Key (Suppliers)_: Data supplier

The `local_id`, `remote_id`, and `supplier_id` fields form a composite primary key.

## [Position Map](#positions)

The **PositionMap** data model maps between player position records of the Marcotti and data supplier databases.

Attribute | Type | Description
----------|------|-------------
local_id | Integer | _Foreign Key (Positions)_: Player position in Marcotti database
remote_id | Integer | Unique ID of position in data supplier database
supplier_id | Integer | _Foreign Key (Suppliers)_: Data supplier

The `local_id`, `remote_id`, and `supplier_id` fields form a composite primary key.
