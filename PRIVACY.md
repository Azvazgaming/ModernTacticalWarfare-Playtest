# Privacy policy of On My Lead

Last updated: 31 December 2026

On My Lead has no accounts, no ads and no tracking of players. If you play online, a small service we run receives your IP address and player name to connect you with the other player. Otherwise the game and its launcher don't send personal information to us. This policy explains what stays on your computer and which other companies are involved. "We" means Azvaz, the maker of the game.

## What stays on your computer

- **Your progress**, in `%USERPROFILE%\AppData\LocalLow\Azvaz\On My Lead`, with a backup copy.
- **Maps you make or download**, in the `Maps` folder next to your progress. A map you make contains your player name. If you share the map, others can see that name and pass it on.
- **Replays** of your last 20 battles against the computer, in the `Replays` folder next to your progress. An update of the game removes them. The replay of an online battle is not saved: it is gone when the next battle starts or the game closes.
- **Videos you make from replays**, in `Videos\On My Lead`. They stay until you delete them.
- **Log files** in the same folder as your progress. They describe your hardware and any errors, and help to find problems.
- **Your settings**, such as sound, graphics, mouse speed and your player name for online battles, in the Windows registry under `HKEY_CURRENT_USER\Software\Azvaz\On My Lead`. Unity, the engine the game is made with, also keeps random ID numbers there.
- **The game and its launcher**, in the folder you chose, and the launcher's fonts in `%LOCALAPPDATA%\OnMyLeadLauncher`.
- **If you played before the game was called On My Lead**, copies of your progress, maps and settings also stay in the old places, `%USERPROFILE%\AppData\LocalLow\DefaultCompany\ModernTacticalWarfare` and `HKEY_CURRENT_USER\Software\DefaultCompany\ModernTacticalWarfare`. The game no longer uses them, and you can delete them.

We can't see any of this. The launcher reads your progress file only to pick the color of the faction you played last.

## Online multiplayer

This part applies to versions of the game with online battles, and only when you choose Host game or Join game.

**The invite service.** Invite codes come from a small service that we run at Cloudflare. It brings two players together, and the battle itself doesn't pass through it. It receives your IP address, as every online service does, and the invite code. It also passes these on to the other player:

- the player name you typed, or "Commander" if you didn't choose one;
- the version of the game, and random numbers for this session;
- the network addresses of your computer, both on the internet and in your own network, so the two computers can find each other.

The service stores only the invite code, the time it was made and a random key for each player's seat. It doesn't store names, network addresses or anything about the battle. The stored data is deleted when both players leave, or otherwise within about 26 hours. Cloudflare's backups may hold it for up to 30 days more. Cloudflare may also keep technical logs of connections, which can include your IP address and the invite code. We may be able to see those logs for up to 7 days.

**Finding your address.** The game asks a Cloudflare server (stun.cloudflare.com) which address your computer has on the internet. That server sees your IP address.

**The other player.** The two computers connect directly, so each one gets the other's IP address. An IP address can show roughly where someone lives and who their internet provider is. Anyone who joins with your code can get yours, so share codes only with people you trust. The computers also send each other what the battle needs: faction, combat level, equipment, squads, and what you do in the battle. This traffic is protected against changes, but it is not encrypted. If the host picks a map made by a player and the friend says yes to the download, the host's computer sends that map directly to the friend. It includes the map's name, a small picture and its maker's player name. We don't receive or store it. When an online battle is over, the host's computer sends a recording of it directly to the friend, so both can watch the replay. It shows what both sides did in the battle, and it can contain a player name and the map that was played. We don't receive or store it. Videos made from a replay stay on the computer of the player who made them, unless that player shares them. The game doesn't send your Windows user name, your folders or any other files.

What Cloudflare does with information is covered by [Cloudflare's privacy policy](https://www.cloudflare.com/privacypolicy/).

## Discord

This part applies to versions of the game with Discord status. If the Discord app is running on your computer while you play, the game gives it a status to show on your profile:

- the name and picture of the game;
- where you are in it, such as the main menu, the staging tent, or the mission and map;
- the factions, and whether you are planning, won or lost;
- when that part started, so Discord can show a clock.

Who sees this depends on your Discord settings. To stop it, turn off activity sharing in Discord. The game never asks you to sign in to Discord. When the two connect, Discord's answer can contain your Discord name and ID. The game doesn't use, save or send them. What Discord does with your status is covered by [Discord's privacy policy](https://discord.com/privacy).

## Downloads and updates

The launcher gets the game from GitHub. While it is open, it asks GitHub for the newest version every few minutes. As with any website, GitHub sees your IP address and the name of the program that asks. We see only how often each file was downloaded, not by whom. GitHub's own rules are in its [privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## Notes you send us

**Send notes** in the launcher sends nothing by itself. It copies your text, the game version, your graphics card, processor, memory and Windows version, and shows you those details first. You decide whether to paste it to us and where.

If you send us a note or a message, we use it to improve the game and to answer you. We don't sell it or give it to advertisers. We keep it as long as it is useful for the game, or until you ask us to delete it. The app or email service you send it with has its own privacy policy.

## Unity

The game is made with Unity. Unity's analytics, crash reports and ads are turned off in the game's settings.

## Your choices

You can ask what we have about you, and ask us to correct or delete it, with the contacts below. This can only be what you sent us yourself, such as a note, or the short-lived data of the invite service described above.

To delete what is on your computer, remove the folder of the game, its shortcuts, and the folders and registry entry named above.

## Children

We don't knowingly collect personal information from children. If a child has sent us some, write to us and we will delete it.

## Changes

If the game starts to handle information in another way, we will update this page before that version comes out. The date at the top shows the last change.

## Contact

- Email: onmyleadofficial@gmail.com
- GitHub: [write an issue](https://github.com/Azvazgaming/OnMyLead-Playtest/issues). Everybody can read what you write there, so use email for anything personal.
