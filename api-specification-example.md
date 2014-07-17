# API Specification

This page specifies the API provided by the `teamboard` service.

## API V1

GET `/api/v1/...`

```
/users               -- retrieve a list of users
/users/:uid          -- retrieve a specific user
/users/:uid/boards   -- retrieve a list of boards the specified user is
                        either a member or owner on
/users/:uid/tickets  -- retrieve a list of tickets created by the user

/boards              -- retrieve a list of boards
/boards/:bid         -- retrieve a specific board
/boards/:bid/users   -- retrieve a list of users that are members or
                        owner on specified board
/boards/:bid/tickets -- retrieve a list of tickets on said board, however
                        tickets are subdocuments of board so retrieving a
                        specific board also retrieves the contained tickets

/tickets/            -- retrieves _all_ tickets
/tickets/:tid        -- retrieves a specific ticket
```

POST `/api/v1/...`

```
/users               -- create a user (registration)...
/users/:uid/board    -- create a board with specified user as owner

/boards              -- create a board
/boards/:bid/tickets -- create a ticket belonging to specified board
```

PUT `/api/v1/...`

```
/users/:uid   -- updates specified user
/boards/:bid  -- updates specified board
/tickets/:tid -- updates specified ticket
```

DEL `/api/v1/...`

```
/boards/:bid              -- remove specified board and tickets under it
/boards/:bid/users/:uid   -- remove specified member from specified board
/boards/:bid/tickets/:tid -- remove specified ticket from specified board

/tickets/:tid             -- remove specified ticket
/tickets/:tid/users/:uid  -- remove specified member from specified ticket
```

### Authentication

Authentication is just another resource under the API version `/api/v:number`...

```
POST /auth -- login the user, returns access-token
DEL  /auth -- logout the user, removes access-token from db
GET  /auth -- retrieve user information, requires access-token
```

Authentication is based on `tokens`. Performing a `login` request sets a `x-access-token` header that can be used by the client to perform requests. The `access-token` will expire in some time, so the client must be prepared to handle `401` status.

The `access-token` can be passed to server in the following ways:
- setting the `authorization` header to `Bearer <token>`
- passing an `access-token` attribute in request body
- passing an `access-token` query parameter, like `?access-token=xxx`



