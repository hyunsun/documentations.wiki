
### Dev Environment
* OpenStack controller: 1VM with 4GB RAM
* OpenStack compute: 2VMs with 2GB RAM
* OpenStack network: 1VM with 1GB RAM
* ONOS cluster: 3VMs with 1GB RAM
* All machines have two networks, one with public and the other with private in a same subnet.
* All machines are running on [DigitalOcean](http://digitalocean.com)

### OpenStack Controller Setup

**Install networking-onos(Neutron ML2 plugin for ONOS) first.**

```bash
hyunsun@openstack-controller master /opt/stack
$ git clone https://github.com/openstack/networking-onos.git

hyunsun@openstack-controller master /opt/stack/networking-onos
$ sudo python setup.py install
```

**Set ONOS access information in `networking-onos/etc/conf_onos.ini` file.**
```ini
# Configuration options for ONOS ML2 Mechanism driver
[ml2_onos]
# (StrOpt) ONOS ReST interface URL. This is a mandatory field.
url_path = http://onos.instance.ip.addr:8181/onos/vtn
# (StrOpt) Username for authentication. This is a mandatory field.
username = onos
# (StrOpt) Password for authentication. This is a mandatory field.
password = rocks
```
**Relevant Neutron configs**

/etc/neutron/neutron.conf
```ini
core_plugin = neutron.plugins.ml2.plugin.Ml2Plugin
```
/etc/neutron/plugins/ml2/ml2_conf.ini
```ini
[ml2]
tenant_network_types = vxlan
type_drivers = vxlan
mechanism_drivers = onos_ml2

[ml2_type_vxlan]
vni_ranges = 1001:2000
```

**You can set the same configs easily with Devstack**
```ini
[[local|localrc]]
HOST_IP=10.134.231.28
SERVICE_HOST=10.134.231.28
RABBIT_HOST=10.134.231.28
DATABASE_HOST=10.134.231.28
Q_HOST=10.134.231.28

ADMIN_PASSWORD=nova
DATABASE_PASSWORD=$ADMIN_PASSWORD
RABBIT_PASSWORD=$ADMIN_PASSWORD
SERVICE_PASSWORD=$ADMIN_PASSWORD
SERVICE_TOKEN=$ADMIN_PASSWORD

DATABASE_TYPE=mysql

# Log
SCREEN_LOGDIR=/opt/stack/logs/screen

# Images
IMAGE_URLS="http://cloud-images.ubuntu.com/releases/precise/release/ubuntu-12.04-server-cloudimg-amd64.tar.gz"

NEUTRON_CREATE_INITIAL_NETWORKS=False

Q_ML2_PLUGIN_MECHANISM_DRIVERS=onos_ml2
Q_PLUGIN_EXTRA_CONF_PATH=/opt/stack/networking-onos/etc
Q_PLUGIN_EXTRA_CONF_FILES=(conf_onos.ini)

# Services
enable_service q-svc
disable_service n-net
disable_service n-cpu
disable_service tempest
disable_service c-sch
disable_service c-api
disable_service c-vol
```
Now run Neutron server with Devstack or if you launch it directly, don't forget to set `conf_onos.ini` as a config as well as `ml2_conf.ini` and `neutron.conf`.
```
/usr/bin/python /usr/local/bin/neutron-server --config-file /etc/neutron/neutron.conf --config-file /etc/neutron/plugins/ml2/ml2_conf.ini --config-file /opt/stack/networking-onos/etc/conf_onos.ini
``` 

### OpenStack Compute Node Setup
**Run Devstack with the following config.**
```ini
[[local|localrc]]
HOST_IP=10.134.231.30  <-- local IP
SERVICE_HOST=162.243.x.x  <-- controller IP, must be reachable from your test browser for console access from Horizon
RABBIT_HOST=10.134.231.28
DATABASE_HOST=10.134.231.28

ADMIN_PASSWORD=nova
DATABASE_PASSWORD=$ADMIN_PASSWORD
RABBIT_PASSWORD=$ADMIN_PASSWORD
SERVICE_PASSWORD=$ADMIN_PASSWORD
SERVICE_TOKEN=$ADMIN_PASSWORD

DATABASE_TYPE=mysql

NOVA_VNC_ENABLED=True
VNCSERVER_PROXYCLIENT_ADDRESS=$HOST_IP
VNCSERVER_LISTEN=$HOST_IP

# Log
SCREEN_LOGDIR=/opt/stack/logs/screen

# Images
IMAGE_URLS="http://cloud-images.ubuntu.com/releases/precise/release/ubuntu-12.04-server-cloudimg-amd64.tar.gz"

LIBVIRT_TYPE=qemu

# Services
ENABLED_SERVICES=n-cpu,neutron
```

**Set ovsdb listening mode so that ONOS can have a control of it**

Add the following in `/usr/share/openvswitch/scripts/ovs-ctl` script, right after `set ovsdb-server "$DB_FILE"` line.
```
set "$@" --remote=ptcp:6640
```
And then restart openvswitch.
```
$ sudo service openvswitch-switch restart
openvswitch-switch stop/waiting
openvswitch-switch start/running

$ netstat -ntl
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State
tcp        0      0 0.0.0.0:22              0.0.0.0:*               LISTEN
tcp        0      0 0.0.0.0:6640            0.0.0.0:*               LISTEN
tcp6       0      0 :::22      
```

### OpenStack Network Node Setup
**Comment out the following lines from Devstack script to prevent unwanted ovs or bridge updates.**
We definitely need to add script for onos plugin like lib/neutron_plugins/onos. Anyway I commented out unnecessary part for now.

`stack.sh`
```
#if is_service_enabled neutron; then
#    install_neutron_agent_packages
#fi
```

`lib/neutron-legacy`
```
#if is_neutron_ovs_base_plugin; then
#    neutron_ovs_base_cleanup
#fi
```


**Run Devstack with the following config.**
```ini
[[local|localrc]]
# Hosts
HOST_IP=10.134.94.155
SERVICE_HOST=10.134.34.216
RABBIT_HOST=10.134.34.216
DATABASE_HOST=10.134.34.216
Q_HOST=10.134.34.216

ADMIN_PASSWORD=nova
DATABASE_PASSWORD=$ADMIN_PASSWORD
RABBIT_PASSWORD=$ADMIN_PASSWORD
SERVICE_PASSWORD=$ADMIN_PASSWORD
SERVICE_TOKEN=$ADMIN_PASSWORD

DATABASE_TYPE=mysql

# Log
SCREEN_LOGDIR=/opt/stack/logs/screen

ENABLE_ISOLATED_METADATA=True

# Services
ENABLED_SERVICES=q-dhcp,q-meta
```

**Set ovsdb listening mode so that ONOS can have a control of it**

Add the following in `/usr/share/openvswitch/scripts/ovs-ctl` script, right after `set ovsdb-server "$DB_FILE"` line.
```
set "$@" --remote=ptcp:6640
```
And then restart openvswitch.
```
$ sudo service openvswitch-switch restart
openvswitch-switch stop/waiting
openvswitch-switch start/running

$ netstat -ntl
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State
tcp        0      0 0.0.0.0:22              0.0.0.0:*               LISTEN
tcp        0      0 0.0.0.0:6640            0.0.0.0:*               LISTEN
tcp6       0      0 :::22      
```
### ONOS Setup
**Prepare `network-cfg.json` file with the following information, which specifies OpenStack nodes with OVSDB server**
```json
{
    "apps" : {
        "org.onosproject.cordvtn" : {
            "cordvtn" : {
                "ovsdbNodes" : [
                    {
                        "host" : "compute-01",
                        "ip" : "compute.01.ip.addr",
                        "port" : "6640",
                        "bridgeId" : "of:0000000000000001"
                     },
                     {
                        "host" : "compute-02",
                        "ip" : "compute.02.ip.addr",
                        "port" : "6640",
                        "bridgeId" : "of:0000000000000002"
                     },
                     {
                         "host" : "network",
                         "ip" : "network.node.ip.addr",
                         "port" : "6640",
                         "bridgeId" : "of:0000000000000003"
                     }
                ]
            }
        }
    }
}
```

**Make sure to activate onos-app-proxyarp, onos-app-cordvtn, onos-app-vtn-rsc, and onos-app-vtn-web, and start ONOS.**

**Once ONOS is stabilized, push 'network-cfg.json' to the system through REST API"**
```
curl --user onos:rocks -X POST -H "Content-Type: application/json" http://onos-01:8181/onos/v1/network/configuration/ -d @network-cfg.json
```

**Check OpenStack compute node and network node is visible in ONOS.**
```
onos> ovsdbs
host=compute-01, address=com.node.01.addr:6640, br-int=of:0000000000000001, state=CONNECTED
host=compute-02, address=com.node.02.addr:6640, br-int=of:0000000000000002, state=CONNECTED
host=network, address=net.node.00.addr:6640, br-int=of:0000000000000003, state=CONNECTED

onos> devices
id=of:0000000000000001, available=true, role=MASTER, type=SWITCH, mfr=Nicira, Inc., hw=Open vSwitch, sw=2.0.2, serial=None, managementAddress=compute.01.ip.addr, protocol=OF_13, channelId=compute.01.ip.addr:39031
id=of:0000000000000002, available=true, role=STANDBY, type=SWITCH, mfr=Nicira, Inc., hw=Open vSwitch, sw=2.0.2, serial=None, managementAddress=compute.02.ip.addr, protocol=OF_13, channelId=compute.02.ip.addr:44920
id=of:0000000000000003, available=true, role=STANDBY, type=SWITCH, mfr=Nicira, Inc., hw=Open vSwitch, sw=2.0.2, serial=None, managementAddress=network.node.ip.addr, protocol=OF_13, channelId=network.node.ip.addr:35372
id=ovsdb:compute.01.ip.addr:6640, available=true, role=MASTER, type=CONTROLLER, mfr=unknown, hw=unknown, sw=unknown, serial=unknown, ipaddress=compute.01.ip.addr
id=ovsdb:compute.02.ip.addr:6640, available=true, role=MASTER, type=CONTROLLER, mfr=unknown, hw=unknown, sw=unknown, serial=unknown, ipaddress=compute.02.ip.addr
id=ovsdb:network.node.ip.addr:6640, available=true, role=MASTER, type=CONTROLLER, mfr=unknown, hw=unknown, sw=unknown, serial=unknown, ipaddress=network.node.ip.addr
```

**Check ovsdb status on OpenStack compute node and network node.**
```
hyunsun@compute-01 master ~/devstack
$ sudo ovs-vsctl show
cedbbc0a-f9a4-4d30-a3ff-ef9afa813efb
    Bridge br-int
        Controller "tcp:onos.01.ip.addr:6653"
            is_connected: true
        Controller "tcp:onos.02.ip.addr:6653"
            is_connected: true
        Controller "tcp:onos.03.ip.addr:6653"
            is_connected: true
        fail_mode: secure
        Port vxlan
            Interface vxlan
                type: vxlan
                options: {key=flow, remote_ip=flow}
        Port br-int
            Interface br-int
    ovs_version: "2.3.2"
```

### Neutron-ONOS Integration Test
**Create a tenant network and subnet with Neutron.**
```
hyunsun@openstack-controller master ~/devstack
$ neutron net-create cord

hyunsun@openstack-controller master ~/devstack
$ neutron subnet-create cord 192.168.0.0/24
```
 
**Create a VM associated with the network.**
```
hyunsun@openstack-controller master ~/devstack
$ nova boot --image f04ed5f1-3784-4f80-aee0-6bf83912c4d0 --flavor 1 --nic net-id=aaaf70a4-f2b2-488e-bffe-63654f7b8a82 server-01

hyunsun@openstack-controller master ~/devstack
$ nova list
+--------------------------------------+-----------+--------+------------+-------------+------------------+
| ID                                   | Name      | Status | Task State | Power State | Networks         |
+--------------------------------------+-----------+--------+------------+-------------+------------------+
| a1b5e9ab-41a9-47d3-a070-11805a0ca627 | server-01 | ACTIVE | -          | Running     | cord=192.168.0.3 |
+--------------------------------------+-----------+--------+------------+-------------+------------------+
```

 