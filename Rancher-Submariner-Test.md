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
    user: hyunsun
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
  plugin: calico
  options:
    calico_cloud_provider: gce
monitoring:
  provider: none
EOF

rke up --config submariner-broker.yml
export KUBECONFIG=$KUBECONFIG:$PWD/kube_config_submariner-broker.yml
kubectl config use-context submariner-broker
kubectl cluster-info

kubectl -n kube-system create serviceaccount tiller
kubectl create clusterrolebinding tiller \
  --clusterrole=cluster-admin \
  --serviceaccount=kube-system:tiller
helm init --service-account tiller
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
exit

cd $HOME/submariner
cat >> submariner-west.yml << EOF
cluster_name: submariner-west
kubernetes_version: "v1.15.11-rancher1-2"
nodes:
  - address: ${WEST_01_NAT_IP}
    user: hyunsun
    role: [controlplane,worker,etcd]
  - address: ${WEST_02_NAT_IP}
    user: hyunsun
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
  plugin: calico
  options:
    calico_cloud_provider: gce
monitoring:
  provider: none
EOF

rke up --config submariner-west.yml
export KUBECONFIG=$KUBECONFIG:$PWD/kube_config_submariner-west.yml
kubectl config use-context submariner-west
kubectl cluster-info

kubectl -n kube-system create serviceaccount tiller
kubectl create clusterrolebinding tiller \
  --clusterrole=cluster-admin \
  --serviceaccount=kube-system:tiller
helm init --service-account tiller
```
### Create East cluster in Azure
```
az vm create \
  --resource-group aether \
  --name submariner-east-01 \
  --size Standard_DS2_v2 \
  --image UbuntuLTS \
  --admin-username hyunsun \
  --generate-ssh-keys

EAST_01_NIC=$(az vm nic list -g aether --vm-name submariner-east-01 --query [0].id -o tsv)
az network nic update --ids $EAST_01_NIC --ip-forwarding true
az vm open-port -g aether -n submariner-east-01 --port '*'

EAST_01_NAT_IP=$(az vm list-ip-addresses -n submariner-east-01 \
    --query [0].virtualMachine.network.publicIpAddresses[0].ipAddress -o tsv)

ssh $EAST_01_NAT_IP
sudo apt update && sudo apt install docker.io -y
sudo usermod -aG docker $USER && newgrp docker
exit

az vm create \
  --resource-group aether \
  --name submariner-east-02 \
  --size Standard_DS2_v2 \
  --image UbuntuLTS \
  --admin-username hyunsun \
  --generate-ssh-keys

EAST_02_NIC=$(az vm nic list -g aether --vm-name submariner-east-02 --query [0].id -o tsv)
az network nic update --ids $EAST_02_NIC --ip-forwarding true
az vm open-port -g aether -n submariner-east-02 --port '*'

EAST_02_NAT_IP=$(az vm list-ip-addresses -n submariner-east-02 \
    --query [0].virtualMachine.network.publicIpAddresses[0].ipAddress -o tsv)

ssh $EAST_02_NAT_IP
sudo apt update && sudo apt install docker.io -y
sudo usermod -aG docker $USER && newgrp docker
exit

cd $HOME/submariner
cat >> submariner-east.yml << EOF
cluster_name: submariner-east
kubernetes_version: "v1.15.11-rancher1-2"
nodes:
  - address: ${EAST_01_NAT_IP}
    user: hyunsun
    role: [controlplane,worker,etcd]
  - address: ${EAST_02_NAT_IP}
    user: hyunsun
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

kubectl -n kube-system create serviceaccount tiller
kubectl create clusterrolebinding tiller \
  --clusterrole=cluster-admin \
  --serviceaccount=kube-system:tiller
helm init --service-account tiller
```

Make sure all clusters are ready.
```
$ kubectl config get-contexts
CURRENT   NAME                CLUSTER             AUTHINFO                       NAMESPACE
          submariner-broker   submariner-broker   kube-admin-submariner-broker
          submariner-east     submariner-east     kube-admin-submariner-east
*         submariner-west     submariner-west     kube-admin-submariner-west
```

## Install Broker
Note that Submariner latest Helm chart does not support K8S version 1.16 now.

```
helm repo add submariner-latest https://releases.rancher.com/submariner-charts/latest
helm repo update

SUBMARINER_BROKER_NS=submariner-k8s-broker
helm install --kube-context submariner-broker \
    --name ${SUBMARINER_BROKER_NS} \
    --namespace ${SUBMARINER_BROKER_NS} \
    submariner-latest/submariner-k8s-broker

SUBMARINER_BROKER_URL=$(kubectl -n default get endpoints kubernetes -o jsonpath="{.subsets[0].addresses[0].ip}:{.subsets[0].ports[?(@.name=='https')].port}")
SUBMARINER_BROKER_CA=$(kubectl -n ${SUBMARINER_BROKER_NS} get secrets -o jsonpath="{.items[?(@.metadata.annotations['kubernetes\.io/service-account\.name']=='${SUBMARINER_BROKER_NS}-client')].data['ca\.crt']}")
SUBMARINER_BROKER_TOKEN=$(kubectl -n ${SUBMARINER_BROKER_NS} get secrets -o jsonpath="{.items[?(@.metadata.annotations['kubernetes\.io/service-account\.name']=='${SUBMARINER_BROKER_NS}-client')].data.token}"|base64 --decode)
SUBMARINER_PSK=$(cat /dev/urandom | LC_CTYPE=C tr -dc 'a-zA-Z0-9' | fold -w 64 | head -n 1)
echo $SUBMARINER_PSK
# Note this key
```

## Install Submariner in each cluster
```
kubectl --context submariner-west label node $WEST_01_NAT_IP submariner.io/gateway=true
helm install --kube-context submariner-west \
    --name submariner \
    --namespace submariner \
    --set ipsec.psk="${SUBMARINER_PSK}" \
    --set broker.server="${SUBMARINER_BROKER_URL}" \
    --set broker.token="${SUBMARINER_BROKER_TOKEN}" \
    --set broker.namespace="${SUBMARINER_BROKER_NS}" \
    --set broker.ca="${SUBMARINER_BROKER_CA}" \
    \
    --set submariner.clusterId="west-cluster" \
    --set submariner.clusterCidr="10.43.0.0/17" \
    --set submariner.serviceCidr="10.43.128.0/17" \
    --set submariner.natEnabled="true" \
    submariner-latest/submariner

kubectl --context submariner-east label node $EAST_01_NAT_IP submariner.io/gateway=true
helm install --kube-context submariner-east \
    --name submariner \
    --namespace submariner \
    --set ipsec.psk="${SUBMARINER_PSK}" \
    --set broker.server="${SUBMARINER_BROKER_URL}" \
    --set broker.token="${SUBMARINER_BROKER_TOKEN}" \
    --set broker.namespace="${SUBMARINER_BROKER_NS}" \
    --set broker.ca="${SUBMARINER_BROKER_CA}" \
    \
    --set submariner.clusterId="east-cluster" \
    --set submariner.clusterCidr="10.44.0.0/17" \
    --set submariner.serviceCidr="10.44.128.0/17" \
    --set submariner.natEnabled="true" \
    submariner-latest/submariner

```

## Work around for GCP
GCP VM is assigned /32 mask IP address. So route-adgent fails to add routes to the host machine.
To work around this, add the routes to the virtual router.
```
gcloud compute instances add-tags submariner-west-02 --tags submariner-route-agent --zone us-west2-a
gcloud compute routes create submariner-route-agent \
    --destination-range=10.44.0.0/16 \
    --next-hop-instance=submariner-west-01 \
    --next-hop-instance-zone=us-west2-a \
    --tags=submariner-route-agent
```

## Verify it works
```
kubectl config use-context submariner-east
kubectl get clusters -n submariner
NAME           AGE
east-cluster   10m
west-cluster   14m

ssh $EAST_01_NAT_IP
sudo ip xfrm policy
# check if west cluster routings are all added
exit

ssh $EAST_02_NAT_IP
hyunsun@submariner-east-02:~$ netstat -rn
Kernel IP routing table
Destination     Gateway         Genmask         Flags   MSS Window  irtt Iface
0.0.0.0         172.16.0.1      0.0.0.0         UG        0 0          0 eth0
10.43.0.0       172.16.0.12     255.255.128.0   UG        0 0          0 eth0
10.43.128.0     172.16.0.12     255.255.128.0   UG        0 0          0 eth0
10.44.0.0       10.44.0.0       255.255.255.0   UG        0 0          0 flannel.1
10.44.1.0       0.0.0.0         255.255.255.0   U         0 0          0 cni0
172.16.0.0      0.0.0.0         255.255.255.0   U         0 0          0 eth0
172.17.0.0      0.0.0.0         255.255.0.0     U         0 0          0 docker0
exit

kubectl config use-context submariner-east
kubectl run -n default nginx --image=nginx
kubectl get po -o wide
# check pod IP

kubectl config use-context submariner-west
kubectl run -i -t busybox --image=busybox --restart=Never
If you don't see a command prompt, try pressing enter.
/ # ping <NGINX_POD_IP>
/ # wget -O - <NGINX_POD_IP>
