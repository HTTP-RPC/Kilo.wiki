Simple demo application implemented using HTTP-RPC.

## Service Implementation
The [web service](https://github.com/gk-brown/HTTP-RPC/blob/master/Server/Java/httprpc-server/src/org/httprpc/NoteServlet.java) maintains a simple list of notes that are managed by remote clients. Note data is returned as JSON:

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

[[Demo-iOS1.png]]&nbsp;[[Demo-iOS2.png]]

## Android Client Application
The [Android client](https://github.com/gk-brown/HTTP-RPC/tree/master/Client/Java/httprpc-client-demo) allows users to manage notes from an Android device:

[[Demo-Android1.png]]&nbsp;[[Demo-Android2.png]]

