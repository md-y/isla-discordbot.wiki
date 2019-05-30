# Config
```
"token": "Discord Bot Token"
"name": "Full Name (e.g. 'Isla Bot')"
"simpleName": One-Word Name (e.g. 'islabot')"
"prefix": "Command Prefix (e.g. ';' in ';islabot')"
"aboutCommand": "Command used when calling ;islabot or equivalent"
"commands": {"name": "./path/to/command.js"}
"aliases": ["alias command": "equivalent command & arguments"]
"settings": {"command": "settings"}
```
### Aliases
The aliases array contains commands (the keys) that act as normal commands like ";roll," but instead execute their value. For example, ```"help": "commands"``` will be executed with ";help" and execute ";commands." <br>
<br>
Arguments included after the alias will also be included. For example, if the config has ```"compiling": "xkcd 303"```, ";xkcd 303" will be executed. <br>
<br>
When aliases are being called from the Discord client, additional arguments will also be executed. For example, when the config has ```"hate": "bool Do you hate "``` and ";hate me" is called, ";bool Do you hate me" will be executed.
### Settings
Some commands use settings from the settings object.
* "mangadex": [username, password] for a MangaDex account. The bot logs in persistently with these credentials. Required for searches, but optional otherwise.
* "saucenao": API Key 
### What's config-override.json?
In _gitignore_ and _index.js_, a file named "config-override.json" is referenced. This file is always loaded in place of the regular "config.json." This can be useful when using multiple configs, or hiding the bot token.