## System Design is a thought process
Before moving forward and understanding in detail about system design, we must understand that system design has nothing to do with Coding and stuff. It is a thought process that developers have to efficiently scale a system and make it available at each and every point of time. Before ever starting to code any given problem statement, it is very important to design the system so as to get a better idea on the architectural level on what we are building.

---
## Basics of Networking
Let us start understanding the basics of networking with understanding concepts like:
- Client Server Architecture
- IP Address
- Domain
- DNS Resolution
### Client Server Architecture
![Client Server Architecture](../Diagrams/client-server.png)
The client server architecture is one of the most important concepts to understand before moving forward with anything on system design or even for your development journey. Here, there exists a **client** which sends request for the data from the **server** and the **server** processes the data and if available, sends the response to client via **protocols** like **HTTP/HTTPS**. The sever centralizes data management, complex processing and storage.
### IP Address
An IP Address (**Internet Protocol Address**) is a unique numerical label assigned to each device connected to a computer network that uses the Internet Protocol for communication. It serves 2 main purposes:
1. Identifying a device on the network
2. Locating the device to enable communication with other devices over a network like the Internet.
### Domain and DNS Resolution
**Domains** are basically name given to IP Addresses to make it publicly accessible by other people. The DNS (**Domain Name System**) is a hierarchical and distributed naming system that translates human-readable domain names to IP addresses, enabling users to access websites easily. The DNS:
1. Converts domain names to IP addresses
2. Eliminates need to remember numerical IP addresses.
3. Works using a hierarchical structure of servers
4. Supports caching to improve speed and reduce network traffic.

---
## Designing a system for 1 user
A common misconception among the developers is that we design system when it comes to handling large number of users whereas we need to start designing a system right from 1 user.
### Vertical Scaling
Say we are creating just a basic project for a todo list. Now, a given user has created 10 todos. That's good, our system works perfectly fine. With the current system, say we are using a server with a ram of 1GB and each of todo created by user is of 1MB. Based on this the current space occupied by the server is 10MB. 
Now consider the following case: 
![Vertical Scaling](../Diagrams/vertical-scaling.png)
Say now the user-base is increasing and there are more users, each of them have created 10 todos each. In this case, after a certain point of time, the total server capacity would have to  increased as the server would not be able to handle that data due to the limited ram. So what do we do every time the server reaches its limit, increase the ram every time ? This would result in increasing our monthly bills on the server (and mind you increasing the ram is not an easy task). Understand that System Design is always about TradeOffs (Pros and Cons). Here:
- We trade of money for adding more hardware (increasing the cost per month for ram).
- We trade of time and availability for upgrading the ram, since upgrading the ram would take time and till the time RAM is upgraded, the system would go down.
This process is called **Vertical Scaling**. It is adding more resources (CPU, RAM or storage) to a single server. Another word for **Vertical Scaling** is **Scaling Up**. Now in the given example, there would be a **Single Point of Failure** meaning there is only 1 point due to which the system fails i.e. the server is getting loaded up.

Let us design another system. I have 2 servers, one is the main and another is a backup server. 
![Backup Server](../Diagrams/backup-server.png)
Now, say instead of updating the RAM, we are redirecting users to the backup server if the main server stops working, but what about the data ? Here we are trading the availability and consistency of data across the servers. This is where **CAP Theorem (Consistency, Availability, Partition Tolerance)** comes into picture which says that at a given point of time, only either of the 2 would exist.
### Stateful Servers
The servers which stores the data/manages the state are called **stateful servers**. Because it has a state, there is something stored in the memory. Scaling stateful server is very difficult. Here, we **vertically scale** it results in single point of failure, down-time, which would result in the state of the server to get clear in case of down-time. Websocket is stateful server which says scaling websockets is hard. Here, consistency breaks.
### Stateless Servers
For scalable servers, it should be a stateless stateless server as there we do not have to manage the state for the server.
### Horizontal Scaling
Horizontal scaling is adding multiple servers. Another word for it are **Auto Scaling, Scaling Out**
![Horizontal Scaling](../Diagrams/horizontal-scaling.png)
---

## Load Balancer 
Load balancer is a device, software or cloud service that distributes incoming traffic across multiple servers to ensure high availability, reliability, and optimal performance. It is also like a Proxy (redirector to all the incoming requests). There are less chances of load balancer to fail as it is just a service that is distributing traffics, there is no CPU intensive tasks performed here.
![Load Balancer](../Diagrams/load-balancer.png)

---

## Case Study for Interview (Thundering Herd Problem) 
![Thundering Herd](../Diagrams/thundering-herd.png)

---
#### To get a better idea on the case study, read the blogs given below:

<div style="border: 1px solid #e2e8f0; border-radius: 8px; padding: 16px; max-width: 450px; background-color: #ffffff; font-family: sans-serif;">
  <strong style="display: block; font-size: 16px; margin-bottom: 8px; color: #111827;">
    The Thundering Herd Problem
  </strong>
  <a href="https://open.substack.com/pub/adityatrivedi17/p/the-thundering-herd-problem-explained?r=3haoud&utm_campaign=post-expanded-share&utm_medium=web" 
     target="_blank" 
     style="display: inline-block; background-color: #ff6000; color: white; padding: 8px 16px; text-decoration: none; border-radius: 4px; font-weight: 500; font-size: 14px;">
     Read on Substack
  </a>
</div>


<div style="border: 1px solid #e2e8f0; border-radius: 8px; padding: 16px; max-width: 450px; background-color: #ffffff; font-family: sans-serif;">
  <strong style="display: block; font-size: 16px; margin-bottom: 8px; color: #111827;">
    Caching Strategies in Distributed Systems
  </strong>
  <a href="https://open.substack.com/pub/adityatrivedi17/p/cache-strategies-in-distributed-systems?r=3haoud&utm_campaign=post-expanded-share&utm_medium=web" 
     target="_blank" 
     style="display: inline-block; background-color: #ff6000; color: white; padding: 8px 16px; text-decoration: none; border-radius: 4px; font-weight: 500; font-size: 14px;">
     Read on Substack
  </a>
</div>
