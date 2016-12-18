The MSGraph cmdlets have their own AD application registered with a client ID of e47b7b33-9bee-43b1-9635-9f94166b3873. In order to use them, you must give the application permissions in your environment. People will still need a username and password to use the cmdlets (so it's still semi secure), but you can greatly increase security by creating your own application and giving it only the permissions required to do a job. 

These instructions need to be followed by an Azure AD Domain Admin. 

1. Go to the [Application Registration Portal](https://apps.dev.microsoft.com)
2. Click "Add an App"
![Add application](https://github.com/Ryan2065/WikiImages/blob/master/AddApp.jpg)
3. Name the application
![Name application](https://github.com/Ryan2065/WikiImages/blob/master/NameApp.jpg)
4. Click on "Generate New Password" under Application Secrets. You'll need this to authenticate with the application. Be sure to save the password because you will not be able to see it again.
![Application Secrets](https://github.com/Ryan2065/WikiImages/blob/master/Application%20Secrets.jpg)
5. Click Add Platform -> Web:
![Add Platform](https://github.com/Ryan2065/WikiImages/blob/master/Add%20Platform.jpg)
6. Enter in a URL for redirect URI. In order to log into the app and give it permissions, you need a redirect URI. It needs to be a valid webpage, but can be anything. I use the graph cmdlet link:  https://github.com/Ryan2065/MSGraphCmdlets
![Add uri](https://github.com/Ryan2065/WikiImages/blob/master/Add%20URI.jpg)
7. Now, you pick what permissions the application will have. You should only select Delegated Permissions at this time.
    * Delegated permissions are the actions a user is allowed to do when using this app. Users will still need permissions themselves to perform the actions. For instance, if the app has User Read / Write, but the user running the automation only has User Read permissions, the cmdlets will only be able to read users. If the application only has User Read permissions, and someone with read/write permissions is using the cmdlets, the cmdlets will not be able to create or edit users. 
    * Application permissions are actions the application is allowed to do by itself without user authentication. Users will not need to get a token with their username or password in order to use these permissions. This is a good option instead of creating a service account. Currently, the cmdlets are beta and do not support this option.
    * NOTE: You can only select 30 of 45 permissions under "Delegated Permissions". If you want the application to have all permissions, you'll need to select Users Read/Write and uncheck Users Read. If there is any Read/Write permission, you do not need the Read permission. This should keep you under 30 and give you all the permissions you need.
![Permissions](https://github.com/Ryan2065/WikiImages/blob/master/Permissions.jpg)
8. At the bottom of the page, there should be a save button. Click it! 
9. What you just did was create an application that will request x permissions in an environment. We now need to make the application request those permissions for your environment so you can grant it access. The easiest way to do this is to go to the following link, substituting in your information for the items in all caps:

`https://login.microsoftonline.com/TENANTNAME/oauth2/authorize?resource=https://graph.microsoft.com&client_id=CLIENTIDGUID&response_type=code&haschrome=1&redirect_uri=REDIRECTURI`

    * TENANTNAME will be your Azure AD tenant name
    * CLIENTIDGUID is the GUID of your application. You should see it at the top of the app page in step 4-9.
    * REDIRECTURI is the URL you entered in step 6

10. A window will pop up asking you to sign into the account. Sign in as an admin user:
![Sign in](https://github.com/Ryan2065/WikiImages/blob/master/SignInToAccount.jpg)
11. You'll now be asked to authorize the application in your environment. Click Accept:
![AuthorizeApp](https://github.com/Ryan2065/WikiImages/blob/master/AuthorizeApp.jpg)
12. And you're done! You can now use this app in your environment along with your username and password!
