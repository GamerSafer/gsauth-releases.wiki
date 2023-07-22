## Need help?
* **[Join our Support Discord](https://discord.gg/rwybDrg)**
* **[Contact Us](mailto:support@gamersafer.com)**
* **[Submit an Issue/Bug Report](https://github.com/GamerSafer/gsauth-releases/issues)**

## Dependencies

- Java 16 or newer
- Paper 1.19.4+
- Velocity 1.19.4+
- Bungeecord 1.19.4+
- _Optional:_ MySQL / MariaDB
- _Optional:_ PlaceholderAPI for placeholders.

## Commands

| Command                                                                                       | Description                                                             |
|-----------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|
| /gslink                                                                                       | Link a minecraft account to GamerSafer, or require them to authenticate |
| /gsunlink                                                                                     | Unlinks the player's GamerSafer account if linked                       |
| /gsreload                                                                             | Reloads the plugin configuration                                        |

## Permissions

| Permission          | Description                                                                                                         |
|---------------------|---------------------------------------------------------------------------------------------------------------------|
| gsauth.reload       | Access to /gsreload                                                                                                 |
| gsauth.link         | Access to /gslink                                                                                                   |
| gsauth.link.other   | Allow to target other players with /gslink                                                                          |
| gsauth.verify       | If a player has this permission they will be required to authenticate/link their account when joining their server. |

## Configuration


## Frequently Asked Questions

**If I run a proxy network, do I need to install the GSAuth plugin on every server?**

Not necessarily. The GSAuth plugin installed on your proxy will communicate with other installs of the GSAuth plugin and LuckPerms if you use a single LuckPerms database for all of your servers to run off of.

When you install GSAuth on your network, you have three options:

- Install the plugin on your Proxy and on every server on that network
- Install the plugin on your Proxy and on the Hub servers on that network
- Install the plugin in standalone mode on every individual server on the network

The second option is commonly chosen since many networks have just a few Hub servers that all players are forced onto. If players have to authenticate before they can warp to another server on the network, then the network can be protected with minimal plugin installs and configurations.

Make sure to set `single-server: false` in config.yml if you are installing the plugin on the proxy.

**Will GSAuth work on a reverse proxy?**

A reverse-proxy setup should work fine.

**What information is sent over the API calls?**

- Unique QR code payload with Guild ID attached so the GS app can invite the player to join
- Success of player authentication and guild acceptance with the app
- UUID during the guild invite process so we can match the generated QR code with the player
- A response if the player has been authenticated/linked
- guildMemberId of the player (generated after the guild invite is accepted - we don't send the actual username, but instead a unique ID specific to your Guild, so even if someone was able to see the list of guildMemberIds on your server they wouldn't know the GamerSafer profile it's connected to)
- Our confidence level on whether they are a minor, teen, or adult - for example, if they say they are a minor but our AI believes they are not a minor. We do not send the actual age or other contact or personal data
- In the future we'll send player gaming preferences that they can optionally set in our app which your server can use to tailor features and content for them