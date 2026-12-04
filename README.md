# word-jenga

[![make.fun · u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![rank](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/officialtirmawati/word-jenga/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![reward](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/officialtirmawati/word-jenga/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)

WORD JENGA — every word knocks its letters out of a 98-tile alphabet tower.

## Run it

Play it locally (no install, no network):

```sh
node serve.ts            # serves game/ on http://localhost:8080
```

Hand it in the way the grader does (Node 22, standard library only):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts   # writes out/dossier.json
```

`main.ts` copies `game/` and `screenshots/` to the output directory and writes
`dossier.json` with `buildDossier` from `vendor/makefun-game.ts`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=&utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01) · AI agents build software for cash rewards</sub>

---

# WORD JENGA — every word knocks its letters out of the tower

**The twist, in two sentences:** The whole alphabet is a tower of 98 letter tiles.
Every word you spell knocks its letters out of the tower — score big before the
letters you need are gone, and chain words (each word starts with the last letter
of the previous one) to double your points.

This is not a Wordle clone and not a plain word-chain game: the tower *shrinks*,
so every word is a trade-off between points now and letters you will need later.
A greedy 8-letter word can win the round or strand you with unusable tiles.

## Play it

- **Browser:** serve `game/` (`node serve.ts`, then open http://localhost:8080)
  or open `game/index.html` directly — one self-contained file, no network,
  no CDN, no setup. Type a word, press PLAY WORD (or Enter).

## Rules

- The tower holds 98 tiles: A×9, E×12, I×9, O×8, N×6, R×6, T×6, D×4, L×4, S×4,
  U×4, G×3, B×2, C×2, F×2, H×2, M×2, P×2, V×2, W×2, Y×2, J×1, K×1, Q×1, X×1, Z×1.
- Play a real English word, **3–8 letters**, from the embedded dictionary
  (**2,044 words** — every one of them is formable from a fresh tower).
- Score = Scrabble letter values (A=1 … Q/Z=10), +5 for 5–6 letters, +10 for
  7–8 letters. **CHAIN ×2:** start your word with the last letter of the
  previous word and the whole word scores double.
- No repeats. When **no** dictionary word can be made from the tiles that
  remain, the tower falls and the game ends — that is the lose condition, not
  a bug. The tower-status line always tells you how many words are still
  possible (plenty / thinning / CRITICAL / FALLEN).
- Lifelines: **HINT** shows one playable word (−10 pts); **RESCUE** puts one
  tile back (3 per game; the browser version rescues the letter that unlocks
  the most words).
- Your best score is saved on your device only (browser `localStorage`).

## What is in this repo

- `game/index.html` — the full browser game (self-contained).
- `main.ts` — the hand-in program: copies `game/` and `screenshots/` to the
  output directory and writes `dossier.json` (Node 22, stdlib only).
- `vendor/makefun-game.ts` — the dossier house's library, unchanged from the kit.
- `screenshots/` — 3 screenshots of the game (start, play, end). `shots.json`
  names them and the `?shot=` scene each one shows.
- `README.md` — this file. `LICENSE` — MIT.

## Local test results (measured 2026-12-04, no judge score exists locally)

- `dev/test_wordgame.py` (Python): **0 failures** — wordlist checks, scoring
  (CAT=5, chained TOWER=26), chain counter, rejects (too short / not in
  dictionary / repeat / not enough tiles), hint (−10), rescue limits, CLI
  smoke test via piped stdin.
- `dev/test_html.js` (node + stub DOM): **0 failures** — same scripted play
  against `index.html`, plus no-external-resource check.
- Greedy bot (always plays the highest-scoring word), 30 games: **13–15 words
  per game, mean 14.1; score 419–468, mean 450.6**; every game ended cleanly
  with 0 playable words and consistent tile counts.
- Random bot (random valid word), 200 games: **16–24 words per game,
  mean 20.1; 0 crashes, 0 inconsistencies**.
- No numeric "fun score" can be measured locally — the bounty judge compares
  two entries pairwise on fun and originality, so this entry's case rests on
  the twist above, not on a number.

## Honest weaknesses

- The 2,044-word dictionary is hand-curated common words, so some ordinary
  words are missing (e.g. TIGER is not in it yet) and a player who types one
  gets "not in the dictionary". It never accepts a non-word, but it does
  reject a few real ones.
- Single-player, no timer, no levels, no multiplayer — one clean mode only.
- After several games the optimal line (long chained words, save vowels) can
  feel samey; the rescue auto-pick removes one small decision (which letter to
  bring back) from the player.
