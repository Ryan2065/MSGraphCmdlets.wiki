To use the cmdlets, you first need to authenticate with the command:

`Get-GraphAuthenticationToken -TenantName 'MyTenant.OnMicrosoft.com' -Credential (Get-Credential)`

This will set a global variable to store the authentication token. After that variable is set, you can start using the cmdlets!  Try to get all users with Get-GraphUsers.

If you want to run a query that currently has no function created for it yet, you can use Invoke-GraphMethod. For instance, if you want to get a user's drive, you can use this query:

`Invoke-GraphMethod -Query "users/USERID/drive"`

The functions will return a custom class assuming one is built for the object. For instance, Get-GraphUser will return objects of type GraphUser_v1. On any user object you can run a number of methods which will get you group membership, owned devices, calendars, etc. You can also assign managers with the Assign_Manager method.