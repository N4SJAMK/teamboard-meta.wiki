# About this document

This document tries to detail the proposed API changes.

## Authentication

Authentication is still based on user receiving an `access-token`, that is valid
for a set amount of time. `access-token` can be received by providing correct
credentials to the authorization API.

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
		"name": "Narsu Board",
		"desc": "2 Kool 4 Skool",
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
	"name": "Narsu Board",
	"desc": "2 Kool 4 Skool",
	"members": [
		{
			"id": "user.id",
			"email": "pekka@pouta.saa",
			"role": "owner"
		},
	],
	"tickets": [
		{
			"id": "ticket.id",
			"heading": "string",
			"content": "string",
			"createdAt": "time",
			"createdBy": {
				"id": "user.id",
				"email:" "pekka@pouta.saa"
			},
			"assignee": {
				"id": "user.id",
				"email": "idont@event.exist"
			},
			"position": {
				"x": 0,
				"y": 0,
				"z": 0
			},
			"color": "#FFFFFF"
		},
	],
	"createdAt": "time",
	"createdBy": {
		"id": "user.id",
		"email": "pekka@pouta.saa"
	},
	"visibility": "private"
}
```

### Members and Tickets

Members and tickets can be queried separately. You can use the same parameters
to limit results as with Boards.

`GET /boards/(board.id)/members`

```json
[
	{
		"id": "user.id",
		"email": "pekka@pouta.saa",
		"role": "owner"
	},
]
```

`GET /boards/(board.id)/members/(user.id)`

```json
{
	"id": "user.id",
	"email": "pekka@pouta.saa",
	"role": "owner"
}
```

`GET /boards/(board.id)/tickets`

```json
[
	{
		"id": "ticket.id",
		"heading": "string",
		"content": "string",
		"createdAt": "time",
		"createdBy": {
			"id": "user.id",
			"email:" "pekka@pouta.saa"
		},
		"assignee": {
			"id": "user.id",
			"email": "idont@event.exist"
		},
		"position": {
			"x": 0,
			"y": 0,
			"z": 0
		},
		"color": "#FFFFFF"
	},
]
```

`GET /boards/(board.id)/tickets/(ticket.id)`

```json
{
	"id": "ticket.id",
	"heading": "string",
	"content": "string",
	"createdAt": "time",
	"createdBy": {
		"id": "user.id",
		"email:" "pekka@pouta.saa"
	},
	"assignee": {
		"id": "user.id",
		"email": "idont@event.exist"
	},
	"position": {
		"x": 0,
		"y": 0,
		"z": 0
	},
	"color": "#FFFFFF"
}

```

### Events

**NEW!** Retrieve events that have occurred on the given board. Events are not
included in the Board's JSON-representation due to the possible amount of them.

You can use the same query parameters as with boards to limit the amount of
events retrieved.

#### Event Types

Event types are some form of enumeration, this is still WIP. Below you fill find
some proposed types of events.
```
BOARD_EDIT
BOARD_MEMBER_ADD
BOARD_MEMBER_REMOVE
BOARD_MEMBER_UPDATE_ROLE

TICKET_ADD
TICKET_EDIT
TICKET_REMOVE
```

`GET /boards/(board.id)/events`

```json
[
	{
		"id": "event.id",
		"user": {
			"id": "user.id",
			"email": "pekka@pouta.saa"
		},
		"type": 0,
		"createdAt": "time",
		"target": "board.id",
		"changes": [
			{
				"field": "desc",
				"oldValue": "old-desc",
				"newValue": "new-desc"
			},
		]
	},
]
```

`GET /boards/(board.id)/events/(event.id)`

```json
{
	"id": "event.id",
	"user": {
		"id": "user.id",
		"email": "pekka@pouta.saa"
	},
	"type": 0,
	"createdAt": "time",
	"target": "board.id",
	"changes": [
		{
			"field": "desc",
			"oldValue": "old-desc",
			"newValue": "new-desc"
		},
	]
}
```
