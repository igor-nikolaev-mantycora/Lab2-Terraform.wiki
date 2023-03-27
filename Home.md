Welcome to the Lab2-Terraform wiki!

Lab 2 - Manage AWS Infrastructure 
with Terraform

Contents
Lab Evidence	2
Learning Goals	2
Pre-requisite	2
Introduction	2
Demonstrate Steps for standing up AWS Infrastructure using Terraform	2
Step 1: Download and configure Terraform on your local machine	4
Windows OS	4
Mac OS	4
Step 2: AWS Free Tier Account	6
Step 3: Install and Configure Visual Studio Code	7
Step 4: Source Control Management	8
Step 5: Terraform Structure	9
Step 6: Terraform Main	10
Step 7: Terraform Virtual Private Cloud (VPC) Module	12
Step 8: Terraform Compute Module	15
Step 9: Terraform Commands	17
Conclusion	19


 
Lab Evidence
Your report on this lab will be the basis for your grade.  The purpose of the report is to demonstrate to your instructor that you have completed the lab successfully and understood the material.  Please include the following screenshots as part of your evidence.
•	Terraform and AWS CLI command line outputs for version commands 
•	webserver-Public-URL and the URL assigned from the end of the Terraform apply output. Please do not include all of the output from apply, just the webserver-Public-URL value
•	The Cloud Computing Course webpage in your browser, including the address bar showing the URL
•	Provisioned Infrastructure as viewed through your AWS account, including the public IP of your webserver, under Instances.
A portion of the grade will be allocated to the quality of the report.  The report should be well formatted, concise and to the point.  
Learning Goals
Demonstrate and execute steps for managing AWS Infrastructure with Terraform.
Pre-requisite
•	Created AWS free tier accounts account (Check provided AWS instructions in Moodle - 02.Create AWS Free Tier Account.docx).https://github.com/
Introduction
You study during this week how Infrastructure as Code (IaC) works and how you can use Terraform as IaC tool. Let’s work through a scenario to manage AWS infrastructure using Terraform.
Demonstrate Steps for standing up AWS Infrastructure using Terraform
To accomplish this, you are going to follow these steps:
•	Step 1: Download and configure Terraform on your local machine
•	Step 2: AWS Free Tier Account
•	Step 3: Install and Configure Visual Studio Code
•	Step 4: Source Control Management
•	Step 5: Terraform Structure
•	Step 6: Terraform Main
•	Step 7: Terraform Virtual Private Cloud (VPC) Module
•	Step 8: Terraform Compute (EC2) Module
•	Step 9: Terraform Commands
 
Step 1: Download and configure Terraform on your local machine

You will use Terraform for multiple labs, so having a functioning Terraform environment will be critical to your success with these labs.  

Windows OS
•	Download Terraform [link](https://www.terraform.io/downloads.html) 
•	Configure Terraform on your local machine for your OS [link](https://learn.hashicorp.com/tutorials/terraform/install-cli?in=terraform/aws-get-started)
•	For Windows OS, please follow these instructions
o	Extract the zip file content to c:\terraform
 
o	Go to System Properties -> Environment Variables
 
o	In System Variables edit the Path
o	Select New and add c:\terraform
 
o	Now open Command Prompt (CMD) and type terraform --version
o	You should have the latest Terraform version 1.0.0 
 

Mac OS
For Mac OS, if you are running a newer Mac Book Pro M1 chip, you may have some challenges due to availability of a supported plugin from Hashicorp.   As new versions of plugins are released, we have seen that a working Mac version lag behind availability of versions for other operating systems.  
Please follow these instructions for Mac OS and if this is not working for you, please provide details of the problem (including chip details) on the Lab 2 discussion forum.
o	/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
o	export PATH=/opt/homebrew/bin:$PATH
o	brew tap hashicorp/tap
o	brew install hashicorp/tap/terraform
o	brew update
o	brew upgrade hashicorp/tap/terraform
o	terraform --version
•	If you have problems with the version of Terraform installed on your mac, you will see a message like this when you run terraform init
 
To resolve this issue, you need to remove the latest version installed by brew and move to a specific version, for which there is mac support.
This should just be a matter of getting a zip file from Hashicorp releases, as follows:
1.	Navigate to https://releases.hashicorp.com/terraform.
2.	Click on terraform_0.15.5
3.	Download the linked file terraform_0.15.5_darwin_amd64.zip to a folder
4.	Type the command unzip terraform_0.15.5_darwin_amd64.zip 
Archive:  terraform_0.15.5_darwin_amd64.zip
replace terraform? [y]es, [n]o, [A]ll, [N]one, [r]ename: y
inflating: terraform
5.	Type the command sudo mv terraform /usr/local/bin/
6.	Verify the terraform version terraform –version.  You should see Terraform v0.15.5
7.	If not, then you may need to do more to remove the latest version, including
a.	brew uninstall terraform
b.	brew remove terraform
c.	which terraform – to determine if terraform has remained, in which case you may need to find the terraform install and remove manually.
               
Step 2: AWS Free Tier Account
o	Create AWS Free Tier Account [link](https://aws.amazon.com/free/) (Follow the instructions provided in Moodle)
o	Create IAM Access Keys 
	Login to your AWS Account
	After you login go to the [link](https://console.aws.amazon.com/iam/home?#/security_credentials) 
	Select Access Keys 
 
	Click Create New Access. Keep these keys in a secure place (key vault if possible), never share it with anyone, and don’t lose it.
 
o	Download and install AWS CLI 
	AWS CLI for your OS [link](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html)
	Here is a demonstration for AWS CLI installation on Windows OS 
•	Download the latest version of the AWS CLI [link](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2-windows.html)
•	Install the AWS CLI MSI by following the instructions
•	After installation completion open Command Prompt (CMD) and type aws --version
•	You should have the latest AWS CLI version, greater than 2.2.8
  
	Here is a demonstration for AWS CLI installation on Mac OS 
•	curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg" 
•	After installation completion open terminal and type aws --version
•	You should have the latest AWS CLI version, greater than 2.2.8
o	
o	
o	
o	
o	
o	Configure the Access Keys 
	Open Command Prompt (CMD) and type aws configure
	Copy and paste the keys you saved from the previous steps
•	Access Key ID: blablablaxsekfnbhwfbkfbuers
•	Secret Access Key: blablablau3brfhvrjelngfjlvwehdbvgeddvhkb
•	Default region name: Press Enter (Leave it empty, you could specify a region if you would like)
•	Default output format: Press Enter (Leave it empty, you could specify an output format if you would like)
Step 3: Install and Configure Visual Studio Code
I prefer using Visual Studio Code (It is free and powerful), but you could use any other editor such as Atom, Notepad ++, Notepad, Vim, etc.
o	Download Visual Studio Code for your OS [link](https://code.visualstudio.com/download)
o	Quick overview of Visual Studio Code
	Why VS Code? [link](https://code.visualstudio.com/learn)
	Get started with Visual Studio Code [link](https://code.visualstudio.com/learn/get-started/basics)
	Extensions for Visual Studio Code [link](https://code.visualstudio.com/learn/get-started/extensions)
	Personalize Visual Studio Code [link](https://code.visualstudio.com/learn/get-started/personalize)
o	Once you download and installed Visual Studio Code. 
	Click on the marketplace extensions on left side circled in RED
	Search for HashiCorp Terraform extension
	Install it (Feel free to select and install other extensions if you would likes)
 
o	Now Open Lab3-Terraform in Visual Studio Code
	Download Terraform Code from Moodle
	Extract it to your local machine
	Open it in the Visual Studio Code File -> Open Folder -> locate the extract folder on your local machine
	You could also Save Workspace to add folders and projects later (Optional) File -> Save Workspace as & File -> Add Folder to WorkSpace

Step 4: Source Control Management
o	It is highly recommended to version your source code using your Git repository
o	Experiment with the code provided and enhance it following all the best practices you studied this week
 
Step 5: Terraform Structure
o	As you can see the code is modularized. 
 
o	You have main, outputs, and variables which calls and interact with vpc and compute modules 
o	As you will see the outputs of the vpc module will be used by the compute module 
o	Terraform executes code in files with .tf extension
o	Terraform looks for providers in the Terraform providers registry [link](https://registry.terraform.io/browse/providers)
 
Step 6: Terraform Main
o	Define terraform required providers in our case AWS and Terraform required version >= 0.15.5 (Remember you installed V1.0.0. Terraform can break between different versions)
	Understand Terraform Code
•	provider is a reserved key word
•	aws is the provider’s name
•	Inside the curly braces is the configuration parameters
 
o	The specified aws region in that case it is a variable provided in variables.tf with default region us-east-1.
 
o	This is the call for module vpc for deploying the AWS networking resources located under modules/vpc
 
o	This is the call for module compute for deploying AWS EC2 instances resources located under module/compute. 
 
These are the variables defined in variables.tf under compute module 
 
It depends on the outputs of vpc module located in module/vpc outputs.tf
 
o	Outputs.tf contains the EC2 public IP which is an output from the compute module and will be displayed once your resources provisioning completes using terraform plan
 


 
Step 7: Terraform Virtual Private Cloud (VPC) Module
o	The specified aws region in that case it is a variable provided in module/vpc variables.tf with default region us-east-1.
 
o	Get all available AZ's in VPC for this region in case you would like to deploy your resources to multiple Availability Zones (AZ's). we will be deploying to one AZ as you will see later in this code
	Understand Terraform Code
•	data is a reserved key word which fetch data
•	“aws_availability_zones” is the resource provided by Terraform provider (in that case AWS)
•	“azs” is the user provided arbitrary resource name
•	Inside the curly braces the data source arguments
 
o	Create a VPC. 
	Understand Terraform Code
•	resource is a reserved key word
•	“aws_vpc” is the resource provided by Terraform provider (in that case AWS)
•	“tf_vpc” is the user provided arbitrary resource name
•	Inside the curly braces is the resource configuration arguments
o	The CIDR block range for your VPC network
o	Enabling both dns and hostnames
o	Finally tagging the resource
 
o	Create Internet Gateway (IGW)
	Understand Terraform Code
•	To access the vpc id resource you use the resource provided by Terraform provider.the user provided arbitrary resource name.id (aws_vpc.tf_vpc.id)
 
o	Create Public route table
	This creates a public route table for your VPC through the previously created Internet Gateway. CIDR block 0.0.0.0/0 simply means any IP for 
 
o	Create Subnet
	Understand Terraform Code
•	element is a function which retrieve a single element from a list. In that case it retrieves first AZ index 0 from the list of AZs
	Creating a Subnet CIDR block 10.0.1.0/24 within the VPC CIDR block defined early
	Finally, we associate the subnet with the route table created early
 
o	Create Security Groups
	Here we create ingress and egress rules
	Ingress allows inbound traffic to your VPC from the internet on tcp ports 22 and 80, you could limit the traffic from specific CIDR instead of leaving it open for security 0.0.0.0/0 or even limit from specific IP address
	Egress allows access from the VPC to the outside world (any ports 0 and protocols -1)
 

 
Step 8: Terraform Compute Module
o	The specified aws region in that case it is a variable provided in module/compute variables.tf with default region us-east-1.
 
o	Get Linux AMI ID using SSM Parameter endpoint
	This AWS endpoint to get all the Amazon Machine Images (AMIs) in a region (In our case it is us-east-1 region defined in the variables.tf)
 
o	Template File
	Understand Terraform Code
•	file is a function that reads the content in a file at the given path (userdata.pl) and returns them as a string
 
o	userdata.pl
	This a straightforward Linux Bash script to update linux, install packages, deploy a static website, and start Apache http server (You may want to go back to the provided Linux premier)
 
o	Create and bootstrap webserver
	Understand Terraform Code
•	data.aws_ssm_parameter.webserver-ami.value this the value got from the SSM Parameter endpoint
•	instance_type it is very important not to change the value t2.micro to remain within the AWS free tier, otherwise you might encounter a cost and your credit card will be billed (Be Careful)
•	associate_public_ip_address=true this will associate a public IP address to the EC2 instance
•	[var.security_group] and var.subnets 
•	data.template_file.user-init.rendered renders a template from a template string 
 
 
Step 9: Terraform Commands
o	terraform init: Initialize a Terraform working directory
	Locate your working directory (Lab2-Terraform) and initialize terraform terraform init
 
o	terraform validate: Validate your terraform
 
o	terraform fmt: Rewrite’s config files to canonical format
o	terraform plan: Creates an execution plan for previewing your infrastructure. You could use -out option to save this plan
 
o	terraform apply: Provision terraform managed infrastructure. You must confirm by tying yes if you would like to continue and perform the actions described to provision your infrastructure resources
 
Now you can access the website from the Cloud Computing course using the URL provided in the output 
 
o	You can also login to your AWS account and see the provisioned infrastructure resources. You must select N.Virginia which is us-east-1 from the top right corner
 
 

 
o	Once you are done with the lab you must destroy the provisioned infrastructure resources to avoid any risks of encountering cost in the future.
o	terraform destroy: Destroy terraform managed infrastructure. You must confirm by tying yes
 
o	terraform state file: Store state about your managed infrastructure and configuration. In a real-world scenario, you want to keep this file safe and even store it in multiple locations (ex. AWS S3) 
 
Conclusion
Congrats on creating your first Infrastructure as Code (IaC) using Terraform!
