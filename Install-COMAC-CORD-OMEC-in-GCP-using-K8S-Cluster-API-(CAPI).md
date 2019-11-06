# Prepare GCP
* Create Service Account with Edit role: https://cloud.google.com/iam/docs/creating-managing-service-accounts#creating

* Create Cloud NAT gateway: https://cloud.google.com/nat/docs/using-nat#create_nat

# Prerequisites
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
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg | apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable”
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

# References
https://github.com/kubernetes-sigs/cluster-api-provider-gcp/blob/master/docs/prerequisites.md