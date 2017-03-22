
# Database Design
## Research
The first part of the project we needed to check out existing data APIs that would provide the college data that we wanted to use. Eventually we found the [College Scorecard Data](https://collegescorecard.ed.gov/data/) and decided to go with this. Then we need to assess what kind of format the existing schema was already in. The existing data basically provided a list of colleges and each of these colleges had many attributes associated with it such as student body size, public or private, the URL of the school website, tuition information, etc. We picked some attributes from this existing list and decided to show it in our application. 

## Design
For each university we decided to list the student body size, whether the school is public or private, the website, and the cost of attending. These will just be pulled directly from the API. For each state we will list the region and average tuition as well as the number of colleges in each state. For the degrees we decided to list the number of school that offer this degree and some basic statistics on the degree. The relationships between these three entities were fairly simple as the University to State is a many-to-one relationship and the University to Degree is a many-to-many relationship. We created a juction entity DegreesUniversities after normalizing the many-to-many relationship.

## UML Diagram
Our models conform to this UML design. The following diagram was created using YUML with the simple design schema as stated above. 

<img src="https://collegedbdata.s3.amazonaws.com/collegedb_uml.png" width="150">
![College DB UML](https://collegedbdata.s3.amazonaws.com/collegedb_uml.png =300x)

# RESTful API
## API Design
For designing the API we decided to go with a simple approach. We created two endpoints for each of our pillars (entities). One of the endpoints is for operating on all the specified entities such as listing all the universities for example. Then the other enpoint is for accessing information about a single instance such as listing information about the state of Texas for example. Each of these endpoints only support the GET request since no other operation is necessary as of now. The GET on an endpoint with no id specified returns all of the elements and their corresponding id for easy access to the singular endpoint where an id is necessary for access to a single element.

## API Documentation
We used [Apiary](https://apiary.io) to document our API. Apiary provides an easy interface and hosting for your API documentation. All the available endpoints and operations that can be done on these endpoints are specified in our documentation. Sample responses are also provided for example like this JSON response for a single university:
```
{
  "id": 0,
  "name": "The University of Texas at Austin",
  "is_public": true,
  "num_students": 50000,
  "website_URL": "http://utexas.edu",
  "academic_cost": 5000,
  "state": {
    "state_id": 0,
    "state_name": "Texas"
  },
  "degrees": [
    {
      "degree_id": 0,
      "degree_name": "Education"
    },
    {
      "degree_id": 1,
      "degree_name": "Engineering"
    }
  ]
}
```
Apiary also provides an easy way to save and link our API documentation to our Github repository to be kept within our version control system. Our API documentation can be viewed at [http://docs.collegedb.apiary.io](http://docs.collegedb.apiary.io)

## API Testing
The API is still in the alpha testing phase but Apiary provides an easy way to test the non-existing API by serving as a mock server and provides real sample responses that are necessary to be able to begin testing at an early stage eventhough the API is not yet up and runnning. You can access the mock API at [http://private-905594-collegedb.apiary-mock.com](http://private-905594-collegedb.apiary-mock.com)
