# Use Case Details

## Title : Create an new account

**Actor:** blogger  <br>

**Scenario:**  <br>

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

**Exception:** <br>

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

## Title: Create and Edit Profile

**Actor:** blogger<br>

**Scenario:** <br>

* Bloggers must give their full information including title,biodata.          
* Bloggers can upload their display picture.
* Bloggers can update their social media links.
    
**Exception:** <br>

**No database Found**
**Required Page Not Found**

**Pre-condition:**  <br>      

* Bloggers need to register or create an account first.
* Bloggers must need to login first
* Bloggers must have a device with proper internet connection

**Post-condition:** <br>

* Successful: bloggers will be refer to the profile page available to view their profile and edit their profile
* Unsuccessful: Due to server error or user will not be able to create or view their profile
 
## Title: View and Follow others profile

**Actor:** blogger<br>

**Scenario:** <br>

* Bloggers can view others profile when they click as desired name  from explore page
* Blogger can see other users post
* Bloggers can follow other bloggers 

**Exception:** <br>

* No database Found
* Required Page Not Found

**Pre-condition:** <br>

* Bloggers must need to login first when they follow other 
* Blogger must have a profile
* Bloggers must have a device with proper internet connection
 
**Post-condition:** <br>

* Successful: bloggers will  refer to the view page and they can follow each other 
* Unsuccessful: If users are not authenticate then they can’t follow other
 
## Title: Create new post/Edit post

**Actor:** Blogger<br>

**Scenario:** <br>

* Bloggers must use their title and post body. 
* Word limit for the post body: 5000 characters 
* Bloggers can use rich text editor for writing post
* Blogger can upload thumbnail photo
* Bloggers can update their posts.
* Bloggers can delete their posts.

**Exception:** <br>

* bloggers can upload only jpg and png file for thumbnail photo 
* No database Found
* Required Page Not Found
 
**Pre-condition:** <br>

* Bloggers need to register/ create an account first.
* Bloggers must need to login.
* Blogger must have a profile
* Bloggers must have a device with proper internet connection

**Post-condition:** <br>

* Successful: post will be available in the explore page.
* Unsuccessful: it will save to the draft
 
## Title: Explore post

**Actor:** Blogger<br>

**Scenario:** .<br>

* Blogger can see all the post
* Blogger can use filter option for seeing the post
* Multiple page facility will be provided
* Single post view possible for the user
* Bloggers can like or comment on other posts.
 
**Exception:** <br>

* No database Found
* Required Page Not Found

**Pre-condition:** <br>

* Bloggers must login for likes and comments in a post.
* Bloggers must have a device with proper internet connection

**Post-condition:** <br>

* Successful: posts will available to the explore page 
* Unsuccessful: Due to server error user will not be able to view explore page

## Title: Like and dislike

**Actor:** blogger<br>

**Scenario:** <br>

* Blogger can like or dislike to the other’s post 
* Blogger can see the like and dislike for a specific post

**Exception:** <br>

* No database Found
* Required Page Not Found

**Pre-condition:** <br>

* Bloggers need to register/ create an account first.
* Bloggers must need to login.
* Bloggers must have a valid profile.
* Bloggers must have a device with proper internet connection

**Post-condition:** <br>

* Successful: Bloggers can give their rating by like or dislike
* Unsuccessful: Due to server error or no database connection bloggers can not able to rating others posts.
           
## Title: Comments and replies

**Actor:** blogger<br>

**Scenario:** <br>

* Blogger can comment to the other’s post 
* Blogger can reply to the others comments
* Blogger can view other users comment and reply

**Exception:** <br>

* Handling too many comments at the same time can slow down server
* No database Found
* Required Page Not Found

**Pre-condition:** <br>

* Bloggers need to register/ create an account first.
* Bloggers must need to login.
* Bloggers must have a valid profile.
* Bloggers must have a device with proper internet connection

**Post-condition:** <br>

* Successful: Bloggers can give their feedback by comments and replies
* Unsuccessful: Due to server error or no database connection bloggers can not able to  feedback others posts

## Title: Bookmarks

**Actor:** blogger<br>

**Scenario:** .<br>

* Blogger can bookmark to the other’s post 
* Blogger can see instant bookmark post 
* Bloggers can see the bookmark post according to their wish and preferable time   

**Exception:** <br>

* No database Found
* Required Page Not Found

**Pre-condition:** <br>

* Bloggers need to register/ create an account first.
* Bloggers must need to login.
* Bloggers must have a valid profile.
* Bloggers must have a device with proper internet connection

**Post-condition:** <br>

* Successful: Bloggers can see the bookmarks post from their profile
* Unsuccessful: Due to server error or no database connection bloggers can not able to  bookmark others posts

## Title: Follow

**Actor:** Blogger <br>

**Scenario:** <br>

* Bloggers can follow other’s profile. 
* Blogger can see other blogger’s post in their timeline 
* Blogger can unfollow other user

**Exception:** <br>

* No database Found
* Required Page Not Found

**Pre-condition:** <br>

* Bloggers need to register/ create an account first.
* Bloggers must need to login.
* Bloggers must have a valid profile.
* Bloggers must have a device with proper internet connection

**Post-condition:** <br>

* Successful: Bloggers can see the others post in their timeline
* Unsuccessful: Due to server error or no database connection bloggers can not able to  follow others profile

## Title: Check Recent Notification 

**Actor:** blogger<br>

**Scenario:** <br>

* Blogger can check recent comment notification 
* Blogger can reply from the notification

**Exception:** <br>

* No database Found
* Required Page Not Found

**Pre-condition:** <br>

* Bloggers need to register/ create an account first.
* Bloggers must need to login.
* Blogger must have profile
* Bloggers must have a device with proper internet connection

**Post-condition:** <br>

* Successful: bloggers will receive notifications
* Unsuccessful: Due to server error or no database connection bloggers can not able to  see notification
 
## Title: Search Post

**Actor:** User<br>

**Scenario:**<br>

* Users can search preferable post according to their wish  
* No case sensitive issue for searching 

**Exception:** <br>

* No database Found
* Required Page Not Found

**Pre-condition:** <br>

* Bloggers must have a device with proper internet connection

**Post-condition:** <br>

* Successful: successful searching result will be provided 
* Unsuccessful:  No result found and try again 
 



