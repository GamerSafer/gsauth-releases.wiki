There are several files you can use to modify your GSAuth plugin settings:

- [config.yml](#configyml)
- [keyinput.txt](#keyinputtxt)
- [Language Files](#language-files)

## Configuration

### Backend vs Local
GSAuth is split into a ``backend`` vs ``local`` configuration section in ``config.yml``/``lang.yml``.
Some options may appear in both configurations, which are located in the root section.

#### Backend Server
Backend servers are servers that handle the major communication and authentication logic in the network. For multi-server networks, this will be considered the proxy. Single servers, however, will be considered standalone servers (``single-server: true``).

Backend servers store player data in a database, and **must** have keys put into ``keyinput.txt``.

#### Local Server
Local servers are "child" servers of a proxy (``single-server: false``). These servers are responsible for forwarding authentication modals to the player and do not do any authentication logic locally.

These servers require no database or keys, as local servers do not contact the GamerSafer API.

## lang.yml
*Note: Some sections may not be present depending on your server configuration.*

GamerSafer comes with a localization feature for translating many lines of text found throughout the plugin.
```yml
local:
   logs:
      player-deoping: Deoping player {player}
      plugin-loaded-with-proxy: GSAuth Plugin loaded in server network / proxy mode.
backend:
   commands:
      no-permission: <red>You are not permitted to use this command!
      console-only: <red>This command must be run from console!
      not-online: <red>Player {player} is not online!
      player-not-found: <red>Could not find a player by that name!
      already-linked: Already linked
      linking-started: Account linking process started
      not-linked: Player {player} has not linked their account to the server
      internal-error: An internal error occurred
      platform-invalid: These commands can only be run in-game or via the proxy console.
      reloading-frontend: Reloading frontend proxy servers, note however a player
         must be online!
   logs:
      send-gs-data: Sending GS data of {player} to server '{server}'
      send-gs-required-data: Sending GS required data of {player} to server '{server}'
      open-verification-book: Sending open verification book on {player} to server
         '{server}'
      close-verification-book: Sending close verification book on {player} to server
         '{server}'
      open-scan-menu: Sending open scan menu on {player} to server '{server}'
      close-scan-menu: Sending close scan menu book on {player} to server '{server}'
      player-joined-first-time: Player {player} has joined for the first time.
      player-verification-stage: Player {player}'s has requested authentication through
         {stage}
      player-link-successful: Player {player} has successfully linked their account
         to the server
      player-link-failed: Player {player} has failed to link their account to the
         server
      player-link-error: Error while handling invite for player {player}!
      player-unlinked-successful: Player {player}'s account was successfully unlinked
         from the server
      player-auth-successful: Player {player} has successfully authenticated with
         GamerSafer account
      player-auth-failed: Player {player} failed to authenticate with GamerSafer account
      player-auth-error: Error while handling verify for player {player}!
      db-type-not-implemented: 'Failed to establish a connection with the database:
         Database type {type} not fully implemented!'
      db-failed-to-connect: Failed to establish a connection with the database. Did
         you set it up in the config.yml?
      db-failed-fixup: Failed to fixup old database layout
      db-failed-migration: Error while executing migration {migration}
      db-executing-migration: Executing migration {migration}
      key-manager-load-failed: 'KeyManager: Failed to load keys: {exception}'
      key-manager-importing: 'KeyManager: Importing keys'
      key-manager-import-failed: 'KeyManager: Failed to import keys: {exception}'
      key-manager-loading-keys: 'KeyManager: Loading keys'
      plugin-loaded-standalone: GSAuth Plugin loaded in single server / standalone
         mode.
      missing-api-key-or-guild-id: GSAuth Plugin is installed and using local data
         but NOT active with the service! Please put your API Key AND Guild ID in
         keyinput.txt and restart the server.
      api-connection-successful: Connection to API successful
   snip-playername: player name
plugin-prefix: '[GSAuth] '
logs:
   plugin-init-failed: Failed to initialize Plugin! Look for problems above.
   reloaded: Reloaded!
   shutdown: Shutting down...
```

## config.yml
*Note: Some sections may not be present depending on your server configuration.*

GSAuth supports MiniMessage formatting for messages to players. Learn more about how to use this at [https://docs.adventure.kyori.net/minimessage#the-components](https://docs.adventure.kyori.net/minimessage#the-components)

```yaml
local:
   # Configuration in this section mostly includes the GUIs that appear when authenticating.
   authentication-flow:
      authentication-book:
         has-exit-button: true
         description: Welcome! Please authenticate with the notification sent to your
            phone.
         verify-button: <blue><bold>  Click to Confirm
         loading-title: <gray><bold>      Loading...
         failed-title: <red><bold> Failed! Try again.
      invite-menu:
         has-exit-option: true
         exit-option-description: <!italic><white>Click Swap Hands to close this inventory.
         menu-title: Scan QR then click Emerald
         bossbar-title: <!italic><gray>Hover over the book
         book-name: <!italic><white><bold>Info Book
         book-lore:
         - <!italic><white>Authenticate using the GamerSafer App
         - ''
         - <!italic><white>Scan the QR code on the right
         - <!italic><white>Click the emerald block when completed!
         confirm-name: <!italic><white><bold>Confirm Authentication
         confirm-lore:
         - <!italic><white>Click to confirm your authentication
         has-bossbar: true
   # Players that are required to authenticate will be allowed to do the following
   # if configured.
   verification-state-permissions:
      # Note: Chat is only enforced local side, so ensure that proxy plugins do not interact with chat. This is to prevent
      # issues with chat signing.
      allow-chat: false
      # Note: If the player's camera stutters a lot, it is likely because they spawned in the air and are falling before being teleported back to where they were.
      allow-movement: true
      allow-block-place: false
      allow-block-break: false
      # Allows or denies all interaction with entities, doors, buttons, etc... before authenticating.
      allow-interact: false
      allow-interact-entity: false
      allow-item-pickup-and-drop: false
      # Allows or denies the player taking damage from other players, mobs, or events before authenticating. 
      is-invincible: true
      allow-inventory-click: true
   single-server: true
   auto-deop: true
backend:
   # How many minutes after leaving should authentication be required again?
   authentication-save-timer: 1
   database:
      type: SqlLite
      database: gsauth
      mysql-configuration:
         address: localhost:3306
         user: mysqluser
         password: mysqlpass
# This will show all messages from the GSAuth plugin in your console. 
# When getting support, it is best to include verbose logs to the GamerSafer team 
# so they can identify where there may be problems.
verbose-logging: true
# This is in the root node due to it being shared between local and proxy servers.
# This allows you to fine tune to disable proxy/local commands.
# Changing this whitelist on a proxy will disable the command proxy-side, while disabling this command server-side (local/standalone) will
# block the command on the server.
verification-state-permissions:
   allow-commands: false
   command-whitelist:
   - gslink
   - gsverify
   - warp
   - rtp
messages:
   guildjoin-success:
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
   reauth-success:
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
   kick-unlinked-screen: |-
      <color:#d84684><b>Your GamerSafer account was unlinked from this server!<reset>

      <color:#d84684>Please rejoin to link your GS account.
   action-denied: <color:#d84684><b>You cannot do this until you authenticate with
      the GamerSafer app.
```

## keyinput.txt
**Note: This is NOT required on local servers.** (`single-server: false`)

Input your API Key and Guild ID

![Screen-Shot-2021-09-01-at-3 02 58-AM-2106x296x0x0x2106x296x1637207992](https://user-images.githubusercontent.com/73274299/199821257-52d79969-9c41-4e05-87b4-8c6b83f6fe2b.png)
*An example of the keyinput.txt file where you'll paste your API Key and Guild ID*

Locate and open the **keyinput.txt** file in the GSAuth folder on your server. You will see the two following lines:

- **api-key=YOUR_API_KEY_HERE**
- **guild-id=YOUR_GUILD_ID_HERE**

Copy and paste the API Key and Guild ID that we provided to you in your **[[Server Panel here](https://minecraft.gamersafer.com/panel/?action=keys)](https://minecraft.gamersafer.com/panel/?action=keys)** as shown in the screenshot above. Replace "YOUR_API_KEY_HERE" and "YOUR_GUILD_ID_HERE" with the appropriate keys. Then save and close the file.

ℹ️ **Note:** After you restart the server, this file will be reset as if you hadn't added your key and ID yet. That's normal. The key and ID have been encoded and stored elsewhere as an extra layer of protection. If you are ever in need of resetting your API Key, please **[contact us](https://minecraft.gamersafer.com/2021/09/02/how-to-install-2fa-on-minecraft-servers-with-gamersafer/#zsvdcvrwgapcpvgfahpdpkfwtrtgvkfknvcw)** and we'll be happy to send you a new one.