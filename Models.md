# API Reference Models
### PeopleApp.Models.Person

|Name|Description|Schema|
|----|-----------|------|
|Id|Unique Identifier of a Person|int|
|FirstName|The person's first name|string|
|LastName|The person's last name|string|
|Address|The street address|string|
|City|City location for person|string|
|State|2 digit representation of the state|string|
|ZipCode|Person's zipcode|string|
|Age|Person's age|int|
|Interests|Main interests for the person, i.e. Skiing|string|
|PictureFile|**(Deprecated)** A link to a person's picture|string|

### JSON structure of Person
```
{
    
    "Id": 1,
    "FirstName": "sample string 2",
    "LastName": "sample string 3",
    "Address": "sample string 4",
    "City": "sample string 5",
    "State": "sample string 6",
    "ZipCode": "sample string 7",
    "Age": 8,
    "Interests": "sample string 9",
    "PictureFile": "sample string 10"
  
}
```