1. #Logging 
2. logger = logging.getLogger(__name__) 
3. stream = logging.StreamHandler() 
4. file = logging.FileHandler('server.log') 
5. stream.setLevel(logging.WARNING) 
6. file.setLevel(logging.ERROR) 
7. formater = logging.Formatter('%(asctime)s - %(name)s - %(levelname)s - %(message)s', datefmt='%m/%d/%Y %H:%M:%S') 
8. stream.setFormatter(formater) 
9. file.setFormatter(formater) 
10. logger.addHandler(stream) 
11. logger.addHandler(file)

***

Here's what the # Logging code is doing:
1. Create a logger object.
2. Create a stream handler object.
3. Create a file handler object.
4. Set the stream handler's logging level to WARNING.
5. Set the file handler's logging level to ERROR.
6. Create a formatter object.
7. Set the stream handler's formatter to the formatter object.
8. Set the file handler's formatter to the formatter object.
9. Add the stream handler to the logger.
10. Add the file handler to the logger.

It should be near the beginning of each .py file.