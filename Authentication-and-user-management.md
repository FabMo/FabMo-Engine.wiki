FabMo v1.2.0 includes an authentication feature that improves the safety and security of your tool.  Tools running FabMo v1.2.0 and later are accessed with a login and password that are local to the machine.  A full user management system is provided directly on the tool to make it easy to manage access to the tool in a shared environment.

>_**note** : your credentials are stored locally on your machine. It also opens the possibility to securely connect your machine to the cloud._


#First time configuration
Let's review all the new settings and good practices related to this new system :

First thing you will notice when you try to access to your tool now is that it ask you for a login/password :

![Login Screen](https://github.com/ShopBotTools/FabMo-Engine/wiki/images/authentication/login.PNG)

If it is the first time you have seen this screen, then the default credentials are:

_**login**_ : `admin`  
_**password**_ : `go2fabmo`

>_**note** : If you recently updated your tool and you are not prompted to login, please refresh your web browser. There may have an old version still cached._

You should then see the FabMo dashboard:

![Dashboard Main Screen](https://github.com/ShopBotTools/FabMo-Engine/wiki/images/authentication/dashboard.PNG)

We are now going to guide you through the steps to change the default password and create a new user account.

>_**note** : It is important that your default credentials be changed.  Failing to do so will result in an insecure tool that can be accessed without your authorization!_  
First, let's go to the configuration app : 

![Config App Button](https://github.com/ShopBotTools/FabMo-Engine/wiki/images/authentication/Configuration_button.PNG)

Choose the 'User' section in the top bar/menu:

![User Management Panel](https://github.com/ShopBotTools/FabMo-Engine/wiki/images/authentication/user_panel_button.PNG)

We will now change the Admin password. please be careful ! the admin password can't be recovered so make sure you remember it. The only way to restore it to the default would be a full factory reset of your machine.

![change admin password](https://github.com/ShopBotTools/FabMo-Engine/wiki/images/authentication/change_user_password.PNG)

the admin account has full control over regular users (they can add, delete users, change the password of users). But you don't have to be an admin to run the tool, Actually the user 'admin' was created to give you a way to have a full control over your machine. it is like a super user. a good practice would be to create a user account for every person using the tool. this can be done by clicking the 'add a user' button :

![add a user button](https://github.com/ShopBotTools/FabMo-Engine/wiki/images/authentication/add_new_user_button.PNG)

![add a user modal](https://github.com/ShopBotTools/FabMo-Engine/wiki/images/authentication/add_new_user_modal.PNG)

you can then log out of your machine and re-login with the new account you created :
![logout button](https://github.com/ShopBotTools/FabMo-Engine/wiki/images/authentication/logout_button.PNG)

Congratulations! You have configured your user account! If you're the only user of your machine you shouldn't worry about the admin account anymore. If you're not, please have a look at the next section as it goes more in details about how authentication and user management work.

##User actions
- **change my password**  
Every users have the ability to change their own password. To do so, go to the user management tab in the configuration an enter a new password : 

![change admin password](https://github.com/ShopBotTools/FabMo-Engine/wiki/images/authentication/change_user_password.PNG)

##Admin actions
>_**note** : The next instructions only apply to admins. if you're not an admin, but want to become one please connect with the 'admin' super user account and then proceed to the 'grant/revoke admin permissions to/from a user' section._

- **grant/revoke admin permissions to/from a user**  
if you want to give a user admin privileges you can go to the user management tab in the configuration, and click the corresponding button in the table at the bottom of the page :  
![grant admin permission](https://github.com/ShopBotTools/FabMo-Engine/wiki/images/authentication/grant_admin_permission.png)
to revoke admin permission from a user you can do it by pressing the revoke button (at the same emplacement) :  
![revoke admin permission](https://github.com/ShopBotTools/FabMo-Engine/wiki/images/authentication/revoke_admin_permission.png) 
- **delete a user**  
![delete user](https://github.com/ShopBotTools/FabMo-Engine/wiki/images/authentication/delete_user.png) 
- **change a user password**  
![change another user's password](https://github.com/ShopBotTools/FabMo-Engine/wiki/images/authentication/change_others_password.png) 
- **add a new user**  
![add a new user button](https://github.com/ShopBotTools/FabMo-Engine/wiki/images/authentication/add_new_user button.PNG)  

##Table of permissions
so lets make a recap of what we seen so far :

![table of permissions](https://github.com/ShopBotTools/FabMo-Engine/wiki/images/authentication/permission_table.PNG)

#To go further
##User kick out system
The FabMo software includes a full-featured user management system. 
A FabMo tool will only accept direction from one user at the time. This is a safety feature, aimed at preventing an unauthorized user from moving a tool while another user might be working on it.

A unique feature of this authentication system is that though it restricts the use of a machine to only one user, it also provides a means by which that user can be kicked out, due to inactivity, or at the request of another user. To kick a user out, one of the following requirements will be met:

- The current user is inactive for a given period (5 mins)
- The user is being kicked out by an administrator (admins can kick out any user, no matter what)
