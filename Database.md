# Models in Databases

Our website uses a database that utilizes 4 models that are linked to each other in various ways as described below: University, State, Degree and DegreeUniversities

## University:

The University model contains information about universities in the United States. Each university has a unique id, name, number of students, its academic cost, its website’s URL, and whether it is public or private. 

In addition to that, the University model has a many-to-many relationship with the Degrees model as a University can offer many degrees and a degree could be offered in many universities.  This is implemented using the DegreesUniversities model and these following line:

```
    degrees = relationship("DegreesUniversities", back_populates="university")
```
This line creates a degrees field in the University model that is connected to the DegreesUniversities Model.

This model also has a many-to-one relationship with the State model as many universities can belong to one state. This is implemented by adding a state id field in the university model using:

```
    state_id = Column(Integer, ForeignKey('state.id'))
```



## State:

The State model includes information about the different US states. More specifically, it includes the state’s name, region, average tuition for public schools in dollars, average tuition for private schools in dollars, and the number of universities in that state. Each state also has a unique identifier.

States have a one-to-many relationship with universities as each state usually has many universities that is implemented by:

```
    universities = relationship('University', backref='state')
```
This line adds a universities field to the State model to store University entries.


## Degree:

The Degree model contains information about the different degrees offered by the universities. Each degree has a unique id, a name, the number of public schools offering that degree, the number of private schools offering it, and the percentage of private and public schools offering the degree. As mentioned earlier, the Degree and University models have a many-to-many relationship as each degree can be offered in many universities and a single university can offer many degrees.

The many-to-many relationship is implemented by using the DegreeUniversities model and storing entries of that model in the Degree model in a variable called universities:

```
    universities = relationship("DegreesUniversities", back_populates="degree")
```

## DegreeUniversities:

The DegreeUniversities model is used to create the many-to-many relationship between Degree and University. Each row in this model will have a unique id, a university id, and a degree id where university id and degree id are both foreign keys that relate to the University and Degree model respectively.

The important part of this model are these two lines:
```
    degree = relationship("Degree", back_populates = "universities")
    university = relationship("University", back_populates = "degrees")
```
This is creating a degree field in the DegreeUniversities model that back populates the universities field that we made in the Degree Model. The university field in this model back populates the degrees field that we made in the University model.