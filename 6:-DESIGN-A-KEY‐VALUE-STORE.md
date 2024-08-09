A key-value store, also referred to as a key-value database, is a non-relational database. 
key must be unique.

## Single server key-value store
容易实现，但放不下
两个优化：
* Data Compression
* memory 中只存常用key， 剩下的存在disk
但即使如此，很快也会不够用

## Distributed key-value store
### CAP theorem
三个条件只能满足其中两个
* **Consistency**: consistency means all clients see the same data at the same time no matter which node they connect to.
* **Availability**: availability means any client which requests data gets a response even if some of the nodes are down.
* **Partition Tolerance**: a partition indicates a communication break between two nodes. Partition tolerance means the system continues to operate despite network partitions.

现在市场上的key-value store 都为CP或是AP(因为network failure不可避免，Partition tolerance必须有）

#### Data partition
Consistent Hashing







