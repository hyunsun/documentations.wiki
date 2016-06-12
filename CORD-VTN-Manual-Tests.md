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
**Flow counts**
* **Created net-A-01: 19/22**
* **Created net-A-02: 23/23**
* **Created net-B-01: 26/29**
* **Created net-public-01: 37/32**

### 1 basic tenant network test
1. Can ping between net-A-01 and net-A-02
2. Can’t ping between net-A-01 and net-B-01

### 2 local management and public network test
1. Can ping to management IP of net-public-01 from the host compute machine
2. Can ping 8.8.8.8 from net-public-01

### 3 service dependency test
Create service dependency between net-A and net-B
```
curl -X POST -u onos:rocks http://$OC1:8181/onos/cordvtn/service-dependency/[net-B-UUID]/[net-A-UUID]/b
```
**Flow counts: 40/36**

1. Can ping between net-A-01 and net-B-01
2. `tcpdump -i eth0 icmp` on net-A-01 and net-A-02, ping 192.168.0.1 from net-B-01, one of net-A VMs gets icmp request

Remove service dependency
```
curl -X DELETE -u onos:rocks http://$OC1:8181/onos/cordvtn/service-dependency/[net-B-UUID]/[net-A-UUID]/b
```
**Flow counts: 33/31**

1. Can’t ping between net-A-01 and net-B-01
2. Ping 192.168.0.1 from net-B-01 and the remaining net-A VM can’t get the icmp request

### 4 flow rule removing test
1. Remove all VMs
2. Check the rule count on `br-int` is 16

### 5 vSG test (XOS required)
Make the vSG test environment like the following figure in the compute node.
[add figure]



## 6 dynamic service VM add and remove (XOS required)
Run `make vtn` and `make cord`, **flow counts: 25/16**
Login to the `xos_ui` container on the XOS machine and run the following command.
```
python /opt/xos/tosca/run.py padmin@vicci.org /opt/xos/tosca/samples/vtn-service-chain.yaml
```
Check test VMs are created.
```
# nova list --all-tenants
+--------------------------------------+--------------+--------+------------+-------------+---------------------------------------------------+
| ID                                   | Name         | Status | Task State | Power State | Networks                                          |
+--------------------------------------+--------------+--------+------------+-------------+---------------------------------------------------+
| 4f5e4e25-3d84-41a9-9a47-25d88b4de65f | mysite_one-2 | ACTIVE | -          | Running     | management=172.27.0.4; one_access=10.0.3.2        |
| b893273d-ff15-4467-87a3-1171e4a3969e | mysite_two-3 | ACTIVE | -          | Running     | management=172.27.0.3; two_access=10.0.4.2        |
| 46504f0a-61a6-4201-a5b9-19614499bba5 | mysite_vsg-1 | ACTIVE | -          | Running     | management=172.27.0.2; mysite_vsg-access=10.0.2.2 |
+--------------------------------------+--------------+--------+------------+-------------+---------------------------------------------------+
```
**Flow count: 39/34**

Add one more VM to `two_access` network manually.
```
nova boot --flavor 2 --image trusty-server-multi-nic --user-data passwd.data --nic net-id=[two_access-UUID] mysite_two-4
```
1. `tcpdump -i eth0 icmp` on `mysite_two-3` and `mysite_two-4`, ping `10.0.4.1` from `mysite_one-2`, check one of the access one network VM gets the icmp request
2. Remove the access one VM which gets the icmp request, and check the other access one VM gets the icmp request
