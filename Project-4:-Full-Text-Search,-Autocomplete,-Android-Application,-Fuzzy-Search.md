## Tasks
### Improving the Fabflix by Full-text Search and Autocomplete
#### Full-text Search on the Movie Title
If the query string has multiple keywords, then each keyword should be treated as a prefix. For example, the query "good u" is first tokenized into two tokens: "good" and "u". The search results will be all the movie titles that contain a word starting with "good" and a word starting with "u", such as "The Good, The Bad and The Ugly", and "Goodbye Uncle Tom". Check the following Netflix screenshot as an example of full-text search.
+ Have a main search box on the Main Page (or a separate search page) of the Fabflix website, you can reuse the search box if you already have one from Project 2.
+ Implement full-text search with the query on movie title.
+ If the customers click the "Search" button, the site should jump to the Movie List Page that displays the full-text search results.

#### Autocomplete suggestion
As the customers type in the query in the search box character by character, the frontend should send the query to the backend server to get a list of suggestions, then display them in the dropdown list. Check the ​IMDB search interface as an example.
+ The Autocomplete is required to perform full-text search on movie title field.
+ The Autocomplete suggestion list should not have more than 10 entries.
+ The Autocomplete should support keyboard navigation using ↑ ↓ arrow keys. When a suggestion entry is selected, the entry should be highlighted, the text (query) in the search box should be changed to the entry's content (say, movie title).
+ Clicking on any of the suggestion entries, or pressing "Enter" Key if an entry is selected during keyboard navigation, it should jump to the corresponding Single Movie Page directly.
+ If the customer just presses "Enter" Key or clicks the search button without selecting any suggestion entry, it should perform the same full-text search action as stated above in the "full-text Search" requirement.
+ When the customer types only one or two characters, it should not perform any Autocomplete search because the results may not be helpful yet. You should only perform the Autocomplete search when the customer types in at least 3 (>= 3) characters.
+ When the customer types in the query, it should not perform the Autocomplete search on every keystroke because the customer is still typing. Moreover, you don't want to send too many requests to the backend at the same time. Set a small delay time (300ms) so that the frontend only performs the Autocomplete search after the customer stops typing for that delay.
+ If the Autocomplete query has been sent to backend server before, it is not ideal to send the duplicate query to the backend server again (for example, when the customers delete some of the characters from the query).
    + Cache the suggestion list of each query (that has been sent to backend server) in the frontend, you can use LocalStorage or SessionStorage.
    + Every time when  Autocomplete search is triggered, first check if the query and its suggestion list are in the cache. If not, then send the query to the backend server to get a new suggestion list.
+ The Autocomplete search needs to be very fast. Note that the total running time the customer feels is "delay time + query time". Make sure that each Autocomplete search finishes within 2s.
+ In order to verify that the implementation satisfies the requirements, please print logs to the Javascript console using "console.log()".
    + The logs are outputting to DevTools "Console" panel.
    + Print and only print log for the following cases
        + The Autocomplete search is initiated (after the delay);
        + Whether the Autocomplete search is using cached results or sending an ajax request to the server;
        + The used suggestion list (either from cache or server response).
        
We recommend you use a Javascript autocomplete library instead of implementing the autocomplete on your own. There are many autocomplete libraries, such as ​https://github.com/devbridge/jQuery-Autocomplete. The autocomplete library can help you easily achieve some of the requirements.

### Developing an Android App for Fabflix
+ Login page, which should behave like the website login page. (without reCAPTCHA).
    + Use HTTPS Connections to communicate with backend server.
    + Self-signed HTTPS certificates check is disabled by the NukeSSLCerts class, which is invoked inside NetworkManager.
    + Sessions are maintained by the CookieHandler and CookieManager set in the NetworkManager class.
+ Movie List Page
    + Displays a ListView of the movies searched. When a customer clicks on an item, it should show the corresponding Single Movie Page in a new activity.
    + Each item on the result list should contain the information of a movie: title, year, director, the first 3 genres (hyperlink is optional), the first 3 stars (hyperlink is optional), the same as Project 2.
    + Pagination on the search result list. Previous and Next buttons are required, and the page size is limited to 20.
+ Single Movie Page
    + Single Movie Page should contain the movie title, year, director, all genres (hyperlink is optional), all stars (hyperlink is optional).
+ Main Page
    + A search box that has the same behavior as the full-text search requirement in task 1 (searching in movie title). Autocomplete is optional.
+ (Optional) Single Star Page
+ It is not allowed to use the Android WebView.

### Fuzzy Search Using User Defined Functions (Extra Credit)
The designers usually take the approach that consists of SQL LIKE query and a Levenshtein (Edit Distance) Algorithm (LEDA) to implement the fuzzy search.

#### SQL LIKE
Most of you have implemented this in Project 2: substring matching.

#### LEDA algorithm
The LEDA algorithm, which is implemented as a dynamic function in C or C++, can be accessed using the interface `edth`. `edth` is a user defined function from the [flamingo library](http://flamingo.ics.uci.edu/toolkit). `edth` takes three parameters:
1. The first parameter is the key as a string.
2. The second parameter is the target string to be compared.
3. The third parameter is the maximum edit distance that the key string and target string can differ and still be considered similar to each other. 

`edth` returns a Boolean value indicating whether the key string and the target string are considered similar within the edit distance.

The fuzzy search should take the union of the results from LIKE and edth.

e.g. ```<name LIKE '%Schwarseneger%' /> OR <edth(name, 'Arnold Schwrzneggar', 2) />```

#### Remarks
+ Successfully implement and integrate fuzzy search into the searching functionality in Task 1 (main search and Autocomplete) and Task 2 (Android search).
+ You should carefully tune the fuzzy search edit distance threshold to make the fuzzy search result meaningful. Setting the edit distance too high might give you results irrelevant to your search query. For example, you could normalize the threshold based on the length of the query.
+ Your search results should combine the full-text search and fuzzy search. 

## Demonstration
+ Commit check
    + clone your git repo to AWS instance: `git clone <repo url>`. This step is to make sure you have a clean repo.
    + cd into your repo and run `git log`, show your latest commit.
    + Fail to show commit check will result in an instant 0 of project.
+ Deploy your web application on AWS instance:
    + Inside your repo, where the pom.xml file locates, build the war file: `mvn clean package`
    + Show tomcat web apps, it should NOT have the war file yet: `ls -lah /home/ubuntu/tomcat/webapps`
    + Copy your newly built war file: `cp ./target/*.war /home/ubuntu/tomcat/webapps`
    + Show tomcat web apps, it should now have the new war file: `ls -lah /home/ubuntu/tomcat/webapps`
+ Show your website in your web browser:
    + Open browser Devs Tools Console Panel.
    + Login as a customer into the Main Page, which has access to the main search bar.
    + Enter "lo" in the main search bar, hit Enter key directly, a normal full-text search should perform and jump to Movie-List Page, the autocomplete should not be triggered since only two characters are provided.
    + Enter "s lov" in the main search bar,  a dropdown suggestion list should show your autocomplete suggestions, use up/down arrow keys to navigate to the third suggestion, hit Enter key, the corresponding Single Movie Page should be redirected.
    + Enter "s lov" in the main search bar,  a dropdown suggestion list should show your autocomplete suggestions, use your mouse to click the last suggestion, the corresponding Single Movie Page should be redirected.
    + Quickly enter "love" in the main search bar (this is to test your autocomplete delay), only one query should be sent to the back-end, then delete "e" from the main search bar, then reenter "e".
    + Demo your fuzzy search result if you have implemented it.
+ Show your Android in the local emulator:
    + Show `git status` and `git log` on your local report to ensure the same version is used.
    + Build and deploy the APK on your local emulator (version: Android version 30, emulator Pixel 3a).
    + Go to login page
        + Enter email/account "a@email.com" with a wrong password. click login, an error message should display.
        + Enter the correct password "a2" for the same email/account. click login, it should succeed and redirect to Main Page.
        + In Main Page, enter "s lov" in the main search bar, hit Enter key, a Movie-List Page should display.
        + On the Movie List Page, navigate to the second page, select the first movie and jump to Single Movie Page.
        + Demo your fuzzy search result if you have implemented it.
        
https://youtu.be/n_Q5unWub8Q
