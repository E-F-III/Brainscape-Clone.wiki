
# API Documentation

## FEATURE 0: USER AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.
* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

### Get the Current User

Returns information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/session
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "username": "jsmith"
      "email": "john.smith@gmail.com",
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/session
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "username": "jsmith"
      "email": "john.smith@gmail.com",
      "token": ""
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Email is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: /POST
  * URL: /api/users
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "username": "jsmith"
      "email": "john.smith@gmail.com",
      "password": "secret password",
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "username": "jsmith"
      "email": "john.smith@gmail.com",
      "token": ""
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
        "username": "User with that username already exists"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "username": "Invalid username"
      }
    }
    ```

## Classes

### Get all classes of current user
* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/session/classes
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
        "classes": [
            {
                "id": 1,
                "ownerId": 1,
                "title": "Example class",
                "purpose": "Class purpose"
            }
        ]
    }
    ```

### Get details of a class by id
* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/classes/:classId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
        "id": 1,
        "ownerId": 1,
        "title": "Example class",
        "purpose": "Class purpose"

    }
    ```

* Error Response: Couldn't find class with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
        "message": "Class couldn't be found",
        "statusCode": 404
    }
    ```

### Create a class
* Require Authentication: True
* Request
  * Method: POST
  * URL: /api/classes
  * Body:
   ```json
    {
        "title": "Example class",
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
        "id": 1,
        "ownerId": 1,
        "title": "Example class",
        "purpose": null
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
        "message": "Validation Error",
        "statusCode": 400,
        "errors": {
            "title": "Title required",
        }
    }
    ```

### Update a class by id
* Require Authentication: True
* Require proper authorization: Class must belong to the current user
* Request
  * Method: PUT
  * URL: /api/classes/:classId
  * Body:
   ```json
    {
        "title": "Example class",
        "purpose": "Class purpose"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
        "id": 1,
        "ownerId": 1,
        "title": "Example class",
        "purpose": "Class purpose"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
        "message": "Validation Error",
        "statusCode": 400,
        "errors": {
            "title": "Title required",
        }
    }
    ```

* Error Response: Couldn't find class with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
        "message": "Class couldn't be found",
        "statusCode": 404
    }
    ```

### Delete a class by id
* Require Authentication: true
* Require proper authorization: Class must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/class/:classId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a class with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Class couldn't be found",
      "statusCode": 404
    }
    ```

## Decks

### Get all decks of a class by id
* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/classes/:classId/decks
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
        "decks": [
            {
                "id": 1,
                "classId": 1,
                "ownerId": 1,
                "title": "Example deck",
                "description": "Deck description"
            }
        ]
    }
    ```
* Error response: Couldn't find a class with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Class couldn't be found",
      "statusCode": 404
    }
    ```

### Get details of a deck by id
* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/decks/:deckId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
        "id": 1,
        "classId": 1,
        "ownerId": 1,
        "title": "Example deck",
        "description": "Deck description"
    }
    ```

* Error Response: Couldn't find deck with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
        "message": "Deck couldn't be found",
        "statusCode": 404
    }
    ```

### Create a deck for a class specified by id
* Require Authentication: True
* Require proper authorization: Class must belong to the current user
* Request
  * Method: POST
  * URL: /api/classes/:classId/decks
  * Body:
   ```json
    {
        "title": "Example deck",
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
        "id": 1,
        "classId": 1,
        "ownerId": 1,
        "title": "Example deck",
        "purpose": null
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
        "message": "Validation Error",
        "statusCode": 400,
        "errors": {
            "title": "Title required",
        }
    }
    ```

* Error response: Couldn't find a class with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Class couldn't be found",
      "statusCode": 404
    }
    ```

### Update a deck by id

* Require Authentication: True
* Require proper authorization: Deck must belong to the current user
* Request
  * Method: PUT
  * URL: /api/classes/:classId
  * Body:
   ```json
    {
        "title": "Example class",
        "purpose": "Class purpose"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
        "id": 1,
        "classId": 1,
        "ownerId": 1,
        "title": "Example class",
        "purpose": "Class purpose"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
        "message": "Validation Error",
        "statusCode": 400,
        "errors": {
            "title": "Title required",
        }
    }
    ```

* Error Response: Couldn't find deck with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
        "message": "Deck couldn't be found",
        "statusCode": 404
    }
    ```

### Delete a deck by id
* Require Authentication: true
* Require proper authorization: Deck must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/deck/:deckId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a deck with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Deck couldn't be found",
      "statusCode": 404
    }
    ```

## Cards

### Get all cards of a deck by id

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/decks/:deckId/cards
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
        "cards": [
            {
                "id": 1,
                "deckId": 1,
                "ownerId": 1,
                "question": "Example question",
                "answer": "Example answer"
            }
        ]
    }
    ```
* Error response: Couldn't find a deck with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Deck couldn't be found",
      "statusCode": 404
    }
    ```

### Get details of a card by id
* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/cards/:cardId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
        "id": 1,
        "deckId": 1,
        "ownerId": 1,
        "question": "Question example",
        "answer": "Answer example"
    }
    ```

* Error Response: Couldn't find card with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
        "message": "Card couldn't be found",
        "statusCode": 404
    }
    ```
### Create a card for a deck specified by id

* Require Authentication: True
* Require proper authorization: Deck must belong to the current user
* Request
  * Method: POST
  * URL: /api/decks/:deckId/cards
  * Body:
   ```json
    {
        "question": "Question example",
        "answer": "Answer example"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
        "id": 1,
        "deckId": 1,
        "ownerId": 1,
        "question": "Question example",
        "answer": "Answer example"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
        "message": "Validation Error",
        "statusCode": 400,
        "errors": {
            "question": "Question required",
            "answer": "Answer required",
        }
    }
    ```

* Error response: Couldn't find a deck with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Deck couldn't be found",
      "statusCode": 404
    }
    ```

### Update a card by id

* Require Authentication: True
* Require proper authorization: Card must belong to the current user
* Request
  * Method: PUT
  * URL: /api/cards/:cardId
  * Body:
   ```json
    {
        "question": "Example question",
        "answer": "Example answer"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
        "id": 1,
        "deckId": 1,
        "ownerId": 1,
        "question": "Example question",
        "answer": "Example answer"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
        "message": "Validation Error",
        "statusCode": 400,
        "errors": {
            "question": "Question required",
            "answer": "Answer required"
        }
    }
    ```

* Error Response: Couldn't find card with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
        "message": "Card couldn't be found",
        "statusCode": 404
    }
    ```

### Delete a card by id
* Require Authentication: true
* Require proper authorization: Card must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/cards/:cardId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a card with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Card couldn't be found",
      "statusCode": 404
    }
    ```
