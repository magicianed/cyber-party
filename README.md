# Cyber Party

A multiplayer networking quiz party game. Skeletons stand on the sea floor around a cartoon cannon on a wooden turntable. The cannon spins to whoever's turn it is while the bubble in its back swells. Type a right answer before it fires, or get blasted into a pile of bones.

## Playing

- **Quick Play** puts you in an open public room, or opens one and waits. The game starts on its own about 10 seconds after a second player arrives.
- **Host a Party** gives you a 4-letter code and an invite link. Your friend enters the code and presses **Join** (or just opens the link). The host picks the hearts, fuse length, question mix (**REAL TEST** by default), units and **Everybody answers MCQ**, then presses **Start**. With a multiple-choice-only question mix (REAL TEST or ALL MCQ) the cannon fuse can be set to **OFF**: then the cannon only fires when someone misses a question twice. It's on by default.
- **Solo / Bots** starts a game on your own. Play solo (the questions keep coming until your hearts run out) or add bots with **+ BOT** / **− BOT**. A hosted party can also start with just you.
- **Quiz** is a no-cannon study mode with the 30 real test questions: the question at the top and four coloured answers at the bottom (click, or press 1–4 / A–D). A wrong pick shows the right answer and makes you wait 3 seconds. **END** (top left) shows the questions you missed (open) and the ones you got right (collapsed), each with **▶ PLAY JUST THESE**. **PLAY AGAIN** replays the same set; **CLOSE** goes back to the main menu.

Rules:
- On your turn, type your answer and press Enter. A wrong answer doesn't pass the turn: on name-one prompts you can keep trying as many times as you like until you get it right or the cannon fires. A right answer moves the cannon on to the next skeleton.
- **Name-one** prompts (for example "Name a DNS record type") have many right answers. The prompt stays until every answer has been found, then the game moves on. Repeats don't count. If everyone's stuck, every player can vote with **💡 HINT?**. Once every human player has voted (bots go along with the humans), the answers nobody has found yet show as first letters and blanks.
- **★ Real test questions** are the 30 questions from the actual Cyber 2 test, with the test's own answer choices. The lobby's **REAL TEST** question mode plays only those; **ALL MCQ** adds the study-guide multiple choice too. You type these answers too, in your own words. Press **💡 HINT** to see the four choices as a dropdown, then type the right one or just its letter (A, B, C or D). Each player gets two guesses per test question. A second wrong guess fires the cannon at you, so you can't just try every choice.
- **Everybody answers MCQ** (a lobby setting, on by default): on test questions every skeleton has to answer before the question changes. The cannon goes around to everyone who hasn't answered yet. While you still have to answer, what others type stays hidden: their speech bubble shows dots while they type, then a ✓ or ✗. Once you're done with the question (right, blasted or out), you see what everyone types and answers again. Turn it off and a test question changes as soon as someone gets it right.
- Answer checking is forgiving: "the physical layer", "L1", "layer one" and "1" all count, so do "port 443", "a mesh topology", plurals and small typos. Typing one of the wrong choices never counts.
- When you get it right, or get blasted, the right answer pops up on your screen only, so the next player still has to work it out.
- When the cannon fires on you, you lose a heart and the cannon moves on to the next skeleton. Every 6 right answers wins a heart back. The last skeleton standing wins.
- **Written response prep**: the real test ends with a 10-point written response (compare static and dynamic routing: one key difference, when static is better and why, when dynamic is better and why). Nobody writes an essay in the game, but **written response prep** on the home screen (or **📝 WRITTEN** in the lobby) shows what to cover and a sample full-credit answer, and the "Written Response: Static vs. Dynamic" topic drills every fact it needs.

## Questions

`js/questions.js` holds every question, grouped by unit and topic from the Networking Study Guide (Units 1, 3, 4, 5 and 6), plus the 30 questions from the real Cyber 2 test (marked `true`, shown as ★ REAL TEST). Each test question lists the typed answers it accepts. Add or edit questions there. To check the answer matching after a change, load the file in Node and call `matchMcq(item, text)` / `matchAnswer(item, text)`.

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
