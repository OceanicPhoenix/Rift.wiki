# Rift is a Messaging App!

This project will use an Express Backend, React Frontend with Redux to manage state! Websockets will be used to establish the connection for real time messaging!
The MVP will only include 2 full CRUD features(excluding users).
Here are some of them:
1. User:
- Create: Users can sign up and create an account with firstName, lastName, username, email, and password
- Read: Users can view own profile or see other users' profiles including their avatar and status
- Update: Users can update their own profile info(name, avatar, status)
- Delete: Users can delete their own accounts.
2. Server Management:
- Create: Users can create a new server with name, description, and custom icon.
- Read: Server members can view servers and members including their nicknames.
- Update: The owner can modify server settings (name, description, icon).
- Delete: The owner can delete the server and all associated data.
3. Channels(MVP):
- Create: Users can create new text/voice/announcement channels in a server.
- Read: Users can view existing channels and their descriptions.
- Update: Users can edit channel settings (name, type, description).
- Delete: Users can delete channels and all associated messages.
4. Messages in Channels(MVP):
- Create: Users can create(write) new messages with optional file attachments.
- Read: Users can view existing messages, and can scroll up to read previous messages.
- Update: The owner of the message can edit their message content.
- Delete: The owner of the message can delete their own message.
5. Direct Messaging:
- Create: Users can send private messages to other users.
- Read: Users can view conversation history with other users.
- Update: Users can edit their own direct messages.
- Delete: Users can delete their sent direct messages.
6. Server Membership:
- Create: Users can join servers and be assigned default roles.
- Read: Users can view the member list of servers they've joined.
- Update: Users can update their server-specific nickname.
- Delete: Users can leave servers they've joined.
7. Emoji Reactions:
- Create: Users can react to messages with standard or custom emojis.
- Read: Users can see who reacted to messages with which emojis.
- Delete: Users can remove their emoji reactions from messages.
8. Attachments:
- Create: Users can upload files as message attachments.
- Read: Users can view and download file attachments.
- Delete: Message owners can remove attachments when deleting messages.
9. Roles:
- Create: Server owners can create custom roles with specific permissions.
- Read: Users can view the roles assigned to members.
- Update: Server owners can modify role permissions, names, and colors.
- Delete: Server owners can delete roles they've created.