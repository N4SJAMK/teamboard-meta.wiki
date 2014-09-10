# About API Specification

This document is about the proposed API specification, that should be
implemented after Q3.

## Authentication
```
teamboard-auth
```
Authentication is a service that is used by users to generate access-tokens
and authenticate into the system.

It offers the following methods:

**POST /login**
```json
{
	"email": "paavo@pesusie.ni",
	"password": "meritaehti"
}
```
*Sets the `x-access-token` header.*

**POST /register**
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
	"username":   "meritaehti",
	"created_at": "Time"
}
```

**MongoDB** `users` collection structure:
```json
{
	"_id": "ObjectId",

	"email": "user_email",
	"username": "user_password",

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