Welcome to the ibmcloud-mzr-vpc-template wiki!

To use this template, do the following:

1. Create a new repository using this template

![Create repo from template](https://dsc.cloud/quickshare/Shared-Image-2023-06-22-12-43-55.png)

 > Make sure to select the `Include all branches` option:

![](https://dsc.cloud/quickshare/Shared-Image-2023-06-22-13-34-38.png)

2. Clone the new repository and select the branch you want to use (`base`, `bastion`, `landing-zone`)

    ```shell 
    git clone https://github.com/<your_github>/ibmcloud-mzr-vpc-template.git
    cd ibmcloud-mzr-vpc-template
    git checkout <branch>
    ```

3. Copy `tfvars-example` to `terraform.tfvars` and update the values as needed. See [here](https://github.com/cloud-design-dev/ibmcloud-mzr-vpc-template/blob/main/INFO.md#inputs) for full list of variables.

4. Run `terraform init` to initialize the project

5. Run `terraform plan` to see what changes will be made

6. Run `terraform apply` to apply the changes

