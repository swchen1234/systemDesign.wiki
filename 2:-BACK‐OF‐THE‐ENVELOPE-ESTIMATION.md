In a system design interview, sometimes you are asked to estimate system capacity or performance requirements using a back-of-the-envelope estimation. The following concepts should be well understood: power of two [2], latency numbers every programmer should know, and availability numbers.

## Power of two
<img src="https://github.com/swchen1234/systemDesign/blob/main/power2.png">
where $power=n$ means $power=2^{n}$

## latency numbers 

<img src="https://github.com/swchen1234/systemDesign/blob/main/latency.png">
<img src="https://github.com/swchen1234/systemDesign/blob/main/latency_illustrated.png">

观察
* Memory is fast but the disk is slow. 
* Avoid disk seeks if possible.
* Simple compression algorithms are fast.
* Compress data before sending it over the internet if possible.
* Data centers are usually in different regions, and it takes time to send data between them.

## availability numbers
High availability 代表系统能够持续运作的能力，100%代表该系统has 0 downtown.大多数系统在99-100%之间。
* A service level agreement (SLA) is a commonly used term for service providers. This is an agreement between you (the service provider) and your customer, and this agreement formally defines the level of uptime your service will deliver. 
* Cloud providers Amazon [4], Google [5] and Microsoft [6] set their SLAs at 99.9% or above
<img src="https://github.com/swchen1234/systemDesign/blob/main/availableNumber.png">



