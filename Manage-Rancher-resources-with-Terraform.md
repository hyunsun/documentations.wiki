## Prerequsites
* Rancher
* A running cluster in Rancher

## Install Terraform
```
$ brew install terraform
$ terraform version
Terraform v0.12.26
$ terraform -install-autocomplete
```

## Test Rancher2 provider
I'm going to create a project to a one of the cluster. Here is the current project list.
```
$ rancher projects c-pfwct
ID                NAME          STATE     DESCRIPTION
c-pfwct:p-4h68b   Default       active    Default project created for the cluster
c-pfwct:p-kf597   hwchiu-test   active    
c-pfwct:p-q9r9n   System        active    System project created for the cluster
```

Create Terraform configuration file named `main.tf`.
```
$ mkdir $HOME/terraform-rancher-test && cd $_
$ cat >> main.tf << EOF
provider "rancher2" {
  api_url    = ${RANCHER_API_URL}
  access_key = ${RANCHER_ACCESS_KEY}
  secret_key = ${RANCHER_SECRET_KEY}
}

resource "rancher2_project" "CordPlatform" {
  name = "CordPlatform"
  cluster_id = ${CLUSTER_ID}
}
EOF
```

Apply the configuration.
```
$ cd $HOME/terraform-rancher-test
$ terraform init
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
```
$ rancher projects c-pfwct
ID                NAME           STATE     DESCRIPTION
c-pfwct:p-4h68b   Default        active    Default project created for the cluster
c-pfwct:p-czwh4   CordPlatform   active    
c-pfwct:p-kf597   hwchiu-test    active    
c-pfwct:p-q9r9n   System         active    System project created for the cluster
```


## References
https://learn.hashicorp.com/terraform/getting-started/install.html
https://www.terraform.io/docs/providers/rancher2/index.html
https://github.com/terraform-providers/terraform-provider-rancher2