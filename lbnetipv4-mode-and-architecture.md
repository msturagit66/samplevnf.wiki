The following figure illustrates the PROX architecture with two load balancers receiving packets from port0 and port1.
The load balancers distribute packets to n workers that are configured in routing mode and l3 submode, which in turn 
route the packets based on an ipv4 lua table.

<p align="center">
<img width="500" src="https://github.com/msturagit66/samplevnf/assets/154316243/60060fcb-6c70-4cae-bcf6-97dc159e5f72">
</p>

The number of Rx queues that will be used depends on the number of cores configured for a load balancer. For example, configuring
two cores for each load balancer will result in two Rx queues per each port (i.e. two Rx queues on Port 0 and two Rx queues on Port 1).<br>

The number of Tx queues that will be used depends on the number of workers, each worker correspond to one core.
For example, configuring four workers will result in four Tx queues. It should be noted that the routing configuration
implies two interfaces in Tx, this is because the lua table may specify routing on both ports. Therefore the Tx queues
will be four on each of the two ports, meaning 8 queues.

<p align="center">
<img width="500" src="https://github.com/msturagit66/samplevnf/assets/154316243/42b822bc-4d9d-47b9-a0da-c36ecc58432d">
</p>
