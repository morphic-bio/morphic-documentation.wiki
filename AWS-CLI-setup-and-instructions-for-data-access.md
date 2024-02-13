1. [Setup AWS CLI](#1-setup-aws-cli)

    * [Windows](#windows)

    * [Linux](#linux)

    * [MacOS](#macos)

2. [Configure](#2-configure)
3. [List objects in the S3 bucket](#3-list-objects-in-the-s3-bucket)
4. [Download an object from the S3 bucket to home directory](#4-download-an-object-from-the-s3-bucket-to-home-directory)


## 1. Setup AWS CLI

### Windows

**1. Install AWS CLI**

Download the AWS CLI installer for Windows from the official AWS CLI website: [AWS CLI install and update instructions - Windows](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html#getting-started-install-instructions)

Run the downloaded installer and follow the installation wizard.

**2. Check if AWS CLI is Installed**

Open a Command Prompt or PowerShell window and type the following command to verify that the AWS CLI has been installed:

`aws --version `

This should display the installed version of the AWS CLI, confirming that the installation was successful.

**3. Configure AWS CLI**

After installing the AWS CLI, you need to configure it with your AWS access key, secret key, default region, and output format. Open a Command Prompt or PowerShell window and type:

`aws configure `

Follow the prompts to enter your AWS access key, secret key, default region, and output format. These credentials should have the necessary permissions to access the AWS services you plan to interact with.

**4. Verify Configuration**

To verify that the AWS CLI is configured correctly, you can use the following command:

`aws s3 ls s3://morphic-bio-data-release`

This command lists the content of the S3 buckets you have access to, helping confirm that your AWS CLI setup is working.

### Linux

**1. Install AWS CLI**

The installation method may vary depending on your Linux distribution. Here are commands for some popular package managers:

For Debian/Ubuntu: `sudo apt-get update sudo apt-get install awscli`

For Red Hat/Fedora: `sudo yum install aws-cli`

For other distributions or to install using `Python pip`, you can follow the instructions on the official AWS CLI website: [AWS CLI install and update instructions - Linux](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html#getting-started-install-instructions)

**2. Check if AWS CLI is Installed**

Open a terminal and type the following command to verify that the AWS CLI has been installed:

`aws --version`

This should display the installed version of the AWS CLI, confirming that the installation was successful.

**3. Configure AWS CLI**

After installing the AWS CLI, you need to configure it with your AWS access key, secret key, default region, and output format. In the terminal, type:

`aws configure`

Follow the prompts to enter your AWS access key, secret key, default region, and output format. These credentials should have the necessary permissions to access the AWS services you plan to interact with.

**4. Verify Configuration**

To verify that the AWS CLI is configured correctly, you can use the following command:

`aws s3 ls s3://morphic-bio-data-release`

This command lists the contents of the S3 buckets you have access to, helping confirm that your AWS CLI setup is working.

### MacOS

**1. Install AWS CLI**

You can install the AWS CLI on macOS using the Homebrew package manager. Open the Terminal and run the following commands:

`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)" brew install awscli` 

Alternatively, you can install it using Python pip:
`sudo pip3 install awscli `

**2. Check if AWS CLI is Installed**

Open a terminal and type the following command to verify that the AWS CLI has been installed:

`aws --version` 

This should display the installed version of the AWS CLI, confirming that the installation was successful.

**3. Configure AWS CLI**

After installing the AWS CLI, you need to configure it with your AWS access key, secret key, default region, and output format. In the terminal, type:

`aws configure`

Follow the prompts to enter your AWS access key, secret key, default region, and output format. These credentials should have the necessary permissions to access the AWS services you plan to interact with.

**4. Verify Configuration**

To verify that the AWS CLI is configured correctly, you can use the following command:

`aws s3 ls s3://morphic-bio-data-release`

This command lists the content of the S3 buckets you have access to, helping confirm that your AWS CLI setup is working.

## 2. Configure

1. `aws configure`
2. Enter the provided access key when prompted.
3. Enter the provided secret key when prompted.
4. Enter default region –> eu-west-2.
5. Enter data format -> json.
6. Test -> `aws s3 ls s3://morphic-bio-data-release`

## 3. List objects in the S3 bucket

List objects in the bucket

`aws s3 ls s3://morphic-bio-data-release`

## 4. Download an object from the S3 bucket to home directory

Syntax:

`aws s3 cp <s3_source_folder> <local_target_folder>`

Example command:

`aws s3 cp s3://morphic-bio-data-release/December-2023/JAX_RNAseq_ExtraEmbryonic/source/WT_3__Normoxia_GT23-11290_GGACTTGG-CGTCTGCG_S36_L001_R2_001.fastq.gz ./mnt/c/users/dgupta`




