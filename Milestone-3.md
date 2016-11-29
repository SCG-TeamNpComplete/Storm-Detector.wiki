![TestResult](https://github.com/SoumyaAchar/Integration/blob/master/SD.png?raw=true)
#Storm Detector Milestone 2

##Storm Cluster URL:

Production Server: http://ec2-35-161-48-143.us-west-2.compute.amazonaws.com:11000/SG_MICROSERVICE_SERVICEGATEWAY/gateway/servicegateway/stormdetector

Upon hitting the Storm Detector's end point, XML message will displayed as output. Storm Detector invokes the Storm Detector.(https://github.com/SCG-TeamNpComplete/Storm-Detector)

##Docker

**Storm Detector Dockerhub Link:** https://hub.docker.com/r/kedargn/stormdetector/

For milestone 3, Storm Detector is running inside Docker container and can be accessed through Service Gateway. 
* Dockerfile contains the instructions for docker image.
* Travis CI build the docker image according the Dockerfile and pushes it to Dockerhub.
* Travis CI invokes Amazon Code Deploy. Amazon Code Deploy in turn invokes scripts/install.sh & scripts/before_install.sh script. 
* scripts/before_install.sh kills the removes Storm Detector's docker image and container, if it exists.
* scripts/install.sh script pulls the docker image from Dockerhub and runs it inside docker container in Amazon EC2 instance.

##Load Balancing
* The distributed zookeeper application helps load balance the microservices. The microservices registers themselves to the Zookeeper Server during startup. For every request to microservices, the Service Gateway then contacts the zookeeper server and fetches all registered instances of the requested microservice. It then picks an available instance in a round robin fashion.

##Fault Tolerance
* Zookeeper facilitates fault tolerance. We have deploy ZooKeeper in a cluster/ensemble of two ec2 instances. So even if one ec2 instance crash, the other will take care of the incoming requests. 

##Capacity Test
* We used Apache JMeter to run the capacity Tests. We tried to overwhelm the system by running multiple threads in burst mode. The test results with thread count, error percentage and throughput can be found below:

![TestResult](https://drive.google.com/file/d/0B5Y-ngJXhWZvVVBwUy1NSXhVNTQ/view?usp=sharing)