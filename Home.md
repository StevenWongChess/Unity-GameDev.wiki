Welcome to the Unity-GameDev wiki!

# Documentation:
Pls add all info about ideas, implementation, design and guide to play here.

## Attack Logic (ask yichao for detail)
### Attributes for Hero:    
- hp = 10;
- attack = 10;
- defense = 0;

### Attributes for enemy:
- hp = 15;
- attack = 6;
- defense = 0;

The hero will attack first, causing `hero.attack - enemy.defense` amount of damage, the enemy attack back causing `enemy.attack - hero.defense`. They take turns to attack until enemy’s hp decrease to 0, indicating hero wins, otherwise if hero have hp of 0, **GAME OVER**

### Level Logic and Design (ask yichao for detail)
- Level 1: The order of opening the doors is vital => collect three red keys => open two red doors in the middle => open the right-top red door (do not open the red door below) => collect blue key => open blue door => collect 4th red key => open the red door that is left => collect yellow key => open yellow door => go to next level

- Level 2: Key amount is limited, so you have to make choice 

- Level 3: `Hidden Path` => use hidden path to collect yellow key, go thru two yellow doors => “go thru” the middle of those countless red doors instead of battle with countless enemies (you can not defeat them after future game balancing)

- Level 4: The view is limited to 3 * 3, there is only one stair that looks different, can you spot it?

- Level 5: The caves on the map will bring you to some specific location on the map, solve the puzzle by 1->7->8->11->stair, otherwise you will lose your way

- Level 6: The switches on the map will change the position of obstacles, you will need to trigger them properly to get the key and open the door 

