# 8-router-staticRouting

#Static Routing: adding routing table to a router manually. So, that they can talk with each other.

>>SYNTAX = ip route (ip-address) (mask) (ip-address of the next hop(directly connected router)).
  >Example: #R1(config):ip route 12.0.0.0 255.0.0.0 11.0.0.0 --> adding the network = 20.0.0.0 to the routing table of R1 via network = 11.0.0.0

>Static routing is usefull but it becomes redundent and the chances of messing up are very high.

>So congfiguring it on a larger network is not optimal and is not safe.

#Objective of this a LAB: Every router(8 Routers) should be able to ping with each other.
>> This is the topology of this lab:
>> <img width="1579" height="711" alt="topology" src="https://github.com/user-attachments/assets/f5fdab59-2b4a-431b-a39c-f4da634780d3" />
