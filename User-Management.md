# Requesting Access to log into the webapp
- Users must request access to login to the webapp. This can be done from the '/request-account' route. The contents of the submitted form will be emailed to the user with the user privilege of 'Owner' in the datastore. This would be the email used to setup the system. 

# Resetting your password
- Users can change their password while logged in from the routes '/change-password' and '/app/settings' routes.
- If you forgot you password and can no longer sign in, enter your email into the login form and select 'Request Password Reset'. This will send a password reset email to the email you typed into the login form with.

# User privilege levels
Every authorized user has a privilege level associated with their account. The following describes each available privilege
- 'User': may view data in the webapp, but is unable to change any data or configuration
- 'Power': may view and edit data in the webapp, may configure equipment, sites, loggers and channel templates.
- 'Admin': all the privilege from 'Power' but also has access to the user management page. Here they are able to edit user phone numbers, register new users, change other user's privileges, and delete accounts.
- 'Owner': Essentially the super admin. This privilege cannot be removed from this account. There can only be one owner account.