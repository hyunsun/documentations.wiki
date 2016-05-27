## Prerequisite
* Two hosts with network connectivity, one is external router and the other is gateway
* Docker (1.11.1) and Open vSwitch(2.3.2) installed in the compute hosts

## Step 1
Clone Docker file and build image in each node.
```
$ git clone https://github.com/hyunsun/docker-quagga
$ cd docker-quagga
$ sudo docker build -t quagga-fpm .
```

## Step 2
Create a OVS bridge in all hosts and make a tunnel between them. If the hosts are in the same broadcast domain, you can simply add the physical interface to the OVS bridge.
```
$ sudo ovs-vsctl add-br br-ex
$ sudo ovs-vsctl add-port br-ex vxlan -- set interface vxlan type=vxlan options:remote_ip=x.x.x.x
$ sudo ip link set br-ex up
```

Pick any subnet range to use for the connection between containers and add one of the IP to the br-ex. The IP should be unique across the compute hosts. 
```
hyunsun@router master ~/docker-quagga
$ sudo ip addr add 172.18.0.254/24 dev br-ex

hyunsun@gateway master ~/docker-quagga
$ sudo ip addr add 172.18.0.253/24 dev br-ex

hyunsun@gateway master ~/docker-quagga
$ ping 172.18.0.253
PING 172.18.0.253 (172.18.0.253) 56(84) bytes of data.
64 bytes from 172.18.0.253: icmp_seq=1 ttl=64 time=1.92 ms
64 bytes from 172.18.0.253: icmp_seq=2 ttl=64 time=0.733 ms
```
Now the router and the gateway in this example should be able to ping to each other withe the assigned IP address.

## Step 3
Modify BGP configuration as you want in `docker-quagga/volumes/quagga/bgpd.conf.sample`.
Run `run.sh` to create a quagga container. The IP address of the container must be the range you picked. And the container IP addresses should be unique also.
```
hyunsun@router master ~/docker-quagga
$ ./run.sh router 172.18.0.100/24
4a3dfae4e0179820698074fc2b38d101f29cb6cd60153b052017ac4dd32a627e

hyunsun@router master ~/docker-quagga
$ sudo docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS               NAMES
6690e272334e        quagga              "/usr/bin/supervisord"   2 minutes ago       Up About a minute                       router

hyunsun@gateway master ~/docker-quagga
$ ./run.sh gateway 172.18.0.101/24
6690e272334e197da19da27205fbff449f60ddf1c75dec0e4efd44cf2bb67d41
```

The script creates container with two interfaces, one is attached to the `docker0` and the other is to `br-ex`. 
But the pipework works weird with the assigning IP to the second NIC, it assigns the `eth1` address to the `eth0` also. So we need to manually remove the duplicate IP from `eth0`.
```
$ sudo docker exec -i -t router /bin/bash
root@router:/# ip addr del 172.18.0.100/24 dev eth0
```

Check if the containers can ping to each other. 
```
root@gateway:/# ping 172.18.0.100
PING 172.18.0.100 (172.18.0.100) 56(84) bytes of data.
64 bytes from 172.18.0.100: icmp_seq=1 ttl=64 time=0.561 ms
64 bytes from 172.18.0.100: icmp_seq=2 ttl=64 time=0.075 ms
```

## Step 4
Now you can also access to the Quagga from the compute host with `telnet [container IP] 2601`.
```
hyunsun@gateway master ~/docker-quagga
$ telnet 172.18.0.101 2601
Trying 172.18.0.101...
Connected to 172.18.0.101.
Escape character is '^]'.

Hello, this is Quagga (version 0.99.22.4).
Copyright 1996-2005 Kunihiro Ishiguro, et al.

Password:
router-gateway>
router-gateway> show ip route
Codes: K - kernel route, C - connected, S - static, R - RIP,
       O - OSPF, I - IS-IS, B - BGP, A - Babel,
       > - selected route, * - FIB route

B   0.0.0.0/0 [20/0] via 172.18.0.100, eth1, 00:01:59
K>* 0.0.0.0/0 via 172.17.0.1, eth0
C>* 127.0.0.0/8 is directly connected, lo
C>* 172.17.0.0/16 is directly connected, eth0
C>* 172.18.0.0/24 is directly connected, eth1
```