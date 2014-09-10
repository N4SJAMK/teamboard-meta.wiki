# About API Specification

This document is about the proposed API specification, that should be
implemented after Q3.

## Authentication
```
teamboard-auth
```
Authentication is a service that is used by users to generate access-tokens
and authenticate into the system.

**MongoDB** `users` collection structure:
```json
{
	"_id": "ObjectId",

	"email": "user_email",
	"username": "user_username",

	"password": "bcrypt(user_password)",

	"created_at": "Time"
}
```
**MongoDB** `tokens` collection structure:
```json
{
	"_id":        "ObjectId",
	"user_id":    "ObjectId",
	"created_at": "Time",

	"secret": "access_token"
}
```

It offers the following methods:

- POST /login
```json
{
	"email": "paavo@pesusie.ni",
	"password": "meritaehti"
}
```
*Sets the `x-access-token` header.*

- POST /register
```json
{
	"email": "paavo@pesusie.ni",
	"password": "meritaehti"
}
```
```json
{
	"_id":        "ObjectId",
	"email":      "paavo@pesusie.ni",
	"created_at": "Time"
}
```

# API
```
teamboard-api
```
API is a RESTful service that the client (currently) uses. In the future, API
should be a separate service that is not necessarily used by the primary client
but instead serves as a gateway for 3rd parties.

It offers the following methods:

- POST /boards
```json
{
	"name":        "board_name",
	"description": "board_description",

	"size": {
		"width":  8,
		"height": 8,
	}
}
```
```json
{
	"_id":        "ObjectId",
	"created_by": "ObjectId",
	"created_at": "Time",

	"name":        "board_name",
	"description": "board_description",

	"size": {
		"width":  8,
		"height": 8,
	},

	"background": "background_id"
}
```
*Creating a board sets the creating user as `admin`.*

- GET /boards
- GET /boards/:board_id
```json
[{
	"_id":        "ObjectId",
	"created_by": "ObjectId",
	"created_at": "Time",

	"name":        "board_name",
	"description": "board_description",

	"size": {
		"width":  8,
		"height": 8,
	},

	"background": "background_id"
}]
```

- PUT /boards/:board_id
```json
{
	"name":        "new_board_name",
	"description": "new_board_description",

	"size": {
		"width":  9,
		"height": 16
	},

	"background": "new_background_id"
}
```
```json
{
	"_id":        "ObjectId",
	"created_by": "ObjectId",
	"created_at": "Time",

	"name":        "new_board_name",
	"description": "new_board_description",

	"size": {
		"width":  9,
		"height": 16,
	},

	"background": "new_background_id"
}
```

- DELETE /boards/:board_id
```json
{
	"_id":        "ObjectId",
	"created_by": "ObjectId",
	"created_at": "Time",

	"name":        "new_board_name",
	"description": "new_board_description",

	"size": {
		"width":  9,
		"height": 16,
	},

	"background": "new_background_id"
}
```

- POST /boards/:board_id/members
```json
{
	"role":    "member",
	"user_id": "ObjectId"
}
```
```json
{
	"role":         "member",
	"user_id":      "ObjectId",
	"member_since": "Time"
}
```

**GET /boards/:board_id/members**
**GET /boards/:board_id/members/:user_id**
```json
[{
	"role":         "member|admin",
	"user_id":      "ObjectId",
	"member_since": "Time"
}]
```

- PUT /boards/:board_id/members/:user_id
```json
{
	"role": "admin"
}
```
```json
{
	"role":         "admin",
	"user_id":      "ObjectId",
	"member_since": "Time"
}
```
- DELETE /boards/:board_id/members/:user_id
```json
{
	"role":         "admin",
	"user_id":      "ObjectId",
	"member_since": "Time"
}
```
