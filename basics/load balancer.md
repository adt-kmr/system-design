## Load Balancer

- Many clients want to interact with the same server.
- Make many servers to reduce the load and make all clients happy.
- If a new client joins, how do we decide; which server the client will go to?
- Load Balancer decides that.

#### Load Balancer

- It knows all the information
- It will allot the client to the server which has the least number of requests.
- Makes sure all the servers are balancer
- Round robin scheduling


### Weighted Round Robin Scheduling

- Efficient servers get multiple clients.
- What if some client is heavy and takes more time on a server.
- There are certain clients who are always connected to the same server.

### Advantages 

- Traffic is distributed and processes in parallel
- Your design becomes easy to scale up.
- High availability.
  
### Disadvantages 

- A load balancer can get very complex and not easy to setup
- It itself becomes a single point of failure. 
- If load balancer is compromised, system can go down.
