Marcotti ships with a test suite that contains unit and functional tests on the database schema.  It is useful for 
demonstrating the specifications and use cases of the schema.

The test suite uses [py.test](http://www.pytest.org) and a server-based database (PostgreSQL by default).  A blank 
database named `test-marcotti-db` must be created before the tests are run. 

Use the following command from the top-level directory of the repository to run the tests:

        $ py.test [--schema club|natl]

If the `schema` option is not passed, only the tests on common data models are run.  The `club` parameter will run 
the common and club-specific models, while the `natl` parameter will run tests on the common and 
national-team-specific models.  
