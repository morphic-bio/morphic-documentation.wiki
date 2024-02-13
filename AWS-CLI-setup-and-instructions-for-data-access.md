1. [Setup AWS CLI](#1-setup-aws-cli)
2. [Configure](#2-configure)
3. [List objects in the bucket](#3-list-objects-in-the-bucket)
4. [Download an object from the bucket to home directory](#4-download-an-object-from-the-bucket-to-home-directory)


## 1. Setup AWS CLI

Windows

**1. Install AWS CLI**

Download the AWS CLI installer for Windows from the official AWS CLI website: AWS CLI Installation - Windows

Run the downloaded installer and follow the installation wizard.

**2. Check if AWS CLI is Installed**

Open a Command Prompt or PowerShell window and type the following command to verify that the AWS CLI has been installed:

`aws --version `

This should display the installed version of the AWS CLI, confirming that the installation was successful.

**3. Configure AWS CLI**

After installing the AWS CLI, you need to configure it with your AWS access key, secret key, default region, and output format.

Open a Command Prompt or PowerShell window and type:

`aws configure `

Follow the prompts to enter your AWS access key, secret key, default region, and output format. These credentials should have the necessary permissions to access the AWS services you plan to interact with.

**4. Verify Configuration**

To verify that the AWS CLI is configured correctly, you can use the following command:

`aws s3 ls s3://morphic-bio-data-release`

## 2. Configure

1. `aws configure`
2. Enter the provided access key when prompted.
3. Enter the provided secret key when prompted.
4. Enter default region –> eu-west-2.
5. Enter data format -> json.
6. Test -> `aws s3 ls s3://morphic-bio-data-release`

## 3. Configure

List objects in the bucket

`aws s3 ls s3://morphic-bio-data-release`



