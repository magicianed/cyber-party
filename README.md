# Cyber Party

A multiplayer networking quiz party game. Skeletons stand on the sea floor around a cartoon cannon on a wooden turntable. The cannon spins to whoever's turn it is while the bubble in its back swells. Type a right answer before it fires, or get blasted into a pile of bones.

## Playing

- **Quick Play** puts you in an open public room, or opens one and waits. The game starts on its own about 10 seconds after a second player arrives.
- **Host a Party** gives you a 4-letter code and an invite link. Your friend enters the code and presses **Join** (or just opens the link). The host picks the hearts, fuse length, question mix and units, then presses **Start**.
- **Practice vs Bots** is solo play against bot skeletons.

Rules:
- On your turn, type your answer and press Enter. Right or wrong, the cannon then moves on to the next skeleton. A wrong answer passes the same question along, and only right answers count toward winning a heart back.
- **Name-one** prompts (for example "Name a DNS record type") have many right answers. The prompt stays until every answer has been found, then the game moves on. Repeats don't count. If everyone's stuck, every player can vote with **💡 HINT?**. Once every human player has voted (bots go along with the humans), the answers nobody has found yet show as first letters and blanks.
- **★ Test questions** come from the Cyber 2 Gimkit set. You type these answers too. Press **💡 HINT** to see the four choices as a dropdown, then type the right one. Each test question allows one wrong answer. The second wrong answer (from anyone) fires the cannon at whoever gave it, so you can't just try every choice.
- After you answer, or get blasted, the right answer pops up on your screen only, so the next player still has to work it out.
- When the cannon fires on you, you lose a heart, and test questions show the right answer. Every 6 right answers wins a heart back. The last skeleton standing wins.

## Questions

`js/questions.js` holds every question, grouped by unit and topic from the Networking Study Guide (Units 1, 3, 4, 5 and 6), plus all 30 Gimkit questions (marked `true`, shown as ★). Each test question lists the typed answers it accepts. Add or edit questions there.

## How it works

- A plain static site with no build step. Everything runs in the browser.
- Multiplayer is peer-to-peer over WebRTC using [PeerJS](https://peerjs.com). The host's browser runs the game, and the other players connect straight to it. PeerJS's free public server only introduces the browsers to each other.
- All the art is pixel art drawn in code (`js/art.js`), and the sound effects are synthesized (`js/audio.js`).
- Some school or work networks block WebRTC. If two players can't connect, try a home network or a phone hotspot.

## Hosting on GitHub Pages

Go to **Settings → Pages**, set the source to **Deploy from a branch**, and pick **main** and **/ (root)**. The game will be at `https://<user>.github.io/cyber-party/`.

## Local testing

```bash
python3 -m http.server 8000
```

Open http://localhost:8000. To test multiplayer without the public PeerJS server, run your own PeerServer (`npx peer --port 9000`) and add `?peerhost=localhost&peerport=9000` to the URL.

## Credits

- Fonts: [Tiny5](https://github.com/Gissio/font_tiny5) and [DotGothic16](https://github.com/fontworks-fonts/DotGothic16), SIL Open Font License (`fonts/`)
- [PeerJS](https://github.com/peers/peerjs), MIT License (`vendor/`)
