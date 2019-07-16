When Graviton is installed in a machine, it creates a directory called ".graviton" which contains Graviton's configuration , themes, recent projects log, etc.

## Structure
This is an example (having installed the Dark theme):

```
/.graviton  
│
└───/highlights
└───/plugins
|   |
|   └───/Dark
|       |   package.json
|   
└───/plugins_db
|   config.json
|   log.json
```

The path where is installed varies on every operative system:

| OS   			| Path |
| --------- | ---- |
| Windows   | C:\\Users\\username\\AppData\\Roaming\\\.graviton |
| Linux 		| /home/username/.config/.graviton |
| MacOS     | /users/username/library/applications support/.graviton |

## /highlights
This contains all the highlighting themes (Codemirror themes)

## /plugins
This stores all the installed plugins (source code & dependencies)

## /plugins_db
This stores each plugin database (in case they have created one). This provides a consistent way of saving data locally for the plugins. This can be useful in case the plugin wants to save some configuration.

## config.json
This contains an object of all Graviton preferences, as for example the selected theme.

## log.json
This is a simple array of all the recent projects