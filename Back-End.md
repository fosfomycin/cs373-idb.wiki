On the backend, CollegeDB uses Flask, a python based web framework. It also uses SQLAlchemy to store the data that is used by the application and UnitTest to unit test the code we have on the backend end. The backend services are supported by mainly three files:

# app/app.py

This file starts with the creation of the Postgres SQLAlchemy database. There are different routes described in app.py which lets you view the information of all the data of each of the universities, states and degrees. The base route for displaying the index page described as:

    @app.route('/')

This will display the index.html at the beginning.

Also, each of the 3 pillars, University, State, and Degree each have their own routes which is called by the API that will display all the respective universities, states and degrees depending which route is called. An example of how the route for universities is described as is:

    @app.route('/api/universities',methods=['GET']) 

In addition to being able to display all of one pillar, app.py also has methods that lets you access the information of only one item of a specific pillar based on its id. For example, instead of finding all the states through the API, you can view the information of one state based on its id. The way of viewing the data of a single state for example would be through the routing method:

    @app.route('/api/states/<int:id>',methods=['GET'])

The <int:id> is the specific id of the state so you can view the data of a state with the id of 14 in replacing that part with '14'.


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


