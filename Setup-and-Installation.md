## AWS Server Creation

Make sure Default VPC has DNS Hostnames enabled

1. Create EC2 instance (openlrs-app) t2.large, ubuntu

         - Number of instances: 1
         - Network: default VPC
         - Subnet: default subnet
         - Auto-assign Public IP: enable
         - IAM role: aws-elasticbeanstalk-ec2-role
         - Shutdown behavior: Stop
         - Enable termination protection: checked
         - Prod Storage: 8GB
         - Tag Instance: Name = openlrs-app
         - create new, named security group (inbound port 8080, 22)
         - new keypair (its.tl.prod.openlrs)
         
2. Create Load balancer for public subnet (redirect ports)

         - load balancer port 443 => instance 8080
         - create new, named security group (inbound port 443 from anywhere)
         - update openlrs-app security group - port 8080 restricted to load balancer
   
3. Create EC2 instance (MongoDB/Redis)

         - Number of instances: 1
         - Network: default VPC
         - Subnet: default subnet
         - Auto-assign Public IP: use subnet setting (Enable)
         - IAM role: aws-elasticbeanstalk-ec2-role
         - Shutdown behavior: Stop
         - Enable termination protection: checked
         - Prod Storage:20GB
         - Tag instance: name = openlrs-mongo-redis
         - create new, named security group (inbound port 22, 6379, 27017) 
           restricted to  openlrs-app security group
         - new keypair (its.tl.prod.mongo-redis)
         
4. Update openlrs-app security group: 8080 inbound only from load balancer security group

## Mongo, Redis and OpenLRS Install 

1. Install MongoDB & Redis 

        sudo apt-get update
        sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
        echo "deb http://repo.mongodb.org/apt/ubuntu trusty/mongodb-org/3.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.0.list
        sudo apt-get update
        sudo apt-get install -y mongodb-org
        sudo apt-get install -y redis-server

2. Configure MongoDB & Redis

    * Update `/etc/redis/redis.conf` `bind` directive with the **_private_** IP address of redis-mongo EC2 instance.  E.g.: 
    
        `bind 127.0.0.1 172.xxx.yyy.zzz`

    * Update `/etc/mongod.conf` `bindIp` directive with the **_private_** IP address of redis-mongo EC2 instance.  E.g.: 
    
        `bindIp: 127.0.0.1,172.xxx.yyy.zzz`

    * Start (or restart) the services:
    
        ```
        sudo service redis-server restart
        sudo service mongod restart
        ```

3. Install application pre-reqs

        sudo apt-get update
        sudo apt-get -y install git-core
        sudo apt-get -y install emacs
        sudo apt-get -y install maven

        sudo add-apt-repository ppa:webupd8team/java -y
        sudo apt-get update
        sudo apt-get -y install oracle-java8-installer
        sudo apt-get -y install oracle-java8-set-default

        git clone https://github.com/IMSGlobal/caliper-java.git; cd caliper-java; mvn install

4. Clone OpenLRS app & run 

        git clone https://github.com/Apereo-Learning-Analytics-Initiative/OpenLRS.git
        git checkout caliper

        # update application.properties
        server.address = public dns of ec2 openlrs-app server
        spring.redis.host=private dns of ec2 Redis server
        spring.data.mongodb.host=private dns of ec2 MongoDB server

        # unit tests fail with modified application.properties file - ignore
        mvn -Dmaven.test.skip=true clean package

        nohup mvn spring-boot:run > openlrs.log &
