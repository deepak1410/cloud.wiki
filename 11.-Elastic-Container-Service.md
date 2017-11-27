* **Docker**: Docker is a software platform that allows you to build, test and deploy applications quickly.
* Amazon ECS is amazon managed version of Docker container. 	
* ECS is a regional service that can be used in one or more AZs.	
* Containers are created from Read-Only Template called an Image.	
* Images are stored in a Registry, such as DockerHub or AWS ECR(EC2 Container Registry).	
* **ECS Task Definition**:-
   + A Task definition is required to run Docker containers in Amazon ECS.
   + Task definitions are text files in JSON format that describe one or more containers that form your application.
   + Some of the parameters you can specify in Task definition include:-
    - Which Docker images to use with the containers in your task 
    - How much CPU and memory to use with each container
    - Whether containers are linked together in a task	

* ECS Clusters:-  	
   + ECS Cluster is a logical grouping of container instances that you can place tasks on. When you first use the Amazon ECS service, a default cluster is created for you, but you can create multiple clusters in an account to keep your resources separate.
   + Clusters can contain multiple different container instances types.
   + Clusters are region specific
   + Container instances can only be part of one cluster at a time
   + You can create IAM policies to allow/restrict user access to specific clusters     

* ECS Scheduling:-	**a)** Service Scheduler **b)** Custom Scheduler 
* ECS Container Agent:- It allows container instances to connect to your cluster. 	
* EC2 instances use IAM role to access ECS. ECS tasks use an IAM role to access services and resources. 	
* Security Groups operate at the instance level, not at the task or container level.