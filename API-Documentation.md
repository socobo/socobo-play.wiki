
#API - Documentation

_Goal:_		Define needed fields and their names

_Author:_ 	flashback2k14

_Date:_ 		25.01.2015

_Version:_ 	1.0

_API version:_ v1

_Base api url:_ /api/v1/

##Section - Login				
### HTTP POST
- URL: /login
- needed fields:
	- emailAddress / userName
	- password
	
- return data:
	- authToken (in Cookie)

##Section - SignUp
### HTTP POST
- URL: /signup
- POST body:
	- userName
	- email --> rename to emailAddress to match w/ Login?
	- password
	- passwordRepeat
	
- return data:
  - User:

    `{"createdAt": date,
    "userName": "name",
    "name": "actual name",
    "emailAddress": "mail@example.com".
    "pictureUrl": "https://location.of.picture/img.jpg"}`

##Section - Profile
### HTTP GET
- URL: /{userName}
- return data:
  - User (s.a.)
	
##Section - Frigde
###Fridge
#### HTTP GET
-URL: /{userName}/fridge
- return data:
  - Fridge

### Items
#### HTTP GET
-URL: /{userName}/fridge/items/{id}
-Response
  - Item `{
    "amount":"2",
    "unit":"PIECE",
    "produce": {
        "name":"Butter"
    },
    "categories":["Fruit", "Breakfast"]
}`

#### HTTP POST
create a new Item and add it to the fridge
-URL: /{userName}/fridge/items
- POST body
Item
`{
    "amount":"2",
    "unit":"PIECE",
    "produce": {
        "name":"Butter"
    },
    "categories":["Fruit", "Breakfast"]
}`
- Response:
  - Fridge

#### HTTP PUT
edit/change an item in the fridge
-URL: /{userName}/fridge/items/{id}
- PUT body
Item
`{
    "amount":"3",
    "unit":"PIECE",
    "produce": {
        "name":"Butter"
    },
    "categories":["Fruit", "Breakfast"]
}`

#### HTTP DELETE
remove an item from the users fridge
- URL: /{userName}/fridge/items/{id}
- HTTP HEADER
  - X-AUTH-TOKEN
- Request DELETE body:
  - empty
- Response body: 
  - updated fridge as JSON

##Section - Recipes
- needed fields:
	
	
- return data:
	
	
- missing return data:
	