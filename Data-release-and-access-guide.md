This guide is for the members of the MorPhiC consortium who would like to access the MorPhiC-generated datasets. The access to the data contents depends on the level of permissions the user has previously obtained within the MorPhiC consortium primarily by signing the Data Use Agreement (DUA). 

The datasets (data files and related metadata) produced by MorPhiC are stored on Amazon S3 cloud storage in a folder-like setup, with each dataset organised as a folder. The data access is offered via the AWS Command Line Interface (AWS CLI), a tool for managing AWS services. The user will need to follow four simple steps for initiating data downloads.

The first step is to install the AWS CLI on your organisation’s server. The next step involves configuring the installed AWS CLI using the credentials provided by DRACC. This will allow the AWS CLI to connect securely to the MorPhiC data folders kept in S3. Once the installation and configuration is successful, the user will be able to view the dataset folders, list the folder contents and copy the contents to their local server using simple commands (like ls, cp)

If you would like to access the data and request credentials, please contact DRACC team through our dedicated Slack channel - #data-helpdesk or through our email helpdesk@morphic.bio. Similarly, kindly contact the DRACC team if you would like to have training using the AWS CLI utilities. 

Please follow the following guide for detailed instructions on the AWS CLI setup, installation and configuration, and dataset downloads.

* [[Data access instructions from S3 using AWS CLI]]