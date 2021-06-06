**Score Generations** allows you to script your own algorithms for calculating time, ring and velocity bonuses.

You can make use of the exposed variables in your own `ScoreGenerations.lua` script which you can include with your mod alongside `ScoreGenerations.ini`.

- `totalRingCount` - total number of rings obtained throughout the stage.
- `totalVelocity` - total velocity built up throughout the stage when passing checkpoints.
- `ringCount` - number of rings the player finished with.
- `minutes` - minutes on the timer.
- `seconds` - seconds on the timer.
- `elapsedTime` - total amount of time passed in seconds.
- `score` - total score the player finished with.
- `scoreLimit` - the maximum amount of score the player can obtain.
- `minSeconds` - elapsed time in seconds the player must finish below for a higher time bonus.
- `maxSeconds` - elapsed time in seconds the player must finish below for a time bonus.

To call a function you've written in Lua, just call it as you would normally in the fields for the bonus algorithms in the configuration - **Score Generations** will automatically use the `return` keyword.