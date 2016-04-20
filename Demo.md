Simple distributed application implemented using HTTP-RPC.

## Service Implementation
The [web service](https://github.com/gk-brown/HTTP-RPC/blob/master/Server/Java/httprpc-server-demo/src/org/httprpc/demo/NoteService.java) maintains a list of notes that are managed by remote clients:

    public class NoteService extends WebService {
        public void addNote(String message) { ... }
        public void deleteNote(int id) { ... }
    
        @Template("note_list.html")
        public List<Map<String, ?>> listNotes() { ... }
    }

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

A [template](https://github.com/gk-brown/HTTP-RPC/blob/master/Server/Java/httprpc-server-demo/src/org/httprpc/demo/note_list.html) is provided to transform results into HTML.

## iOS Client Application
The [iOS client](https://github.com/gk-brown/HTTP-RPC/tree/master/Client/Objective-C/HTTPRPCDemo) allows users to manage notes from an iOS device:

[[Demo-iOS1.png]]&nbsp;[[Demo-iOS2.png]]

## Android Client Application
The [Android client](https://github.com/gk-brown/HTTP-RPC/tree/master/Client/Java/httprpc-client-demo-android) allows users to manage notes from an Android device:

[[Demo-Android1.png]]&nbsp;[[Demo-Android2.png]]

## Further Reading
See also:

[A Practical Example Using MarkupKit and HTTP-RPC](https://gkbrown.org/2015/09/08/a-practical-example-using-markupkit-and-webrpc/)

[A Practical Example Using HTTP-RPC and Android](https://gkbrown.org/2015/10/06/a-practical-example-using-webrpc-and-android/)
