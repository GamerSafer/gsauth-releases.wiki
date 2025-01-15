# Tutorial: Requiring All Players to Verify with GamerSafer 
With GamerSafer, you can set up a streamlined and automatic “whitelisting” process for **every**  player on your server. By requiring **all**  players to verify with GamerSafer, you add an extra layer of accountability and safety. Players know they can’t just ban evade or jump on with a throwaway account, and you can rest easier knowing there aren’t bots, spammers, or known hackers sneaking in. Below is a step-by-step guide on how to: 
1. Configure your default (or global) group in LuckPerms so that **all**  players need GamerSafer verification.
2. Adjust the GamerSafer plugin’s `config.yml` so players are restricted until they verify.

> **Prerequisites**
> - A working Paper server.
> - [LuckPerms installed](https://luckperms.net/wiki/Installation).
> - [GamerSafer plugin installed](https://github.com/GamerSafer/gsauth-releases/wiki/Installation).

---


## 1. Identify or Create Your Default Group in LuckPerms 

Most servers already have a “default” group that automatically applies to every new player. If you’re unsure, you can do the following:
 
1. **In-game or via console** , check if you have a default group:

```bash
lp listgroups
```
You should see a group named `default` or something similar.
 
2. If you don’t have one, you can create a group named `default` (or any name of your choice), and then set it to be your default:

```bash
lp creategroup default
lp setdefaultgroup default
```

> [!NOTE]
> Any group you designate as “default” in LuckPerms is automatically assigned to every new player who joins.

---

## 2. Add the `gsauth.verify.required` Permission for All Players
Next, we’ll tell GamerSafer that **anyone**  in your default group (i.e., all newly joined players) must verify with GamerSafer. In-game or via console: 
1. **Grant the permission** :

```bash
lp group default permission set gsauth.verify.required true
```
Make sure you replace `default` with the actual group name if it’s different on your server.
 
2. **Verify** it worked:

```bash
lp group default info
```
Look for `gsauth.verify.required` in the group’s permission list.

> [!TIP]
> Because this permission is now on your default group, **every**  player (new or returning) will have to verify with GamerSafer.

---

## 3. Configure the `config.yml` (when-player-is-not-verified)
These settings allow you to configure the player's access level to your server before they authenticate.
Your goal is to provide a base-level experience that allows them to authenticate but does not allow the player to interact with the server
in most ways.

Open the `config.yml` (in your **GamerSafer**  plugin folder). You should see a section called `when-player-is-not-verified:` that looks something like this:

```yaml
when-player-is-not-verified:
   allow-commands: false
   command-allowlist:
   - gslink
   - gsverify
   - warp
   - rtp
   allow-chat: false
   allow-movement: true
   allow-block-place: false
   allow-block-break: false
   allow-interact: false
   allow-interact-entity: false
   allow-item-pickup-and-drop: false
   is-invincible: true
   allow-inventory-click: true
authentication-save-timer: 1
```

### Understanding These Settings 
 
- **`allow-commands: false`** 
Blocks commands for unverified players, except those in the `command-allowlist` (like `gslink` or `gsverify`).
 
- **`allow-chat: false`** 
Prevents unverified players from chatting.
 
- **`allow-movement: true`** 
Lets unverified players move around. You could set it to `false` if you want them to be frozen until verification.
 
- **`allow-block-place: false`, `allow-block-break: false`** 
Prevents building or breaking blocks until verified.
 
- **`allow-interact: false`, `allow-interact-entity: false`, `allow-item-pickup-and-drop: false`** 
Further restricts interactions to prevent griefing or item dropping/picking.
 
- **`is-invincible: true`** 
Stops unverified players from taking damage (e.g., if you want them “safe” at their current position).
 
- **`allow-inventory-click: true`** 
Lets them open and click their own inventory.
Feel free to set these to `true` or `false` based on how strict you want to be with unverified players.
### Authentication Save Timer 
 
- **`authentication-save-timer: 1`** 
Determines how many **minutes**  the player remains authenticated after logging out. If they don’t come back within this time, they’ll need to re-verify with GamerSafer.

---


## 4. Test Your Configuration 
 
1. **Restart your server**  to apply all changes:

```bash
/stop
```

Then start the server again.
 
2. **Log in as any player**  (or ask friends to do so): 
* Because they’re automatically in the `default` group (or whichever group you set), they’ll now have `gsauth.verify.required`.
* If they are **not yet authenticated** , they’ll be subject to the `when-player-is-not-verified` restrictions (no commands, no chat, etc., if set to `false`).
8 Once they **authenticate**  with the **GamerSafer**  app, the server receives a success message, and all restrictions are lifted.
---
## That’s It! 
By following these steps, you’ve **required all players**  to be verified with GamerSafer. This ensures a high level of security—no bots, spammers, or known hackers will slip through. Your server remains a safe  place for everyone to enjoy!
