Imagine if the Super User could record the actions of users: who did what, where and when. This is the extension that I am developing in my Joomla! Google Summer of Code Project.

# The project
The project Recording Actions Logs, Accessible by Super Admin is separated in two parts: a plugin that records the actions of the users and a component that makes it available to view, delete and export the users’ actions logs.

# Features list
The following list is what I and my mentors thought of to be the features implemented in the final product of this project

- Global setting to activate or disable logging (some websites looking for performance or with 1 admin do not require logging)
- Settings to self-clean logs after specific time period, e.g.: rolling log for past 90 days.
- Settings to notify administrators (via email) of specific actions (e.g.:new content creation generates an email... etc.).
- View all logs via an admin screen, with a filter for date, the extension type, user account.
- View specific user action logs under the User Manager page
- General logging to include User IP, Username, User ID, Event Action, Event Location, Time/date.
- System will utilize Joomla permissions system to allow super admin to choose what groups could view this extension?
- Button to export Logs to CSV file
- If IP logging is activated, a notice should show to inform the admin that this is happening (perhaps a notice to agree to the once?)

#### This page is for telling the users how to use this extension
- https://github.com/joomla-projects/gsoc16_recording-action-logs/wiki/How-to-use-the-extension

#### This page is for telling the developers how to extend this extension
- https://github.com/joomla-projects/gsoc16_recording-action-logs/wiki/Extending-the-plugin-to-add-3rd-party-events-to-the-logs