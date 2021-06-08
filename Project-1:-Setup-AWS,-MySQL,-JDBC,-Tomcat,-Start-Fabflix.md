## Tasks
### Setup an AWS Instance
1. Go to ​AWS Console (Links to an external site.) to sign up. You will need to enter a valid credit card. Don't worry; as long as you choose a free-tier instance and remove it after the end of the quarter, you will not be charged.
2. When you are done, log in to the AWS console.
3. Launch a new Ubuntu 20.04 free-tier t2.micro EC2 instance. Notice that you need to generate and download a key to ssh to the machine, and it may take a few minutes for the instance to be initialized.
4. After the instance is running, you will see a public IP address assigned to it. Keep this IP: you are required to give us this IP to demo project 1.
5. When viewing the list of instances, you can click on the "connect" button, on the top to get instructions on how to use SSH to connect to the instance. By default, only the SSH port, 22, is open. In order to get other services (e.g., HTTP, HTTPS, and Tomcat) to be available to other machines, you will need to open the corresponding ports. To do so, when the instance is checked, select the security group, go to the "inbound" tab, and add more rules.

The name of the instance you will be launching is: ```Ubuntu Server 20.04 LTS (HVM), SSD Volume Type```

### Setup MySQL and Tomcat 
#### Development Machine
* Install Java 11
* Setup MySQL
  1. Install MySQL 8.0
  2. Enable logging on MySQL
     * By default, MySQL doesn't enable logging. To enable it, run the following
       ```
       shell> mysql -u root -p
       mysql> SET GLOBAL general_log = 'ON';
       mysql> exit
       ```
     * Run the following command to find the MySQL file log file and its path: `shell> mysql -u root -p -se "SHOW VARIABLES" | grep -e log_error -e general_log -e slow_query_log -e datadir`
     * Pay attention to the path in the general_log_file line or datadir line
     * Monitor the ".log" files under this folder: ```shell> sudo tail -f /usr/local/mysql/data/dhcp-v044-069.log```
* Setup Tomcat
  1. Install Tomcat 9
  2. Enable Tomcat Logging
     * By default, Tomcat logging is enabled.
     * Log files are located in logs folder in your Tomcat installation directory. Monitor log files by running the command: ```shell> sudo tail -f /var/lib/tomcat9/logs/*```

#### Production (AWS) Machine
* Install [Java 11](https://linuxize.com/post/install-java-on-ubuntu-20-04/)
* MySQL
  1. Install [MySQL 8.0](https://www.techiediaries.com/ubuntu/install-mysql-8-ubuntu-20-04/) on Ubuntu
  2. Enable MySQL Logging (same as Development Environment)
* Tomcat
  1. Install [Tomcat 9](https://linuxhint.com/install_apache_tomcat_server_ubuntu/) on Ubuntu
  2. Setup its application app manager page and test it using the URL ​http://YOUR_PUBLIC_IP:8080/manager/html. Open port 8080. 
  3. Enable Tomcat Logging (same as Development Environment)

### Create a MySQL Database on the development machine 
Create a database called ```moviedb``` with the following tables:
* movies
  * id (primary key, required)
    * varchar(10)
  * title (required)
    * varchar(100)
  * year (required)
    * integer
  * director (required)
    * varchar(100)
* stars
  * id (primary key, required)
    * varchar(10)
  * name (required)
    * varchar(100)
  * birthYear
    * integer
* stars_in_movies
  * starId (primary key, required)
    * varchar(10)
    * Reference stars.id
  * movieId (primary key, required)
    * varchar(100)
    * Reference movies.id
* genres
  * id (primary key, required)
    * integer
    * `AUTO_INCREMENT`
  * name (required)
    * varchar(32)
* genres_in_movies
  * genreId (primary key, required)
    * integer
    * Reference genres.id
  * movieId (primary key, required)
    * varchar(10)
    * Reference movies.id
* customers
  * id (primary key, required)
    * integer
    * `AUTO_INCREMENT`
  * firstName (required)
    * varchar(50)
  * lastName (required)
    * varchar(50)
  * ccId (required)
    * varchar(20)
    * Reference creditcards.id
  * address (required)
    * varchar(200)
  * email (required)
    * varchar(50)
  * password (required)
    * varchar(20)
* sales
  * id (primary key, required)
    * integer
    * `AUTO_INCREMENT`
  * customerId (required)
    * integer
    * Reference customers.id
  * movieId (required)
    * varchar(10)
    * Reference movies.id
  * saleDate (required)
    * date
* creditcards
  * id (primary key, required)
    * varchar(20)
  * firstName (required)
    * varchar(50)
  * lastName (required)
    * varchar(50)
  * expiration (required)
    * date
* ratings
  * movieId (primary key, required)
    * varchar(10)
    * Reference movies.id
  * rating (primary key, required)
    * float
  * numVotes (required)
    * integer

The table-creation SQL statements should be written in a createtable.sql file. All varchar() fields for which there is no data (i.e., the fields contents are missing or unknown) are the empty string (''); other non-required fields which have no data are null. Required fields have the constraint that they are not null. 

Download https://grape.ics.uci.edu/wiki/public/raw-attachment/wiki/cs122b-2019-winter-project1/movie-data.sql to populate the tables.

### Setup IDE on the development machine 
#### Install IntelliJ IDEA Ultimate
Apache Tomcat makes hosting your applications easy and IntelliJ IDEA makes development easy.
1. Obtain a [Free Educational License](https://www.jetbrains.com/community/education/#students)
2. Install IntelliJ IDEA Ultimate 2019.3.4
3. Register your license to IntelliJ IDEA Ultimate by logging in with your license

#### Create Project in IntelliJ
1. Make sure IntelliJ IDEA, Java, and Maven are setup properly.
2. Click "Create New Project" on the main panel.
3. Select Java -> Java EE -> Web Application(4.0), then click Next.
4. Enter your project name and click "Finish"
5. Right-click your project folder in the left upper corner and select "Add framework Support"
6. Scroll down and select "Maven" then click OK
7. `pom.xml` is the configuration file used by maven to build your project. Right-click the file "pom.xml" and open it with a text editor. Add the following code block:
  ```
  <dependencies>
    <dependency>
      <groupId>mysql</groupId>
      <artifactId>mysql-connector-java</artifactId>
      <version>8.0.23</version>
    </dependency>
    <dependency>
      <groupId>javax.servlet</groupId>
      <artifactId>javax.servlet-api</artifactId>
      <version>3.1.0</version>
      <scope>provided</scope>
    </dependency>
  </dependencies>
  <build>
    <finalName>your-project-name</finalName>
  </build>
  ```

You need to click "Import Changes" to update your project.

8. You can create Java File by right-clicking `src/main/java` -> New -> Java Class. Type the class name. If you want to create Java Servlet, you will need to make them inherit the HttpServlet class.

#### Import Project to IntelliJ
1. Open IntelliJ -> File -> New -> Project from Existing Sources...
2. Unzip the zip file and select the folder in your file system.
3. Select "Import project from external model" and click "Maven"
4. In order to run the application, you still need to configure Tomcat with IntelliJ.

#### ​IntelliJ IDEA Tomcat Configuration
##### Tomcat Plugin
File –> Settings –> Plugins –> Make sure Tomcat and TomEE Integration is checked.

##### Configuration
1. Click Run –> Edit Configurations.
2. Choose Tomcat Server -> Local (If you cannot find Tomcat Server, click # more items..)
3. Click "Configure" on the right side of the application server and you will see a popup window.  Click the folder icon on the right side of Tomcat Home. Then choose the path of your Apache Tomcat folder.
   + Tomcat Home is `/usr/share/tomcat9`
   + Tomcat Base Directory is `/var/lib/tomcat9`
4. Click OK twice.
5. You will see a Warning on the bottom of the window. Click Fix. 
6. Click Apply then OK. Now you've finished the configuration. 
   + Choose `cs122b-spring21-team-20:war`.
7. Rename application context to `/cs122b-spring21-team-20-war`
8. You can use the Run/Debug button in the right upper corner to Run/Debug your program.

##### Logging
1. After IntelliJ starts, click "Edit Configuration" in the right upper corner.
2. Click the Log section. The log file content is displayed on the console by default.
   * It's better to enable Localhost Access log.
   * You can also output the log into a file.

#### Setup Maven
Maven is a tool to manage project dependencies and automate the build process. It is built-in with IntelliJ IDEA. But to run it on the command line you also need to install maven on your development machine: ```sudo apt install maven```.

#### Setup .gitignore file
When putting your project code in the Git repository, a good practice of using Git is to only put the source code files in the Git repository, and ignore all the compiled files and other irrelevant files. The purpose of `.gitignore` file is to tell git to ignore certain files according to some patterns.

We provide a sample [gitignore download file](https://grape.ics.uci.edu/wiki/public/attachment/wiki/cs122b-2019-winter-project1/gitignore) that you can directly use in your project. Download the file and put the file into your project git folder. Then rename the file from `gitignore` to `.gitignore`. Git will then automatically read the ".gitignore" file and ignore the unnecessary files.

### Implement Movie List Page, Single Movie Page, Single Star Page
For Project 1, you only need to implement the Movie List, the Single Movie, and the Single Star page of the Fablix Application. You'll implement other parts in Project 2. You do NOT need to implement other sorting and prev/next features. You must not:
* Implement any functionality in the web app using frameworks or scaffolding tools, such as DataTables.
* Store data directly in the frontend instead of the database.

#### Movie List Page
In Project 1, the Movie list Page shows the top 20 rated movies, sorted by the rating. You don't need to show all the movies. Each movie needs to contain the following information:
* Title
* Year
* Director
* First three genres (order does not matter)
* First three stars (order does not matter)
* Rating

#### Single Movie Page
From Movie List Page or Single Star Page, if the user clicks on a movie (hyperlinked), the corresponding Single Movie page displays all the information about the movie, including:
* Title
* Year
* Director
* All genres
* Sll stars (hyperlinked)
* Rating

#### Single Star Page
From Movie List Page or Single Movie Page, if the user clicks on a star (hyperlinked), the corresponding Single Star Page displays all the information about this star, including:
* Name
* Year of birth (N/A if not available)
* All movies (hyperlinked) in which the star acted

#### Jump Requirement
The user can jump between Single Movie Page and Single Star Page following hyperlinks.
The user can jump back to Movie List Page from any of the single pages.

## Demonstration
* Commit check
  * Clone your git repo to AWS instance: `git clone <repo url>`. This step is to make sure you have a clean repo.
  * `cd` into your repo and run `git log`, show your latest commit.
* Build a MySQL database and populate data on AWS MySQL
  * Show all databases, should not have `moviedb` now: `mysql -u testuser -p -e "show databases;"`
  * Build `moviedb`: `mysql -u testuser-p < create_table.sql`
* Populate the data: `mysql -u testuser -p --database=moviedb < /home/ubuntu/movie-data.sql`
* Show data counts: `mysql -u testuser -p -e "use moviedb;select count(*) from stars;select count(*) from movies;"`
* Deploy web application on AWS instance:
  * Inside your repo, where the pom.xml file locates, build the war file: `mvn package`
  * Show tomcat web apps, it should NOT have the war file yet: `ls -lah /var/lib/tomcat9/webapps/`
  * Copy your newly built war file: `cp ./target/*.war /var/lib/tomcat9/webapps/`
  * Show tomcat web apps, it should now have the new war file: `ls -lah /var/lib/tomcat9/webapps/`
  * Show the website in web browser
* Refresh the tomcat manager page.
* Click the project link, which goes to the landing page (could be the Movie List Page).
* Navigate to Movie List Page. Scroll up and down to show all 20 movies if needed.
* On the Movie List Page, click on a movie title hyperlink. Should jump to Single Movie Page. Show all information on the Single Movie Page.
* On the Single Movie Page, click on a star name hyperlink. Should jump to Single Star Page. Show all information on Single Star Page.
* On the Single Star Page, return to Movie List Page, without using browser history. You can do this by clicking a button or link.
* Click a star name (to Single Star Page) then click a movie played by that star (to Single Movie Page), and return to Movie List Page.

https://youtu.be/L8RVyPD9MSU