Listed on this page are the various commands that AwesomeBot contains, along with short descriptions of what those commands do. Click on a command name for detailed information on that command.

### How to Use Commands
Public commands are available in any channel/server where the bot is connected. The bot will respond when the message begins with his mention, for example: `@AwesomeBot <command> <option1> <option2>`. For PM commands, simply start the message with the command name.

General Commands
----------------
Each of the following are available for use in a public chat. Tag the bot and use on of these commands.

| Command | Description
|:-------:| -----------
| [about](#about)          | Tells you all about the bot and where to get more info
| [appstore](#appstore-and-linkme) | Searches the Apple App Store for one or more apps
| [chatterbot](#chatterbot) | Displays the chatterbot currently in use
| [convert](#convert)      | Converts between units of measurement and currencies
| [games](#games)          | Lists the games being played on this server in descending order
| [gif](#gif)              | Gets a GIF from Giphy with the given tags
| [help](#help)            | Shows the complete list of bot commands and features specific to this server or help for a single command
| [image](#image)          | Searches Google Images with the given query and returns the first or a random result
| [join](#join)            | Returns the OAuth URL to add the bot to a server
| [linkme](#appstore-and-linkme) | Searches the Google Play Store for one or more apps
| [me](#me)                | This commands emulates the `/me` command in other bots
| [ping](#ping)            | A useful command to tell if the bot is alive
| [points](#points)        | A quick way to get the number of points for a user
| [profile](#profile)      | An all-in-one command to view or set information about users
| [quote](#quote)          | Get the Forbes Quote of the Day as well as the author and URL, or creates a quote from yourself
| [reddit](#reddit)        | Gets the top 1-5 HOT posts from a given sub on Reddit
| [remindme](#remindme)    | Set a reminder for yourself in a given number of days, hours, minutes, or seconds
| [roll](#roll)            | Generate a random number. Without any parameters, this will roll a 6-sided die
| [rss](#rss)              | Gets 1-5 entries from the provided RSS feed
| [search](#search)        | Searches Google for a given query; returns the top 1-5 hits
| [stats](#stats)          | Shows the most active members, richest users, most played games, and most used commands on the server for this week
| [stock](#stock)          | Fetches basic information about a stock symbol from Yahoo! Finance
| [tag](#tag)              | A quick snippet response system, inspired by the command in 42
| [trivia](#trivia)        | AwesomeTrivia, a fun question-and-answer group quiz game
| [twitter](#twitter)      | Fetches the Twitter timeline for a given user and shows the last 1-5 tweets
| [urban](#urban)          | Defines the given word from Urban Dictionary
| [weather](#weather)      | Gets the current weather and forecast for the given location from MSN Weather
| [wiki](#wiki)            | Shows the first three paragraphs of the Wikipedia article matching the given search query
| [wolfram](#wolfram)      | Displays an entire Wolfram\|Alpha knowledge page about a given topic or person
| [year](#year)            | Displays the exact amount of time until next year!
| [youtube](#youtube)      | Gets a YouTube link with the given query, including channels, videos, and playlists

Anything else will be passed to the active chatterbot, either [Cleverbot](https://en.wikipedia.org/wiki/Cleverbot) or [Mitsuku](https://en.wikipedia.org/wiki/Mitsuku).

### about
The about command tells you about the bot and where to find additional information. It does not take any parameters or options. In the official AwesomeBot, it returns the following:

![about message](http://i.imgur.com/nTisO1Y.png)

### appstore and linkme
**Usage:** `appstore app1[,app2,...]` or `linkme app1[,app2,...]`

Have you ever wanted to quickly link a cool app for someone? This command lets you do just that. It doesn't even require tagging the bot; regardless of platform, you can easily search for app listings and pull up their ratings and prices. For the Google Play store, use `linkme`; for the Apple App Store, use `appstore`. The syntax is the same for both commands, but we will use linkme for examples here.

To fetch an app link, send a message with `linkme <app name>` and the bot will send a listing with the name, developer, rating, price, and URL. You can fetch multiple apps by using `linkme app1, app2, app3`. Some apps are restricted by region, but AwesomeBot searches the US store by default.

### chatterbot
**Usage:** `chatterbot [switch]`

Without any options, this commands shows the active chatterbot in this server, either [Cleverbot](https://en.wikipedia.org/wiki/Cleverbot) or [Mitsuku](https://en.wikipedia.org/wiki/Mitsuku). If you are a bot admin, you can use the `switch` option to toggle between them.

### convert
**Usage:** `convert <numerical quantity> <original unit> to <desired unit>`

This command converts between units of measurement and currencies. Here's a list of supported units:
* Length
  * mm
  * cm
  * m
  * in
  * ft
  * mi
* Mass
  * mcg
  * mg
  * g
  * kg
  * oz
  * lb
* Volume
  * mm3
  * cm3
  * ml
  * ltr
  * m3
  * km3
  * tsp
  * tbsp
  * in3
  * fl-oz
  * cup
  * pnt
  * qt
  * gal
  * ft3
  * yd3

You can also use standard currency codes, with data provided by [Open Exchange Rates](https://openexchangerates.org/).

### games
Lists all of the games being played on the server in descending order of number of players. Also shown are the specific members playing each game and the cumulative time spent on each game in the past week.

### gif
Fetches a GIF from Giphy with the given tags. There isn't anything else to it; just use `gif <tags to search for>` and let the memes flow...

### help
**Usage:** `help [<command name>] [public]`

*We've gone full meta.* This command provides information about bot commands. With no options, you'll receive a complete list of commands and features specific to the server via PM. If you include a command name as a parameter, you can view the extended help for that command. Using the `public` option at the end will show the appropriate help content in the main chat instead of via PM.

### image
**Usage:** `image <query> [random]`

Much like the GIF command, the image command simply fetches the top Google Image Search result for a given query. Using the `random` option at the end will make it a random hit instead of top (for example: `image AwesomeBot random`).

### join
With the new Discord official API, bots cannot accept normal invites to servers. Instead, you can use this command (it does not take any parameters) to get the OAuth URL for the bot, which will allow you to add it one of your servers. Note that you must have the Manage Server permission in a server to add a bot to it.

### me
**Usage:** `me <what you're doing>`

This command is very similar to the `/me` command in other bots. It's best used as a way to post a status. For instance, `me is going to bed` would produce `@you is going to bed`.

### ping
The simplest command of them all! Ping gives you basic runtime stats for the bot: version, uptime, number of servers/users, and, if available, the status page URL. This command is also really useful for checking if the bot is alive.

### points
**Usage:** `points [<user, "me" or "lottery">]`

The points command provides a minimal way to check how many points a user has or get a list of all the members with positive points on the server. `points me` gets your points, `points <username>`, and just `points` lists users' points on the server in descending order.

We'll also take this opportunity to describe the AwesomePoints karma system. This is one of AwesomeBot's exclusive features, and it's integrated throughout the bot. It works much like karma on Reddit, but can be disabled per-server and there's no downvoting. Use `@user +1`, `@user ^`, `@user up`, `^` (for the previous message) to upvote a user. This will give them 1 point without taking any away from you. `@user gild`, on the other hand, will give the user 10 points from your points. On servers with spam/NSFW filter enabled, you'll *lose* 50-100 points for violations. If the server has stats enabled, you'll get points proportional to your activity level if you are one of the 5 most active on the server at the end of the week. 

Another way to get points is by winning the PointsBall lottery. Use `points lottery` to buy a ticket, which costs 500 points. You can buy as many tickets as you wish, only limited by the number of points you have. You can use `points lottery end` to choose the lottery winner immediately or wait an hour. There are some restrictions on this, though. There must be at least one other person who bought a lottery ticket and the winner cannot be a blocked user, so try not to spam when buying tickets. PointsBall winnings increase with time, starting at 20 and going up to 1 million before the count resets. There's no way to tell how much you win until the winner is chosen, which adds to the fun!

### profile
**Usage:** `profile <username, "role", or "color"> [<role name or hex code>]`

This is the all-in-one command to view and set information about users. If no parameters are provided, it will show your user profile. This includes ID, avatar URL, points, strikes, the time you joined the server, when you last opened Discord, and any custom information you have set. If the parameter is a username or tag, a similar profile will be shown for the desired member.

The `role` option allows you to set a custom role on the server if the bot has the necessary permissions. This will not elevate *your* permissions, but it servers as an equivalent to a flair. Use `profile role <role name>` to set, ensuring that the role you want is not already taken. Similarly, the `color` option allows you to set a custom color for yourself. Instead of a role name, provide a hex code preceded by `#`. For example: `profile color #FFFFFF` to set your color to white.

### quote
Without any parameters, this command fetches the Forbes Quote of the Day. Otherwise, it will write what you say as a quote. For example, `quote I like pizza` will result in:

```
I like Pizza
  - @you
```

### reddit
**Usage:** `reddit <subreddit> [<count>]`

Fetches the *n* HOT posts from a given subreddit. If `count` is not provided or is not within 1 and 5, *n* defaults to 5. When providing the subreddit, exclude `/r/` from the name. The response will include the score, title, poster, and link for each result.

### remindme
**Usage:** `remindme <numerical quantity> <"d", "h", "m", or "s"> <note>` or `remindme to <note> in <numerical quantity> <"d", "h", "m", or "s">`

Sets a reminder to do something in a given amount of time. You'll get the reminder via PM. Reminders are persistent across bot restarts. Make sure to use the above syntax. *It's that simple.*

### roll
**Usage:** `roll [<minimum number inclusive>] [<maximum number inclusive>]`

The roll command generates a random number. Without any parameters, it will roll a 6-sided die. Otherwise, include a minimum integer and maximum integer as the range for the random number.

### rss
**Usage:** `rss <feed name> [<count>]`

Gets the top *n* articles from an RSS feed. Feeds are registered per-server, with the one default being `gnews` for Google News. Bot admins may have added additional RSS feeds in the server; you can view these in the help command. You can also provide a full RSS feed URL for other feeds. Count is a value between 1-5 and defaults to 5 if it is not provided. The response for this command will include the title of each RSS article.

### search
**Usage:** `search <query> [<count>]`

Have you ever been too lazy to switch out of Discord and Google something? AwesomeBot saves the day! This command allows you to retrieve *n* results from Google for a given query. Use `count` to specify the number of hits to return (1-5), or exclude it to use the default of 5.

### stats
**Usage:** `stats [clear]`

The stats command is the frontend for the AwesomeBot's comprehensive stats system. It shows the most active members, richest members (by points), most played games, and bot command usage on the server in the past week. If you are a bot admin, you can use the `clear` option to reset stats. Here's an example of the stats command output:

![stats example](http://i.imgur.com/626FvXS.png)

### stock
**Usage:** `stock <symbol>`

Fetches information about a given stock symbol from Yahoo! Finance. That's pretty much it.

### tag
**Usage:** `tag <key>|[<value or ".">]`

Inspired by the tag command in the 42 bot, this command provides access to a database of custom tags. To set a tag, use, for example, `tag Bob|...the Builder!`. This will make the bot return `...the Builder!` whenever you use `tag Bob`. You can use `tag Bob|.` remove the value for this tag. There are two built-in tags: `shrug` and `lenny`. Bot admins can delete all tags on the server with `tag clear`.

### trivia
**Usage:** `trivia <start, end, next, or answer> [<question set to use>]`

One of AwesomeBot's best features is its fun, built-in group trivia game. You can start a game in a public channel with `trivia start` (to use the default set) or `trivia start <question set name>` (to use a custom set; a list of custom sets is available in the help command). Once started, you can use `trivia next` to skip `trivia <answer>` to provide a response. Your answer doesn't have to match the real answer exactly, but should be within a few characters' difference. You'll be awarded 5 points for each correct answer. Once you're done, use `trivia end` to view your group score.

### twitter
**Usage:** `twitter <username> [<count>]`

The Twitter command uses [TwitRSS.me](http://twitrss.me/) to fetch a Twitter user's timeline. By default, 5 tweets are returned, but you can include the `count` parameter set a value between 1 and 5.

### urban
**Usage:** `urban <word>`

If you've ever wanted to quickly grab a definition, this command is for you! It shows the community-sourced definition of the given word/phrase and its score.

### weather
**Usage:** `weather <location> [<"F" or "C">]`

This command gets the current weather conditions and forecast from MSN Weather for the provided location, including temperature, wind speed, and precipitation. If you wish, you can add `F` or `C` as an option at the end of the command to change the temperature units.

### wiki
**Usage:** `wiki <article name>`

Well, this is pretty simple: this command fetches the first 3 paragraphs of a Wikipedia article. Make your query as specific as possible.

### wolfram
**Usage:** `wolfram <query>`

For more detailed information than a Wikipedia article, you can use the wolfram command to get the full Wolfram|Alpha result for a query. This includes all sections and images.

### year

The *precise* time until next year!

### youtube
**Usage:** `youtube <search term(s)>`

This command searches YouTube for the provided keyword(s) and return the first result, which could be a video, playlist, or channel. Discord will allow you to play videos inline.

PM commands
-----------
The following commands work via PMing the bot on Discord. Tagging the bot is not necessary.

| Command | Description
|:--------:| -----------
| [config](#config)       | Provides a link to the online settings page for a server or the bot in general
| [mentions](#mentions)   | Lists the messages in which you have been tagged in the past week
| [pmmentions](#pmmentions) | Toggles the option to have messages in which you are tagged be sent to you via PM
| [poll](#poll)           | Starts a new poll in the main chat
| [profile](#profile-pm)  | Adds a value in your user profile
| [remindme](#remindme)   | Set a reminder for yourself in a given number of days, hours, minutes, or seconds
| [say](#say-pm)          | Says something in the main chat
| [vote](#vote)           | Discreetly votes on a poll in the main chat

Anything else will be passed to [Cleverbot](https://en.wikipedia.org/wiki/Cleverbot).

### config
**Usage:** `config [<server name>]`

This command's sole purpose is to give you a link to the bot's web interface (the maintainer must have set this up). If you're the bot maintainer, use `config` without any parameters to access the [maintainer console](Configuration#maintainer-console). If you want to configure a single server, provide the exact server name as the parameter to access the [admin console](Configuration#admin-console).

### mentions

### pmmentions

### poll

### profile (PM)

### remindme

### say (PM)

### vote
