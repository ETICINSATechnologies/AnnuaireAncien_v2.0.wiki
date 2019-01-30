FORMAT: 1A
HOST: http://annuaire-anciens/api

# Annuaire Des Anciens API

This documentation describes the API needed by the application [Annuaire Des Anciens](https://www.annuaire-anciens.etic-insa.com)
developped by [ETIC INSA Technologies](https://www.etic-insa.com).

The code of the application can be found [here](https://github.com/ETICINSATechnologies/AnnuaireAncien_v2.0).

# Data Structure

## Gender (object)
+ id: 1 (number)
+ label: F (string)

## Pole (object)
+ id: 1 (number)
+ label: SI (string)
+ name: Systèmes d'Information (string)

## Position (object)
+ id: 1 (number)
+ label: Responsable DSI (string)
+ pole (array[Pole])

## Department (object)
+ id: 1 (number)
+ label: IF (string)
+ name: Informatique (string)

## Member (object)
+ id: 1 (number)
+ firstName: Alexandre (string)
+ lastName: Lang (string)
+ gender (Gender)
+ department (Department)
+ telephone: +33634576890 (string)
+ email: alexandre.lang@etic.com" (string)
+ photo: 1.jpg (string) - location of the member's profile picture
+ positions (array[Position])

## Meta (object)
+ page: 0 (number)
+ totalPages: 2 (number)
+ totalItems: 40 (number)
+ itemsPerPage: 25 (number)

# Group auth

## login [/auth/login]

### Authentication endpoint [POST]

+ Attributes
    + username (string)
    + password (string)
    
+ Response 200 (application/json)
    + Body
    
            {
                "token": "  "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c" +
            }

# Group core

## member [/core/member]

### Get all members [GET]

+ Attributes
    + search: Alexandre Lang (optional, string) - search on firstName and lastName, one can make a multiple research by using a space as delimiter
    + year (optional, number)
    + company (optional, string)

+ Response 200 (application/json)
    + Attributes
        + content (array[Member])
        + meta (Meta)

### Create a member [POST]

+ Request
    + Attributes
        + firstName: Alexandre (string, required)
        + lastName: Lang (string, required)
        + genderID: 1 (number, required)
        + telephone: +33634576890 (string, required)
        + email: alexandre.lang@etic.com (string, required)
        + photo: 1.jpg (string)
        + positionIds (array[number], required) 

+ Response 200 (application/json)
    + Attributes (Member)

## member/{id} [/core/member/{id}]

### Get one member [GET]

+ Attributes
    + id (number, required)

+ Response 200 (application/json)
    + Attributes (Member)

## member/board/latest [/core/member/board/latest]

### Get member of the latest board [GET]

+ Response 200 (application/json)
    + Attributes 
        + content (array[Member])
        + meta (Meta)

## position [/core/position]

### Get all positions [GET]

+ Response 200 (application/json)
    + Attributes (array[Position])
    
## department [/core/department]

### Get all departments [GET]

+ Response 200 (application/json)
    + Attributes (array[Position])
