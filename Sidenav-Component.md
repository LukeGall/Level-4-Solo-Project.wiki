# Sidenav Component
This component is always at the side of the page and can be displayed using the hamburger menu on the top toolbar. Uses 'onPush' detection strategy as it won't need to update based on events 

## Component
The component class uses the authentication service in it's constructor so it can call login functions

### login
The base login function uses Google login to make it easy for most people to log in and improves security on the site as an individual username and password system doesn't need to be made on my end

### anonLogin
The function used to login to the site anonymously, useful when creating a puzzle for the evaluation experiment

## Template
This side navigation bar includes login options at the top and will change depending on if the user is signed in or not. Every other button below the login options will change the routerlink object, meaning the router output component which is in the main box of the page will change to a different page of the website. 
