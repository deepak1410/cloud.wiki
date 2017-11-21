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
