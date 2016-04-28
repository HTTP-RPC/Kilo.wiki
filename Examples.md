Code samples demonstrating common use cases.

## MySQL Example
Simple [web service](https://github.com/gk-brown/HTTP-RPC/blob/master/Server/Java/httprpc-server-examples/src/org/httprpc/examples/mysql/PetService.java) implemented using MySQL. The service is based on the content of the [MySQL tutorial](http://dev.mysql.com/doc/refman/5.7/en/tutorial.html). It allows a user to search a database of pets by owner name:

    @Template("pet_search.html")
    public ResultSetAdapter searchPets(String owner) throws SQLException, IOException { ... }
    
Results are returned as JSON:

    [
      {
        "name": "Claws",
        "species": "cat",
        "sex": "m",
        "birth": 763880400000
      },
      {
        "name": "Chirpy",
        "species": "bird",
        "sex": "f",
        "birth": 905486400000
      },
      {
        "name": "Whistler",
        "species": "bird",
        "sex": null,
        "birth": 881643600000
      }
    ]

A [template](https://github.com/gk-brown/HTTP-RPC/blob/master/Server/Java/httprpc-server-examples/src/org/httprpc/examples/mysql/pet_search.html) is provided to transform results into HTML.

## Hibernate Example
Simple [web service](https://github.com/gk-brown/HTTP-RPC/blob/master/Server/Java/httprpc-server-examples/src/org/httprpc/examples/hibernate/EventService.java) implemented using Hibernate. The service is based on the content of the [Hibernate tutorial](https://docs.jboss.org/hibernate/orm/5.0/quickstart/html). It allows a user to manage a simple database of events:

    public void createEvent(String title) { ... }

    @Template("events.html")
    public List<Map<String, Object>> getEvents() { ... }

Results are returned as JSON:

    [
      {
        "date": 1460722610864,
        "id": 1,
        "title": "Event 1"
      },
      {
        "date": 1460722613354,
        "id": 2,
        "title": "Event 2"
      },
      {
        "date": 1460722615491,
        "id": 3,
        "title": "Event 3"
      }
    ]

A [template](https://github.com/gk-brown/HTTP-RPC/blob/master/Server/Java/httprpc-server-examples/src/org/httprpc/examples/hibernate/events.html) is provided to transform results into HTML.

## MongoDB Example
Simple [web service](https://github.com/gk-brown/HTTP-RPC/blob/master/Server/Java/httprpc-server-examples/src/org/httprpc/examples/mongodb/RestaurantService.java) implemented using MongoDB. The service is based on the content of the [MongoDB tutorial](https://docs.mongodb.org/getting-started/java/). It allows a user to search a database of restaurants by zip code:

    @Template("restaurant_search.html")
    public IteratorAdapter searchRestaurants(String zipCode) { ... }

Results are returned as JSON:

    [
      {
        "_id": "56fc7d37663b65496d31addf",
        "address": {
          "building": "1011",
          "coord": [
            -73.9623333,
            40.7757194
          ],
          "street": "Madison Avenue",
          "zipcode": "10075"
        },
        "borough": "Manhattan",
        "cuisine": "American ",
        "grades": [
          {
            "date": 1398988800000,
            "grade": "A",
            "score": 10
          },
          {
            "date": 1382313600000,
            "grade": "B",
            "score": 15
          },
          {
            "date": 1366329600000,
            "grade": "B",
            "score": 0
          },
          {
            "date": 1353456000000,
            "grade": "C",
            "score": 40
          },
          {
            "date": 1333929600000,
            "grade": "B",
            "score": 17
          }
        ],
        "name": "Viand Cafe",
        "restaurant_id": "40369753"
      },
      ...
    ]

A [template](https://github.com/gk-brown/HTTP-RPC/blob/master/Server/Java/httprpc-server-examples/src/org/httprpc/examples/mongodb/restaurant_search.html) is provided to transform results into HTML.

## Additional Examples
[A Practical Example Using MarkupKit and HTTP-RPC](https://gkbrown.org/2015/09/08/a-practical-example-using-markupkit-and-webrpc/)

[A Practical Example Using HTTP-RPC and Android](https://gkbrown.org/2015/10/06/a-practical-example-using-webrpc-and-android/)

[A Complete Example Using MarkupKit, HTTP-RPC, and MySQL](https://gkbrown.org/2016/02/11/a-complete-example-using-markupkit-http-rpc-and-mysql/)