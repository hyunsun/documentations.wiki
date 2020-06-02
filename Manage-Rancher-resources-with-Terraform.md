## Prerequsites
* Rancher
* A running cluster in Rancher

## Install Terraform
```bash
$ brew install terraform
$ terraform version
Terraform v0.12.26
$ terraform -install-autocomplete
```

## Create a project to Rancher with Rancher2 provider
I'm going to create a project "CordPlatform" to a one of the cluster. Here is the current project list.
```bash
$ rancher projects c-pfwct
ID                NAME          STATE     DESCRIPTION
c-pfwct:p-4h68b   Default       active    Default project created for the cluster
c-pfwct:p-q9r9n   System        active    System project created for the cluster
```

Create Terraform configuration file named `main.tf` and variable file named `variables.tf`.
```bash
$ mkdir $HOME/terraform-rancher-test && cd $_
$ cat >> main.tf << EOF
terraform {
  required_version = ">= 0.12"
  required_providers {
    rancher2 = {
      version = ">= 1.8.3"
    }
  }
}

provider "rancher2" {
  api_url    = var.api_url
  access_key = var.access_key
  secret_key = var.secret_key
}

data "rancher2_cluster" "cluster" {
  name = var.cluster_name
}

resource "rancher2_project" "CordPlatform" {
  name = "CordPlatform"
  cluster_id = data.rancher2_cluster.cluster.id
}
EOF

$ cat >> variables.tf << EOF
variable "api_url" {
  description = "rancher api url"
}

variable "access_key" {
  description = "rancher api access key"
}

variable "secret_key" {
  description = "rancher api secret key"
}

variable "cluster_name" {
  description = "target cluster name"
}
EOF
```

Apply the configuration.
```bash
$ cd $HOME/terraform-rancher-test
$ terraform init

# set environment variables
# environment variable starts with "TF_VAR" is registered as Terraform variable
$ export TF_VAR_api_url=<your rancher url>
$ export TF_VAR_access_key=<access key>
$ export TF_VAR_secret_key=<secret key>
$ export TF_VAR_cluster_name=aether-test

$ terraform plan
Refreshing Terraform state in-memory prior to plan...
The refreshed state will be used to calculate this plan, but will not be
persisted to local or remote state storage.
------------------------------------------------------------------------
An execution plan has been generated and is shown below.
Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # rancher2_project.CordPlatform will be created
  + resource "rancher2_project" "CordPlatform" {
      + annotations               = (known after apply)
      + cluster_id                = "aether-test"
      + enable_project_monitoring = false
      + id                        = (known after apply)
      + labels                    = (known after apply)
      + name                      = "CordPlatform"
      + wait_for_cluster          = false

      + project_monitoring_input {
          + answers = (known after apply)
          + version = (known after apply)
        }
    }

Plan: 1 to add, 0 to change, 0 to destroy.

------------------------------------------------------------------------

Note: You didn't specify an "-out" parameter to save this plan, so Terraform
can't guarantee that exactly these actions 

$ terraform apply
Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value: yes

rancher2_project.CordPlatform: Creating...
rancher2_project.CordPlatform: Creation complete after 2s [id=c-pfwct:p-vwzlv]

Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```

Confirm that `CordPlatform` project is added.
```bash
$ rancher projects c-pfwct
ID                NAME           STATE     DESCRIPTION
c-pfwct:p-4h68b   Default        active    Default project created for the cluster
c-pfwct:p-czwh4   CordPlatform   active    
c-pfwct:p-q9r9n   System         active    System project created for the cluster
```

Remove the change.
```bash
$ terraform destroy
```

## Install an application to Rancher with Rancher2 provider
Edit `main.tf`
```
# Configure the Rancher2 provider to admin
terraform {
  required_version = ">= 0.12"
  required_providers {
    rancher2 = {
      version = ">= 1.8.3"
    }
  }
}
provider "rancher2" {
  api_url    = var.api_url
  access_key = var.access_key
  secret_key = var.secret_key
}

data "rancher2_cluster" "cluster" {
  name = var.cluster_name
}

resource "rancher2_project" "cord_platform" {
  name = "CordPlatform"
  cluster_id = data.rancher2_cluster.cluster.id
}

resource "rancher2_namespace" "cord-platform" {
  name = "cord-platform"
  project_id = rancher2_project.cord_platform.id
}

resource "rancher2_app" "prometheus" {
  catalog_name = "helm"
  name = "prometheus"
  project_id = rancher2_project.cord_platform.id
  target_namespace = rancher2_namespace.cord-platform.name
  template_name = "prometheus"
  template_version = "11.3.0"
  answers = var.prometheus
}
```

Edit `variables.tf`
```
variable "access_key" {
  description = "rancher api access key"
}

variable "secret_key" {
  description = "rancher api secret key"
}

variable "cluster_name" {
  description = "target cluster name"
}

variable "answers_prometheus" {
  description = "values for prometheus app"
}
```

Create `terraform.tfvars`
```
cluster_name = "aether-test"
answers_prometheus = {
    "alertmanager.enabled" = false
    "alertmanager.persistentVolume.enabled" = false
    "server.persistentVolume.enabled" = false
    "server.global.external_labels.datacenter" = "edge-aether-test"
}
```

Apply the change.
```bash
terraform plan
terraform apply
```

## Manage multiple similar environments
https://github.com/hyunsun/terraform-rancher

## References
https://learn.hashicorp.com/terraform/getting-started/install.html
https://www.terraform.io/docs/providers/rancher2/index.html
https://github.com/terraform-providers/terraform-provider-rancher2