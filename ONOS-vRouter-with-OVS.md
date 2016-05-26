## Prerequisites
* https://github.com/hyunsun/documentations/wiki/Quagga-with-Docker-and-Open-vSwitch
* ONOS cluster installed and running

This post describes how to make the gateway node in the previous to also act as a router with ONOS and vRouter.
Here's an overall picture of the test. 
![](https://wiki.onosproject.org/download/attachments/10551354/Screen%20Shot%202016-05-26%20at%202.00.48%20PM.png?version=1&modificationDate=1464296613236&api=v2)

## Step 0
Remove the quagga container running in the gateway node, if there is.

## Step 1
Create a new bridge `br-router`, which will be controlled by ONOS and vRouter application.
```
sudo ovs-vsctl set bridge br-router other-config:datapath-id=00000000000000b1
sudo ovs-vsctl set-fail-mode br-router secure
sudo ovs-vsctl set bridge br-router protocols=OpenFlow13
```

## Step 2
Create a patch link between `br-ex` and `br-router`.
```
sudo ip link add veth0 type veth peer name veth1
sudo ovs-vsctl add-port br-router veth0
sudo ovs-vsctl add-port br-ex veth1
```

## Step 3
Create a quagga container with the following command. It creates a container with two interfaces, one connected to `br-ex` and the other connected to the `br-router`. IP address of `br-ex` should be specified first.
```
hyunsun@gateway master ~/docker-quagga
$ ./run.sh router-gateway 172.18.0.101/24 192.168.0.101/24
```
Connect to the quagga you just brought up and check the routes.
```
router-gateway> sh ip route
Codes: K - kernel route, C - connected, S - static, R - RIP,
       O - OSPF, I - IS-IS, B - BGP, A - Babel,
       > - selected route, * - FIB route

O>* 0.0.0.0/0 [110/10] via 172.18.0.100, eth0, 00:01:31
C>* 127.0.0.0/8 is directly connected, lo
O   172.18.0.0/24 [110/10] is directly connected, eth0, 00:01:49
C>* 172.18.0.0/24 is directly connected, eth0
O   192.168.0.0/24 [110/10] is directly connected, eth1, 00:01:49
C>* 192.168.0.0/24 is directly connected, eth1
```

## Step 4
Create configuration file for vRouter. Refer to the ONOS wiki (https://wiki.onosproject.org/display/ONOS/vRouter). Here's very simple example.
The device with DPID `of:00000000000000b1` is the br-ex of the gateway node.

```
{
    "apps" : {
        "org.onosproject.router" : {
            "router" : {
                "controlPlaneConnectPoint" : "of:00000000000000b1/2",
                "ospfEnabled" : "false",
                "interfaces" : [ "b1-1" ]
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
                    "ips"  : [ "172.18.0.100/24" ],
                    "mac"  : "26:0e:28:e0:06:df"
                }
            ]
        }
    }
}
```

## Step 5
Run ONOS, activate vRouter App and push the config.

## Step 6
Set the controller of the `br-router` to ONOS.
```
sudo ovs-vsctl set-controller br-router tcp:10.203.255.221:6653
```
