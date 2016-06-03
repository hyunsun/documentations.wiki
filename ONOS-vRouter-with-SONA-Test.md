## Prerequisites
* https://github.com/hyunsun/documentations/wiki/ONOS-vRouter-with-OVS
* ONOS cluster installed and running

This post describes how to make the virtual instances beyond the gateway can access to the Internet via router node. Here's an overall picture of the test.
![](https://wiki.onosproject.org/download/attachments/10551354/Screen%20Shot%202016-06-02%20at%202.17.45%20PM.png?version=1&modificationDate=1464902302073&api=v2)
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

Make sure ONOS still gets routes.
```
onos> routes
Table: ipv4
   Network            Next Hop
   0.0.0.0/0          172.18.0.100
   Total: 1

Table: ipv6
   Network            Next Hop
   Total: 0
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
Now create a dummy container, connect it to `br-int` and assign an IP address of `192.168.0.0/24` range. This range can be the `floating IP range` later in SONA.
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

## Step 4
Now let's make vRouter know new IP range(`192.168.0.0/24`). First, assign `192.168.0.101/24` to `eth1` interface of Quagga on the gateway node.
```bash
sudo docker exec -i -t gateway /bin/bash
sudo ip addr add 192.168.0.101/24 dev eth1

root@gateway:/# netstat -rn
Kernel IP routing table
Destination     Gateway         Genmask         Flags   MSS Window  irtt Iface
0.0.0.0         172.18.0.100    0.0.0.0         UG        0 0          0 eth1
10.203.255.221 172.17.0.1      255.255.255.255 UGH       0 0          0 eth0
172.17.0.0      0.0.0.0         255.255.0.0     U         0 0          0 eth0
172.18.0.0      0.0.0.0         255.255.255.0   U         0 0          0 eth1
192.168.0.0     0.0.0.0         255.255.255.0   U         0 0          0 eth1
```
Modify network config for vRouter to add new interface `veth3` where all the virtual instances with `192.168.0.0/24` ranges are. Check the port number of `veth3` first. It's 17 in this example.
```bash
onos> ports
id=of:00000000000000b1, available=true, role=MASTER, type=SWITCH, mfr=Nicira, Inc., hw=Open vSwitch, sw=2.3.0, serial=None, driver=softrouter, channelId=45.55.25.244:44928, managementAddress=45.55.25.244, name=of:00000000000000b1, protocol=OF_13
  port=local, state=disabled, type=copper, speed=0 , portName=br-router, portMac=ba:41:6e:48:7c:43
  port=1, state=enabled, type=copper, speed=10000 , portName=veth0, portMac=ee:0c:71:41:ed:a1
  port=15, state=disabled, type=copper, speed=10000 , portName=quagga, portMac=22:4e:f6:e4:c3:2c
  port=16, state=enabled, type=copper, speed=10000 , portName=quagga, portMac=fa:f9:8b:af:85:4f
  port=17, state=enabled, type=copper, speed=10000 , portName=veth3, portMac=ce:2f:a7:37:e6:70
```
Add the `veth3` port information to vRouter network config. It is added with IP address of `192.168.0.101/24` into `ports` part, and `b1-2` is also added to `interfaces` field.
```json
{
    "apps" : {
        "org.onosproject.router" : {
            "router" : {
                "controlPlaneConnectPoint" : "of:00000000000000b1/16",
                "ospfEnabled" : "true",
                "interfaces" : [ "b1-1", "b1-2" ]
            }
        }
    },
    "devices" : {
        "of:00000000000000b1" : {
            "basic" : {
                "driver" : "softrouter"
            }
        }
    },
    "ports" : {
        "of:00000000000000b1/1" : {
            "interfaces" : [
                {
                    "name" : "b1-1",
                    "ips"  : [ "172.18.0.101/24" ],
                    "mac"  : "00:00:00:00:01:01"
                }
            ]
        },
        "of:00000000000000b1/17" : {
            "interfaces" : [
                {
                    "name" : "b1-2",
                    "ips"  : [ "192.168.0.101/24" ],
                    "mac"  : "00:00:00:00:01:01"
                }
            ]
        }
    }
```
Now push the new config to ONOS. Currently, one of the vRouter module does not listen to the network config update. So you need to restart vRouter application this time after pushing the new config.
```bash
onos-netcfg $OC1 ~/vrouter.json
onos> app deactivate org.onosproject.vrouter
onos> app activate org.onosproject.vrouter
```
Check everything works fine.
```
onos> interfaces
b1-1: port=of:00000000000000b1/1 ips=[172.18.0.101/24] mac=00:00:00:00:01:01
b1-2: port=of:00000000000000b1/18 ips=[192.168.0.101/24] mac=00:00:00:00:01:01
onos> routes
Table: ipv4
   Network            Next Hop
   0.0.0.0/0          172.18.0.100
   Total: 1
onos> next-hops
ip=172.18.0.100, mac=00:00:00:00:01:00, numRoutes=1
onos> hosts
id=00:00:00:00:01:00/None, mac=00:00:00:00:01:00, location=of:00000000000000b1/1, vlan=None, ip(s)=[172.18.0.100]
id=00:00:00:00:01:01/None, mac=00:00:00:00:01:01, location=of:00000000000000b1/17, vlan=None, ip(s)=[192.168.0.101, 172.18.0.101]
id=02:97:AA:6C:D1:0D/None, mac=02:97:AA:6C:D1:0D, location=of:00000000000000b1/18, vlan=None, ip(s)=[192.168.0.3]
```

## Step 5
You should be able to ping between `192.168.0.3` and `192.168.0.101`.
```bash
hyunsun@gateway master ~/docker-quagga
$ sudo docker exec -i -t ubuntu /bin/bash
root@a6e19ac72175:/# ping 192.168.0.101
PING 192.168.0.101 (192.168.0.101) 56(84) bytes of data.
64 bytes from 192.168.0.101: icmp_seq=1 ttl=64 time=0.481 ms
64 bytes from 192.168.0.101: icmp_seq=2 ttl=64 time=0.084 ms
64 bytes from 192.168.0.101: icmp_seq=3 ttl=64 time=0.119 ms

--- 192.168.0.101 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 1998ms
rtt min/avg/max/mdev = 0.084/0.228/0.481/0.179 ms
```
And also ping from router node Quagga to `192.168.0.3`.
```bash
root@router master ~/docker-quagga
$ sudo docker exec -i -t router /bin/bash
root@router:/# netstat -rn
Kernel IP routing table
Destination     Gateway         Genmask         Flags   MSS Window  irtt Iface
0.0.0.0         172.17.0.1      0.0.0.0         UG        0 0          0 eth0
172.17.0.0      0.0.0.0         255.255.0.0     U         0 0          0 eth0
172.18.0.0      0.0.0.0         255.255.255.0   U         0 0          0 eth1
192.168.0.0     172.18.0.101    255.255.255.0   UG        0 0          0 eth1
root@router:/# ping 192.168.0.3 -c 3
PING 192.168.0.3 (192.168.0.3) 56(84) bytes of data.
64 bytes from 192.168.0.3: icmp_seq=1 ttl=64 time=1.23 ms
64 bytes from 192.168.0.3: icmp_seq=2 ttl=64 time=0.645 ms
64 bytes from 192.168.0.3: icmp_seq=3 ttl=64 time=0.614 ms

--- 192.168.0.3 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2000ms
rtt min/avg/max/mdev = 0.614/0.832/1.238/0.288 ms
```

## Step 6
Add default gateway to dummy container.
```bash
$ sudo docker exec -i -t ubuntu /bin/bash
root@a6e19ac72175:/# route add default gw 192.168.0.101
root@a6e19ac72175:/# netstat -rn
Kernel IP routing table
Destination     Gateway         Genmask         Flags   MSS Window  irtt Iface
0.0.0.0         192.168.0.101   0.0.0.0         UG        0 0          0 eth0
192.168.0.0     0.0.0.0         255.255.255.0   U         0 0          0 eth0
```

Try ping to any external IP address.
```bash
root@a6e19ac72175:/# ping 8.8.8.8
PING 159.203.255.221 (159.203.255.221) 56(84) bytes of data.
```

And `tcpdump` from router node.
```bash
root@router master ~/docker-quagga
# tcpdump -i quagga icmp
tcpdump: WARNING: quagga: no IPv4 address assigned
tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
listening on quagga, link-type EN10MB (Ethernet), capture size 65535 bytes
19:55:38.911207 IP 192.168.0.3 > google-public-dns-a.google.com: ICMP echo request, id 187, seq 23, length 64
19:55:39.911233 IP 192.168.0.3 > google-public-dns-a.google.com: ICMP echo request, id 187, seq 24, length 64
19:55:40.911090 IP 192.168.0.3 > google-public-dns-a.google.com: ICMP echo request, id 187, seq 25, length 64
```

## Problem
The problem is the router node Quagga has routing back to `192.168.0.0/24` but it does not send reply.
```bash
root@router-ex:/# netstat -rn
Kernel IP routing table
Destination     Gateway         Genmask         Flags   MSS Window  irtt Iface
0.0.0.0         172.17.0.1      0.0.0.0         UG        0 0          0 eth0
172.17.0.0      0.0.0.0         255.255.0.0     U         0 0          0 eth0
172.18.0.0      0.0.0.0         255.255.255.0   U         0 0          0 eth1
192.168.0.0     172.18.0.101    255.255.255.0   UG        0 0          0 eth1
```