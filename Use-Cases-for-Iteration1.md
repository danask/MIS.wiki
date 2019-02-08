## Requirements
- Full Use-cases with detailed specifications for the two current use cases for this iteration
- Diagram and descriptions

## Iteration1
- The two current use cases for this iteration: Login, User registration

## Menu Home
![](https://github.com/danask/MIS/blob/master/project%20documentation/uc1.png)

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
-           Open issues:
1)	Is there a way to change the user ID?
2)	Should the administrator assign the role to users?
3)	Is there a way to approve without user ID?


## Overall
![](https://github.com/danask/MIS/blob/master/project%20documentation/usecase_all.png)
