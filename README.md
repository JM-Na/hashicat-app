# HashiCat on AWS · SWEAT workshop page

This repository adapts the HashiCorp HashiCat Terraform workshop. It provisions an EC2 web server and installs a SWEAT test page with a local image and a configurable greeting.

## How the page is deployed

1. [main.tf](main.tf) defines the VPC, subnet, internet gateway, route table, security group, EC2 instance and Elastic IP.
2. Terraform copies [files/](files/) to the VM. [deploy_app.sh](files/deploy_app.sh) writes the HTML page and uses the configured prefix in the greeting.
3. [outputs.tf](outputs.tf) defines `catapp_url` and `catapp_ip`.

## Inspect the configuration

From the repository root, run `terraform init` and `terraform validate`. To preview the AWS resources, copy [terraform.tfvars.example](terraform.tfvars.example) to `terraform.tfvars`, set a lowercase `prefix` and your AWS region, then run `terraform plan` with AWS credentials available. Review the security group rules in [main.tf](main.tf) before applying the plan.

The [exercises](exercises/) and [Sentinel policies](policies/) accompany the workshop.
