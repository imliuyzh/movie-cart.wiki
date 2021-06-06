## Tasks
### JDBC Connection Pooling 
In this task, we will enable Fabflix with Connection Pooling.

1. Enable JDBC Connection Pooling for Fabflix for all the servlets. Follow the TomcatPooling example. Note that the creation steps of testuser are different. MySQL 8.0+ enables a more secure authentication by default, but it's less compatible with old drivers. To maintain compatibility, we use the traditional authentication method by adding `WITH mysql_native_password` when we create new test users in P5.

2. Make sure to use Prepared Statements in all JDBC statements involved with the user input. You should have already done this in Project 3. If you haven't done so, please do it now at least for Search functionalities since Task 3 needs it.
   
   Prepared Statements are usually associated with one connection, which becomes tricky if you are using a Connection Pool. There is a setting `cachePrepStmts` which can be set to true to cache the prepared statements. You can make this setting true by adding the flag to the JDBC connection URL in the `META-INF/context.xml` like

   ```url="jdbc:mysql://<IP>:<PORT>/moviedb?autoReconnect=true&amp;useSSL=false&amp;cachePrepStmts=true```

### MySQL Master-Slave Replication
+ Setup two new AWS instances
  + Create two new AWS instances identical to your previous instance used to run Fabflix. We call these "instance 2" (as the master) and "instance 3"' (as the slave). We assume their public IPs are `2.2.2.2` and `3.3.3.3`, and their internal AWS IPs are `172.2.2.2` and `172.3.3.3`, respectively.
  + Add new inbound rules in their security group(s) to open their MYSQL/Aurora type (port 3306) to each other using their AWS internal IP.
+ Set up the master instance
  + SSH to the master instance. Run the following command to install MySQL server.
    ```
    master-shell> sudo apt-get update
    master-shell> sudo apt-get install mysql-server
    ```
  + Edit `/etc/mysql/mysql.conf.d/mysqld.cnf` and set the bind-address to `0.0.0.0`. Also, uncomment the `server-id` and `log_bin` lines.
  + Restart the MySQL service: ```master-shell> sudo service mysql restart```
  + Login to the MySQL console. Create a new user and give it permission for replicating the database
    ```
    master-shell> sudo mysql -u root -p
    master-mysql> create user 'repl'@'%' identified WITH mysql_native_password by 'slave66Pass$word';
    master-mysql> grant replication slave on *.* to 'repl'@'%';
    ```
  + Run the following command in MySQL console to get the status about the master MySQL: `master-mysql> show master status;`
  + Keep the values of the `File` and `Position` columns, as they are needed in the next step. For example, these values are `mysql-bin.000001` and `337`.
+ Set up the slave instance
  + SSH to the slave instance. Run the following commands to install MySQL server.
    ```
    slave-shell> sudo apt-get update
    slave-shell> sudo apt-get install mysql-server
    ```
  + Edit `/etc/mysql/mysql.conf.d/mysqld.cnf` and set the `bind-address` to `0.0.0.0`. Also, uncomment the server-id property and use value 2. Do not uncomment the log_bin property.
  + Restart the MySQL service: `slave-shell> sudo service mysql restart`
  + Login to the MySQL console and let the slave know about the master server
    ```
    slave-shell> sudo mysql -u root -p
    slave-mysql> CHANGE MASTER TO MASTER_HOST='172.2.2.2', MASTER_USER='repl', MASTER_PASSWORD='slave66Pass$word', MASTER_LOG_FILE='mysql-bin.000001', MASTER_LOG_POS=337;
    ```
    
    Note that the values used for `MASTER_LOG_FILE` and `MASTER_LOG_POS` are the ones from the last step.
  + Start the MySQL slave:
    ```
    slave-mysql> start slave;
    slave-mysql> show slave status;
    ```
    It should show `Slave_IO_State: Waiting for master to send event`.
+ Test the synchronization
  + On the master instance, create a database with a table with a tuple:
    ```
    master-shell> sudo mysql -u root -p
    master-mysql> create database pets;
    master-mysql> use pets;
    master-mysql> create table cats(name varchar(20)); 
    master-mysql> insert into cats values ("fluffy");
    ```
  + On the slave instance, check if the data has been propagated from the master:
    ```
    slave-shell> sudo mysql -u root -p
    slave-mysql> show databases;
    slave-mysql> use pets;
    slave-mysql> show tables; 
    slave-mysql> select * from cats;
    ```
    We should be able to see the database, table, and record on this instance propagated from the master. If so, congratulations!
+ Create moviedb on the master instance
  + Populate moviedb on master instance using `create_table.sql` and `movie-data.sql` (You have done this many times)
  + On the slave instance, check if the data is automatically propagated:
    ```
    slave-shell> sudo mysql -u root -p
    slave-mysql> use moviedb; show tables;
    ```
    Note: The propagation is only from the master to the slave, not the other way around. To test it, you can insert some records to a table in the slave database, and check if it's propagated to the master instance. It should NOT!

#### Remarks
When you restart your AWS instances, the IP addresses of your instances could change. At this time, you need to reset the master address on the slave instance to re-connect them. However, note that `MASTER_LOG_FILE` and `MASTER_LOG_POS` could change, and thus you need to check the master status again.
```
master-mysql> show master status;
slave-mysql> stop slave;
slave-mysql> CHANGE MASTER TO MASTER_HOST='172.2.2.2', MASTER_USER='repl', MASTER_PASSWORD='slave66Pass$word', MASTER_LOG_FILE='mysql-bin.000001', MASTER_LOG_POS=337;
slave-mysql> start slave;
slave-mysql> show slave status;
```

It may be easy for you to create new AWS instances using an image of an existing instance. To do so
1. Select an existing instance and "Create Image" for it
2. Select the generated image under "IMAGES" -> "AMIs", and "Launch" instances using this image. If you use this approach, make sure to delete the file `auto.cnf` used by MySQL with the instance's auto-generated UUID.
   
   ```shell> sudo \rm -rf /var/lib/mysql/auto.cnf```

### Scaling Fabflix with a cluster of MySQL/Tomcat and a load balancer 
+ You will need three AWS instances in this task (Load balancer, Master, Slave)
   + Deploy your Fabflix application to the two backend instances (master/slave). Do MySQL master/slave replication.
   + Configure the load balancer instance to enable load balancing, Connection Pooling, sticky sessions.
   + Make sure the write requests are sent to the master MySQL instance only, while the read requests should be sent to either the master or the slave MySQL instance. Accessing a remote MySQL server (e.g., master MySQL from Tomcat on the slave instance) needs some configuration changes as explained in the last part of  setup-scripts.

<img src="https://i.ibb.co/8DRJ8C7/CS122-B-Project5-Cluster-Architecture.png">

Notice that in this architecture, each Tomcat can talk to both MySQL instances. Sometimes we may want to set up a cluster of MySQL, and let each Tomcat talk to the cluster through another load balancer. If interested, you can read this​[page](http://mysqlhighavailability.com/setting-up-mysql-router/) on how to set it up.

+ Google Cloud Platform (GCP)
  + Install and configure the load balancer on a new Google Cloud instance. Just like the load balancer on AWS, the GCP load balancer needs to redirect all the requests to either one of the master/slave instances hosted on AWS. However, the GCP load balancer needs to use the public IPs of the AWS (master/slave) instances, and make sure to open port 8080 to the GCP load balancer.
  + You can get $300 free credits for Google Cloud from​free-trial. After that, start a computing engine (using Ubuntu 20.04) by following this​[tutorial](https://www.cloudbooklet.com/how-to-setup-ubuntu-20-04-on-google-cloud-compute-engine/), and repeat the exact same steps as you did for installing the load balancer on AWS.

#### Steps
1. (master/slave) Setup Tomcat on each master/slave instance. (You should have done it many times.)
2. (master/slave) On each master/slave instance, deploy Fabflix. Make the URL work. You may need to modify the username/password and IP address (use the internal AWS instance address). Also, make sure to modify the AWS security group setting for these two instances to allow remote access to their 8080 port.
3. (instance 1): On the instance that runs the original Fabflix instance, set up Apache and its proxy by
   + Install Apache2 and related modules
     ```
     instance1-shell> sudo apt-get install apache2
     instance1-shell> sudo a2enmod proxy proxy_balancer proxy_http rewrite headers lbmethod_byrequests
     instance1-shell> sudo service apache2 restart
     ```
     Modify the security group to open port 80 of instance 1 to your IP address. Use your browser to open a URL using the public IP address of instance 1, and you should be able to see an "Apache2 Ubuntu Default Page". It means you have successfully set up the Apache2 on this machine.
   + Configure the Apache2 webserver to use its `proxy_balancer` module for sharing (i.e., redirecting) requests to the backend instances
     ```instance1-shell> sudo vim /etc/apache2/sites-enabled/000-default.conf```
   + Create a load balancer proxy, whose members are the backend instances. In particular, define a proxy on top of the file, before the `<VirtualHost *:80>` tag.
     ```
     <Proxy "balancer://TomcatPooling_balancer">
         BalancerMember "http://master_private_ip:8080/project-url/"
         BalancerMember "http://slave_private_ip:8080/project-url/"
     </Proxy>
     ```
   + Add two new rules in the body of the VirtualHost tag.
     ```
     ProxyPass /project-url balancer://TomcatPooling_balancer
     ProxyPassReverse /project-url balancer://TomcatPooling_balancer
     ```
   + Restart Apache: `instance1-shell> sudo service apache2 restart`
   + Modify the security group of the two backend instances to allow instance 1 to access their 8080 port.
   
   These settings will redirect HTTP requests to `instance1_IP/project-url` to one of the two backend instances. To test it, use a browser to point to `http://instance1_IP/project-url`. Be sure to open port 80 of instance 1 to your IP address. Check the Tomcat access log of the two backend instances. Note the log file path may vary depending on your Tomcat installation.
   ```
   instance2-shell> tail -f /home/ubuntu/tomcat/logs/*
   instance3-shell> tail -f /home/ubuntu/tomcat/logs/*
   ```
   One of them should receive that request. Keep refreshing the page to send multiple requests, and check if the two backends are receiving the requests evenly.

4. Configure the proxy on instance 1 to handle sessions properly. Since the current setting will send requests randomly to the backend, it will not pass cookies properly, causing sessions to fail. We want to make the session persist over several requests of the same client, i.e., to have a sticky session. To do it, read the​[instructions](http://httpd.apache.org/docs/2.2/mod/mod_proxy_balancer.html), especially those under "Examples of a balancer configuration."
   
   Here's a sample setting for `/etc/apache2/sites-enabled/000-default.conf`
   ```
   Header add Set-Cookie "ROUTEID=.%{BALANCER_WORKER_ROUTE}e; path=/" env=BALANCER_ROUTE_CHANGED
   
   <Proxy "balancer://Session_balancer">
       BalancerMember "http://master_private_ip:8080/project-url" route=1
       BalancerMember "http://slave_private_ip:8080/project-url" route=2
   ProxySet stickysession=ROUTEID
   </Proxy> 
   ```
5. Add two new rules in the body of the VirtualHost tag.
   ```
   ProxyPass /Session balancer://Session_balancer
   ProxyPassReverse /Session balancer://Session_balancer
   ```
6. Restart Apache: `instance1-shell> sudo service apache2 restart`

   Test if it works by pointing to the URL http://instance_1_public_ip/project-url of instance 1. It should access one of the backend instances only.

### Measuring the performance of Fabflix search feature
In this part, we will measure the performance of the keyword search feature that you have implemented in past projects. The measurement results described in subtasks 4.1 and 4.2 must be reported for both the single-instance (i.e., the instance that you prepared in earlier projects and Task1) and the scaled version of Fabflix (from Tasks 2&3). You would have to load the original movie-data.sql and the movies from the XML parser before running the test plans.

Note: The URL to the single-instance version should be `http://INSTANCE1_PUBLIC_IP:8080/your-project-name`, while it should be `http://INSTANCE1_PUBLIC_IP:80/your-project-name` for the scaled version that you prepared in Task 2&3.

#### Preparing the codebase for time measurement
We are going to prepare for measuring the following two statistical variables:
+ The average time it takes for the  search servlet  to run completely for a query (called TS).
+ The average time spent on the parts that use JDBC, per query (called TJ).
Obviously, TS > TJ.

1. Use the following sample to insert the necessary time statements for measuring TS and TJ. [This](https://javajee.com/writing-to-a-file-from-a-servlet-in-a-java-ee-web-application) is a useful link about how to write to a file in a servlet. You are required to measure and  log  the value of "search servlet total execution time" and "JDBC execution time" for every request served by the server (i.e., 1000 queries fired to the server will result in 1000 lines in the log file, each line containing one sample value for calculating TS and TJ).
   
   Particularly for TS samples, it is highly recommended to place these log statements in a filter that wraps the search servlet:
   ```
   // Time an event in a program to nanosecond precision
   long startTime = System.nanoTime();
   /////////////////////////////////
   /// ** part to be measured ** ///
   /////////////////////////////////
   long endTime = System.nanoTime();
   long elapsedTime = endTime - startTime; // elapsed time in nano seconds. Note: print the values in nano seconds 
   ```
2. Step 2: Write a script in any language that you prefer to process the output log file of a query workload and calculate the TS and the TJ (i.e., by parsing the log statements and taking the average of all the samples). This script will be needed in preparing the table section in the report asked for below.
 
#### Preparing the test plan in Apache JMeter
In this part, you will use Apache JMeter to measure the performance of the search feature of the Fabflix website. In particular, you must measure the average query time  of the search feature using a set of queries based on the movie titles in this  file. Assume the page size is 50, and we only want the first page of results.

The following figure illustrates the round-trip time of a query from a client to the server then back to the client. The query execution time (i.e., "Tq") is the total time starting from when a search request is sent from the client (Ts) until the response is completely received by the client (Te). It includes two major parts:
+ Response time (Tr): the time it takes until the client hears the first bit of the response;
+ Payload time (Tp): the time it takes for the response data to be downloaded by the client completely.

<img src="https://i.ibb.co/61rZw3S/query-time.png">

1. Read [this](http://jmeter.apache.org/usermanual/get-started.html) to get an overview of JMeter. Read this​[page](http://jmeter.apache.org/usermanual/build-test-plan.html) to get familiar with JMeter basics.
2. Download and install JMeter.
3. Refer to this [link](http://jmeter.apache.org/usermanual/build-web-test-plan.html) to make a test plan for the search feature of Fabflix. Run the JMeter test from the local development against the remote AWS instance. The plan must iteratively generate a proper HTTP or HTTPS search request for every movie title in the provided  query file. 

   Here is a useful​[page](http://ivetetecedor.com/how-to-use-a-csv-file-with-jmeter/) about how to use a CSV file for JMeter. [This](https://www.digitalocean.com/community/tutorials/how-to-use-apache-jmeter-to-perform-load-testing-on-a-web-server)  is another link that can help you perform load testing using JMeter. Check out this post on [JMeter latency vs load time (sample time)](https://stackoverflow.com/questions/18510846/jmeter-latency-vs-load-timesample-time).

#### Collecting the performance results
Run the tests for all the following settings to collect performance results. For each case, remember to make the necessary changes to the JMeter test plan and/or the codebase. For each case, report the requested values in the corresponding columns, and write a short analysis for that case in the last column. The image below is an example of what you should report in the second column called "Graph Results Screenshot".  

+ Single-instance cases (`http://INSTANCE1_PUBLIC_IP:8080/your-project-name`):
    + Use HTTP, without using Connection Pooling, 10 threads in JMeter.
    + Use HTTP, 1 thread in JMeter.
    + Use HTTP, 10 threads in JMeter.
    + Use HTTPS, 10 threads in JMeter.
+ Scaled-version cases (`http://INSTANCE1_PUBLIC_IP:80/your-project-name`):
    + Use HTTP, without using Connection Pooling, 10 threads in JMeter.
    + Use HTTP, 1 thread in JMeter.
    + Use HTTP, 10 threads in JMeter.

In all cases, if not mentioned otherwise, your Fabflix codebase is assumed to use both the Prepared Statements and Connection Pooling optimization techniques.
If more than one JMeter thread is to be used, each thread should start a new session in Tomcat (i.e., threads should not share a session-id).

## Demonstration
1. Show your AWS EC2 page and GCP Console Page which shows your account and IP of the instances that are running.
2. On your local machine, run 3 JMeter test plans as below, each for 5 minutes:
   + Single-instance version, test-case#3 which is using HTTPS, 10 threads in JMeter;
   + Scaled-instance version, test-case#2 which is using HTTP, 10 threads in JMeter, using the AWS load balancer.
   + Scaled-instance version, test-case#2 which is using HTTP, 10 threads in JMeter, using the GCP load balancer.
   + You can kill the JMeter for each test plan after 5 minutes limit.
3. On your local machine, run the `log_processing.*` script against the sets of log files generated from the above 3 test plans; show the calculated TS/TJ time for each test plan. 

https://youtu.be/wBpmTXq0rW8
