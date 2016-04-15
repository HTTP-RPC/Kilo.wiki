Simple distributed application implemented using HTTP-RPC. The service maintains a list of notes that are managed by remote clients:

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

[Service Implementation](https://github.com/gk-brown/HTTP-RPC/tree/master/Server/Java/httprpc-server-demo)

[[Demo-iOS1.png]]&nbsp;[[Demo-iOS2.png]]

[iOS Client Application](https://github.com/gk-brown/HTTP-RPC/tree/master/Client/Objective-C/HTTPRPCDemo)

[[Demo-Android1.png]]&nbsp;[[Demo-Android2.png]]

[Android Client Application](https://github.com/gk-brown/HTTP-RPC/tree/master/Client/Java/httprpc-client-demo-android)

