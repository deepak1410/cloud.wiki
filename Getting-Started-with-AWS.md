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
	
	