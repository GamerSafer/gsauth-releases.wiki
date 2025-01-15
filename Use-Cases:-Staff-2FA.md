# Tutorial: Staff 2FA

Below is a step-by-step guide in **Markdown** on how to:
1. Create or identify a staff group in LuckPerms.
2. Add the `gsauth.verify.required` permission to that group.
3. Configure the GamerSafer plugin’s `config.yml` to restrict staff until they authenticate.

> **Prerequisites**
> - A working Paper server.
> - [LuckPerms installed](https://luckperms.net/wiki/Installation).
> - [GamerSafer plugin installed](https://github.com/GamerSafer/gsauth-releases/wiki/Installation).

---

## 1. Create or Identify Your Staff Group

If you already have a staff group (for example, `staff`) set up, you can skip to [Step 2](#2-add-the-gsauthverifyrequired-permission). Otherwise, here’s how to create one:

1. **In-game or via console**, run:
```bash
lp creategroup staff
```

This creates a group named staff.

2. **Assign players to the staff group:**

```bash
lp user <username> parent set staff
```

Replace <username> with your staff member’s exact in-game name.

## 2. Add the gsauth.verify.required Permission
1. **In-game or via console**, run:
```bash
lp group staff permission set gsauth.verify.required true
```


2. **Verify it worked**:
```bash
lp group staff info
```

Look for gsauth.verify.required in the group’s permission list.

> [!TIP]
> Any user in the staff group will now be required to authenticate using GamerSafer when they join.

## 3. Configure the config.yml (when-player-is-not-verified)

Open the config.yml in your GamerSafer plugin folder. You should see something like:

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

Set each to true or false based on how strict you want to be with unverified staff members.

Once the user scans and authenticates via the GamerSafer app, these restrictions are automatically lifted for them.

Set `authentication-save-timer` to configure the number of minutes you want a staff member to remain authenticated with
GamerSafer services AFTER they have logged out of the server. If they do not log in within this time, they'll need to authenticate with GamerSafer the next time they log in.

## 4. Test Your Configuration
1.	**Restart your server to apply all changes:**
```bash
/stop
```


2.	**Log in as a staff member (or have them log in):**
* If not yet authenticated, the staff member should be restricted by the `when-player-is-not-verified` settings (no chat, no commands, etc. if set to false).
* Once they authenticate with the GamerSafer app, the restrictions should lift immediately.

## 5. Further Customization
* Configure the `messages.yml` [file](https://github.com/GamerSafer/gsauth-releases/wiki/Files#messagesyml) to further configure the messages sent to staff members by the plugin. 
* Multiple staff ranks: If you have different staff roles (e.g., moderator, admin), each can have `gsauth.verify.required` for any of those roles to have 2FA be required.
* Keep GamerSafer updated: Remind your staff to keep the GamerSafer app updated!

**That’s It!**

By following these steps, you’ve locked down your staff group behind GamerSafer’s 2FA. This prevents unauthorized logins, helping keep your server community safe from bad actors.

