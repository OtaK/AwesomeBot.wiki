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
| [[games]]                | Lists the games being played on this server in descending order
| [[gif]]                  | Gets a GIF from Giphy with the given tags
| [[help]]                 | Shows the complete list of bot commands and features specific to this server or help for a single command
| [[image]]                | Searches Google Images with the given query and returns the first or a random result
| [[join]]                 | Returns the OAuth URL to add the bot to a server
| [linkme](#appstore-and-linkme) | Searches the Google Play Store for one or more apps
| [[me]]                   | This commands emulates the `/me` command in other bots
| [[ping]]                 | A useful command to tell if the bot is alive
| [[points]]               | A quick way to get the number of points for a user
| [[profile]]              | An all-in-one command to view or set information about users
| [[quote]]                | Get the Forbes Quote of the Day as well as the author and URL, or creates a quote from yourself
| [[reddit]]               | Gets the top 1-5 HOT posts from a given sub on Reddit
| [[remindme]]             | Set a reminder for yourself in a given number of days, hours, minutes, or seconds
| [[roll]]                 | Generate a random number. Without any parameters, this will roll a 6-sided die
| [[rss]]                  | Gets 1-5 entries from the provided RSS feed
| [[search]]               | Searches Google for a given query; returns the top 1-5 hits
| [[stats]]                | Shows the most active members, richest users, most played games, and most used commands on the server for this week
| [[stock]]                | Fetches basic information about a stock symbol from Yahoo! Finance
| [[tag]]                  | A quick snippet response system, inspired by the command in 42
| [[trivia]]               | AwesomeTrivia, a fun question-and-answer group quiz game
| [[twitter]]              | Fetches the Twitter timeline for a given user and shows the last 1-5 tweets
| [[urban]]                | Defines the given word from Urban Dictionary
| [[weather]]              | Gets the current weather and forecast for the given location from MSN Weather
| [[wiki]]                 | Shows the first three paragraphs of the Wikipedia article matching the given search query
| [[wolfram]]              | Displays an entire Wolfram\|Alpha knowledge page about a given topic or person
| [[year]]                 | Displays the exact amount of time until next year!
| [[youtube]]              | Gets a YouTube link with the given query, including channels, videos, and playlists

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

PM commands
-----------
The following commands work via PMing the bot on Discord. Tagging the bot is not necessary.

| Command | Description
|:--------:| -----------
| [[config]]   | Provides a link to the online settings page for a server or the bot in general
| [[mentions]] | Lists the messages in which you have been tagged in the past week
| [[pmmentions]] | Toggles the option to have messages in which you are tagged be sent to you via PM
| [[poll]]     | Starts a new poll in the main chat
| [[profile]]  | Adds a value in your user profile
| [[remindme]] | Set a reminder for yourself in a given number of days, hours, minutes, or seconds
| [[say]]      | Says something in the main chat
| [[vote]]     | Discreetly votes on a poll in the main chat

Anything else will be passed to [Cleverbot](https://en.wikipedia.org/wiki/Cleverbot).