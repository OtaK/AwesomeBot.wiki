Server Role
-----------

When you add AwesomeBot to a server, we recommend that you give it a role with the following basic permissions:

 - **Read Messages** so he can recognize commands
 - **Send Messages** for responses to commands
 - **Embed Links** to fetch info from around the web

There are also a few extra permissions for additional functionality:

 - **Read Message History** to use the clean, purge, and archive options in the admin console
 - **Kick Members** for automatic spam and NSFW regulation (if enabled)
 - **Manage Roles** to assign custom roles and colors to users
 - **Manage Messages** to use the purge option in the admin console
 - **Change Nickname** to set a custom name for the server

Here's an example of the recommended permission set for AwesomeBot:

![permission setup](http://i.imgur.com/80c5Ar8.png)

Admin Console
-------------

The AwesomeBot admin console allows you to configure the bot's settings for usage on any server where you are one of his admins. By default, anyone with permission to ban users is added as an admin. To access the configuration page, use the command `config <server name>`.

In this section, we'll examine each section of the admin console and explain how to use it.

### Header

![example header](http://i.imgur.com/cua6JzQ.png)

The header is pretty simple; it shows how long ago the bot was added to the server and gives you an option to remove the bot from the server. You can also click on the bot's name to change its nickname on the server, if it has permission to do so.

The upper-right buttons allow you to change the page theme, get help with the admin console (this page), or logout.

### Bot Admins

![example admins list](http://i.imgur.com/iu86noG.png)

Here you can add/remove bot admins (you can't remove yourself or the server owner). Admins can configure the bot on the server, clear stats, close polls/trivia games, and use the [strikes system](#strikes).

### Blocked Members

![example blocked list](http://i.imgur.com/KVUQzU4.png)

Users who are on the blocked list cannot interact with AwesomeBot at all on the server. This is a great way to prevent bot spam from abusive people. Members are automatically blocked for a second-time spam/NSFW violation (if enabled), and those identified with `(global)` have been blocked throughout AwesomeBot by the maintainer (you can't unblock them, and they're usually bots).

You can also mute blocked members in certain channels. Click the blue mute button and select the channels in which you want to prevent the user from sending messages. Note that for this to work, AwesomeBot must have role management permissions on the server.

### Muted

Want to stop users talking temporarily? Users on the mute list cannot talk on the channels you have selected. You can select individual channels or all of them. It simple to use, simply select the user to block and what channels to block on or all channels.

![example mute members](http://i.imgur.com/tvnUxBI.png)

### Strikes

In the past, server mods have had to either remember which members have violated the rules or keep track with a spreadsheet - but those solutions are cumbersome and often ineffective. AwesomeBot provides a strikes system for admins to easily keep track of who's breaking the rules in a semi-private way. Strikes are automatically added for spam/NSFW violations (if enabled) and are shown in each member's profile. You can add, remove, and view strikes in the admin console web interface:

![example strikes list](http://i.imgur.com/XMFxPmS.png)

The add button allows you create a new strike for a user, and the view button lists strikes, as seen below:

![strikes for a user](http://i.imgur.com/MgGtFzk.png)

A timestamp is automatically added!

### Stats and Points

Enable these commands to collect stats about members, games and messages. You can also enable text commands to view stats in discord too! You can also block these commands from being used in certain channels too, reducing spam in certain channels.

![stats channel block](http://i.imgur.com/LbVntxl.png)

#### Ranks
You can now assign special ranks to members based on their messages account. Either use the default rank list or use your own! Roles will show up using the profile command and you can auto-add people to ranks based on their messages role.

![message ranks](http://i.imgur.com/6RUHOdQ.png)

#### AwesomePoints

Here you can enable and disable AwesomePoints, a powerful karma system for Discord which allows users to reward each other
Learn more [here](https://github.com/BitQuote/AwesomeBot/wiki/Commands#points)

### Command Settings

![command settings list](http://i.imgur.com/AFBtbOZ.png)

This section gives you precise control over every AwesomeBot command. You can enable/disable any commands that you don't want to be used server-wide. You can also choose custom presets, which keep AwesomeBot's core commands but removes bulk:

 - **Full** enables *everything*
 - **Lite** is the slimmest preset, enabling only media commands, reddit, the trivia game, and NSFW filter
 - **Sense** keeps the useful commands and disables the bloat
 - **Default** resets all configs for the server, so be careful when using it

You'll also notice a "command modifier" dropdown, which allows you to change how AwesomeBot detects commands. You can choose from `@AwesomeBot ping`, `!ping`, `+ping`, and more.

### API Keys

Finally, there's the API keys section. Look, we know, rate limits suck - but they're a thing we have to deal with. Of course, AwesomeBot has global API keys for image search, YouTube, and others, but if we exceed the limit, all servers can't use the command anymore. This section allows you to use a custom API key for your server and your server only. This way, you can pay for API access without affecting other servers.

![apikey example](http://i.imgur.com/YbRToSP.png)

### RSS Feeds

![rss feed list](http://i.imgur.com/KEXN9E9.png)

Here you can add custom RSS feeds, allowing you to fetch the latest posts without leaving Discord. You can also set the bot to auto post any new posts in your chosen feed. You can also add GitHub, Reddit or Twitter feeds and allow them to auto post as well.

This is a great place to find RSS feeds: https://www.repeatserver.com/RSSFeedList.aspx

### Auto-Translate

![auto-translate](http://i.imgur.com/M5dwKMB.png)

With the introduction of the `translate` command in v3.3.18, you can now *automagically* translate messages from certain users who may have trouble with English. Select a member username and the source language code.

### Public Data
You can now view and join other servers by looking at http://bot.awesomebot.xyz/ You can opt out from your bot logs and server data being public.

![public data](http://i.imgur.com/Tw64EvP.png)

### Management

This is where you can control AwesomeBot's moderation features on the server. The first checkbox is a global toggle for many of the options listed below. The second controls the auto-prune option, which will kick members who have not sent a message for an amount of time you select.

#### Member messages

AwesomeBot can display customized messages when a user has joined, left, been banned, unbanned, changed their username, started a Twitch stream, edited/deleted a message, and even if they have gone offline/come online. You can add and remove greetings as you wish; `++` will be replaced with the username. The dropdown selects the channel that the message will be shown in.

![example new member messages](http://i.imgur.com/TBduc2T.png)

You can also set a role automatically given to new members, or a custom greeting that will be shown to new members *via PM* by filling in the large text box.

![example newgreeting](http://i.imgur.com/d1o8cOM.png)

Similar options are available for messages when members leave.

#### Spam/NSFW Filter

![spam and nsfw filter options](http://i.imgur.com/hCMRMsj.png)

The **spam filter** checks for [similar](https://en.wikipedia.org/wiki/Levenshtein_distance) messages sent by the same user within 45 seconds. If 5 spam messages are sent, the user receives a warning and the admins are notified. If it happens again, the user is kicked or blocked (depending on whether the bot has the kick permission) and admins are notified again. You can change the sensitivity, too!

The **NSFW filter** works similarly to the spam filter, but checks for attempts to fetch inappropriate content through the bot. The full list of filtered words is available [here](https://github.com/BitQuote/AwesomeBot/blob/master/filter.json).

You can control both of these per-channel, which is great if you have a channel dedicated for spam or NSFW content.

#### Word Filter

Right below the NSFW filter options you'll see a giant textbox. The words in entered here (separated by commas) are filtered in the server, meaning that users that use them in a message will be warned first and then blocked/kicked.

#### Archive, Clean, and Purge

![clean and archive](http://i.imgur.com/ItL7dJ2.png)

**Archive** provides a JSON file of all of the last *n* messages in a channel. **Clean** allows you to clear the last *n* messages from the bot in a channel. **Purge** clears the last *n* messages from all users in a channel. This functionality is also available in-chat with the [`nuke`](Commands#nuke) and [`archive`](Commands#archive) commands.

#### Custom Colors and Roles

If you've given AwesomeBot role management permissions on your server, you can allow users to set a custom color or role for themselves. You can select which roles members can join and whether custom roles can be created.

### Trivia Sets

This section allows you to add custom question sets to AwesomeBot's excellent [live group trivia game](Commands#trivia). Upload a JSON file with the following format:

```
{
  "name": "Example",
  "stream": [
    {
      "category": "You Should Know This",
      "question": "What is the meaning of life, the universe, and everything?",
      "answer": "42"
    },
    {
      "category": "You Should Know This",
      "question": "Who is the creator of AwesomeBot?",
      "answer": "BitQuote"
    }
  ]
}
```

### Extensions

You can add custom functionality to the bot without having to host your own bot or modifying the core code. Upload a JSON file to the admin console, following the instructions [here](Extensions).

Maintainer Console
------------------

The bot maintainer is the only user with access to the maintainer console (access it by PMing the bot `config`). It allows you to view overall command usage, add/remove servers, block users globally, and more.

### Header

![maintainer console header](http://i.imgur.com/DXToycs.png)

The header for the maintainer console contains perhaps the most useful options:

 - Click on the bot's username to change it
 - Click on the bot game to change it
 - Change the bot status with the dropdown
 - Click on the bot's avatar to change it

You can also use the top-right buttons to change the page theme, get help (this wiki page), or logout.

### Servers

This section shows a list of every server the bot has joined, including the icon, owner, and ID. You also have the option to remove the bot from each server or clear the [stats](Commands#stats) there for the week.

### Globally Blocked Users

Users who are blocked globally cannot use the bot *anywhere*. That means all servers and PM. Bots are automatically added to the global blocklist and you can manually add extremely abusive users.

### Files

![files section](http://i.imgur.com/b9XfwOt.png)

This section gives you links to download all the files in the data folder, in case you need it. There's also an option to clear the logfile because sometimes it can get annoyingly large.

### BigMessage™

![bigmessage input](http://i.imgur.com/uXUDGCp.png)

With BigMessage™, you can easily send a message to all servers. This is great for announcements or status updates!

This section also includes an option to have *all* PMs sent to the bot forwarded to you. Use it only for debugging - it gets *really* spammy.
