Imports needed in "server.py".  

    import socket
    import sys
    import threading
    import logging

***

    class Server():
    def __init__(self):  
        self.my_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)  
        self.PORT = 8000  
        self.ADDRESS = "0.0.0.0"  
        self.broadcast_list = []   
        self.my_socket.bind((self.ADDRESS, self.PORT))  
        self.die = False

1. Creates a class called Server that handles everything in "server.py".  
2. Initializes the socket.  
3. Sets the port it binds to.  
4. Sets the address it binds to.  
5. Creates an empty list of clients.  
6. Binds the server the the port and address.  
7. The variable for the `Close()` method.  

***

    def accept_loop(self):
        while True:
            if self.die:
                break
            self.my_socket.listen()
            self.client, self.client_address = self.my_socket.accept() 
            self.broadcast_list.append(self.client)  
            self.start_listenning_thread(self.client)


Thread that listens for new clients and creates new threads to listen on each client using the `start_listening_thread()' method.  

***

    def start_listenning_thread(self, client):  
        self.client_thread = threading.Thread(  
            target=self.listen_thread,  
            args=(client,)   # the list of argument for the function    
        )  

        self.client_thread.start()

Method that creates a thread to listen to a client.

***

    def listen_thread(self, client):
        while True:
            if self.die:
                self.close()
            message = client.recv(1024).decode()
            if message:
                logger.info(f"Received message : {message}")
                self.broadcast(message)
            else:
                logger.warning(f"client has been disconnected : {client}")
                return

Method that listens to a client (is usually a thread).

***

    def broadcast(self, message):
        for client in self.broadcast_list:
            try:
                client.send(message.encode())
            except:
                self.broadcast_list.remove(client)
                logger.info(f"Client removed : {client}")

Method that sends a message to all clients in a broadcast list.  
_also removes the client from the list if it can't._



