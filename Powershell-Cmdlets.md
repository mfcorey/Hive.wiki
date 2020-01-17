# Exchange Online
### Connect to EO
> connect-exopssession
### Get Forwarding Address for mailbox
_This can be used to determine if a user's inbox items are getting forwarded unknowingly._ 
>Get-Mailbox -Identity tjamison@whatever.org |Format-List ForwardingSMTPAddress,DelivertoMailboxforward
### Turn off Mailbox forwarding and remove mailbox address
>$Mailbox = 'travelexpense@somewhere.com'

>Set-Mailbox -Identity $mailbox -DeliverToMailboxAndForward $false

>Set-Mailbox -Identity $mailbox -ForwardingSMTPAddress $null
### Add Mailbox Permission
_This provides mailbox access for an end user without giving them access to send as that mailbox.
This will add a shared mailbox directly to a user's local Outlook data file._ 
### Get Inbox Rules
>Get-inboxrule -mailbox user@email.com

# MSOL
### Connect to MSOL
> Connect-MsolService
### Add to device admins
> Add-MsolRoleMember -RoleName "device administrators" -RoleMemberEmailAddress jzanjani@someone.com
### Account Fix inmutableID between AD - Azure
>Import-module ActiveDirectory

>Connect-MsolService

>Set-MsolUser -UserPrincipalName RREDD@whoever.COM -ImmutableId ([System.Convert]::ToBase64String((Get-ADUser -Filter "UserPrincipalName -eq 'HL003036@ad.something.com'").ObjectGUID.ToByteArray()))
  
    
  
  


