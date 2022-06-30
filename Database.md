# Database :floppy_disk:
For my liking app I need to be able to store several kinds of data into a database. The database that I am going to use is [MongoDB](https://www.mongodb.com/what-is-mongodb).

>MongoDB is a document database with the scalability and flexibility that you want with the querying and indexing that you need - MongoDB

MongoDB is a free to use, document-oriented NoSQL database that stores data in JSON-like documents. MongoDB is not a relational database, it does not have a schema defined beforehand. This means it doesn't matter how you create your documents. Downside to this fact is that there are no relations that we can use to connect users to each other when one likes the other, Therefore we have to fake that the one liking a student is actually connected to the liked person.

## My database structure
There is one cluster with one collection which holds all information needed to like a person and some specifics like email and name and profile picture.
~~~
{
  "_id": {
    "$oid": "ObjectID"
  },
  "profilepic": "string",
  "firstname": "string",
  "lastname": "string",
  "education": "string",
  "liked": boolean
}
~~~

### Add a student
To add a student a "admin" goes to the admin page and then fills in the form located on that page. Upon submission a POST request will be sent towards the database which then creates a new student with the data that the "admin" submitted.

### View liked students
To view a student a user goes to the liked page and then gets to see all the liked students

### Delete liked students
"Admin" can see the DELETE button on each student on the overview page.