**Score Generations** allows you to script your own algorithms for calculating time, ring and velocity bonuses.

You can make use of the exposed variables in your own `ScoreGenerations.lua` script which you can include with your mod alongside `ScoreGenerations.ini`.

- `totalRingCount` - total number of rings obtained by the player.
- `totalEnemies` - total number of enemies destroyed by the player.
- `totalPhysics` - total number of physics objects destroyed by the player.
- `totalPointMarkers` - total number of checkpoints passed by the player.
- `totalRedRings` - total number of red rings obtained by the player.
- `totalRainbowRings` - total number of rainbow rings passed by the player.
- `totalItemBoxes` - total number of item boxes obtained by the player.
- `totalSuperRings` - total number of super rings obtained by the player.
- `totalTricks` - total number of tricks performed by the player.
- `totalDashRings` - total number of dash rings passed by the player.
- `totalQuickSteps` - total number of quick steps performed by the player.
- `totalDrifts` - total number of drifts performed by the player.
- `totalBalloons` - total number of balloons destroyed by the player.
- `totalVelocity` - total velocity built up throughout the stage when passing checkpoints.
- `ringCount` - number of rings the player finished with.
- `minutes` - minutes on the timer.
- `seconds` - seconds on the timer.
- `elapsedTime` - total amount of time passed in seconds.
- `score` - total score the player finished with.
- `scoreLimit` - the maximum amount of score the player can obtain.
- `minSeconds` - elapsed time in seconds the player must finish below for a higher time bonus.
- `maxSeconds` - elapsed time in seconds the player must finish below for a time bonus.
- `stageID` - the current stage ID.

If you need to use any math extensions, there are five included with **Score Generations**' math library, but you can always implement your own in your Lua script.

- `math.round(num)` - returns the input number rounded to the nearest integer.
- `math.sign(num)` - returns either a positive or a negative number to indicate whether or not the input number was either.
- `math.clamp(num, min, max)` - returns the input number clamped to the minimum or maximum value.
- `math.lerp(from, to, t)` - returns the input number linearly interpolated between `from` and `to` by `t`.
- `math.isNaN(number)` - returns whether or not the input number was actually a number.

To call a function you've written in Lua, just call it as you would normally in the fields for the bonus algorithms in the configuration - **Score Generations** will automatically use the `return` keyword.

If you need to see the result of any of the exposed variables, enable the Lua Debugger option in the configuration and enter the results screen - it'll spit out some debug information into the console.