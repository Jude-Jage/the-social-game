# THE SOCIAL CLIMB

This repository stores a source backup of the Perchance game.

## Files

- generator-code.txt: Perchance generator logic, including the AI narrator prompt and generation actions.
- interface.html: The game's HTML, CSS, and JavaScript interface template extracted from the Perchance export.
- perchance-export.html: The original downloaded Perchance HTML export, kept as an untouched reference snapshot.

## Important

The live game remains hosted on Perchance. These files are a backup and development source. Editing files here does not change the live Perchance generator. To publish changes, the updated generator code and interface must also be saved in Perchance.

The current interface includes the character creator, story-style choices, dashboard shell, random-character helper, and browser save/import/export controls. Source review found that the generator expects playerActionEl, generateBtn, continueBtn, and gameStatus elements, but the exported interface does not currently define them. The gameplay loop is therefore incomplete and needs a controlled implementation pass.

## Starting rules

- Player starts at age 18, orphaned and raised in poverty.
- Player starts in a university dormitory.
- Player receives exactly $5,000,000 from lottery winnings.
- The lottery win provides money, not automatic status, prestige, fame, influence, connections, or social acceptance.
- Story style changes the atmosphere and social conventions, not the player's geographic location.

## Development practice

Make changes in small steps. Test the Perchance preview after each change. Save the Perchance generator before closing or reopening its editor. Commit working milestones here so earlier versions remain recoverable.
