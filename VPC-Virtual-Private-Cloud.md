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

