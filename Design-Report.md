# Purpose of System
## What is it doing?
This system finds the real-time average of the flight data.

The client transmits numerical flight data to the Server. Flight data are tabular: there are several columns (e.g., categories) of flight data. The client transmits a category and a new value belonging to that category.

When the Server receives data, it processes this data. This involves storing the new numerical value with previously received numerical values of that category. The Server then calculates the average of all received numerical data of that category (including the newly acquired datum). The Server returns this average back to the client.

## How does it do it?
The system operates using a client-server model over TCP. 


The data communication 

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

## Findings on the server application.

# Workload Identification
## Workload 1

## Workload 2

## Workload 3

## Workload 4

## Workload 5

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

The program is written for Windows. 