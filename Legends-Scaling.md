# Legends Scaling

Legends has four levels of enemy scaling, chosen in combat difficulty.  Beginner is easier than vanilla, Veteran is identical to vanilla, Expert is harder and Legendary is much harder.  Beginner, Veteran and Vanilla has linear scaling, but Expert and Legendary use a difficulty curve that start easier but end up much harder. Scaling per brother:
* **Beginner**:  3 + ((brolevel / 4) + (brolevel - 1)) * 1.5;
* **Veteran**:   10 + ((brolevel / 2) + (brolevel - 1)) * 2;
* **Expert**:  6 + (i / 2) + ((brolevel / 2) + (brolevel^1.2);
* **Legendary**: + (brolevel + (brolevel^1.2);
* **Legendary** also gives each enemy type additional perks

* 0.1% of the value of your gear is added towards each brother's scaling.

Pacifist brothers do not count towards party strength.