# Project 1: Setup AWS, MySQL, JDBC, Tomcat, Start Fabflix
https://youtu.be/L8RVyPD9MSU

## Recording Procedure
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
* Repeat step 4 - 6: this time click a star name (to Single Star Page) then click a movie played by that star (to Single Movie Page), and return to Movie List Page.