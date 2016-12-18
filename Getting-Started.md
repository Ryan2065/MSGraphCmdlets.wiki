To use the Graph cmdlets, you first need to get an authentication token with Get-GraphAuthenticationToken. The authentication token is then set in a global variable and available for all scripts to use. 

Because of how Microsoft Graph works, the application needs permissions in your AD environment to work properly. You can either create your own application and supply the information with parameters "clientid" and "clientsecret", or you can use the built in application. For security reasons, I'd suggest you create your own application and only give it the permissions it needs. The built in one will ask for all the permissions since this cmdlet is designed to be used in all areas of Graph.

The first time you run this, simply run 

`Get-GraphAuthenticationToken -TenantName 'MyTenant.onmicrosoft.com'`

This will then prompt you for a username / password, and then the application will request permissions in your environment. This only has to happen once, but has to be done by a domain administrator. If you have a custom clientid and clientsecret (recommended), you can make sure your custom application has permissions with the following command:

`Get-GraphAuthenticationToken -TenantName 'MyTenant.onmicrosoft.com' -ClientID 'myclientIDGUID' -clientsecret 'MYSECRET'`

First run requires a domain admin run this to give the application permissions in the environment. All of this information is stored in Azure AD, so it only has to happen once and then the cmdlets can access your environment using credentials.

If you've done the above, you can call the Token function with this command to get a token silently:

`$secpasswd = ConvertTo-SecureString "PASSWORD" -AsPlainText -Force
$mycreds = New-Object System.Management.Automation.PSCredential ('USER@TENANT', $secpasswd)
Get-GraphAuthenticationToken -TenantName 'TenantName' -Silent -Credential $mycreds`

There is a scope parameter but that is not needed for authentication. After this function is run, a global variable is created that stores the token, credential, and tenantname. Because the tokens expire, each function will call Get-GraphAuthenticationToken to refresh the token and request the correct parameters. You only need to call it once to set initial variables.