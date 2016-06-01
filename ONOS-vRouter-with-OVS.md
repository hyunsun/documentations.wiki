## Prerequisites
* https://github.com/hyunsun/documentations/wiki/Quagga-with-Docker-and-Open-vSwitch
* ONOS cluster installed and running

This post describes how to make the gateway node in the previous to also act as a router with ONOS and vRouter.
Here's an overall picture of the test. 
![](https://wiki.onosproject.org/download/attachments/10551354/Screen%20Shot%202016-05-26%20at%205.31.53%20PM.png?version=1&modificationDate=1464309164306&api=v2)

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
sudo ip link set veth0 up
sudo ip link set veth1 up
sudo ovs-vsctl add-port br-router veth0
sudo ovs-vsctl add-port br-ex veth1
```

## Step 3
Open `volumes/quagga/zebra.conf.sample` and enable `fpm connection`. You should replace the IP address to point to your ONOS.

## Step 4
Create a quagga container with the following command. It creates a container and connects it to the `br-router`.
```
hyunsun@gateway master ~/docker-quagga
$ ./run.sh router-gateway 172.18.0.101/24 br-router
```
Or you can manually create the container and configure `eth1` interface as you want, which is to be connected to the `br-router`.
```
sudo docker run --privileged --name [CONTAINER_HOSTNAME] --hostname [CONTAINER_HOSTNAME] -d -v ~/docker-quagga/volumes/quagga:/usr/etc quagga-fpm
sudo ~/docker-quagga/pipework br-router -i eth1 -l quagga [CONTAINER_HOSTNAM] 172.18.0.101/24 00:00:00:00:00:11
```
Login to the controller and remove the duplicate IP from `eth0`.

## Step 4
Create configuration file for vRouter. Refer to the ONOS wiki (https://wiki.onosproject.org/display/ONOS/vRouter). Here's very simple example.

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
                    "ips"  : [ "172.18.0.101/24" ],
                    "mac"  : "00:00:00:00:00:11"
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

## Step 7
Connect to ONOS, you should be able to see FPM connection and routes. Note that FPM only works for the routes added by Quagga. Any duplicate routes added by kernel should be removed if you want to see it from ONOS routes.
```
onos> fpm-connections
10.55.25.244:44055 connected since 5m ago
onos> routes
Table: ipv4
   Network            Next Hop
   0.0.0.0/0          172.18.0.100
   Total: 1
```