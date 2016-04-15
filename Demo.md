Simple distributed application implemented using HTTP-RPC.

## Service Implementation

The service maintains a list of notes that are managed by remote clients:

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

[NoteService.java](https://github.com/gk-brown/HTTP-RPC/blob/master/Server/Java/httprpc-server-demo/src/org/httprpc/demo/NoteService.java)

## iOS Client Application

The iOS client allows users to manage notes from an iOS device:

[[Demo-iOS1.png]]&nbsp;[[Demo-iOS2.png]]

[iOS Client Source Code](https://github.com/gk-brown/HTTP-RPC/tree/master/Client/Objective-C/HTTPRPCDemo)

## Android Client Application

The Android client allows users to manage notes from an Android device:

[[Demo-Android1.png]]&nbsp;[[Demo-Android2.png]]

[Android Client Source Code](https://github.com/gk-brown/HTTP-RPC/tree/master/Client/Java/httprpc-client-demo-android)