## Tasks
### Implement the Login Page
* The landing page of the Fabflix could either be 
  * Login Page. Any other URLs should be redirected to Login Page if not logged in yet. 
  * Main Page with a "Login" link/button to Login Page. Any other URLs should be redirect to Login Page if not logged in yet. 
* Customer cannot perform any search, browse, shopping cart action until login. 
* To log into the system, customers need to enter correct email and password. 
  * You are required to use HTTP POST instead of HTTP GET so that the username and password will not be displayed on the address bar. 
  * Customers' password should be hidden (as "***") when entered in the input box. 
  * When authenticating user input information, columns email and password in customers table can be used for reference. 
  * Show different error messages when the user entered wrong information. 
* After logged in, customers should be redirected to Main Page, which will be implemented in next Task. 
* Optionally, you could add "Logout" button to all pages after login.

### Implement the Main Page (with Search and Browse)
Customers will be directed to Main Page after log in. Customers can search and browse movies on the Main Page.

* If you separate search and browse pages, you need to have the links to them on the Main Page.
* Customers need to be logged in to perform search or browse. Optionally, Main Page could be your landing page and have a "Login" link/button to Login Page. 
* Searching
  * Customers can search for movies by single or multiple conditions
    * Title
    * Year (should not support substring search)
    * Director
    * Star's name
  * When customers search for movies by multiple conditions, you should use AND logic to combine conditions.
  * Customers can click on the search button to jump to Movie List Page showing all the movies matching the search condition.
  * Substring matching
    * Should support "substring matching" so that customers do not have to provide an exact value for an attribute. For example, if search by title keyword: "term", movies such as "Terminal" and "Terminator" should be returned.
    * Only String (VARCHAR) fields are required to support substring matching. Thus, year should not support it.
    * You can use the "LIKE" and "ILIKE" SQL operators for pattern matching in any way you wish:
      * Note that `pattern` often consists of wildcards.
        * `A_Z`: All strings that start with 'A', then follow by a single character, and end with 'Z'. E.g. 'ABZ' and 'A2Z'. However, 'AKKZ' does not satisfy the condition.
        * `ABC%`: All strings that start with 'ABC'. E.g. 'ABCD' and 'ABCABC'.
        * `%XYZ`: All strings that end with 'XYZ'. E.g. 'WXYZ' and 'ZZXYZ'.
        * `%AN%`: All strings that contain the pattern 'AN' anywhere. E.g. 'LOS ANGELES' and 'SAN FRANCISCO'.
        ```
        SELECT "column_name"
        FROM "table_name"
        WHERE "column_name" LIKE pattern
        ```
    * Customer input should just be keywords. Should NOT expect customer input to have any wildcards characters.
    * You should include how and where you use the LIKE/ILIKE predicate in your README.md.
* Browsing
  * When browsing by movie genres
    * Customers should have a list of all hyperlinked genres, sorted alphabetically.
    * Customers can click on a hyperlinked genre to jump to Movie List Page showing all the movies matching the genre.
  * When browsing by movie title
    * Customers should have a list of sorted single alphanumerical (0,1,2,3..A,B,C...X,Y,Z) characters. Additionally, include a character "*" in this list. 
    * Customers can click on a hyperlinked character to jump to Movie List Page and show all the movies whose title are starting with that character (for "*", it should match for any movie whose title starts with non-alphanumerical characters).
    * Letters are case insensitive.

[[https://i.ibb.co/qdvYRy6/design-diagram.jpg]]

### Implement the Movie List Page, Single Pages & Jump Functionality 
#### Movie List Page (Extended from Project 1)
* Customers can find search or browse results on this page.
  * The results should have at least the following informations of movie
    * Title (hyperlinked to the corresponding Single Movie Page)
    * Year
    * Director
      * First three genres
        * Sorted by alphabetical order.
        * Each hyperlinked, as equivalent to browse by this genre.
      * First three stars
        * Sorted by numbers of movies played (that are found in moviedb), decreasing order. Use alphabetical order to break ties.
        * Each hyperlinked to the corresponding Single Star Page.
    * Rating
* Sorting
  * Customers can sort the list by either first "title" then "rating", or first "rating" then "title", both in either ascending or descending order. (First "title" then "rating" means that use title to sort and use rating to break ties.)
* Previous/Next
  * As there could be many movies that need to be shown on the Movie List Page, each page should only display a certain number (N) of movies.
  * The page should have "Prev"/"Next" buttons which allow customers to view all the movies. Your website should allow customers to change the number of movies ("N") shown per page.
  * Customers can click on a drop-down menu to choose "N" from a list of predefined values: 10, 25, 50, 100.
  * Pagination results should be fetched from the database. You can NOT cache more than 100 records in the frontend or backend servlet.

#### Single Pages (Extended from P1)
* Single Movie Page should add:
  * All genres (same as MovieListPage, but not only first 3)
    * Sorted by alphabetical order.
    * Each hyperlinked, as equivalent to browse by this genre.
  * All stars (same as MovieListPage, but not only first 3)
    * Sorted by numbers of movies played (that are found in moviedb), decreasing order. Use alphabetical order to break ties. 
    * Each hyperlinked to the corresponding Single Star Page.
  * Rating
* Single Star Page should add:
  * All movies
    * Sorted by year, decreasing order. Use alphabetical order to break ties. 
    * Each hyperlinked to the corresponding Single Movie Page. 

#### Jump Functionality
* Customers can jump among Movie List Page, Single Movie Page, and Single Star Page using buttons or links instead of browser history. 
  * Customers can jump between Single Movie Page and Single Star Page following hyperlinks. (same as Project 1)
  * Customers can jump back to Movie List Page from any of the single pages. (same as Project 1)
  * The status of Movie List Page should be maintained, if returned from single pages. For example, if a customer search for "Jacky Chan" and goes to the third page of the search result, and clicks a movie "Police Story" to a Single Movie Page. The customer then clicks a star "Brigitte Lin" to a Single Star Page. The customer should now be able to click a button to go back to Movie List Page at the third page for the search result. The returned Movie List Page should have the same search/browse condition, same sorting, same pagination setup as before. Note: should use session instead of browser history.


### Implement the Shopping Cart
Customer can purchase movies (multiple copies allowed). You can generate a random price in moviedb for each movie. The to-be-purchased movies can be stored in the shopping cart.

* Shopping Cart Page
  * Movie title
  * Quantity of each movie
  * Price of each movie (you can decide, possibly randomize some value in moviedb)
  * Total price 
  * Allow customers to increase/decrease/delete quantity
  * A "Proceed to payment" button to Payment Page
* Payment Page
  * Display total price of the shopping cart
  * Ask customers for
    * First name of credit card holder
    * Last name of credit card holder
    * Credit card number
    * Expiration date
  * Note that credit card holder does not necessarily need to match customer name.
  * Should have a "Place Order" button  to proceed to Place Order action. 
* Place Order action
  * This action should be using HTTP POST instead of HTTP GET.
  * The transaction succeeds only if customers can provide correct payment information which matches a record in the credit cards table (not those in the customers table).
    * If the transaction succeeds, it should be recorded in the system (in the "sales" table) and a confirmation page should be displayed. You might need to alter the "sales" table in order to support multiple copies of movie.
    * If failed, it should return back to Payment Page with an error message for customers to re-enter payment information.
* Add to Shopping Cart Button
  * For all pages that display movie information (Movie List Page and Single Movie Page), each movie should have an "Add to Shopping Cart" button. Customers can click the button to increase the quantity of this movie in the shopping cart. A message should display to indicate success/failure.
* Checkout Button
  * All pages except the Login Page should have a "Checkout" button. Customers should be directed to the Shopping Cart Page when clicking "Checkout" button. 

## Demonstration
* Commit check
  * Clone your git repo to AWS instance: `git clone <repo url>`. This step is to make sure you have a clean repo.
  * `cd` into your repo and run `git log`, show your latest commit.
* Show database and data on AWS MySQL:
  * Show your data counts: `mysql -u testuser -p -e "use moviedb;select count(*) from stars;select count(*) from movies;"`
  * Show that you have no sales records made at the time before demo: `mysql -u testuser -p -e "select * from sales where saleDate={demo date};"`
* Deploy your web application on AWS instance
  * Inside your repo, where the pom.xml file locates, build the war file: `mvn package`
  * Show tomcat web apps, it should NOT have the war file: `ls -lah /var/lib/tomcat9/webapps/`
  * Copy your newly built war file: `cp ./target/*.war /var/lib/tomcat9/webapps/`
  * Show tomcat web apps, it should now have the new war file: `ls -lah /var/lib/tomcat9/webapps/`
* Show your website in your web browser:
  * Make sure you have Network Panel opened in your web dev tools, filter with XHR, aside from your web app. 
  * Refresh the tomcat manager page. You should see a new project (just deployed): project 2.
  * Login 
    * Click the project link, which goes to your website's landing page (could be the Main Page or Login Page).
    * Manually type in browser address bar, with some other urls, for example, "/shopping-cart", or "/api/checkout", pages should be all redirected to Login Page because your are not login yet.
    * Enter email/account "a@email.com" with a wrong password. click login, an error message should display.
    * Enter correct password "a2" for the same email/account. click login, it should succeed and redirect to Main Page.
  * Searching and add to cart
    * From Main Page, navigate to searching feature. 
    * Search by title "term" and star "tom", add a movie (refer as A) to shopping cart.
    * Search by director "vid m" and year "2007", add a movie (refer as B) to shopping cart.
    * Search by title "The Terminal" and star "Tom Hanks" and year 2004, add this movie (same as A) to shopping cart.
  * Browsing and add to cart
    * From Main Page, navigate to browsing feature 
    * Browse by title "Z".
    * Browse by title "*".
    * Browse by genre "Drama",
      * Click on another genre, go to a new Movie List Page;
      * Select one movie from the new list, go to single Movie Page;
      * From Single Movie Page, add the movie (refer as C) to shopping cart.
  * Pagination, sorting, jumping functionality
    * Search with title "love", display with order rating desc, title asc as tie-breaker, 100 items per page.
    * On page 1, try to go to prev page (should not work, or no button).
    * Go to last page, try to go to next page (should not work, or no button).
    * Change the Movie List Page to display with order rating asc, title desc as tie-breaker, 25 items per page.  
    * With order rating asc, title desc as tie-breaker, 25 items per page, go to the 3rd page, click the first movie, then first star of that movie, jump back to Movie List Page. it should go back to "love" search result at 3rd page, with order rating asc, title desc as tie-breaker, 25 items per page, as before.
  * Shopping Cart
    * Navigate to Shopping Cart Page, by clicking any checkout button on any pages after login.
    * Should display 3 movies (4 copies) in total: A, B from search, C from browsing. The movie "The Terminal" (A) should have 2 copies. So quantities now: A-2, B-1, C-1.
    * Change Movie A quantity to 1, refresh shopping cart page, quantities should be A-1, B-1, C-1.
    * Change Movie B quantity to 3, refresh shopping cart page, number should be A-1, B-3, C-1.
    * Delete Movie C, refresh shopping cart page, number should be A-1, B-3.
    * Proceed to payment.
* Payment Page
  * Enter wrong credit card information. Appropriate error messages should display.
  * Enter correct credit card information, place the order.
  * A sale conformation page should show.
  * Show new sales records: `mysql -u testuser -p -e "select * from sales where saleDate={demo date};"`

https://youtu.be/xK03Eq6qxYc
