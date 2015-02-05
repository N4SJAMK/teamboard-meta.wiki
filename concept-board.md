# Concept: Board

Board is the context for tickets and other various artefacts. Board is always
owned by a registered user, and can have guests and members.

# Features

Board is a view where users can create, edit and move tickets around in real time.

### BoardPreview
- `BoardPreview` will retain the aspect ratio of the board
- `BoardPreview` will display the `Tickets` on the board

### EditBoardDialog
- Edit board `name`
- Edit board `background`
- Generate and clear a shared URL

Dialogs can be closed by clicking on the `overlay`. Changes can be persisted by clicking on `Submit`.

## As an owner

- User can edit the board name and information
- User can remove the board
- User can pass link to other users (or guests) to join the board

## As a member or a guest

Obviously owners can also perform these actions!

- User can create tickets
- User can move tickets
- User can edit tickets
- User can remove tickets
- User should be able to remove multiple tickets at the same time
- User should be able to move multiple tickets as a group
- User should be able to use different backgrounds in my board
