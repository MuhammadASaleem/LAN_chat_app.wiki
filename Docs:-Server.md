Imports needed in "server.py".  

`import socket`  
`import sys`  
`import threading`  
`import logging`  

***

`class Server():`  
    `def __init__(self):`  
Creates a class called Server that handles everything in "server.py"  

        `self.my_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)`  
Initializes the socket.  
        `self.PORT = 8000`  
Sets the port it binds to.  
        `self.ADDRESS = "0.0.0.0"`  
Sets the address it binds to.  
        `self.broadcast_list = []` 
Creates an empty list of clients.   
        `self.my_socket.bind((self.ADDRESS, self.PORT))`  
Binds the server the the port and address.  
        `self.die = False`  
The variable for the `Close()` method.  

***

 `def accept_loop(self):`  
        `while True:`  
            `if self.die:`  
                `break`  
            `self.my_socket.listen()`  
            `self.client, self.client_address = self.my_socket.accept()`  
            `self.broadcast_list.append(self.client)`  
            `self.start_listenning_thread(self.client)`  

Thread that listens for new clients and creates new threads to listen on each client using the `start_listening_thread()' method.  

***










