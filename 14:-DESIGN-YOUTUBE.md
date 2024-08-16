Youtube 因其广泛而受欢迎，利用到了大量的complex technologies.
## Step 1 - Understand the problem and establish design scope
提问：
* important features
* what kind of clients? mobile app/web/tv?
* average user usage 
* global?
* resolution
* encryption
* video size limit?
* can we leverage existing cloud infra?

### Back of the envelope estimation
* Assume the product has 5 million daily active users (DAU). 
* Users watch 5 videos per day.
* 10% of users upload 1 video per day.
* Assume the average video size is 300 MB.
* Total daily storage space needed: 5 million * 10% * 300 MB = 150TB
* CDN cost
  - CDN charge roughly $150, 000/day

## Step 2 - Propose high-level design and get buy-in
We will leverage existing cloud services, such as CDN and blob storage are the cloud services. 因为：
* Building scalable blob storage or CDN is extremely complex and costly.
* System design interviews are not about building everything from scratch

<img youtube_highlevel>

**Client**: You can watch YouTube on your computer, mobile phone, and smartTV.
**CDN**: Videos are stored in CDN. When you press play, a video is streamed from the CDN.
**API servers**: Everything else except video streaming goes through API servers. This includes feed recommendation, generating video upload URL, updating metadata database and cache, user signup, etc. 

### Video uploading flow
<img youtube_upload>
* Original storage: A blob storage system is used to store original videos. A quotation in Wikipedia regarding blob storage shows that: “A Binary Large Object (BLOB) is a collection of binary data stored as a single entity in a database management system” [6].
* Transcoding servers: Video transcoding is also called video encoding. It is the process of converting a video format to other formats (MPEG, HLS, etc), which provide the best video streams possible for different devices and bandwidth capabilities.
* Transcoded storage: It is a blob storage that stores transcoded video files.
* Completion queue: It is a message queue that stores information about video transcoding completion events.
* Completion handler: This consists of a list of workers that pull event data from the completion queue and update metadata cache and database.
* API servers： inform the client that the video is successfully uploaded and is ready for streaming.



整个uploading flow可以分为两个进程，且并列运行
#### Flow a: upload the actual video

#### Flow b: update the metadata
While a file is being uploaded to the original storage, the client in parallel sends a request to update the video metadata 
？？不懂？flow a 中不是说metadata update由completion handler完成吗？

### Video streaming flow
和download不同的是，When you watch streaming videos, your client loads a little bit of data at a time so you can watch videos immediately and continuously.
* Streaming protocol is a standardized way to control data transfer for video streaming.
* Different streaming protocols support different video encodings and playback players. 
* Videos are streamed from CDN directly. The edge server closest to you will deliver the video. Thus, there is very little latency。



