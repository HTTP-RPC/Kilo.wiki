Simple distributed application implemented using HTTP-RPC. The service maintains a list of notes that are managed by remote clients.

## Service Implementation

    public void addNote(String message) { ... }
    public void deleteNote(int id) { ... }

    public List<Map<String, ?>> listNotes() { ... }

Note data is returned as JSON:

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

[Source Code](https://github.com/gk-brown/HTTP-RPC/tree/master/Server/Java/httprpc-server-demo)

## iOS Client Application

[[Demo-iOS1.png]]&nbsp;[[Demo-iOS2.png]]

[Source Code](https://github.com/gk-brown/HTTP-RPC/tree/master/Client/Objective-C/HTTPRPCDemo)

## Android Client Application

[[Demo-Android1.png]]&nbsp;[[Demo-Android2.png]]

[Source Code](https://github.com/gk-brown/HTTP-RPC/tree/master/Client/Java/httprpc-client-demo-android)

