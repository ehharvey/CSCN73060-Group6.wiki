# Purpose of System
## What is it doing?
This system finds the real-time average of the flight data.

The client transmits numerical flight data to the server. Flight data are tabular: there are several columns (e.g., categories) of flight data. The client transmits a category and a new value belonging to that category.

When the server receives data, it processes this data. This involves storing the new numerical value with previously received numerical values of that category. The server then calculates the average of all received numerical data of that category (including the newly acquired datum). The server returns this average back to the client.

## How does it do it?
The system operates using a client-server model over TCP.

# Data Communications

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

## Where do you think the current design would prevent and make life difficult to scale as per your observations above?

