# Overall Test Setup
![](https://wiki.onosproject.org/download/attachments/10551354/Screen%20Shot%202016-06-02%20at%202.17.45%20PM.png?version=1&modificationDate=1464902302073&api=v2)

# Prerequisites
https://github.com/hyunsun/documentations/wiki/Quagga-with-Docker-and-Open-vSwitch 참고하여 run.sh 스크립트와 quagga-fpm 이미지 다운로드

# Router Node
## Step 1 브릿지
```
sudo ovs-vsctl add-br br-ex
sudo ip link set br-ex up
sudo ip addr add 172.18.0.254/24 dev br-ex
sudo ovs-vsctl add-port br-ex vxlan -- set interface vxlan type=vxlan options:remote_ip=10.170.223.156(GW 노드 IP)
```
## Step 2
`volumes/quagga/zebra.conf` 생성
```
!
hostname router-ex
password zebra
!
```
`volumes/quagga/bgpd.conf` 생성
```
! -*- bgp -*-
!
! BGPd sample configuration file
!
!
hostname router-ex
password zebra
!
router bgp 65100
  bgp router-id 172.18.0.100
  timers bgp 3 9
  neighbor 172.18.0.101 remote-as 65101
  neighbor 172.18.0.101 ebgp-multihop
  neighbor 172.18.0.101 timers connect 5
  neighbor 172.18.0.101 advertisement-interval 5
  neighbor 172.18.0.101 default-originate
!
log file /var/log/quagga/bgpd.log
```
Quagga Container 생성
```
./run.sh router-ex 172.18.0.100/24 00:00:00:00:01:00
```

# GW 노드
## Step 1 브릿지
```
sudo ip link add veth0 type veth peer name veth1
sudo ip link set veth0 up
sudo ip link set veth1 up
sudo ip link add veth2 type veth peer name veth3
sudo ip link set veth2 up
sudo ip link set veth3 up

sudo ovs-vsctl add-br br-int
sudo ovs-vsctl add-port br-int veth2

sudo ovs-vsctl add-br br-ex
sudo ip link set br-ex up
sudo ovs-vsctl add-port br-ex veth1
sudo ip addr add 172.18.0.253/24 dev br-ex
sudo ovs-vsctl add-port br-ex vxlan -- set interface vxlan type=vxlan options:remote_ip=10.170.223.155(Router 노드 IP)
ping 172.18.0.254 —> 성공해야 함

sudo ovs-vsctl add-br br-router
sudo ovs-vsctl set bridge br-router other-config:datapath-id=00000000000000b1
sudo ovs-vsctl set-fail-mode br-router secure
sudo ovs-vsctl set bridge br-router protocols=OpenFlow13
sudo ovs-vsctl add-port br-router veth0
sudo ovs-vsctl add-port br-router veth3
```

## Step 2 Quagga Container

`volumes/quagga/zebra.conf` 생성
```
!
hostname gateway-01
password zebra
!
fpm connection ip 10.203.255.221(onos IP) port 2620
```

`volumes/quagga/bgpd.conf` 생성
```
! -*- bgp -*-
!
! BGPd sample configuration file
!
!
hostname gateway-01
password zebra
!
router bgp 65101
  bgp router-id 172.18.0.101
  timers bgp 3 9
  neighbor 172.18.0.100 remote-as 65100
  neighbor 172.18.0.100 ebgp-multihop
  neighbor 172.18.0.100 timers connect 5
  neighbor 172.18.0.100 advertisement-interval 5
  network 192.168.0.0/24
!
log file /var/log/quagga/bgpd.log
```

Quagga Container 생성
```
./run.sh gateway-01 172.18.0.101/24 00:00:00:00:01:01 br-router
sudo docker exec -i -t gateway-01 /bin/bash
> route del default gw 172.17.0.1
> route add -host 10.203.255.221(onos IP) gw 172.17.0.1
> ip addr add 192.168.0.101/24 dev eth1
```

## Step 3 ONOS vRouter
network config 파일 생성
```
{
    "apps" : {
        "org.onosproject.router" : {
            "router" : {
                "controlPlaneConnectPoint" : "of:00000000000000b1/5",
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
        "of:00000000000000b1/2" : {
            "interfaces" : [
                {
                    "name" : "b1-2",
                    "ips"  : [ "192.168.0.101/24" ],
                    "mac"  : "00:00:00:00:01:01"
                }
            ]
        }
    }
}
```
ONOS를 `ONOS_APPS=drivers,openflow,vrouter` 앱만 활성화 시켜서 실행.
ONOS 패키징 시에 위 컨피그를 포함시켜도 되고, ONOS 실행 후 위 컨피그를 아래 명령으로 푸시해도 됨.
```
onos-netcfg $OC1 network-cfg.json
```
Quagga 컨텐이너나 인터페이스 재 생성으로 port 번호가 변경되는 경우 network config 수정한 다음 위 명령을 이용해 다시 push.
관련 버그: device driver는 항상 최초 등록된 것으로 동작하고 OVS 스위치의 경우 기본 driver는 `ovs`라는 점에 주의. vRouter는 softrouter driver를 사용해야 하기 때문에 driver 설정이 포함된 network config를 패키징 시에 포함시킬 것을 권장. 어쨌든, ONOS에서 netcfg 명령으로 br-router의 device driver가 softrouter로 등록된 것을 확인한 후 GW 노드에서 아래의 명령을 실행해서 br-router와 ONOS 사이에 OF 세션을 생성.
```
sudo ovs-vsctl set-controller br-router tcp:10.203.255.221:6653
```

## Step 4 Quagga + vRouter 동작 확인
GW 노드의 Quagga 접속해서 동작 확인
```
telnet 172.18.0.101 2601
> sh ip route
gateway-01> sh ip route
Codes: K - kernel route, C - connected, S - static, R - RIP,
       O - OSPF, I - IS-IS, B - BGP, A - Babel,
       > - selected route, * - FIB route

B>* 0.0.0.0/0 [20/0] via 172.18.0.100, eth1, 00:20:25
C>* 127.0.0.0/8 is directly connected, lo
K>* 10.203.255.221/32 via 172.17.0.1, eth0
C>* 172.17.0.0/16 is directly connected, eth0
C>* 172.18.0.0/24 is directly connected, eth1
C>* 192.168.0.0/24 is directly connected, eth1
```

Router 노드 Quagga에서도 아래 결과가 보여야 함
```
telnet 172.18.0.100 2601
router-ex> sh ip route
Codes: K - kernel route, C - connected, S - static, R - RIP,
       O - OSPF, I - IS-IS, B - BGP, A - Babel,
       > - selected route, * - FIB route

K>* 0.0.0.0/0 via 172.17.0.1, eth0
C>* 127.0.0.0/8 is directly connected, lo
C>* 172.17.0.0/16 is directly connected, eth0
C>* 172.18.0.0/24 is directly connected, eth1
B>* 192.168.0.0/24 [20/0] via 172.18.0.101, eth1, 00:17:57
```

## Step 5 테스트 컨테이너 생성
```
sudo docker run --privileged --name ubuntu --net='none' -d -t ubuntu:14.04 /bin/bash
sudo ./pipework br-int -i eth0 ubuntu 192.168.0.3/24
sudo docker exec -i -t ubuntu /bin/bash
> route add default gw 192.168.0.101
> ping 8.8.8.8 —> 성공해야 함
```

## 참고
```
onos> ports
id=of:00000000000000b1, available=true, role=MASTER, type=SWITCH, mfr=Nicira, Inc., hw=Open vSwitch, sw=2.3.0, serial=None, driver=softrouter, channelId=10.55.25.244:46800, managementAddress=10.55.25.244, name=of:00000000000000b1, protocol=OF_13
  port=local, state=disabled, type=copper, speed=0 , portName=br-router, portMac=da:f8:a8:cf:45:47
  port=1, state=enabled, type=copper, speed=10000 , portName=veth0, portMac=ee:0c:71:41:ed:a1
  port=2, state=enabled, type=copper, speed=10000 , portName=veth3, portMac=ce:2f:a7:37:e6:70
  port=5, state=enabled, type=copper, speed=10000 , portName=quagga, portMac=4e:5d:58:95:8f:4f
onos> hosts
id=00:00:00:00:01:00/None, mac=00:00:00:00:01:00, location=of:00000000000000b1/1, vlan=None, ip(s)=[172.18.0.100]
id=00:00:00:00:01:01/None, mac=00:00:00:00:01:01, location=of:00000000000000b1/5, vlan=None, ip(s)=[192.168.0.101, 172.18.0.101]
onos> next-hops
ip=172.18.0.100, mac=00:00:00:00:01:00, numRoutes=1
onos> routes
Table: ipv4
   Network            Next Hop
   0.0.0.0/0          172.18.0.100
   Total: 1

Table: ipv6
   Network            Next Hop
   Total: 0
onos> fpm-connections
45.55.25.244:46065 connected since 14m ago
```
```
$ flows br-router
OFPST_FLOW reply (OF1.3) (xid=0x2):
 cookie=0x520000ecd135c5, duration=75.418s, table=0, n_packets=55, n_bytes=4230, send_flow_rem priority=40001,ip,in_port=1,vlan_tci=0x0000/0x1fff,dl_dst=00:00:00:00:01:01,nw_dst=172.18.0.101 actions=output:5
 cookie=0x520000ec22b9e5, duration=75.504s, table=0, n_packets=0, n_bytes=0, send_flow_rem priority=40001,ip,in_port=2,vlan_tci=0x0000/0x1fff,dl_dst=00:00:00:00:01:01,nw_dst=192.168.0.101 actions=output:5
 cookie=0x52000059b03701, duration=75.535s, table=0, n_packets=1, n_bytes=42, send_flow_rem priority=40001,arp,in_port=2,vlan_tci=0x0000/0x1fff actions=CONTROLLER:65535,output:5
 cookie=0x520000d61801ea, duration=75.495s, table=0, n_packets=1, n_bytes=42, send_flow_rem priority=40001,arp,in_port=1,vlan_tci=0x0000/0x1fff actions=CONTROLLER:65535,output:5
 cookie=0x5a0000bbff45dd, duration=75.393s, table=0, n_packets=4, n_bytes=392, send_flow_rem ip,in_port=2,vlan_tci=0x0000/0x1fff,dl_dst=00:00:00:00:01:01 actions=goto_table:1
 cookie=0x5a00001dbe8fc8, duration=75.374s, table=0, n_packets=0, n_bytes=0, send_flow_rem ip,in_port=5,vlan_tci=0x0000/0x1fff,dl_dst=00:00:00:00:01:01 actions=goto_table:1
 cookie=0x5a00002a04561e, duration=75.393s, table=0, n_packets=4, n_bytes=392, send_flow_rem ip,in_port=1,vlan_tci=0x0000/0x1fff,dl_dst=00:00:00:00:01:01 actions=goto_table:1
 cookie=0x5b00000b56a581, duration=85.846s, table=0, n_packets=0, n_bytes=0, send_flow_rem priority=0 actions=drop
 cookie=0x5200009e1a8cad, duration=75.383s, table=0, n_packets=0, n_bytes=0, send_flow_rem priority=40001,ip,in_port=1,vlan_tci=0x0000/0x1fff,nw_proto=89 actions=output:5
 cookie=0x52000004b99c6b, duration=75.495s, table=0, n_packets=0, n_bytes=0, send_flow_rem priority=40001,ip,in_port=2,vlan_tci=0x0000/0x1fff,nw_proto=89 actions=output:5
 cookie=0x520000109ec604, duration=75.504s, table=0, n_packets=1, n_bytes=42, send_flow_rem priority=40001,arp,in_port=5,vlan_tci=0x0000/0x1fff,dl_src=00:00:00:00:01:01,arp_spa=192.168.0.101 actions=CONTROLLER:65535,output:2
 cookie=0x5200000c66c98d, duration=75.495s, table=0, n_packets=0, n_bytes=0, send_flow_rem priority=40001,ip,in_port=5,vlan_tci=0x0000/0x1fff,dl_src=00:00:00:00:01:01,nw_src=192.168.0.101 actions=output:2
 cookie=0x520000035106a9, duration=75.406s, table=0, n_packets=49, n_bytes=3844, send_flow_rem priority=40001,ip,in_port=5,vlan_tci=0x0000/0x1fff,dl_src=00:00:00:00:01:01,nw_src=172.18.0.101 actions=output:1
 cookie=0x520000596c1e7a, duration=75.385s, table=0, n_packets=1, n_bytes=42, send_flow_rem priority=40001,arp,in_port=5,vlan_tci=0x0000/0x1fff,dl_src=00:00:00:00:01:01,arp_spa=172.18.0.101 actions=CONTROLLER:65535,output:1
 cookie=0x5a0000ba6df9ea, duration=75.389s, table=0, n_packets=0, n_bytes=0, send_flow_rem ip,in_port=2,vlan_tci=0x0000/0x1fff,dl_dst=01:00:5e:00:00:00/ff:ff:ff:80:00:00 actions=goto_table:1
 cookie=0x5a0000c0f2e241, duration=75.389s, table=0, n_packets=0, n_bytes=0, send_flow_rem ip,in_port=1,vlan_tci=0x0000/0x1fff,dl_dst=01:00:5e:00:00:00/ff:ff:ff:80:00:00 actions=goto_table:1
 cookie=0x1000058447161, duration=85.622s, table=0, n_packets=0, n_bytes=0, send_flow_rem priority=40000,dl_type=0x88cc actions=CONTROLLER:65535
 cookie=0x10000151ba242, duration=85.622s, table=0, n_packets=0, n_bytes=0, send_flow_rem priority=40000,dl_type=0x8942 actions=CONTROLLER:65535
 cookie=0x1000031c98487, duration=85.622s, table=0, n_packets=16, n_bytes=672, send_flow_rem priority=40000,arp actions=CONTROLLER:65535
 cookie=0x5b00000f1f0a8f, duration=85.841s, table=1, n_packets=0, n_bytes=0, send_flow_rem priority=0 actions=drop
 cookie=0x52000020d58d3b, duration=12.352s, table=1, n_packets=0, n_bytes=0, send_flow_rem priority=64010,ip,nw_dst=192.168.0.101 actions=set_field:9e:1e:3f:dc:ed:b6->eth_src,set_field:00:00:00:00:01:01->eth_dst,output:5
 cookie=0x520000a9fd0a41, duration=12.350s, table=1, n_packets=3, n_bytes=294, send_flow_rem priority=64010,ip,nw_dst=192.168.0.3 actions=set_field:00:00:00:00:01:01->eth_src,set_field:9e:1e:3f:dc:ed:b6->eth_dst,output:2
 cookie=0x5a000024bd70f3, duration=73.450s, table=1, n_packets=5, n_bytes=490, send_flow_rem priority=100,ip actions=set_field:00:00:00:00:01:01->eth_src,set_field:00:00:00:00:01:00->eth_dst,output:1
```