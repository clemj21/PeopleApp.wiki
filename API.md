# Here are the various REST API calls for PeopleApp

## JSON structure of Person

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

## GET api/people
Returns the entire collection of People
### URI Parameters
None
### Body Parameters
None

## GET api/people/{search}
Returns the collection of people where the {search} criteria is contained in either the FirstName or LastName
### URI Parameters
string : Example api/people/Joe
### Body Parameters
None

## GET api/people/{id}
Returns the Person with the provided {id}
### URI Parameters
int : Example api/people/2
### Body Parameters
None

## POST api/people
Adds a new person 
### URI Parameters
None
### Body Parameters
Person model