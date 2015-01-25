
#API - Documentation

_Goal:_		Define needed fields and their names

_Author:_ 	flashback2k14

_Date:_ 		25.01.2015

_Version:_ 	1.0

_API version:_ v1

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
- needed fields:
	- userName
	- email --> rename to emailAddress to match w/ Login?
	- password
	- passwordRepeat
	
- return data:
  - User
    - createdAt
    - userName
    - name --> why?
    - email --> rename to emailAddress to match w/ Login?
    - pictureUrl
	
- missing return data:


##Section - Profile
### HTTP GET
- URL: /{userName}
- return data:
  - User (s.a.)
	
	
- missing return data:
	
##Section - Frigde
- needed fields:
	
	
- return data:
	
	
- missing return data:
	
##Section - Recipes
- needed fields:
	
	
- return data:
	
	
- missing return data:
	
