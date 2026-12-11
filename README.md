# 1v1 Maths Buzzer

A single-file, two-team classroom maths speed-quiz web game (EN / 繁體中文).

**Play online:** https://lv99slime.github.io/1v1-maths-buzzer/

## Question Types
- **Box Sum（數框題）** — Count rectangles whose numbers sum to the target. Five levels; answers run from about 4–7 (Easy) to 13–20 (Master). Every board has some rectangles of 3 or more numbers, and from Hard up a negative number is part of at least one answer. Harder boards get more counting time automatically.
- **Count the Cubes（數方塊）** — Interactive rotatable 3D-style cube piles.
- **Memory Poker（記憶撲克）** — Head-to-head card memory duel with 3 community cards.
- **Secret Code（秘密代碼）** — 26 cards (A–Z) with unique-solution logical and numerical clues.
- **Equation Traffic Light（等式紅綠燈）** — guess a hidden 9-cell equation (cells: 0–9, + − × ÷ ^ =). The teams take turns on one public board; every guess and its lights are seen by both teams: green = right place, yellow = somewhere else, red = not in it (or no copies left). A guess need not be a true equation. The teams share the steps (6 by default; a turn that runs out of time uses one). All green on step k earns 6 − k + 1 points: step 1 = 6, step 6 = 1. The left team starts the first equation, the right team the next, and so on. Levels: 1 `+ −`, 2 `+ − × ÷`, 3 adds `^`, 4 chains such as `2+2=4=1+3`. Bank questions: `{ "type": "traffic", "secret": "13×3−4=35" }` (`*`, `/`, `-` are accepted).
- **Custom Question Bank（自訂題庫）** — Import multiple-choice, numeric, or puzzle questions via JSON.

## Ways to Play
- **Buzz first, then answer（先搶後答）** — the original mode.
- **Both teams answer at once（兩隊同時作答）** — each team types or taps its answer on its own panel and locks it in. Nothing is shown until both teams are locked or time runs out; then both answers are revealed together. Choose it for the whole match in *Match rules*, or per question with `"mode": "both"`.
- **Double card（雙倍卡）** — each team gets 1 per match (set 0–5 under *Scoring*). Stake it before buzzing or locking in: points won on that question are doubled, and a wrong answer costs double (in lock-in, the question's points).
- **Easy to hard** climbs as a sawtooth: harder, a step back, harder again, ending on the hardest puzzle (6 Box Sum puzzles: levels 1 2 3 4 3 5).
- **Why it was wrong** — after a wrong count the reveal says how far off it was (e.g. "少了 2 個"), Box Sum shows how many answers were single cells, pairs and bigger rectangles, and a bank question can name the mistake behind a wrong answer (`traps`).

## How to Play pages（玩法說明）
- **How to play** on the setup screen, **How to play** (`H`) in the match bar, or **How to play** on each round's title card.
- One page per kind: the basics, Box Sum, Count the Cubes, Memory Poker, Secret Code, Equation Traffic Light, Both teams answer. Each has the goal, the steps, the scoring and a worked example (worked out by the game itself).
- Points and times on the pages follow the current settings. Opening the pages during a match pauses it; closing them carries on. `←` / `→` switch pages, `Esc` closes.

## Classroom Controls
- **Buzz:** `A` (left team) / `L` (right team), or tap the buzz buttons
- **Choices:** `1`–`6` or click/tap
- **Numbers:** Type digits (`-`, `.`, `/`) + `Enter`
- **Lock-in questions:** `A` / `L` (or tap a panel) chooses which team is typing; digits or `1`–`6`, then `Enter` to lock in
- **Equation Traffic Light:** the team on turn types digits and `+ - * / ^ =` (or taps the keypad), `Backspace` to fix, `Enter` to submit
- **Double card:** `Q` (left) / `O` (right), or tap ×2 on the team card
- **Secret Code:** Click 4 cards or type `A`–`Z` + `Enter` (`Backspace` / `Esc` to edit)
- **Host:** `Space` next question, `P` pause, `M` mute, `F` fullscreen

## Question Bank JSON
Both the game's field names and the ones used in our classroom banks are accepted:

| Game field | Also accepted |
| --- | --- |
| `prompt` | `question` |
| `choices` | `options` |
| `explain` | `explanation` |
| `buzzTime` | `timeLimitSec` |
| `type: "num"` | `type: "numeric"` |

Extra fields:
- `"mode": "both"` — both teams answer at once (multiple-choice and number questions).
- `"traps": { "103": "由左至右計，未有先乘除" }` — a wrong answer and the mistake it comes from, shown at the reveal.
- `"round": 2` — questions with round numbers are played whole, one round per number, in order. Other ticked kinds (e.g. Count the Cubes) come first and share what is left of *Questions per match* (at least 3 each).
- `"backup": true` — kept out of the match and used as extra questions if the match ends level.
- Top level: `"match": { "sources": ["cubes", "bank"], "questionCount": 17, "pointsCorrect": 1, "pointsSteal": 1, "wrongPenalty": 0, "answerMode": "buzz", … }` sets up the match when the file is imported (any field from the setup screen); the teacher can still change it afterwards.
- Top level: `"keepOrder": true` keeps the bank's order (for linked questions); `"rounds": { "2": { "title": "…", "intro": "…" } }` names a round on its title card.

`questions/christmas_f1_question_bank.json` is the Christmas F1 set (聖誕精靈工場爭霸) in this format.
