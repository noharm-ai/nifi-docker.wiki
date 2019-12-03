This tutorial will cover the main proccess of NoHarm integration ilustrated by this picture:

![Department ETL](https://github.com/noharm-ai/nifi-docker/raw/master/department_etl.png)

### Controllers
* DBCPConnectionPool - Oracle
* DBCPConnectionPool - MySQL
* AvroReader
* AvroRecordSetWriter

### Pull Oracle Data

Is a QueryDatabaseTable Processor with a DBCPConnectionPool Controller dependency.

### Map Schema

Is a ConvertAvroSchema Processor

### Add Hospital Identifier

Is a UpdateRecord Processor

### Try Insert into MySQL

Is a PutDatabaseRecord Processor with a DBCPConnectionPool Controller dependency.

### Update MySQL on Conflict

Is another PutDatabaseRecord Processor with a DBCPConnectionPool Controller dependency.

### Log Success

Is a LogAttribute Processor