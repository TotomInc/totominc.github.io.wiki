Idle-Quester is a browser incremental-game, developed by TotomInc, a few months ago. In this game, you have to level-up your player and craft items.

## Summary

1. [How to play](https://github.com/TotomInc/totominc.github.io/wiki/Idle-Quester#how-to-play)
2. [Prestige](https://github.com/TotomInc/totominc.github.io/wiki/Idle-Quester#prestige)
3. [Game formulas](https://github.com/TotomInc/totominc.github.io/wiki/Idle-Quester#game-formulas)

## How to play

In Idle-Quester, your main challenge is to reach the higher player level you can. There are quests, 2 types of quests are in the game : attack quests and speed quests. Your player got an equipment : a sword, a pair of boots and an amulet. Your quest XP needed is determined by your player level.

Your attack (sword damage) impacts how quickly you will complete 'attack quests'.

Your speed (boots speed) impacts how quickly you will complete 'speed quests'.

You can craft items by spending gold and player levels on them, to craft better pieces of equipment, to help you to reach an higher level.

Gems are randomly gained when finishing a quest. Theses gems can be used to purchase specials items/powerups.

## Prestige

In Idle-Quester, the prestige system is very important. Like in many other incremental-games, it will reset your game, but with a multiplier.

Here, prestige cost levels, and when going a prestige, you will lose all your gold, levels and equipment. We recommend to you to prestige as soon as possible.

## Game formulas

* Player experience and quest experience : `Math.floor(100 * Math.pow(1.25, PlayerLevel));`
* Quest gold reward : `Math.floor((85 * Math.pow(1.15, PlayerLevel)) * random) * PlayerPrestigeMultiplier;`

These formulas are not definitive, and can change.