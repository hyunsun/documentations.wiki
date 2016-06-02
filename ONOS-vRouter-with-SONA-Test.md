## Prerequisites
* https://github.com/hyunsun/documentations/wiki/ONOS-vRouter-with-OVS
* ONOS cluster installed and running

This post describes how to make the virtual instances beyond the gateway can access to the Internet via router node. Here's an overall picture of the test.
![](https://wiki.onosproject.org/download/attachments/10551354/Screen%20Shot%202016-06-01%20at%206.40.59%20PM.png?version=1&modificationDate=1464832251576&api=v2)
SONA openstack-routing module takes care of all NAT and forwarding to router bridge, and vRouter takes care of learning external networks and forwarding packets to right uplink ports.

## Step 1
Add `network 192.168.0.0/24` to `volumes/quagga/bgpd.conf` and re-create the quagga container on the gateway node. Just run the same command you used to create the container, `run.sh` script takes care of removing existing container.
```bash
$ ./run.sh gateway 172.18.0.101/24 00:00:00:00:01:01 br-router
```

You should also update the network config for vRouter application with the updated `controlPlaneConnectPoint`. Check the port number of the new container from ONOS CLI(port 16 in this example).
```bash
onos> ports
id=of:00000000000000b1, available=true, role=MASTER, type=SWITCH, mfr=Nicira, Inc., hw=Open vSwitch, sw=2.3.0, serial=None, driver=softrouter, channelId=10.55.25.244:44928, managementAddress=10.55.25.244, name=of:00000000000000b1, protocol=OF_13
  port=local, state=disabled, type=copper, speed=0 , portName=br-router, portMac=ba:41:6e:48:7c:43
  port=1, state=enabled, type=copper, speed=10000 , portName=veth0, portMac=ee:0c:71:41:ed:a1
  port=15, state=disabled, type=copper, speed=10000 , portName=quagga, portMac=22:4e:f6:e4:c3:2c
  port=16, state=enabled, type=copper, speed=10000 , portName=quagga, portMac=fa:f9:8b:af:85:4f
```
Now update the network config file.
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
And push it to ONOS.
```bash
$ onos-netcfg $OC1 ~/vrouter.json
```

Now you should be able to see network `192.168.0.0/24` from the Quagga on the `router` node.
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
Create `br-int` and connect it to `br-router`. If you have running SONA environment, skip creating `br-int` part, let SONA take care of the bridge and make sure that all outbound traffic are forwarded to the veth interface connected to the `br-router`.
```bash
sudo ovs-vsctl add-br br-int
sudo ip link add veth2 type veth peer name veth3
sudo ip link set veth2 up
sudo ip link set veth3 up
sudo ovs-vsctl add-port br-int veth2
sudo ovs-vsctl add-port br-router veth3
```
```bash
$ sudo ovs-vsctl show
5d084eed-b393-4a96-8bdd-44cfeca03470
    Bridge br-ex
        Port br-ex
            Interface br-ex
                type: internal
        Port vxlan
            Interface vxlan
                type: vxlan
                options: {remote_ip="10.170.223.155"}
        Port "veth1"
            Interface "veth1"
    Bridge br-router
        Controller "tcp:10.203.255.221:6653"
            is_connected: true
        fail_mode: secure
        Port quagga
            Interface quagga
        Port "veth3"
            Interface "veth3"
        Port "veth0"
            Interface "veth0"
        Port br-router
            Interface br-router
                type: internal
    Bridge br-int
        Port br-int
            Interface br-int
                type: internal
        Port "veth2"
            Interface "veth2"
    ovs_version: "2.3.0"
```

## Step 3
Now create a dummy container, connect it to `br-int` and assign an IP address of `192.168.0.0/24` range.
```
sudo docker run --privileged --name ubuntu --net='none' -i -t ubuntu:14.04 /bin/bash
sudo ./pipework br-int -i eth0 ubuntu 192.168.0.3/24

sudo docker exec -i -t ubuntu /bin/bash
root@6c0fe7d21f81:/# ifconfig
eth0      Link encap:Ethernet  HWaddr 3a:d8:49:26:0f:fe
          inet addr:192.168.0.3  Bcast:0.0.0.0  Mask:255.255.255.0
          inet6 addr: fe80::38d8:49ff:fe26:ffe/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:22 errors:0 dropped:14 overruns:0 frame:0
          TX packets:9 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:1782 (1.7 KB)  TX bytes:690 (690.0 B)  
```
