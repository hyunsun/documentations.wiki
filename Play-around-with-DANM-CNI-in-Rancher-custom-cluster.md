## Prerequisites

* Rancher (`v2.5.1` is used in this test)
* Servers or VMs with Docker installed for a new custom K8S cluster (`v1.18.8` is used in this test)

## Prepare K8S cluster
Create a custom cluster with the following extra arguments added. If you're working with the existing cluster, you can also edit the cluster yaml and add the extra args.

```
    kube-controller:
      extra_args:
        cluster-signing-cert-file: /etc/kubernetes/ssl/kube-ca.pem
        cluster-signing-key-file: /etc/kubernetes/ssl/kube-ca-key.pem
```
Once the cluster is ready, I had to create a default CNI configuration for DANM from all cluster nodes to workaround `CNI operation for network:default failed with:CNI delegation failed due to error:Error delegating ADD to CNI plugin:calico because:OS exec call failed:no etcd endpoints specified` this warning. As a note, I choose `calico` as default CNI but any other CNIs should work.
 
```
# Run below commands from all cluster nodes
sudo cp /etc/cni/net.d/10-calico.conflist /etc/cni/net.d/10-calico.conf
sudo mv /etc/cni/net.d/10-calico.conflist /etc/cni/net.d/11-calico.conflist
sudo vi /etc/cni/net.d/10-calico.conf
{
  "name": "k8s-pod-network",
  "cniVersion": "0.3.1",
  "type": "calico",
  "log_level": "info",
  "datastore_type": "kubernetes",
  "nodename": "[node name]",
  "mtu": 1440,
  "ipam": {
      "type": "calico-ipam"
  },
  "policy": {
      "type": "k8s"
  },
  "kubernetes": {
      "kubeconfig": "/etc/kubernetes/ssl/kubecfg-kube-node.yaml"
  }
}
```

## Prepare DANM CNI images
DANM does not provide public image repository. I had to build the images and push them to my private image registry.

```
git clone github.com/nokia/danm
cd danm

# Fix KUBECTL_VERSION
vi scm/build/Dockerfile.install
ARG KUBECTL_VERSION=1.18.8

# Fix svcwatcher node selector to Rancher specific cluster label
vi integration/manifests/svcwatcher/svcwatcher_ds.yaml.tmpl
       nodeSelector:
-        "node-role.kubernetes.io/master": ""
+        "node-role.kubernetes.io/controlplane": "true"

# Build and push the images
TAG_PREFIX=my.private.registry/danm/ IMAGE_PUSH=true ./build_danm.sh
```

## Install DANM CNI
First, download the kubeconfig for the target cluster from Rancher and create an image pull secret for the private registry. Check out [this page](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/) for more detailed instructions.
```
kubectl create secret -n kube-system generic regcred \
    --from-file=.dockerconfigjson=/Users/hyunsun/Work/private-registry.json \
    --type=kubernetes.io/dockerconfigjson
```

I tried the [the installer job](https://github.com/nokia/danm/blob/master/deployment-installer-job.md) that DANM provides instead of following [the manual steps](https://github.com/nokia/danm/blob/master/deployment-guide.md). The overall deployment procedure with the installer was nice. It worked as expected and most of the troubles that I encountered were related to some Rancher specific cluster settings. So I recommend to try out the installer job unless you want to understand all the details of the deployment procedure.

Anyway, all I need to do to run the installer job was to edit `integration/install/danm-installer-config.yaml` this file.
```
default_cni_type: calico
default_cni_network_id: 10-calico
image_registry_prefix: my.private.registry/danm/
image_pull_secret: regcred
api_ca_cert: [root ca of the target cluster]
```
If you left `api_ca_cert` blank, the installer job would try to fetch it automatically but that option did not work for me and made `svcwatcher` keep crashing for `Unable to connect to the server: x509: certificate signed by unknown authority` this error as a result. And I tried give the root CA as `api_ca_cert` value and it worked.

As a note, kubeconfig that Rancher provides does not include `certificate-authority-data` field. I referenced `/etc/cni/net.d/calico-kubeconfig` this file from one of the cluster node to find `certificate-authority-data` and used the following command to get the final `api_ca_cert`.

```
echo [certificate-authority-data] | base64 -D
```

Lastly, edit `integration/install/danm-installer.yaml` file and provide the private image registry and the image pull secret name for the installer job pod, and run the following command to deploy the installer job.

```
kubectl apply -f integration/install
```

