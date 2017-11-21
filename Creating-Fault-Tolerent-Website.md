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
	
	