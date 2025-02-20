# Discord Clone User Stories

## MVP Features

### Sign Up
* As an unregistered user, I want to be able to sign up for a new account.
  * When I'm on the `/signup` page:
    * I would like to enter my email, username, password, and confirm password on a clearly laid out form.
    * I would like the website to create my account upon successful completion of the sign-up form.
    * Once signed up, I want to be automatically logged in and directed to `/channels/@me`.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass.
    * I would like to see clear error messages for each validation issue.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a login page.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
      * Once logged in, I want to land on the `/channels/@me`.
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass.

### Servers - (NOT PART OF MVP)
* As a logged-in user, I want to create a new server.
  * When I click the "+" button in the server sidebar:
    * I want to see a form to enter server details (name, optional description, and icon).
    * Upon submission, I want the server to be created with me as the owner.
    * I want to be automatically added as a member of the new server.
    * I want to be redirected to the new server view.

* As a server owner, I want to edit my server's details.
  * When I click on server settings:
    * I want to update the server name, description, and icon.
    * I want to see my changes reflected immediately after saving.

* As a server owner, I want to delete my server.
  * When I select the delete option in server settings:
    * I want to see a confirmation dialog.
    * Upon confirmation, I want the server and all associated data to be deleted.
    * I want to be redirected to my home view (`/channels/@me`).

### Channels - CRUD(MVP)
* As a server member with appropriate permissions, I want to create channels.
  * When I click "Create Channel" in the server view:
    * I want to select the channel type (text, voice, announcement).
    * I want to provide a name and optional description.
    * Upon creation, I want the channel to appear in the server's channel list.

* As a channel creator/admin, I want to edit channel details.
  * When I access channel settings:
    * I want to modify the name, description, or type.
    * I want my changes to be visible to all server members immediately.

* As a channel creator/admin, I want to delete a channel.
  * When I select the delete option in channel settings:
    * I want to confirm deletion.
    * Upon confirmation, I want the channel and all its messages to be removed.

### Messaging - CRUD with WebSockets(MVP)
* As a channel member, I want to send messages in a text channel.
  * When I type in the message input field and press Enter:
    * I want my message to be sent and appear in the channel immediately.
    * I want other users in the channel to see my message in real-time via WebSockets.

* As a message author, I want to edit my messages.
  * When I hover over my message and click the edit option:
    * I want to modify the content of my message.
    * I want the edited message to update in real-time for all users via WebSockets.
    * I want an "edited" indicator to appear on the message.

* As a message author or channel admin, I want to delete messages.
  * When I select the delete option on a message:
    * I want the message to be removed from the channel for all users in real-time.

* As a channel member, I want to see new messages from others in real-time.
  * When another user sends a message:
    * I want to see it appear instantly via WebSocket connection without refreshing.
    * I want to receive a notification if the channel is not currently focused.

---

## Additional User Stories

### Landing Page
* The default page for Rift should be a landing page that sells the product aesthetically and makes users understand what Rift(Discord Clone) is useful for.

### User Profile Management
* As a user, I want to view and edit my profile information.
  * When I access my profile settings:
    * I want to update my username, email, password, and avatar.
    * I want to set my online status (online, idle, do not disturb, invisible).

* As a user, I want to customize my appearance across different servers.
  * When I'm in a server:
    * I want to set a server-specific nickname.
    * I want my role colors to reflect in my username display.

### Server Membership
* As a user, I want to join existing servers.
  * When I have an invite link:
    * I want to click it and automatically join the server.
    * I want to see the server added to my server list.

* As a server member, I want to leave a server.
  * When I select "Leave Server":
    * I want to be removed from the server member list.
    * I want the server to disappear from my server list.

### Role Management
* As a server owner, I want to create and manage roles.
  * When I access role settings:
    * I want to create new roles with custom names and colors.
    * I want to set specific permissions for each role.
    * I want to assign roles to server members.

* As a server admin, I want to manage members' roles.
  * When viewing the member list:
    * I want to assign or remove roles from members.
    * I want role changes to take effect immediately.

### Direct Messaging
* As a user, I want to send direct messages to other users.
  * When I click on another user's name:
    * I want to open a direct message channel.
    * I want to send private messages that only the recipient can see.

* As a user, I want to manage my direct message history.
  * When viewing my direct messages:
    * I want to see a list of all my DM conversations.
    * I want to delete conversations I no longer need.

### Message Attachments
* As a user, I want to share files in messages.
  * When composing a message:
    * I want to attach files from my device.
    * I want to see a preview of my attachment before sending.
    * I want others to be able to view or download my attachments.

* As a user, I want to view attachments shared in channels.
  * When a message contains an attachment:
    * I want to see image previews directly in the chat.
    * I want to download non-image files with a single click.

### Emoji Reactions
* As a user, I want to react to messages with emojis.
  * When hovering over a message:
    * I want to click a reaction button to select an emoji.
    * I want to see my reaction added to the message immediately.
    * I want to see who else has reacted with the same emoji.

* As a server owner, I want to create custom emojis.
  * When in emoji settings:
    * I want to upload custom images as server-specific emojis.
    * I want server members to be able to use these custom emojis in reactions and messages.

### Notification Settings
* As a user, I want to manage my notification settings.
  * When in notification settings:
    * I want to set server-specific notification preferences.
    * I want to mute specific channels.
    * I want to configure desktop and mobile notifications.

### Message Search
* As a user, I want to search through message history.
  * When using the search function:
    * I want to find messages containing specific text.
    * I want to filter search results by date, channel, or user.
    * I want to jump directly to a message from search results.

### Voice Channels
* As a user, I want to join voice channels.
  * When clicking on a voice channel:
    * I want to enter a voice chat with other channel members.
    * I want to see who else is in the voice channel before joining.
    * I want to mute my microphone or disable my speakers as needed.

* As a voice channel member, I want to share my screen.
  * When in a voice channel:
    * I want to share my entire screen or a specific application window.
    * I want others in the channel to view my shared content in real-time.