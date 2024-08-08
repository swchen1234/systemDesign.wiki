## A 4-step process for effective system design interview
### Time Allocation
* Step 1 Understand the problem and establish design scope: 3 - 10 minutes 
* Step 2 Propose high-level design and get buy-in: 10 - 15 minutes
* Step 3 Design deep dive: 10 - 25 minutes
* Step 4 Wrap: 3 - 5 minutes

### Step 1 - Understand the problem and establish design scope
慢回答，多提问， 立假设
常见提问问题：
* What specific features are we going to build? • How many users does the product have?
* How fast does the company anticipate to scale up? What are the anticipated scales in 3 months, 6 months, and a year?
* What is the company’s technology stack? What existing services you might leverage to simplify the design?

### Step 2 - Propose high-level design and get buy-in
* high-level设计，问反馈
* 画画 Draw box diagrams with key components on the whiteboard or paper. This might include clients (mobile/web), APIs, web servers, data stores, cache, CDN, message queue, etc.
* 计算 Do back-of-the-envelope calculations。

### Step 3 - Design deep dive
* Agreed on the overall goals and feature scope
* Sketched out a high-level blueprint for the overall design
* Obtained feedback from your interviewer on the high-level design
* Had some initial ideas about areas to focus on in deep dive based on her feedback

### Step 4 - Wrap up
* identify the system bottlenecks and discuss potential improvements.
* Error cases (server failure, network loss, etc.)
* Operation issues（eg. How do you monitor metrics and error logs? How to roll out the system?）
* Scale Curve(eg. what changes do you need to make to support 10 million users?)


## Do's and Don'ts
#### Dos
* • Always ask for clarification. Do not assume your assumption is correct. • Understand the requirements of the problem.
* • There is neither the right answer nor the best answer. A solution designed to solve the problems of a young startup is different from that of an established company with millions of users. Make sure you understand the requirements.
* • Let the interviewer know what you are thinking. Communicate with your interview. • Suggest multiple approaches if possible.
* • Once you agree with your interviewer on the blueprint, go into details on each component. Design the most critical components first.
* • Bounce ideas off the interviewer. A good interviewer works with you as a teammate. • Never give up.
#### Don’ts
* • Don't be unprepared for typical interview questions.
* • Don’t jump into a solution without clarifying the requirements and assumptions.
* • Don’t go into too much detail on a single component in the beginning. Give the high- level design first then drills down.
* • If you get stuck, don't hesitate to ask for hints. • Again, communicate. Don't think in silence.
* • Don’t think your interview is done once you give the design. You are not done until your interviewer says you are done. Ask for feedback early and often.
