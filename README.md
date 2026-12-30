# Büyük Başkan (working title)

A mobile game about running a football club that is deep in debt, co-developed by two people in Unity and C#.

The game is still in development, so names, screens and numbers will change. A first internal TestFlight build was uploaded in November 2026. The source code and assets are private. This page explains the project and my part in it, and I am happy to show the game on a call.

<table>
  <tr>
    <td><img src="images/city.webp" height="420" alt="The city map with roads, office buildings, parks and the coast. A building is being upgraded, with a crane above it."></td>
    <td><img src="images/matchday-event.webp" height="420" alt="An event card before a match. Fans sit on old stands, and the text describes a banner with a spelling mistake."></td>
    <td><img src="images/phone-decision.webp" height="420" alt="A chat in the in-game phone. An agent asks the chairman to sell a player, with two answers below."></td>
  </tr>
  <tr>
    <td>The city grows with the club</td>
    <td>Events before a match need an answer</td>
    <td>Decisions arrive by phone</td>
  </tr>
</table>

The screenshots are from development builds, and the game is in Turkish. The people on these screens are fictional.

## The idea

You take over a club that owes a lot of money. You build up the city around it, sign and sell players, play through the league and answer the people who message you. The decisions that arrive by phone are meant to be funny.

## How it is built

```mermaid
flowchart TD
    Data[JSON data: buildings, economy, events] --> State[Game state and rules]
    Clock[Trusted time] --> State
    State <--> Save[Signed local save]
    State --> City[City]
    State --> Club[Squad and transfers]
    State --> Match[Matches and leagues]
    State --> Phone[Phone and decisions]
```

| Decision | Reason |
|---|---|
| Keep balance numbers in JSON, not in code | They change as we playtest |
| Do not trust the phone's clock | Buildings take real time to finish, and changing the clock would skip the wait |
| Put time and saving behind interfaces | Both can move to a server later without touching the game rules |
| Build the interface in code | Two people can work on it with fewer conflicts in Unity scene files |

Unity 6.3 LTS, C#, 2D URP. Python with NumPy and Pillow for the art tools.

## My part

We both work across the project. My main areas were:

- **City and building art.** I reworked the city map through October and set up the process that turns generated images into buildings the game can use.
- **Python art tools.** I built the scripts that clean, align and check those images.
- **Life in the city.** I worked on the cars, pedestrians and boats, including hiding cars when a building stands in front of the road.
- **Set pieces.** I built the prototype for penalties and free kicks and added it to matches.

My co-developer leads gameplay, the economy, most screens and the written content. They also made the original map, then reworked it and replaced much of the building art in November. The current city is the work of both of us.

## A problem worth describing: buildings that did not sit on the ground

Each building has up to 20 levels, and every level needs its own picture. The pictures come from an AI image model. They looked good one by one, but not on the map. Some were tilted, some seemed to float above their plot, and some jumped to the side when the player upgraded them.

<img src="images/building-levels.webp" width="800" alt="One building at four levels. A small fenced pitch becomes a tent hall, then a hall with a glass roof, then a glass arena.">

*One building at four of its levels. I generated and processed these images.*

Checking hundreds of images by eye does not scale, so I treated it as a measuring problem:

```mermaid
flowchart LR
    A[Generated image] --> B[Remove background]
    B --> C[Align base to the plot]
    C --> D[Draw it as the game does]
    D --> E{Measure the fit}
    E -- bad fit --> C
    E -- good fit --> F[Look at it on the map]
    F -- approved --> G[Add to the game]
```

The check draws every level in its real position and measures how much of the plot is covered, whether bare soil shows along the front edge and whether there is a gap. Images that fail are aligned again.

Not every correction was right, and I reverted the ones that were wrong. The measurement shows where to look. A person still approves what goes into the game.

## How AI is used, and how we check it

- **Code.** We both work with Claude Code. It reads a shared rules file, so both of us get the same conventions.
- **Art.** Building and map images are generated, then processed by our own scripts.
- **Checks.** The game has automated smoke tests and preview captures. New art has to match the same angle and light, stay inside its plot and never look smaller than the level before it.
- **Originality.** Our rules ban real brands, real photos and real club logos.

## Limitations

- The game is not released, and there are no player numbers to report.
- The balance is still being tuned.
- The fit check measures geometry. It cannot tell whether a building looks good.

## Rights

The images on this page are shown for reference only. The game, its code and its art are not licensed for reuse.
