## Tasks

## Demonstration
Commit check:
Clone your git repo to AWS instance: `git clone <repo url>`. This step is to make sure you have a clean repo.
`cd` into your repo and run `git log`, show your latest commit.
Failure to show commit check will result in an instant 0 of the project.
Show database and data on AWS MySQL:
show your data counts: 
mysql -u mytestuser -p -e "use moviedb;select count(*) from stars;select count(*) from movies;"
show that you have no sales records made at the time before demo:
mysql -u mytestuser -p -e "select * from sales where saleDate ={demo date};"

Deploy your web application on AWS instance:
inside your repo, where the pom.xml file locates, build the war file:
mvn package
show tomcat web apps, it should NOT have the war file yet:
ls -lah /var/lib/tomcat9/webapps/
copy your newly built war file:
cp ./target/*.war /var/lib/tomcat9/webapps/
show tomcat web apps, it should now have the new war file:
ls -lah /var/lib/tomcat9/webapps/
Show your website in your web browser:
make sure you have Network panel (Links to an external site.) opened in your web dev tools, filter with XHR, aside from your web app. 
refresh the tomcat manager page. You should see a new project (just deployed): project 2.
Login 
click the project link, which goes to your website's landing page (could be the Main Page or Login Page).
manually type in browser address bar, with some other urls, for example, "/shopping-cart", or "/api/checkout", pages should be all redirected to Login Page because your are not login yet.
enter email/account "a@email.com" with a wrong password. click login, an error message should display.
enter correct password "a2" for the same email/account. click login, it should succeed and redirect to Main Page.
Searching and add to cart:
From Main Page, navigate to searching feature. 
Search by title "term" and star "tom", add a movie (refer as A) to shopping cart.
Search by director "vid m" and year "2007", add a movie (refer as B) to shopping cart.
(if you do not support substring matching), show searches with exact match instead: the provided queries are substrings.
Search by title "The Terminal" and star "Tom Hanks" and year 2004, add this movie (same as A) to shopping cart.
Now you should have two copies of "The Terminal" (movie A) in the shopping cart.
Browsing and add to cart
From Main Page, navigate to browsing feature 
Browse by title "Z".
Browse by title "*".
Browse by genre "Drama",
click on another genre, go to a new Movie List Page;
select one movie from the new list, go to single Movie Page;
from Single Movie Page, add the movie (refer as C) to shopping cart.
Pagenation, sorting, jumping functionality:
Search with title "love", display with order rating desc, title asc as tie-breaker, 100 items per page.
on page 1, try to go to prev page (should not work, or no button).
go to last page, try to go to next page (should not work, or no button).
change the Movie List Page to display with order rating asc, title desc as tie-breaker, 25 items per page.  
with order rating asc, title desc as tie-breaker, 25 items per page, go to the 3rd page, click the first movie, then first star of that movie, jump back to Movie List Page. it should go back to "love" search result at 3rd page, with order rating asc, title desc as tie-breaker, 25 items per page, as before.
Shopping Cart:
Navigate to Shopping Cart Page, by clicking any checkout button on any pages after login.
Should display 3 movies (4 copies) in total: A, B from search, C from browsing. The movie "The Terminal" (A) should have 2 copies. So quantities now: A-2, B-1, C-1.
The following steps, make sure you refresh your shopping cart page after each operation:
Change Movie A quantity to 1, refresh shopping cart page, quantities should be A-1, B-1, C-1.
Change Movie B quantity to 3, refresh shopping cart page, number should be A-1, B-3, C-1.
Delete Movie C, refresh shopping cart page, number should be A-1, B-3.
Proceed to payment.
Payment Page:
Enter wrong credit card information. Appropriate error messages should display.
Enter correct credit card information, place the order.
A sale conformation page should show.
On terminal, mysql, show new sales records: mysql -u mytestuser -p -e "select * from sales where saleDate ={demo date};"

https://youtu.be/xK03Eq6qxYc