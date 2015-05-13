Contriboard design guidelines.

##### Table of Contents
- [Logo](#logo)
- [App Icon](#appIcon)
- [Colors](#colors)
- [Fonts](#fonts)
- [Icons](#icons)
- [Login and Register](#login)


Old stuff:
- [Sidebar](#sidebar)
- [Toolbar](#toolbar)
- [Workspace](#workspace)
- [Board](#board)


<a name="logo"/>
## Logo

First and second logo-image shows how to maintain a minimum clear space around the logo. Use icons sideline to measure space.

![Contriboard](https://www.dropbox.com/s/9mqwouzbtshrzcu/contriboard_logos.png?dl=1)

"Contriboard"-font: Lobster Regular

<a name="appIcon"/>
### App icon

Icon next to product name is separated from each other into the app icon. Icon itself simply captures the essence of the Contriboard.

![icon](https://www.dropbox.com/s/7q4qvih0vfttby9/app_icon_example.png?dl=1)

_Icon is designed with 90 percent corners. iOS automatically applies a mask that rounds the corners when icon is displayed on the screen of the device._

<a name="colors"/>
## Colors

![colors](https://www.dropbox.com/s/ev4t9ia8pr2mq3w/colors.png?dl=1)

1. #724A7F
2. #DCC75B
3. #EB584A
4. #4F819A
5. #5A3866
6. #221A26
7. #190C21
8. #FFFFFF
9. #72BDBB
10. #B2B2B2
11. #EDEDED
12. #619B98
13. #656565
14. #9B3934

<a name="fonts"/>
## Fonts
Lato ("Summer" in Polish) is a sanserif typeface family. It is used everywhere in the Contriboard because we love Poland and we love summer! It is also easy-to-read font, serious with a hint of funny roundness.

[Fontsquirrel: Lato](http://www.fontsquirrel.com/fonts/lato)

Lato regular, dark texts #221a26, light texts 8. #FFFFFF

Font making appearance at the logo is Lobster Regular. Font has a long body with a hint of muscularity and grooviness! Just perfect!

[Fontsquirrel: Lobster](http://www.fontsquirrel.com/fonts/Lobster)

<a name="icons"/>
## Icons

Contriboard is using Font Awesome that supplies scalable vector icons which can be customized easily.

[Font Awesome](http://fortawesome.github.io/Font-Awesome/icons/)

<a name="login"/>
## Login/ Register/ Welcome-page
There could be something more than just a registration.

![login/register](https://www.dropbox.com/s/whokrmbilocxbxs/register_login_alert_example.png?dl=1)

![login/register buttons](https://www.dropbox.com/s/2uba63tcfm66wgy/signin_register_buttons_example.png?dl=1)

<a name="sidebar"/>
## Sidebar
Includes Contriboard logo, the navigation on boards and log out-button.

background #221A26

buttons: font and icon color 8. #FFFFFF,font Lato (regular), background when hover and pushed #72bdbb, Log out icon fa-sign-out, font can be almost same height as the icon beside it.

### Collapsing sidebar
Button to hide the sidebar when user needs more space with the tickets on the board.

* Functionality: Slides on and off

![Sidebar collapse button](https://www.dropbox.com/s/u5g79zg1seyaajb/sidebar_on_of_btn.png?dl=1)

button: icon fa-chevron-left/fa-chevron-right, color 8. #FFFFFF, background color 9. #72BDBB, hover and pushed background 12. #619B98

There is little roundness in the left sides of the button. From the right side button is joined in to the sidebar.

![Minimum sidebar](https://www.dropbox.com/s/tej2qwwd3kxbc6m/sidebar_closed_2.png?dl=1)

When the sidebar is on its minimum width, user can see only the icons. The logo on the top has lost its name (only icon shown as well).

![Sidebar open](https://www.dropbox.com/s/grxyjs19yoxiked/sidebar_showing.png?dl=1)

_Sidebar is on its full width and there is a button to make sidebar on its minimum width_

![Sidebar closed](https://www.dropbox.com/s/5hwf5wl5jn9p0px/sidebar_closed.png?dl=1)

_Sidebar on its minimum width_

### Future design and development (Sidebar)

#### Profile picture/ avatar
Users picture to sidebar.

### UserVoice-button/ Feedback channel

More coming soon...

#### Navigation between boards
There could be navigation between boards (raw design shown under header "Board").

<a name="toolbar"/>
## Toolbar (on top)

background #ededed
line/border #b2b2b2

Workspace view: Includes workspace name where the user is _(it could include a number of boards there is as well)_, "Add board"-button and hidden tools (edit board, delete board) which come visible when making selection.

Board view: Includes board name where the user is _(it could include info about if the board is private or public as well)_, "Add ticket"-button, "Snap to grid"-button and hidden tools (edit ticket, delete ticket) which come visible when making selection.

![Testboard toolbar](https://www.dropbox.com/s/3p5xtuy68bed95j/testboard_toolbar.png?dl=1)

_Picture of a boards toolbar. Board is called Testboard and it is private (only visible to user who made the board). "Snap to grid" is on. Edit and delete buttons are visible which means that there is at least one ticket selected on the board._

<a name="workspace"/>
## Workspace

![Workspace](https://www.dropbox.com/s/no883tim5qe4qo0/boards_view_21072014.png?dl=1)

_Picture of a view that opens after registering or signing in. Workspace is empty._

### Get started -introduction

After registration user could need guidance how Contriboard works.

### Creating board
By pushing "Add board"-button.

#### Add board-button
![button example](https://www.dropbox.com/s/ax1in2vsxpg42sv/add_board_btn_example.png?dl=1)
_Example button_

border color #619b98,
border-bottom 2px,
border-top 0px,
border-left 0px,
border-right 2px,
border-radius 5px,
background #72bdbb,
hover: background #619b98

font Lato (regular),
font-color #ffffff,
icon: fa-plus

![Create board](https://www.dropbox.com/s/now8yjgbsye6yjp/create_new_board.png?dl=1)

_Picture of creating new board._

### Board added

background #ededed (changes when selected #72bdbb), box #ffffff,box border: #b2b2b2, drop shadow Y offset 1px, X offset 1px, blur 1px black 20%,
 
Private-background #656565,
Public-background #221a26

fonts Lato, dark texts #221a26, light texts 8. #FFFFFF

![Boards](https://www.dropbox.com/s/3veebalcx2zur5t/2boards_example.png?dl=1)

_Private and public boards, public is selected._

Pictures lack of small image of a boards tickets, there should be a "miniature" of a board at the white space.

### Selecting board

![Multiple boards](https://www.dropbox.com/s/9ly6gmwsuj5mymy/board_selected_22072014.png?dl=1)

_Workspace including multiple boards, board called "Things to remember" is selected._

Selected board has turquoise color background #72bdbb.

#### Select -button
icon: fa-check-circle #ffffff,
background #b2b2b2,
hover: background #72bdbb

### Delete board
Delete board by selecting board and pushing trash-icon (see picture under header "Selecting board").

#### Icon

background #b2b2b2,
hover: background #72bdbb

Delete icon: fa-trash-o

### Edit board
Edit board by selecting board and pushing edit-icon (see picture under header "Selecting board").

#### Icon

background #b2b2b2,
hover: background #72bdbb

Edit icon: fa-edit

#### Edit board -view

![Edit board](https://www.dropbox.com/s/meks9xmvq01grcw/edit_board_view.png?dl=1)

_Picture of edit board-view._

Changes can be saved by pushing save changes -button.

![People hidden](https://www.dropbox.com/s/ovn4ipo6m5uiu48/edit_board_people_teamboard1.png?dl=1)

_People can be hidden by pushing chevron-icon on the right side of the header "People on this board" if pictures take too much space._

![User info](https://www.dropbox.com/s/gdwt3sx0cwczxii/edit_board_people_teamboard3.png?dl=1)

_By pushing pictures, "more info"-box pops out._

Edit board -view can be closed in three ways; by pushing cancel/save changes, x-button on the right top corner or pushing outside the view. If the "user info"-view is open and user pushes outside the "edit board"-view, the "user info"-view closes first, pushing second time outside the view, the "edit board"-view closes.

#### Adding users or inviting people to board
Feature can be found inside editing board.

![Add people](https://www.dropbox.com/s/jp4ihryo46rurxu/edit_board_people_teamboard2.png?dl=1)

_Picture showing how adding people on board works._

People can be invited on the board by writing emails addresses and pushing invite-button.

#### Future design and development (user control, adding groups)

- Add people and groups to the board and see who have the access to the board.

![Adding groups](https://www.dropbox.com/s/jvweqrmtbyvteut/user_control_example.png?dl=1)

_Future design idea about adding groups._

<a name="board"/>
## Board

![Testboard](https://www.dropbox.com/s/kvt2puas480kzzf/testboard_view_empty_2072014.png?dl=1)

_Picture of an empty board called Testboard._

#### Sizes

![Board and Ticket sizes](https://www.dropbox.com/s/4zabbs7ax08kxfy/board_ticket_sizes.png?dl=1)

### Ticket

#### Adding ticket

![Ticket added](https://www.dropbox.com/s/d1zc4rciz4t20d1/testboard_ticket_added_22072014.png?dl=1)

_Picture of a Testboard after creating a first ticket. Ticket is selected._

Snap to grid is on in the picture. Grey areas next to new added ticket are just there to show how close the tickets should be to each other. There should be a small space between the tickets.

Selected ticket has a border color 9. #72BDBB.

#### Moving ticket

When snap to grid is on: When the user is moving a ticket there should be a grey area (same size as the ticket) #ededed that shows where the ticket is snapping next.

User can move the ticket even when the ticket is not selected.

#### Editing ticket

There are four different color tickets. 

Colors(see the colors under header "All colors") are:
1. #724A7F
2. #DCC75B
3. #EB584A
4. #4F819A

![Edit ticket](https://www.dropbox.com/s/dwyjfe61pk6vst8/edit_ticket_30072014.png?dl=1)

_Picture of editing ticket. User can change color, title and description and also delete ticket._

![Add description](https://www.dropbox.com/s/eejz1dcwi3m7zr4/edit_ticket_2_30072014.png?dl=1)

_Picture of adding a description._

![Delete ticket](https://www.dropbox.com/s/nvd3jgcqpvgpcog/delete_ticket_30072014.png?dl=1)

_Picture of delete ticket._

Cancel-button color 10. #B2B2B2, hover 13. #656565
Delete-button color 3. #EB584A, hover #9B3934(new color)

#### Future design and development (tickets)

- Changing tickets colors to different colors

![Change colors](https://www.dropbox.com/s/xffq4cnu5tu7hnk/edit_ticket_color_30072014.png?dl=1)

_Raw design how changing colors could be done._

- Giving names to colors

### Workflows

Workflows are boards background images. "Workflow templates"-view opens when pushing the icon next to snap to grid icon.

Workflow templates icon, fa-picture-o
Heart icon, fa-heart

![Workflow view](https://www.dropbox.com/s/09hmvrtmvp88klt/add_bg_image_teamboard_18082013.png?dl=1)

In the picture the plain template is selected. After pushing one of the other templates, the picture goes to the background.

After pushing the fifth workflow template, more info pops out. More info-box works the same way than the "user info"-box. Button in a box should take the user to user voice-pop up where the user could write improvement ideas etc.

 See the [workflow feature](feature-workflow) also.

#### Workflow templates

![Scrum](https://www.dropbox.com/s/io8mhtj74nye04q/scrum_thumb.png?dl=1)

_Picture of a Scrum-template._

# Improvements

- add board and add ticket buttons could be at the right corner of the toolbar on top

- landing page (more than just a login/sign in)

- get started-tutorial

- Users own flows (new tools)

# Ideas

- plus and minus zoom (and small view to show where the user is on the board)

- zoom spot tool (user can add spots to zoom)