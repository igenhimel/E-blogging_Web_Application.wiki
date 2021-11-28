# Use Case Details

## Title : Create an new account

**Actor:** blogger<br>

**Scenario:** <br>

* Go to "E-blogging Web Application" and the system serves with the Signup  page.
* Enter username, email, password, confirm password.
* System authenticates user id and information.
* Store new user accounts into the database.

**Exception:**<br>
* No database connection.
* Required page not found.

**Pre-condition:**<br>

* Blogger has a device with stable internet connection
* URL of signup page.

**Post-condition:**<br>

* Successful: Refer to the login page.
* Unsuccessful: Show Display error message and stay in signup page. 

## Title: Log in

**Actor:** blogger<br>

**Scenario:** <br>

* Go to "E-blogging Web Application" and the system serves with the login page
* Bloggers give username and password.
* System authenticate users.
* Store logged-in user information in cookies and sessions

**Exception:**<br>

* Handling unregistered users & redirecting them to the login page.
* No database connection.
* Required page not found.

**Pre-condition:**<br>

* Actors have a device with an internet connection.
* Actors need to register/ create an account first.
* URL of login page from the web browser.

**Post-condition:**<br>

* Successful: Valid user logged in and refer to the profile page
* Unsuccessful: Authentication failed, stay in to the login page.

