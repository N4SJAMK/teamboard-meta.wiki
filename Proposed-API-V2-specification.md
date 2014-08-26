# About this document

This document tries to detail the proposed API changes.

## Authentication

Authentication is still based on user receiving an `access-token`, that is valid
for a set amount of time. `access-token` can be received by providing correct
credentials to the authorization API.

## Users

Get users registered in the service.

`GET /users`

```json
[
	{
		"id": "user.id",

		"email":    "narsu@man.fi",
		"username": "narsuman"
	},
]
```

`GET /users/:user_id`

```json
{
	"id": "user.id",

	"email":    "narsu@man.fi",
	"username": "narsuman"
}
```

## Boards

Get boards specified by visibility, omitting the visibility query parameter
will default it to 'private', where the boards retrieved are the private boards
accessible to the user.

`?visibility=public|private`

The results can be 'paginated' by using the various filters available.

`?first=n`
- Retrieve the `n` first documents from the collection

`?last=n`
- Retrieve the `n` last documents from the collection.

`?start=time`
- Retrieve documents based on `createdAt` starting from `time`.

`?end=time`
- Retrieve documents based on `createdAt` ending at `time`.

`?start=time&end=time`
- Retrieve documents based on `createdAt` between `start` and `end` `time`.

`GET /boards`

```json
[
	{
		"id": "board.id",

		"name":        "Narsu Board",
		"description": "2 Kool 4 Skool",

		"members": [
			"user.id",
		],
		"tickets": [
			"ticket.id",
		],

		"createdAt": "time",
		"createdBy": "user.id",

		"visibility": "private"
	},
]
```

`GET /boards/(board.id)`

```json
{
	"id": "board.id",

	"name":        "Narsu Board",
	"description": "2 Kool 4 Skool",

	"members": [
		"user.id",
	],
	"tickets": [
		"ticket.id",
	],

	"createdAt": "time",
	"createdBy": "user.id",

	"visibility": "private"
}
```

### Members and Tickets

Members and tickets must be queried separately. You can use the same parameters
to limit results as with Boards.

`GET /boards/(board.id)/members`

```json
[
	{
		"id": "user.id",

		"email":    "pekka@pouta.saa",
		"username": "pekkis",
		"role":     "owner"
	},
]
```

`GET /boards/(board.id)/tickets`

```json
[
	{
		"id": "ticket.id",

		"heading": "string",
		"content": "string",

		"createdAt": "time",
		"createdBy": "user.id",

		"assignee": "user.id",

		"color": "#FFFFFF",
		"position": {
			"x": 0, "y": 0, "z": 0
		}
	},
]
```

### Events

**NEW!** Retrieve events that have occurred on the given board. Events are not
included in the Board's JSON-representation due to the possible amount of them.

You can use the same query parameters as with boards to limit the amount of
events retrieved.
