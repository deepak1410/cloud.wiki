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

