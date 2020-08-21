# Discord-Unban's config
See the default config [here](https://github.com/TheEpicBlock/Discord-Unban/blob/master/src/main/resources/config.yml)
You can reload this using `/discordSRV reload`
* [Lang.yml](#langyml)
* [Enabled channels](#enabled-channels)
* [Role](#role)
* [Unban and info command](#unban-and-info-command)
* [Show info after unban](#show-info-after-unban)
* [Require confirmation](#require-confirmation)
* [Date Format](#date-format)
* [Debug](#debug)
## Lang.yml
lang.yml is a separate config which contains most strings discordSRV sends. It can be edited to support different languages. Look [here](https://github.com/TheEpicBlock/Discord-Unban/blob/master/src/main/resources/lang.yml) for the default lang.yml. Please note that when lang.yml is updated in a new release the file isn't automatically updated. You can delete it and let Discord-Unban auto generate it again or you can manually add the new field. This will also be reloaded when using `/discordSRV reload`.
## Enabled channels
These are the channels where discord-unban listens for messages. Any messages in other channels will be ignored.
```yml
EnabledChannels:
    - '693207926692642826'
    - '707248041928949891'
```
You can also match all channels
```yml
EnabledChannels:
    - '*'
```
## Role
This is the id of the role which can use these commands. Any player who doesn't have this role can't use any of the commands.
```yml
Role: "707310286251622492"
```
## Unban and info command
These are the commands used to interact with the bot. Commands with spaces are supported.
```yml
UnbanCommand: "!unban"
InfoCommand: "!baninfo"
```
## Show info after unban
When this is enabled the bot will post a users ban info after someone tries to unban him. Useful in combination with `RequireConfirmation`. As you can then see the info before deciding to unban someone. (When used with `RequireConfirmation` the baninfo will be hidden once the unban is confirmed. Keeping the chat clean)
```yml
ShowInfoAfterUnban: false
```
## Require confirmation
This will require you to react to the message to confirm you want to unban someone. Useful in combination with `ShowInfoAfterUnban`  
This is how it will look if both `ShowInfoAfterUnban` and `RequireConfirmation` are enabled:  
[[images/Config-confirm-and-info.png|example when ShowInfoAfterUnban and RequireConfirmation are enabled]]  
```yml
RequireConfirmation: false
```
## Date Format
This is the format used for dates. [See](https://docs.oracle.com/javase/10/docs/api/java/text/SimpleDateFormat.html)
```yml
DateFormat: "HH:mm dd-MM-yyyy"
```
## Show head in info
If this is enabled. The minecraft head will be displayed alongside the ban info.  
[[images/Config-DisplayHead.png|example when showing the head with the ban info command]]  
If you want to change how the head is shown, edit `Experiment_EmbedAvatarUrl` in discordSRV's `config.yml`. Look [here](http://minotar.net/) for examples of values you can put here. For example `https://minotar.net/cube/{uuid-nodashes}/{size}` will make the head 3d. I personally really like how bust looks.
```yml
HeadInInfo: true
```
## Debug
Spams the console with logs. Most of them aren't even useful.
```yml
Debug: false
```