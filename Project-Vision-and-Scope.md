# KU TangTee Vision and Scope

Author: Pasu Sangiemsin, Sirapob Phasut, Thanawas Sirilertsathit

Revised: 18 Sep 2024

	 


## Background

KU is a large community with many individuals who may want to group or team up to participate in or organize activities. Our application provides a way for KU students to discover activities to join and advertise new activities that others may join.

Existing well-known solutions to this are:

Facebook provides a way to connect to people but it is hard to appoint and filter only KU students to be able to participate in the activity.

Meetup is a mobile application that provides a platform for finding an upcoming event around a user's location. Users can also conduct an event themselves, but anyone can use and conduct an event on Meetup, not just KU members.


## Stakeholders and Their Interests

<table>
  <tr>
   <td>Stakeholder
   </td>
   <td>Goal or Needs
   </td>
  </tr>
  <tr>
   <td>Students
   </td>
   <td>Easy way to find and join activities they are interested in. \
Easy way to connect between students. \
Ability to Organize their activities.
   </td>
  </tr>
  <tr>
   <td>University and Faculty
   </td>
   <td>A way to communicate events to students
   </td>
  </tr>
  <tr>
   <td>Event Organizers
   </td>
   <td>A way to promote or advertise their event, manage people joining the event, communicate with or notify event participants, and monitor the number of participants 
   </td>
  </tr>
</table>

## Vision

For the KU Community, including students, faculty, staff, and university units who want to enlist students for an event on a specific date,

and for students who want to find activities to participate in, which include official events, group study, etc.

Our product is an easy-to-use web application that provides the ability to create and join activities with a way to communicate with other participants.

Our product provides a web interface to create and join activities and allow event participants to communicate with each other.


## Alternatives Solution

There are other free and pain web-based applications for gathering people for events or activities. Two such products are:

* Facebook - An easy way to communicate with other people but there is no way to gather only people inside the university.
* Meetup - A mobile application for gathering people for upcoming events, but there is no way to conduct the event, and it is restricted to only KU students.


## Main Features

* Create an Account with KU All-login OAuth (Tentative)
    * If KU All login can't be used Google OAuth Instead
* User Profile Creation 
    * Display Name (Self-register)
    * KU Generation (From KU DB if possible)
    * Faculty (From KU DB if possible)
    * Department (From KU DB if possible)
    * Major (From KU DB if possible)
    * Case Google OAuth: self-register
* Search for activities that they're able to join
* Filter the activities for a specific type
* Sort the activities
* Create an Activity
    * Date/Period that event takes place
    * Description
    * Schedule
    * People Limit (Optional)
    * Type (Preset)
    * Accessibility (Public or Private)
        * Can be limited to specifics KU generation, Faculty, Department, or Major
* Users are able to join activities group
* When a user joins an activity, the user will be added to the group chat automatically.
* Users can leave the activities
* Group chat for activity participants
* Group chat supports image upload
* Users can create a group for mass invites/ chat
    * Each group has a specific chat only for group members
* Reputation system
    * Each user has tracked values that won’t be reset in any circumstances
        * The value called “Bid” will be increased when the activity creator flags that this user doesn’t show up.
    * If user “Bid” reaches 10, users will automatically be removed from every upcoming activity and they're able to join only 1 activity at a time and this penalty will be affected for a specific number of activities joined.
    * If a user doesn’t show up for an activity while they’re on the penalty, the number of activities that need to join will be reset.


## Optional Features For Staged Release

* Email/Line notification before the event
* General Forum for general talking
* Limit the user creation of event rate to prevent spam
* Map to see what/where activities took place on a specific day. 


## Features Not to Be Implement

* Voice Chat
* File Upload
* Moderation interface