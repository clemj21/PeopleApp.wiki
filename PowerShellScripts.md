# PowerShell scripts available
Found at PeopleApp/PowerShell

## Get-People.ps1
Returns all people

### Parameters
|Parameter|Description|Default|
|---------|-----------|-------|
|server|The URL for the application server|http://localhost:64884|

### Example
```
Get-People.ps1 -server "http://localhost:64884"
```

## Get-PeopleSearch.ps1
Get people using search criteria that search the first and last names

### Parameters
|Parameter|Description|Default|
|---------|-----------|-------|
|server|The URL for the application server|http://localhost:64884|
|search|String search criteria to search first and last name||

### Example
```
Get-PeopleSearch.ps1 -server "http://localhost:64884" -search "H"
```

## Get-PeopleById.ps1
Get a person by their unique ID

### Parameters
|Parameter|Description|Default|
|---------|-----------|-------|
|server|The URL for the application server|http://localhost:64884|
|id|The unique ID that represents a person|1|

### Example
```
Get-PeopleById.ps1 -server "http://localhost:64884" -id 2
```

## Add-Person.ps1
Add a person to the application

### Parameters
|Parameter|Description|Default|
|---------|-----------|-------|
|server|The URL for the application server|http://localhost:64884|
|body|A PowerShell hash table representing [PeopleApp.Models.People](Models#PeopleApp.Models.People)||

### Example
```
$body = @{
Id = "50"
FirstName = "John"
LastName = "Doe"
Address = "7584 Generic St"
City = "Oakland"
State = "CA"
ZipCode = "95847"
Age = "32"
Interests = "Everyday Person"
PictureFile = ""
}

Add-Person.ps1 -server "http://localhost:64884" -body $body
```