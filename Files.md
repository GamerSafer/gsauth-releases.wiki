There are several files you can use to modify your GSAuth plugin settings:

- [config.yml](#configyml)
- [messages.yml](#messagesyml)
- [onboarding.yml](#onboardingyml)
- [keyinput.txt](#keyinputtxt)
- [Language Files](#language-files)

## config.yml

The config.yml file is fairly similar across both single-server installs and proxy networks, but the differences can have significant impact on the experience. Make sure to review the sections specific for the type of install you are running.

If you see a line in your proxy's config.yml file, assume that it functions the same as described under the "Single Server" section on this page.

```yaml
verbose-logging: true
verbose-logging-hide-reminders: false
gamersafer-required:
   gs-required-allow-chat: false
   gs-required-allow-commands: false
   gs-required-allow-movement: true
   gs-required-allow-blockbreak: false
   gs-required-allow-blockplace: false
   gs-required-allow-interact: false
   gs-required-allow-interact-entity: false
   gs-required-allow-item-pickup-and-drop: false
   gs-required-allow-invincible: true
   gs-required-allow-inventory-click: true
not-authenticated:
   permissions-override-group: groupname
authentication:
   minutes-until-reauth-needed: 1
   webhook:
      url: http://example.com:8001/
      certificate: /etc/ssl/cert.pem
      private-key: /etc/ssl/priv.pem
enable-command-aliases: true
db:
   type: MySQL
   address: localhost:3306
   database: database_name
   user: mysqluser
   password: mysqlpass
language: en-US
ip-based-punishments: false
blocked-commands-on-mute:
- tell
- t
- reply
- r
- msg
- mail
- cmi reply
- cmi msg
- cmi mail send
block-books-signs-on-mute: true
single-server: true
deop-on-logout: true
onboarding-room: false
force-onboarding-all-players: false
force-player-look-up: true
```

 verbose-logging: true

This will show all messages from the GSAuth plugin in your console. When getting support, it is best to include verbose logs to the GamerSafer team so they can identify where there may be problems.

 verbose-logging-hide-reminders: true

You can reduce the amount of messages the GSAuth plugin sends to console and only see the most important verbose messages by setting this to "true", which will hide all of the reminder messages that are sent to players by the plugin if they haven't yet authenticated.

 messages:

 first-join, rejoin, reminder, and success

There are four different types of messages that can be setup using the same message structure outlined below. You can change the messaging for each player depending on the event or activity that triggers the message.

 Message Structure

```yaml
   reminder:
      actionbar-enabled: false
      actionbar-message: ''
      bossbar-enabled: false
      bossbar-message: ''
      bossbar-color: PURPLE
      bossbar-style: SOLID
      chat-enabled: false
      chat-message: <color:#dedaff>Give the player the <color:#9a91e5>gsauth.message.reminder
         <color:#dedaff>permission to send this message in chat on repeat with the
         timer-delay below!
      title-enabled: false
      title-message: ''
      subtitle-message: ''
      commands-enabled: false
      commands: []
      timer-delay: 300
```

 gamersafer-required:

Any player with any "gamersafer.required.GROUPNAME" permission in LuckPerms will have the following settings forced on them until they authenticate with the GamerSafer app.

 gs-required-allow-chat: true

When set to false, players that are required to authenticate with GamerSafer will not be able to send chat messages to the server until they authenticate with the app.

 gs-required-allow-commands: false

Allows or denies the ability for gsrequired players to run commands until they authenticate with the app.

ℹ️ When editing this option on a single server, this does not apply to the proxy-level commands like "/server {servername}". Use a combination of the proxy-level GSAuth plugin config and LuckPerms contexts to disable proxy-level commands.

 gs-required-allow-movement: true

Allows or prohibits the player from moving outside of the single block space that they spawn in on when they join the server. They can still move their head around.

🎥 If the player's camera stutters a lot, it is likely because they spawned in the air and are falling before being teleported back to where they were.

 gs-required-allow-blockbreak: false

Allows or denies all block breaking before authenticating.

 gs-required-allow-blockplace: false

Allows or denies all block placing before authenticating.

 gs-required-allow-interact: false

Allows or denies all interaction with entities, doors, buttons, etc... before authenticating.

 gs-required-allow-item-pickup-and-drop: false

Allows or denies picking up or dropping items before authenticating.

 gs-required-allow-invincible: true

Allows or denies the player taking damage from other players, mobs, or events before authenticating. This is to prevent players from being killed while in the process of authenticating or joining the server's Guild.

 not-authenticated:

 permissions-override-group: noauth

The name of the LuckPerms group that is ***added*** to all players when they join the server. Once a player authenticates, this group is removed from the player. Give this group a higher weight than the other groups so that the permissions you set there override all others.

**For example,** if your default player group with a weight of 1 has "fly.permission" set to "true", but "noauth" group with a weight of 1000 has "fly.permission" set to "false", players will not be able to fly until they authenticate because "noauth" takes weighted priority over default.

⚠️ If this group does not exist in LuckPerms, the GSAuth plugin will not be activated.

 authentication:

 minutes-until-reauth-needed: 1

Can be any positive integer or 0

 webhook:

```yaml
url: http://localhost:8001/
certificate: /etc/ssl/cert.pem
private-key: /etc/ssl/priv.pem
```

 enable-command-aliases: false

 db:

```yaml
db:
   type: MySQL
   address: localhost:3306
   database: database_name
   user: mysqluser
   password: mysqlpass
```

 single-server: true

 deop-on-logout: true

 onboarding-room: false

 force-onboarding-all-players: false

 language: en-US

GSAuth includes the ability to select the language translation you want for many of the messages through the plugin. You can learn more about the options that are available, and even submit your own translation to another language, below on this page.

## messages.yml

The messages.yml file includes all messages shown to the player relating to authentications and punishments. You can change the format and colors of these messages with MiniMessage and PlaceholderAPI support.

The authentication-related messages (first-join, rejoin, reminder, and success) also include a section called `commands:` where you can include commands that are executed on each event.

 MiniMessage Support

The GSAuth and GSBans plugins both support MiniMessage formatting for messages to players, holograms, and punishment messages. Learn more about how to use this at [https://docs.adventure.kyori.net/minimessage#the-components](https://docs.adventure.kyori.net/minimessage#the-components)

```yaml
messages:
   first-join:
      actionbar-enabled: true
      actionbar-message: <color:#9a91e5>Search for GamerSafer in your phone app store.
      bossbar-enabled: false
      bossbar-message: ''
      bossbar-color: PURPLE
      bossbar-style: SOLID
      chat-enabled: true
      chat-message: <color:#dedaff>Welcome! Use <click:open_url:'https://gamersafer.app/'><color:#9a91e5><bold><underlined>GamerSafer</click><reset>
         <color:#dedaff>(<-link) to join our guild!
      title-enabled: false
      title-message: ''
      subtitle-message: ''
      commands-enabled: false
      commands: []
   rejoin:
      actionbar-enabled: false
      actionbar-message: <color:#9a91e5>Search for GamerSafer in your phone's app
         store.
      bossbar-enabled: true
      bossbar-message: <aqua>Authenticate with GamerSafer
      bossbar-color: PURPLE
      bossbar-style: SOLID
      bossbar-time: 20
      chat-enabled: true
      chat-message: <color:#dedaff>Welcome back! Check the <click:open_url:'https://gamersafer.app/'><color:#9a91e5><bold><underlined>GamerSafer
         app</click><reset> <color:#dedaff>to authenticate.
      title-enabled: false
      title-message: ''
      subtitle-message: ''
      commands-enabled: false
      commands: []
   rejoin-guild:
      actionbar-enabled: false
      actionbar-message: <color:#9a91e5>Search for GamerSafer in your phone's app
         store.
      bossbar-enabled: true
      bossbar-message: <aqua>Authenticate with GamerSafer
      bossbar-color: PURPLE
      bossbar-style: SOLID
      bossbar-time: 20
      chat-enabled: true
      chat-message: <color:#dedaff>Welcome back! Check the <click:open_url:'https://gamersafer.app/'><color:#9a91e5><bold><underlined>GamerSafer
         app</click><reset> <color:#dedaff>to authenticate.
      title-enabled: false
      title-message: ''
      subtitle-message: ''
      commands-enabled: false
      commands: []
   reminder:
      actionbar-enabled: false
      actionbar-message: ''
      bossbar-enabled: false
      bossbar-message: ''
      bossbar-color: PURPLE
      bossbar-style: SOLID
      chat-enabled: false
      chat-message: <color:#dedaff>Give the player the <color:#9a91e5>gsauth.message.reminder
         <color:#dedaff>permission to send this message in chat on repeat with the
         timer-delay below!
      title-enabled: false
      title-message: ''
      subtitle-message: ''
      commands-enabled: false
      commands: []
      timer-delay: 300
   reminder-guild:
      actionbar-enabled: false
      actionbar-message: ''
      bossbar-enabled: false
      bossbar-message: ''
      bossbar-color: PURPLE
      bossbar-style: SOLID
      chat-enabled: false
      chat-message: <color:#dedaff>Give the player the <color:#9a91e5>gsauth.message.reminder
         <color:#dedaff>permission to send this message in chat on repeat with the
         timer-delay below!
      title-enabled: false
      title-message: ''
      subtitle-message: ''
      commands-enabled: false
      commands: []
      timer-delay: 300
   success:
      actionbar-enabled: false
      actionbar-message: ''
      bossbar-enabled: false
      bossbar-message: ''
      bossbar-color: PURPLE
      bossbar-style: SOLID
      chat-enabled: true
      chat-message: <color:#dedaff>Success! You have authenticated and now have all
         your permissions.
      title-enabled: true
      title-message: <color:#dedaff>Success!
      subtitle-message: <color:#9a91e5>Enjoy the server.
      title-time: 10
      commands-enabled: false
      commands: []
   success-guild:
      actionbar-enabled: false
      actionbar-message: ''
      bossbar-enabled: false
      bossbar-message: ''
      bossbar-color: PURPLE
      bossbar-style: SOLID
      chat-enabled: true
      chat-message: <color:#dedaff>Success! You have authenticated and now have all
         your permissions.
      title-enabled: true
      title-message: <color:#dedaff>Success!
      subtitle-message: <color:#9a91e5>Enjoy the server.
      title-time: 10
      commands-enabled: false
      commands: []
   on-warning: <color:#d84684><b>YOU HAVE BEEN WARNED!</b><color:#dedaff>
   on-mute: |-
      <color:#d84684>----------------------

      <color:#d84684><b>YOU HAVE BEEN MUTED!</b>
      <color:#9a91e5>For: <color:#dedaff>{category} - {reason}
      <color:#9a91e5>Duration: <color:#dedaff>{until}

      <color:#d84684>----------------------
   on-unmute: <color:#9a91e5><b>You have been unmuted.</b>
   ban-screen:
      permanent: |-
         <color:#d84684>You are banned from this server!

         <color:#9a91e5>Banned on: <color:#dedaff>{date}
         <color:#9a91e5>Banned by: <color:#dedaff>{staff}
         <color:#9a91e5>Reason: <color:#dedaff>{category} - {reason}

         <color:#d84684>You are permanently banned

         <color:#dedaff>Please contact us if you have any questions.
   tempban-screen:
      temporary: |-
         <color:#d84684><b>You are banned from this server!<reset>

         <color:#9a91e5>Banned on: <color:#dedaff>{date}
         <color:#9a91e5>Banned by: <color:#dedaff>{staff}
         <color:#9a91e5>Reason: <color:#dedaff>{category} - {reason}

         <color:#d84684>You are banned until: <color:#dedaff>{until}

         <color:#dedaff>Please contact us if you have any questions.
   kick-screen: |-
      <color:#d84684><b>You have been kicked from this server!<reset>

      <color:#9a91e5>Kicked by: <color:#dedaff>{staff}
      <color:#9a91e5>Reason: <color:#dedaff>{category} - {reason}

      <color:#d84684>Future rule-breaking may result in stronger punishments.
   kick-unlinked-screen: |-
      <color:#d84684><b>Your GamerSafer account was unlinked from this server!<reset>

      <color:#d84684>Please rejoin to link your GS account.
   kick-1191plus-onchat-screen: <color:#d84684><b>You are muted!<reset>
```

 first-join, rejoin, reminder, and success

There are four different types of messages that can be setup using the same message structure outlined below. You can change the messaging for each player depending on the event or activity that triggers the message.

 Message Structure

```yaml
   reminder:
      actionbar-enabled: false
      actionbar-message: ''
      bossbar-enabled: false
      bossbar-message: ''
      bossbar-color: PURPLE
      bossbar-style: SOLID
      chat-enabled: false
      chat-message: <color:#dedaff>Give the player the <color:#9a91e5>gsauth.message.reminder
         <color:#dedaff>permission to send this message in chat on repeat with the
         timer-delay below!
      title-enabled: false
      title-message: ''
      subtitle-message: ''
      commands-enabled: false
      commands: []
      timer-delay: 300
```

## onboarding.yml

ℹ️ "onboarding-room" in the config.yml file must be set to "true" to use this feature.

The GSAuth plugin includes a pre-built onboarding world which you can use to get up and running quickly. Thanks to **[TeamVisionary](https://minecraft.gamersafer.com/2021/06/24/welcoming-teamvisionary-to-the-gamersafer-mission/)** for their excellent work creating this island.

You can change this world to any other that you'd like in **config.yml**

Use the command "**/gsroom reload**" to reload the lectern and holograms without server restart.

![tv build.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/989b9ed2-033b-4346-ac71-bb6e1d450bed/tv_build.png)

Throughout the onboarding configuration, you will encounter location strings. Location strings are in the format of `X;Y;Z`, where `X`, `Y`, and `Z` are the desired coordinates. These may be integers (i.e. `1`) or decimal numbers (i.e. `2.25`).

 MiniMessage Support

The GSAuth and GSBans plugins both support MiniMessage formatting for messages to players, holograms, and punishment messages. Learn more about how to use this at [https://docs.adventure.kyori.net/minimessage#the-components](https://docs.adventure.kyori.net/minimessage#the-components)

```yaml
# GamerSafer Onboarding Configuration
player-spawn:
  world-name: gamersafer-room
  location: 0.5;51.0;-0.5;-180.0;-8.0
holograms:
  holo6:
    location: -3.51;50.63;25.13
    lines:
      - '&bOnce you create your profile'
      - '&bin the app, type &f&l&n/gsroom&r &band'
      - '&bscan the QR code with the app!'
      - ''
      - '&bHINT: The QR code will be right above your head.'
  holo5:
    location: -24.11;49.4;30.15
    lines:
      - '&5GamerSafer &buses selfies to make'
      - '&bsure no one is &npretending to be you.'
      - '&a'
      - '&bThis is the &f&lbest method&r &bfor securing'
      - '&byour account and our server.'
  holo4:
    location: -42.18;49.73;18.99
    lines:
      - '&b1. Search &5"GamerSafer" &bin the'
      - '&bAndroid or iOS app stores.'
      - '&a'
      - '&b2. Follow the instructions in the app.'
      - '&a'
      - '&6&lThis is &n&lNOT&r &6&lthe same as your'
      - '&6&lMinecraft account.'
  holo3:
    location: -40.73;48.61;6.66
    lines:
      - '&bYour staff permissions are &flocked'
      - '&buntil you use the &5GamerSafer &bapp to'
      - '&blog into the server.'
  holo2:
    location: -31.43;51.11;-10.0
    lines:
      - '&bBy using &5GamerSafer&b, we can'
      - '&bmake sure no one has &fhacked'
      - '&byour account to harm'
      - '&bthe server or players.'
  holo1:
    location: -14.64;50.25;-12.5
    lines:
      - '&5GamerSafer &bis modern account management'
      - '&bfor gamers. It''s easy to use, super secure, and'
      - '&brespects the creativity and privacy'
      - '&bof our community members.'
      - '&a'
      - '&f&lIt''s Minecraft 2FA with advanced tech!'
  more_info:
    location: -9.5;51.16;-4.81
    lines:
      - '&bMore Info'
  intro:
    location: 0.43;52;-4.56
    lines:
      - '&bOn our server, we value &fsafety'
      - '&band &fsecurity&b. That''s why we use the'
      - '&5GamerSafer App &bfor staff.'
      - '&a'
      - '&bThis island will teach you how'
      - '&bto get started.'
  start:
    location: -5.29;51.5;-0.45
    lines:
      - '&bRead the messages around the island'
      - '&bto setup your &5GamerSafer &baccount.'
lectern:
  location: -9.5;52.0;-4.5
  facing-direction: SOUTH
  lectern-pages:
    - "Make sure you read the holograms around this island to get started with GamerSafer!<br><br><br>Search for the free app in the iOS or Android app stores."
    - "Learn more at <click:open_url:https://gamersafer.app/>gamersafer.app<br><click:open_url:'https://gamersafer.app/'><underlined>(click me)</click>"
```

 player-spawn

```yaml
player-spawn:
world-name: gamersafer-room
location: 0.5;51.0;-0.5;-180.0;-8.0
```

 holograms

⚠️ You must install ProtocolLib in order to use our built-in holograms feature for the onboarding world.

Below are two examples of holograms that will generate in the onboarding world. You can add as many as you would like and change the names for your own organizational purposes. For example, you could change "holo6" to "welcomeholo"

Holograms also support PlaceholdeAPI

```yaml
holograms:
  holo6:
    location: -3.51;50.63;25.13
    lines:
      - '&bOnce you create your profile'
      - '&bin the app, type &f&l&n/gsroom&r &band'
      - '&bscan the QR code with the app!'
      - ''
      - '&bHINT: The QR code will be right above your head.'
  holo5:
    location: -24.11;49.4;30.15
    lines:
      - '&5GamerSafer &buses selfies to make'
      - '&bsure no one is &npretending to be you.'
      - '&a'
      - '&bThis is the &f&lbest method&r &bfor securing'
      - '&byour account and our server.'
```

 lectern

When configuring book pages for the onboarding room's lectern stand, you may use `<br>` in your page string to represent a new line.

```yaml
lectern:
  location: -9.5;52.0;-4.5
  facing-direction: SOUTH
  lectern-pages:
    - "Make sure you read the holograms around this island to get started with GamerSafer!<br><br><br><br>Search for the free app in the iOS or Android app stores."
    - "Learn more at mc.gamersafer.com"
```
## keyinput.txt

 Input your API Key and Guild ID

![Screen-Shot-2021-09-01-at-3 02 58-AM-2106x296x0x0x2106x296x1637207992](https://user-images.githubusercontent.com/73274299/199821257-52d79969-9c41-4e05-87b4-8c6b83f6fe2b.png)
*An example of the keyinput.txt file where you'll paste your API Key and Guild ID*

Locate and open the **keyinput.txt** file in the GSAuth folder on your server. You will see the two following lines:

- **api-key=YOUR_API_KEY_HERE**
- **guild-id=YOUR_GUILD_ID_HERE**

Copy and paste the API Key and Guild ID that we provided to you in your **[[Server Panel here](https://minecraft.gamersafer.com/panel/?action=keys)](https://minecraft.gamersafer.com/panel/?action=keys)** as shown in the screenshot above. Replace "YOUR_API_KEY_HERE" and "YOUR_GUILD_ID_HERE" with the appropriate keys. Then save and close the file.

ℹ️ **Note:** After you restart the server, this file will be reset as if you hadn't added your key and ID yet. That's normal. The key and ID have been encoded and stored elsewhere as an extra layer of protection. If you are ever in need of resetting your API Key, please **[contact us](https://minecraft.gamersafer.com/2021/09/02/how-to-install-2fa-on-minecraft-servers-with-gamersafer/#zsvdcvrwgapcpvgfahpdpkfwtrtgvkfknvcw)** and we'll be happy to send you a new one.

## Language Files

GamerSafer comes with a localization feature for translating many lines of text found throughout the plugin. These languages include:

- **en-US | US English**
- **pt-BR | Brazilian Portuguese**
- **pl-PL | Polish**
- **de-DE | German**

 Changing the Language

In order to select the language you would like to use, go to the `config.yml` file and look for the `language: en-US` line. Change `en-US` to the language you’d like listed above.

 Default en-US.yml Language File

If you would like to contribute to the translations of the GSAuth plugin, use the template below and contact us to send your proposed translation for us to include.

```yaml
plugin:
   prefix: '[GSAuth] '
command:
   auth-disabled: Authentication disabled! Locally stored ban, mute, and report data
      still used!
   no-permission: <red>You are not permitted to use this command!
   permban-no-permission: <red>You are not permitted to permanently ban players! Please
      specify the duration.
   permipban-no-permission: <red>You are not permitted to permanently IP-ban players!
      Please specify the duration.
   permmute-no-permission: <red>You are not permitted to permanently mute players!
      Please specify the duration.
   ipban-no-address: <red>Unable to IP-ban {player}. The last time they joined the
      server this feature was disabled. Banning their username...
   not-in-console: <red>This command must be run from console!
   auth-enabled: Authentication enabled!
   invalid-category: <red>Invalid category!
   ip-punishments-disabled: <red>For legal reasons, this feature is disabled by default.
      Please enable it in GSBans config.yml
   no-reason: <red>No reason provided!
   player-now-banned: Player {player} is now permanently banned!
   player-now-banned-broadcast: '{player} was permanently banned by {reporter} for
      {reason}'
   player-now-tempbanned: Player {player} is now temporary banned until {until}
   player-now-tempbanned-broadcast: '{player} was temporary banned until {until} by
      {reporter} for {reason}'
   player-already-banned: <red>Player {player} is already banned!
   player-now-ipbanned: Player {player} is now permanently IP-banned!
   player-now-ipbanned-broadcast: '{player} permanently IP-banned by {reporter} for
      {reason}'
   player-now-iptempbanned: Player {player} is now temporary IP-banned until {until}
   player-now-iptempbanned-broadcast: '{player} was temporary IP-banned until {until}
      by {reporter} for {reason}'
   player-already-ipbanned: <red>Player {player} is already IP-banned!
   integration-not-found: <red>Integration '{integration}' not loaded/found!
   integration-imported: <red>{records} records imported from {integration}. Uninstall
      {integration} to prevent potential conflicts.
   kicked: Player {player} kicked!
   kicked-broadcast: '{player} was kicked by {reporter} for {reason}'
   not-online: <red>Player {player} is not online!
   player-not-found: <red>Could not find a player by that name!
   already-linked: Already linked
   linking-started: Account linking process started
   not-linked: Player {player} has not linked their account to the server
   player-now-tempmuted: Player {player} is now temporary muted until {until}
   player-now-tempmuted-broadcast: '{player} was temporary muted until {until} by
      {reporter} for {reason}'
   player-now-muted-permanently: Player {player} is now muted permanently!
   player-now-muted-permanently-broadcast: '{player} was muted permanently by {reporter}
      for {reason}'
   reloaded: Reloaded!
   reloaded-gsroom: Reloaded holograms and lectern book.
   page-number-positive: <red>The page parameter has to be a positive number!
   no-reports-server: <red>No reports found on this server!
   no-reports-player: <red>No reports found for {player}!
   no-bans-player: <red>No bans found for {player}!
   no-warns-player: <red>No warns found for {player}!
   no-kicks-player: <red>No kicks found for {player}!
   no-mutes-player: <red>No mutes found for {player}!
   player-now-unbanned: Player {player} is now unbanned!
   player-now-unbanned-broadcast: '{player} was unbanned!'
   player-not-banned: <red>Player {player} is not banned!
   player-not-banned-but-ipbanned: <red>Player {player} is IP-banned! Please use the
      /gsunbanip command
   player-now-ipunbanned: Player {player} is now IP-unbanned!
   player-now-ipunbanned-broadcast: '{player} was IP-unbanned!'
   player-not-ipbanned: <red>Player {player} is not IP-banned!
   player-not-ipbanned-but-banned: <red>Player {player} is not IP-banned, they were
      a regular ban! Please use the /gsunban command
   player-now-unmuted: Player {player} is now unmuted!
   player-now-unmuted-broadcast: '{player} was unmuted!'
   player-not-muted: <red>Player {player} is not muted!
   player-now-warned: Player {player} is now warned!
   player-now-warned-broadcast: '{player} was warned by {reporter} for {reason}'
   report-history-header: 'Server Report History: Page {page}/{pagecount}'
   report-list-header: 'Player Report List for {player}: Page {page}/{pagecount}'
   ban-list-header: 'Player Ban List for {player}: Page {page}/{pagecount}'
   warn-list-header: 'Player Warn List for {player}: Page {page}/{pagecount}'
   kick-list-header: 'Player Kick List for {player}: Page {page}/{pagecount}'
   mute-list-header: 'Player Mute List for {player}: Page {page}/{pagecount}'
   internal-error: An internal error occurred
   check-none: <red>Unable to detect any ALT for {player}
   check-no-display-perm: <red>You don't have the permission to see any ALT type.
      ({gsalts_perm} and {ipalts_perm})
   check-header-gs: '{player}''s ALTs by GS ({count} total):'
   check-header-ip: '{player}''s ALTs by IP ({count} total):'
   check-entry: '{id}. {alt_name}'
   check-entry-age: '{id}. {alt_name} | Age: {age_group} | Age confidence: {age_confidence}'
   forward-no-players: Unable to forward this command to the proxy, there must be
      at least one player online
   forward-success: Attempting to send to proxy console. See proxy logs for confirmation.
      It is HIGHLY recommended to run these commands in-game or via the proxy console.
   gsroom-sent: '{player} has been sent to the onboarding room.'
   gsroom-sent-linked: '{player} has been sent to the onboarding room. They have already
      linked their GS account.'
snip:
   player-name: player name
   category: category
   reason: reason
   integration: integration
   by: by
categories:
   botting: Botting
   bullying: Bullying
   doxing: Doxing
   excessive_blaming: Excessive Blaming
   exploiting_mechanics: Exploiting Mechanics
   extremism: Extremism
   farming: Farming
   griefing_players: Griefing Players
   griefing_server_or_staff: Griefing Server or Staff
   grooming: Grooming
   hacking: Hacking
   homophobia: Homophobia
   hostility: Hostility
   identity_theft: Identity Theft
   inappropriate_content: Inappropriate Content
   irl_trades: IRL Trades
   mobbing: Mobbing
   other: Other
   payment_dispute: Payment Dispute
   punishment_evasion: Punishment Evasion
   racism: Racism
   relentless_msg: Relentless Msg
   sabotaging: Sabotaging
   scamming: Scamming
   self-ban_request: Self-Ban Request
   self-harm_others: Self-Harm Others
   self-harm_self: Self-Harm Self
   sexism: Sexism
   sexual_misconduct: Sexual Misconduct
   smurfing: Smurfing
   spamming: Spamming
   staff_impersonation: Staff Impersonation
   staff_abusing_power: Staff Abusing Power
   stalking: Stalking
   swatting: Swatting
   swearing: Swearing
   trolling: Trolling
   violent_threat: Violent Threat
   xenophobia: Xenophobia
log:
   player:
      joined-first-time: Player {player} has joined for the first time.
      joined-know-player: Player {player} has joined, is a known player.
      joined-has-gamersafer: Player {player} has joined, has a GamerSafer account!
      joined-does-not-have-gamersafer: Player {player} does not have a connected GamerSafer
         account!
      link-successful: Player {player} has successfully linked their account to the
         server
      link-failed: Player {player} has failed to link their account to the server
      link-error: Error while handling invite for player {player}!
      unlink-successful: Player {player}'s account was successfully unlinked from
         the server
      auth-successful: Player {player} has successfully authenticated with GamerSafer
         account
      auth-failed: Player {player} failed to authenticate with GamerSafer account
      auth-error: Error while handling verify for player {player}!
      still-not-authed: Player {player} is still not authenticated. Sending Reminder
         Message if one is set in messages.yml.
      adding-required-perms: 'Removing all groups ({removed_groups}) from {player}
         and adding the required groups: {groups}'
      removing-required-perms: 'Restoring all groups ({restored_groups}) of {player}
         and removing the required groups: {groups}'
      adding-not-authed-group: Adding the not-authed group to {player}
      removing-not-authed-group: Removing the not-authed group from {player}
      deoping: Deoping player {player}
   db:
      type-not-implemented: 'Failed to establish a connection with the database: Database
         type {type} not fully implemented!'
      failed-to-connect: Failed to establish a connection with the database. Did you
         set it up in the config.yml?
      failed-fixup: Failed to fixup old database layout
      failed-migration: Error while executing migration {migration}
      executing-migration: Executing migration {migration}
      fixup: Fixing old database layout with migration {migration}
   integration:
      loaded: Loaded {integration} integration
      shutdown-failed: Error while shutting down {integration} integration
      dispatch-ban-failed: Error while dispatching ban to {integration} integration
      dispatch-unban-failed: Error while dispatching unban to {integration} integration
      dispatch-mute-failed: Error while dispatching mute to {integration} integration
      dispatch-unmute-failed: Error while dispatching unmute to {integration} integration
      dispatch-warning-failed: Error while dispatching warning to {integration} integration
      dispatch-kick-failed: Error while dispatching kick to {integration} integration
      import-bans-failed: Error while importing bans from {integration}!
      import-mutes-failed: Error while importing mutes from {integration}!
      import-warnings-failed: Error while importing warnings from {integration}!
      import-kicks-failed: Error while importing kicks from {integration}!
   permission:
      using-plugin: Using {plugin} for permissions
      no-plugin-found: Could not find a supported permissions plugin
      override-group-not-found: Cannot find permissions override group '{group}'!
         Change this in config.yml or create the group in your permissions manager.
      usergroups-file-failed: 'Error while creating the user groups file: {exception}'
      usergroups-save-failed: 'Failed to save user groups: {exception}'
      server-not-blocked: You have not blocked the `{permission}` permission for players
         required to use GamerSafer, so players can run `/server` commands
   webhook:
      error: 'Error while handling webhook: {exception}. Data {data}'
      started: Started webhook server on port {port}
      start-failed: Failed to start webhook server on port {port} {exception}
      tls-init: Initing TLS for webhook
      tls-file-failed: Failed to init TLS for webhook! The TLS certificate or private
         key cannot be accessed. Did you set it up properly in the config.yml? Also,
         ensure the certificate and file have appropriate file access permissions.
      tls-other-failed: Failed to init TLS for webhook! Did you set it up properly
         in the config.yml?
   keymanager:
      load-failed: 'KeyManager: Failed to load keys: {exception}'
      importing: 'KeyManager: Importing keys'
      import-failed: 'KeyManager: Failed to import keys: {exception}'
      loading-keys: 'KeyManager: Loading keys'
   plugin:
      init-failed: Failed to initialize Plugin! Look for problems above.
      shutdown: Shutting down...
      loaded-standalone: GSAuth Plugin loaded in single server / standalone mode.
      loaded-with-proxy: GSAuth Plugin loaded in server network / proxy mode.
   category:
      name-missing: The name of the category '{category}' is missing from the language
         file
      name-duplicate: The names of the categories '{left}' and '{right}' are equals.
         Category names must be unique! Please update your language file. Using the
         default value for '{right}'
   missing-apikey: GSAuth Plugin is installed and using local data but NOT active
      with the service! Please put your API Key AND Guild ID in keyinput.txt and restart
      the server.
   api-connection-successful: Connection to API successful
   reports-submitted: Submitted {count} reports to the API
   reports-submit-failed: Failed to submit {count} reports to the API
player-preferences:
   adult-chat-disabled: The chat feature is exclusive for youth. You verified yourself
      with an adult (18+) GamerSafer account, so chat is disabled.
   youth-chat-disabled: The chat feature is exclusive for youth. You verified yourself
      with an adult (18+) GamerSafer account, so chat is disabled.
   minor-chat-disabled: The chat feature is exclusive for youth. You verified yourself
      with an adult (18+) GamerSafer account, so chat is disabled.
```