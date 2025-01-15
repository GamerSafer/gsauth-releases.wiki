# Tutorial: Advanced Alt Prevention with GSBans 
**GSBans**  lets you automatically block specific GamerSafer accounts from joining your server. This is particularly helpful if the same real-world user is using multiple Minecraft accounts under one GamerSafer account. Below is a quick-start guide on setting up GSBans to address alt accounts.

> **Prerequisites**
> - A working Paper server.
> - [GSAuth plugin installed](https://github.com/GamerSafer/gsauth-releases/wiki/Installation).
---


## 1. Download & Install GSBans 
 
1. Visit the [GSBans Installation page](https://github.com/GamerSafer/gsbans-releases/wiki/Installation)  for details on setting it up.
2. Ensure you have at least the **base installation**  in place.
3. Place the **GSBans**  `.jar` file into your server’s `plugins` folder.
4. Start or restart your server. GSBans should generate its configuration files automatically.


---


## 2. Verify GSAuth Integration 
Once your server is running with both **GSAuth**  and **GSBans** , confirm they’ve integrated correctly. One way is to issue a sample ban command in-game or via console that includes the `gs_id` parameter.

<img width="694" alt="Screenshot 2025-01-15 at 1 00 48 AM" src="https://github.com/user-attachments/assets/d7064f7c-3062-4cea-8178-d11170a8a8c1" />

- The **The `gs_id`**  parameter associates the punishment with the correct GamerSafer account (e.g., `Owen1212055`). 
- Any subsequent Minecraft account tied to that same `gs_id` will be automatically punished or denied access to your server.

> [!NOTE]
> Learn more about identifiers in [GSBans’ wiki documentation](https://github.com/GamerSafer/gsbans-releases/wiki#identifiers) .

---


## That’s It! 
By setting up **GSBans**  and issuing punishments against the `gs_id`  (rather than just a Minecraft username), you’ll automatically block cheaters—keeping your community both fair and fun. No more dealing with endless ban evaders: **GSBans**  handles alt prevention, so you can focus on running an awesome server!