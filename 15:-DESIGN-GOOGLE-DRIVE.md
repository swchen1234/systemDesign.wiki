## Step 1 - Understand the problem and establish design scope
提问：
* most important features?
* mobile/web app?
* supported formats?
* encrypted?
* size limit?
* DAU

### Back of the envelope estimation
* Assume the application has 50 million signed up users and 10 million DAU. 
* Users get 10 GB free space.
* Assume users upload 2 files per day. The average file size is 500 KB.
* 1:1 read to write ratio.
* Total space allocated: 50 million * 10 GB = 500 Petabyte
* QPS for upload API: 10 million * 2 uploads / 24 hours / 3600 seconds = ~ 240 
* Peak QPS = QPS * 2 = 480

## Step 2 - Propose high-level design and get buy-in
Let us start with a **single server **setup as listed below:
* A web server to upload and download files.
* A database to keep track of metadata like user data, login info, files info, etc.
* A storage system to store files. We allocate 1TB of storage space to store files.
<img googleDrive_fs>

### APIs
#### 1. Upload a file to Google Drive
Two types of uploads are supported:
• Simple upload.
• Resumable upload.

#### 2. Download a file from Google Drive
#### 3. Get file revisions
All the APIs require user authentication and use HTTPS. Secure Sockets Layer (SSL) protects data transfer between the client and backend servers.

### 扩展到多个server
* 首先想到的是sharding by userId. 
* 为了防止data loss， 用Amazon S3 来实现 same-region and cross-region replication。
* Load balancer, web servers, metadata database, file storage(Amazon S3 is used to replicate in two separate regions)
<img googleDrive_multiServer>

#### Sync conflicts
the first version that gets processed wins, and the version that gets processed later receives a conflict

#### High-level Design
<img googleDrive_design>
* **Block servers:** Block servers upload blocks to cloud storage. Block storage, referred to as block-level storage, is a technology to store data files on cloud-based environments. A file can be split into several blocks, each with a unique hash value, stored in our metadata database. Each block is treated as an independent object and stored in our storage system (S3). To reconstruct a file, blocks are joined in a particular order. 
* Cloud storage: A file is split into smaller blocks and stored in cloud storage.
* Cold storage: Cold storage is a computer system designed for storing inactive data, meaning
files are not accessed for a long time.
* Notification service: It is a publisher/subscriber system that allows data to be transferred from notification service to clients as certain events happen. In our specific case, notification service notifies relevant clients when a file is added/edited/removed elsewhere so they can pull the latest changes.
* **Offline backup queue**: If a client is offline and cannot pull the latest file changes, the offline backup queue stores the info so changes will be synced when the client is online.

## Step 3 - Design deep dive
### Block servers
Two optimizations are proposed to minimize the amount of network traffic being transmitted:
* Delta sync. When a file is modified, only modified blocks are synced instead of the whole file using a sync algorithm
* Compression. 可以极大地减少data size.

In our system, block servers do the heavy lifting work for uploading files.
<img googleDrive_blockServer>

### High consistency requirement
To achieve strong consistency, we must ensure the following:
• Data in cache replicas and the master is consistent.
• Invalidate caches on database write to ensure cache and database hold the same value.

采用relational Database, 因为 Achieving strong consistency in a relational database is easy because it maintains the ACID (Atomicity, Consistency, Isolation, Durability) properties，但对于NoSQL就不自带这个属性。

### Metadata database
<img googleDrive_metadata>

### Upload flow
<img googleDrive_upload>

### Download flow
Download flow is triggered when a file is added or edited elsewhere.
用户怎么知道呢？ two ways:
1. If client A is online while a file is changed by another client, notification service will inform client A that changes are made somewhere so it needs to pull the latest data.
2. If client A is offline while a file is changed by another client, data will be saved to the cache. When the offline client is online again, it pulls the latest changes.
<img googleDrive_download>

### Notification service
At the high-level, notification service allows data to be transferred to clients as events happen. 可以选择long polling 和 web socket. 前者更优， 因为：
* Communication for notification service is not bi-directional. The server sends information about file changes to the client, but not vice versa.
* WebSocket is suited for real-time bi-directional communication such as a chat app. For Google Drive, notifications are sent infrequently with no burst of data.

### Save storage space
省钱的三个方法：
* De-duplicate data blocks
* Adopt an intelligent data backup strategy. 两种方法：
  - Set a limit
  - Keep valuable version only
* 把不常用的数据放入cold storage.

### Failure Handling
* Load balancer failure: Load balancers usually monitor each other using a heartbeat, a periodic signal sent between load balancers. A load balancer is considered as failed if it has not sent a heartbeat for some time.
* Block server failure: If a block server fails, other servers pick up unfinished or pending jobs.
* Cloud storage failure: S3 buckets are replicated multiple times in different regions. If files are not available in one region, they can be fetched from different regions.
* API server failure: It is a stateless service. If an API server fails, the traffic is redirected to other API servers by a load balancer.
* Metadata cache failure: Metadata cache servers are replicated multiple times. If one node goes down, you can still access other nodes to fetch data. 
* Metadata DB failure.
 - Master down: If the master is down, promote one of the slaves to act as a new master and bring up a new slave node.
 - Slave down: If a slave is down, you can use another slave for read operations and bring another database server to replace the failed one.
* Notification service failure: Every online user keeps a long poll connection with the notification server. Thus, each notification server is connected with many users. If a server goes down, all the long poll connections are lost so clients must reconnect to a different server. Even though one server can keep many open connections, it cannot reconnect all the lost connections at once. Reconnecting with all the lost clients is a relatively slow process.
* Offline backup queue failure: Queues are replicated multiple times. If one queue fails, consumers of the queue may need to re-subscribe to the backup queue.

## Step 4 - Wrap up
Different design choices
* upload files directly to cloud storage from the client instead of going through block servers.
 - pros: faster
 - cons: First, the same chunking, compression, and encryption logic must be implemented on different platforms (iOS, Android, Web). It is error-prone and requires a lot of engineering effort.
 - Second, as a client can easily be hacked or manipulated, implementing encrypting logic on the client side is not ideal.
* Moving online/offline logic to a separate service.










