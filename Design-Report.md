# Purpose of System
## What is it doing?
This system finds the real-time average of the flight data.

The client transmits numerical flight data to the Server. Flight data are tabular: there are several columns (e.g., categories) of flight data. The client transmits a category and a new value belonging to that category.

When the Server receives data, it processes this data. This involves storing the new numerical value with previously received numerical values of that category. The Server then calculates the average of all received numerical data of that category (including the newly acquired datum). The Server returns this average back to the client, which it displays.

## How does it do it?
The system accomplishes its purpose using a client-server architecture, networked over TCP/IP. A client reads data from a file. The client locates each line the file. For each line, the client parses that line. The Client sends the column name and corresponding value from that line and repeats this transmission for each value in that line. The Server acknowledges once receiving the column name and also receives the corresponding value. It uses this value to calculate a new average for the column, which it sends back to the client. The client displays this new average.



# Data Communications
In the text box below, describe how the data communication is occurring. Can you describe the protocols used (on all levels of the OSI stack)? Can you define the data types used?



What is the application layer protocol? Is there any handshaking being performed? What levels of the
OSI stack is the handshaking occurring?

The data is being communicated via TCP/IP (Transmission Control Protocol/Internet Protocol) which is a protocol in the Transport Layer known for its three-way handshake. It's seen in line 24 of Server.cpp that through the Windows Socket API that we use to configure how we communicate our data, that we have set the protocol our Socket our Server will communicate on to follow the protocol of TCP/IP. In this way, we can see that the Windows Socket API sits comfortably between our Application Layer and Transport Layer communicating in a custom designed application protocol agreed upon by the client and Server. Below are the responsibilities of both client and Server when communicating, and therefore sets the precedence of the application protocol. 

Client Communication
1) Establish connection with Server
2) Client must give Server the name of the parameter first as well as length of the name of parameter 
3) Client must wait for Server's ack response which will be a 4 byte string with contents "ACK" (including null character, size 4)
4) Client can then proceed by sending the value of the parameter as well as the length of the cstring that contains the parameter's value
5) Client will listen for response from Server containing the value of the average in buffer of 128 bytes

Server's Communication 
1) Server listen for client's parameter name sent
2) Server sends ack response to client which will be a 4 byte string with contents "ACK"
3) Server listens for client's value of parameter
4) Server will send average in buffer of 128 bytes



# Data Storage Concerns

## Findings on the client application
The file I/O happens for the client in 2 places:

1. The GetSize() function, which count the number of lines the file has by looping through each line of data in the file.
2. For each counted line, it open a file stream to the data file and loop through the lines until it gets the desire line of data, then it closes the file stream.

For the file I/O, each line of data from the data file is stored temporarily then it is throw out, so the memory is not depended on the size of file, but there are many repeated reads that are not need.

The client program stores the ParamNames in a vector object, there are finite amount of ParamNames so there is not concern with the memory usage.

There are two types of packet for the client, one is the header only packet, which contains information of the next packet about the flight data type. Another one is the payload only package, it contains the value related to the previous packet.

Each value from a row of data is separated by ","(commas), the value is parse one at a time to a temporarily variable and the ParamNames and the corresponding value is send individually to the server.

The rxBuffer for the client is 128 bytes size, this imply that the server should only send a package that is no larger than 128 bytes size.

## Findings on the server application.
The server receives two types of packet from the client, a header only packet that contain information of the next packet about the flight data type, and a payload only package that contains the value related to the previous packet.

The flight data type is stored temporarily for processing, and the value is added to the data set in memory and lives there for the life of the program.

There is a array of struct named StorageTypes that stores the 7 types of flight data, the struct contains an unsigned int for storing the size of its data, and it also contains a pointer that points to the float array that stores the data set. 

All value transmitted to the server will get added to the array of corresponding flight data type. Since there is no requirement of how long the data lives or the time duration of a client session, there is a high risk of exhausting the memory resources and cause performance issues.

There are two types of packet for the server, one is the ACK packet which acknowledge the client that the server received the flight data type, and the client should send its corresponding value to server in the next packet. Another packet is a payload only packet, it contains the average value of a data type.

The average value is converted into string representation for data communication.

The rxBuffer for the server application is 128 bytes size, this imply that the client should only send packages that is no larger than 128 bytes in size.

# Workload Identification
## Workload 1
The client reads flight data from file.
This is performed regularly. The client first go through the data file read the lines to get the number of lines the file contain. Then it reads the target line of data by open the file and loop until one line before the target line and then read the line. This operation is O(n^2), n is the number of lines in the file.

## Workload 2
The data communication between the client and server program.
This is performed regularly. The communication follows a custom protocol, the client will initial the communication first by sending a message that contains a string to identify the type of flight data, then it waits for server to response with a message that contains "ACK", after receiving the acknowledgment, then the client will send the data value to the server and wait for the server to reply with the average value. This repeats until the end of file.

## Workload 3
The server figuring out the category of flight data it receives.
This is performed regularly. The server performs strcmp on the received message with the string tag, it does this until it finds a match or until it compare with all the tags. The time complexity of this operation is O(nm), n is the average string length of the tags, and m is the number of tags.

## Workload 4
The server updates its data set in the memory with newly received value.
This is performed regularly. The update function updates data by allocating a new array of {old array size + 1} and copy the entire old array over to the new array, then insert the new value to the end. This operating is costly because for every new input you will perform the copying which is O(n), that makes the overall complexity O(n^2), this means the response time will slowly increases as the data set grows.

## Workload 5
The server calculate the average of a category of values for every new value it receives.
This is performed regularly. The average is calculated by looping through the index array and sum all values together and divide by the size, this operation is O(n), this means the response time will slowly increases as the data set grows.

# Scalability Concerns
## Looking at the software architecture of this legacy code, where do you think scaling up could occur? Write your answer below:

There are several areas where scaling could occur:
* The Server processes 1 Client at a time. A future requirement may be for the Server to process `n` clients simultaneously. A performance-based requirement regarding latency may be fulfilled by upgrading the Server code to process Clients simultaneously.
* The Client connects to only 1 Server. A future performance-based requirement may be fulfilled by a Client connecting to `n` Servers
* The Client reads data from a text file on disk. A future requirement may entail Clients sourcing their data from elsewhere
* The Server receives data belonging to a pre-defined set of categories. In the future, we may require the Server to accept other categories or accept arbitrary categories (that is, the Server does not know what categories exist in advance)
* The Server calculates numerical data with floating-point precision (32 bits). A future requirement may need more precision
* The Server does not persist the data it receives. We may require the Server to save state between executions.

## Where do you think the current design would prevent and make life difficult to scale as per your observations above?

The current code lacks OOP or any meaningful structure. This makes the overall project challenging to test or extend. It is not open for extension; we are forced to modify.

The application-level data protocol is inefficient, causing difficulties in fulfilling performance-based requirements.

The use of a global variable in the Server may cause challenges in extension or multithreading, should requirements need it.

The program is written for Windows. Some future requirements, such as multiple servers, may be fulfilled by changing the host operating system to be some flavour of Linux.

Numerous inefficiencies in the Client, such as how it reads the text file from the beginning multiple times, may cause issues in fulfilling future performance requirements.

Several inefficiencies in the Server, such as it calculating the average from scratch after receiving another value, may cause issues in fulfilling future performance requirements.