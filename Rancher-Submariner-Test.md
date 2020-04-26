## Test setup

| Cluster Name | Provider | Cluster CIDR | Service CIDR | DNS Suffix |
|:-------------|:---------|:-------------|:-------------|:-----------|
| broker       | GCP      | 10.42.0.0/17 | 10.42.128.0/17 | broker.local |
| west         | GCP      | 10.43.0.0/17 | 10.43.128.0/17  | west.local |
| east         | Azure    | 10.44.0.0/17 | 10.44.128.0/17 | east.local |


## Create K8S clusters
Managed K8S services do not allow custom domain suffix. So I had to create VMs and deploy K8S cluster manually.

### Download RKE
```
wget https://github.com/rancher/rke/releases/download/v1.0.6/rke_darwin-amd64
chmod +x rke_darwin-amd64
sudo mv rke_darwin-amd64 /usr/local/bin/rke
mkdir $HOME/submariner
```

### Create Broker cluster in GCP
```
gcloud auth login
gcloud compute firewall-rules create submariner \
    --network default \
    --action allow \
    --direction ingress \
    --rules all \
    --source-ranges 0.0.0.0/0 \
    --priority 1000 \
    --target-tags submariner

gcloud compute instances create submariner-broker \
    --zone us-central1-a \
    --machine-type n1-standard-2 \
    --boot-disk-size 50GB \
    --image-family ubuntu-1804-lts \
    --image-project ubuntu-os-cloud \
    --can-ip-forward \
    --tags submariner

BROKER_NAT_IP=$(gcloud compute instances describe submariner-broker \
    --zone us-central1-a \
    --format='get(networkInterfaces[0].accessConfigs[0].natIP)')

ssh $BROKER_NAT_IP
sudo apt update && sudo apt install docker.io -y
sudo usermod -aG docker $USER && newgrp docker
exit

cd $HOME/submariner
cat >> submariner-broker.yml << EOF
cluster_name: submariner-broker
kubernetes_version: "v1.15.11-rancher1-2"
nodes:
  - address: ${BROKER_NAT_IP}
    user: ${UESR}
    role: [controlplane,worker,etcd]
services:
    kubelet:
      cluster_domain: broker.local
      cluster_dns_server: 10.42.128.10
    kube-controller:
      cluster_cidr: 10.42.0.0/17
      service_cluster_ip_range: 10.42.128.0/17
    kube-api:
      service_cluster_ip_range: 10.42.128.0/17
network:
  plugin: weave
monitoring:
  provider: none
EOF

rke up --config submariner-broker.yml
export KUBECONFIG=$KUBECONFIG:$PWD/kube_config_submariner-broker.yml
kubectl config use-context submariner-broker
kubectl cluster-info
```

### Create West cluster in GCP
```
gcloud compute instances create submariner-west-01 \
    --zone us-west2-a \
    --machine-type n1-standard-2 \
    --boot-disk-size 50GB \
    --image-family ubuntu-1804-lts \
    --image-project ubuntu-os-cloud \
    --can-ip-forward \
    --tags submariner

WEST_01_NAT_IP=$(gcloud compute instances describe submariner-west-01 \
    --zone us-west2-a \
    --format='get(networkInterfaces[0].accessConfigs[0].natIP)')

ssh $WEST_01_NAT_IP
sudo apt update && sudo apt install docker.io -y
sudo usermod -aG docker $USER && newgrp docker
sudo iptables -P FORWARD ACCEPT
exit

gcloud compute instances create submariner-west-02 \
    --zone us-west2-a \
    --machine-type n1-standard-2 \
    --boot-disk-size 50GB \
    --image-family ubuntu-1804-lts \
    --image-project ubuntu-os-cloud \
    --can-ip-forward \
    --tags submariner

WEST_02_NAT_IP=$(gcloud compute instances describe submariner-west-02 \
    --zone us-west2-a \
    --format='get(networkInterfaces[0].accessConfigs[0].natIP)')

ssh $WEST_02_NAT_IP
sudo apt update && sudo apt install docker.io -y
sudo usermod -aG docker $USER && newgrp docker
sudo iptables -P FORWARD ACCEPT
exit

cd $HOME/submariner
cat >> submariner-west.yml << EOF
cluster_name: submariner-west
kubernetes_version: "v1.15.11-rancher1-2"
nodes:
  - address: ${WEST_01_NAT_IP}
    user: ${UESR}
    role: [controlplane,worker,etcd]
  - address: ${WEST_02_NAT_IP}
    user: ${UESR}
    role: [worker]
services:
    kubelet:
      cluster_domain: west.local
      cluster_dns_server: 10.43.128.10
    kube-controller:
      cluster_cidr: 10.43.0.0/17
      service_cluster_ip_range: 10.43.128.0/17
    kube-api:
      service_cluster_ip_range: 10.43.128.0/17
network:
  plugin: weave
monitoring:
  provider: none
EOF

rke up --config submariner-west.yml
export KUBECONFIG=$KUBECONFIG:$PWD/kube_config_submariner-west.yml
kubectl config use-context submariner-west
kubectl cluster-info
```
### Create East cluster in Azure
```
az vm create \
  --resource-group aether \
  --name submariner-east-01 \
  --size Standard_DS2_v2 \
  --image UbuntuLTS \
  --admin-username ${USER} \
  --generate-ssh-keys

EAST_01_NIC=$(az vm nic list -g aether \
    --vm-name submariner-east-01 \
    --query [0].id -o tsv)
az network nic update --ids $EAST_01_NIC --ip-forwarding true
az vm open-port -g aether -n submariner-east-01 --port '*'

EAST_01_NAT_IP=$(az vm list-ip-addresses -n submariner-east-01 \
    --query [0].virtualMachine.network.publicIpAddresses[0].ipAddress -o tsv)

ssh $EAST_01_NAT_IP
sudo apt update && sudo apt install docker.io -y
sudo usermod -aG docker $USER && newgrp docker
sudo iptables -P FORWARD ACCEPT
exit

az vm create \
  --resource-group aether \
  --name submariner-east-02 \
  --size Standard_DS2_v2 \
  --image UbuntuLTS \
  --admin-username ${USER} \
  --generate-ssh-keys

EAST_02_NIC=$(az vm nic list -g aether \
    --vm-name submariner-east-02 \
    --query [0].id -o tsv)
az network nic update --ids $EAST_02_NIC --ip-forwarding true
az vm open-port -g aether -n submariner-east-02 --port '*'

EAST_02_NAT_IP=$(az vm list-ip-addresses -n submariner-east-02 \
    --query [0].virtualMachine.network.publicIpAddresses[0].ipAddress -o tsv)

ssh $EAST_02_NAT_IP
sudo apt update && sudo apt install docker.io -y
sudo usermod -aG docker $USER && newgrp docker
sudo iptables -P FORWARD ACCEPT
exit

cd $HOME/submariner
cat >> submariner-east.yml << EOF
cluster_name: submariner-east
kubernetes_version: "v1.15.11-rancher1-2"
nodes:
  - address: ${EAST_01_NAT_IP}
    user: ${UESR}
    role: [controlplane,worker,etcd]
  - address: ${EAST_02_NAT_IP}
    user: ${UESR}
    role: [worker]
services:
    kubelet:
      cluster_domain: east.local
      cluster_dns_server: 10.44.128.10
    kube-controller:
      cluster_cidr: 10.44.0.0/17
      service_cluster_ip_range: 10.44.128.0/17
    kube-api:
      service_cluster_ip_range: 10.44.128.0/17
network:
  plugin: flannel
monitoring:
  provider: none
EOF

rke up --config submariner-east.yml
export KUBECONFIG=$KUBECONFIG:$PWD/kube_config_submariner-east.yml
kubectl config use-context submariner-east
kubectl cluster-info
```

Make sure all clusters are ready.
```
$ kubectl config get-contexts
CURRENT   NAME                CLUSTER             AUTHINFO                       NAMESPACE
          submariner-broker   submariner-broker   kube-admin-submariner-broker
          submariner-east     submariner-east     kube-admin-submariner-east
*         submariner-west     submariner-west     kube-admin-submariner-west
```

## Install Submariner
### Download subctl
v0.3.0 is required to test lighthouse(coredns plugin) without kubefed.
```
wget https://github.com/submariner-io/submariner-operator/releases/download/v0.3.0-rc1/subctl-v0.3.0-rc1-darwin-amd64
mv subctl-v0.3.0-rc1-darwin-amd64 /usr/local/bin/subctl
```
### Install Broker
```
cd $HOME/submariner
subctl deploy-broker --kubeconfig kube_config_submariner-broker.yml --service-discovery
```
### Install Submariner in each cluster
```
cd $HOME/submariner
subctl join --kubeconfig kube_config_submariner-west.yml broker-info.subm
# select $WEST_01_NAT_IP as gateway
subctl join --kubeconfig kube_config_submariner-east.yml broker-info.subm
# select $EAST_01_NAT_IP as gateway
```

## Verify it works
### Check resources
```
$ kubectl config use-context submariner-broker
$ kubectl get clusters -n submariner-k8s-broker
NAME              AGE
submariner-east   7s
submariner-west   4m28s

$ kubectl get endpoints.submariner.io -n submariner-k8s-broker
NAME                                                           AGE
submariner-east-submariner-cable-submariner-east-172-16-0-12   109s
submariner-west-submariner-cable-submariner-west-10-168-0-16   6m10s

$ kubectl get multiclusterservices.lighthouse.submariner.io -n submariner-k8s-broker
NAME                                                 AGE
default-http-backend-ingress-nginx-submariner-east   2m7s
default-http-backend-ingress-nginx-submariner-west   6m25s
```
### Check routings
```
ssh $EAST_01_NAT_IP
sudo ip xfrm policy
# check if west cluster routings are all added
exit

ssh $EAST_02_NAT_IP
$ netstat -rn
Kernel IP routing table
Destination     Gateway         Genmask         Flags   MSS Window  irtt Iface
0.0.0.0         172.16.0.1      0.0.0.0         UG        0 0          0 eth0
10.43.0.0       240.16.0.12     255.255.128.0   UG        0 0          0 vx-submariner
10.43.128.0     240.16.0.12     255.255.128.0   UG        0 0          0 vx-submariner
10.44.0.0       0.0.0.0         255.255.255.0   U         0 0          0 cni0
10.44.1.0       10.44.1.0       255.255.255.0   UG        0 0          0 flannel.1
168.63.129.16   172.16.0.1      255.255.255.255 UGH       0 0          0 eth0
169.254.169.254 172.16.0.1      255.255.255.255 UGH       0 0          0 eth0
172.16.0.0      0.0.0.0         255.255.255.0   U         0 0          0 eth0
172.17.0.0      0.0.0.0         255.255.0.0     U         0 0          0 docker0
240.0.0.0       0.0.0.0         255.0.0.0       U         0 0          0 vx-submariner
exit
```
### Check cross-cluster pod communication
```
kubectl config use-context submariner-east
kubectl run -n default nginx --image=nginx
kubectl get po -o wide
# check pod IP

kubectl config use-context submariner-west
kubectl run -i -t busybox --image=busybox --restart=Never
/ # ping <NGINX_POD_IP>
/ # wget -O - <NGINX_POD_IP>
```
### Check cross-cluster service discovery
Check ligghthouse plugin from Corefile.
```
$ kubectl describe cm -n kube-system coredns
Corefile:
----
.:53 {
    errors
    health
    kubernetes east.local in-addr.arpa ip6.arpa {
      pods insecure
      upstream
      fallthrough
      ttl 30
    }
    lighthouse east.local {
      fallthrough
    }
    prometheus :9153
    forward . "/etc/resolv.conf"
    cache 30
    loop
    reload
    loadbalance
}
```

Test service discovery in other cluster.
```
$ kubectl config use-context submariner-west
cat << EOF | kubectl create -f -
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector:
    app: MyApp
  ports:
    - protocol: TCP
      port: 80
      targetPort: 9376
EOF
$ kubectl get svc
NAME         TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   10.43.128.1     <none>        443/TCP   24m
my-service   ClusterIP   10.43.228.156   <none>        80/TCP    5s

$ kubectl create ns test
$ kubectl create -f service.yml -n test
$ kubectl get svc -n test
NAME         TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
my-service   ClusterIP   10.43.148.53   <none>        80/TCP    7s

kubectl config use-context submariner-east
kubectl run -i -t busybox --image=busybox --restart=Never
/ # nslookup my-service
Server:		10.44.128.10
Address:	10.44.128.10:53

Name:	my-service.default.svc.east.local
Address: 10.43.228.156

/ # nslookup my-service.test.svc.east.local
Server:		10.44.128.10
Address:	10.44.128.10:53

Name:	my-service.test.svc.east.local
Address: 10.43.148.53
```

Note that I had to use the current cluster's domain suffix, not the actual domain suffix that the Service exits, which is different from how `forward` plugin works. Also, lighthouse does not support headless service discovery yet.
