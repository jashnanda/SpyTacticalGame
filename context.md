# Shadow Protocol — Project Context

Source: team Google Drive folder (Summary.docx, Collaboration Plan.docx, Vision Canvas.xlsx, Technical Design Document List Example.xlsx). Drive is the source of truth; this is a snapshot taken 2026-11-17.

## Game

- **Title:** Shadow Protocol (repo name: SpyTacticalGame)
- **Genre:** Third-person stealth action, PC
- **Premise:** James Bond–style spy thriller. An elite agent infiltrates a villain's hideout to secretly swap a top-secret device (e.g. a microchip) for a fake without raising the alarm.
- **Inspirations:** Metal Gear Solid (stealth), James Bond films (setting/tone), Hitman (enemy behavior), Detroit: Become Human (save/load, chapter replay)

### Core pillars (user can...)
- Hide in shadows and cover to avoid being seen
- Distract guards using noise or items
- Choose multiple paths to reach the target
- Take down guards silently without raising the alarm
- Unlock doors using clues

### Player types (ranked)
1. Sneaker: never seen, no trace
2. Planner: studies patrols, uses distractions and timing
3. Explorer: hidden routes, secret passages
4. Puzzle Solver: finds clues to open locked doors

## Team and ownership

| Member | NetID | Area | TDD features |
|---|---|---|---|
| Anna Dai | siyan4 | Player character and movement | F001 (camera, controls incl. walk/run/jump/crouch/climb, player location) |
| Jash Nanda | jnanda2 | Stealth, visibility, hiding | F002 (shadows, hiding spots, noise control), F008b–e (visibility calc, noise propagation, detection meter, suspicion), GitHub repo setup |
| Lanz Galdo | lanzg2 | Enemy AI, spawning, takedowns, doors, map | Hideout map layout, F003 (senses, movement, alert states), F004 (spawners), F005 (takedown, body cleanup/drag), F008a (Navmesh), F009 (code/keycard/hacked/lockpicked doors) |
| Megan Jacob | mjacob46 | Gadgets, rewards, UI, save/load | F010 (lockpick, hacking device, throwables), F006 (loot, drop, rating), F007 (all UI, main/death menus), F011 (checkpoint autosave) |

## Megan's tasks (TDD estimates)

| Ref | Feature | Priority | Difficulty | Risk | Est. | Depends on |
|---|---|---|---|---|---|---|
| F010a | Lockpick (timing-bar minigame) | Med | Low | Low | 2 days | Required by F009d (Lanz) |
| F010b | Hacking device (reuses lockpick logic) | Med | Low | Low | 1 day | F010a; used by F009c (Lanz) |
| F010c | Throwables (noise on impact) | Med | Med | Low | 2 days | F008c noise propagation (Jash) |
| F006a | Determine loot (keys, codes, gadgets by guard class/location) | Med | Low | Low | 1 day | Guard classes (Lanz) |
| F006b | Drop loot | Med | Med | Low | 1 day | F005 takedown (Lanz) |
| F006c | Rating (grade by detections and time) | Low | Low | Low | 2 days | Detection system (Jash) |
| F007a | In-game mission notifications | Low | Low | Low | 1 day | |
| F007b | Item notifications | Med | Med | Med | 1 day | Loot |
| F007c | Detection indicator | High | Med | Low | 2 days | F008d detection meter (Jash) |
| F007d | Controls UI (action prompt, gadget wheel) | Low/Med | Low | Low | 3 days | |
| F007e | Game functions (exit mission, quit, save) | Low | Low | Low | 1 day | |
| F007f | Save/load UI (autosave indicator, restart from checkpoint) | Low | Med | Low | 2 days | F011 |
| F011a | Checkpoints (save guard states, evidence, progress) | Low | High | Med | 4 days | AI states (Lanz), suspicion (Jash) |

Total estimate: about 23 days.

## Workflow

- Discord: general channel and progress-updates channel
- GitHub with Git LFS for code; Jash owns repo setup
- Weekly check-in meetings; mostly independent work, coordinate when features overlap

## Open questions / notes

- The Collaboration Plan mentions "mic detection" as an advanced mechanic, but no TDD feature covers it.
- The plan lists five work areas for four people; map assets/layout sits with Lanz.
- Jump is in the TDD (F001b) but not in Anna's task list.
- Estimated load is uneven: Anna ~7 days, Jash ~17, Megan ~23, Lanz ~26 plus map blockout.
- Jash is listed as setting up the GitHub repo; confirm whether this local repo becomes the team repo.
