# Legends Scaling

Legends has four levels of enemy scaling, chosen in combat difficulty.  Beginner is easier than vanilla, Veteran is identical to vanilla, Expert is harder and Legendary is much harder.  Beginner, Veteran and Vanilla has linear scaling, but Expert and Legendary use a difficulty curve that start easier but end up much harder. Scaling per brother:
* **Beginner**:  1.5 + brolevel * 1.875;
* **Veteran**:   broCount + 2 * brolevel;
* **Expert**:  broCount + brolevel/2 + brolevel^1.2;
* **Legendary**: broCount + brolevel + brolevel^1.2;
* **Legendary** also gives each enemy type additional perks and various boosts

* 0.1% of the value of your gear is added towards each brother's scaling.