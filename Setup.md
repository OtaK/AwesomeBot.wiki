This wiki page will guide you through setting up your own instance of AwesomeBot, from start to finish! If you're just looking to add AwesomeBot to your server, jump straight to [that section](#joining-a-server).

Getting Started
----------------

1. Make sure you have [Git](https://git-scm.com/) and [NodeJS](https://nodejs.org/en/) installed on your computer.
2. For all the latest features, use `git clone https://github.com/BitQuote/AwesomeBot.git`. If you want a very stable bot, grab the [latest milestone release](https://github.com/BitQuote/AwesomeBot/archive/v3.3.7p1.zip).
3. Extract the archive if necessary
4. Run `npm install` in the bot's directory to fetch the required Node modules

Creating A Bot Account
----------------------

AwesomeBot recently migrated to the official Discord API, which requires bots to operate from a special bot account that has certain [restrictions and advantages](https://discordapp.com/developers/docs/topics/oauth2#bot-vs-user-accounts) compared to a normal use account. If you run a bot from a normal account, it __will__ be suspended, so...don't do that.

So let's get started: head over to the [My Applications page](https://discordapp.com/developers/applications/me) in the Discord Developers section and click "New Application". You'll be taken to a page that looks like this:

![adding a bot application](http://i.imgur.com/TEo2Hed.png)

The bot name can be anything you wish, other than "AwesomeBot" or anything similar that might cause confusion between your instance and the official version. The redirect URI should ideally be the endpoint for wherever you're hosting the bot or the link to your fork of this repo on GitHub. You may choose an app icon or write a description, but these will not be carried over into your bot. Once you're done, you'll be taken to the info page for your new bot application, which looks something like this:

![bot info page](http://i.imgur.com/d3IBy9p.png)

Open `auth.json` in the bot directory and fill in the values for `token` and `client_id` with the credentials for your Discord bot application. Make sure to include the existing quotation marks. You can include the URL for the bot's avatar if you want, but this can be changed at any time via the [maintainer console](Configuration#maintainer-console).

Now that we have the bot account ready, we can get all our API keys...

API Keys
--------

To get data from around the web, AwesomeBot needs access to quite a few APIs, as you see in `auth.json`. Let's walk through getting the necessary credentials for each of them:

### `google_api_key`

This is necessary for image and YouTube search. Sign into your Google account and go to the [developer console](https://console.developers.google.com/). Click "create project" and use the same name as your Discord bot application. Make sure to add the "custom search" and "YouTube data" APIs to the project. Finally, go to the Credentials section and create an API key. Paste this value into `auth.json`.

### `custom_search_id`

In order to search images, you'll need to [create a Google Custom Search Engine (CSE)](https://cse.google.com/cse/create/new) that's restricted to images. The configuration for it should look like this:

![image CSE](http://i.imgur.com/6wKze93.png)

Paste the search engine ID into `auth.json`.

### giphy_api_key

Giphy is the provider of ~~memes~~ GIFs in AwesomeBot. Click [here](http://api.giphy.com/submit) and sign up for an API key. Use the same application name as your Discord bot app and select "search API"; you'll receive the key within minutes. Paste it into `auth.json`.

### wolfram_app_id

Wolfram|Alpha is a powerful resource and one of the most informative commands in AwesomeBot. First, sign up for a [Wolfram Developer Account](https://developer.wolframalpha.com/portal/apisignup.html). This requires some personal information, but it is *never* exposed to users of your bot. Once you're logged in, click !["get an AppID"](http://i.imgur.com/8euLlu1.png | height=25) and use the same application name as your Discord bot app. Paste the ID into `auth.json`.

Joining A Server
----------------

Setup is super simple, with **only 3 steps** to set it up!

### Server Auth
![Server Auth](http://i.imgur.com/HLur434.png)

[Click here](https://discordapp.com/oauth2/authorize?&client_id=168130366450827264&scope=bot&permissions=0) then find the server you wish to add it too (**you must have the manage server permission**) click 'Authorize' and the bot will be added!

### Config
![Config](http://i.imgur.com/HooO6hJ.png)

Next, PM the bot with _config [server name]_, the bot will reply with a one-time use URL. Here you can change all of AwesomeBot's settings [more info here.](https://github.com/BitQuote/AwesomeBot/wiki/Configuration) Anytime you wish to use the panel again you'll need to use the 'config' command. 

### Server Role
![Server Role](http://i.imgur.com/XQHu9T2.png)

To use all of AwesomeBot's features and commands you must give it a few extra permissions. Create a new role and simply copy the permissions above.

**And that's it!** You've setup the best Discord bot!

_By [tinytaco](www.twitter.com/tinytaco8)_