Server Role
-----------

When you add AwesomeBot to a server, we recommend that you give it a role with the following basic permissions:

 - **Read Messages** so he can recognize commands
 - **Send Messages** for responses to commands
 - **Embed Links** to fetch info from around the web

There are also a few extra permissions for additional functionality:

 - **Read Message History** to use the archive and clean options in the admin console
 - **Kick Members** for automatic spam and NSFW regulation (if enabled)
 - **Manage Roles** to assign custom roles and colors to users

Here's an example of the recommended permission set for AwesomeBot:

![permission setup](http://i.imgur.com/80c5Ar8.png)

Admin Console
-------------

The AwesomeBot admin console allows you to configure the bot's settings for usage on any server where you are one of his admins. By default, anyone with permission to ban users is added as an admin. To access the configuration page, use the command `config <server name>`.

### Bot Admins
![bot admins interface](http://i.imgur.com/1rYuiFb.png)

Here you can add/remove bot admins (you can't remove yourself or the server owner). Admins can configure the bot on the server, clear stats, close polls/trivia games, and use the [strikes system](#strikes).

### Blocked Members
![Blocked Members](http://i.imgur.com/vZMdGDn.png)

You can add or remove blocked members who will not be able to use any AwesomeBot commands. Great for users who abuse AwesomeBot commands.

### Command Settings
![Command Settings](http://i.imgur.com/GPJxG2i.png)

Here you can enable/disable any commands that you don't want to be used. You can also choose custom presets, which keep AwesomeBot's core commands but removes bulk.

### RSS Feeds
![RSS Feeds](http://i.imgur.com/BNjiY6v.png)

Here you can add custom RSS feeds that can be used in chat to fetch the latest posts from RSS Feeds. [Here is a great place to find custom feeds](https://www.repeatserver.com/RSSFeedList.aspx)

### Management
![Management](http://i.imgur.com/BNjiY6v.png)

This is where you can enable the bot to act like a server moderator, enable messages when people join/leave the server, allow the spam filter to limit spam automatically by blocking users who spam commands, stop people from fetching NSFW content via the bot, allows you to clear a whole channel of messages or archive them.

### Trivia Sets
![Trivia Sets](http://i.imgur.com/BNjiY6v.png)

You can add custom trivia questions to be played in the AwesomeTrivia games. 2 'Trivia Packs' are already loaded and ready to play. For a custom set you need to provide a JSON file with a "name" and "stream", the latter being an array of objects, each with a "category", "question", and "answer".

### Extensions
![Extensions](http://i.imgur.com/BNjiY6v.png)

You can add custom functionality to the bot without having to host your own bot or modifying the core code. [Click here for more info](https://github.com/BitQuote/AwesomeBot#extensions)

### Footer
![Footer](http://i.imgur.com/QzNS1YC.png)

Here you can refresh the server settings, change the config panels theme and also securely log out.
