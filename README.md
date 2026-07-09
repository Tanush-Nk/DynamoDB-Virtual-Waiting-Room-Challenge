# DynamoDB Virtual Waiting Room Challenge

## AWS DynamoDB Data Modelling Challenge #1
### The Virtual Waiting Room – Fairly Queuing 1 Million Fans Under Extreme Load


## Overview

This project designs a DynamoDB-powered virtual waiting room capable of handling millions of fans during high traffic ticket events.

The main goals are:

- Fair queue ordering
- Handle extreme concurrent traffic
- Prevent queue manipulation
- Provide real-time queue updates
- Protect backend ticketing systems from overload


---

# DynamoDB Table Design

## Table Name

VirtualWaitingRoom


## Primary Key

Partition Key (PK):

QUEUE#BatchID


Sort Key (SK):

POSITION#QueuePosition


---

## Attributes

| Attribute | Purpose |
|----------|---------|
| fanId | Unique identifier for each fan |
| queuePosition | Assigned waiting position |
| entryTimestamp | Time user joined waiting room |
| eligibilityStatus | WAITING / ELIGIBLE / PURCHASED |
| batchId | User assigned batch |
| estimatedWaitTime | Approximate waiting time |


---

# Queue Assignment Strategy

When millions of fans join:

1. The system records each user's arrival timestamp.

2. Queue positions are generated securely on the server side.

3. Users arriving at nearly the same time are handled using timestamp ordering with randomized tie breakers.

4. The assigned queue position cannot be modified by users.


This ensures fairness and prevents queue position cheating.


---

# Handling Extreme Load

To support millions of concurrent users:

- DynamoDB partition sharding is used.
- Traffic is distributed across multiple queue partitions.
- Hot partitions are avoided.

Example:

QUEUE#01

QUEUE#02

QUEUE#03


Each shard processes part of the traffic independently.


---

# Batch Promotion Strategy

Users move through these stages:

WAITING

⬇

ELIGIBLE_TO_BUY

⬇

PURCHASE_COMPLETED


The system promotes users based on available purchasing capacity.

Example:

If the ticket system supports 10,000 users:

Batch 1 → Users 1 - 10,000

Batch 2 → Users 10,001 - 20,000


This prevents sudden traffic spikes.


---

# Fan Status Query Design

Fans can check:

- Current queue position
- Estimated waiting time
- Purchase eligibility status


Query pattern:

PK = QUEUE#BatchID

SK = POSITION#QueueNumber


DynamoDB provides low latency reads even with millions of users.


---

# Benefits

✔ High scalability

✔ Fair ordering

✔ Fast user lookup

✔ Prevents queue jumping

✔ Handles traffic spikes

✔ Reliable ticket purchasing experience


---

# Conclusion

Using DynamoDB data modelling techniques like partition keys, sharding, and access pattern optimization, this virtual waiting room can fairly manage millions of fans while maintaining performance and reliability.
