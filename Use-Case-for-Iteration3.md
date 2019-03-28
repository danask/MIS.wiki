## Requirements
- Full Use-cases with detailed specifications for the two current use cases for this iteration
- Diagram and descriptions

## Iteration2
- The two current use cases for this iteration: Role list, assign, and Movie search

## Menu Home
![](https://github.com/danask/MIS/blob/master/project%20documentation/uc1.png)
![](https://github.com/danask/MIS/blob/master/project%20documentation/Cap_Home.PNG)
- Use case: Menu bar and screen when user access to MIS. 
- Primary actor: Everyone
- Goal in context: To display the first page with navigation menu.
- Precondition: MIS has been installed properly and a user can access the correct URL. The account should be already registered and login properly. 
- Trigger: Access to the URL in Chrome and navigate the menu bar in the main page.
- Scenario: 
1) User: type the MIS URL to access the system
2) User: log in the page (Already created accounts are only accessible to login)
3) User: click ‘Login’ menu
4) User: click the one of menu to check if it move on the other page.
- Exceptions:
1)	The server or database is not installed properly, then it shows error message when click the ‘Sign in’.
2)	The features which do not support currently, it is just disabled.
3)	The design layout is not finished yet. So, it may not be clear to see the menu when hover the menu.
- Priority: Essential for users.
- When available: In the home page.
- Frequency of use: It is possible whenever you access the application.
- Channel to actor: Via web browser 
- Secondary actors: Administrator
- Channels to secondary actors: Support via email address
- Open issues:
1)	Is there a way to show the page as the size of screen?
2)	Is there any way to move on the other page? (Navigation bar)
3)	Can we access to login page any time?

## User Login

![](https://github.com/danask/MIS/blob/master/project%20documentation/uc2.png)

- Use case: Login the registered account information. 
- Primary actor: Everyone
- Goal in context: To login into the system.
- Precondition: The account should be already registered. MIS has been installed properly and a user can access the correct URL
- Trigger: In the main page, click ‘Login’ menu
- Scenario:
1) User: type the MIS URL to access the system
2) User: log in the page (Already created accounts are only accessible to login)
3) User: click ‘Login’ menu
4) User: display the user id and password.
- Exceptions:
1)	The server or database is not installed properly, then it shows error message when click the ‘Sign in’.
2)	If the username and password is incorrect then it will not allow to login.
3)	Only registered users can be allowed to login.
- Priority: Essential for registered users.
- When available: In the home page.
- Frequency of use: Only once it is possible to login the account.
- Channel to actor: Via web browser
- Secondary actors: Administrator
- Channels to secondary actors: Support via email address
- Open issues:
1)	Is there a way to login again into the incorrect account with username and password?
2)	Is there any way to logout from the system?
3)	How many users can login at a time?

## User Registeration
![](https://github.com/danask/MIS/blob/master/project%20documentation/uc3.png)

- Use case: Register to the MIS
- Primary actor: General user
- Goal in context: To register to the MIS when the user visits the MIS
- Precondition: MIS has been installed properly and a user can access the correct URL
- Trigger: In the login page, click ‘Sign up’ button
- Scenario:
1) User: type the MIS URL to access the system
2) User: click ‘Sign up’ button under log in page
3) User: input the user profile
4) User: click ‘Submit’
- Exceptions:
1)	The server or database is not installed properly, then it shows error message when click the ‘Sign up’
2)	Invalid ID, name and password are input in the registration form: ‘Submit’ doesn’t work.
3)	Duplicate ID does not allow in the registration form: ‘Submit’ doesn’t work.
- Priority: Essential, must be implemented before login
- When available: In the first login page
- Frequency of use: Once
- Channel to actor: Via web browser
- Secondary actors: User manager or Administrator
- Channels to secondary actors: Support via email address
- Open issues:
1)	Is there a way to change the user ID?
2)	Should the administrator assign the role to users?
3)	Is there a way to approve without user ID?


##	List up movies 
![](https://github.com/danask/MIS/blob/master/project%20documentation/UC_Movie_Read.PNG)
- Use case: Display movie list which registered in the database
- Primary actor: Movie database manager
- Goal in context: To show what movies exist and verify the current status
- Precondition: Movie database manager account. MIS has been installed properly and a user can access the correct URL
- Trigger: In the main page, click ‘User’ menu
- Scenario:
1) Database Administrator: type the MIS URL to access the system
2) Database Administrator: Log in from the main page 
3) Database Administrator: click ‘Movie List’ menu
4) Database Administrator: display the list of users with status
- Exceptions:
1)	The server or database is not installed properly, then it shows error message when click the ‘Sign up’.
2)	This function only is implemented by Movie database manager or administrator.
3)	If there is no movie to register, it will only show movie database manager and administrator.
4)	The list displays a page with the limits of account up to maximum 20.
- Priority: Essential for movie database manager to check and manage the current users
- When available: In the menu bar of the main page
- Frequency of use: Whenever click the ‘Movie List’ menu
- Channel to actor: Via web browser
- Secondary actors: Administrator
- Channels to secondary actors: Support via email address
- Open issues:
1)	Is there a way to show the movielist by order?
2)	Should the mvie database manager (including administrator) access this menu? 
3)	How many movies can display a page?

## Add new movie data to MIS 
![](https://github.com/danask/MIS/blob/master/project%20documentation/UC_Movie_Create.PNG)
- Use case: Add data in the database
- Primary actor: Database Administrator
- Goal in context: To add data about a movie in the database using SQL
- Precondition: Database Administrator account is needed. MIS has been installed properly and a user can access the correct URL
- Trigger: Click the database tab from the navigation bar
- Scenario: 
1) Database Administrator: type the MIS URL to access the system
2) Database Administrator: Log in from the main page 
3) Database Administrator: click ‘Movie List’ menu
4) Database Administrator: click ‘Add’ Button
5) Database Administrator: input the data for the movies into database
- Exceptions:
1)	The server or database is not installed properly, then it shows error message when click the ‘Sign in’.
2)	This function only is implemented by database administrator.
3)	Only one movie data can be entered at one time. 

- Priority: Optional, initially there can be no data, but DBA can add more data. 
- When available: After login the page, in the database tab from the navigation bar.
- Frequency of use: Whenever choose ‘Movie Database’ and click ‘Save’ button
- Channel to actor: Via web browser or MySQL
- Secondary actors: Administrator.
- Channels to secondary actors: Support via email address
           Open issues:
1)	Is there a way to add the plenty of data at the same time?
2)	Is there a way to add data via the MySQL directly?
3)	Is there a way to import the list of data?

## Update a movie data to MIS 
![](https://github.com/danask/MIS/blob/master/project%20documentation/UC_Movie_Update.PNG)
- Use case: Update data in the database
- Primary actor: Database Administrator
- Goal in context: To update data about a movie in the database using SQL
- Precondition: Database Administrator account is needed. MIS has been installed properly and a user can access the correct URL
- Trigger: Click the database tab from the navigation bar
- Scenario: 
1) Database Administrator: type the MIS URL to access the system
2) Database Administrator: Log in from the main page 
3) Database Administrator: click ‘Movie List’ menu
4) Database Administrator: click ‘Edit’ Button
5) Database Administrator: input the data for the movies into database
- Exceptions:
1)	The server or database is not installed properly, then it shows error message when click the ‘Sign in’.
2)	This function only is implemented by database administrator.
3)	Only one movie data can be entered at one time. 

- Priority: Optional, initially there can be no data, but DBA can add more data. 
- When available: After login the page, in the database tab from the navigation bar.
- Frequency of use: Whenever choose ‘Database’ and click ‘Edit’ button
- Channel to actor: Via web browser or MySQL
- Secondary actors: Administrator.
- Channels to secondary actors: Support via email address
           Open issues:
1)	Is there a way to add the plenty of data at the same time?
2)	Is there a way to add data via the MySQL directly?
3)	Is there a way to import the list of data?

## Delete a movie data to MIS 
![](https://github.com/danask/MIS/blob/master/project%20documentation/UC_Movie_Delete.PNG)
- Use case: Delete data from the database
- Primary actor: Database Administrator
- Goal in context: To delete data about a movie in the database using SQL
- Precondition: Database Administrator account is needed. MIS has been installed properly and a user can access the correct URL
- Trigger: Click the database tab from the navigation bar
- Scenario:
1) Database Administrator: type the MIS URL to access the system
2) Database Administrator: Log in from the main page 
3) Database Administrator: click ‘Movie List’ menu
4) Database Administrator: click ‘Delete’ Button
5) Database Administrator: delete data for movies from the database
- Exceptions:
1)	The server or database is not installed properly, then it shows error message when click the ‘Sign in’.
2)	This function only is implemented by database administrator.
3)	Only one movie data can be deleted at one time.
4)	If there is no data, then no chance to delete.
- Priority: Optional, initially there can be no data, but if DBA can add more data, then we can choose one to delete. 
- When available: After login the page, in the database tab from the navigation bar.
- Frequency of use: When choose ‘Database’ and click ‘Delete’ button
- Channel to actor: Via web browser and MySQL
- Secondary actors: Administrator
- Channels to secondary actors: Support via email address
- Open issues:
1)	Is there a way to delete the plenty of data at the same time?
2)	Does it allow to delete data via the MySQL directly?
3)	Is there a way to back up or roll back the data?
 
###	List up users 
![](https://github.com/danask/MIS/blob/master/project%20documentation/UC_UserList.JPG)
- Use case: Display user list which registered in the database
- Primary actor: User manager
- Goal in context: To show what users exist and verify the current status
- Precondition: User manager account. MIS has been installed properly and a user can access the correct URL
- Trigger: In the main page, click ‘User’ menu
- Scenario:
1) User manager: type the MIS URL to access the system
2) User manager: log in the page (if there is not account for user manager, create this first. Refer to 1.5.5)
3) User manager: click ‘User’ menu
4) User manager: display the list of users with status
- Exceptions:
1)	The server or database is not installed properly, then it shows error message when click the ‘Sign up’.
2)	This function only is implemented by user manager or administrator.
3)	If there is no user to register, it will only show user manager and administrator.
4)	The list displays a page with the limits of account up to maximum 20.
- Priority: Essential for user manager to check and manage the current users
- When available: In the menu bar of the main page
- Frequency of use: Whenever click the ‘User’ menu
- Channel to actor: Via web browser
- Secondary actors: Administrator
- Channels to secondary actors: Support via email address
- Open issues:
1)	Is there a way to show the user list by order?
2)	Should the user manger (including administrator) access this menu? 
3)	How many users can display a page?

###	Remove a user 
![](https://github.com/danask/MIS/blob/master/project%20documentation/UC_UserDelete.JPG)
- Use case: Remove a user which registered in the database
- Primary actor: User manager
- Goal in context: To remove a user from the database
- Precondition: User manager account is needed. MIS has been installed properly and a user can access the correct URL
- Trigger: In the main page, click ‘User’ menu
- Scenario:
1) User manager: type the MIS URL to access the system
2) User manager: log in the page (if there is not account for user manager, create this first. Refer to 1.5.5)
3) User manager: click ‘User’ menu
4) User manager: display the list of users with status and there is a button to delete a user
- Exceptions:
1)	The server or database is not installed properly, then it shows error message when click the ‘Sign up’.
2)	This function only is implemented by user manager or administrator.
3)	If the list only shows user manager and administrator, then there is no user to remove. This is because they are users given by default.
4)	Only a user can be erased at a time.
- Priority: Essential for user manager to manage the current users
- When available: In the menu bar of the main page
- Frequency of use: When choose a user and click ‘Delete’ button
- Channel to actor: Via web browser
- Secondary actors: Administrator
- Channels to secondary actors: Support via email address
- Open issues:
1)	Is there a way to roll-back the removed in the user list?
2)	Should the user manger (including administrator) access this menu? 
3)	How many users can delete at a time?

### Assign the role to a user 
![](https://github.com/danask/MIS/blob/master/project%20documentation/UC_RoleList.JPG)
![](https://github.com/danask/MIS/blob/master/project%20documentation/UC_RoleAssign.JPG)
- Use case: Assign the role to a user which registered in the database
- Primary actor: Administrator
- Goal in context: To map a user with the one of proper roles from the database
- Precondition: Administrator account is needed. MIS has been installed properly and a user can access the correct URL
- Trigger: In the main page, click ‘Admin’ menu
- Scenario:
1) Administrator: type the MIS URL to access the system
2) Administrator: log in the page 
3) Administrator: click ‘Admin’ menu
4) Administrator: there is a button to map a user with the roles such as guest, database administrator, user manager
- Exceptions:
1)	The server or database is not installed properly, then it shows error message when click the ‘Sign up’.
2)	This function only is implemented by administrator.
3)	If the list only shows user manager and administrator, then there is no user to assign. This is because they are users given by default.
4)	Only a user can be assigned at a time.
- Priority: Essential for administrator to manage the current users
- When available: In the menu bar of the main page
- Frequency of use: When choose a role for a user and click ‘Assign’ button
- Channel to actor: Via web browser
- Secondary actors: None. Administrator only
- Channels to secondary actors: Support via email address
- Open issues:
1)	Is there a way to add more roles for users?
2)	Can the administrator only access this menu? 
3)	How many users can assign at a time?

### Search database
![](https://github.com/danask/MIS/blob/master/project%20documentation/UC_MovieSearch.JPG)
- Use case: Search the movie information from the registered account. 
- Primary actor: Only the logged users can search the information.
- Goal in context: To get the information about the movie.
- Precondition: The account should be logged in. MIS has been installed properly and a user can access the correct URL
- Trigger: In the main page, click ‘Search’ menu
- Scenario:
1) User: type the MIS URL to access the system
2) User: Login into the account.
3) User: click ‘Search’ menu
4) User: Search the information (Only the logged users can access the information)
5) User: display the whole information about the movie.
- Exceptions:
1)	The server or database is not installed properly, then it shows error message when click the ‘Sign in’.
2)	If the account is not login it will not allow to search the information.
3)	If there will be no information in the movie database, then the user cannot see any of the results.
- Priority: Essential for logged users.
- When available: After login the page, user can only access the ‘search’ button.
- Frequency of use: Only accessible when the user will enter into the textbox.
- Channel to actor: Via web browser
- Secondary actors: Administrator
- Channels to secondary actors: Support via email address
- Open issues:
1)	How can the user access the information about movie database if he adds wrong characters in search textbox?
2)	Is there any way to download the movie information?
3)	Does it allow more than one movie information to access at the same time? 


## Overall
![](https://github.com/danask/MIS/blob/master/project%20documentation/usecase_all.png)