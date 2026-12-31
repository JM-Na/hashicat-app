# HashiCat on AWS · SWEAT workshop page

This exercise uses the HashiCorp HashiCat Terraform workshop to deploy a SWEAT test page on EC2. The page displays a [local image](files/ex.jpg) and uses the `prefix` variable in its greeting.

## Inspect the configuration

From the repository root, initialize Terraform and check the configuration.

```sh
terraform init
terraform validate
```

To preview the AWS resources, copy [terraform.tfvars.example](terraform.tfvars.example) to `terraform.tfvars`. Set a lowercase `prefix` and the AWS `region` you intend to use. With AWS credentials configured, run `terraform plan`. Check the network and security group rules in [main.tf](main.tf) before applying any changes.

## How the page reaches EC2

1. [main.tf](main.tf) defines the VPC, subnet, internet gateway, route table, security group, EC2 instance and Elastic IP.
2. The file provisioner copies [files/](files/) to the instance. The remote command passes the prefix to [deploy_app.sh](files/deploy_app.sh), which writes the SWEAT page and references `ex.jpg`.
3. [outputs.tf](outputs.tf) defines `catapp_url` and `catapp_ip` for the deployed instance.

The [input variables](variables.tf) describe the configuration. The [exercises](exercises/) and [Sentinel policies](policies/) accompany the original workshop.
