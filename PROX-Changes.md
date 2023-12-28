In NFV platform performance testing setups like the one illustrated in the following diagram,
where the traffic generator is deployed in a dedicated server (or dedicated appliance hardware)
that is connected to the PROX (DUT) through switches and routers and may be using VRFs, it is necessary
that the PROX properly reply to the ARP requests. We then chose to configure PROX in Routing mode
and l3 sub mode.

The traffic generator can be TREX or any other, such as IXIA or Spirent.

<p align="center">
<img width="500" src="https://github.com/msturagit66/samplevnf/assets/154316243/b8f76ef1-e331-4f30-b743-18f1e1de01c0">
</p>

When configured in routing mode and sub mode l3, the original code always trigger an ARP request to the
main transmit port configured for the core that received the packet to be routed. However, the destination
or the gateway may not be on that port. Therefore it is more appropriate to directly leverage the lua table
and send the packets to the MAC address of the matching next hop, without triggering an ARP request on the
wrong port.
