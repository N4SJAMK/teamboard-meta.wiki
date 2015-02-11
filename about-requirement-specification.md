# Requirement Specification for Contriboard 

This document is a specification about non-functional and functional requirements for Contriboard.

## Actors  / User Roles

  * [User](concept-user)
  * [Guest](concept-guest-user)
  * [Admin](concept-admin-user)

User Roles are described inside concept descriptions

## Actor/Stakeholder roles

Guest Roles

  * [Guest role - Old user]
  * [Guest role - Young User]
  * [Guest role - Bad Behaving Person]
  * [Guest role - Advanced User]

User Roles

  * [User role - Old user]
  * [User Role - Young User]
  * [User Role - Bad Behaving Person]
  * [User Role - Advanced User]
  * [User Role - User of competitor product]
  * [User Role - Team worker]
  * [User Role - Individualist]

Admin Roles

  * [Developer User]
  * [Service Admin]
  * [Service Developer]
  * [Service Tester]
  * [Service Provider]

## Basic Use Scenarios

Primary use case is to provide a virtual collaboration environment for members of selected team. One member logs in as a User and creates a board which can be sent to other members as an URL. Members who receive the url can join the board as Guests who are able to share ideas as virtual "post-it" -tickets on the board.

## Customer journey map for primary use case

![](https://camo.githubusercontent.com/1429ec848bc406a1bc7f38874188e4af03d3ee46/68747470733a2f2f7777772e64726f70626f782e636f6d2f732f6c6f7076357a6a6a337076676261392f757365725f6a6f75726e6579732d30322e706e673f646c3d31)

   * User has registered to Contriboard service.
   * User logs in to Contriboard service.
   * User creates a board and shares it through URL.
   * User invites Guests on the board by sending the URL to specific people.
   * User and all Guests use the same board for sharing ideas.
   * User wraps up the results of the brainstorm session and exports the information as simple format for all participants of the session (e.g. excel, notepad, json).'


## General User Interface requirements

Contriboard service is currently divided into five different views. These are as listed below:

  * [Register View](feature-register-view)
  * [Login View](feature-login-view)
  * [Workspace View](feature-workspace-view)
  * [Board View](feature-board-view)
  * [Guest Login View](feature-guest-login-view)

## Client side requirements



**Browser**

  * Chrome (+mobile)
  * Firefox (+mobile)
  * Safari (+mobile)
  * Opera (+mobile)
  * Internet Explorer 10 (+mobile)

 



## Installation / Deployment Requirements

Contriboard can be deployed for different purposes:

  * Contriboard can be deployed as a production environment (docker enabled).
  * Contriboard can be deployed as a single node development environment.
  * Contriboard can be deployed as a test environment (docker enabled).



### Cloud Production Deployment

Production environment is accessible for public usage.

### Cloud Test Deployment

Test environment is used for testing new features in production kind of environment. 

### Single Node Development environment

Single node development environment is used for developing new features.

  * Developer can install Contriboard as a Vagrant virtual machine.
  * Developer can install Contriboard as a single node with docker enabled.


## Non-functional Requirements

Non-functional requirements consists of operations described below.

### Security

  * 

### Usability

  * 


### Response times for UI

***Response Class 0.1 second for main UI functions:***

  * [Create Ticket](feature-ticket-life-cycle)
  * [Edit Ticket](feature-ticket-life-cycle)
  * [Move Ticket](feature-ticket-life-cycle)
  * [Delete Ticket](feature-ticket-life-cycle)
  * [Create Board](feature-board-life-cycle)
  * [Edit Board](feature-board-life-cycle)
  * [Delete Board](feature-board-life-cycle)

*"0.1 second: Limit for users feeling that they are directly manipulating objects in the UI. For example, this is the limit from the time the user selects a column in a table until that column should highlight or otherwise give feedback that it's selected. Ideally, this would also be the response time for sorting the column — if so, users would feel that they are sorting the table. (As opposed to feeling that they are ordering the computer to do the sorting for them.)" [-Jacob Nielsen Criterias](http://www.nngroup.com/articles/response-times-3-important-limits/)*

***Response Class 1 second for main UI functions:***

  * [Share Board](feature-board-sharing)
  * [Change Background](feature-board-background-select)
  * [Log in](feature-authentication)
  * [Log out](feature-authentication)
  * [Export 25 tickets](feature-export-import)

*"1 second: Limit for users feeling that they are freely navigating the command space without having to unduly wait for the computer. A delay of 0.2–1.0 seconds does mean that users notice the delay and thus feel the computer is "working" on the command, as opposed to having the command be a direct effect of the users' actions. Example: If sorting a table according to the selected column can't be done in 0.1 seconds, it certainly has to be done in 1 second, or users will feel that the UI is sluggish and will lose the sense of "flow" in performing their task. For delays of more than 1 second, indicate to the user that the computer is working on the problem, for example by changing the shape of the cursor." [-Jacob Nielsen Criterias](http://www.nngroup.com/articles/response-times-3-important-limits/)*

***Response Class 10  second for main UI functions:***

 * [Upload Background](feature-board-background-import)
 * [Export 250 tickets](feature-export-import)

*"10 seconds: Limit for users keeping their attention on the task. Anything slower than 10 seconds needs a percent-done indicator as well as a clearly signposted way for the user to interrupt the operation. Assume that users will need to reorient themselves when they return to the UI after a delay of more than 10 seconds. Delays of longer than 10 seconds are only acceptable during natural breaks in the user's work, for example when switching tasks." [-Jacob Nielsen Criterias](http://www.nngroup.com/articles/response-times-3-important-limits/)*

## Functional Requirements

Functional requirements consists of behaviors in features described below.

### General

  * [Landing Page](feature-landing-page)
  * [Localization](feature-localization) *(proposal)*

  * [Administration](feature-administration) *(proposal)*
  * [Beginner tutorial](feature-tutorial) *(proposal)*
  * [Event Log](feature-event-log) *(proposal)*
  * [Error Notifications](feature-error-notifications) *(proposal)*
    

### Authentication

  * [Authentication](feature-authentication) (removed)
  * [Registration](feature-registration-authentication) *(proposal)*

### Workspace 

  * [Board Life Cycle](feature-board-life-cycle) *(proposal)*
  * [Board Sharing](feature-board-sharing) *(proposal)*
  * [Workspace Search](feature-search) *(proposal)*
  * [Profile Management](feature-profile-management) *(proposal)*

### Board 

  * [Select Board Background](feature-board-background-select) *(proposa)*
  * [Snap-to-grid](feature-snap-to-grid)
  * [Ticket Life Cycle](feature-ticket-life-cycle) 
  * [Commenting System](feature-ticket-commenting-system) *(proposal)*
  * [Double Click Ticket Creation](feature-double-click-ticket-creation) *(proposal)*
  * [Ticket Color Picker](feature-color-picker) *(proposal)*
  * [Minimap](feature-minimap) 
### User Interface

  * [Board View](feature-board-view)  (*proposal*)
  * [Guest Login View](feature-guest-login-view) (*proposal*)
  * [Login View](feature-login-view)
  * [Register View](feature-register-view)
  * [Workspace View](feature-workspace-view) (*proposal*)


### Export / Import

  * [Board Background Import](feature-board-background-import) *(proposal)*
  * [Board Image Export](feature-board-image-export) *(proposal)*
  * [Ticket Export](feature-ticket-export-import) *(proposal)*

### Feedback

  * [Feedback](feature-feedback) *(proposal)*
### Integrations

  * [New Relic integration](feature-new-relic) 

### Interfaces


### Future Features

   * [Key Shortcuts]