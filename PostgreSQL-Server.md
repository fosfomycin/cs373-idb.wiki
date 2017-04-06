We are using a PostgreSQL 9.6 server that is hosted on the Google Cloud Platform. The server is running 8 cores and on 30 GB of memory. This makes making query requests to the server fast, very fast. Adding more hardware to the server makes it more expensive, but luckily we have lots of free credit courtesy of Google.

## Adding the data to our PostgreSQL Server
Before we added data to the PostgreSQL server, we had our own PostgreSQL servers on our localhost to test on. Then, we performed a '''pg_dump()''' to dump the instructions out to a .sql file to re-create the tables. As we have large amounts of data, the resulting sql file has about 25000 lines of sql instructions. 

Then, we imported the sql file into our cloud PostgreSQL server. In just five minutes, we had our PostgreSQL server filled with our data necessary for the API calls. 

## Creating Back-ups
We also created one backup of the database in our google cloud storage. In the event that something happened to our server or database, we can easily recover the data. There is also an option to make back-ups periodically (say once a week or once a day). This is good if you're database is getting updated periodically. However, ours does not so we only created one back up.