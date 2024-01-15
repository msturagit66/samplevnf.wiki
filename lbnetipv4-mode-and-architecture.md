The following figure illustrates the PROX architecture with two load balancers receiving packets from port0 and port1.
The load balancers distribute packets to n workers that are configured in routing mode and l3 submode, which routes the packets
based on an ipv4 lua table.

<p align="center">
<img width="500" src="https://github.com/msturagit66/samplevnf/assets/154316243/6f1ab0a2-51a2-428b-9142-4d0d9cb3086b">
</p>

The number of Rx queues that will be used depends on the number of cores configured for a load balancer. For 
