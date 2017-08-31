The ETL module is organized into a `base` submodule that handles the data
transformation and loading workflows and submodules that handle the data
extraction from CSV, XML, and JSON sources.

## ETL Class

_Usage: ETL(transform=TransformClass, load=LoaderClass, supplier=SupplierName, session=dbsession)_

The top-level ETL workflow, this class receives extracted data from XML
and/or CSV sources, transforms and validates it, and loads it to the
database.

Parameters:

* _transform_: Data transformation object for all data entities.
* _load_: Data loading object for all data entities.
* _supplier_: Name of third-party data supplier.
* _session_: Database transaction session object.

#### workflow(entity, *data)

Implements the ETL workflow for a specific data entity:

1. Combine data extracted from data sources
2. Transform and validate combined data into IDs and enums in the Marcotti database.
3. Load transformed data into the database if it is not already there.

Parameters:

* _entity_: Data model name, as a string
* _data_: Data payloads from XML and/or CSV sources, in lists of dictionaries.

#### combiner(*data_dicts)

Combine data from primary and supplemental data sources using unique ID
of primary records, and returns a Pandas DataFrame of the combined data.

This method is used internally so there is no need to call it.

Parameters:

* _data_dicts_: List of data payloads from data sources, primary source first in list.


## WorkflowBase class

_Usage: WorkflowBase(session, supplier)_

Base class of data transformation and loading classes.  Sets the
database session attribute and the third-party supplier ID (if a
supplier is given).

Parameters:

* _session_: Database transaction session object.
* _supplier_: Name of third-party data supplier.

#### get_id(model, **conditions)

Returns unique ID from data model that satisfies query conditions. The
query must be such that one and only one record can be retrieved; no
results or multiple results returns a None object.

Parameters:

* _model_: Data model class
* _conditions_: Sequence of keyword arguments that define query

#### make_date_object(iso_date)

Converts ISO date string into datetime.date object.

Parameters:

* _iso_date_: Date string in ISO 8601 (YYYY-MM-DD) format.


## MarcottiTransform class

Docs about MarcottiTransform are here


## MarcottiEventTransform class

Docs about MarcottiEventTransform are here


## MarcottiLoad class

Docs about MarcottiLoad are here
