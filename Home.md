## Need help?
* **[Join our Support Discord](https://discord.gg/rwybDrg)**
* **[Contact Us](mailto:support@gamersafer.com)**
* **[Submit an Issue/Bug Report](https://github.com/GamerSafer/gsauth-releases/issues)**

## Dependencies

- Java 16 or newer
- Paper 1.18.2+
- Velocity 1.18.2+
- Bungeecord 1.18.2+
- LuckPerms
- MySQL / MariaDB
- A open port to communicate with our API
- _Optional:_ ProtocolLib for onboarding room holograms.
- _Optional:_ PlaceholderAPI for placeholders.
- _Optional:_ Multiverse-Core to manage the onboarding room.

## Commands

| Command                                                                                       | Description                                                 |
|-----------------------------------------------------------------------------------------------|-------------------------------------------------------------|
| /gsban (/ban)                                                                                 | Ban a player                                                |
| /gsbanip (/banip, /ipban, /gsipban)                                                           | Ban a player based on their IP                              |
| /gsbanlist (/banlist, /blist)                                                                 | Display the ban history of a player                         |
| /gscheck                                                                                      | Display the ALTs of a player                                |
| /gsdisable                                                                                    | Disable authentication checks                               |
| /gsenable                                                                                     | Enable authentication checks                                |
| /gsimport                                                                                     | Import punishments from another plugin (e.g.LiteBans)       |
| /gskick (/kick)                                                                               | Kick a player from the server                               |
| /gskicklist (/kicklist, /klist)                                                               | Display the kick history of a player                        |
| /gslink                                                                                       | Link the minecraft account to GamerSafer                    |
| /gsmute (/mute)                                                                               | Mute a player                                               |
| /gsmutelist (/mutelist, /mlist)                                                               | Display the mute history of a player                        |
| /gspreporthistory (/preporthistory, /playerhistory, /phistory, /phist, /preportlist, /prlist) | Display the punishment history of a player                  |
| /gsreload                                                                                     | Reload the configuration files                              |
| /gsreporthistory (/reporthistory, /history, /hist, /reportlist, /rlist)                       | Display the punishment history of a player                  |
| /gsroom                                                                                       | Teleport a player to the onboarding room                    |
| /gstempban (/tempban)                                                                         | Ban a player for a limited amount of time                   |
| /gstempbanip (/tempbanip, /iptempban, /gsiptempban)                                           | Ban a player for a limited amount of time based on their IP |
| /gstempmute (/tempmute)                                                                       | Mute a player for a limited amount of time                  |
| /gsunban (/unban)                                                                             | Unban a player                                              |
| /gsunbanip (/unbanip)                                                                         | Unban a player including IP based bans                      |
| /gsunmute (/unmute)                                                                           | Unmute a player                                             |
| /gsverify                                                                                     | Manually start the login process                            |
| /gswarn (/warn)                                                                               | Warn a player                                               |
| /gswarnlist (/warnlist, /wlist)                                                               | Display the warn history of a player                        |

## Permissions

| Permission                 | Description                                                                                                                                                                                 |
|----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| gsauth.ban.list            | Access to /gsbanlist                                                                                                                                                                        |
| gsauth.ban.permanent       | Access to /gsban                                                                                                                                                                            |
| gsauth.ban.temporary       | Access to /gstempban                                                                                                                                                                        |
| gsauth.banip.permanent     | Access to /gsbanip                                                                                                                                                                          |
| gsauth.banip.temporary     | Access to /gstempbanip                                                                                                                                                                      |
| gsauth.check               | Access to /gscheck                                                                                                                                                                          |
| gsauth.check.age           | Display age group and age confidence in /gscheck                                                                                                                                            |
| gsauth.check.gsalts        | Display ALTs by guild member ID in /gscheck                                                                                                                                                 |
| gsauth.check.ipalts        | Display ALTs by IP address in /gscheck                                                                                                                                                      |
| gsauth.kick                | Access to /gskick                                                                                                                                                                           |
| gsauth.kick.list           | Access to /gskicklist                                                                                                                                                                       |
| gsauth.link                | Access to /gslink                                                                                                                                                                           |
| gsauth.link.other          | Allow to target other players with /gslink                                                                                                                                                  |
| gsauth.message.reminder    | Remind to authenticate with GamerSafer through a message                                                                                                                                    |
| gsauth.message.success     | Notify via message when they successfully authenticate with GamerSafer                                                                                                                      |
| gsauth.message.punishments | Notify via message when a player is punished                                                                                                                                                |
| gsauth.mute.list           | Access to /gsmutelist                                                                                                                                                                       |
| gsauth.mute.permanent      | Access to /gsmute                                                                                                                                                                           |
| gsauth.mute.temporary      | Access to /gstempmute                                                                                                                                                                       |
| gsauth.reload              | Access to /gsreload                                                                                                                                                                         |
| gsauth.report.history      | Access to /gsreporthistory                                                                                                                                                                  |
| gsauth.report.phistory     | Access to /gspreporthistory                                                                                                                                                                 |
| gsauth.room                | Access to /gsroom                                                                                                                                                                           |
| gsauth.room.other          | Allow to target other players wiht /gsroom                                                                                                                                                  |
| gsauth.unban               | Access to /gsunban                                                                                                                                                                          |
| gsauth.unbanip             | Access to /gsunbanip                                                                                                                                                                        |
| gsauth.unmute              | Access to /gsunmute                                                                                                                                                                         |
| gsauth.verifyplayer        | Access to /gsverify                                                                                                                                                                         |
| gsauth.warn                | Access to /gswarn                                                                                                                                                                           |
| gsauth.warn.list           | Access to /gswarnlist                                                                                                                                                                       |
| gsauth.age.chat.bypass     | Bypass the age group chat restrictions specified in player-preferences.yml                                                                                                                  |
| gamersafer.required.GROUP  | If a player has this permission they will be added to GROUP and all other groups are removed until the player successfully authenticates. A player can have multiple permissions like this. |

## Configuration

**Onboarding Room**

When configuring book pages for the onboarding room's lectern stand, you may use `<br>` in your page string to represent
a new line.

Throughout the onboarding configuration, you will encounter location strings. Location strings are in the format
of `X;Y;Z`, where `X`, `Y`, and `Z` are the desired coordinates. These may be integers (i.e. `1`) or decimal numbers (
i.e. `2.25`).

## Frequently Asked Questions

**If I run a proxy network, do I need to install the GSAuth plugin on every server?**

Not necessarily. The GSAuth plugin installed on your proxy will communicate with other installs of the GSAuth plugin and LuckPerms if you use a single LuckPerms database for all of your servers to run off of.

When you install GSAuth on your network, you have three options:

- Install the plugin on your Proxy and on every server on that network
- Install the plugin on your Proxy and on the Hub servers on that network
- Install the plugin in standalone mode on every individual server on the network

The second option is commonly chosen since many networks have just a few Hub servers that all players are forced onto. If players have to authenticate before they can warp to another server on the network, then the network can be protected with minimal plugin installs and configurations.

Make sure to set `single-server: false` in config.yml if you are installing the plugin on the proxy.

**Will GamerSafer work on a reverse proxy?**

As long as the webhooks are generated properly, the configured port in config.yml is open to communicate with the GamerSafer API, and all other software requirements are met, a reverse-proxy setup should work fine.

**What information is sent over the API calls?**

- Unique QR code payload with Guild ID attached so the GS app can invite the player to join
- Success of player authentication and guild acceptance with the app
- UUID during the guild invite process so we can match the generated QR code with the player
- guildMemberId of the player (generated after the guild invite is accepted - we don't send the actual username, but instead a unique ID specific to your Guild, so even if someone was able to see the list of guildMemberIds on your server they wouldn't know the GamerSafer profile it's connected to)
- Our confidence level on whether they are a minor, teen, or adult - for example, if they say they are a minor but our AI believes they are not a minor. We do not send the actual age or other contact or personal data
- In the future we'll send player gaming preferences that they can optionally set in our app which your server can use to tailor features and content for them
- If you use our ban and punishment commands there would be additional info sent so we can prevent players using alts to ban evade