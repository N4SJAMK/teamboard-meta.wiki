# Feature: Authentication

This document is about authentication in Teamboard.

## Basic user authentication

- User can register to the site
- User receives confirmation email
- User can click link to activate account
- User can sign in to an activated account
- User can edit his or her account information
- User can change his or her password
- User can logout when signed in
- User should be able to delete/unactivate his or her account

## Guest access

- User can send invitations to a board he or she owns
- If the invited user is already a registered user the user is added as a member
  and can perform all the normal actions a registered member would
- If the invited user is not a registered user, a guest account is generated and
  an access URL is sent to the given email
- Guests have the same rights as members on the board, but they cannot create
  new boards
- The guest account is tied to the access URL and is bound to a single board
- The user that sent the invitation can revoke guest access at any time
