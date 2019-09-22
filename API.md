# Here are the various REST API calls for PeopleApp

## GET api/people
Returns the entire collection of People

## GET api/people/{search}
Returns the collection of people where the {search} criteria is contained in either the FirstName or LastName
### Parameters

|Type|Name|Description|schema|Example|
|----|----|-----------|------|-------|
|URI|{search}|A string to that is contained in a person's first or last name|string|api/people/Joe| 

## GET api/people/{id}
Returns the Person with the provided {id}
### Parameters

|Type|Name|Description|schema|Example|
|----|----|-----------|------|-------|
|URI|{id}|The ID for a specific person|int|api/people/2|

## POST api/people
Adds a new person 
### Parameters

|Type|Name|Description|schema|Example|
|----|----|-----------|------|-------|
|Body|Person|The attributes that make up a Person|[PeopleApp.Models.People](Models#PeopleApp.Models.People)|api/people|