## Data-Centers
 
* Region = Geographical area :: It consists of 2 or more AZ(Availability zone)
* AZ = Data center.
* Edge Location = CDN endpoint or point of presence for cloudfront. This is the location where content is cached. They are not just read-only. One can write to them too. Objects are cached for the life of TTL(Time to Live: 24Days).

## Services

### Networking and Content Delivery

* VPC: Virtual Private Cloud 
* Route53: Amazon's DNS service (here 53 is the DNS port): 
	Note: We register domain through route53

* Cloud Front: It contains of edge location for data transfer
* Direct connect: Connecting to aws directly using data cable instead of internet	
* EC2: Elastic compute cloud:- Virtual Machine in cloud that runs on AWS
* EC2 Container service:-  This is for cloud container services: (Not in exam)
* Elastic Beanstalk:- Upload the code in it and automatically it will do rest of the job. This is for Developers exam not for Architect exam 
* Lightsail: provide simple way to deploy application on aws. (not in exam)

### STORAGE
* S3:Simple storage service - A place where we can store any object in cloud 
* Glacier:- Used for data archival and storage. Data stored here doesn't get accessed immediately but it takes 3-4hours.
* EFS: Elastic File System: This is a file based storeage which one can share
* Storage Gateway:- Way to connect s3 with own promised data storage 

### Database
* RDS:- Relational Database service 
* DynamoDB:- No Relational Database service 
* Redshift:- Amazon's Datawarehousing solution
* Elasticache:- Way of caching data on web 

### Migration
* Snowball:- upload data from disk to amazon services 
* DMS:- Database Migration Service :: Migrate local database to amazon cloud database.
	Supported Technologies: Oracle, Sql, Mysql, postgresql, Ferora, SAP ASC, 
* SMS:- Server Migration service : It is Similar to DMS but instead of migrating database it does migration to Virtual machine. This can do 50 concurrently at the same time. Not in the exam 

### Analytics  
* Athena:- This allows to run SQL queries on S3. One can execute SQL queries on CSV, excel, JSON files using Athena where these files can be treated as database. 
* EMR:- Elastic map reduce:- Used to process large amount of data. eg. log analysis, web indexing, 
* Cloud search:- search engine fully managed service provided by aws 
* Elastic search:- Search engine developed using open source framework 
* Kinesis:- Web streaming and analysing real time data. Can be used for social media analysis, sentiment analysis, market analysis. Terabytes of data per hour can be analysed using it.
* Data Pipeline:Service that allow to move data from one place to another. e.g. moving data from s3 to dyanamodb
* Quick Sight:- Business analytics tool used for visualyzing the data in the form of charts and other elements. 
* AWS Glue:- ?? New 

### Security & Identity
* IAM(important for exam):- Create, authorize users and do much more using it.
* Inspector(not important for exam):- Agent which is installed on any VM which used to inspect VM and do security reporting
* Certificate Managaer:- This gives free SSL certificate
* Directory services(not important for exam):- Way to connect and use active directory with AWS 
* WAF(Web application firewall):- This gives application level protection to website like SQL injection, etc.
* Artifacts:- Get documents for security compliance

### management Tool
* Cloud Watch:- Monitor performance of aws environment like disk utilization, memory utilization, CPU utilization, billing information, etc. 
* Cloud Formation(Very important for profession but not for exam):- Turning your infrastructure in cloud 
* Cloud trail:- This is used for auditing changes to your aws environment. 
* Opswork:- auto deployment using console
* Config:- Way to automatically monitoring environment for configs changes and alerting.
* Service catalog(Not in exam):- This is mainly for enterprise to build out what service you are authorize within the organization and what not.
* Trusted Advisor:- This is automated service which scan and gives custom auto-suggestion It makes some recommendations.

### Application Services
* Step Functions:- This is to investigate and visualize what's going on inside the application.
* SWF:- Simple Web Flow service:- Way of co-ordinating automated and humanly tasks together.
* API Gateway:- Door to access business logics.
* App Stream(not in exam):- way of Streaming desktop application onto your users 
* Elastic Transcoder:- This is apply to videos to transcode in all the different formats. This is to make sure it works on all the platforms

### Developer Tool
* Codecommit:- Basically github. It's a way to store code in cloud.
* CodeBuild:- Compiling code 
* CodeDeploy:- Deploying code
* Code Pipeline:- Keeping/Tracking different version of code. 
* CodeStar:- ?? 
* X-ray:- ?? 
 
### Mobile Services 
* Mobile Hub:- Console for mobile development  
* Cognito(not in exam):- Sign-in sign-up to your app. 
* Device GFarm:- This is to test mobile app on different devices in cloud to improve quality
* Mobile Analytics:- This is to cost effectively analyse mobile app uses data. Way of analyzing mobile data. 
* PinPoint:- Similar to Google Analytics. This is to analyse a mobile app data to understand what an app users are doings with app.

### Business Productivity
* WorkDocs(Not in exam):- Storing work documents in cloud. Similar to S3 but it has a lot of security in it. 
* Workmail(Not in exam):- email related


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

