# Exchange Online


# MSOL
### Connect to MSOL
> Connect-MsolService
### Add to device admins
> Add-MsolRoleMember -RoleName "device administrators" -RoleMemberEmailAddress jzanjani@coke-bsna.com
### Account Fix inmutableID between AD - Azure
Import-module ActiveDirectory
Connect-MsolService
Set-MsolUser -UserPrincipalName RREDD@HEARTLANDCOCACOLA.COM -ImmutableId ([System.Convert]::ToBase64String((Get-ADUser -Filter "UserPrincipalName -eq 'HL003036@ad.heartlandcocacola.com'").ObjectGUID.ToByteArray()))
    
    
  
  


