# Current Features and What's needed

Groupmates is divided into 2 different web apps: One for the groups of students or researchers to work together (**Users side**). Another for a supervisor/tutor/teacher to supervise different groups (**Supervisor side**).

## Users side
### Users
- A user can sign up / sign in
- A user can signup using Google Account or Facebook
- Request a new password / Set a new password
- Edit profile information (email, password, profile pic)

### Project
Once a user is sign up, he/she can create a project (name, duration, members) and invite members of the group to join using email addresses. Each project is an isolated area where project members can access Messenger, Files, Calendar, Notes and see other members information (profile information)
- Create project
- Invite members
- Edit project information (name, duration)

**TODO**
- Use elastic search to make every information searchable


### Messenger
In each project, Messenger has a default discussion channel set up called “Everyone” in which all messages are shared with other project members. In the messenger, users can see who is online or offline thanks to indicator on the right side. Users can:
- Have 1-to-1 conversation with any other member in the project
- Create a new channel (with a name)
- Invite members to a channel. Hence, you can create sub-group within your project’s group.
- Set a channel to private (It won’t appear in the channel list of non-invited members)
- The person who create the channel can also decide to delete the channel
- Users can post links from Twitter, youtube, Vimeo, or images which will render nicely

**TODO**
- Add more support in the chat, example sharing code snippets, markdown support, etc…
- Better management of channels (see Slack for example)
- Add mentions @name which notifies user mentioned
- Add mention +name to mention a file (with autocompletion)
- Add supervisor channel and @supervisor mention (see below)

### Files
In each project, Files in an area where users can drag and drop files to upload and share with the rest of the team. They can also create folder and drag n drop files between folders. Only few types of files can be open/preview right now (pdf and images). A revision system has been implemented, but needs some improvements.

**TODO**
- Permission on folders and files
- Share (public link, email, etc)
- Revision system needs to be improved
- More support of opening files (docx, xls for example)
- Dropbox / Google drive import/export
- Tagging could be good
- Add supervisor shared folder (see below)

### Calendar
In each project, the calendar section gives a timeline where users can add events like meeting, deadlines, reminders, etc. Each event has date, time, name and description. 

**TODO**
- Add the notification when a new event is created
- Alert by email the members that are selected to be notified in the new event
- Export / Synchronise events with Google Calendar, iCal and Outlook
- Be able to request a meeting to project’s supervisor (see below)

### Notifications

In this area, each user can set up his own rules/settings of when, for what actions, which kind of notifications he/she wants to receive. This page also has a flow of actions that displays what people have been doing recently. 

**TODO**
- Notification rules (nothing have been done)
- Actions flow
- Add default notifications rules (when someone mention me, etc)
- Implement the notifications using services like OneSignal probably.

### Mates
This area is mostly an informative section, for each project users have a different profile that they can fill up (role, skype id, description, phone number). If people added skype id there is a button to launch a skype call with all the team which is handy.

**TODO**
- Not much, probably add some info over time…
- Add public profile of the supervisor linked to that group.

### Settings
Finally the area is only for the user who created the project, this where you can change the name and duration of the - project. This section is everything about the project such as: Edit project info, Archive the project, Delete the project, etc.

### Search engine
The search engine hasn’t been done yet. Elastic search has been set up on the project for that purpose.

**TODO**
- Add a way to backup and download the whole projects resources 
- Add Delete project and all resources associated

**Other TODO**
- Migrate front-end from Foundation to Bootstrap4 
- Migrate front-end from Angular 1.3 to either Angular2 or ReactJS (vote opened!)
- Improve security of the API (token are too short, and should be in the HTTP header)
- A mobile app (Android & iOS, this is where React Native would be great if we use React)

## Supervisor Side

Everything you can see implemented already is what groups of students or researchers use to work between them. The supervisor side is a different web apps with slightly different features. The idea is that group of users can interact with the supervisor when they want, they are free to share only what they want to share. The supervisor has no access to any of the data of the groups he is supervising, except from what the groups decided to share with him/her.

Note that this part has not been designed yet, I will try to describe as well as I can what we had in mind. Nothing of the following features have been implemented yet.
A supervisor can connect to many projects, once connected to project the supervisor has the following sections on his/her web app:

### Projects
The supervisor has a page where it can see all the project he/she is supervising, along with each of them the information: name, members names, duration. This page is like “Mates” section of the users side, it’s informative and let you see and overview of who you are connected with.

### Messenger
On the users side, the ability to create a channel in which the supervisor can participate will be added. Once users decide to create a channel with their supervisor, the project name will be added in the supervisor’s messenger as a channel. Instead of having channels on the right hand side the supervisor has the names of the projects that he/she is supervising.
Another default channel will be called “Q&A”: users can mention @supervisor and add a question which will go straight into that channel. The supervisor will then reply to the question which will be posted on Users channel where the question has been asked. Users can also 1&1 their supervisor if needed or even send an anonymous question.

### Files
On the users side, there will be a default shared folder for each project, in which user can add files to share with the supervisors. For the supervisor, one folder per project will be displayed. The shared files will be accessible for the supervisor to open/download and reviews. The supervisor will be able to attach a feedback to any shared files. Once the feedback is given, users will be notified. In the other way, the lecturer will be able to share a folder with selected groups, the shared folder will then appear in the Files section of each group, and Users will be able to only download/open/copy these files.

### Calendar
Similar to the section on the Users side, the supervisor will be able to manage his own events, deadline, reminders. The supervisor will also be able to respond meeting requests (or any other kind of event request). He/she will be able to send available day/times for the group to choose the preferred time slot.

### Notifications
Supervisor will also be able to manage his notifications preferences the same way as students.

### Feedback: Supervisor will be able to request a feedback about something, it can also be a question (mini-poll) or a peer marking (for example at the end of a project). Once the answers are given, the supervisor gets notified (also see it real-time).

Note that a supervisor can also create a project like a normal users (to work with colleague, etc). In My Projects page, the supervisor will have “Dashboard” as a project which where he manages projects he/she supervises. 

————

### General things:
Most of actions happening on the web apps are realtime (using a PubSub)
Every data is fully is searchable in a project 
