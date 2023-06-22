Welcome to the ibmcloud-mzr-vpc-template wiki!

To use this template, do the following:

- Create a new repository using this template

![Create repo from template](https://dsc.cloud/quickshare/Shared-Image-2023-06-22-12-36-10.png)

- Clone the new repository 

```shell 
git clone https://github.com/<your_github>/ibmcloud-mzr-vpc-template.git
cd ibmcloud-mzr-vpc-template
```

- Select the branch you want to use (`base`, `bastion`, `landing-zone`)

```shell
git checkout <branch>
```

- Copy `tfvars-example` to `terraform.tfvars` and update the values as needed. See [here](https://github.com/cloud-design-dev/ibmcloud-mzr-vpc-template/blob/main/INFO.md#inputs) for full list of variables.

- Run `terraform init` to initialize the project
- Run `terraform plan` to see what changes will be made
- Run `terraform apply` to apply the changes

