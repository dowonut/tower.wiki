# Welcome to the Combat wiki page
## Starting out 
You level up and get loot from fighting. Though loot can be obtained from exploring it you can not get XP.

What enemies you can fight in your current region can be seen with the _**-region**_ command

Combat in Tower is started by, pressing the ![billede](https://github.com/dowonut/tower/assets/72261569/03a64da7-d6ae-4489-9a66-bffac2dfcddc) button after exploring. 

Current there is no command for entering combat, sad times i know.

Or fleeing by using the ![billede](https://github.com/dowonut/tower/assets/72261569/7d25bfdb-92d0-4318-9150-432453baccdd) button.

# How to combat

- You enter combat 
- you choose who to hit and attack 
- see results 
- repeat until win or loss


## With buttons (easier but slower)

After engaging in combat you first choose what enemy you want to attack 

![billede](https://github.com/dowonut/tower/assets/72261569/d7021a4c-0bf2-4284-b3cb-d5b8dcfe06a4)

then you choose if you want to attack, use magic or something else other

### Attack

![billede](https://github.com/dowonut/tower/assets/72261569/4e0f5662-5d50-4a77-88ae-43f256798c93)

if you press attack you will be able to choose between your attack and attack

![billede](https://github.com/dowonut/tower/assets/72261569/7b9d0a77-74a9-4d51-ab80-3ace17c97c1f)
***
### Magic
***
### Other
***
then the outcome of that action will occur

![billede](https://github.com/dowonut/tower/assets/72261569/3a303a68-f370-48a4-aada-c8e492bc5e8e)

Then you repeat until you are done

***
## With commands (bit harder but fast)

Combat using commands is way faster as you dont have to wait for the UI to update, but you have to know the names of your attacks.

So like before im in a fight again

I can use _**-a chop 1**_ to attack the first enemy with the chop attack.

This is the same as 
- using the dropdown to select enemy 1, 
- waiting
- clicking the ***attack*** button
- waiting
- clicking the ***chop*** button


# More info about combat 

When you fight you have to think about your stats and attack type 

## Taking damage / Defence
The amount of damage you and mobs take i based on ATK and RES.

The damage taken is $enemydamage \times 1 - \frac{RES}{RES+1000}$

That means that when your RES is 1000 you take 50% damage.

So an attack with 100ATK and a RES of 1000 will result in 50DMG taken.

|  RES  | DMG%  |        Frac         |      Frac 1000       | DMG (Rounded) |
| :---: | :---: | :-----------------: | :------------------: | :-----------: |
|   0   | 100%  |    $\frac{1}{1}$    | $\frac{1000}{1000}$  |      100      |
|   1   | 100%  | $\frac{1000}{1001}$ | $\frac{1000}{1001}$  |      100      |
|  10   |  99%  |  $\frac{100}{101}$  | $\frac{1000}{1010}$  |      99       |
|  100  |  91%  |   $\frac{10}{11}$   | $\frac{1000}{1100}$  |      91       |
| 1000  |  50%  |    $\frac{1}{2}$    | $\frac{1000}{2000}$  |      50       |
| 10000 |  9%   |   $\frac{1}{11}$    | $\frac{1000}{10000}$ |       9       |


## Dealing damage / Attacking
The different type of attack are 

- |❙| = single target
- ❙|❙ = adjacent targets
- |❙❙| or |❙❙❙| or |❙❙❙❙| or |❙❙❙❙❙| = all targets (Will change based on number of enemies. 2 will |❙❙| and 4 will be |❙❙❙❙|)
- [❙] = choose additional target

And the power of an attack i quite easy to see its the % value standing in the attack

![billede](https://github.com/dowonut/tower/assets/72261569/1bc79407-8d28-485a-b879-3d7c2026136b) So this attack will use 50% of your ATK to damage 1 enemies.

![billede](https://github.com/dowonut/tower/assets/72261569/1de8d88d-ded6-45e7-9c3d-c238fe639c1f)
will attack the main target for 30% ATK and then all targets for 10% ATK

![billede](https://github.com/dowonut/tower/assets/72261569/bf30ed76-619c-4631-b06e-f075d772860f)
this is a multi choice hit attack so you can use a 20% ATK attack 3 times, either on the same target or multiple.

**Except** that ***crits*** and ***acute*** are a thing.

***

### Critical attacks


***CR*** or **crit rate** determines your chance to perform a critical hit, which deals extra damage equal to your ***CD*** or **crit damage**.

### Acute attack

***AR*** or **AcuteRate** determines your chance to perform an acute hit, which ignores your opponent's RES and MAG RES by a percent equal to your ***AD*** **AcuteDamage**.

***

If that was it it would be to easy. So enemies have RES too, and the damage they take wont be just the % value of you ATK. You can read about enemies and their strength at [Enemies - wiki page not made yet](https://github.com/dowonut/tower/wiki/Combat/)

# Winning and Loosing
## Winning 

When all enemies are dead you win, ***wow***

You will get some xp and loot depending on the amount, type and strength of enemies

![billede](https://github.com/dowonut/tower/assets/72261569/ca8f05e8-f164-4065-af0e-86bde08574d0)


## Loosing
When you loose an encounter you will **loose 50%** of your currently held money, get sent back to the **slime fields** and be greeted by 

![billede](https://github.com/dowonut/tower/assets/72261569/8248c960-b6b6-40e6-bc04-11fe787031bf)


# Things you can and can't do in combat
You can 
* Fight
* Flee

You can't
* Travel
* Buy / sell stuff
* Eat
