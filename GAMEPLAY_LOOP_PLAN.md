# Gameplay Loop Implementation Plan

## Current source audit

The exported generator expects these interface elements: `responseEl`, `playerActionEl`, `generateBtn`, `continueBtn`, and `gameStatus`.

The exported interface previously provided only `responseEl`. The player action field and the three controls referenced by the generator were missing. This mismatch could stop the story loop and cause the start/finish callbacks to fail.

## First implementation step

The development branch now adds the missing action field, story status, Begin Story button, and Continue button. Character creation calls the generator to produce the opening scene after the player confirms their character.

## Next steps

1. Test the creator-to-opening-scene flow in the Perchance preview.
2. Test that Continue sends the player's action while preserving the existing story.
3. Replace static dashboard values with state-backed values.
4. Define a structured state record for cash, assets, liabilities, date, education, inventory, relationships, opportunities, and separate social metrics.
5. Update save/load to preserve the complete game state and action history.
6. Test regression behavior for character creation, style selection, random character, and save import/export.

## Design constraints

- The character starts at age 18, orphaned, raised in poverty, and living in a university dorm.
- The lottery win is exactly $5,000,000.
- The lottery win provides money, not automatic prestige, influence, fame, connections, or social acceptance.
- No family or background selection.
- No fixed career path.
- Story style changes atmosphere and social conventions, not the character's geographic location.
- Do not invent transactions, possessions, relationships, or status changes.
- Do not publish to the live Perchance generator until the branch passes testing and the user can safely save the update.
