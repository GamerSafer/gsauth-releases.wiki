# Installation - Standalone Server

> 🔑 **API Keys:** Within 24 hours after you sign up for the [GSAuth for Minecraft service](https://minecraft.gamersafer.com/pricing/), you will receive an email with your new API Key and Guild ID which you'll need in order to activate the plugin. If you have not received your Key within 24 hours, please [contact us](https://gamersafer.com/contact).

**1. Install GSAuth**

![Screen-Shot-2021-09-01-at-2 45 37-AM-2106x816x0x0x2106x816x1637208012](https://user-images.githubusercontent.com/73274299/194615088-c1d764c0-6992-4847-9bf5-96095032172a.png)

After receiving your API Key and Guild ID from us within 24 hours of signup, you can download the GSAuth plugin from our **[Releases page](https://github.com/GamerSafer/gsauth-releases/releases)** and install it just as you would any other Spigot or Paper plugin. Start the server once to generate the required files that will be found in the GSAuth folder in your plugins directory.

> ℹ️ **Note:** You may see several errors or notices in your server's console when you first install the plugin, but this tutorial will clear those up. With the files now generated in your plugins directory, you can stop the server again and move to the next steps.

**2. Input your API Key and Guild ID**

![Screen-Shot-2021-09-01-at-3 02 58-AM-2106x296x0x0x2106x296x1637207992](https://user-images.githubusercontent.com/73274299/194615486-95a6120b-d58e-4c83-baf0-d25faeb1e575.png)

*An example of the keyinput.txt file where you'll paste your API Key and Guild ID*

Locate and open the **keyinput.txt** file in the GSAuth folder on your server. You will see the two following lines:

- **api-key=YOUR_API_KEY_HERE**
- **guild-id=YOUR_GUILD_ID_HERE**

Copy and paste the API Key and Guild ID you received in the email that we sent to you after you signed up for the service, as shown in the screenshot above. Replace "YOUR_API_KEY_HERE" and "YOUR_GUILD_ID_HERE" with the appropriate keys. Then save and close the file.

> ℹ️ **Note:** After you restart the server, this file will be reset as if you hadn't added your key and ID yet. That's normal. The key and ID have been encoded and stored elsewhere as an extra layer of protection. If you are ever in need of resetting your API Key, please **[contact us](https://gamersafer.com/contact)** and we'll be happy to send you a new one.

**3. Grant the Verification Permission**

Now, using your preferred permission plugin, you must grant the ``gsauth.verify`` permission to all players/groups that you would like to require authentication for.

**4. Restart Server and Use the GamerSafer App**

You are now done! With all of these settings in place you can save LuckPerms and restart the server. 

All that's left now is for your players to join your GamerSafer Guild by **scanning the QR code that appears in-game on your server** using our app. 

![Untitled](https://user-images.githubusercontent.com/73274299/194616034-f3d39edf-ae5a-4768-a896-0e77430bde5f.png)

When they scan that QR code to accept the invite, their GamerSafer profile will be linked to your server and every time they log into your server they'll receive a push notification to their phone asking them to authenticate again.

# Installation - Proxy Network

> 📢 **IMPORTANT:** Installing GamerSafer on a Velocity, Bungee, or Waterfall proxy network is very similar to installing on a single server, with a few exceptions. By following the tutorial on this page, when a player authenticates while on a network, they do not need to reauthenticate each time they move from one server to another on that same network.

[Installation - Single Server](https://github.com/GamerSafer/gsauth-releases/wiki/Installation#installation---single-standalone-server)

**1. Install GSAuth and LuckPerms Plugins ON THE PROXY**

![Screen-Shot-2021-09-01-at-2 45 37-AM-2106x816x0x0x2106x816x1637208012](https://user-images.githubusercontent.com/73274299/194616530-a12e90f7-d997-45ec-9d6d-871e48f60600.png)

After receiving your API Key and Guild ID from us within 24 hours of signup, you can download the GSAuth plugin from our **[Releases page](https://github.com/GamerSafer/gsauth-releases/releases)**, and install it just as you would any other Velocity or Waterfall plugin. Start the proxy once to generate the required files that will be found in the GSAuth folder in your plugins directory.

You can also install the LuckPerms plugin at this time if you have not already done so. **[Click here for a tutorial.](https://luckperms.net/wiki/Installation)**

> ℹ️ **Note:** You may see several errors or notices in your proxy's console when you first install the plugin, but this tutorial will clear those up. With the files now generated in your plugins directory, you can stop the proxy again and move to the next steps.

**2. Install GSAuth Plugin ON THE SERVERS**

![Untitled](https://user-images.githubusercontent.com/73274299/194616675-654e9685-6ce3-4c75-a762-b97f31a802e4.png)

With the GSAuth plugin setup on the network, you will also need to install the plugin on the server and change one line in **config.yml** so that the plugin knows to communicate with the connected Velocity, Bungee, or Waterfall proxy. Near the bottom of the file look for "**single-server:**" and set this to "false". Then save the file and restart each server the plugin is installed on.

**3. Back on the Proxy - Input your API Key and Guild ID**

![Screen-Shot-2021-09-01-at-3 02 58-AM-2106x296x0x0x2106x296x1637207992](https://user-images.githubusercontent.com/73274299/194616638-9affb925-d540-46ca-b830-8d9e6e695317.png)

*An example of the keyinput.txt file where you'll paste your API Key and Guild ID*

Locate and open the **keyinput.txt** file in the GSAuth folder on your proxy. You will see the two following lines:

- **api-key=YOUR_API_KEY_HERE**
- **guild-id=YOUR_GUILD_ID_HERE**

Copy and paste the API Key and Guild ID you received in the email that we sent to you after you signed up for the service, as shown in the screenshot above. Replace "YOUR_API_KEY_HERE" and "YOUR_GUILD_ID_HERE" with the appropriate keys. Then save and close the file.

> ℹ️ **Note:** After you restart the proxy, this file will be reset as if you hadn't added your key and ID yet. That's normal. The key and ID have been encoded and stored elsewhere as an extra layer of protection. If you are ever in need of resetting your API Key, please **[contact us](https://gamersafer.com/contact)** and we'll be happy to send you a new one.

**4. Grant the Verification Permissions**

![Screen-Shot-2021-09-02-at-2 54 52-AM-1284x742x0x0x1284x742x1637207883](https://user-images.githubusercontent.com/73274299/194617014-c5489570-3fa9-4d6d-94c6-447d1d93efd6.png)

Now, using your preferred permission plugin, you must grant the ``gsauth.verify`` permission to all players/groups that you would like to require authentication for.

> 📢 **Note:** You will want to make sure that this permission is synchronized between the proxy and servers for each player.

**5. Restart Network and Use the GamerSafer App**

You are now done! With all of these settings in place you can save LuckPerms and restart the proxy. 

All that's left now is for your players to join your GamerSafer Guild by **scanning the QR code that appears in-game on your network** using our app. 

![Untitled](https://user-images.githubusercontent.com/73274299/194616034-f3d39edf-ae5a-4768-a896-0e77430bde5f.png)

When they scan that QR code to accept the invite, their GamerSafer profile will be linked to your server and every time they log into your server they'll receive a push notification to their phone asking them to authenticate again.