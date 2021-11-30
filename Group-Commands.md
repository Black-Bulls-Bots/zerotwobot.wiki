# Group administration Commands

All Commands can be used with `/` or `!`


### Admins
`/admins`  - To get list of admins in a chat.

`/admincache` - Refresh Admin List.

### Pinning Message
`/pin`  - Pins the message replied to.

`/unpin` - UnPin the last pinned message.

### Inivite Link
`/invitelink` - Gets a chat's invite link.

### Promote/Demote 
`/promote <title>` - Promote a user in a chat, title is not mandatory.

`/demote` - Demote a user in a chat.

`/title` - Set custom title to admin. It's not needed if you setup while promoting the user.

### Warn, Ban and Kick

#### Warnings
- /`warns <userhandle>` - get a user's number, and reason, of warns.
- `/warnlist` - list of all current warning filters

- `/warn <userhandle>` - warn a user. After 3 warns, the user will be banned from the group. Can also be used as a reply.
- `/dwarn <userhandle>` - warn a user and delete the message. After 3 warns, the user will be banned from the group. Can also be used as a reply.
- `/resetwarn <userhandle>` - reset the warns for a user. Can also be used as a reply.
- `/addwarn <keyword> <reply message>` - set a warning filter on a certain keyword. If you want your keyword to be a sentence, encompass it with quotes, as such - /addwarn "very angry" This is an angry user.
- `/nowarn <keyword>` - stop a warning filter
- `/warnlimit <num>` - set the warning limit
- `/strongwarn <on/yes/off/no>` - If set to on, exceeding the warn limit will result in a ban. Else, will just kick.

#### Banning
- `/ban <reason>` - Ban someone in a group by replying to their message
- `/unban` - Unban a user in the chat.
- `/sban` - Silently Ban someone from your chat, and delete the message.
- `/tban <time>` - Temporally ban someone for x amount of time (time can be minutes, hours and days  ex - `/tban 3m`)

#### Kicking
- `/kick` - Kick someone from your group.
- `/kickme` - Kicks the person from the chat, who send this command.

### Locks
If you want to restrict users from certain actions like sticker, document, image and videos? This command will be helpful for you then.

You can find all the locktypes below.

`/locktypes` - Lists all possible locktypes

#### Admins only commands

- `/lock <type>` - Lock certain type in a chat.
- `/unlock <type>` - Unlock certain type in a chat.
- `/locks` - Returns list of locked items in a chat.

#### Note

- Unlocking urls will auto-delete messages with urls, locking stickers will restrict non-admins from sending sticker etc.
- Unlocking permission **info** will allow non-admins to edit group information.
- Unlocking Permission **Pinn** will allow non-admins to pin messages in  a chat.

##### Available Lock Types

- all
- audio
- bots
- button
- contact
- document
- egame
- forward
- game
- gif
- info
- inline
- invite
- location
- media
- messages
- other
- photo
- pin
- poll
- previews
- rtl
- sticker
- url
- video
- voice

### Rules

`/rules` - Get the current rules for a chat.

`/setrules <content>` - Set the rules for a chat.

`/clearrules` - Clear the rules in a chat.

