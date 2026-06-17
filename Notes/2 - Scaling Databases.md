## Scaling Databases to Millions
Now that we have an idea on what are the problems faced during creating an application for one user. We shall now move forward with Scaling Databases to Millions.
A simple architecture used to support 1 million users is given below:
![Scaling DB](../Diagrams/scaling-db.png)
The need for read replicas here is that in database, more than write operations, there are read operations that happens.
### Eventual Consistency
It is a consistency model used in distributed computing to achieve high availability. It guarantees that, if no new updates are made to a given data item, eventually all accesses to that item will return the last updated value. Essentially, it admits that data might be "out of sync" across different servers for a short period, but they will all "catch up" and agree in the end.
### Point in Time Recovery
It is a database feature that allows you to "roll back" your data to a specific, exact sound in the past. Think of it like a "**Save Game**" feature in a video game or "**Undo**" for an entire database. If a developer accidentally runs a command that deletes all use accounts at 10:05:12 AM, PITR allows the administrator to restore the database to exactly 10:05:11 AM - just one second before the disaster struck. (Comparitively, it is expensive)

---
## Split Brain Problem
Consider the following example. 
![Split Brain1](../Diagrams/split-brain1.png)
We have a server of PhonePe and it has 2 databases. One of them is in Mumbai and the other being in Hyderabad. Both of them are connected and pinging to each other. The database in Hyderabad is our read database as it reads the data that is getting stored in Mumbai. The db in Mumbai is **leader**. Say, for some reason now the **leader** in Mumbai is unavailable, will the database in Hyderabad be available to become the write database ? Yes, all the requests now will be sent to the database in Hyderabad and this will be now our write database.
![Split Brain2](../Diagrams/split-brain2.png)
Consider a real world example. Both of the databases are active, the leader is Mumbai and Hyderabad keeps on pinging the leader to check the status. Now, due to some reason, the connection between the **Mumbai** and **Hyderabad** servers gets cut off. Since the Hyderabad server didn't get any ping from leader, it would say that "I am the leader now", whereas the Mumbai server did not go down, right ? Now say, there is a payment done by me of Rs 400, which is stored in Mumbai DB, then again a payment of 1600 which again gets stored in Mumbai DB. Now say, somehow the connection is restored and the connection is now gone to Hyderabad DB, can we say there is no transaction done on Hyderabad ? Yes. So, in this case when fixing the db manually, which of the transaction will we say is right ? This is a very classic problem faced by companies in finance, this is called **The Split Brain Problem**. 

Banks usually use **Single Region Critical Write - Single Write Replica**
### How to Solve it ?
#### Quorom / Majority Voting
- **Rule**: The most common way to prevent it is to use an **odd number of nodes**(databases here) and a **Quorum** rule. A node can be a lder if it can talk to more than half of the cluser (N/2 + 1).
- **The Math**: If you have 3 nodes, and a network split happens, one side will have 2 nodes and the other will have 1 node.
- **The Outcome**: The side with 2 nodes stays active. The 1 lone node realises it does not have a majority and **shuts itself down** to prevent inconsistent writes.
![Quorum](../Diagrams/quorom1.png)

#### Fencing Token
##### Step 1: Initial Request and Lock Acquisition
Our sequence begins in a healthy system. A client needs to perform an operation, so it first contacts a Lock Service (like ZooKeeper). The Lock Service acts as a single source of truth who "owns" the resource. 
The client requests a lock, and the ZooKeeper, seeing no other owners, grants it. **Critically, when the lock is granted, the ZooKeeper also issues the client a Fencing Token**. This token is a simple, monotonically increasing number. In our story, it is Token #1.
![Fencing Step1](../Diagrams/Fencing-step1.png)
##### Step 2: The Successful Write and a New Token
The Client (now the Lock Holder) approaches the Database Server. It presents its operation along with its valid Fencing Token (#1).
The DB server has been initialised to accept only valid, increasing tokens. It checks the token number, since #1 is valid, DB records that "Token #1" is *currently active*, highest token. The DB performs write and smiles. 
While this is happening, we see a second Client Request. It requests the lock from ZooKeeper. It seeing that previous lease might have been expired or been released, grants the lock to new client and generates **new, higher token: Fencing Token #2**. 
![Fencing Step 2](../Diagrams/Fencing-step2.png)
##### Step 3: The Conflict - A Zombie Server Appears
The situation now turns critical. The original node which successfully used Token #1, has experienced a long pause (eg. a garbage collection stop or temporary network disruption). It still *believes* it holds the lock. 
Crucially, the DB still remembers 'Token #1' as last valid token it processed. The actual Lock Service (ZooKeeper) in background now recognizes **Token #2** as the only legitimate active lease. It is "Fencing Out" token #1.
The Zombie Client, obvious to this, is seen connecting to its rubber hose cable to Database, preparing to make a write.
![Fencing Step 3](../Diagrams/Fencing-step3.png)
##### Step 4: The Rejection - Fencing Complete
This is the climax of fencing token pattern. The Zombie Client attempts to write operation, presenting its stale 'Fencing Token #1'.
The DB server - which is now highly focused and alert - rejects the write. It points to definitive sign on its surface: **HIGHEST TOKEN SEEN: #2**. 
The DB compares the incoming #1 with the #2 it has already processed. It strictly enforces the rule: *Any token less than the highest token MUST be rejected.*
A large, mechanical boxing glove rejects the Zombie's token, accompanied by a loud, graphic **"REJECTED! STALE TOKEN"** effect. The Zombie looks shocked. The system is protected because the Database, acting as a "fenced" resource, used the token system to identify the zombie and maintain data integrity. The Lock Service is seen observing from the distance, confirming the operation of the fence.
![Fencing Step 4](../Diagrams/Fening-step4.png)
![Fencing Lock](../Diagrams/Fencing-lock.png)
#### 🔐 The Core Problem (What the Image Shows)
In the diagram:
1. **Client 1** gets a lock (lease-based lock).
2. Client 1 enters a **stop-the-world GC pause** (or network stall).
3. During the pause:
    - The lease **expires**
    - The lock service gives the lock to **Client 2**
4. Client 2 writes data successfully.
5. Client 1 wakes up (still thinks it owns the lock) and writes to storage.
6. 💥 Data corruption / inconsistency happens.
This is called the **“expired lease + delayed client” problem**.
Even though the lock expired, Client 1 doesn’t know that yet.

---
## Sharding (Data-layer Scaling)
Sharding is a system design pattern used to **horizontally partition** a database. Instead of putting all your data on one massive server, you break it into smaller, manageable chunks called "shards" and spread them across multiple, small servers. 
#### The Problem
In this image, we see a single, cheerful (though perhaps naive) **"System Server"** character. It is connected to one giant, single database instance, labeled **"Central DB (Single Instance)."** This database holds _all_ the data records (User A through Z).
![Sharding](../Diagrams/Sharding.png)
The image illustrates what happens when the load increases. Multiple **"Client Request"** characters (similar to the ones we've used before, now acting as "writes") are rapidly approaching the Central DB. They are overloading the system's ability to process votes or writes concurrently. The single Central DB has only a few input connections and is visibly under strain, with a "BUFFER OVERFLOW!" warning.
This configuration works initially, but as the dataset grows and the number of concurrent "Voters" increases, the single server and single database become a massive performance bottleneck.
#### Transformation
![Horizontal Partition](../Diagrams/Horizontal-partition.png)
Sharding isn't just about dividing the database; it's about horizontally partitioning the data across smaller, distinct nodes. This partitioning often relies on a **sharding key**—in this case, the _first letter_ of the user's name.
The transformation is drastic. In this 1930s-style illustration, the singular, overloaded platform and central database from image_7.png are being _physically separated_ (pushed apart) into four distinct, independent, smaller server instances.
- Each server (or "Voting Node," to maintain consistency with our vintage imagery) now manages a specific _range_ of the data: Node 1 (Users A-E), Node 2 (F-L), etc.
- These servers are no longer a "UNSHARDED MONOLITH." Instead, they are defined by their boundaries.
- Notice how the characters handling the "voter records" (labeled A through Z) are being routed toward their assigned servers based on the letter ranges.
#### Concept of Sharding Key and Router
![Sharding Key](../Diagrams/ShardingKey.png)
The final illustration shows how this complex, distributed system functions from the user's perspective. It highlights the crucial role of the **sharding key** (the value that determines where data goes) and the **router** (the traffic director).
This image shows the completed transformation, built directly on the outcome of the partitioning process.
- **The Voting Nodes** (originally from image_7.png, but now scaled down and repeated four times) represent the independent shards.
- The system is now clearly indexed: **Shard 1 (A-E), Shard 2 (F-L), Shard 3 (M-R), Shard 4 (S-Z).**
- Crucially, a large, cheerful **System Server** character (also consistent with image_7.png, but now looking very organized) has a new job: it acts as the **"SHARDING KEY ROUTER."**
When a voter approaches the server (e.g., User "ALICE," Key "A"), the Router checks its configuration. It sees the rule "A goes to Shard 1" and points Alice directly toward the specific Voting Node (Shard 1). The same process happens for "BOB" (also Shard 1), "FRANK" (Shard 2), and "ZACHARIAH" (Shard 4).

---
> ASG => Auto Scaling Group => It is like an army of robots that are deployed at any time and work 24x7 to keep an eye on health and functionality of servers.

---
## Resharding
It is the process of redistributing data across a database or data stream to balance the load, increase capacity or change how data is partitioned.

---
## Consistent Hashing
It is a fundamental concept in distributed systems that solves a complex problem: how to efficiently distribute data across a cluster of serves(nodes) so that when a server is added or removed, the amount of data that needs to move is minimized. Before we look at whole system, we must understand the core component: **The Hash Function**.
### Hash Function
![Hash Function](../Diagrams/HashFunction.png)
A hash function is essentially an efficient "deterministic sorter". The function here is represented as a **WareHouse Machine**. Its job is to take complex, uneven inputs and map them to a simple, predictable *numeric* output within a fixed range.
Here:
1. **Input**: A diverse pile of delivery items (BOOK, TOY, VASE, etc)
2. **Processing**: Machine processes each item. It computes a hash.
3. **Output**: The machine converts that complex data into a _single, repeatable number._ It doesn't matter how big or weird the input is; the machine always assigns it a consistent "Warehouse Bin Number."
### Basic Hash Ring
Now that we have a Hash Function that can assign a single coordinate (a bin number) to _any_ input, we can build the actual **Consistent Hash Ring.** This ring represents the entire coordinate space (Bins #0 to #100, which we established in step one).
![Hash Ring](../Diagrams/HashRing.png)
Now that we have a Hash Function that can assign a single coordinate (a bin number) to _any_ input, we can build the actual **Consistent Hash Ring.** This ring represents the entire coordinate space (Bins #0 to #100, which we established in step one).

Consistent hashing works by applying the _same_ function to the servers (nodes) that hold the data. This image illustrates:
1. **The Ring:** A large, central circular structure, representing our potential storage space.
2. **Hashing the Servers:** We take four **Storage Trucks** (Server Red, Blue, Green, Yellow), give them pie-cut eyes and rubber hose limbs. We calculate _their_ unique coordinate (their IP address, perhaps). This tells us exactly where they "sit" on the ring. Server Red might hash to Bin #15; Server Blue hashes to Bin #40, and so on.
3. **Mapping Data:** We now take the data from step one. We know the **BOOK** (Bin #10) and the **FRAGILE VASE** (Bin #72) have coordinates on the ring.
4. **The Routing Rule:** We apply a single rule: **A data item is stored by the _first_ truck it encounters when moving clockwise.**
    - The **BOOK** (at Bin #10) goes clockwise and is picked up by **Server Red** (at Bin #15).
    - The **FRAGILE VASE** (at Bin #72) goes clockwise and is picked up by **Server Yellow** (at Bin #90).
Now what if we add one more server, there would be data movement required. What we do is, we find out the data with the hash function between the current server and the server placed before it and then move all the data which has the hash function in between those 2 servers.

### Virtual Nodes
![Virtual Nodes](../Diagrams/VirtualNodes.png)
What happens if one delivery section of the warehouse is _much_ busier than the others? This image shows the "UNEVEN DISTRIBUTION" (HOT SPOT) problem.
The previous image had perfect spacing, which is rare. The ring here is highly imbalanced. The section managed by Server Red (now labeled **(OLD-IMBALANCED)**) is struggling with only one tiny package. But the section that falls to Server Green is massive and overloaded; it has a huge pile of data items (the 'BOOK,' 'VASE,' 'TOY'). This is a performance bottleneck.
The solution is **Virtual Nodes (or 'REPLICAS')**. Instead of placing just _one_ Storage Truck Red on the ring, we place _many_ replicas: **Red 1, Red 2, Red 3, Red 4,** and **Red 5.** We do this for _all_ servers. We map _five times_ as many coordinate points per server. This ensures that even with massive data variety, each truck has a wide, balanced footprint around the entire ring, ensuring no single server gets overloaded. The hot spots vanish, and Server Red is smiling again, holding its balanced load.

---
## Celebrity Problem
Celebrity Problem is a classic challenge that happens in large distributed systems when one key (the "celebrity") becomes wildly popular, attracting an overwhelming number of requests. Think of a viral tweet, a product launch, or a breaking news story. In standard distribution, this "hot key" can crush the single server responsible for it, even if the rest of the cluster is idle. Consistent hashing provides an elegant way to solve this.
### Problem:
- **The Characters:** A chaotic **Baker** (wild white mustache, flour-covered apron) is trying to "upvote" a pastry. Behind her, a massive, **Panic-Stricken Mob** (human characters) is screaming for the same "celebrity" key (represented by a **FLASHING LIGHTING BOLT** with a crown).
- **The System (Before Consistent Hashing):** The system has four physical servers, represented by wacky **Storage-Trolleys** (whimsical mechanical-human hybrid characters with funny, pie-cut eyes and wobbly rubber-hose limbs).
- **The Conflict:** The incoming flow of human requests (A, B, C, D...) is hitting an initial _simple_ partitioner. The key for the "celebrity" lightning bolt maps _directly_ to Server C (the Red Trolley).
- **The Crush:** While Servers A, B, and D are relaxing and sipping tea, Server C is absolutely buried under a crushing mountain of upvotes for the lightning bolt. The poor Red Trolley character is flattened, screaming for help as its springs explode. _This_ is the hot key problem. Consistent hashing will prevent this imbalanced catastrophe.
![Celeb 1](../Diagrams/Celeb1.png)
### Transformation - Using Consistent Hashing and Replicas
![Celeb2](../Diagrams/Celeb2.png)
Consistent hashing allows us to distribute requests evenly by mapping _both_ data and server capacity onto the _same_ coordinate system (a mathematical ring).
- **Hashing the System:** We take the four physical Storage-Trolleys (Servers A, B, C, D) and assign them multiple **Virtual Replicas** (funny mechanical-hybrid characters: Server Red 1, Red 2, Green 1, Green 2, Blue 1...). These are just positions on the ring that all point back to the original trolley. 
- **The Data:** When a human request arrives (e.g., from our confused baker), its hash coordinate is computed. A request for 'USER A' always maps to the same spot on the ring. The rule: go **clockwise** and be stored by the _first_ replica encountered.
- **A New Flow:** Notice the drastic difference in flow! The human requests (A, B, C, F...) are now moving through the system to their correct, distributed storage locations. The load is balanced.
- **The Hot Key Solution (Crucial Step):** While _most_ keys are distributed, the "celebrity" key (that FLASHING LIGHTNING BOLT) is special. The system detects it and **explicitly distributes it** as replicas (celebrity bolt 1, bolt 2, bolt 3, bolt 4). These are spread across _different_ server points.
- **The Uncrushed Server:** Now, look at Server C (the Red Trolley character). It is no longer crushed. It is smiling and happily holding only _one_ of the lightning bolt replicas (bolt 2). Consistent hashing with replicas has saved the system from collapse by distributing the celebrity.

_This_ is how consistent hashing solves the hot key problem: it uses mathematical coordinates and server replicas to ensure that _any_ key, even the most popular one, can be distributed evenly across the entire cluster, preventing a single point of failure.

---
