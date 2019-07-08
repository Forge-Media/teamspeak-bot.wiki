# Plugin Configuration
## Index
- [createClan](https://github.com/Forge-Media/teamspeak-bot/wiki/Plugin-Configuration#createclan)
- [purgeVerified](https://github.com/Forge-Media/teamspeak-bot/wiki/Plugin-Configuration#cpurgeverified)
## createClan

The `!createClan` plugin is a simplified CLI-style mass-channel creator for the creation of clan channels and associative server group. The plugin will set permissions and properties of each channel and can create a clan group which is copied from an existing template group on your server.

#### Integrations:
- `slackBot Integration` - For logging creation event to a dedicated logging channel on Slack (**Optional**)

#### Configuration:
- Location: [createClan.js](https://github.com/Forge-Media/teamspeak-bot/blob/master/plugins/createClan.js)
```JavaScript
/**
 * NOTE: Please edit the following properties to match your Teamspeak 3 server setup!
 * @version 1.0
 * @property {array} owners - The IDs of ServerGroups which can use this plugin
 * @property {number} ssgid - The source ServerGroup ID (template group you need to setup in Teamspeak)
 * @property {number} sortID_start - Value used to calculate the Clans ServerGroup's 'i_group_sort_id' for alphabetical sorting.
 * @property {number} sortID_start - Value used for increment of 'i_group_sort_id' E.g. 0-9 = +901s, a = 1000s, b = 1100s, c = 1200, etc
 * @memberof Plugin-createClan
 */
const config = {
	owners: [14, 23],
	ssgid: 118,
	sortID_start: 901,
	sortID_inc: 100
};
```
#### Contributing Files:
- Location: [./contrib/channel.js](https://github.com/Forge-Media/teamspeak-bot/blob/master/plugins/contrib/channel.js)

Edit this file to make changes to the channel properties and permissions the bot will use when creating channels. Examples of such changes may include:
1.  Parent channel naming scheme by changing: ```this.name = `[cspacer123] ★ ${name} ★`;```
2.  Channel required joining power by changing: `i_channel_needed_join_power: 35,`

#### Notes:

This plugin also requires a **Template Server Group** which you need to setup in Teamspeak, this group will be used as the template for the creation of new clan groups. This template group's ID is set in the plugin's configuration object under: `ssgid: 118`

To create a template group, you can copy an existing group and set the copy Target Type to Template Group. Alternatively an excellent tool for managing your Teamspeak 3 server and creating Template Groups is [YaTQA](https://yat.qa/)

***

## purgeVerified

The `!purgeVerified` plugin is used to remove all users in a set Server Group which are not listed in Steam-TS's Verified Database File. This is useful to make sure no user has been given this group incorrectly, without going through the official verification process. 

#### Integrations:

- `steamTS Integration` - For accessing the Steam-TS Verified Database File (**Required**)

#### Configuration:

- Location: [config.js](https://github.com/Forge-Media/teamspeak-bot/blob/master/config.example.js)
```JavaScript
steamTS: {
  config: {
    owners: [], // Server group IDs which can use this integration (used for !purgeVerified)
      group_id: 40, // Server group ID, used to compare against SteamTS's verified database
      database_file: "contrib/data/verified.json" // Directory of your SteamTS's verified database (consider using a Symbolic-Link)
    }
  }
},
```

#### Notes:

If you're not using the [Steam-TS](https://github.com/Forge-Media/steam-ts) bot, then disable this plugin in `config.js`.