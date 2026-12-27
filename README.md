# Rocky

A Rock Paper Scissors game built in Java.

Rocky started as a simple Rock Paper Scissors game and grew into something much bigger. It now includes multiple game modes, different "AI" difficulties, player accounts, achievements, challenges, unlockable cosmetics, and more.

**[Download Rocky 1.0.1 for Windows on itch.io](https://taj1624.itch.io/rocky)**

**[Download Rocky 1.0.1 for Windows on GitHub](https://github.com/Taj1624/Rocky/releases/tag/v1.0.1)**

---

## Features

- Three game modes: Endless, Best to 3, and Survival.
- Three difficulty levels with different AI strategies.
- Player accounts with passwords and saved profiles.
- 12 achievements with exclusive cosmetic rewards.
- 16 unique challenges across four challenge difficulty ratings: Easy, Medium, Hard, and Expert.
- Unlockable name colours and styles.
- Lifetime statistics and game completion tracking.
- Local leaderboards.

## Screenshots

Here are some screenshots from Rocky 1.0.0.

| Main Menu | Gameplay |
|---|---|
| ![Main Menu](screenshots/main-menu.png) | ![Gameplay](screenshots/gameplay.png) |

| Player Profile | Achievements |
|---|---|
| ![Player Profile](screenshots/player-profile.png) | ![Achievements](screenshots/achievements.png) |

| Challenges | Store: Achievements |
|---|---|
| ![Challenges](screenshots/challenges.png) | ![Store Achievements](screenshots/store-achievements.png) |

| Store: Colours | Store: Styles |
|---|---|
| ![Store Colours](screenshots/store-colours.png) | ![Store Styles](screenshots/store-styles.png) |

## AI Difficulty

Rocky has three difficulty levels. Each one uses a different method to choose its moves.

**Rocky does not cheat.** He never looks at your current answer before choosing his own. Instead, he uses randomness and information from previous rounds to make his decisions.

### Easy: Pure Random

Rocky randomly selects Rock, Paper, or Scissors.

He does not recognize patterns or try to predict your moves. Every round is independent of the previous one.

### Medium: Repetition Detection

Rocky can recognize when you keep choosing the same move.

- Detects when you choose the same move at least twice in a row.
- Predicts that you might choose it again.
- Has a 60% chance of choosing the move that beats his prediction.
- If he does not follow his prediction, he uses his original random choice.

### Hard: Pattern Recognition

Rocky looks at your previous moves and tries to recognize patterns in the way you play.

He can detect:
- Alternating moves, such as Rock, Scissors, Rock, Scissors.
- Repeated moves, such as choosing Paper several times in a row.
- Your most frequently used move.

His chance of choosing a move that counters his prediction depends on what he detects:

| Pattern | Chance |
|---|---:|
| Alternating moves | 80% |
| Repeated moves | 75% |
| Most-used move | 60% |

If he does not follow his prediction, he keeps his original random choice.

Even on Hard, Rocky cannot see your current answer before making his decision.

## Game Modes

| Mode | Description |
|---|---|
| Endless | Keep playing and try to build the longest winning streak possible. |
| Best to 3 | Be the first to win three rounds. |
| Survival | Keep winning consecutive rounds. One loss ends the session, but winning streaks increase your rewards. |

## Player Progression

There is more to unlock than just winning matches.

Players can earn credits, complete achievements and challenges, and purchase cosmetics from the in-game store.

Challenges can be accessed directly through Rocky's Store. Players can view three active challenges, track their progress, earn credits for completing them, and swap challenges.

Each player has their own profile, which saves their progress, including:
- Credits and purchases.
- Achievements and challenge progress.
- Equipped colours and styles.
- Lifetime statistics.
- Game completion.

## Installation

1. Open the [Rocky 1.0.1 release page](https://github.com/Taj1624/Rocky/releases/tag/v1.0.1).
2. Download `Rocky-v1.0.1-Windows.zip`.
3. Extract the ZIP file.
4. Keep the folder structure intact.
5. Open the extracted `Rocky` folder.
6. Run `Rocky.exe`.

No separate Java installation is needed.

## Notes

- Rocky 1.0.1 is currently available for Windows.
- Player profiles are not included in the download.
- Each computer stores its own player profiles.
- Leaderboards and statistics are local to each computer.
- Online accounts and multiplayer are not currently supported.

## Player Feedback

Enjoying Rocky? Have suggestions or found a bug?

I'd love to hear what you think! Your feedback helps me improve Rocky and plan future updates.

[Submit Player Feedback](https://forms.gle/oRRojVnUVgq5Pde79)

---

**Rocky 1.0.1 | Latest release**
