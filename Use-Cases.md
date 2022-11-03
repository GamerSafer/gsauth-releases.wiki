The GSAuth plugin can be used for a number of Minecraft Server Management needs, including:

* [Staff 2FA](#staff-2fa)
* [Staff Applications](#staff-applications)
* [Automatic Whitelisting](#automatic-whitelisting)
* [Smooth Ban Appeals and Player Accountability](#easier-ban-appeals)
* [Preventing Alt Abuse](#prevent-alt-abuse-and-ban-evasion)
* [Punishments and Bans](#punishments-and-bans)

## Staff 2FA
Use GamerSafer to verify that when your staff members log in, it's actually the people you trust and not a hacker, spoofer, or bad actor.

We wrote a blog post about how to setup the GSAuth plugin for Staff 2FA over here:

- **[How to Install 2FA on Minecraft Servers with GamerSafer](https://minecraft.gamersafer.com/2021/09/02/how-to-install-2fa-on-minecraft-servers-with-gamersafer/)**

<img width="695" alt="Screen Shot 2021-12-04 at 4 13 16 AM" src="https://user-images.githubusercontent.com/73274299/199819612-512140a2-d55e-4e7b-9773-82c3e300ee98.png">

## Staff Applications

Require staff applicants to use GamerSafer before they fill out your application form, and you can get some important information about them based on their GamerSafer profile.

- Do they match your age criteria?
- Do they have a history of malicious and harmful behavior on other servers?
- Are they a real person or an alt account of someone who wants to hurt the server?

<img width="688" alt="Screen Shot 2021-12-04 at 4 14 14 AM" src="https://user-images.githubusercontent.com/73274299/199819780-11cd07f7-9a74-4ee5-82a5-95dbd902489a.png">

## Automatic Whitelisting

With GamerSafer, you can setup a streamlined and automatic whitelisting process to add an extra layer of accountability and safety on your server.

Some servers require **all** players to use GamerSafer to get access to permissions after they join. This can add a level of accountability, since players know that they can't ban evade since the server uses GamerSafer, and you know that there are no bots, spammers, known hackers, griefers, etc... who are joining your server.

## Easier Ban Appeals

GamerSafer can be excellently used as part of your ban appeal process to hold previously banned players more accountable for their behavior when they rejoin.

You can set a player who was previously banned to require authentication for a temporary time period, like 30 days, where they will need to authenticate each time they log back in. This ensures they have control of their own account, and also reminds them each time they login to follow the rules.

<img width="423" alt="Screen Shot 2021-12-04 at 4 19 29 AM" src="https://user-images.githubusercontent.com/73274299/199819898-e88703ef-e38c-4b10-9ab1-77e8a0a4e55a.png">

## Prevent Alt Abuse and Ban Evasion

If someone has been banned by a trusted GamerSafer server for cheating or hacking, you can automatically block them from joining your competitive events and trying to gain an unfair advantage over other players.

## Punishments and Bans

The GSAuth plugin comes with all the ban, mute, kick, and warn features you need to enforce your rules with consistency and efficiency.

All punishment commands include additional parameters:

- <playername> is the player that will receive the punishment
- <category> is one of the 37 predefined categories of behaviors ([list here](https://minecraft.gamersafer.com/2021/06/28/disruptive-behavior-report-categories-explained/))
- [-t] optional tag for temp mutes and bans. Formatted as "-t 7d1h" for 7 days + 1 hour
- [-c] optional tag if a child was involved in the incident, as this can help determine the severity of the offense and the outcome of a punishment appeal
- <reason> is the text description of the context of the punishment or report
