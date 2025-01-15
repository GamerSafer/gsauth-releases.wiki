# Tutorial: Advanced Alt Prevention using GSBans

With **GSBans**, you can automatically block GamerSafer accouns from joining your server.  block players who’ve been banned by other **trusted**  GamerSafer servers from joining your own competitive events or server—saving you from headaches and unfair gameplay. Below is a quick-start guide on how to set up GSbans so you can instantly deny access to known cheaters, hackers, or ban evaders.

> **Prerequisites**
> - A working Paper server.
> - [GamerSafer plugin installed](https://github.com/GamerSafer/gsauth-releases/wiki/Installation).
---


## 1. Download & Install GSbans 
 
1. **Head to the GSbans Releases**  page:
[https://github.com/GamerSafer/gsbans-releases/wiki/Installation](https://github.com/GamerSafer/gsbans-releases/wiki/Installation)
 
2. **Download**  the latest `.jar` file from the releases.
 
3. **Place**  the `.jar` in your server’s `plugins` folder.
 
4. **Start or restart your server**  to generate GSbans configuration files.

> **Tip:**  Make sure your server is running the same (or compatible) version of Java required by GSbans.

---


## 2. Configure GSbans 
After your server has started once, you’ll see a new `GSbans` folder inside `plugins/`. Inside, you’ll find configuration files such as `config.yml`. 
1. **Open `config.yml`**  in a text editor.
 
2. Look for settings related to: 
  - **Trusted Servers** : You can specify which GamerSafer servers you trust. Bans from these servers will be enforced on your server.
 
  - **Ban Expiration Policy** : Decide if you want to honor permanent bans only, or also timed bans.
 
  - **Messages** : Customize the kick/ban message for players who are blocked via GSbans.

Example snippet you might find:


```yaml
trusted-servers:
  - "some-trusted-server-id"
  - "another-trusted-server-id"

# If a ban from a trusted server is found:
auto-ban: true
auto-kick-message: "You have been banned from a trusted GamerSafer server."
```
*Thought about GSbans tutorial for 7 seconds
# Tutorial: Auto-Block Known Cheaters Using GSbans 
With **GSbans** , you can automatically block players who’ve been banned by other **trusted**  GamerSafer servers from joining your own competitive events or server—saving you from headaches and unfair gameplay. Below is a quick-start guide on how to set up GSbans so you can instantly deny access to known cheaters, hackers, or ban evaders.
> A **Paper**  (or Spigot-based) Minecraft server.**GamerSafer Auth**  installed (recommended).[LuckPerms installed](https://luckperms.net/wiki/Installation)  (if you’re using permissions).[GSbans plugin downloaded](https://github.com/GamerSafer/gsbans-releases/wiki/Installation) .

---


## 1. Download & Install GSbans 
 
1. **Head to the GSbans Releases**  page:
[https://github.com/GamerSafer/gsbans-releases/wiki/Installation](https://github.com/GamerSafer/gsbans-releases/wiki/Installation)
 
2. **Download**  the latest `.jar` file from the releases.
 
3. **Place**  the `.jar` in your server’s `plugins` folder.
 
4. **Start or restart your server**  to generate GSbans configuration files.

> **Tip:**  Make sure your server is running the same (or compatible) version of Java required by GSbans.

---


## 2. Configure GSbans 
After your server has started once, you’ll see a new `GSbans` folder inside `plugins/`. Inside, you’ll find configuration files such as `config.yml`. 
1. **Open `config.yml`**  in a text editor.
 
2. Look for settings related to: 
  - **Trusted Servers** : You can specify which GamerSafer servers you trust. Bans from these servers will be enforced on your server.
 
  - **Ban Expiration Policy** : Decide if you want to honor permanent bans only, or also timed bans.
 
  - **Messages** : Customize the kick/ban message for players who are blocked via GSbans.

Example snippet you might find:


```yaml
trusted-servers:
  - "some-trusted-server-id"
  - "another-trusted-server-id"

# If a ban from a trusted server is found:
auto-ban: true
auto-kick-message: "You have been banned from a trusted GamerSafer server."
```
Replace `some-trusted-server-id` with the actual IDs you obtain from your partner/trusted servers.*
> **Note:**  If you need the IDs of your trusted servers, coordinate with the server owners or the GamerSafer team.

---


## 3. Enforce Bans for Competitive Play 
Because GSbans integrates with your server at login, any player with a known ban from one of your trusted servers will be **automatically blocked**  or kicked upon joining. This is especially useful for: 
- **Competitive minigames**  or tournaments.
 
- **Whitelist**  or invite-only events.
 
- **General server**  admission if you want a cheat-free environment.

### Optional: Using LuckPerms to Manage Permissions 
If you want specific staff roles to bypass or manage GSbans behavior, you can set up permissions in **LuckPerms** . For example:

```csharp
lp group admin permission set gsbans.override true
```
*(Fictional permission: adapt based on actual GSbans documentation.)*

---


## 4. Test Your Setup 
 
1. **Restart or reload the server**  to ensure GSbans and any config changes are applied.
 
2. **Attempt to join**  with an account that’s known to be banned on a trusted server: 
  - You should see a **kick**  message or be unable to log in.
 
3. **Confirm**  normal players who are not banned on trusted servers can still join freely.

> **Tip:**  If you have a test environment or a friend with a known ban record from a partnered server, you can use them to test the auto-block in a controlled way.

---


## 5. Further Customization 
 
- **Messages** : Customize the ban/kick messages in the GSbans configuration to provide more detail or instructions for appeal.
 
- **Integration with GamerSafer Auth** : If you already use the [GamerSafer Auth plugin](https://github.com/GamerSafer/gsauth-releases/wiki/Installation) , GSbans will complement it seamlessly. You can have a fully verified playerbase **and**  trust-based bans.
 
- **Ban Appeals** : Decide if you want to redirect blocked players to your Discord or website if they believe the ban is a mistake.


---


## That’s It! 
By setting up **GSbans**  and trusting certain GamerSafer servers’ ban lists, you’ll automatically **block known cheaters**  and keep your community fair and fun. No more dealing with endless ban evaders or sneaky hackers—GSbans does the heavy lifting so you can focus on running a great server!