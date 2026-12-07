# HaruPool 🎱

A casual, slightly silly pool game for iPhone and iPad, with a touch of anime drama. It has a 3D table with a cel-shaded look, an overexcited narrator, rivals with their own story and a CPU that simulates its own shots before taking them. Matches are played outdoors, on a grassy hill by the sea.

![HaruPool](media/hero.gif)

> The source code is private. This page shows the game and explains how it was built.

![iOS 17+](https://img.shields.io/badge/iOS%20%2F%20iPadOS-17%2B-black?logo=apple)
![Swift](https://img.shields.io/badge/Swift-SwiftUI%20·%20SceneKit%20·%20SpriteKit-F05138?logo=swift&logoColor=white)
![Status](https://img.shields.io/badge/status-closed%20beta-6c5ce7)

## Playing it

HaruPool is in closed beta, distributed through TestFlight to invited testers only. It is not for sale and it is not on the App Store.

<!-- TODO: if there is a public TestFlight link, replace the paragraph above with a "Join the beta" button. -->

The interface is in Brazilian Portuguese for now (that is what you see in the screenshots). The narrator shouts in English and Japanese.

## The game

It's bar-style 8-ball with the rules everybody knows: the table is open until the first ball drops, a foul gives the opponent ball in hand, and you don't have to call the pocket for the 8. The game is played in landscape and you switch between two cameras, a top view and a cue camera. The cue camera has an aiming line that shows the ghost ball and where the cue ball and the object ball go after contact.

In the cue camera the stroke works like a real cue: slide sideways to aim, pull back and push forward to shoot. How hard you hit depends on how fast your finger is moving when the cue tip reaches the ball. In the top view you drag back from the ball like a slingshot.

The tone is sports anime:

- The narrator shouts on every ball that drops ("NAISU!", "SUGOI!", "DOUBLE!", "ON FIRE!", "AMAZING RUN!", "SUBARASHII!!"). The harder the shot, the more excited she gets, and she never repeats the same line twice in a row.
- Every now and then you get teased. Missing everything ("HELLO?"), a feather-light shot ("SO GENTLE") or six shots in a row with nothing potted ("ANY DAY NOW") can earn a joke, at most two per match. Pot one of your opponent's balls and she thanks you for helping the other side.
- There is slow motion. During a shot the game simulates a moment ahead, and if something nice or decisive is about to happen (the winning 8, the last ball of a group) time slows down and the camera follows the ball to the pocket.
- The pockets are real holes. A ball tips over the edge, hits the wall of the cup, bounces on the leather bottom and disappears into the shadow.
- The tutorial happens on the table itself. A ghost hand shows the stroke during your first shots with each camera and comes back if you look lost.

### Modes

| Mode | What it is |
|---|---|
| Quick Match | Against the CPU or two players on the same device. You pick the table color (green, blue or burgundy) and the CPU level, and the match is played on the Field, the seaside hill. |
| Online | A live match between two devices through Game Center. One player creates a room and shares a 4 digit code, the other types it in. <!-- TODO: online play is still uncommitted work in progress. Confirm it should be listed here. --> |
| Campaign | Three rivals, each with their own table, lighting, lines and story scenes. The button is switched off in the current beta while online play gets the attention. <!-- TODO: confirm how to present the campaign while it is switched off. --> |

### The campaign rivals

| Place | Rival | Record | Style |
|---|---|---|---|
| Bar do Zé, São Paulo | Seu Zé do Taco | 1,284 wins, 3 losses | Corner bar, pastel and a green table. Talks a lot. |
| Neon Cue, Tokyo | Hana "Silent Dragon" Kuroda | 512 wins, no losses | Blue table, barely speaks. "Predictable." |
| Il Sotterraneo, Naples | Don Vittorio Bellanova | 999 wins, 1 loss (in 1987) | Cigar smoke in a basement, burgundy table, final boss. |

Each win points you to the next one. Zé sends you to Tokyo and Kuroda sends you to Naples. The story scenes use a dialogue box with typewriter text, and each rival aims with a different error (7°, 3.5° and 1.2°).

| | | |
|---|---|---|
| ![Main menu](media/menu.png) | ![Match on the Field, cue camera](media/arena.png) | ![Story scene](media/dialogue.png) |

## How it was made

### Stack

- Swift and SwiftUI for every screen and for navigation.
- SceneKit for the 3D table, the scenery and the camera.
- SpriteKit only as the match clock. The rules scene runs invisibly behind the 3D table.
- A custom physics engine in plain Swift. SceneKit's physics is not used.
- AVFoundation for music, voice lines, sound effects and ambience, GameKit for online play, and haptics on every interaction.
- Swift Testing for the tests.
- iOS and iPadOS 17 or later, Xcode 26.
- Python scripts that prepare the audio outside the app: trimming and normalizing real pool recordings, leveling the narrator's lines to -15.5 LUFS, building the ambience loops and packing the music.

### Architecture

The app is a single stack of screens driven by a root view and a list of screens: splash, menu, arena select, story, match, quick match room and online room. Each screen receives callbacks and knows nothing about the others.

```
                       RootView (one screen at a time)
   ┌──────────┬───────────┬────────────┬───────────┬──────────────┐
 Splash     Menu      Arenas      DialogueView   MatchView    Online room
             │            │         (story)        │
             │       arenas.json                   │
             │   (rivals, lines, table, light)     │
             │                                     ▼
     menu video                          ┌─────────────────────┐
     (filmed with the                    │  Table3DView        │  SceneKit: table, balls,
      game's own table)                  │  (draws)            │  cue, scenery, camera
                                         └─────────▲───────────┘
                                                   │ positions every frame
                                         ┌─────────┴───────────┐
                                         │  PoolScene          │  pacing, shots, slow
                                         │  (invisible)        │  motion, pocket drops, events
                                         └─────────▲───────────┘
                                                   │
                     ┌──────────────┬──────────────┼──────────────┬──────────────┐
                PoolPhysics     PoolRules      PocketFall     BotPlayer /     Narrator /
                 (physics)      (8-ball)       (drops)        MasterBot        Taunts
                                                               (CPU)
                     pure logic, no SceneKit or SpriteKit, tested on its own
```

The folders follow those layers:

| Folder | Role |
|---|---|
| `App/` | App entry, navigation and splash. |
| `Menu/` | Main menu, quick match room and the animated menu background. |
| `Arenas/` | Rivals, lines, table color and lighting for each place, plus the select screen. |
| `Story/` | Dialogue scene and typewriter text. |
| `Pool/` | The game itself: physics, rules, CPU, 3D table, scenery, slow motion, narrator, tutorial and HUD. |
| `Cinematic/` | The menu video, scripted and filmed by the game itself. |
| `Online/` | Live matches through Game Center. |
| `Shared/` | Audio, haptics, colors and the small design system used by the screens. |

The story side (splash, audio, typewriter and dialogue scenes) started as my own visual novel engine, Haru, and was adapted for the game.

The screens follow a small design system of their own, inspired by Frutiger Aero: a patterned background, white panels, a single button component and SF Symbols as the only icons.

### Physics and gameplay

Everything rests on a hand-written 2D pool physics engine. The 3D table only draws on top of it.

- Substeps. Each physics step is split into substeps small enough that no ball moves more than a quarter of its radius. Collisions happen at the right spot and the ball leaves in exactly the direction the aiming line showed.
- Exact time of impact. When two balls overlap, the engine rewinds both to the moment they touched, resolves the hit there (the direction comes from the real contact point) and moves them forward again. Cushions and cloth have their own restitution and friction.
- Fixed step and determinism. A match advances in fixed 1/120 s steps, accumulating screen time. The same shot gives the same result at 60 Hz, at 120 Hz or in slow motion. I measured the problem before changing it (in a few simulated breaks, 60 and 120 Hz left balls in different places), and this is what online play is built on.
- Pocket drops are also pure logic with a fixed step. The ball goes in with the speed it had, hits the cup wall, bounces on the bottom and settles. A shot only ends once every drop has finished.
- Isolated rules. The 8-ball rules are a value type with no UI dependency. They take "which ball the cue ball touched first and which ones dropped" and decide fouls, groups, turn and winner.

The CPU has three levels in Quick Match:

- Amateur and Professional aim with the "ghost ball" technique. For each ball and pocket they work out where the cue ball has to touch, throw away cuts that are too thin and blocked paths, pick the best one and then miss the angle on purpose (7° and 1.2°). The campaign rivals use the same bot, each with their own error.
- Master doesn't miss on purpose. Before shooting it simulates many shots with the same physics as the match, at several angles and strengths, and scores the result, also thinking about what is left afterwards (its next shot, or defense). With no good direct shot it sweeps the whole table looking for a bank, a combination or a safety. The best candidates are tested again with the aim nudged by a fraction of a degree, so it picks a shot that survives a small error. Nothing is random, so the same table always gets the same shot. The GIF at the top is the Master clearing the table after my break.

Online play builds on determinism. Instead of sending ball positions every frame, the shooter sends only the shot (angle, power and cue ball position). Both devices simulate the same shot and, at the end, the shooter sends the resulting table, which becomes the truth for both. There is no server of my own. Game Center pairs the two devices through the room code.

### The menu video

The menu background is an "attract mode" video like the ones in old arcade games, and the game makes it itself. A script defines six shots (break, cut, bank, combination, double and the 8) on hand-placed tables. A solver uses the match physics to find the aim and power that make each shot work. Then the game's own 3D table films everything frame by frame, offline, at 1920×1080 and 60 fps, with no HUD or guides. Whenever the table changes (new pockets, the new scenery) the video gets filmed again.

### The scenery: from a black void to the Field

For a long time the table floated on a black stage. Before the current scenery I tried and dropped a panorama on a cylindrical wall (the perspective of the images never matched the camera), a 360° skybox with a floor, a floor fading into fog, a gradient studio backdrop and a PS2-style box room with windows, curtains and buildings using interior mapping. All of it is in the history.

What stuck is the Field, a seaside resort hill inspired by Wii Sports Resort, built in 3D inside the game with my own art and CC0 textures. You can see it in the menu, in the room screen and behind every Quick Match.

- Trees took four attempts. The final version uses a single species, drawn on cards that turn to face the camera. The lesson I wrote down in the project log: in a stylized scene, consistency beats variety.
- Lighting. The painted Street Fighter 4 look (bloom, vignette, blue-violet shadows) comes from the camera and the materials, so I could swap the bar lamp for a sun with real shadows and a sky light without losing the style.
- Horizon. The camera sits at table height, too low to see a sea behind a hill. The water rises slowly in the distance so the sea line lands exactly at eye level. The town mixes a painted strip on the horizon with real 3D houses along the shore.

A second scenery for Christmas (a starry night with an aurora drawn in code, snow and a pine forest) is under construction and only reachable in development builds.

### Technical decisions

- Custom, deterministic physics. The table physics has been hand-written from the start, and when pocket drops came along I dropped SceneKit's physics because it isn't deterministic. Slow motion, the Master CPU, the menu video and online play all depend on the same shot always giving the same result.
- Rules, physics and CPU as pure logic. None of it knows about SceneKit, SpriteKit or SwiftUI. That makes it possible to test rules and physics without opening the table, and lets the Master CPU simulate hundreds of shots off the main thread.
- Online through Game Center, without a server. There is no server cost or upkeep, at the price of being Apple-only and having no central referee. Sync sends the shot and checks the table at the end, so movement stays smooth even when the network wobbles.
- 3D scenery instead of a panorama. A panorama has no depth. From the top view all you got was flat carpet, and in the cue camera the table looked glued to wallpaper. 3D gives a real ground and parallax.
- Audio prepared outside the app. Sound effects come from real recordings, trimmed and normalized by script, voice lines share the same loudness target and music becomes light AAC. Tests check the mix balance and keep the app's audio under 10 MB.

### Tests

There are 237 tests (Swift Testing, some parameterized) in 42 files, mostly covering the pure logic:

- Physics and rules: shots following the aiming line, identical results at any frame rate, pocket drops, ball in hand, fouls.
- CPU: the error for each level, the Master potting and keeping the turn, finding a legal shot when the path is blocked and always picking the same shot for the same table.
- Narrator and taunts: when each line plays, no repeats, and the per-match limits.
- Tutorial: when the ghost hand shows up and when it comes back.
- Online: a two-device session simulated in memory, covering shot order, the friend's aim showing on screen and the shooter's table becoming the truth for both.
- Audio: volume balance between music, voice and ambience, and the size limit.
- Scenery and camera: placement of clouds, sky, sea and path, the aim, the Christmas sky and the menu video.

Some tests double as tools. Run with an environment variable, they photograph the game's table to generate the room thumbnails and the app icon itself.

## Numbers

| | |
|---|---|
| Commits | 114 |
| Period | November 28 to 30, 2026 (first and last commit), plus uncommitted work through early December |
| Merged pull requests | 11 |
| Lines of Swift | about 10,400 in the app and 3,700 in the tests |
| Tests | 237 |
| Campaign rivals | 3 |
| Recorded narrator lines | 29 |
| CPU levels | 3 |

The line and test counts include work that is not committed yet (online play, the tutorial hand, the fixed physics step and the Christmas scenery).

## Credits

Music "PastelHouse" (パステルハウス) and "曇った宝石" by かずち (Kazuchi), from OpenTracks. Table sound effects based on CC0 recordings from Freesound. Scenery and pocket textures CC0 from Poly Haven and OpenGameArt. Seagulls: "Ring-billed Gull" (XC75111) by Jonathon Jongsma, under CC BY-SA 3.0.

<!-- TODO: confirm the final credits text with the full list on the game's About screen, and add the source links for the grass and leaf textures. -->
