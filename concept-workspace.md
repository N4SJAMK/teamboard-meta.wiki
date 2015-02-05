# Concept: Workspace

`Workspace` is the area for users where they can manage and transition between
boards available to them. `Workspace` is an abstract concept and is unique to
each user.

`Workspace` view is the first view you encounter when you log in to the service
as a user. There you can add, edit and remove boards. Clicking on a board
should navigate the user to the corresponding `Board` view.

# Features

- Add a board
- List boards
- Edit a board
- Remove a board
- Navigate to a `Board` view

### BoardPreview
- `BoardPreview` will retain the aspect ratio of the board
- `BoardPreview` will display the `Tickets` on the board
- `BoardPreview` will display the `name` of the board

### EditBoardDialog
- Edit board `name`
- Edit board `background`
- Generate and clear a shared URL

Dialogs can be closed by clicking on the `overlay`. Changes can be persisted by clicking on `Submit`.