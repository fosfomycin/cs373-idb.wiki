On the backend, CollegeDB uses Flask, a python based web framework. It also uses SQLAlchemy to store the data that is used by the application and UnitTest to unit test the code we have on the backend end. The backend services are supported by mainly three files:

# app/app.py

This file starts the CollegeDB web application and currently has  a function to route “/“ to our index.html page making sure that the visitors of collegedb.me are

# app/models.py

This file contains the Models that are going to be used in the SQLAlchemy database. It contains four main models: University, State, Degree, DegreeUniversities. More information about these models is described in the 'Database' page.

# app/tests.py

The last file we have on the back end is tests.py which contains unit tests used to test the models discussed earlier. The file contains several tests averaging 3 tests per model. To tests the database, we first create an engine then save a call to create a session using the engine we just created.

Each test follows a pattern of initializing the session, making a query call, testing the result of the query, and then deleting the initialized information that we added. This pattern looks like this:

```python
    session = self.sess()
    info = Info(name=‘test’) #Info is a model
    session.add(info)
    session.commit()
    self.assertEqual(session.query(Info).first(), ‘test’)
    session.delete(info)
    session.commit()
```


