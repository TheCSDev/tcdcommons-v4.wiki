The config file for this mod may be created in the `config` folder that is located wherever your Minecraft installation is located.

Config file name: `tcdcommons.json`  
Config file format: `JSON`  
Default config file:  
```json
{
	"server-enablePlayerBadges": false,
	"server-broadcastEarningPlayerBadges": true,
	"common-enableHttpUtils": true
}
```

### server-enablePlayerBadges
- Type: `boolean`

Controls whether or not the [player badge system](https://github.com/TheCSMods/mc-tcdcommons/wiki/Player-Badge-system) is enabled.

### server-broadcastEarningPlayerBadges
- Type: `boolean`

(Requires `server-enablePlayerBadges` to be enabled); When enabled, events about players earning server-sided player badges will be broadcast in chat.

### common-enableHttpUtils
- Type: `boolean`

Controls whether or not my mods are allowed to use the HTTP protocol to communicate with my APIs and GitHub's APIs. As of writing this, I primarily use this to credit my project contributors by displaying their GitHub profiles in a list. Note that my future projects and updates may feature more GitHub API integrations, so I'd recommend leaving this enabled.

**ETA:** Also keep in mind that I will never use HTTP or any form of internet communications for the purposes of unsolicited PII collection. I respect everyone's privacy and their freedom of choice. Should by any chance such a scenario ever arise in the future, I will 100% make it clear in-game to the user, and will always ask for consent first.