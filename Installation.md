# Dependencies

## Requirements:

- Java 16 or newer
- MySQL or MariaDB
- An open port for communicating with our API
- Paper or Spigot 1.16.4 or newer
- LuckPerms
- GamerSafer app for [[iOS](https://apps.apple.com/us/app/gamersafer-your-gaming-id/id1534189320)](https://apps.apple.com/us/app/gamersafer-your-gaming-id/id1534189320) or [[Android](https://play.google.com/store/apps/details?id=com.gamersafer_app_9342&hl=en_CA&gl=US)](https://play.google.com/store/apps/details?id=com.gamersafer_app_9342&hl=en_CA&gl=US)

## Soft Dependencies (Optional):

- ProtocolLib - Used for generating holograms in the onboarding world (you can alternatively use your own hologram method)
- LiteBans - If you already use LiteBans our punishment commands will work with it. LiteBans is not required to use our built-in punishment commands.
- PlaceholderAPI - Messages and holograms support using Placeholders from other plugins

## MiniMessage Support

The GSAuth and GSBans plugins both support MiniMessage formatting for messages to players, holograms, and punishment messages. Learn more about how to use this at [https://docs.adventure.kyori.net/minimessage#the-components](https://docs.adventure.kyori.net/minimessage#the-components)

# Installation - Single Standalone Server

<aside>
🔑 **API Keys:** Within 24 hours after you sign up for the [[GamerSafer for Minecraft service](https://minecraft.gamersafer.com/sign-up-for-gamersafer/)](https://minecraft.gamersafer.com/sign-up-for-gamersafer/), you will receive an email telling you how to get your new API Key and Guild ID which you'll need in order to activate the plugin. If you have not received your Key within 24 hours, please [[contact us](https://gamersafer.com/contact)](https://gamersafer.com/contact).

</aside>

### 1. Install the GSAuth and LuckPerms Plugins

![Screen-Shot-2021-09-01-at-2.45.37-AM-2106x816x0x0x2106x816x1637208012.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/3cde8758-5714-4837-8e1e-4687f3082119/Screen-Shot-2021-09-01-at-2.45.37-AM-2106x816x0x0x2106x816x1637208012.png)

After receiving your API Key and Guild ID from us within 24 hours of signup, you can download the GSAuth plugin from your **[[Server Panel here](https://minecraft.gamersafer.com/panel/?action=downloads)](https://minecraft.gamersafer.com/panel/?action=downloads)**, and install it just as you would any other Spigot or Paper plugin. Start the server once to generate the required files that will be found in the GSAuth folder in your plugins directory.

You can also install the LuckPerms plugin at this time if you have not already done so. **[[Click here for a tutorial.](https://luckperms.net/wiki/Installation)](https://luckperms.net/wiki/Installation)**

<aside>
ℹ️ **Note:** You may see several errors or notices in your server's console when you first install the plugin, but this tutorial will clear those up. With the files now generated in your plugins directory, you can stop the server again and move to the next steps.

</aside>

### 2. Input your API Key and Guild ID

![*An example of the keyinput.txt file where you'll paste your API Key and Guild ID*](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ddcbdf40-d07d-4d45-b7dd-b92e0c954a08/Screen-Shot-2021-09-01-at-3.02.58-AM-2106x296x0x0x2106x296x1637207992.png)

*An example of the keyinput.txt file where you'll paste your API Key and Guild ID*

Locate and open the **keyinput.txt** file in the GSAuth folder on your server. You will see the two following lines:

- **api-key=YOUR_API_KEY_HERE**
- **guild-id=YOUR_GUILD_ID_HERE**

Copy and paste the API Key and Guild ID that we provided to you in your **[[Server Panel here](https://minecraft.gamersafer.com/panel/?action=keys)](https://minecraft.gamersafer.com/panel/?action=keys)** as shown in the screenshot above. Replace "YOUR_API_KEY_HERE" and "YOUR_GUILD_ID_HERE" with the appropriate keys. Then save and close the file.

<aside>
ℹ️ **Note:** After you restart the server, this file will be reset as if you hadn't added your key and ID yet. That's normal. The key and ID have been encoded and stored elsewhere as an extra layer of protection. If you are ever in need of resetting your API Key, please **[[contact us](https://minecraft.gamersafer.com/2021/09/02/how-to-install-2fa-on-minecraft-servers-with-gamersafer/#zsvdcvrwgapcpvgfahpdpkfwtrtgvkfknvcw)](https://minecraft.gamersafer.com/2021/09/02/how-to-install-2fa-on-minecraft-servers-with-gamersafer/#zsvdcvrwgapcpvgfahpdpkfwtrtgvkfknvcw)** and we'll be happy to send you a new one.

</aside>

### 3. Connect your MySQL Database

![*An example of the config.yml file where you'll add your MySQL database information*](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ecfa9a1e-3899-475d-bcc2-0100f05fd0d2/Screen-Shot-2021-09-01-at-3.16.49-AM-1454x306x0x0x1454x306x1637207960.png)

*An example of the config.yml file where you'll add your MySQL database information*

Locate and open the **config.yml** file in the GSAuth folder on your server. Near the bottom of this file, you will see the following lines:

- **connection-string: jdbc:mysql://localhost:3306/databasename**
- **user: mysqluser**
- **password: mysqlpass**

For "connection-string:", change "localhost" to the IP address where your MySQL database is located. You can replace "3306" with the port that you are using for the database. Finally, "databasename" should be replaced with the name of an **existing** database that you previously created where you want to store your GamerSafer data.

The other two lines, "user:" and "password:" are where you will type your MySQL database username and password so that the plugin can connect.

<aside>
ℹ️ **Note:** If you are using a shared host, you may need to check their website for information on how to add a MySQL database to your server. After you restart the server, the plugin will attempt to generate tables in the database you set where all player UUIDs, guildMemberIDs, and usernames will be stored. The plugin will use this database to see if a member on your server has already joined the GamerSafer guild for your server.

</aside>

### 4. Setup the Authentication Webhook Receiver on your Open Port

![*An example of the config.yml file where you'll change your authentication settings*](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7e45c1b3-4546-41b9-b2e0-47069dd43d88/Screen-Shot-2021-09-01-at-3.28.05-AM-1284x506x0x0x1284x506x1637207946.png)

*An example of the config.yml file where you'll change your authentication settings*

In the same **config.yml** file in the GSAuth folder on your server, you will find the following lines:

- **minutes-until-reauth-needed: 1**
- **url: https://example.com:8001/**

The first of those two lines, "minutes-until-reauth-needed:", allows you to set how long a player's authentication lasts before it expires. By default this is set to 1 minute, meaning that if the players log out and log back into the server in less than 1 minute, they will not need to reauthenticate with GamerSafer again. You can set this as high as you'd like, but the lower the number, the more secure.

The second line, "url:", is where you want the plugin to generate a webserver for receiving the authentications from the GamerSafer service. When a player authenticates using our app, we will send a push notification to that webserver. You can change "https:" to "http:" if you are not using TLS, and the "[example.com:8001](http://example.com:8001/)" should be changed to the IP Address and open port you want the service to us

> **Our plugin will attempt to generate this webserver for you automatically. If it is not able to do so, you will see an error in the console when you restart the server. [[Contact us](https://minecraft.gamersafer.com/2021/09/02/how-to-install-2fa-on-minecraft-servers-with-gamersafer/#zsvdcvrwgapcpvgfahpdpkfwtrtgvkfknvcw)](https://minecraft.gamersafer.com/2021/09/02/how-to-install-2fa-on-minecraft-servers-with-gamersafer/#zsvdcvrwgapcpvgfahpdpkfwtrtgvkfknvcw) if you need support.**
> 

<aside>
ℹ️ **Note:** Two additional lines for the certificate and private-key allow you to setup the TLS if you'd prefer "https:" for your webserver. If you use a shared server host, they may have information on their website, or you may need to contact their support, for opening an additional port for you to use on your service. This is very similar to what is done for Dynmap, Plan, and other plugins.

</aside>

### 5. Check the GamerSafer "Required" Settings

![*An example of the config.yml file where you'll set restrictions for non-authenticated staff members.*](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/93120e90-2079-444b-8f20-deddfe4d0adb/Screen-Shot-2021-09-02-at-2.54.52-AM-1284x742x0x0x1284x742x1637207883.png)

*An example of the config.yml file where you'll set restrictions for non-authenticated staff members.*

Once again, in the same **config.yml** file as the previous step, look for the "gamersafer-required:" and "not-authenticated:" lines. These are both used in unique ways for various Minecraft use-cases. We explain the difference between gamersafer-required and notauth in the LuckPerms page.

[[Setting Up LuckPerms Groups](https://www.notion.so/Setting-Up-LuckPerms-Groups-2c30c55e59e740aca6e774f0a98b3934)](https://www.notion.so/Setting-Up-LuckPerms-Groups-2c30c55e59e740aca6e774f0a98b3934)

<aside>
📢 **"gamersafer-required" group *replaces*** all other permissions and groups that a player is in. When they authenticate, all other perms and groups they had before are restored.

**"permissions-override" group is *added*** to all other permissions and groups that a player is in. When they authenticate, the "permissions-override" group is removed.

</aside>

> **What does "gamersafer-required" mean?**
> 

"gamersafer-required:" are the settings that will apply **only to specific players that you choose.** In Step 6 we'll learn how to select those users who will be required to authenticate, but in this Step 5 we'll define some of the restrictions that you want all gamersafer-required players to have.

Change these settings according to your desires, and when a player logs in who is required to authenticate with GamerSafer the options you enable here will be forced on their account until they authenticate. You can use this to completely stop those required users from chatting, running commands, block breaking, and more with these options. Once they authenticate with the GamerSafer app, those restrictions are lifted.

> **What does "permissions-override-group" mean?**
> 

The "not-authenticated:" section is used very differently from "gamersafer-required". To put it simply for now, **every player that logs in will automatically *be added* to this "not-authenticated > permissions-override-group"** until they authenticate. But it **does not** force the other "gamersafer-required" restrictions on them.

### **6. Setup Your gamersafer-required and notauth LuckPerms Groups**

<aside>
⚠️ **This section needs a bit more explanation than we are able to give on this page. See our other page, "Setting Up LuckPerms Groups" for all of the steps and differences between the different groups.**

</aside>

<aside>
📢 **"gamersafer-required" group *replaces*** all other permissions and groups that a player is in. When they authenticate, all other perms and groups they had before are restored.

**"permissions-override" group is *added*** to all other permissions and groups that a player is in. When they authenticate, the "permissions-override" group is removed.

</aside>

### 7. Restart Server and Use the GamerSafer App

You are now done! With all of these settings in place you can save LuckPerms and restart the server. 

All that's left now is for your players to join your GamerSafer Guild by **scanning the QR code that appears in-game on your server** using our app. 

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d66a0e3f-cfa9-4a14-8932-d63d6f8ae835/Untitled.png)

When they scan that QR code to accept the invite, their GamerSafer profile will be linked to your server and every time they log into your server they'll receive a push notification to their phone asking them to authenticate again.

# Installation - Proxy Network

<aside>
📢 **IMPORTANT:** Installing GamerSafer on a Velocity, Bungee, or Waterfall proxy network is very similar to installing on a single server, with a few exceptions. By following the tutorial on this page, when a player authenticates while on a network, they do not need to reauthenticate each time they move from one server to another on that same network.

</aside>

[[Installation - Single Server](https://www.notion.so/Installation-Single-Server-9f38bd9fa5824c008cd9cdda50ee001a)](https://www.notion.so/Installation-Single-Server-9f38bd9fa5824c008cd9cdda50ee001a)

### 1. Install GSAuth and LuckPerms Plugins ON THE PROXY

![Screen-Shot-2021-09-01-at-2.45.37-AM-2106x816x0x0x2106x816x1637208012.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/3cde8758-5714-4837-8e1e-4687f3082119/Screen-Shot-2021-09-01-at-2.45.37-AM-2106x816x0x0x2106x816x1637208012.png)

After receiving your API Key and Guild ID from us within 24 hours of signup, you can download the GSAuth plugin from your **[[Server Panel here](https://minecraft.gamersafer.com/panel/?action=downloads)](https://minecraft.gamersafer.com/panel/?action=downloads)**, and install it just as you would any other Velocity or Waterfall plugin. Start the proxy once to generate the required files that will be found in the GSAuth folder in your plugins directory.

You can also install the LuckPerms plugin at this time if you have not already done so. **[[Click here for a tutorial.](https://luckperms.net/wiki/Installation)](https://luckperms.net/wiki/Installation)**

<aside>
ℹ️ **Note:** You may see several errors or notices in your proxy's console when you first install the plugin, but this tutorial will clear those up. With the files now generated in your plugins directory, you can stop the proxy again and move to the next steps.

</aside>

### 2. Install GSAuth Plugin ON THE SERVERS

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/793755fa-4008-4da2-87e3-d116356d41b5/Untitled.png)

With the GSAuth plugin setup on the network, you will also need to install the plugin on the server and change one line in **config.yml** so that the plugin knows to communicate with the connected Velocity, Bungee, or Waterfall proxy. Near the bottom of the file look for "**single-server:**" and set this to "false". Then save the file and restart each server the plugin is installed on.

### 3. Back on the Proxy - Input your API Key and Guild ID

![*An example of the keyinput.txt file where you'll paste your API Key and Guild ID*](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ddcbdf40-d07d-4d45-b7dd-b92e0c954a08/Screen-Shot-2021-09-01-at-3.02.58-AM-2106x296x0x0x2106x296x1637207992.png)

*An example of the keyinput.txt file where you'll paste your API Key and Guild ID*

Locate and open the **keyinput.txt** file in the GSAuth folder on your proxy. You will see the two following lines:

- **api-key=YOUR_API_KEY_HERE**
- **guild-id=YOUR_GUILD_ID_HERE**

Copy and paste the API Key and Guild ID that we provided to you in your **[[Server Panel here](https://minecraft.gamersafer.com/panel/?action=keys)](https://minecraft.gamersafer.com/panel/?action=keys)** as shown in the screenshot above. Replace "YOUR_API_KEY_HERE" and "YOUR_GUILD_ID_HERE" with the appropriate keys. Then save and close the file.

<aside>
ℹ️ **Note:** After you restart the proxy, this file will be reset as if you hadn't added your key and ID yet. That's normal. The key and ID have been encoded and stored elsewhere as an extra layer of protection. If you are ever in need of resetting your API Key, please **[[contact us](https://minecraft.gamersafer.com/2021/09/02/how-to-install-2fa-on-minecraft-servers-with-gamersafer/#zsvdcvrwgapcpvgfahpdpkfwtrtgvkfknvcw)](https://minecraft.gamersafer.com/2021/09/02/how-to-install-2fa-on-minecraft-servers-with-gamersafer/#zsvdcvrwgapcpvgfahpdpkfwtrtgvkfknvcw)** and we'll be happy to send you a new one.

</aside>

### 4. Connect your MySQL Database

![*An example of the config.yml file where you'll add your MySQL database information*](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ecfa9a1e-3899-475d-bcc2-0100f05fd0d2/Screen-Shot-2021-09-01-at-3.16.49-AM-1454x306x0x0x1454x306x1637207960.png)

*An example of the config.yml file where you'll add your MySQL database information*

Locate and open the **config.yml** file in the GSAuth folder on your proxy. Near the bottom of this file, you will see the following lines:

- **connection-string: jdbc:mysql://localhost:3306/databasename**
- **user: mysqluser**
- **password: mysqlpass**

For "connection-string:", change "localhost" to the IP address where your MySQL database is located. You can replace "3306" with the port that you are using for the database. Finally, "databasename" should be replaced with the name of an **existing** database that you previously created where you want to store your GamerSafer data.

The other two lines, "user:" and "password:" are where you will type your MySQL database username and password so that the plugin can connect.

<aside>
ℹ️ **Note:** If you are using a shared host, you may need to check their website for information on how to add a MySQL database to your server. After you restart the proxy, the plugin will attempt to generate tables in the database you set where all player UUIDs, guildMemberIDs, and usernames will be stored. The plugin will use this database to see if a member on your server has already joined the GamerSafer guild for your network.

</aside>

### 5. Setup the Authentication Webhook Receiver on your Open Port

![*An example of the config.yml file where you'll change your authentication settings*](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7e45c1b3-4546-41b9-b2e0-47069dd43d88/Screen-Shot-2021-09-01-at-3.28.05-AM-1284x506x0x0x1284x506x1637207946.png)

*An example of the config.yml file where you'll change your authentication settings*

In the same **config.yml** file in the GSAuth folder on your server, you will find the following lines:

- **minutes-until-reauth-needed: 1**
- **url: https://example.com:8001/**

The first of those two lines, "minutes-until-reauth-needed:", allows you to set how long a player's authentication lasts before it expires. By default this is set to 1 minute, meaning that if the players log out and log back into the network in less than 1 minute, they will not need to reauthenticate with GamerSafer again. You can set this as high as you'd like, but the lower the number, the more secure.

The second line, "url:", is where you want the plugin to generate a webserver for receiving the authentications from the GamerSafer service. When a player authenticates using our app, we will send a push notification to that webserver. You can change "https:" to "http:" if you are not using TLS, and the "[example.com:8001](http://example.com:8001/)" should be changed to the IP Address and open port you want the service to us

> **Our plugin will attempt to generate this webserver for you automatically. If it is not able to do so, you will see an error in the console when you restart the server. [[Contact us](https://minecraft.gamersafer.com/2021/09/02/how-to-install-2fa-on-minecraft-servers-with-gamersafer/#zsvdcvrwgapcpvgfahpdpkfwtrtgvkfknvcw)](https://minecraft.gamersafer.com/2021/09/02/how-to-install-2fa-on-minecraft-servers-with-gamersafer/#zsvdcvrwgapcpvgfahpdpkfwtrtgvkfknvcw) if you need support.**
> 

<aside>
ℹ️ **Note:** Two additional lines for the certificate and private-key allow you to setup the TLS if you'd prefer "https:" for your webserver. If you use a shared server host, they may have information on their website, or you may need to contact their support, for opening an additional port for you to use on your service. This is very similar to what is done for Dynmap, Plan, and other plugins.

</aside>

### 6. Check the GamerSafer "Required" Settings

![*An example of the config.yml file where you'll set restrictions for non-authenticated staff members.*](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/93120e90-2079-444b-8f20-deddfe4d0adb/Screen-Shot-2021-09-02-at-2.54.52-AM-1284x742x0x0x1284x742x1637207883.png)

*An example of the config.yml file where you'll set restrictions for non-authenticated staff members.*

Once again, in the same **config.yml** file as the previous step, look for the "gamersafer-required:" and "not-authenticated:" lines. These are both used in unique ways for various Minecraft use-cases. We explain the difference between gamersafer-required and notauth in the LuckPerms page.

[[Setting Up LuckPerms Groups](https://www.notion.so/Setting-Up-LuckPerms-Groups-2c30c55e59e740aca6e774f0a98b3934)](https://www.notion.so/Setting-Up-LuckPerms-Groups-2c30c55e59e740aca6e774f0a98b3934)

<aside>
📢 **"gamersafer-required" group *replaces*** all other permissions and groups that a player is in. When they authenticate, all other perms and groups they had before are restored.

**"permissions-override" group is *added*** to all other permissions and groups that a player is in. When they authenticate, the "not-authenticated" group is removed.

</aside>

> **What does "gamersafer-required" mean?**
> 

"gamersafer-required:" are the settings that will apply **only to specific players that you choose.** In Step 7 we'll learn how to select those users who will be required to authenticate, but in this Step 6 we'll define some of the restrictions that you want all gamersafer-required players to have.

Change these settings according to your desires, and when a player logs in who is required to authenticate with GamerSafer the options you enable here will be forced on their account until they authenticate. You can use this to completely stop those required users from chatting, running commands, block breaking, and more with these options. Once they authenticate with the GamerSafer app, those restrictions are lifted.

> **What does "permissions-override-group" mean?**
> 

The "not-authenticated:" section is used very differently from "gamersafer-required". To put it simply for now, **every player that logs in will automatically *be added* to this "not-authenticated > permissions-override-group"** until they authenticate. But it **does not** force the other "gamersafer-required" restrictions on them.

### 7**. Setup Your gamersafer-required and notauth LuckPerms Groups**

<aside>
⚠️ **This section needs a bit more explanation than we are able to give on this page. See our other page, "Setting Up LuckPerms Groups" for all of the steps and differences between the different groups.**

</aside>

<aside>
📢 **"gamersafer-required" group *replaces*** all other permissions and groups that a player is in. When they authenticate, all other perms and groups they had before are restored.

**"permissions-override" group is *added*** to all other permissions and groups that a player is in. When they authenticate, the "not-authenticated" group is removed.

</aside>

### 8. Restart Network and Use the GamerSafer App

You are now done! With all of these settings in place you can save LuckPerms and restart the proxy. 

All that's left now is for your players to join your GamerSafer Guild by **scanning the QR code that appears in-game on your network** using our app. 

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d66a0e3f-cfa9-4a14-8932-d63d6f8ae835/Untitled.png)

When they scan that QR code to accept the invite, their GamerSafer profile will be linked to your server and every time they log into your server they'll receive a push notification to their phone asking them to authenticate again.