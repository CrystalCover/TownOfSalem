# Quality of Salem v2.3.9
This mod is made for the [Steam version](https://store.steampowered.com/app/334230) on Windows.

## Installation & Updating
1. Install the latest version of [BepInEx](https://github.com/BepInEx/BepInEx/releases/latest) for 64-bit.
2. Place or replace [*QualityOfSalem.dll*](https://github.com/CrystalCover/TownOfSalem/releases/latest) within "\TownOfSalem\BepInEx\plugins"; create the folders if missing.
<br>You can also download it from [Nexus Mods](https://nexusmods.com/townofsalem/mods/1)!
4. Launch the game.

## Troubleshooting (Windows)
1. Open Windows Explorer and type "%localappdata%Low/BlankMediaGames/Town of Salem" in the address bar at the top, and press enter.
2. Find the file named *player.log* and share it with me.

## Features
All features are client-side and do not affect gameplay.

### Login
- The Remember Me checkbox is now labeled Log Me In Automatically, enabling auto-login and skipping the login scene unless the login or the mod fails, or there's a version mismatch (one-time).
- It is now possible to log in without launching the game from Steam but directly from the executable.
<br>If you have already linked your ToS and Steam accounts, they will remain linked.

### Home
- Live tiles have been removed since they were useless, making the home screen cleaner.
- Toaster notifications for party invites appear again.
- When a friend goes offline or online, you have a new friend, lose a friend, or have new friend requests, you will receive toaster notifications.
<br>These can be toggled in settings; they are enabled by default.
- The Play Solo button is now always enabled after clicking it, as long as a game mode is selected. This is done because the server sometimes prevents you from joining a lobby after the "lobby stalling fix". This only enables the button on the client side; server-side restrictions still apply.
- Double-clicking a game mode button will attempt to get you to join that game mode's lobby, much like the Play Solo button.
- Promotions will no longer pop up.
<br>This can be re-enabled in settings.

### Party, Pre-Game, End-Game Lobbies
- In non-custom lobbies, the full role list will always be available regardless of how many users are in the lobby.
- Role descriptions are now displayed on hover instead of on click.
- In custom lobbies, the limit for non-unique roles, including random roles, is removed. Faction limits remain. Some other restrictions are also removed.
- In the party and pre-game lobbies, user names are colored based on your relationship with them: gold for you, light green for best friends, light blue for friends, red for blocked users, and gray for others. This applies to both chat and the user list.
- In the end-game lobby, user names in the chat are numbered according to the player's position and colored based on the player's initial role.
- Users in the party and pre-game lobbies now have friend and block buttons. You can add or remove friends, accept or decline friend requests, block or unblock users, or privately communicate with your friends.
- In the party and pre-game lobbies, the blocked users will be automatically muted when you or they join the lobby.
<br>This can be toggled in settings; it is enabled by default.
- You will now receive chat (party, pre-game, end-game) and toaster (pre-game) notifications in lobbies regarding friends, friend requests, and blocks.
<br>These can be toggled in settings; they are enabled by default.
- In the lobbies, you can Ctrl-click someone's user name in the user list to copy it to the clipboard.
- The friends panel can now be accessed in the pre-game lobby.
- Equipped scrolls will appear at the top-right, left of the Leave Lobby button.
- The /help command will display commands available for the current scene, including new commands.

### In-Game
- Day and night headers in the chat log are now properly filtered in the Spanish language.
- As a Blackmailer, you will no longer hear your own whisper as if it came from someone else.
- During the name picking phase, players' positions will be visible as they choose names and send messages.
- Player disconnections are now visible during the name picking phase.
- Role card, role list, and graveyard panels can be automatically hidden at the start of the game.
<br>These can be toggled in settings; they are disabled by default.
- In the role list panel: Neutral Chaos is no longer visible under Any. Random Mafia now covers Mafia Deception, Mafia Killing, and Mafia Support, instead of individual Mafia roles. Random Neutral now covers Neutral Benign, Neutral Chaos, Neutral Evil, and Neutral Killing, instead of individual Neutral roles. Pestilence is now visible under Neutral Chaos. Juggernaut is now visible under Neutral Killing.
- Players' avatars now have position sprite tags above their names.
<br>This can be toggled in settings; it is enabled by default.
- Forgers now have a Forged Will button next to the Last Will button to edit the forged will at any time.
- Pressing the Escape key will no longer undo the changes on the forged will while editing it.
- During the night phase, chat messages sent by players or roles will have a colored background if the sender's role is known.
<br>This can be toggled in settings; it is enabled by default.
- The Necronomicon and the full moon notices will no longer display if the Coven (for the former), the Werewolf (for the latter), or the Juggernaut (for the latter) cannot appear in the game.
- Jail lock and blood drop animations can now be toggled in settings; they are enabled by default.
- If you end up visiting a jailed player as an Arsonist, they will no longer appear doused.
- Some in-game events now have sound effects:
<br>> Being set on fire by an Arsonist,
<br>> Being controlled (regardless of being hypnotized),
<br>> The Coven possessing the Necronomicon,
<br>> The announcement of an Amnesiac remembering,
<br>> The announcement of the Mayor revealing,
<br>> The announcement of a Guardian Angel protecting their target,
<br>> The warning of the last day before draw,
<br>> The warning of days left to find the Traitor,
<br>> Being shot by a Vigilante, Veteran, Mafioso, or Ambusher,
<br>> Being stabbed by a Serial Killer,
<br>> Stabbing an Escort, Consort, or Jailor as a Serial Killer,
<br>> Saving Last Will, Death Note, or Notepad,
<br>> Earning achievements.
<br>These can be toggled in settings; they are enabled by default.
- Death announcement messages are now also displayed in the chat box in addition to the chat log. (e.g., "He was killed by a member of the Mafia.")
- Upon role conversions, the color of the name above your avatar will be updated properly.
- All name references in the chat now have position sprite tags attached.
- Vote verdicts (guilty, innocent, and abstained) in the chat will now be sorted by voters' positions.
- Position filtering in the chat log can now select messages based on position sprite tags and whispers sent or received.
- The chat log will no longer scroll to the bottom every time you change the position filter.
- Winners in the chat will now be sorted by their positions.
- When the game ends, if the Town or lovers win, the victory music will play for everyone; if  Town opposing roles win, the defeat music will play for everyone; if others win, the victory music will play only for them.
- When the game ends, the celebration sound effect will play for the winners.
<br>This can be toggled in settings; it is enabled by default.
- House customizations can now be disabled, just like character and pet customizations.
- You can now set Death Note and Notepad templates, in addition to Last Will templates.

### General
- Friend service has been improved to be more sane.
- For some features, new checkboxes are added to the settings panel. Some of these settings can be found under the new Game tab. Game settings in the General panel have been moved to the Game panel.
- T\*v\*rn K\*\*p\*r and B\*\*tl\*gg\*r have been reverted to Escort and Consort; their role icons and all associated strings have also been reverted.
- Some string changes from the October 2024 update have been reverted.

Not everything may be listed here. Go find the others out!
