# Introduction

Whilst the Jarvis Teamspeak Bot [README](https://github.com/Forge-Media/teamspeak-bot/blob/master/README.md) provides a detailed guide on how to install and setup the bot, it lacks any information on how exactly the bot's code works. This wiki will provide a guide on how the flow of data works within the bot, which functions are called when, as well as specific details on all the included plugins and how to set up their respective configurations.

Please note that the wiki is currently a work in progress and goes hand-in-hand with the [official documentation](https://forge-media.github.io/teamspeak-bot/), which is more complete, and describes each function/class in detail. The wiki is more a general overview of the structure of the bot's code, which could help others extend it.

# FAQ

## Why was the bot developed in JavaScript, will it be converted to TypeScript?

I decided to use JavaScript, as firstly I'm familiar with Java (_which I'm aware is different in many ways_), JS, is also a fairly easy language to start developing in and there are a lot of existing Teamspeak 3 bot's written in JS to refer to. On top of this there are a few good Server-Query libraries written in JS, such as Multivit4min's [TS3-NodeJS-Library](https://github.com/Multivit4min/TS3-NodeJS-Library) which I've used within this bot.

JS and NodeJS are also particularly well suited to host a Teamspeak 3 bot and provide many integration options including; Steam, Slack, etc.

With regards to TypeScript, when I first wrote the code for Jarvis the TS3-NodeJS-Library did not have _additional typings_, and ES6 had drastically improved the syntax of JS enough that I was confident to work with it, esspecially with regards to utilising classes and promises. Furthermore I had no experience with TypeScript. If I were to start the development now, I would probably use TypeScript. 

I'm still considering converting the code to TypeScript in the future.

## How do I use the bot, where is the front end, why is it not a website?

The bot is used directly through Teamspeak's chat interface. Which will require the bot to be visible to any user which you desire. This can be achieved by adding the following permission `i_client_needed_serverquery_view_power` to the bot via Teamspeak's Client Permission settings with a value low enough for whoever needs access.

To see server Query Clients, you need to make the following changes to your Teamspeak 3 client:

> ![Toggle Server-Query Clients Teamspeak 3](https://i.imgur.com/CoWaWqI.gif)

Commands can be issued to the bot via chat by using the `!` symbol before a command, such as `!help`, which will list all the available commands/plugins of the bot:

> ![Teamspeak 3 chat "!help" command](https://i.imgur.com/yYUn0u1.gif)

The bot was designed more as a CLI (_command driven_) application than as a RestAPI, with an accompanying user-front end, such as a web-page. All functionality of the bot can be accessed directly through Teamspeak by "chatting" to the bot. Whilst this does have potential for unexpected inputs, these can be largely mitigated through input sanitisation.

A website front-end is in consideration, possibly through developing a restAPI as a plugin for the bot. 

However, this will need special consideration as the code for each existing plugin is unique to being accessed through Teamspeak, such as a CLI, and will not be entirely re-usable. Therefore, for a front-end via a RestAPI to have the functionality of a specific plugin, such as `!createClan`, would require a completely new function to be written which does not operate per entered command, _à la CLI_.

## Is the bot modular, can I write my own plugin?

This was my primary goal for the bot, I wanted each command to be developed as it's own set of code, a unique function or set of functions which was essentially independent from the rest of the bot and other plugins.

Therefore, yes you can develop your own plugin. Each plugin is coded as it's own `commandName.js` file, saved in the [plugins](https://github.com/Forge-Media/teamspeak-bot/tree/master/plugins) directory.

Plugin's can also have; _contributing code_, _templates_, _configurations_, _etc_, which are stored in the [plugins/contrib](https://github.com/Forge-Media/teamspeak-bot/tree/master/plugins/contrib) directory.

**Each plugin requires at least the following two exported functions, to work:**

- `exports.onMessage` | [Documentation]() | Wiki Info
- `exports.help` | [Documentation]() | Wiki Info

**Each plugin can also have the following exported function, in addition:**
- `exports.run` | [Documentation]() | Wiki Info

## What are Integrations vs Plugins?

Integrations are added functionality built into the bot directly, in other words, these are features which are optional, yet not developed as plugins. The intended goal for integrations is to extend the bot's functionality from only communicating with Teamspeak to communicating with many other services, such as; Slack.

- The plugin `!purgeVerified` requires the `steam-TS Integration`, to work at all. This integration provides the bot a directory to steam-TS's verified database file.

- Some plugin's such as `!createClan` requires the `slackBot Integration`, to be able to log the creation of clan channels and group, to a specific logging channel on your Slack community.

> ![Slack Integration](https://i.imgur.com/13CN205.png)




