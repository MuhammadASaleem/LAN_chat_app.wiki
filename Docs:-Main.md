Imports needed in "main.py".  

    import socket
    import sys
    import threading
    import os
    import logging
    import server

_`import server` is just "server.py"._  

***

`die = False`
This is currently redundant as "main.py" uses a similar variable from "server.py".  

***

`sever = server.Server()`  

Creates an instance of the `Server` class in "server.py" as `sever`.  

***

    nickname = input("Choose your nickname : ").strip() 
    while not nickname:
        nickname = input("Your nickname should not be empty : ").strip()

Gets a nickname from the user.  

***

`my_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)`  
Initializing the socket.  

***

    devices = []
    print("Looking for open server. . .")
    for device in os.popen('arp -a'):
        devices.append(device.split()[1]) #.strip("()"))
    # print(devices)    

Gets all servers on LAN and makes a list.  

***

`make_server = True`  
Setting to start own server if none are open on LAN.  

***

`port = 8000`  
Setting to set the port (this is what the client looks on and what the server binds to).  

***

    for device in devices:
        try:
            my_socket.connect((device, port))
            make_server = False
            print(f"Connected to {device}")
            break
        except socket.error as error:
            logger.error(f'No route to {device}')

Attempts to connect to any open servers, if one connects it won't open its own.  

***

    if make_server == True:
        start_server = threading.Thread(target=sever.accept_loop)
        # server.accept_loop()
        start_server.start()
        my_socket.connect((socket.gethostbyname(socket.gethostname()), port)) 
        print(f"Connected to {socket.gethostbyname(socket.gethostname())}")  

Makes its own server in a new thread if it is unable to connect to any.  

***

    def thread_sending():  
        while True:
            if sever.die:
                break #closes thred if the sever.die var is True
            message_to_send = input()
            if message_to_send:
                message_with_nickname = nickname + " : " + message_to_send 
                if message_to_send == '/quit':
                    close()
                my_socket.send(message_with_nickname.encode())

Thread that sends messages to the server.

***

    def thread_receiving():
        while True:
            if sever.die:
                break
            message = my_socket.recv(1024).decode()
            print(message)

Thread that receives messages from the server.

***

    def close():
        print('quitting')
        sever.die = True
        sever.close()
        sever.die = True
        # start_server.join()
        # thread_receive.join()
        # thread_send.join() 
        #sys.exit()

Experimental function that's supposed to quit the program and close all threads.
> Notes:  
If the port is in use that means some thread(s) are still running, just restart the IDE.  
This is the main issue rn, plz figure out how to safely close the threads and close the program when the function is called.

***

    thread_send = threading.Thread(target=thread_sending)
    thread_receive = threading.Thread(target=thread_receiving)
    thread_send.start()
    thread_receive.start()

Creates and starts the sending and receiving threads.