## Prerequisites
* https://github.com/hyunsun/documentations/wiki/ONOS-vRouter-with-OVS
* ONOS cluster installed and running

This post describes how to make the virtual instances beyond the gateway can access to the Internet via router node. Here's an overall picture of the test.
![](https://wiki.onosproject.org/download/attachments/10551354/Screen%20Shot%202016-06-01%20at%206.40.59%20PM.png?version=1&modificationDate=1464832251576&api=v2)
SONA openstack-routing module takes care of all NAT and forwarding to router bridge, and vRouter takes care of learning external networks and forwarding packets to right uplink ports.

## Step 1
Add `network 192.168.0.0/24` to `volumes/quagga/bgpd.conf` and re-create the quagga container from the gateway node. Just run the same command you used to create the container, `run.sh` script takes care of removing existing container.
```bash
$ ./run.sh gateway 172.18.0.101/24 00:00:00:00:01:01 br-router
```

You should also update the network config for vRouter application with the updated `controlPlaneConnectPoint`. Check the port number of the new container from ONOS CLI(port 16 in this example), update the network config, and the push the network config.
```bash
onos> ports
id=of:00000000000000b1, available=true, role=MASTER, type=SWITCH, mfr=Nicira, Inc., hw=Open vSwitch, sw=2.3.0, serial=None, driver=softrouter, channelId=10.55.25.244:44928, managementAddress=10.55.25.244, name=of:00000000000000b1, protocol=OF_13
  port=local, state=disabled, type=copper, speed=0 , portName=br-router, portMac=ba:41:6e:48:7c:43
  port=1, state=enabled, type=copper, speed=10000 , portName=veth0, portMac=ee:0c:71:41:ed:a1
  port=15, state=disabled, type=copper, speed=10000 , portName=quagga, portMac=22:4e:f6:e4:c3:2c
  port=16, state=enabled, type=copper, speed=10000 , portName=quagga, portMac=fa:f9:8b:af:85:4f
```
```json
        "org.onosproject.router" : {
            "router" : {
                "controlPlaneConnectPoint" : "of:00000000000000b1/16",
                "ospfEnabled" : "true",
                "interfaces" : [ "b1-1" ]
            }
        }
    }
```
```bash
$ onos-netcfg $OC1 ~/vrouter.json
```

Now you should be able to see network `192.168.0.0/24` from the router node.
```bash
router-ex> sh ip route
Codes: K - kernel route, C - connected, S - static, R - RIP,
       O - OSPF, I - IS-IS, B - BGP, A - Babel,
       > - selected route, * - FIB route

K>* 0.0.0.0/0 via 172.17.0.1, eth0
C>* 127.0.0.0/8 is directly connected, lo
C>* 172.17.0.0/16 is directly connected, eth0
C>* 172.18.0.0/24 is directly connected, eth1
B>* 192.168.0.0/24 [20/0] via 172.18.0.101, eth1, 00:01:31
```

## Step 2
