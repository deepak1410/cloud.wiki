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

