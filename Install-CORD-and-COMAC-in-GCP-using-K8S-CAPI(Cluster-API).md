# Prepare GCP
* Create Service Account with Edit role: https://cloud.google.com/iam/docs/creating-managing-service-accounts#creating

* Create Cloud NAT gateway: https://cloud.google.com/nat/docs/using-nat#create_nat

# Prerequisites (one-time from your Dev machine)
Following tools are required in your development machine to use CAPI and GCP provider. Here, I used `kind` to create CAPI management cluster. `packer` and `ansible` are required to build VM image.
* gcloud
* docker
* kind
* kustomize
* kubectl
* helm
* packer
* ansible

### Install gcloud
**Ubuntu**
```shell
echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] http://packages.cloud.google.com/apt cloud-sdk main" | sudo tee -a /etc/apt/sources.list.d/google-cloud-sdk.list
curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key --keyring /usr/share/keyrings/cloud.google.gpg add -
sudo apt-get update && sudo apt-get install google-cloud-sdk
```

**Mac**

Download `google cloud SDK`: https://dl.google.com/dl/cloudsdk/channels/rapid/downloads/google-cloud-sdk-269.0.0-darwin-x86_64.tar.gz
```shell
# Untar to preffered location
cp ~/Downloads/google-cloud-sdk-269.0.0-darwin-x86_64.tar.gz ~/Applications/; cd ~/Applications
tar xvfz google-cloud-sdk-269.0.0-darwin-x86_64.tar.gz
cd google-cloud-sdk
./install.sh
sudo ln -s ~/Applications/google-cloud-sdk/bin/gcloud /usr/local/bin/gcloud
```

### gcloud login
```shell
$ gcloud init
$ gcloud auth login
$ gcloud config set project comac
$ gcloud config list
[compute]
region = us-west1
zone = us-west1-a
[core]
account = hyunsun.moon@gmail.com
disable_usage_reporting = True
project = comac
```

### Create and download credential
https://console.cloud.google.com/apis/credentials/serviceaccountkey?

### Install Docker
**Ubuntu**
```shell
sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt-get update
sudo apt-get install docker-ce
```

**Mac**

https://docs.docker.com/v17.12/docker-for-mac/install/#download-docker-for-mac

### Docker post-installation setup
**Ubuntu**
```shell
# Allow run docker command without sudo
sudo groupadd docker
sudo usermod -aG docker $USER
newgrp docker

# Docker option for accessing the Internet from Docker container
$ sudo vi /etc/systemd/system/docker.service.d/docker.conf
[Service]
Environment="DOCKER_OPTS=--dns 8.8.8.8 --dns 8.8.4.4 --ip-forward=true --iptables=true”
$ sudo systemctl daemon-reload
$ sudo systemctl restart docker
```

### Install Kind
```shell
curl -Lo ./kind https://github.com/kubernetes-sigs/kind/releases/download/v0.5.1/kind-$(uname)-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
```

### Install Kustomize
```shell
opsys=darwin # for Mac
opsys=linux # for Ubuntu

curl -s https://api.github.com/repos/kubernetes-sigs/kustomize/releases |\
  grep browser_download |\
  grep $opsys |\
  cut -d '"' -f 4 |\
  grep /kustomize/v |\
  sort | tail -n 1 |\
  xargs curl -O -L
tar xzf ./kustomize_v*_${opsys}_amd64.tar.gz
sudo mv ./kustomize /usr/local/bin/kustomize
kustomize version
```

### Install kubectl
**Ubuntu**
```shell
curl -LO https://storage.googleapis.com/kubernetes-release/release/`curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt`/bin/linux/amd64/kubectl
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
```

**Mac**
```shell
curl -LO "https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/darwin/amd64/kubectl”
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin/kubectl
```

### Install Helm
**Ubuntu**
```shell
curl -L https://git.io/get_helm.sh | bash
```

**Mac**
```shell
brew install kubernetes-helm
```

### Install Packer
Packer is required to build VM image.

**Ubuntu**
```shell
wget https://releases.hashicorp.com/packer/1.4.4/packer_1.4.4_linux_amd64.zip
unzip packer_1.4.4_linux_amd64.zip
sudo mv packer /usr/local/bin/
packer -version
```

**Mac**
```shell
wget https://releases.hashicorp.com/packer/1.4.5/packer_1.4.5_darwin_amd64.zip
unzip packer_1.4.5_darwin_amd64.zip
sudo mv packer /usr/local/bin/
```

### Install Ansible
Ansible is required to build VM image.

**Ubuntu**
```shell
sudo apt update
sudo apt install software-properties-common
sudo apt-add-repository --yes --update ppa:ansible/ansible
sudo apt install ansible
ansible —version
```

**Mac**
```shell
brew install ansible
```

### Install envsubst (Mac only)
```shell
brew install gettext
brew link --force gettext 
```

### Build VM image
If you want to deploy Kubernetes version other than `v1.16.2`, edit the version number from `image-builder/images/capi/packer/config/kubernetes.json` before run `make` command. For `COMAC`, K8S version `v1.15.3` is required.

```shell
$ export GOOGLE_APPLICATION_CREDENTIALS=/Users/hyunsun/Work/clusterapi/comac-8f4fd71c622e.json
$ export GCP_REGION=us-west1
$ export GCP_PROJECT_ID=comac
$ export GCP_PROJECT=comac
$ git clone https://github.com/kubernetes-sigs/image-builder.git
$ cd image-builder/images/capi

# Edit packer/config/kubernetes.json to configure K8S version
$ make build-gce-default

# Check if the image is created to your project successfully
$ gcloud compute images list --no-standard-images
NAME                                        PROJECT   FAMILY                      DEPRECATED  STATUS
cluster-api-ubuntu-1804-v1-15-3-1572994348  comac  capi-ubuntu-1804-k8s-v1-15                 READY
```

### Configure firewall rules for OMEC
Add firewall rule to your VPC network to allow communications between OMEC control plane in the cloud and user plane in the Edge. If `eNB` CU is located in the cloud, only open UDP port `30021`. If both `eNB` CU and RU are located in the Edge, you'll need to open `SCTP` port `36412` as well(just simply open all).


```shell
$ gcloud compute firewall-rules create allow-all --network=default --action=allow --direction=ingress --rules=all
$ gcloud compute firewall-rules list
NAME                                NETWORK  DIRECTION  PRIORITY  ALLOW                         DENY  DISABLED
allow-all                           default  INGRESS    1000      all                                 False
default-allow-icmp                  default  INGRESS    65534     icmp                                False
default-allow-internal              default  INGRESS    65534     tcp:0-65535,udp:0-65535,icmp        False
default-allow-rdp                   default  INGRESS    65534     tcp:3389                            False
default-allow-ssh                   default  INGRESS    65534     tcp:22                              False
```

# Create management K8S cluster with Kind
```shell
$ cat > kind-cluster-with-extramounts.yaml <<EOF
kind: Cluster
apiVersion: kind.sigs.k8s.io/v1alpha3
nodes:
- role: control-plane
  extraMounts:
    - hostPath: /var/run/docker.sock
      containerPath: /var/run/docker.sock
EOF

$ kind create cluster --config ./kind-cluster-with-extramounts.yaml --name clusterapi
$ kind get clusters
clusterapi

# Check if the management cluster is installed successfully
$ export KUBECONFIG="$(kind get kubeconfig-path --name="clusterapi")"
$ kubectl cluster-info
Kubernetes master is running at https://127.0.0.1:51537
KubeDNS is running at https://127.0.0.1:51537/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
```

# Create K8S cluster manifests
### Generate manifests
```shell
$ git clone https://github.com/kubernetes-sigs/cluster-api-provider-gcp.git
$ export GOOGLE_APPLICATION_CREDENTIALS=/Users/hyunsun/Work/clusterapi/comac-8f4fd71c622e.json
$ export GCP_REGION=us-west1
$ export GCP_PROJECT=comac
$ export CLUSTER_NAME=comac
$ export KUBERNETES_VERSION=v1.15.3
$ cd cluster-api-provider-gcp/
$ ./examples/generate.sh
$ ll examples/_out/
total 328
drwxrwxr-x 2 hyunsun hyunsun   4096 Nov  4 03:02 ./
drwxrwxr-x 7 hyunsun hyunsun   4096 Nov  4 03:00 ../
-rw-rw-r-- 1 hyunsun hyunsun    480 Nov  4 03:00 cluster.yaml
-rw-rw-r-- 1 hyunsun hyunsun  11924 Nov  4 03:00 controlplane.yaml
-rw-rw-r-- 1 hyunsun hyunsun   4340 Nov  4 03:00 machinedeployment.yaml
-rw-rw-r-- 1 hyunsun hyunsun 295732 Nov  4 03:00 provider-components.yaml

# Generate control plane with COMAC specific configs
$ cd examples/_out
$ cat >> kustomizecomac.yaml << EOF
apiVersion: bootstrap.cluster.x-k8s.io/v1alpha2
kind: KubeadmConfig
metadata:
  name: ${CLUSTER_NAME}-controlplane-0
spec:
  clusterConfiguration:
    apiServer:
      extraArgs:
        feature-gates: SCTPSupport=True
        service-node-port-range: 2000-36767
    scheduler:
      extraArgs:
        feature-gates: SCTPSupport=True
---
apiVersion: bootstrap.cluster.x-k8s.io/v1alpha2
kind: KubeadmConfig
metadata:
  name: ${CLUSTER_NAME}-controlplane-1
spec:
  clusterConfiguration:
    apiServer:
      extraArgs:
        feature-gates: SCTPSupport=True
        service-node-port-range: 2000-36767
    scheduler:
      extraArgs:
        feature-gates: SCTPSupport=True
---
apiVersion: bootstrap.cluster.x-k8s.io/v1alpha2
kind: KubeadmConfig
metadata:
  name: ${CLUSTER_NAME}-controlplane-2
spec:
  clusterConfiguration:
    apiServer:
      extraArgs:
        feature-gates: SCTPSupport=True
        service-node-port-range: 2000-36767
    scheduler:
      extraArgs:
        feature-gates: SCTPSupport=True
EOF

$ cat >> kustomization.yaml << EOF
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
bases:
  - https://github.com/kubernetes-sigs/cluster-api-provider-gcp/examples/controlplane
patchesStrategicMerge:
  - kustomizecomac.yaml
EOF

$ kustomize build . | envsubst > controlplane.yaml
```

### Create cluster
**Create provider components**
```shell
$ kubectl create -f provider-components.yaml
$ kubectl get po --all-namespaces | grep -Ev kube-system
NAMESPACE     NAME                                               READY   STATUS    RESTARTS   AGE
capg-system   capg-controller-manager-56df79b9f9-qkscc           1/1     Running   0          13s
capi-system   capi-controller-manager-7b68d7945f-kz88g           1/1     Running   0          13s
```

**Create cluster object**
```shell
$ kubectl create -f cluster.yaml
cluster.cluster.x-k8s.io/comac created
gcpcluster.infrastructure.cluster.x-k8s.io/comac created

$ kubectl get clusters
NAME    PHASE
comac   Provisioned
```

**Create control plane (K8S master nodes)**
```shell
$ kubectl create -f controlplane.yaml
kubeadmconfig.bootstrap.cluster.x-k8s.io/comac-controlplane-0 created
machine.cluster.x-k8s.io/comac-controlplane-0 created
gcpmachine.infrastructure.cluster.x-k8s.io/comac-controlplane-0 created

# Check if the machine is provisioned
$ kubectl get machines
NAME                   PROVIDERID                                       PHASE
comac-controlplane-0   gce://hstest01/us-west1-a/comac-controlplane-0   Provisioned

# Fetch the kubeconfig for the new cluster
$ kubectl --namespace=default get secret/comac-kubeconfig -o json \
 | jq -r .data.value \
 | base64 --decode \
 > ./comac.kubeconfig

# Check pod status in kube-system
# core-dns is in pending status until CNI is installed
$ kubectl --kubeconfig=./comac.kubeconfig get pod -n kube-system
NAME                                                                          READY   STATUS    RESTARTS   AGE
coredns-5644d7b6d9-5tcwp                                                      0/1     Pending   0          4m35s
coredns-5644d7b6d9-cjn9s                                                      0/1     Pending   0          4m35s
etcd-comac-controlplane-0.us-west1-a.c.hstest01.internal                      1/1     Running   0          4m54s
kube-apiserver-comac-controlplane-0.us-west1-a.c.hstest01.internal            1/1     Running   0          4m34s
kube-controller-manager-comac-controlplane-0.us-west1-a.c.hstest01.internal   1/1     Running   0          4m15s
kube-proxy-mv9rr                                                              1/1     Running   0          4m35s
kube-scheduler-comac-controlplane-0.us-west1-a.c.hstest01.internal            1/1     Running   0          4m12s

# Install CNI - Calico
$ kubectl --kubeconfig=./comac.kubeconfig apply -f https://docs.projectcalico.org/v3.8/manifests/calico.yaml
$ kubectl --kubeconfig=./comac.kubeconfig get pod -n kube-system
NAME                                                                          READY   STATUS    RESTARTS   AGE
calico-kube-controllers-55754f75c-pmsnk                                       1/1     Running   0          2m7s
calico-node-84gpk                                                             1/1     Running   1          2m7s
coredns-5644d7b6d9-5tcwp                                                      1/1     Running   0          7m50s
coredns-5644d7b6d9-cjn9s                                                      1/1     Running   0          7m50s
etcd-comac-controlplane-0.us-west1-a.c.hstest01.internal                      1/1     Running   0          8m9s
kube-apiserver-comac-controlplane-0.us-west1-a.c.hstest01.internal            1/1     Running   0          7m49s
kube-controller-manager-comac-controlplane-0.us-west1-a.c.hstest01.internal   1/1     Running   0          7m30s
kube-proxy-mv9rr                                                              1/1     Running   0          7m50s
kube-scheduler-comac-controlplane-0.us-west1-a.c.hstest01.internal            1/1     Running   0          7m27s

# Confirm that the node is Ready
$ kubectl --kubeconfig=./comac.kubeconfig get nodes
NAME                                                  STATUS   ROLES    AGE   VERSION
comac-controlplane-0.us-west1-a.c.hstest01.internal   Ready    <none>   14m   v1.16.2
```

### Create worker nodes
```shell
$ kubectl create -f machinedeployment.yaml
kubeadmconfigtemplate.bootstrap.cluster.x-k8s.io/comac-md-0 created
machinedeployment.cluster.x-k8s.io/comac-md-0 created
gcpmachinetemplate.infrastructure.cluster.x-k8s.io/comac-md-0 created

# Check if a new machine is added
$ kubectl get machines
NAME                          PROVIDERID                                       PHASE
comac-controlplane-0          gce://hstest01/us-west1-a/comac-controlplane-0   Running
comac-md-0-7f5d5466c6-hfzrd   gce://hstest01/us-west1-a/comac-md-0-4xzgv       Running

# Wait until the nodes are ready
$ kubectl --kubeconfig=./comac.kubeconfig get nodes
NAME                                                  STATUS   ROLES    AGE    VERSION
comac-controlplane-0.us-west1-a.c.hstest01.internal   Ready    master   13m    v1.16.2
comac-md-0-4xzgv.us-west1-a.c.hstest01.internal       Ready    <none>   101s   v1.16.2
```

# Install CORD and COMAC
### Install Helm to the new cluster
```shell
$ cat >> helm-rbac.yaml << EOF
apiVersion: v1
kind: ServiceAccount
metadata:
  name: tiller
  namespace: kube-system
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: tiller
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
  - kind: ServiceAccount
    name: tiller
    namespace: kube-system
EOF

$ kubectl --kubeconfig=./comac.kubeconfig create -f helm-rbac.yaml
$ helm --kubeconfig=./comac.kubeconfig init --service-account tiller
```

### Install COMAC charts
```shell
# Add incubator and cord helm repo
$ helm --kubeconfig=./comac.kubeconfig repo add incubator https://kubernetes-charts-incubator.storage.googleapis.com/
$ helm --kubeconfig=./comac.kubeconfig repo add cord https://charts.opencord.org
$ helm --kubeconfig=./comac.kubeconfig repo list
NAME     	URL
stable   	https://kubernetes-charts.storage.googleapis.com
local    	http://127.0.0.1:8879/charts
incubator	https://kubernetes-charts-incubator.storage.googleapis.com/
cord     	https://charts.opencord.org

# Create values file for your COMAC deployment
$ cat >> override-values.yaml << EOF
# omec-control-plane chart override values
resources:
  enabled: false
cassandra:
  config:
    cluster_size: 1
    seed_size: 1
config:
  spgwc:
    dpComm:
      # SPGWU in Edge access information
      addr: [Edge node IP]
      port: 30022
    cpComm:
      nodePort:
        enabled: true
        port: 30021

# cord-platform override values
etcd-operator:
  enabled: false
logging:
  enabled: false

# comac unbrella chart override values
seba-services:
  enabled: false
mcord-services:
  fabric:
    enabled: false
  progran:
    enabled: false
EOF

# Install cord-platform, comac and omec-control-plane
$ helm install --kubeconfig=./comac.kubeconfig --values override-values.yaml --name cord-platform cord/cord-platform
$ helm install --kubeconfig=./comac.kubeconfig --values override-values.yaml --name comac cord/comac
$ helm install --kubeconfig=./comac.kubeconfig --values override-values.yaml --namespace omec --name omec-control-plane cord/omec-control-plane
```

# Remove cluster
```shell
# Delete worker node
$ kubectl delete md comac-md-0
machinedeployment.cluster.x-k8s.io "comac-md-0" deleted

# Delete cluster
$ kubectl delete cluster comac

# Delete management cluster
$ kind delete clusters --name=clusterapi
```

# References
* https://github.com/kubernetes-sigs/cluster-api-provider-gcp/blob/master/docs/prerequisites.md
* https://cluster-api.sigs.k8s.io/user/quick-start.html
* https://github.com/kubernetes-sigs/cluster-api/tree/master/bootstrap/kubeadm