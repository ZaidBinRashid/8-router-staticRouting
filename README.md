# Static Routing Lab (8 Routers)

Eight routers (R1-R8) connected over serial links. Using **static routes only**, every router can ping every other router.
<img width="1579" height="711" alt="topology" src="https://github.com/user-attachments/assets/f5fdab59-2b4a-431b-a39c-f4da634780d3" />


## What is Static Routing?

Static routing means an administrator **manually** adds routes to a router's routing table. The router does not learn routes automatically, and routes don't change unless you change them.

## Syntax

```
ip route <destination-network> <subnet-mask> <next-hop-ip | exit-interface>
```

Example: on R1, reach the 11.0.0.0 network through R2 (10.0.0.2):

```
R1(config)# ip route 11.0.0.0 255.0.0.0 10.0.0.2
```

This means: "To reach 11.0.0.0/8, send packets to 10.0.0.2."

A **default route** sends all unknown traffic to one next hop:

```
ip route 0.0.0.0 0.0.0.0 <next-hop-ip>
```

## Pros and Cons

| Pros                                   | Cons                                          |
|----------------------------------------|-----------------------------------------------|
| Simple to configure on small networks  | Doesn't scale to large networks               |
| No routing protocol overhead (CPU/BW)  | Manual changes needed when topology changes   |
| More secure and predictable            | No automatic failover if a link goes down     |
| Full control over the path taken       | Easy to make typos / miss routes              |
