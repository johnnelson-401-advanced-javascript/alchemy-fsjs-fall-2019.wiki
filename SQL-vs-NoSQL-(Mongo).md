# SQL (Relational Databases vs NoSQL (Distributed Databases)

Traditionally databases were stored in tables using the method of SQL, a Structured Query Language. SQL requires all data to be sorted into a table style system that has very specific rules for what data types it can store and where. This makes SQL very nice for querying large data sets of well structured data. Things like banking, accounting, and other numerical tables are commonly stored in SQL. 

However this does not work as well for dynamic data such as message boards or other free form data structures. Mongo DB, is an example of a Non Relational or Distributed database. Mongo and other NoSQL db's use a system very similar to JSON (JavaScript Object Notation), where data is stored in Key:Value pairs. 

* For complex queries: SQL databases are good fit for the complex query intensive environment whereas NoSQL databases are not good fit for complex queries. On a high-level, NoSQL don’t have standard interfaces to perform complex queries, and the queries themselves in NoSQL are not as powerful as SQL query language.
* For the type of data to be stored: SQL databases are not best fit for hierarchical data storage. But, NoSQL database fits better for the hierarchical data storage as it follows the key-value pair way of storing data similar to JSON data. NoSQL database are highly preferred for large data set (i.e for big data). Hbase is an example for this purpose.


SQL is Vertically Scalable. Meaning you can easily add more data of the same type to it, and to scale it up for performance you must increase CPU, RAM, or in other words, the hardware in which it's hosted on. The catch is we can not easily add new data types. To add more Columns a SQL data base must be restructured and reseeded. 

NoSQL is Horizontally Scalable. Meaning we can easily add more Columns to it by merely defining their key value relation and sending them off. It is also easy to increase performance by splitting the workload across machines in server arrays. Multiple machines can easily exchange and find the data using its key value relation. 

### Summary

* SQL requires you to use predefined schemas to determine the structure of your data before you work with it. Also all of your data must follow the same structure. This can require significant up-front preparation which means that a change in the structure would be both difficult and disruptive to your whole system.

* A NoSQL database has dynamic schema for unstructured data. Data is stored in many ways which means it can be document-oriented, column-oriented, graph-based or organized as a KeyValue store. This flexibility means that documents can be created without having defined structure first. Also each document can have its own unique structure. The syntax varies from database to database, and you can add fields as you go.