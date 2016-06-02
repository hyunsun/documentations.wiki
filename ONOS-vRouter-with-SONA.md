## Prerequisites
* https://github.com/hyunsun/documentations/wiki/ONOS-vRouter-with-OVS
* ONOS cluster installed and running

This post describes how to make the virtual instances beyond the gateway can access to the Internet via router node. Here's an overall picture of the test.
![](https://wiki.onosproject.org/download/attachments/10551354/Screen%20Shot%202016-06-01%20at%206.40.59%20PM.png?version=1&modificationDate=1464832251576&api=v2)
SONA openstack-routing module takes care of all NAT and forwarding to router bridge, and vRouter takes care of learning external networks and forwarding packets to right uplink ports.

