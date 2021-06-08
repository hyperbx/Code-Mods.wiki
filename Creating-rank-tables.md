**Score Generations** allows you to create score requirements for ranks per stage, as well as time requirements to acquire a time bonus.

To create a rank table, you must create a new section in `ScoreGenerations.ini` manually using the name of the stage ID, but with a hash (`#`) at the beginning.

```
[#ghz200]
minSeconds=160
maxSeconds=660
A=45000
B=30000
C=15000
```

The time bonus is calculated with the following criteria;
- For every second above the minimum required bonus time (`minSeconds`), add 10 points - then multiply the result by 10.
- For every 10 seconds above the maximum allowed bonus time (`maxSeconds`), add 10 points.
- If you've long passed the maximum allowed bonus time, you will not be rewarded anything.