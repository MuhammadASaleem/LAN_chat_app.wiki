    #Logging 

    logger = logging.getLogger(__name__) 
    stream = logging.StreamHandler() 
    file = logging.FileHandler('server.log') 
    stream.setLevel(logging.WARNING) 
    file.setLevel(logging.ERROR) 
    formater = logging.Formatter('%(asctime)s - %(name)s - %(levelname)s - %(message)s', datefmt='%m/%d/%Y %H:%M:%S') 
    stream.setFormatter(formater) 
    file.setFormatter(formater) 
    logger.addHandler(stream) 
    logger.addHandler(file)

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
> Notes:  
This is mainly to use the logging package for errors and such, its to replace just printing the errors.