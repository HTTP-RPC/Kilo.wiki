Simple demo application implemented using HTTP-RPC.

## Service Implementation
The [web service](https://github.com/gk-brown/HTTP-RPC/blob/master/Server/Java/httprpc-server-demo/src/org/httprpc/demo/NoteService.java) maintains a list of notes that are managed by remote clients:

    public class NoteService extends WebService {
        @RPC(method="POST")
        public void addNote(String message) { ... }

        @RPC(method="DELETE")
        public void deleteNote(int id) { ... }
    
        @RPC(method="GET")
        public List<Map<String, ?>> getNotes() { ... }
    }

Note data is returned as follows:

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

## iOS Client Application
The [iOS client](https://github.com/gk-brown/HTTP-RPC/tree/master/Client/Objective-C/HTTPRPCDemo) allows users to manage notes from an iOS device:

[[Demo-iOS1.png]]&nbsp;[[Demo-iOS2.png]]

## Android Client Application
The [Android client](https://github.com/gk-brown/HTTP-RPC/tree/master/Client/Java/httprpc-client-demo-android) allows users to manage notes from an Android device:

[[Demo-Android1.png]]&nbsp;[[Demo-Android2.png]]

