**Score Generations** will scan your list of active mods on boot to check if any of them contain `ScoreGenerations.ini` in the mod root (alongside `mod.ini`) - upon detection, it'll load it and merge with the last written settings and rank tables.

## Guidelines
- If you want to add a custom score system to your mod, include `ScoreGenerations.ini` containing *only* the Score section.
- If you want to add a custom bonus algorithm to your mod, include `ScoreGenerations.ini` containing *only* the bonus sections and `ScoreGenerations.lua` in the mod root.
- If you want to add support for the score counter to your HUD mod, include `ScoreGenerations.ini` containing *only* the Developer section with `customXNCP` enabled (this is only necessary if you've modified the layout of the HUD).
- If you want to add ranking support to your mod, include `ScoreGenerations.ini` containing *only* the rank tables and nothing else.

You probably get the idea by reading the former - you only need to include what you've changed in `ScoreGenerations.ini` for your changes to be made, rather than overwriting the entire file and someone else's preferences unnecessarily.