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
	

