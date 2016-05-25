## Prerequisites
* https://github.com/hyunsun/documentations/wiki/Quagga-with-Docker-and-Open-vSwitch
* ONOS cluster installed and running

Here, it describes how to make the gateway node in the previous to also act as a router with ONOS and vRouter.

## Step 1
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
                    "ips"  : [ "172.18.0.1/24" ],
                    "mac"  : "26:0e:28:e0:06:df"
                }
            ]
        }
    }
}
```

## Step 2
Run ONOS, activate vRouter App and push the config.

## Step 3
Additional bridge configurations in the gateway node.
```
sudo ovs-vsctl set bridge br-ex other-config:datapath-id=00000000000000b1
sudo ovs-vsctl set-fail-mode br-ex secure
sudo ovs-vsctl set bridge br-ex protocols=OpenFlow13
sudo ovs-vsctl set-controller br-ex tcp:192.203.255.221:6653
```
