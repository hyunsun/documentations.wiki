### Create virtual network and VMs
```
neutron net-create net-A
neutron subnet-create net-A 192.168.0.0/24
neutron net-create net-B
neutron subnet-create net-B 192.168.1.0/24
neutron net-create net-public
neutron subnet-create net-public 20.0.0.0/24
neutron net-create net-management
neutron subnet-create net-management 172.27.0.0/24

nova boot --flavor 2 --image ubuntu-14.04-server-cloudimg-amd64 --user-data passwd.data --nic net-id=[net-A-UUID] net-A-01
nova boot --flavor 2 --image ubuntu-14.04-server-cloudimg-amd64 --user-data passwd.data --nic net-id=[net-A-UUID] net-A-02
nova boot --flavor 2 --image ubuntu-14.04-server-cloudimg-amd64 --user-data passwd.data --nic net-id=[net-B-UUID] net-B-01
nova boot --flavor 2 --image trusty-server-multi-nic --user-data passwd.data --nic net-id=[net-public-UUID] --nic net-id=[net-management-UUID] net-public-01
```
Flow counts
1. Created net-A-01: 19/22
2. Created net-A-02: 23/23
3. Created net-B-01: 26/29
4. Created net-public-01: 37/32

### Basic VTN
1. Can ping between net-A-01 and net-A-02
2. Can’t ping between net-A-01 and net-B-01

### Local management and public network
1. Can ping to management IP of net-public-01 from the host compute machine
2. Can ping 8.8.8.8 from net-public-01

### Service Dependency
Create service dependency between net-A and net-B
```
curl -X POST -u onos:rocks http://$OC1:8181/onos/cordvtn/service-dependency/[net-B-UUID]/[net-A-UUID]/b
```
Flow counts: 40/36

1. Can ping between net-A-01 and net-B-01
2. `tcpdump -i eth0 icmp` on net-A-01 and net-A-02, ping 192.168.0.1 from net-B-01, one of net-A VMs gets icmp request
3. Remove the net-A VM which gets the icmp request, and check the other net-A VM gets the icmp request now (it only works with XOS)

Remove service dependency
```
curl -X DELETE -u onos:rocks http://$OC1:8181/onos/cordvtn/service-dependency/[net-B-UUID]/[net-A-UUID]/b
```
Flow counts: 33/31

1. Can’t ping between net-A-01 and net-B-01
2. Ping 192.168.0.1 from net-B-01 and the remaining net-A VM can’t get the icmp request

### Flow rule removes
1. Remove all VMs
2. Check the rule count on `br-int` is 16

### With XOS
1. Check the rule count after `make cord`
36/22
2. Login to the vSG VM and then vSG container


Create service dependency
```
docker-compose -f docker-compose-bootstrap.yml run xos python /opt/xos/tosca/run.py padmin@vicci.org /opt/xos/tosca/samples/vtn-service-chain.yaml
```
2. Check the rule count after make service dependency
54/44