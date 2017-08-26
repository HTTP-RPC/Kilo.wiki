Practical client example implemented using HTTP-RPC.

## Service Implementation
[JSONPlaceholder](https://jsonplaceholder.typicode.com) offers a collection of web services that simulate common REST operations on a variety of resource types such as "albums", "photos", and "users". For example, the following URL retrieves a JSON document containing a list of simulated user records:

    https://jsonplaceholder.typicode.com/users

The returned document is similar to the following:

    [
      {
        "id": 1,
        "name": "Leanne Graham",
        "username": "Bret",
        "email": "Sincere@april.biz",
        "address": {
          "street": "Kulas Light",
          "suite": "Apt. 556",
          "city": "Gwenborough",
          "zipcode": "92998-3874",
          "geo": {
            "lat": "-37.3159",
            "lng": "81.1496"
          }
        },
        "phone": "1-770-736-8031 x56442",
        "website": "hildegard.org",
        "company": {
          "name": "Romaguera-Crona",
          "catchPhrase": "Multi-layered client-server neural-net",
          "bs": "harness real-time e-markets"
        }
      },
      ...
    ]

Additionally, the service provides a collection of simulated discussion posts, which can be retrieved on a per-user basis as follows:

    https://jsonplaceholder.typicode.com/posts?userId=1

For example:

    [
      {
        "userId": 1,
        "id": 1,
        "title": "sunt aut facere repellat provident occaecati excepturi optio reprehenderit",
        "body": "quia et suscipit\nsuscipit recusandae consequuntur expedita et cum\nreprehenderit molestiae ut ut quas totam\nnostrum rerum est autem sunt rem eveniet architecto"
      },
      {
        "userId": 1,
        "id": 2,
        "title": "qui est esse",
        "body": "est rerum tempore vitae\nsequi sint nihil reprehenderit dolor beatae ea dolores neque\nfugiat blanditiis voluptate porro vel nihil molestiae ut reiciendis\nqui aperiam non debitis possimus qui neque nisi nulla"
      },
      ...
    ]

## Client Applications
The sample application presents two views. The first view displays a list of users, and the second a list of posts by the selected user.

### iOS Client 

<img src="Client-Example-iOS1.png" width="300px"/> <img src="Client-Example-iOS2.png" width="300px"/>

* [AppDelegate.swift](https://github.com/gk-brown/HTTP-RPC/blob/master/Client/Objective-C/HTTPRPC-iOS/HTTPRPCExample/AppDelegate.swift) - initializes service proxy
* [UserViewController.swift](https://github.com/gk-brown/HTTP-RPC/blob/master/Client/Objective-C/HTTPRPC-iOS/HTTPRPCExample/UserViewController.swift) - presents list of users
* [PostViewController.swift](https://github.com/gk-brown/HTTP-RPC/blob/master/Client/Objective-C/HTTPRPC-iOS/HTTPRPCExample/PostViewController.swift) - presents list of posts by selected user

## Android Client

<img src="Client-Example-Android1.png" width="300px"/> <img src="Client-Example-Android2.png" width="300px"/>

* [ExampleApplication.java](https://github.com/gk-brown/HTTP-RPC/blob/master/Client/Java/httprpc-example/app/src/main/java/org/httprpc/example/ExampleApplication.java) - initializes service proxy
* [UserActivity.java](https://github.com/gk-brown/HTTP-RPC/blob/master/Client/Java/httprpc-example/app/src/main/java/org/httprpc/example/UserActivity.java) - presents list of users
* [PostActivity.java](https://github.com/gk-brown/HTTP-RPC/blob/master/Client/Java/httprpc-example/app/src/main/java/org/httprpc/example/PostActivity.java) - presents list of posts by selected user
