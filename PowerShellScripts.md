# PowerShell scripts available
Found at PeopleApp/PowerShell

## Get-People.ps1
Get's all people

### Parameters
|Parameter|Description|Default|
|---------|-----------|-------|
|server|The URL for the application server|http://localhost:64884|

### Example
```
Get-People.ps1 -server "http://localhost:64884"
```
## Get-PeopleSearch.ps1
|Parameter|Description|Default|
|---------|-----------|-------|
|server|The URL for the application server|http://localhost:64884|
|search|String search criteria to search first and last name|""|

### Exampe
```
Get-PeopleSearch.ps1 -server "http://localhost:64884" -search "H"
```

