`import socket`
`import sys`
`import threading`
`import os`
`import logging`
`import server`
Imports needed in "main.py"

***

`die = False`
This is currently redundant as "main.py" uses a similar variable from "server.py"

***

`sever = server.Server()`
Creates an instance of the `Server` class in "server.py"

***

`nickname = input("Choose your nickname : ").strip()`
`while not nickname:`
    `nickname = input("Your nickname should not be empty : ").strip()`
Gets a nickname from the user.

***

`my_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)`
Initializing the socket

***

`devices = []`
`print("Looking for open server. . .")`
`for device in os.popen('arp -a'):`
    `devices.append(device.split()[1]) #.strip("()"))`
`# print(devices)`

Gets all servers on LAN and makes a list.

***

`make_server = True`
Setting to start own server if none are open on LAN

***

