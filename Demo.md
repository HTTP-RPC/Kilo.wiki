Simple demo application implemented using HTTP-RPC.

## Service Implementation
The [web service](https://github.com/gk-brown/HTTP-RPC/blob/master/Server/Java/httprpc-server/war/org/httprpc/demo/NoteServlet.java) maintains a simple list of notes that are managed by remote clients. Note data is returned as JSON:

    [
      {
        "id": 2,
        "date": 1460719500926,
        "message": "Test note #1"
      },
      {
        "id": 3,
        "date": 1460719511858,
        "message": "Test note #2"
      }
    ]

New notes can be added via POST, and existing notes can be removed via DELETE.

## iOS Client Application
The [iOS client](https://github.com/gk-brown/HTTP-RPC/tree/master/Client/Objective-C/HTTPRPC-iOS/HTTPRPCDemo) allows users to manage notes from an iOS device:

<img src="Demo-iOS1.png" width="300px"/> <img src="Demo-iOS2.png" width="300px"/>

## Android Client Application
The [Android client](https://github.com/gk-brown/HTTP-RPC/tree/master/Client/Java/httprpc-demo) allows users to manage notes from an Android device:

<img src="Demo-Android1.png" width="300px"/> <img src="Demo-Android2.png" width="300px"/>
