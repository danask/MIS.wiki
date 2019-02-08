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

## Overall
![](https://github.com/danask/MIS/blob/master/project%20documentation/usecase_all.png)
