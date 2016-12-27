To use the Graph cmdlets, you first need to create an application in your Azure AD environment. You can do this manually (5-10 minutes) or ~~through the Graph cmdlets~~ (will be added later).

# Manual Steps

1. Go to [App Registrations](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredApps) in https://portal.azure.com.
![App Registrations](https://github.com/Ryan2065/WikiImages/blob/master/Getting%20Started/AppRegistrations.jpg)
2. Name the application
3. Application Type will be "Native"
4. Redirect URI simply needs to be an active URL. Save the link because it will be needed later. I use the link to this git repo: https://github.com/Ryan2065/MSGraphCmdlets
![Create Application](https://github.com/Ryan2065/WikiImages/blob/master/Getting%20Started/CreateApp.png)
5. Click Create
6. Click on your new application. Save your Application Id since this is also needed for the cmdlets
![](https://github.com/Ryan2065/WikiImages/blob/master/Getting%20Started/ClickApp.jpg)
7. Click on Required Permissions, then Add
![](https://github.com/Ryan2065/WikiImages/blob/master/Getting%20Started/AddPermissions.jpg)
8. Select the Microsoft Graph API
![](https://github.com/Ryan2065/WikiImages/blob/master/Getting%20Started/GraphAPI.jpg)
9. Select the permissions you need for the app. I generally select all permissions. These are delegated permissions, so they can only be used if the user also has them. For instance, if a user only has permissions to query groups but not create, they will not be able to create groups with this app even if you select the create group permission. 
![](https://github.com/Ryan2065/WikiImages/blob/master/Getting%20Started/SelectPermissions.jpg)
10. Select Grant Permissions now to allow people in your organization to use this application:
![](https://github.com/Ryan2065/WikiImages/blob/master/Getting%20Started/GrantPermissions.jpg)

To now use this application with the Graph cmdlets, simply run this command:

`Get-GraphAuthenticationToken -TenantName 'MyTenantName.OnMicrosoft.Com' -Credential (Get-Credential) -clientID "ID From Step 6" -redirecturi "URL from step 4"`

