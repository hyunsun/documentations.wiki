If your develop environment does not allow access VM through network, you may access VM through Hypervisor.
Here's my test environment, listed notable things only.
* OpenStack: current master (Dec. 2015)
* Hypervisor: KVM, nested KVM enabled(http://docs.openstack.org/developer/devstack/guides/devstack-with-nested-kvm.html)
* OpenStack install: DevStack
* Host machine(controller, compute node): DigitalOcean VM, Ubuntu 14.04
* Guest machine: Ubuntu 14.04
* Kernel version of the guest and host machine should be the same

## Steps

**1. Enable console access**

OpenStack Nova does not allow direct console access. So we need little hack on Nova. Apply the following patch to your system.
https://github.com/hyunsun/nova/commit/1cef20bed1096a11f4a5d5a24168243f6e7a41bf

**2. Launch VM with post script**

Since you can't access VM through SSH with SSH key, you have to set admin password of the VM anyhow to login to. You can set the password with cloud init. Just put the following lines as a post script when you launch a VM.

```
#cloud-config
password: ubuntu
chpasswd: { expire: False }
ssh_pwauth: True
```

**3. Check VM location**

Once VM is booted successfully, you can directly access VM through the compute node. Check your VM's location and instance name first. In my example, my VM is running on `compute-02` and its instance name is `instance-00000018`.

```
hyunsun@openstack-controller master ~/devstack
$ nova show server-01 | grep hypervisor
| OS-EXT-SRV-ATTR:hypervisor_hostname  | compute-02

hyunsun@openstack-controller master ~/devstack
$ nova show server-01 | grep instance
| OS-EXT-SRV-ATTR:instance_name        | instance-00000018
```

**4. Access VM through virsh console**

Login to `compute-02` and check the `instance-00000018` is running to make sure.
```
hyunsun@compute-02 master ~/devstack
$ virsh list
 Id    Name                           State
----------------------------------------------------
 5     instance-00000018              running
 6     instance-0000001a              running
```

Finally we can login to the VM with `virsh console` command. Login to the VM with `ubuntu` account and the password you set in your post script. If you use `Qemu` instead of nested KVM, it can be very very slow.

```
hyunsun@compute-02 master ~/devstack
$ virsh console instance-00000018
Connected to domain instance-00000018
Escape character is ^]

Ubuntu 14.04.3 LTS net-00-vm-00 ttyS0

server-01 login: ubuntu
Password:
Last login: Tue Jan  5 21:19:04 UTC 2016 on ttyS0
Welcome to Ubuntu 14.04.3 LTS (GNU/Linux 3.13.0-68-generic x86_64)

 * Documentation:  https://help.ubuntu.com/

  System information as of Tue Jan  5 21:19:04 UTC 2016

  System load:  0.0               Processes:           68
  Usage of /:   4.3% of 19.65GB   Users logged in:     0
  Memory usage: 3%                IP address for eth0: 192.168.0.15
  Swap usage:   0%

  Graph this data and manage this system at:
    https://landscape.canonical.com/

  Get cloud support with Ubuntu Advantage Cloud Guest:
    http://www.ubuntu.com/business/services/cloud

0 packages can be updated.
0 updates are security updates.


ubuntu@server-01:~$
```
