The purpose of this application is to find real-time average
of the flight data. The client and server relationship so far seems to be that whenever
client requests the real-time average of any column data the server will return
the real-time average of that column data.



Question | Reason
-- | --
Is this data sent   in real-time or is there a log of data? | There
How much data   loss can we afford? | UDP versus   TCP
How important   is the accuracy of the data? | Because if   you can receive the average out of order, the average at 6 may not be the   average at 6 if the other ones aren’t included.
What’s the   precision that you require? | Floats
How many   flights per client? How many clients per server? How many servers? |  



<p class=MsoNormal><o:p>&nbsp;</o:p></p>

<!--EndFragment-->
</body>

</html>
