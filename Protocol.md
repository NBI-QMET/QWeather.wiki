# Protocol
The protocol used is heavily inspired by the Majodomo protocol (insert link). But modified for this usecase
### Servers
#### Reply to Request
Frame | msg | Meaning
--- | :---: | ---
1 | "" | empty delimiter
2 | "S"| indicating [S]erver
3 | "3"| Command reply
4 | "TestServer" | Name of Server
5 | "11231321" | Client addresse (not IP but socket addresse)
6 | answer | return from the method requested to being called

#### On Startup
Frame | msg | Meaning
--- | :---: | ---
1 | "" | empty delimiter
2 | "S"| Indicating [S]erver 
3 | "1"| Command ready (startup)
4 | "QWPS01"| version control
5 | "TestServer" | Name of Server
6 | list | List of server methods arranged as a dictionary with the method name being the key and the docstring being the item

---
***
### Client
#### Request to server
Frame | msg | Meaning
--- | :---: | ---
1 | "" | empty delimiter
2 | "C"| Indicating [C]lient
3 | "2"| Command request
4 | "TestServer" | Name of Server
5 | "TestMethod" | Name of Method to be called on server
6 | arguments | arguments and keyword arguments to be used in the method call on the server

#### On Startup
Frame | msg | Meaning
--- | :---: | ---
1 | "" | empty delimiter
2 | "C"| Indicating [C]lient 
3 | "1"| Command ready (startup)
4 | "QWPC01"| version control

The client expects a reply from the broker with all the servers and their accessible methods

