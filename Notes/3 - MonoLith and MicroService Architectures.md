## Monolith and Microservice Architectures
We will take the example of **Twitter** to understand the architecture of **Monolith** & **Microservice**.
## Monolith
Taking twitter as an example, say we are in the initial team of building twitter. At an initial stage, we want to build the following features:
- Authentication (Login / Signup)
- Profile/User Setup
- Feed (Tweet Post / Recommendation Section)
- Likes / Comments
- Chat (DMs)
- Follow and Unfollow
- Spaces
Obviously for building this kind of application we will be using **Horizontal Scaling** as we do not need any downtime.
Let's answer one question here, would there be more signup requests or tweet requests ?

Considering a Pure System here:
> Auth Code = 10 %
> Tweets = 90 %

![Monolith](../Diagrams/Monolith.png)
In the beginning, Twitter was a **Monolith**. This means the entire application - the code for posting a tweet, following a user, and sending notifications - lived in one single "bucket" of code. In simple terms, all the code base is under a single repo. Consider on a single day, there are a lot of tweets happening on Twitter, this would cause issues to people while signing up as the entire codebase is on a single repo. Imagine you're a chef in a tiny kitchen. You're making toast, eggs, and coffee all on one single burner. If the toaster catches fire, the whole kitchen closes. For Twitter, if the "**Search**" feature was slow and crashed, it would often take down the "**Post Tweet**" feature too, because they shared the same memory and power.
This led to the infamous **Fail Whale** - an error page users saw constantly because the monolithic app couldn't scale to handle millions of people tweeting at once.
Consider an example, an intern was hired who introduced a critical bug in the "**Post Tweet**" feature. Now, if they have to debug it, since it is under a single repo, the user will have to update the code, re-compile and re-deploy the entire monolithic application, temporarily shutting down timeline, notifications and everything else during the update. Now this will result in a downtime. This becomes an hinderance as for every small feature level update, the system will have to go down temporarily everytime. 

At the early stage the advantages of Monolith are:
- Easy to maintain
- Single Deployment
- Cheaper
whereas when scaling, it comes with a few disadvantage:
- Codebase is Large
- Does not support Feature Level Scaling
Say, now the team expands and more interns are hired. Assigning specific modules to each intern will make them get the access to entire codebase, which is unneccessary. 
## MicroService
Let us now start breaking down each of the modules. We will now breakdown all the modules into separate codebases like this:
![Microservice1](../Diagrams/MicroService1.png)
Now the best thing here would be that interns who are assigned to work on Authentication Service would just be given the access to Auth Service repo. 
![Microservice2](../Diagrams/MicroService2.png)
Now under each of the service, we will have a load balancer of its own. Each of the load balancer would be hosted on a given url like this:
![Microservice3](../Diagrams/MicroService3.png)
When we talk about scaling here, it would become very difficult and not a good approach to map all the load balancer's address to a unique URL. Say we have 30 different service, it would be difficult to create 30 different domains for all the services. This would result in an increasing cost for all the services as for every service we would need a load balancer which itself is costly. 
#### API Gateway
The solution for the above problem would be to have a single domain `twitter.com` and have suburls to it. Meaning if there is a request to `/auth/*` it will automatically call the `auth.twitter.com` domain, if it is anything related to `/tweet/*` it will call the `tweet.twitter.com`. It would look something like this:
![API Gateway](../Diagrams/apigateway.png)
This will now act as a connecting point to multiple micro-services. All the public users will now connect to the API Gateway It helps to setup rules which helps to route to specific path of APIs for MicroService Architectures.The best thing here is that we can even have **different databases** for different services. Basically, decision making would become faster. This will allow microservice to interact with each other.
![MicroService](../Diagrams/microservice.png)
Notice in this image that:
- The **"Mobile Client"** only has **one** arrow pointing into the **API Gateway**.
- The API Gateway then acts as a central hub, sending separate, internal arrows to the distinct, colored service boxes (Tweet Service, Timeline Service, and User Profile Service) on the right.
- This setup contrasts sharply with the Monolith in image_0.png, where all these functions were crammed into one single block.

Recently Twitter launched something called Grok which is their AI Model. Now to use Grok, we must be logged in, right ? Can we use our authentication microservice there ? Absolutely Yes. This is where reusability comes into picture. So it is better to use the OIDC protocol whenever trying to communicate with authentication service.
### OIDC and OAuth2.0
![OIDC](../Diagrams/oidc.png)
Ever seen the above image whenever you click on any website that says "**Sign In With Google**" ? **Google** created a *microservice* which would allow users to login to any application.
![Google OIDC Arch](../Diagrams/GoogleOIDCArch.png)
This is something called **OAuth2.0** which is an **Authorization Framework**. It is about *delegation*. It lets one application access data held by another application on *behalf of a user*, without ever knowing that user's password. **OIDC (OpenID Connect)** is an **Authentication Layer** built on top of OAuth2.0. It uses OAuth2.0 machinery to allow one application to verify the identity of a user. 
#### How this Communication Takes Place in Microservices ?
![OIDC OAuth2 Flow](../Diagrams/oidc-oauth2-flow.png)
Let's break down how this works end-to-end, using Twitter and the analogy of a high-security office building.
##### 1. The Key Terms (The Cast of Characters)
1. **The Resource Owner:** This is **You**. You own your tweets, your follower list, and your profile data.
2. **The Client Application:** This is the **Twitter Mobile App** on your phone. It wants to access your data.
3. **The Authorization Server (or Identity Provider - IDP):** This is a specialized, secure service (Twitter's internal "Account Service"). It is the trusted source of truth for user accounts and passwords.
4. **The Resource Server(s):** These are the individual microservices (The **"Tweet Service," "Follow Service"**), which actually hold the data. They are in the building.
##### 2. The Step-by-Step Flow (The "Building Pass" Analogy)
Imagine a visitor (the Client App) needs to get into the building to do work on behalf of an executive (the Resource Owner/You). The Building's API Gateway acts as the secure turnstile.

**Authentication (OIDC):**
1. **The visitor arrives:** The Client App shows up at the door and says, "I'm working for the executive, but I don't know who _I am_ yet, and I don't know _if I can be trusted_."
2. **Redirect:** The Gateway turnstile sends the visitor to the **Reception Desk (the Authorization Server)**. "You need to prove your identity there first," it says.
3. **Login:** The reception desk asks, "Which executive are you working for?" You (the Resource Owner) physically show up and enter your password. **This is Authentication.**
4. **Identity Verification:** The desk confirms the login is correct and issues the visitor a specialized **ID Badge (the ID Token, an OIDC concept)**. This badge says: "This visitor is verified by 'Reception'. It is acting for 'User X' (e.g., '@elonmusk')." **Authentication is complete.**

**Authorization (OAuth2.0):**
5. **Setting Permissions (The "Scope"):** The desk then asks you (the Resource Owner), "Okay, you've authenticated, but what exactly can this visitor do on your behalf?" You grant specific **Permissions (Scopes)**, such as: "The visitor can READ your timeline," and "They can POST new tweets."
6. **The Main Pass (The Access Token):** The desk then takes the permissions and the ID data and generates a single, complex **Access Token (a OAuth2.0 concept)**. Think of this as a digital **Building Pass**.
    - This pass is usually a **JWT (JSON Web Token)**. It’s an encoded, signed string that holds crucial claims inside it:
        - **`sub` (Subject):** Who is this for? ("User X")
        - **`scope`:** What can they do? ("timeline:read," "tweet:post")
        - **`exp` (Expiry):** How long is it valid? (Valid for 1 hour).
    - **Crucially, this pass is CRYPTOGRAPHICALLY SIGNED** by the Authorization Server (the Reception Desk). The services inside the building can trust it without asking the desk "is this pass real?"
##### 3. Accessing the Microservices (Inside the Building)
7. **Back to the Turnstile:** The visitor (the Client App) goes back to the turnstile (the API Gateway) and presents the Access Token (the Building Pass).
8. **Gateway Check:** The Gateway turnstile has a special "key" (a public key) that lets it verify the pass's signature. It doesn't need to ask the desk! It confirms: "Yep, this pass is real, it's signed by Reception, and it hasn't expired."
9. **Gateway Routing:** The visitor says, "I want to access 'User X's timeline'." The Gateway reads the `scope` and `sub` claims on the pass and confirms, "You have the 'timeline:read' scope for 'User X'. Correct." The Gateway then opens and **Routes** the request to the **Timeline Microservice**.

**Inside the Inner Web (Service-to-Service):**
10. **Internal Verification:** The Timeline Service **does not** need to re-verify the user's password. It just reads the access token (the pass) that was passed along with the request. "Ah, the Gateway sent this request, and it includes a token showing authorization for User X for scope 'timeline:read'. I can fulfill this request." It pulls the data and sends it back.

Concept of Queues is used for sending synchronous processes.

---
## Case Study Amazon Prime Video (2023)
https://www.linkedin.com/pulse/amazon-prime-moved-from-microservices-monolith-except-nithin-j/

---
## Building a Video Solution
The problem statement would be given as **Build Youtube, Build Vimeo,etc**. Always remember, for any problem statement, it is very important to **ask questions related only to the problem statement**. Ask very wisely 4-5 questions. For example, for this you should ask questions like:
- What format of videos shall it support ?
- What is the average duration of the videos ?
- What is the size of the videos uploaded ?
- Number of daily uploads
- Are we supporting multiple formats ?

---

![Youtube Architecture](../Diagrams/youtube-architecture.png)
For making it more scalable, we can have Queues for Video Transcoding Service
![Video Transcoding](../Diagrams/video-transcoding.png)