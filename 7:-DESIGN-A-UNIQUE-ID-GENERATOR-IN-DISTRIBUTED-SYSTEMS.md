在传统database 中，用auto_increment即可解决。但在 a distributed environment中，因为 a single database server is not large enough and generating unique IDs across multiple databases with minimal delay is challenging.

## Step 1 - Understand the problem and establish design scope
可以问的问题：
* character of unique IDs
* does it increment by 1?
* only numerical values?
* ID length requirement
* scale of the system

## Step 2 - Propose high-level design and get buy-in
常见方法：
### Multi-master replication

### Universally unique identifier (UUID) 
### Ticket server
### Twitter snowflake approach


