<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo_white.png">
    <img src="assets/logo.png" alt="Decisiv" width="240">
  </picture>
</p>

<h1 align="center">Trivia Showdown</h1>

<p align="center">
  A buzz-in quiz board for video calls. One person hosts and screen-shares the board, and everyone else buzzes in from a phone or laptop.<br>
  No install, no accounts, no server to run.
</p>

<p align="center">
  <a href="https://crueber.github.io/decisiv-jeopardy/"><b>▶ Play it now: crueber.github.io/decisiv-jeopardy</b></a>
</p>

![The shared display mid-game: a 4-category board with some clues played, and the scoreboard underneath](docs/screenshots/display-board-midgame.png)

## How a game works

There are three screens, all served by the same page:

| Screen | Who sees it | What it does |
|---|---|---|
| **Host console** | The host only | Pick clues, open buzzers, judge answers, adjust scores. It shows the answers, so keep it off the call. |
| **Display window** | Everyone (screen-shared on the call) | The board, the clue, who buzzed, the answer reveal, and the scoreboard. |
| **Player screen** | Each player, on their own device | A big buzzer, the clue text, their score, and Final wagers and responses. |

<table>
  <tr>
    <td width="68%"><img src="docs/screenshots/host-answering.png" alt="Host console: Avery buzzed in, with the clue, the answer, Correct and Incorrect buttons, and the player list"></td>
    <td><img src="docs/screenshots/player-buzz.png" alt="Player phone: the clue and a big gold BUZZ button"></td>
  </tr>
  <tr>
    <td align="center"><sub>Host console: the host sees the answer and judges with <kbd>Y</kbd> / <kbd>N</kbd></sub></td>
    <td align="center"><sub>Player phone</sub></td>
  </tr>
</table>

## Quick start

**Host**

1. Open the [game page](https://crueber.github.io/decisiv-jeopardy/) and pick **Load demo board**, **New board** or **Import**.
2. Click **Host** on a board. You get a five-letter room code.
3. Click **Open display window** and share *that window* on your call. Keep the console to yourself.
4. Send players the join link (**Copy join link**), or have them type the room code.
5. When everyone shows up in the player list, click **Start game**.

**Players**

Open the join link, enter a name, and wait for the host. Tap **BUZZ** (or press <kbd>Space</kbd> on a laptop) once the host opens buzzers.

<table>
  <tr>
    <td><img src="docs/screenshots/display-lobby.png" alt="Display lobby showing the join link and a large room code"></td>
    <td><img src="docs/screenshots/display-buzz.png" alt="Display showing a clue with the name of the player who buzzed in"></td>
  </tr>
  <tr>
    <td align="center"><sub>The lobby: everyone joins from the link or the code</sub></td>
    <td align="center"><sub>A clue, with the first player to buzz</sub></td>
  </tr>
</table>

## Features

- **Fair buzzing over the internet.** Nobody's clock is trusted. See [How buzzing stays fair](#how-buzzing-stays-fair).
- **Early-buzz lockout.** Buzzing before the host opens buzzers locks that player out for half a second.
- **Wrong answers lock out and reopen.** A miss subtracts the value, locks that player out, and reopens buzzers for everyone else.
- **Daily Doubles.** Only the host sees which clues they are. The host takes a wager and the clue stays hidden on the display until it's in.
- **Up to 3 rounds and a Final.** In the Final, everyone with a positive score wagers and types a response on their device. The host then reveals and judges each response, lowest score first.
- **Board control.** Whoever answers correctly picks next, and their phone says so.
- **Survives refreshes.** The game is saved after every change. If the host reloads, the same room reopens and players reconnect on their own. If a player drops and rejoins under the same name, they keep their score.
- **Host tools.** Adjust any score, remove a player, skip a clue, or end the game early.
- **Answers stay private.** Answers never leave the host's browser until the host reveals them.
- **Buzz sound.** Click **Enable buzz sound** on the display window to beep when someone buzzes in.

<table>
  <tr>
    <td width="33%"><img src="docs/screenshots/player-board.png" alt="Player phone showing who is picking and a mini board"></td>
    <td width="33%"><img src="docs/screenshots/player-final.png" alt="Player phone entering a Final response"></td>
    <td><img src="docs/screenshots/display-standings.png" alt="Display showing final standings with the winner's name"></td>
  </tr>
  <tr>
    <td align="center"><sub>Phone between clues</sub></td>
    <td align="center"><sub>Final response</sub></td>
    <td align="center"><sub>Final standings</sub></td>
  </tr>
</table>

### Host keyboard shortcuts

| Key | When | Does |
|---|---|---|
| <kbd>O</kbd> | Reading a clue | Open buzzers |
| <kbd>Y</kbd> / <kbd>N</kbd> | Someone buzzed in | Mark correct / incorrect |
| <kbd>R</kbd> | Clue or buzzers open | Skip and reveal the answer |
| <kbd>B</kbd> | Answer revealed | Back to the board |

## Writing boards

![The board editor with four categories of clues and answers](docs/screenshots/editor.png)

- Each round holds up to **6 categories × 6 rows**, and a board holds up to **3 rounds**. Values and the Daily Double checkbox are set per clue.
- **Blank clues are skipped**, so a smaller grid is fine.
- The **Final** tab holds an optional category, clue and answer.
- Edits save automatically.

Boards live in **this browser's local storage only**. Use **Export** to back up a board, share it for review, or move it to the computer that will host. **Import** reads a single board, a list of boards, or an **Export all** bundle. A board file looks like this:

```json
{
  "title": "Holiday Trivia",
  "rounds": [
    {
      "name": "Round 1",
      "categories": [
        {
          "name": "Winter",
          "clues": [
            { "value": 200, "q": "No two of these six-sided ice crystals are said to be alike", "a": "Snowflakes", "dd": false }
          ]
        }
      ]
    }
  ],
  "final": { "category": "Inventions", "q": "Patented in 1876, this device carried the words \"Mr. Watson, come here\"", "a": "The telephone" }
}
```

## How buzzing stays fair

On a video call, everyone has a different delay, so "whose buzz reached the host first" isn't fair, and a timestamp from the player's own device can't be trusted. Trivia Showdown asks **witnesses** instead:

1. A buzz goes straight from the player's device to the host **and** to the other players' devices, over direct peer-to-peer links.
2. Each device that sees the buzz notes how long after *its own* "buzzers open" message the buzz arrived, and reports that to the host. The host's browser does the same.
3. After the first buzz arrives, the host collects sightings for 350 ms. If more than one person buzzed, it averages each contender's sightings over the **same panel** of witnesses: the host plus every non-contender who saw all the contenders. The lowest average wins. Because every contender is timed by the same panel, each witness's own lag cancels out.

The host console shows the verdict ("Seen 41 ms after buzzers opened, averaged over 4 witnesses. 12 ms ahead of Blake.") and how many fellow players each person is linked to. If a link count is red, that player's buzzes have fewer witnesses, but the host always counts as one, so the game still works.

## Browser and device support

It's one static page with no plugins, so it runs anywhere a current browser does: **Windows, macOS, Linux, Android, iOS and iPadOS**.

| Engine | Browsers |
|---|---|
| Chromium | Chrome, Edge, Brave, Opera, Vivaldi |
| Gecko | Firefox |
| WebKit | Safari, and every browser on iPhone and iPad |

Use a current version of any of them. Safari needs to be 15.4 or newer, because that's where the display window's same-browser channel (`BroadcastChannel`) arrived.

**What's been tested:** full automated games (board editing, join, buzz, Daily Double, two rounds, host refresh, Final, remote display) in rooms that mix all three engines. Each engine took a turn as the host, and every pairing of two different engines connected. These runs used Playwright on macOS against the live GitHub Pages site. Safari-to-Safari couldn't be tested this way: Playwright's WebKit can't connect to another copy of itself on the same machine. That's a limit of the test tool, but give it a quick try on two real Apple devices before a big game. The same engines ship on Windows and Linux. What does vary by computer and network is connectivity; see below.

## Networking and troubleshooting

The host's browser *is* the game server. Game traffic goes directly between browsers over WebRTC. A small public "signaling" server (the free [PeerJS](https://peerjs.com/) cloud) only introduces browsers to each other. It never sees boards, answers or scores.

- **"Can't find room…":** check the code. The host may not have opened the room yet, and the player screen keeps retrying.
- **"Room code is in use elsewhere":** another tab is hosting the same game. Close the other host tabs and reload.
- **Someone can't connect at all:** very locked-down networks (some corporate firewalls and VPNs) block WebRTC. Try that person on a phone with Wi-Fi turned off, or off the VPN.
- **The display window says "Waiting for the host…":** the display window gets its updates directly from the host tab, so it must be open **in the same browser** as the host console. To show the board from a *different* computer, open `…/#display=ROOMCODE` there instead.

### URL options

Add these to the page address before the `#`, starting with `?` and joining several with `&` (e.g. `?signal=peer.example.com&secure=1`):

| Option | Effect |
|---|---|
| `signal=host[:port][/path]` | Use your own [PeerJS server](https://github.com/peers/peerjs-server) instead of the public cloud, e.g. `?signal=peer.example.com/myapp`. When the page is served over HTTPS (as on GitHub Pages), the server needs TLS too. |
| `secure=1` / `secure=0` | Force TLS on or off for the signaling server. The default matches the page. |
| `ice=none` | Skip STUN/TURN servers. For LAN or local testing only. |
| `#display=ROOMCODE` (after the `#`) | A display window that connects over the network, for showing the board from another machine. |

Every player and display must use the same `?signal=…` as the host. Join links copied from the host console include it automatically.

## Running it yourself

There's no build step. Serve the folder with any static file server:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

To fork it and host your own copy, push it to a GitHub repo and turn on **Settings → Pages → Deploy from branch → `main` / root**.

```
index.html     the whole app (HTML, CSS, and JS)
assets/        logos
vendor/        PeerJS 1.5.5 and the Montserrat font, bundled so nothing loads from a CDN
docs/          README screenshots
```

## Credits

- [PeerJS](https://peerjs.com/) (MIT) for WebRTC peer connections and the free signaling server.
- [Montserrat](https://github.com/JulietaUla/Montserrat) (SIL Open Font License 1.1).
- The Decisiv name and logo belong to Decisiv.
