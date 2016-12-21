To use the Graph cmdlets, you first need to get an authentication token with Get-GraphAuthenticationToken. The authentication token is then set in a global variable and available for all scripts to use. 

Because of how Microsoft Graph works, the application needs permissions in your AD environment to work properly. You can either create your own application and supply the information with parameters "clientid", "clientsecret", and "redirecturi" - or you can use the built in application. For security reasons, I'd suggest you create your own application and only give it the permissions it needs. The built in one will ask for all the permissions since this cmdlet is designed to be used in all areas of Graph. 

The built in application only has delegated permissions, so a username and password will be required to also use this. It is secure, but creating your own application is always more secure.

To create your own application, [please visit this page](https://github.com/Ryan2065/MSGraphCmdlets/wiki/Creating-An-Application-To-Increase-Security).

If you run these cmdlets without first giving the application permissions, you'll get an error message that includes a link. To give the application permissions, you must first go to a link that includes the client id and redirect uri and log in as an Azure AD Domain Admin. Here is the link for the built in application:

[https://login.microsoftonline.com/mvpctipb26.onmicrosoft.com/oauth2/authorize?resource=https://graph.microsoft.com&client_id=53f117cf-1652-4809-8b17-4e0b31f13e35&response_type=code&haschrom e=1&redirect_uri=https://github.com/Ryan2065/MSGraphCmdlets](https://login.microsoftonline.com/mvpctipb26.onmicrosoft.com/oauth2/authorize?resource=https://graph.microsoft.com&client_id=53f117cf-1652-4809-8b17-4e0b31f13e35&response_type=code&haschrom e=1&redirect_uri=https://github.com/Ryan2065/MSGraphCmdlets)

Once you've given the application permissions in your environment, you can start using the cmdlets! The first function you will always need to call is Get-GraphAuthenticationToken. Here's how you would call it if you wanted these cmdlets to run with no user interaction:

`$secpasswd = ConvertTo-SecureString "PASSWORD" -AsPlainText -Force
$mycreds = New-Object System.Management.Automation.PSCredential ('USER@TENANT', $secpasswd)
Get-GraphAuthenticationToken -TenantName 'TenantName' -Credential $mycreds`

There is a scope parameter but that is not needed for authentication. After this function is run, a global variable is created that stores the token, credential, and tenantname. Because the tokens expire, each function will call Get-GraphAuthenticationToken to refresh the token and request the correct scope. You only need to call it once to set initial variables.