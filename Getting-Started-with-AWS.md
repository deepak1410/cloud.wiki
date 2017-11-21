=================Data-Centers======================

=> Region = Geographical area :: It consists of 2 or more AZ(Availability zone)
=> AZ = Data center.
=> Edge Location = CDN endpoint or point of presence for cloudfront. This is the location where content is cached. They are not just read-only. One can write to them too. Objects are cached for the life of TTL(Time to Live: 24Days).

===============Services================================

------------Networking and Content Delivery-------------

=> VPC: Virtual Private Cloud 
=> Route53: Amazon's DNS service (here 53 is the DNS port): 
	Note: We register domain through route53

=> Cloud Front: It contains of edge location for data transfer
=> Direct connect: Connecting to aws directly using data cable instead of internet
	
=> EC2: Elastic compute cloud:- Virtual Machine in cloud that runs on AWS

=> EC2 Container service:-  This is for cloud container services: (Not in exam)

=> Elastic Beanstalk:- Upload the code in it and automatically it will do rest of the job. This is for Developers exam not for Architect exam 

=> Lightsail: provide simple way to deploy application on aws. (not in exam)

---------------------STORAGE------------------------------
=> S3:Simple storage service - A place where we can store any object in cloud 
=> Glacier:- Used for data archival and storage. Data stored here doesn't get accessed immediately but it takes 3-4hours.
=> EFS: Elastic File System: This is a file based storeage which one can share
=> Storage Gateway:- Way to connect s3 with own promised data storage 

EBS: Elastic Block storage 

------------------------Database-----------------------
=> RDS:- Relational Database service 
=> DynamoDB:- No Relational Database service 
=> Redshift:- Amazon's Datawarehousing solution
=> Elasticache:- Way of caching data on web 

------------------------Migration-----------------------
=> Snowball:- upload data from disk to amazon services 
=> DMS:- Database Migration Service :: Migrate local database to amazon cloud database.
	Supported Technologies: Oracle, Sql, Mysql, postgresql, Ferora, SAP ASC, 

=> SMS:- Server Migration service : It is Similar to DMS but instead of migrating database it does migration to Virtual machine. This can do 50 concurrently at the same time. Not in the exam 

------------------------Analytics------------------------  
=> Athena:- This allows to run SQL queries on S3. One can execute SQL queries on CSV, excel, JSON files using Athena where these files can be treated as database. 

=> EMR:- Elastic map reduce:- Used to process large amount of data. eg. log analysis, web indexing, 
=> Cloud search:- search engine fully managed service provided by aws 
=> Elastic search:- Search engine developed using open source framework 
=> Kinesis:- Web streaming and analysing real time data. Can be used for social media analysis, sentiment analysis, market analysis. Terabytes of data per hour can be analysed using it.
=> Data Pipeline:Service that allow to move data from one place to another. e.g. moving data from s3 to dyanamodb
=> Quick Sight:- Business analytics tool used for visualyzing the data in the form of charts and other elements. 
=> AWS Glue:- ?? New 

------------------------Security & Identity------------------
=>IAM(important for exam):- Create, authorize users and do much more using it.
=> Inspector(not important for exam):- Agent which is installed on any VM which used to inspect VM and do security reporting
=> Certificate Managaer:- This gives free SSL certificate
=> Directory services(not important for exam):- Way to connect and use active directory with AWS 
=> WAF(Web application firewall):- This gives application level protection to website like SQL injection, etc.
=> Artifacts:- Get documents for security compliance

---------------------management Tool-----------------
=> Cloud Watch:- Monitor performance of aws environment like disk utilization, memory utilization, CPU utilization, billing information, etc. 
=> Cloud Formation(Very important for profession but not for exam):- Turning your infrastructure in cloud 
=> Cloud trail:- This is used for auditing changes to your aws environment. 
=> Opswork:- auto deployment using console
=> Config:- Way to automatically monitoring environment for configs changes and alerting.
=> Service catalog(Not in exam):- This is mainly for enterprise to build out what service you are authorize within the organization and what not.

=> Trusted Advisor:- This is automated service which scan and gives custom auto-suggestion It makes some recommendations.

----------------------Application Services------------------
=> Step Functions:- This is to investigate and visualize what's going on inside the application.
=> SWF:- Simple Web Flow service:- Way of co-ordinating automated and humaly tasks together.
=> API Gateway:- Door to access business logics.
=> App Stream(not in exam):- way of Streaming desktop application onto your users 
=> Elastic Transcoder:- This is apply to videos to transcode in all the different formats. This is to make sure it works on all the platforms

--------------------Developer Tool-----------------------
=> Codecommit:- Basically github. It's a way to store code in cloud.
=> CodeBuild:- Compiling code 
=> CodeDeploy:- Deploying code
=> Code Pipeline:- Keeping/Tracking different version of code. 
=> CodeStar:- ?? 
=> X-ray:- ?? 
 
----------------------Mobile Services-------------------- 
=> Mobile Hub:- Console for mobile development  
=> Cognito(not in exam):- Sign-in sign-up to your app. 
=> Device GFarm:- This is to test mobile app on different devices in cloud to improve quality
=> Mobile Analytics:- This is to cost effectively analyse mobile app uses data. Way of analyzing mobile data. 
=> PinPoint:- Similar to Google Analytics. This is to analyse a mobile app data to understand what an app users are doings with app.

---------------------Business Productivity---------------
=> WorkDocs(Not in exam):- Storing work documents in cloud. Similar to S3 but it has a lot of security in it. 
=> Workmail(Not in exam):- email related


---------------------IOT--------------------------
=> IOT(Not in exam):- Providing feature to connect billions of devices to internet

---------------------Desktop and App streaming----------------

=> Workspaces:- Run actual OS from aws cloud without locally installing the OS 
=> Appstream-2:- Way of streaming desktop application to your users 

---------------------AI--------------------------------
 Alexa:- Amazon voice service in cloud. 
=> Lex:- which drives Alexa. Using it we can embed alexa in different devices 
=> Polly:- Amazon's text to voice service. Alexa internally uses it to convert text response to voice  
=> Machine Learning:- ML solutions 
=> Rekognition:- It does image recognition.


---------------------Messaging(Imp for exam)----------------------
=> SNS(Simple Notification service):- Notifying either by email or SMS.
=> SQS(Simple Queue System):- Queing feature 
=> SES(Simple Email Service):- Email service using aws 


========================IAM: Identity Access Management===================================
=> IAM is universal, it does not apply to regions. Hence location is always selected Global for it. 
=> Root account is simply the account created when first set-up your aws account. It has complete admin access.However New users has no permissions by default when first created. They have Access-Key ID and Secret Access Keys. These secure info can be viewed only once. If we loose them we will have to regenerate them. Better to save them at secured location. 
=> IAM user sign-in link contains account-Id. 
=> There are 5 rules to set in IAM:-
 2) Activate MFA(Multi Factor Authentication) on root account:-
  -> Root account is the email address which is used to sign-in
  Steps:-
	a) Install Google Authenticator app 
	b) Configure the app with AWS bar code 
	c) Create user, group and configure them with policy.
	d) This will generate access key and secret access key for each users. The keys are used when aws is accessed programmatically. To login to aws management console we can't use these keys. We need userid password to login there.

=> IAM contains following:-	User, Group, Role, Policy documents(Json)	
=> Roles:- This is required for 4 different purposes:- a) another user access b) programmatic access using ec2 c) Saml
=> Billing Alarm:- To create alarm to make sure you are not spending more than $10 a month	

=================================================================	
						S3 
=================================================================	
=> S3 is object based(key-value) storage. Database or OS can not be installed/stored here as for them Block based storage is required.
=> Files can be from 0B to 5TB. There is unlimited storage.
=> Files are stored in Buckets(folder). s3 is universal namespace i.e. names must be unique globally
=> Successful uploads will generate HTTP-200 status code
 
----------------Data-Consistency Model for S3----------
=> Read after write consistency for PUTS of new object. Eventual consistency for overwrite PUTS and delete(Can take some time to propogate in ms)

=> S3 is object based storage where the object consists of following:-
		key(name of the object), value(data made up of sequence of bytes), versionID, metadata, Subresources (Access Control Lists, Torrents i.e. support for bittorent protocol)

=> Tiered storage and life cycle management available	
=> Versioning: One object can have multiple versions

-------------------S3 Storage Tiers/Classes-----------------
=> S3: 99.99% available and 99.99999999999% durable 
=> S3-IA(Infrequent Access): Lower fee than S3 but there is retrieval fee. milli-sec latency in accessing objects.	
=> Reduced Redundancy storage:- 99.99% availability and 99.99% durability. Good for data afford to loose like thumnail.	
=> Glacier:- Used for archival only. Cheapest than all. Takes 3-4 hours to restore.

--------------------Other properties---------------------
=> 
=> Objects inside buckets do not inherit the bucket tags.
=> Encryption: a)Client side b) Server Side: S3, KMS, C  
=> Control List: Access Control List, Bucket Policies  
=> By default all the buckets are private and the objects stored inside it are private too.
	
------------------------Versioning--------------------------
=> Once versioning is enabled, it can not be disabled. However it can be suspended.
=> Versioning Multi-Factor Authentication Delete capability provide additional layer of security.

-----------------------Cross Region Replication--------------
=> Versioning must be enabled for this and region must be unique.
=> Setting new rule for CRR apply only to new objects. To copy existing objets below instrctions are required.
=> Download and install AWS CLI
:> aws s3 configure 
:> aws s3 cp --recursive s3://bucket1 s3://bucket2	
=> Delete markers are replicated however deleting individual version or delete markers are not replicated.
	
------------------------Life-Cycle-management-------------------	
=> Can be used in conjunction with versioning or independently and can be applied to current and previous versions both. 
=> Following actions can be done:- 
	-> Standard to IA transition: 128KB and 30days after the creation date
	-> Archieve to Glacier: 30Days after IA  

------------------------Cloud-Front-------------------------	
=> Origin:- This is the Origin of all the files that CDN will distribute. This is where originally files are located.
	->This can be S3 bucket, EC2 instance, Elastic Load balancer, Route53
=> Distribution:- Collection of Edge location 
=> CloudFront:- This is used to deliver data using edge location.
=> There are 2 types of distribution:-
	-> Web Distribution:- Typically used for websites
	-> RTMP:- Used for Media streaming
=> Objects are cached for the life of TTL(Time to Live by default: 24Days. This can be configured.).
=> You can clear catched Objects but you will be charged.	
	
------------------------Securing your Buckets-------------------	
=> Access control to bucket can be set-up by 
	a)Bucket Policies and 
	b) Access Control Lists 	
=> Encryption:- 
	1. In-Transit: It is applied when sending information to/from buckets
		SSL/TLS based 
	2.At REST:
	  ->Server Side Encryption
		->> S3 managed keys - SSE-S3 (managed by Amazon and most common)
		->> AWS Key Management Service - SSE-KMS [contains Embello key which protect data encryption key. Additionally it provides order trail- who uses the key and where]
		
		->> server side encryption with Customer provided Key- SSE-C 
	  ->Client Side Encryption (Data is encrypted at client side before upload)
	
------------------------Storage Gateway(Important for exam)---------------------	
=> Storage Gateway is a virtual appliance installed on hypervisor running on data center. It propegate or replicate information async to AWS(S3 or glacier).

=> It is available for download as VM image. It supports either VMWare ESXi or Microsoft Hyper-V.
=> Types of storage Gateways:-
   -> File Gateways(NFS: Network File System) : Files are stored as Object in S3 buckets 
   -> Volume Gateways(iSCSI) : Storage using Block. It consists of Virtual Hard Disk. Storage is also compressed. Data written in these volumes can be async backed up as point-in-point snapshots of your volumes and stored in the cloud as Amazon EBS snapshots.  
     ->>Stored Volumes : Entire Dataset is stored on site and asyncronously backed up to s3
	 ->>Cached Volumes : Entire Dataset is stored on s3 and most frequently accessed data is cached on site.
   -> Tape Gateways(VTL :Virtual Type Library) : This is mainly for backup and archival.  
   
-----------------------S3 Transfer Accelerator-------------------------
=> Files are first uploaded to Edge location. From there it is transfered to S3 bucket. Amazon usually optimizes the Edge location to bucket transfer. It typically uses a new domain name for the process.    
   
=> AWS website -> S3 -> Bucket -> Properties -> Transfer Accelaration 

	
-------------------------Create staic website using S3---------------------
=> If you plan to use route53 with s3 then Bucket name should be same as the domain name. e.g. if you are hosting mycomp.com as website then bucket name will be mycomp. 

=> If hosting static website, the generated endpoint is: http://dpk-lifecycle-bucket.s3-website.ap-south-1.amazonaws.com which contains: http://[bucketName].s3-website.[regionName].amazonaws.com	
	
======================================================================================================	
						EC2 : Elastic Compute Cloud
======================================================================================================	
=> It is a webservice which provides resizable compute capacity in the cloud.	
=> It provides developers tools to build failure resilient applications and isolate themselves from common failure scenarios.	
=> EC2 options:-
   ->On Demand: Allow to pay a fixed rate per hour(for windows) per seconds(for Linux) with no commitment
   ->Reserved: Servered for a period of time but given on some discounts
   ->Spot: Enable to bid. Good when there is flexible start and end time.
   ->Dedicated Hosts: Physical EC2 server dedicated for your use. Useful for regulatory requirements that may not support multi-tenancy. Great for licensing which doesn't support multi-tenancy and cloud deployments. can be purchased on-demand/reserved.

=> **EC2 Types Anagram: DR MC GIFT PX : Re-visit
   
----------------------EBS--------------------------	
=> EBS allows you to create storage volumes and attach them to EC2 cloud. Once attached, you can create a file system on top of these volumes, run a db/OS/application or use them in any other way you would use a block device. It is similar to disk attached to VM. They are placed in specific AZ from where it is automatically replicated to protected from failure. 	
	
=> EBS Volume Types:- ???
   ->SSD, General purpose(GP2): Upto 10000 IOPS
   ->SSD, Provisioned IOPS-101 : More than 10000 IOPS
   ->HDD, Throughput Optimized - ST1 - Frequently accessed workload
   ->HDD, Cold SC1 - Less frequently accessed data
   ->HDD, Magnetic-standard-cheap, infrequently accessed storage
->> You can not mount 1EBS volume to multile EC2 instances, instead use EFS. This is just like a hard-disk can not be connected to multiple laptops at a time. 

=> EC2 instance and corresponding volumes(EBS) can not be in 2 different Availability zone.
=> By terminating EC2 instance, EBS is not deleted. EBS has to delete separately.
=> We can modify all the types of EBS except magnetic EBS.
=> The way to move EC2 Volume from one AZ to another is by creating a snapshot and by creating an AMI from the snapshot or by directly creating AMI from the EC2 then move to separate AZ.

=> Snapshots exist on S3 and they are point in time copies of volumes.
=> AMI can be created from both Volumes and Snapshots
=> Snapshots of encrypted volumes are encrypted automatically and vice versa with volumes restored from encrypted snapshots.
=> Snapshots can be made public and can be made to be used by any other account.
=> You can share snapshots but only if they are un-encrypted because encryption key is tied to your AWS account.

-----------------------EC2 Instance related--------------------   
	
=> Important for test:-
  -> Difference between On-Demand, Spot, Reserved and Dedicated Hosts.
  -> Remember the spot instances:-
    ->>If you terminate the instance, you pay for the hour. If aws terminates the spot instance, you get the hours in which it was terminated in free.
	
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

======================================================================================================	
						       Route53
======================================================================================================	
----------------------DNS101---------------------------	
=> In any website there are 2 levels of domain name:- (a) Top level doamin name (b) Second Level domain name(optional)  
  -> In website http://www.google.com .com is top level domain name 
  -> In website http://www.google.co.in .co is second level domain name  	
=> On https://www.iana.org/domains/root/db website description about all the types of domain are available.
=> Domain registrars makes sure the domain names are not duplicated. They are authority that can assign domain names directly under one or more top domains. These domains are registered with InterNIC, a service of ICANN which ensures uniqueness of domain names across the internet. Each domain name becomes registered in a central database name as WhoIS db.
		
=> GoDaddy.com and 123-reg.co.uk are some popular domain registrars.	
=> NS Records(Name Server Records): It is used by the top level domain servers to direct traffic to the content DNS server.	
=> 'A' Record(A = Address):- A record is a fundamental type of DNS, used by a computer to translate the name of the domain to IP address.
=> Time to Live:- Domain Caching time in a PC	
=> CName(Canonical Names):- Used to resolve one domain name to another. E.g. m.timesofindia.com 
=> Alias Record:- Similar to CName. Whereas CName can not be used for naked domain names. It must be either an A record or an Alias.

=> With Alias one can resolve individual aws resources like ELB, cloudfront-distribution. If choice is given always choose alias record over CName.

=> After registering a domain, you will see 2 tpes of records in console: NS records and SOA(Start of authority) records. You will need these for any hosted zone within Route53.  

=> Route53 Routing policies:-
  a) Simple: This is a default routing policy. It is most commonly used when you have a single resource that performs a given function for your domain. i.e. One web server that serves content for the http://xyz.com. It uses Round-Robin. 
  b) Weighted: It let you split your traffic based on different weights assigned.e.g. set 10% to ELB1 and 90% to ELB2
  c) Latency: Allows you to route your traffic based on the lowest n/w latency for your end user.i.e. which region will give them the fastest response time.
  d) Failover:- This is used when you want Active/Passive set-up. 
	-> For Lab: Create load balancers and some ec2 instances linked to these.
	-> Goto Route-53 -> Create HealthCheck -> Create healthcheck for ELB and the website.
	-> Goto Route-53 -> Hosted-Zone -> Create Record-set -> Create alias -> Specify primary/secondary -> Create -> Test
  e) Geolocation:- This routing lets you choose where your traffic will be sent based on the geographic location of your users(i.e. the location from where the DNS queries originate).

=> Route53 takes global origin service  
----------------------------Route53 Lab---------------------------------  
=> Create some Ec2 instances then create one ec2 loadbalancer and link the instances to it.  
=> Go to Route53 -> Hosted-Zone -> Select Hosted-Zone -> Create Recordset. 
   -> Have the recordset naked domain. Have alias checked to "yes" and enter "alias target" to the ELB. Select Routing policy and hit "create".

======================================================================================================	
						       DataBases
======================================================================================================
-----------------------------------Databases-101------------------------------------------------
=> RDS -> OLTP(Online Transaction Processing) vs Redshift -> OLAP(Online Analytics Processing)

-------------------------------RDS-Instance-Lab-------------------------------------------------
=> For free tier:-
   -> select Engine MySQL 
   -> Choose Use case: Dev 
   -> DB Instance class: db.t2.micro
   -> credential entered instance and username= dpk, password= dpk.test
   -> Database name= dpktest
   -> Create and Launch the instance 
   -> Open the security group of the instance and Open the inbound rule and change the Source to some other security group(Type 's' and you will get all available security groups.).
   
=>Note: Fix for One common issue, you can't connect to RDS is:-
   a) Check that you are always allowing 3306 port number in RDS security group. 
   b) You are trusting webDMZ security group.

----------------------------------Back-up, Multi AZ and Read Replica----------------------------
=> Backups are of 2 types:- 1> Automated backups 2> Database Snapshots  
=> Automated backups:- 
	-> Allows to recover database to any point in time(between 1 and 35 days, default is 7 days while creating db) within a retension period.
	-> Automated backups are enabled by default. Backup data is storted in S3 and you get free storage space equal to the size of your Database.
=> Snapshots:-
	-> DB snapshots are done manually i.e. initiated by user. They are stored even after you delete the original RDS instance unlike Auto backup.
=> In both Automated backups and snapshots, the restored version of database will be new RDS instance with a new end-point. 
=> Encryption is done using Amazon KMS(Key management Service). Once your RDS instance is encrypted, data, backups, read replica and snapshots are all encrypted. 
=> Encryption of existing Db is not supported. Encryption can only be done while creating a new DB.
=> Migrate snapshot option allows you to migrate a snapshot to a different Database.
=> Copy snapshot allows to move snapshot to different region.
=> Multi-AZ is used for DR(disaster recovery) only. For performance improvement you need Read Replicas.
=> In multi AZ the replication of database is done by syncronous while in Read replica it is done by asyncronously.
=> Read replica is primarily used for read-heavy database workload. Supported databases are Mysql, PostgreSQL and mariaDB
=> Read Replica is used for scalling not for DR.
=> Must have automatic backups turned on in order to deploy a read replica. You can have upto 5 read replicas copies of any databases. You can have read replicas of read replicas but there will be some latency.
=> Each Read replica will have it's own DNS endpoint.
=> You can not have Read Replicas that have multi-AZ. you can create Read Replica's of multi-AZ source Db however.

------------------------------------DynamoDB vs RDS-----------------------------------------
=> DynamoDB offers "push button" scalling, meaning that you can scale your database on the fly, without any downtime.
=> Unlike DyanamoDB, RDS requires manual intervention for replication. RDS can only scale-up. It can scale out only for read.

------------------------------------DynamoDB------------------------------------------------
=> Stored on SSD storage.
=> Eventual Consistent Reads(Default) vs Strongly Consistent Reads
Strongly Consistent Reads is useful when Immediately i.e. within 1 sec after write data needs to be available to read

------------------------------------Redshift-------------------------------------------------
=> Cloumnar Data Storage: Column based data storage 
	-> High performace 
	-> Advance Compression
	-> MPP(Massively Parallel Processing): Auto-Distribute Data and query load accross all nodes
=>Single Node

=> Multi Node: 
  -> Leader Node(Manages client connections and receive queries)
  -> Compute Node (Store data and performs queries and computation)

------------------------------------Elasticache-------------------------------------------------
=> It is a webservice that makes it easy to deploy, operate and scale in-memory cache in the cloud.
=> Elasticache is always good choice if your DB is particularly read heavy and not prone to frequent changing.
=> Types of Elasticache:- (a) Memcached (b) Redish
=> Elasticache supports Multi-AZ with Redish which can be used for cross AZ redundancy. This is an extra benefit in Redish over Memcached.

------------------------------------Aurora-------------------------------------------------
=> Supports upto 15 aurora replicas
=> There are 2 types of Aurora Replicas available:- 
  -> Aurora Replicas:- Failover automatically happens if you loose your primary DB.
  -> MySQL Read Replicas:- Failover does not automatically happen if you loose your primary DB.

======================================================================================================	
						       VPC
======================================================================================================
VPC:- Logical DataCenter in AWS
=> Security Group, Network ACL, Route Table can span over multiple AZ but Subnet doesn't.Hence when you define n/w address range for subnet it is locked down to individual AZ. To remember 1 Subnet = 1AZ -> 1Network ACL
=> No Transitive peering of VPC is currently allowed in aws.
=> Security Groups are Stateful and Network Access Control List are Stateless.
=> If you delete default VPC, the only way to get it back is by contacting Amazon.
=> When you create a VPC, 
	-> by default it creates:- n/w ACL, Security Group, Route table
	-> It does not create:- subnets, 
---------------------------------Lab-------------------------------------------------
=> Create 2 Subnets
=> To make the subnets private and public, Create Internet Gateway and attach to VPC 
=> You can attach multiple Internet Gateways to a VPC.
=> Create route table for the VPC
=> Associate the route table with a subnet. (Note: All the subnets has access to internet)
=> Modify one of the subnet and make it "Enable auto assign public IP address to it" 
=> Create an EC2 instance and select the network of the EC2 instance as the VPC created and subnet as the subnet created and marked to auto assign public IP address. Create a new security group for the EC2 instance and allow HTTP and SSH.
=> Create another EC2 instance and set the n/w as above but this time change the subnet to the private one. Allow HTTP, SSH and All-ICMP protocols.
=> SSH public ec2 instance and ping the private one. You will be able to Ping. If you change the inbound rule of the SG by removing the All-ICMP rule then you will not be able to Ping.
=> Net instance or Net Gateway is the way to provide internet in secured way to private SN. For Net Gateway no need to assign SG as amazon handles that for you but for Nat instance you have to do.
=> Nat Instance:
   ->When creating a NAT instance, Disable source/destination check on the instance.
   ->NAT instance must be in public subnet
   ->There must be a route out of the private subnet to the NAT instance, in order for this to work. 
   ->Amount of traffic that NAT instance supports, depends on the instance size.
   ->You can create high availability using auto-scalling groups, multiple subnets in different AZs and a script to automate failover.
   -> Disable source/destination checks to make this work.
   -> Behind a security group.
=> Nat Gateways:-   
   -> Scale automatically upto 10GBPS
   -> No need to patch. Not associated with security group
   -> Automatically assigned a public IP address
   -> No need to disable source/destination checks.
   -> Remember to update your route table.

--------------------------------Network Access Control Lists vs Security Groups--------------------------------------------
=>Differences between SG and ACL
	-> SG is 1st level of defence operates at instance level. ACL is 2nd level of defence operates at subnet level
	-> SG supports Allow rule only(because by default everything is denied.). ACL supports Allow and Deny rules both.
	-> SG is stateful(Return traffic is automatically allowed). ACL is stateless(Return traffic must be explicitly allowed).
	-> In SG, we evaluate all rules before deciding whether to allow traffic. In ACL,we process rules in number order when deciding whether to allow traffic(In case of conflict in the rules of ACL, lower down rules are the deciding factor).
	
=> Your VPC automatically comes with a default n/w ACL and by default it allows all outbound/inbound traffic. You can create a custom n/w ACL. By default, each custom n/w ACL denies all inbound and outbound traffic untill you add rules.
=> Each subnet in your VPC must be associated with a n/w ACL. If you don't explicitly do then by default it will associated with default ACL.
=> You can associate a n/w ACL with multiple subnets however a subnet can be associated with only one ACL at a time.
=> If you create an ELB in custom VPC it should be associated with at least 2 subnets for higher availability.

--------------------------------NAT vs Bastions--------------------------------------------
=> A NAT is used to provide internet traffic to EC2 instances in private subnets.
=> A Bastion is used to securely administer EC2 instances(using SSH or RDP) in private subnets. 

======================================================================================================	
						         Application Services
======================================================================================================

-------------------------------------SQS: Simple Queue Service------------------------------
=> Amazon SQS is a web service that gives you access to message queue. It is the Oldest AWS service.
=> SQS is a PULL based system
=> Messages can contain upto 256KB of text in any format.
=> There are 2 types of queue:- (a) Standard Queues(Default, Order is not guaranteed) (b) FIFO Queues
=> Messages can be kept in the queue from 1 minute to 14 Days. The default is 4 days.
=> Visibility Time out property : Max is 12hours	
=> Amazon long polling:- Cost effective way in Amazon SQS	
	
-------------------------------------SWS: Simple Workflow Service------------------------------
=> SWS is a webservice that makes it easy to co-ordinate work accross distributed application components.	
=> SQS vs SWS:-
   -> In SQS retension period is 14 days. In SWS upto 1 year of workflow execution period is there. 
   -> SQS is message oriented(Used for decopling of System) whereas SWS is task oriented(Way of managing series of complex tasks).
   -> SWS ensures that task assigned only once hence it is never duplicated however in SQS duplication needs to handle.   
   -> SWS keeps track of all tasks and events in an application. With SQS you need to do it your own.	
=> SWF Actors:-
   -> Workflow starters
   -> Decider
   -> Activity Workers
	
-------------------------------------SNS: Simple Notification Service------------------------------	
=> It is a web service which allows to set-up, operate and send notifications from cloud.	
=> Instantenous, push based delivery(No Polling, This is the key-difference from SQS)	
=> SNS is a way of connecting a lot of different AWS services as well.	
	
-------------------------------------Elastic Transcoder------------------------------
=> It is a media trancoder in the cloud which converts media files from their original source format into different formats that can play on different platform and devices.	
	
--------------------------------------------Kinesis----------------------------------	
=> Kinesis is a platform on AWS to send your streaming data too. 
=> Core Kinesis services:-
  -> Streams: Kinesis Streams stores data in Shard(24hrs - 7Days retention). 
  -> Firehose: Similar to K. Stream but it has automated and inbuilt computation and analytics functionalities.
  -> Analytics: It is used along with Streams or Firehose to run SQL queries on the data in stream and firehose for analytics
	
======================================================================================================	
						         Creating Fault Tolerent Website
======================================================================================================	
=> Create a DNS(Paid service)
=> Create a (IAM)Role attaching policy(s) to it.
=> Create 2 security groups(named web-DMZ which is for public, RDS-SG which is for private) and make sure you put in default VPC.
 ->>Note: Default VPC also has a Security Group.
=> Edit Inbound rules to the security groups. Allow HTTP and SSH to Web-DMZ and allow MySQL(3306) to RDS-SG. In RDS-SG inbound rule add SG of Web-DMZ in the source to allow traffic from. 	
=> Create a Load balancer(Application ELB), apply it to all AZ while creating, Choose the SG web-DMZ. Give a name to target group. 	
=> Create a bucket in S3 to store the copy of website. Create another bucket in S3 to store media files.	
=> Create a CloudFront Distribution and set it's origin domain name to the S3 bucket just created for the media. 
   -> Set the "Restrict Bucket Access" to "Yes", 
   -> Set the Origin Access Identity to "Create a New Identity"	
   -> Set the Grant Read permissions on bucket to "Yes, update the bucket policy"
   -> Hit on create button and make note of the Cloudfront distribution ID created.
=> Provision an RDS-SG instance choosing MySQL. Enter the configurations. Advance settings can be set as:-
   -> VPC: Default VPC (Make sure to choose it so that you are able to see all the SG in this VPC)
   -> Subnet Group: Default,
   -> Publicly availble: No,
   -> Security Group: RDS-SG(The one which was created)
   -> Give a Database name and Launch the instance.   
=> Point DNS to the created ELB from Route53 -> Hosted Zones -> Select the DNS -> Create Record Set:
   -> Type: IPV4,
   -> Alias: Yes, Alias Target: The ELB created    
   -> Hit Create 
=> Create an EC2 instance (Amazon AMI Linux)	
   -> Choose the IAM Role created 	
   -> Add bootstrap script(subang) to automatically configure and set-up
				#!/bin/bash
				yum update -y
				yum install httpd php php-mysql stress -y
				cd /etc/httpd/conf
				cp httpd.conf httpdconfbackup.conf
				rm -rf httpd.conf
				wget https://s3-eu-west-1.amazonaws.com/acloudguru-wp/httpd.conf
				cd /var/www/html
				echo "healthy" > healthy.html
				wget https://wordpress.org/latest.tar.gz
				tar -xzf latest.tar.gz
				cp -r wordpress/* /var/www/html/
				rm -rf wordpress
				rm -rf latest.tar.gz
				chmod -R 755 wp-content
				chown -R apache:apache wp-content
				service httpd start
				chkconfig httpd on
   -> Choose the security group Web-DMZ
   -> Create a new Key-Pair(If you don't already have it) and download it. 
   -> Launch the instance 

=> Open terminal window(Optional if you have not used Bootstrap scripts)
  -> Change the rem file permission 
  -> SSH to the instance and raise priviledge to root by sudo su
  -> Change in httpd.conf from AllowOverride None to AllowOverride All(This is to serve images from cloudfront rather than from S3)
  -> Follow all the steps mentioned above.
=> Go to Elastic load balancer in AWS console 
   -> Go to "Target Groups" ->> Target ->> Edit ->> Select the just created EC2 Instance ->> Click on "Add to register" on port 80.
=> Hit the DNS in browser, you will be able to view the page contents.  
-------------------
=> From Terminal command, Create back-up of the EC2 instance to S3 so that you can recover if EC2 instance is lost.  
      aws s3 cp --recursive /var/www/html s3://BUCKET-NAME
=> Enable URL re-write rule so that media will be picked from S3 rather than EC2 instance directly. For that change the content of .htaccess file by editing the default cloudfront domain name to the actual cloudfront domain name.
=> Use crontab command to automate the process of syncing media. 
------------Create 2 AMIs-------  
=> GO to load balancer and remove the EC2 instance from it's target.  
   ->> Note: whenever you stop and start EC2 instance, it gets a new IP address. To fix this either use ELB for the EC2 instance or use elastic IP address for it. 
=> Create another ELB and add the EC2 instance in it's target.[Note: This is to be used by admin and content writer team.]   
=> Create another recordset with the hostedZone of the DNS. [Note: This is to be used by admin and content writer team]. Specify name in the recordset name field and specify ELB instance in the Alias target and click on create button.   
=> Stop the EC2 instance, Create an image of the EC2 instance and start the EC2 instance.
=> Go to EC2 instance -> Load Balancing -> Target Group-> Register back the EC2 instance.

-----------Configure Auto-scalling and Load testing---
=> Create Launch configuration -> Auto-Scalling group 
  
-----------CloudFormation---  
=> All the above steps can be done by using CloudFormation in very easy and effecient way.   
  
-------------------------White-Papers----------------------------------  
=> Moving IT infrastructure to AWS services creates a model of shared responsibilty between the customer and AWS.  
=> Storage Gateway has 2 different models:- 
   a) Gateway cached:- It allows you to utilize S3 for your primary data, while retaining some portion of it locally in a cache for frequent access data. Storage volume of size 32TBs can be created.
   b) Gateway stored volumes: It stores primary data locally while asyncronously backing up that data to AWS. Storage volume of size 1TB can be created.
=> Storage Gateway pricing:		
   -> Gateway Usage: per gateway per month 
   -> Snapshot storage usage: per GB per month 
   -> Volume storage usage: per GB per month 
   -> Data transfer out: per GB per month  
=> Elasticity Implementation:-
   -> Proactive Cycling Scalling
   -> Proactive Event based Scalling
   -> Auto-scalling Based on Demand 
	
	