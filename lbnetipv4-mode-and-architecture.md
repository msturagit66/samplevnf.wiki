The following figure illustrates the PROX architecture with two load balancers receiving packets from port0 and port1.
The load balancers distribute packets to n workers that are configured in routing mode and l3 submode, which in turn 
route the packets based on an ipv4 lua table.

<p align="center">
<img width="500" src="https://github.com/msturagit66/samplevnf/assets/154316243/60060fcb-6c70-4cae-bcf6-97dc159e5f72">
</p>

The number of Rx queues that will be used depends on the number of cores configured for a load balancer. For example, configuring
two cores for each load balancer will result in two Rx queues per each port (i.e. two Rx queues on Port 0 and two Rx queues on Port 1).<br>

The number of Tx queues that will be used depends on the number of workers, each worker correspond to one core.
For example, configuring four workers will result in four Tx queues. The code has been updated to enable routing configuration with a single Tx port. The answer to ARP and PING is going on the control plane port configured with the additional argument 'configure ipv4 on port'.<br>

The following configuration file requires a kubernetes worker node (VM) sized with a minimum of 12 vCPUs with PROX running as container/CNF.

[eal options]<br>
-n=4 ; force number of memory channels<br>
no-output=no ; disable DPDK debug output<br>

[port 0]<br>
name=if0<br>
mac=hardware<br>
rx desc=256<br>
tx desc=512<br>
promiscuous=no<br>

[port 1]<br>
name=if1<br>
mac=hardware<br>
rx desc=256<br>
tx desc=512<br>
promiscuous=no<br>

[defaults]<br>
mempool size=16K<br>

[lua]
lpm4 = dofile("ipv4.lua")<br>

[global]<br>
start time=5<br>
name=Routing (2x)<br>

[variables]<br>
$wk=3s0-6s0<br>
$lbp0=7s0-8s0<br>
$lbp1=9s0-10s0<br>

[core 2s0]<br>
mode=master

[core $lbp0]<br>
name=LB-port0<br>
task=0<br>
mode=lbnetipv4<br>
rx port=if0<br>
tx cores=(${wk})t0 proto=ipv4<br>
drop=no<br>

[core $lbp1]<br>
name=LB-port1<br>
task=0<br>
mode=lbnetipv4<br>
rx port=if1<br>
tx cores=(${wk})t1 proto=ipv4<br>
drop=no<br>

[core $wk]<br>
name=Workers<br>
task=0<br>
mode=routing<br>
sub mode=l3<br>
mac from lua=yes<br>
local ipv4=10.71.194.91<br>
configure ipv4 on port=if0<br>
gateway ipv4=10.71.194.90<br>
route table=lpm4<br>
rx ring=yes<br>
tx port=if1<br>
drop=no<br>

task=1<br>
mode=routing<br>
sub mode=l3<br>
mac from lua=yes<br>
local ipv4=172.16.1.251<br>
configure ipv4 on port=if1<br>
gateway ipv4=172.16.1.250<br>
route table=lpm4<br>
rx ring=yes<br>
tx port=if0<br>
drop=no<br>

The following is the lua table example used for the above configuration.

local lpm4 = {}<br>
lpm4.next_hops = {<br>
$~~~~~$ {id = 0,  port_id = 0, ip = ip("10.23.118.244"), mac = mac("00:50:56:aa:e4:f7")},<br />
$~~~~~$ {id = 1,  port_id = 0, ip = ip("10.23.164.244"), mac = mac("00:50:56:aa:45:e5")},<br />
}<br>

lpm4.routes = {<br>
$~~~~~$ {cidr = {ip = ip("16.0.0.0"), depth = 16}, next_hop_id = 1},<br>
$~~~~~$ {cidr = {ip = ip("48.0.0.0"), depth = 16}, next_hop_id = 0},<br>
$~~~~~$ {cidr = {ip = ip("18.0.0.0"), depth = 16}, next_hop_id = 1},<br>
$~~~~~$ {cidr = {ip = ip("50.0.0.0"), depth = 16}, next_hop_id = 0},<br>
}<br>

return lpm4<br>

The following figure is showing the EDP port list and lcores allocation, with Rx and Tx queues.

<p align="center">
<img width="500" src="https://github.com/msturagit66/samplevnf/assets/154316243/71e6457c-3184-431f-ac64-98ffddd698c6">
</p>

The figure below is showing dedicated RSS with 2 hardware queues assigned to each vNIC of the worker node used by the PROX container.

<p align="center">
<img width="500" src="https://github.com/msturagit66/samplevnf/assets/154316243/804ec407-cd22-4efc-ad7a-4b9964f24201">
</p>