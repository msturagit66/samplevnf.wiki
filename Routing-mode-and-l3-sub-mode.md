If using the below configuration, when a L3 packet is received on port 0/if0 with destination IPv4 address 
for example 16.0.0.10 and must be routed to the gateway that is configured on port 1/if1 to reach the destination,
the original behaviour is looking up the lua table to find the next hop IP address and then triggering an ARP
request on port 0/if0 (reachable port) requesting the MAC address for the IP of the next hop found in the lua
lookup( for example IP 10.23.164.244), which is not on the network connected to port 0.

[core 3s0]<br>
name=Routing<br>
task=0<br>
mode=routing<br>
sub mode=l3<br>
local ipv4=10.23.118.245<br>
gateway ipv4=10.23.118.244<br>
route table=lpm4<br>
rx port=if0<br>
tx port=if0,if1<br>
drop=no<br>

The code has been modified to avoid sending ARP request when a lua table is available for routing, hence the destination
MAC address is available there. In this case, the modified code SEND MBUF directly to the port specified in lua table based 
on routing (lua) lookup.

For example:

local lpm4 = {}<br>
lpm4.next_hops = {<br>
$~~~~~$ {id = 0,  port_id = 1, ip = ip("10.23.118.244"), mac = mac("00:50:56:aa:e4:f7"), mpls = 0},<br />
$~~~~~$ {id = 1,  port_id = 1, ip = ip("10.23.164.244"), mac = mac("00:50:56:aa:45:e5"), mpls = 0},<br />
}<br>

lpm4.routes = {<br>
$~~~~~$ {cidr = {ip = ip("16.0.0.0"), depth = 16}, next_hop_id = 1},<br>
$~~~~~$ {cidr = {ip = ip("48.0.0.0"), depth = 16}, next_hop_id = 0},<br>
$~~~~~$ {cidr = {ip = ip("18.0.0.0"), depth = 16}, next_hop_id = 1},<br>
$~~~~~$ {cidr = {ip = ip("50.0.0.0"), depth = 16}, next_hop_id = 0},<br>
}<br>

The lua lookup will find that destination IP 16.0.0.10 belong to CIDR 16.0.0.0/16 and must be routed to
port id 1 to the next hop IP 10.23.164.244 that has MAC address 00:50:56:aa:45:e5. The packet is updated in
the mbuf and sent correctly on port 1/if1.

This behaviour is controlled by the following introduced configuration parameter of sub mode l3:
- mac from lua = yes/no

If this parameter is included in the configuration without sub mode l3, it is ignored.

Note that the folllowing core configuration (reverting the tx ports), will cause the PROX to not reply to the ARP request
sent from the outside on rx port 0/if0. Therefore failing to receive packets.

[core 3s0]<br>
name=Routing<br>
task=0<br>
mode=routing<br>
sub mode=l3<br>
local ipv4=10.23.118.245<br>
gateway ipv4=10.23.118.244<br>
route table=lpm4<br>
rx port=if0<br>
tx port=if1,if0<br>
drop=no<br>

Following is a configuration example that trigger the new behavior.

[core 3s0]<br>
name=Routing<br>
task=0<br>
mode=routing<br>
sub mode=l3<br>
mac from lua=yes<br>
local ipv4=10.23.118.245<br>
gateway ipv4=10.23.118.244<br>
route table=lpm4<br>
rx port=if0<br>
tx port=if0,if1<br>
drop=no<br>

As of now it is supporting IPv4 only.