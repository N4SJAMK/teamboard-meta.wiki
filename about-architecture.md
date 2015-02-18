# Architecture

## Current System
![teamboard-system](https://www.dropbox.com/s/aypqpysvrh11a31/contriboard-architecture.png?dl=1)

### teamboard-client (Soon will be replaced with teamboard-client-react)
Your basic Angular application with IScroll and Greensock for dragging and
stuff.
- The user joins a `room` using `teamboard-io` when entering a `board`.
- This `room` is used by `teamboard-io` to determine who to send events to.
- There is some work done on splitting the client into modules, as some deem is
  the 'angular'-way, however that stuff is still in its infancy.
- Is served from a single `nginx` server, the client then connects to access
  points for `teamboard-api` and `teamboard-io`. The access points are a
  `HAProxy` server using a `least connections`-method for `teamboard-api` and
  `source`-method for `teamboard-io`.

### teamboard-api
Express4 service with Mongoose for MongoDB abstraction.
- Provides API for authentication and resources. In the future, the API should
  for resources should probably be separate from the authentication, expect for
  checking tokens and stuff.
- Authentication uses `bcrypt`.
- Uses `socket.io-emitter` internally to notify clients connected to
  `teamboard-io` of board events. This is done through `redis`.
- The API is initialized with the experimental `cluster` module for multicore support.

### teamboard-io
Socket.IO service that is used to transmit the events from `teamboard-api` to
`teamboard-client`.
- Uses `redis` as a MemoryStore to enable easy scaling and automatic handling
  of events originating from `teamboard-api`.
- Supports only `board:join` and `board:leave` as user emitted events.

## Proposed System
![proposed-teamboard-system](https://www.dropbox.com/s/0ksia25llcco0d6/teamboard-system-proposed.png?dl=1)

The following contains some propositions and notes on the various parts of the
proposed system.

### teamboard-client (In future teamboard-client-react)
- AngularJS is quite a heavy framework, consider replacing with something more
  light such as ReactJS.
- The client should be fully real time with communication done purely using
  sockets, except the authentication.
- Responsiveness should be a key area of focus.

### teamboard-ws
- For the client, this would replace `teamboard-api` and `teamboard-io`.
- Real time communication between clients, divided into rooms based on the
  active boards or something like that.
- Currently the client uses `teamboard-api` to perform actions and
  `teamboard-io` to listen for notifications and events. With the proposed
  system, the client would only use sockets for resource manipulation.
- It is up for debate, should this service use `teamboard-api` in the
  background, to prevent code duplication etc...

### teamboard-auth
- Provides `register` and `login` functions for the client.

### teamboard-api
- Would be relegated to a 3rd-party API in a sense.