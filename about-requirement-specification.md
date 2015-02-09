# Requirement Specification for Contriboard 

lorem ipsum

## About Product




## Actors  / User Roles

  * PowerUser
  * GuestUser
  * AdminUser

## Basic Use Scenarios

Primary use case is to provide a virtual collaboration "board" for selected team of people. The team members "Guests" are able to describe share ideas as virtual "post-it"-format. One user is known as "PowerUser" and he/she is able to create a new board and invite guest user on the board. 


## Customer journey map for primary use case

![](https://camo.githubusercontent.com/1429ec848bc406a1bc7f38874188e4af03d3ee46/68747470733a2f2f7777772e64726f70626f782e636f6d2f732f6c6f7076357a6a6a337076676261392f757365725f6a6f75726e6579732d30322e706e673f646c3d31)

   * Power user has registered as a user of Contriboard service
   * PowerUser logs in to Contriboard service
   * PowerUser creates a board, and creates also a shared web link for a board
   * PowerÚser invites guest on the board by sending share link to known people
   * All board user (PowerUser and Guests) are using same board to share knowledge and ideas
   * At the end PowerUser is wrapping up brainstorming results and exports all information as simple format to all participants of brainstorm session. (Excel, notepad, json) 
 


## Installation / Deployment Requirements

There is a need to deploy contriboard for different purposes. 

  * Contriboard is able to deploy as test environment
  * Contriboard is able to deploy as production environment
  * Contriboard is able to deploy as single node development environment

### Cloud Production Deployment

### Cloud Test Deployment

Test deployment is used for testing new features in production kind of environment. 


### Single Node Development environment

Single node development environment is used for develop new features for the Contriboard. 

  * Developer can install Contriboard as one vagrant virtual machine



  * 


## Functional Requirements

Look at Features below

## Non Functional Requirements

labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur? Quis autem vel eum iure reprehenderit qui in ea voluptate velit esse quam nihil molestiae consequatur, vel illum qui dolorem eum fugiat quo voluptas nulla pariatur?

### Security

  * Requirement1
  * Requirement2
  * Requirement2


### Usability


### Back End Performance

### UI Performance

***Response Class 0.1 second for main UI functions:***

  * Ticket creation end-to-end
  * Ticket move end-to-end
  * Ticket delete end-to-end
  * Board Creation
  * Board Deletion

0.1 second: Limit for users feeling that they are directly manipulating objects in the UI. For example, this is the limit from the time the user selects a column in a table until that column should highlight or otherwise give feedback that it's selected. Ideally, this would also be the response time for sorting the column — if so, users would feel that they are sorting the table. (As opposed to feeling that they are ordering the computer to do the sorting for them.) [Jacob Nielsen Criterias](http://www.nngroup.com/articles/response-times-3-important-limits/)

***Response Class 1 second for main UI functions:***

  * Board Share Creation
  * Background change
  * Login
  * Logout
  * Export of 25 tickets

1 second: Limit for users feeling that they are freely navigating the command space without having to unduly wait for the computer. A delay of 0.2–1.0 seconds does mean that users notice the delay and thus feel the computer is "working" on the command, as opposed to having the command be a direct effect of the users' actions. Example: If sorting a table according to the selected column can't be done in 0.1 seconds, it certainly has to be done in 1 second, or users will feel that the UI is sluggish and will lose the sense of "flow" in performing their task. For delays of more than 1 second, indicate to the user that the computer is working on the problem, for example by changing the shape of the cursor. [Jacob Nielsen Criterias](http://www.nngroup.com/articles/response-times-3-important-limits/)

***Response Class 10  second for main UI functions:***


 * Background upload
 * Export of 250 tickets


10 seconds: Limit for users keeping their attention on the task. Anything slower than 10 seconds needs a percent-done indicator as well as a clearly signposted way for the user to interrupt the operation. Assume that users will need to reorient themselves when they return to the UI after a delay of more than 10 seconds. Delays of longer than 10 seconds are only acceptable during natural breaks in the user's work, for example when switching tasks. [Jacob Nielsen Criterias](http://www.nngroup.com/articles/response-times-3-important-limits/)



Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium, totam rem aperiam, eaque ipsa quae ab illo inventore veritatis et quasi architecto beatae vitae dicta sunt explicabo. Nemo enim ipsam voluptatem quia voluptas sit aspernatur aut odit aut fugit, sed quia consequuntur magni dolores eos qui ratione voluptatem sequi nesciunt. Neque porro quisquam est, qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur? Quis autem vel eum iure reprehenderit qui in ea voluptate velit esse quam nihil molestiae consequatur, vel illum qui dolorem eum fugiat quo voluptas nulla pariatur?


## Contriboard Features

###  Feature 1
 
Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium, totam rem aperiam, eaque ipsa quae ab illo inventore veritatis et quasi architecto beatae vitae dicta sunt explicabo. Nemo enim ipsam voluptatem quia voluptas sit aspernatur aut odit aut fugit, sed quia consequuntur magni dolores eos qui ratione voluptatem sequi nesciunt. Neque porro quisquam est, qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur? Quis autem vel eum iure reprehenderit qui in ea voluptate velit esse quam nihil molestiae consequatur, vel illum qui dolorem eum fugiat quo voluptas nulla pariatur?

###  Feature 2
 
Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium, totam rem aperiam, eaque ipsa quae ab illo inventore veritatis et quasi architecto beatae vitae dicta sunt explicabo. Nemo enim ipsam voluptatem quia voluptas sit aspernatur aut odit aut fugit, sed quia consequuntur magni dolores eos qui ratione voluptatem sequi nesciunt. Neque porro quisquam est, qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur? Quis autem vel eum iure reprehenderit qui in ea voluptate velit esse quam nihil molestiae consequatur, vel illum qui dolorem eum fugiat quo voluptas nulla pariatur?



