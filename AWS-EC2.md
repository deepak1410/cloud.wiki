## EC2 : Elastic Compute Cloud

***
	
* It is a webservice which provides re-sizable compute capacity in the cloud.	
* It provides developers tools to build failure resilient applications and isolate themselves from common failure scenarios.	
* EC2 options:-
   + On Demand: Allow to pay a fixed rate per hour(for windows) per seconds(for Linux) with no commitment
   + Reserved: Servered for a period of time but given on some discounts
   + Spot: Enable to bid. Good when there is flexible start and end time.
   + Dedicated Hosts: Physical EC2 server dedicated for your use. Useful for regulatory requirements that may not support multi-tenancy. Great for licensing which doesn't support multi-tenancy and cloud deployments. can be purchased on-demand/reserved.
 * EC2 Types Anagram: DR MC GIFT PX
   
### EBS	
* EBS allows you to create storage volumes and attach them to EC2 cloud. Once attached, you can create a file system on top of these volumes, run a db/OS/application or use them in any other way you would use a block device. It is similar to disk attached to VM. They are placed in specific AZ from where it is automatically replicated to protected from failure. 	
	
* EBS Volume Types:-
   + SSD, General purpose(GP2): Upto 10000 IOPS
   + SSD, Provisioned IOPS-101 : More than 10000 IOPS
   + HDD, Throughput Optimized - ST1 - Frequently accessed workload
   + HDD, Cold SC1 - Less frequently accessed data
   + HDD, Magnetic-standard-cheap, infrequently accessed storage
* You can not mount 1EBS volume to multiple EC2 instances, instead use EFS. This is just like a hard-disk can not be connected to multiple laptops at a time. 

* EC2 instance and corresponding volumes(EBS) can not be in 2 different Availability zone.
* By terminating EC2 instance, EBS is not deleted. EBS has to delete separately.
* We can modify all the types of EBS except magnetic EBS.
* The way to move EC2 Volume from one AZ to another is by creating a snapshot and by creating an AMI from the snapshot or by directly creating AMI from the EC2 then move to separate AZ.
* Snapshots exist on S3 and they are point in time copies of volumes.
* AMI can be created from both Volumes and Snapshots
* Snapshots of encrypted volumes are encrypted automatically and vice versa with volumes restored from encrypted snapshots.
* Snapshots can be made public and can be made to be used by any other account.
* You can share snapshots but only if they are un-encrypted because encryption key is tied to your AWS account.

## EC2 Instance related  
	
* Important for test:-
  + Difference between On-Demand, Spot, Reserved and Dedicated Hosts.
  + Remember the spot instances:-
    - If you terminate the instance, you pay for the hour. If aws terminates the spot instance, you get the hours in which it was terminated in free.
	
=> Some-Terminologies:-
  -> Security Group: Virtual Firewall
  -> Volume: Virtual Hard-disk : It exists on EBS.
  -> Root device volume: This is where actual OS is installed. Similar to C: drive in windows.
  -> AMI: Amazon Machine Images
  
=> AWS EC2 status check are of 2 types:-
   -> System Status Check: Checks the AWS system required to run the instance and function properly
   -> Instance Status Check: Checks and monitor the Network and Software configuration for the instance 

=> Using Amazon default root volume you can not encrypt the volume.	
=> Termination protection of EC2 instance is Off by default.You must turn it ON.	
=> On an EBS backed instance, the default action is for the root EBS volume to be deleted when the instance is terminated.	
=> EBS root volume of default AMI's can not be encrypted.This can be done by 3rd party tool like bitlocker, or by API or using aws console or while creating the API's. 
=> Additional voume can be encrypted.
	
---------------------------Security Group Basics--------------------------------	
=> Security Group is a virtual firewall and controlling traffic imcoming to your instances.	It is a 1st level of defence system for your instance.
=> One EC2 instance can be associated with multiple security group.
=> All inbound traffics(like HTTP, HTTPS, etc) are blocked by default and all outbound traffics are allowed by default.
	
=> Any change in security group, e.g. Delete any inbound rule takes in effect immediately. Deleting outbound rule doesn't make any difference as it automatically add outbound rules.
	
=> For security group only option is to allow the specified port numbers. There is no option to deny.	
=> Security groups are STATEFUL	
   -> If you create an Inbound rule allowing traffic in, that traffic is automatically allowed back out again. 	
=> You can't block specific IP addresses using security groups, instead use Network Access control Lists.  	

-----------------------Deploy and start a web server on EC2---------------------
=> Commands: 
	-> yum update -y ->> Update the security
	-> sudo su ->> Make yourself root user 	
	-> yum install httpd -y ->> Install Apache 
	-> cd /var/www/html ->> Change directory to html 
	->nano index.html ->> Create a file index.html //Create this file and edit in it.
	->Ctrl+X (Exit) Press Y to save Then Hit Enter.
	->service httpd start : Start tomcat
	-> Copy and paste the public IP address in browser and it will show the page created.
	->service httpd status : Check the staus of tomcat
	->chkconfig httpd on ->> This is to make sure apache instance is always running when we re-start ec2 instance 
	
	->rm -rf fileName ->> This is to delete a file
	->echo "some content" > filename ->> This is to write content to a file
	
	
	
------------------------Raid, Volume and Snapshots--------------------------------	
=> RAID:- Redundant Array of Independent Disks. This is collection of volumes
=> How can I take snapshot of RAID array:- Stop the app from writing to disk and then flush all the caches to disk.
	a) Freeze the file-system b) Unmaount the RAID array c) Shut down associated EC2 instances 
	
-----------------------AMI Types : EBS vs Instance Store-----------------	
=> AMIs depends on following things:- OS, Architecture, Root Device types(EBS, Instance Store) 
=> Go to EC2 -> Launch Instance -> Commmunity AMIs 	
=> Only one additional instance volume can be attached however multiple EBS volumes can be attached. 
=> With instance store, we can not stop the instance(we can only reboot and terminate) but we can do stop with EBS volume.[critical difference]. Hence EBS volume is more available than instance store because if underlined host is failed then you will loose the data.
=> EBS backed instance can be stopped. You will not loose data if instance is stopped.	
=> All AMIs are categerized as: Either backed by EBS or backed by instance store(Ephemeral Storage).
=> EBS volume created from amazon EBS snapshot. Instance store volume created from template stored in Amazon S3.	
=> By default both root volumes will be deleted on termination. However with EBS you can tell amazon to keep it.
  
-----------------------------Elastic Load Balancer------------------------------	
=> There are 3 types of Load Balancer:-
	a) Application Load Balancer 
	b) Network Load Balancer
	c) Classic Load Balancer (Created in Lab: MyclassicELB-1101234320.ap-south-1.elb.amazonaws.com)
	
=> Once an ec2 instance is out of service, your ec2 load balancer will not send traffic to ec2 instance. 	
=> Elastic load balancer doesn not have pre-defined IP address. They are resolved using DNS names only.	
=> Load Balancer can have multiple subnets where One subnet = One Az
=> Instances monitored by ELB are reported as: InService, or OutofService 	
=> Health checks check the health of instance by talking to it 
	
*****Study Different type of Load Balancers(Application, Network, Classic)****

-----------------------------------CloudWatch-EC2--------------------------------	
=> Metrices available by default for EC2 instance:- CPU related, DISK related, Network related, StatusCheck related 	
=> By default Standard monitoring = 5 minutes, Detailed monitoring = 1 minute 	
=> Things we can do with Cloudwatch:- 	
 -> Dashboard: Create monitoring dashboard to see what is happening with your AWS environment 	
 -> Alarm: Create alarm which notifies when any threshold hits.
 -> Event: Events help to respond to state changes in your aws resources. 
 -> Log: Create logs by installing agent 
	
----------------------------AWS Command Line EC2 Lab---------------------------------
=> Create a user and give it admin access.
=> login to aws CLI and enter following commands:
	-> aws s3 ls : To see all our buckets 
	-> aws configure : To configure a user if already not done. Provide all the values for configuring new user  
--> To see where the credentials have been stored:-
	-> cd ~ : Move to home directory
	-> ls : See the list of directory 
	-> cd .aws : .aws is hidden directory there
	-> ls : 2 files config and credentials would be there where credentials file contains the crednetials. 
Note: This means Loosing the Private key can enable a hacker to SSH using the commandLine and access these key and access the account.

--> Command to view the status of all terminated/running instances in commandLine:- aws ec2 describe-instances
--> To terminate an instance from commandLine: terminate instances --instance-ids #INSTANCE-ID
	
---------------------------Identity Access Management Lab---------------------------------	
=> Different types of Roles:-
 -> AWS service Role:              Roles for various services offered by Amazon 
 -> AWS service Linked Role:       Roles for amazon Lex(Bot) 
 -> Cross Account access Role:	   Role for cross account resources   
 -> Identity Provider Access Role: Role for access from FB, Google account, etc   
	
=>Note: Whenever you create a role, it is created globally. i.e. Orogin can not be changed. 	
=>Lab: Created a role with AmazonS3FullAccess policy and applied on ec2 instance. Login to ec2 instance from CLI and able to view all s3 buckets by running the command: aws s3 ls

---------------------------S3 CLI and Region Lab------------------------------------------
=> To copy files from one S3 bucket to another S3 bucket (may not be in same region) use following command:-
 -> aws s3 cp --recursive s3://BUCKET-NAME	DIRECTORY-NAME(e.g. /home/ec2-user) 
	(Note: Without region sometimes it can give error. Hence as a best practive use below one always.)
 -> aws s3 cp --recursive s3://BUCKET-NAME	DIRECTORY-NAME --region REGION-NAME 	
	
	
-------------------------------Bash Scripting Lab----------------------------------------	
=> Bash script is a list of AWS command line which runs when EC2 instance first starts up.	
=> Bash script can be used to automate ec2 web server deployment:-
  -> The scripts are copied in the EC2 Configure instance -> Advanced details and script starts with:-
	   #!/bin/bash
	
=> Command to view the metadata:
  -> curl http://169.254.169.254/latest/meta-data/ 
  Note: above command will return list of meta-data options which can be further used for getting that metadata.
	E.g.-> curl http://169.254.169.254/latest/meta-data/public-ipv4
	
	
-----------------------------Launch Configuration and Auto Scaling Group-----------------------	
=> Before creating Auto-scalling group, creation of Launch configuration is required.	
	
---------------------------EC2 Placement Group--------------------------------
=> It is a logical grouping of instances within a single AZ. can't spread accross multiple AZ.
=> Placement Groups are recommended for applications that benefit from low network latency and high network throughput or both.
basically for 10GBPS network.	
=> Only certain types of instances can be launched in a placement group: Compute optimized, GPU, memory optimized, Storage Optimized.
=> Placement groups can't be merged.
=> You can't move an existing instance into a placement group. You can create an AMI from the existing instance and then launch a new instance from the AMI into a placement group.	
	
-----------------------------EFS Concepts and Lab----------------------------------------	
=> Amazon EFS(Elastic File System) is a file storage service for Amazon EC2 instances. With Amazon EFS, storage capacity is elastic, growing and shrinking automatically as you add/remove files. 	
=> One EBS can not be mounted to 2 EC2 instances but one EFS can be mounted to 2 EC2 instances.	
=> Supports the Network File System V4 protocol(NFSv4)	
=> You only pay for storage you use. No pre-provisioining is required.	
=> Can support thousands of concurrent NFS connections.
=> Data is stored acaross multiple AZ's within a region.
=> Like S3, it has Read after write consistency however unlike S3 it is Block based storage.	
=> Instances connect to a file system by using a network interface called a mount target. Each mount target has an IP address, which we assign automatically or you can specify.
=> EC2 instances and their EFS volumes must be in same security groups.	
=> With EFS you can set restriction at file level or at directory level.
=> EFS is currently available in some regions.
=> To attach EFS with EC2 instance, it should be mount to EC2 using CLI. The command can be copied from amazon console.	
	
------------------------------Lambda------------------------------------------	
=> Datacenter -> IAAS -> PAAS -> Containers -> ServerLess
=> Problem with Infrastructure as service is It was still running on VM and physical machines so managing that was required.    
	-> Hence Amazon came out with Platform as a service where you can just upload the code and amazon does rest of things for you but still people has to manage OS. 
	-> Hence containerization came into picture which was lightweight. But people still have to deploy the container on some server and make sure it is running and scalling.

=> AWS Lambda is a compute service where you can upload your code and create a Lambda function.
=> One Lambda expression can call another. Lambda scales out(not up) automatically.
=> Lambda functions are independent.
=> AWS Services which are serverless are S3, API Gateway, Lambda, DyanamoDB. EC2 is not serverless.
=> Pricing: 
	-> Number of Requests: First 1 million requests are free. $0.20 per million requests thereafter.	
	-> Duration: $0.000001667 for every GB-secon used. Don't remember the value it may change. There is a threshold on duration. One function can not execute more than 5 minutes. If it does then you will have to split the function in multiple functions.
=> Advantages:-
	-> No server
	-> Continuous Auto Scalling
	-> Super super super cheap	
=> Architectures can go extremely complicated. AWS-Xray allows you to debug what is happening.
	
-------------------------------Lambda Lab----------------------------------------	
=> While creating the lambda function, the name of handler should be FILE-NAME.FUNCTION-NAME	
=> Create a Lambda function then create trigger for it. This will create an arn(amazon resource name)
=> Click on the created API gateway link to open the API gateway. API gateway basically proxy to the lambda function  
=> Configure the lambda function and save it and then deploy the lambda function.
=> After deployment one service endpoint will be generated which can be used to invoke the Lambda function.
=> To create a domain name go to route53 and resgister domain. 


---------------------------------Poly with API Gateway---------------------------------------
=> CORS(Cross Origin Resource Sharing):- This method enables invoking an API from a website with different hostname. 

*******************************Practice Poly + API Gateway + Alexa skill-set*************************