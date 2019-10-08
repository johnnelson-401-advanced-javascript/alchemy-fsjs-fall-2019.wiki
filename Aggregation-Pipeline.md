# Data Aggregation Pipelines with No SQL databases
The aggregation pipeline is a framework for data aggregation modeled on the concept of data processing pipelines. Documents enter a multi-stage pipeline that transforms the documents into aggregated results.
In other words, we can filter out our data much simpler than we could using SQL based databases.
In MongoDB, the aggregate command operates on a single collection, logically passing the entire collection into the aggregation pipeline.  
The $match and $sort pipeline operators can take advantage of an index when they occur at the beginning of the pipeline.
A common method is to $match all of a specific data set, then $group like things together.
These methods are much easier when dealing with massive amounts of data that could be quite difficult to parse and sort through with a SQL database. 