1. [Setup AWS CLI](#1-setup-AWS-CLI)
2. [Configure](#2-configure)
3. [List objects in the bucket](#list-objects-in-the-bucket)
4. [Download an object from the bucket to home directory](#download-an-object-from-the-bucket-to-home-directory)



## Setup AWS CLI

### Windows

**1. Install AWS CLI**

Download the AWS CLI installer for Windows from the official AWS CLI website: AWS CLI Installation - Windows

Run the downloaded installer and follow the installation wizard

**2. Check if AWS CLI is Installed**

Open a Command Prompt or PowerShell window and type the following command to verify that the AWS CLI has been installed:
`aws --version`

This should display the installed version of the AWS CLI, confirming that the installation was successful.

**3. Configure AWS CLI**

After installing the AWS CLI, you need to configure it with your AWS access key, secret key, default region, and output format.

Open a Command Prompt or PowerShell window and type:
`aws configure`
 
Follow the prompts to enter your AWS access key, secret key, default region, and output format.
These credentials should have the necessary permissions to access the AWS services you plan to interact with.

**4. Verify Configuration**

To verify that the AWS CLI is configured correctly, you can use the following command:

`aws s3 ls s3://morphic-bio-data-release`


## Configure

1. `aws configure`
2. Enter the provided access key when prompted.
3. Enter the provided secret key when prompted.
4. Enter default region – eu-west-2.
5. Enter data format (json).
6. Test -> `aws s3 ls s3://morphic-bio-data-release`


## List objects in the bucket

`aws s3 ls s3://morphic-bio-data-release`

## Download an object from the bucket to home directory

Syntax: 

`aws s3 cp <s3_source_folder> <local_target_folder>`

Example command: 

`aws s3 cp s3://morphic-bio-data-release/December-2023/JAX_RNAseq_ExtraEmbryonic/source/WT_3__Normoxia_GT23-11290_GGACTTGG-CGTCTGCG_S36_L001_R2_001.fastq.gz ./mnt/c/users/dgupta`

