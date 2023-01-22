* How much data loss is OK? (Is any)
* Is there a requirement for accuracy?
* Data constraints? (number of decimal points: precision, min/max)
* Number of clients? Servers?

Question | Reason
-- | --
Is this data sent   in real-time or is there a log of data? | There
How much data   loss can we afford? | UDP versus   TCP
How important   is the accuracy of the data? | Because if   you can receive the average out of order, the average at 6 may not be the   average at 6 if the other ones aren’t included.
What’s the   precision that you require? | Floats
How many   flights per client? How many clients per server? How many servers? |  This will help to figure out the scalability of the application by knowing what the scale of the workload is that the application will be handling, ie. one server handling multiple clients on various flights or multiple servers handling a per client a flight. 

