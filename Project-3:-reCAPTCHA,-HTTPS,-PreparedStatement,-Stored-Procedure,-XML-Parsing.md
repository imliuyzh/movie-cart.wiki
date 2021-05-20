## Tasks

## Demonstration
* Commit check
  * git clone your git repo to AWS instance: `git clone <repo url>`. This step is to make sure you have a clean repo.
  * cd into your repo and run `git log`, show your latest commit.
* Show database and data on AWS MySQL
  * Show your data counts: `mysql -u testuser -p -e "use moviedb;select count(*) from stars;select count(*) from movies;"`
    * Should not contain the data from XML yet.
  * Show your encrypted passwords: `mysql -u testuser -p -e "use moviedb;select * from customers;"`
  * show you do not have movies that will be entered: `mysql -u testuser -p -e "use moviedb;select * from movies where title like 'movie%';" `
* Deploy your web application on AWS instance
  * Inside your repo, where the pom.xml file locates, build the war file: `mvn package`
  * Show tomcat web apps, it should NOT have the war file yet: `ls -lah /var/lib/tomcat9/webapps/`
  * Copy your newly built war file: `cp ./target/*.war /var/lib/tomcat9/webapps/`
  * Show tomcat web apps, it should now have the new war file: `ls -lah /var/lib/tomcat9/webapps/`
* Show your XML parsing on your terminal (ssh to AWS)
  * Move your XML data files to a location that your XML parser will need.
  * Build and execute your parser. 
  * An inconsistency report should be output to console or a file, and will be checked later.
  * The entire parsing time cannot exceed 15 minutes on AWS machine. 
* Show your website in your web browser
  * Use HTTPS to go to your website. Manually change it to HTTP with port 8080, it should be redirected to HTTPS correctly.
  * Login with a customer credential.
    * First without using reCAPTCHA, an error message should be displayed.
    * Then use reCAPTCHA and login, it should succeed.
    * Show that there is no access to employee dashboard with customer's account.
  * Login with the employee credentials email "classta@email.edu" and password "classta".
    * Go to employee dashboard.
      * Skim through the metadata of your database.
    * Go to add a star:
      * Enter star name "Star1" and birth year "2021", add it, a confirmation message should be displayed with the generated star ID.
    * Go to add a movie:
      * Enter movie name "Movie1", director "Director1", year 2021, genre "Genre1" (new), star "Star2" (new), add it, a confirmation message should be displayed with the generated Movie ID, Genre ID, and the star ID.
      * Enter movie name "Movie2", director "Director1", year 2021, genre "Genre1" (existing), star "Star1" (existing), add it, a confirmation message should display with the generated Movie ID, and the existing star ID, Genre ID, that was found.
      * Enter movie name "Movie1", director "Director1", year 2021, genre "Genre2" (new), star "Star2" (existing), add it, an error message should be displayed due to duplicated movie.
* After XML parsing is finished, examine the data you entered:
  * Browse movie by genre "Genre1". Two movies ("Movie1" and "Movie2") should show up. Click each of the movies to go to Single Movie Page, show star and genre information.
  * Search movie by title "Movie", same two movies should show up.
  * Choose any two movies from the following and display the Single Movie Page of each (those are from the XML file):
    * Mission Impossible
    * Forrest Gump
    * The Godfather
    * Star Wars
    * The Silence of the Lambs
    * The Matrix
* Show your inconsistency report from XML parser.  

https://youtu.be/xwlwgKjM8-E