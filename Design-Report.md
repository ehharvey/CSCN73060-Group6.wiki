# Purpose of System
## What is it doing?
This system finds the real-time average of the flight data.

The client transmits numerical flight data to the server. Flight data are tabular: there are several columns (e.g., categories) of flight data. The client transmits a category and a new value belonging to that category.

When the server receives data, it processes this data. This involves storing the new numerical value with previously received numerical values of that category. The server then calculates the average of all received numerical data of that category (including the newly acquired datum). The server returns this average back to the client.

## How does it do it?
The system operates using a client-server model over TCP. 




The data communication 

# Data Communications
This is a Client/Server architecture. As we know from Parallel Computing, communication overhead can
cause lots of issues. In the text box below, describe how the data communication is occurring. Can
you describe the protocols used (on all levels of the OSI stack)? Can you define the data types used?
What is the application layer protocol? Is there any handshaking being performed? What levels of the
OSI stack is the handshaking occurring?

The data is being communicated via TCP/IP (Transmission Control Protocol/Internet Protocol) which is a protocol in the Transport Layer known for its three-way handshake. It's seen in line 24 of Server.cpp that through the Windows Socket API that we use to configure how we communicate our data, that we have set the protocol our Socket our server will communicate on to follow the protocol of TCP/IP. In this way, we can see that the Windows Socket API sits comfortably between our Application Layer and Transport Layer communicating in a custom designed application protocol agreed upon by the client and server. Below are the responsibilities of both client and server when communicating, and therefore sets the precedence of the application protocol. 

Client Communication
1) Establish connection with server
2) Client must give server the name of the parameter first as well as length of the name of parameter 
3) Client must wait for server's ack response which will be a 4 byte string with contents "ACK" (including null character, size 4)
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
Based on our observations on the application's architecture and review of the source code, The current design of the application is designed to communicate between a single client sending/receiving data from a single server and the data communications can potentially be scaled up so that there can be multiple clients communicating with the server. If the application were to have multiple clients instead of a single client communicating with the server, the application could be scaled up so that the server can handle receiving multiple client data by implementing load balancing to help distribute the incoming data and reduce data communications to slow down.
## Where do you think the current design would prevent and make life difficult to scale as per your observations above?
