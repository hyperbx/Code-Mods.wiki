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