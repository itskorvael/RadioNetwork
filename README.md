# RadioNetwork

A radio plugin for [Paper](https://papermc.io) (Minecraft 26.x, Java 25).

Radio terminals (lodestones) carry text and voice over named frequencies. Players listen on pocket receivers. When things turn hostile you can jam an area with a signal jammer, or use a signal scanner to listen in on encrypted frequencies and crack the password in a small puzzle. Fuel, distance, relays, weather, night and lightning all change who hears what.

## What's in it

- Radio terminals that run on fuel (redstone, glowstone dust or an ender pearl). Frequencies have owners, trusted players and optional passwords.
- Text with `/broadcast`, and voice if [Simple Voice Chat](https://modrinth.com/plugin/simple-voice-chat) is installed.
- Pocket receivers that only listen. They show signal bars, and there's an underground antenna and an earpiece.
- Signal repeaters, signal cables and radio jukeboxes (vanilla discs, plus note-block and MP3 songs players add).
- Signal jammers, signal scanners with a decoder puzzle, and encrypted frequencies.
- Decommissioned terminals, jukeboxes, repeaters and jammers. They look right and do nothing, so they work as scenery. Put a working item alone in a crafting grid to get one, or use `/radio give decommissioned_terminal` (also `_jukebox`, `_repeater`, `_jammer`).
- Local chat. Normal chat carries 32 blocks, so a radio is how you talk over a distance. `/whisper` reaches 6 blocks and people just outside can tell something was said. `/shout` reaches 64 blocks, clear up close and breaking up near the edge, with a cooldown. From beyond talking range the speaker is only "a voice".
- Weather and night effects, and lightning that knocks terminals offline and cuts cables.

Almost everything is in `config.yml`, including every recipe.

## How it works

**Terminals and fuel.** A terminal burns fuel while it works. Redstone lasts 60 seconds and reaches 250 blocks, glowstone dust lasts 120 seconds and reaches 500, and an ender pearl lasts 300 seconds with no range limit (it also crosses dimensions). The terminal's Range setting is how far it actually reaches, up to what the fuel allows.

**Frequencies.** The first player to tune to a name owns it. The owner can make it open or closed to speak on, public or encrypted, trust other players, transfer it or release it. Frequencies nobody uses get released after a while.

**Signal.** A listener hears a message at 1 to 4 bars, depending on distance, depth, weather and jamming. A weak signal drops words from text.

**Relays.** A repeater linked to a terminal with signal cables passes on everything the terminal hears, up to three relays in a row by default.

**Jammers.** A jammer linked to a terminal jams every channel within that terminal's radius (capped by `jammer.max-radius`, 150 by default), strongest in the middle. It warms up, jams, overheats and cools down. It uses the terminal's fuel while it runs, and burns out in a small blast if the terminal runs dry. The jam passes through relays, one bar weaker each time.

**Scanners.** A scanner only listens. An encrypted frequency sounds like noise until you solve the decoder puzzle, which opens when you right-click the scanner.

**Announcements.** `/radio announce` and announcement signs send a message on a channel through the nearest powered terminal on it, within `announcements.search-radius` blocks. [AutomatedTrains](https://github.com/itskorvael/AutomatedTrains) uses this for station announcements. Every sign that announces is logged and listed by `/radio signs`.

**Alerts.** Status messages share one format: a small coloured tag (Signal, Power, Access, Security, Jammer, Weather) and grey text. Only danger is red.

## Commands

| Command | What it does |
|---|---|
| `/broadcast <message>` (`/bc`) | Send a message through the terminal you're next to |
| `/whisper <message>` (`/w`) | Local chat over 6 blocks |
| `/shout <message>` | Local chat over 64 blocks |
| `/radio info`, `members`, `list`, `claim` | See and claim frequencies |
| `/radio mode <open\|closed>`, `access <public\|encrypted>` | Who may speak and who may join |
| `/radio trust`, `untrust`, `transfer`, `release` | Manage a frequency you own |
| `/radio jammer list` | What the jammer next to you is jamming |
| `/radio song ...` | Your note-block and MP3 songs |
| `/radio locate`, `signs`, `give`, `announce` | Admin tools |

Passwords are set from the terminal's Frequency menu, never typed into a command.

## Permissions

| Permission | Default | Allows |
|---|---|---|
| `radionetwork.use` | everyone | Radios, `/broadcast`, `/whisper`, `/shout` |
| `radionetwork.songs.add` | everyone | Adding songs from a link |
| `radionetwork.admin` | op | Configuring any terminal and managing any frequency |
| `radionetwork.locate` | op | `/radio locate` and `/radio signs` |
| `radionetwork.announce` | op | `/radio announce` |
| `radionetwork.give` | op | `/radio give` |
| `radionetwork.localchat.global` | op | Ordinary chat reaches everyone |
| `radionetwork.localchat.spy` | op | Hear all chat, whispers and shouts |

## Installing

Put the jar in your server's `plugins/` folder and restart. When you update, new settings aren't added to an existing `config.yml`, so copy them across from the new default config. Without Simple Voice Chat, text works but voice and MP3 songs don't.

## Building

You need Java 25. The default build targets Minecraft 26.2.

```bash
./gradlew build
```

The jar ends up in `build/libs/`. For Minecraft 26.1.2:

```bash
./gradlew build -PmcVersion=26.1.2 -PpaperApi=26.1.2.build.74-stable -PapiVersion=26.1
```

## Tests

`tests/run-probes.sh` builds the plugin for 26.1.2 and runs it on a scratch Paper server with a probe plugin that checks about 290 things. It needs a Paper 26.1.2 server folder to copy and Java 25. See [tests/README.md](tests/README.md) for what is and isn't covered. The probe drives the plugin's classes without players, so anything that needs a real client still has to be tried in game.

## Licence

All rights reserved. RadioNetwork is free to use: you can download it and run it on your own server, including one that takes donations. You can't redistribute it, publish modified versions or sell it. See [LICENSE](LICENSE) for the full terms.
