# **Knights of Rancor \- Task 3a Prototype Log**

## **Roles and hours**

Each person owns one piece of the prototype and plays every round. Sio is PM for all of 3a, so one person selects changes and keeps the log.

| Member | Owns | Outputs | Build (h) | Testing (h) | Changes (h) | Docs (h) | Total (h, max 8\) |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| Sio Hang Yiu (PM) | Running rounds | Round schedule, selected changes, assignments, change log | 1 | 4 | 1.5 | 1.5 | 8 |
| Henry Gu | Run structure, docs, recruiting | Room-to-room flow, upgrade cards, design process write-up, version photos, 3b tester list | 1.5 | 4 | 1 | 1 | 7.5 |
| Jedidiah Lindra | Combat rules | Knight sheet: health, light and heavy attacks, dodge, turn rules | 1 | 4 | 1.5 | 1 | 7.5 |
| Joseph Walter | Enemies (enemy controller) | Enemy behavior cards, boss card, room layouts, runs enemies by hand during tests | 2.5 | 4 | 1 | 1.5 | 9 |
| **Team** |  |  | 6 | 16 | 5 | 5 | **32 / 32** |

## **Prototype design**

The prototype is one castle run played on a grid in Google Slides (or paper), with one person controlling the enemies by hand from written rules.

**Core loop tested**

1. Enter a room  
2. Fight enemies with light and heavy attacks  
3. Clear the room  
4. Pick one upgrade card  
5. Repeat for 2–3 rooms  
6. Fight the boss  
7. Win or die, then restart

**What this prototype can and can't test**

| Can test | Can't test |
| ----- | ----- |
| Enemy attack patterns and warnings | Real-time combat feel and responsiveness |
| Light vs. heavy attack trade-offs | Animation timing |
| Room difficulty and enemy mix | Camera and 2.5D depth |
| Upgrade choices and run length | Art style |

**Components**

| Component | Owner | Link or location | Version |
| ----- | ----- | ----- | ----- |
| Grid board and room layouts | Joseph | [link](https://docs.google.com/presentation/d/12GstDgNgz0RCFzaCDy8dEv188A5LwlyujvQ3jyFvgro/edit?usp=sharing) | v1 |
| Enemy behavior cards (2–3 types) | Joseph | [link](https://docs.google.com/presentation/d/12GstDgNgz0RCFzaCDy8dEv188A5LwlyujvQ3jyFvgro/edit?usp=sharing) | v1 |
| Boss card | Joseph | [link](https://docs.google.com/presentation/d/12GstDgNgz0RCFzaCDy8dEv188A5LwlyujvQ3jyFvgro/edit?usp=sharing) | v1 |
| Knight sheet (health, attacks, dodge) | Jedidiah | [link](https://docs.google.com/document/d/1GjaaWjQCd-i8sUkeejxFZPdI3zr4qxWypi4SuBXFy0Y/edit?usp=sharing) | v1 |
| Turn / beat rules | Jedidiah | [link](https://docs.google.com/document/d/1GjaaWjQCd-i8sUkeejxFZPdI3zr4qxWypi4SuBXFy0Y/edit?usp=sharing) | v1 |
| Upgrade cards | Sio | [link](https://docs.google.com/presentation/d/1uU48-2VJ57GAZodSgyHaEFNA8hC5k6uuxiel3nNpKVk/edit?slide=id.p3#slide=id.p3) | v1 |
| Run flow (room order, restart rule) | Sio | [link](https://docs.google.com/presentation/d/1uU48-2VJ57GAZodSgyHaEFNA8hC5k6uuxiel3nNpKVk/edit?slide=id.p3#slide=id.p3) | v1 |

**Rule for the enemy controller:** if the person running enemies has to improvise a move, write it down. It is a missing rule and a change for the next round.

## **Schedule**

All three internal rounds finish by Nov 3 so the 3a write-up can go in Nov 4; outside user tests run Nov 4–9.

| Date | Milestone | Owner | Done |
| ----- | ----- | ----- | ----- |
| Oct 30–31 | Build v1 (all components) | Joseph, Jedidiah, Henry | ✅ |
| Oct 30 onward | Start recruiting 3b testers | Henry |  |
| Nov 1 | Round 1 \+ change selection | Sio | ✅ |
| Nov 2 | Round 2 \+ change selection | Sio | ✅ |
| Nov 3 | Round 3, then build final version | Sio, assignees | ✅ |
| Nov 4 | Submit 3a documentation | Henry compiles, Sio checks | ✅ |

## **Round 1 (tests v1)**

Date: 11/3 · Enemy controller: Joseph · Rooms played: all · Result (win / died in room boss): died

**Screenshot or photo of v1:** paste here.


**Observations during play** (anything the enemy controller had to improvise, rules people misread, moments that dragged)

Dash step changed to \+ tile moved, moving across the screen with nothing happening

**Member comments and recommended changes** (every member fills a row)

| Member | Role this round (knight / enemy controller / observer) | Comments | Recommended changes |
| ----- | ----- | ----- | ----- |
| Henry Gu | Observer | The balance of the characters is not good. Mage knight is very effective at clearing small enemies but has no counterattack ability against the boss. | Skeletons soldiers are able to be divided and split to two after it has been killed. This enhanced the strength of minor enemies.  |
| Sio Hang Yiu | Knight (Mage Knight) | The boss is too overpowered, in the v1 if the player cannot kill it instantly then player is cooked | Nerf the boss by limit the frequency of attacking |
| Jedidiah Lindra | Observer | Every floor seemed easy until it reached the boss. The balance is not that great. | Quick slash should be able to hit diagonally Barrels should decrease detect range (Mobs) |
| Joseph Walter | Enemy controller | Bit boring while the knight is just moving across the screen | Dash step affects tile movement, \+1 cooldown basic attack on mage, lower basic attack on mage |

**PM decisions** (Sio fills; rejected ideas stay with a one-line reason)

| Change | Suggested by | Selected? | Reason | Assigned to | Done |
| ----- | ----- | ----- | ----- | ----- | ----- |
| Dash stop affects tile movement | Joseph | ✅ | Dodge function not implemented | Sio | ✅ |
| \+1 cooldown basic attack on mage | Joseph | ❌ | Cooldown not suitable for mage |  |  |
| Lower basic attack on mage | Joseph | ✅ | Mage one shotting everything | Jedidiah | ✅ |
| Add more blocks and indestructible terrain in boss room | Henry | ✅ | It can weaken the boss’s ability  | Joseph | ✅ |
| Add blood return mechanism | Henry  | ❌ | Too complicated for this point in the project |  |  |
| Barrels should decrease detection rate | Jedidiah | ❌ | Too complicated for now |  |  |
| Quick slash should be able to hit diagonally | Jedidiah | ✅ |  Makes sense | Joseph/Jedidiah | ✅ |
| Skeleton able to split to two | Henry | ❌ | Too complicated |  |  |
| Melee knights have an additional move after attacking | Joseph | ❌ | Complicated to implement without making enemies inable to do anything, archived idea |  |  |
| Swift Steps (move \+1 tile upgrade card) | Henry | ✅ | Better than the original setting | Henry | ✅ |

**Change log for v2** (what actually changed):

* Dash stop affects tile movement/Swift Steps (move \+1 tile upgrade card)  
* Lower basic attack on mage  
* Add more blocks and indestructible terrain in boss room  
* Quick slash should be able to hit diagonally

## **Round 2 (tests v2)**

Date: 11/4 · Enemy controller: Joseph · Rooms played: 2 · Result (win / died in room 2): died

**Screenshot or photo of v2:** 


**Did Round 1 changes work?** (one line per selected change)

* Dash stop affects tile movement/Swift Steps (move \+1 tile upgrade card): wasn’t able to test  
* Lower basic attack on mage: wasn’t able to test  
* Add more blocks and indestructible terrain in boss room: wasn’t able to test  
* Quick slash should be able to hit diagonally: helps realism that characters can hit diagonally

**Observations during play**

Mage detection range was very high, melee characters take a lot of hits (gives the mage overwhelming advantage), whirlwind wasn’t able to be used that much

**Member comments and recommended changes**

| Member | Role this round (knight / enemy controller / observer) | Comments | Recommended changes |
| ----- | ----- | ----- | ----- |
| Henry Gu | Observer | Regular Knight doesn’t have an obvious characteristics. This role is generally weak | Add passive for regular knight: restore 10 hp at the end of every turn |
| Sio Hang Yiu | Observer | Knight(Regular Knight) is too weak, almost got killed by the Evil Mage | Add passive doging |
| Jedidiah Lindra | Knight(Regular Knight) | Enemy mages need a tune down. Upgrades weren’t available for whirlwind (Include rage and haze) | Decrease detect range, attack range or attack of mages Add upgrade cards that can upgrade your special skill |
| Joseph Walter | Enemy controller | Melee characters need a buff, enemies need a nerf | Lower the attack range of skeletons/evil knight, increase base attack power of knight (regular and heavy) |

**PM decisions**

| Change | Suggested by | Selected? | Reason | Assigned to | Done |
| ----- | ----- | ----- | ----- | ----- | ----- |
| Lower the attack range of skeletons and evil knight to 1 | Joseph | ✅ | Keeps them from attacking in unreasonable distance | Joseph | ✅ |
| Add passive for regular knight: restore 10 hp at the end of every turn | Henry | ❌ | Might be too unbalanced as players are able to keep running away to get back a lot of hp |  |  |
| Increase base attack of regular knight to 40 | Joseph | ✅ | Balance the strength of regular knight | Joseph | ✅ |
| Add upgrade card to heal for 20hp | Joseph | ❌ | Not fitting the game strategy |  |  |
| Decrease detect range, attack range or attack of evil mages | Jedidiah | ✅ | Evil mages too strong, this should keep it balanced without giving mage knight an advantage | Joseph | ✅ |
| Add upgrade cards that can upgrade your “special skill” (Whirlwind, Haze) | Jedidiah | ❌ | Kind of complicated to keep track of the level of those cards. |  |  |
| 40 % chance to activate passive dodging when getting hit. Up to 4 times | Sio | ❌ | Passive dodging difficult to implement |  |  |
| Boost the starting ATK for heavy knight from 20 to 30 | Henry | ✅ | Balance the strength of heavy knight | Henry | ✅ |
| Regular knight add dash skill: 8 tiles straight forward, but can’t attack afterwards | Henry | ✅ | Gives the knight more movement that it needs to get close to evil mages | Joseph | ✅ |

**Change log for v3:**

* Lower the attack range of skeletons and evil knight to 1  
* Increase base attack of regular knight to 40  
* Decrease detect range to 12 and attack range to 5 for evil mages  
* Boost the starting ATK for heavy knight from 20 to 30  
* Regular knight add dash skill: 8 tiles straight forward, 1 time per map

## **Round 3 (tests v3)**

Date: 11/4 · Enemy controller: Joseph · Rooms played: all · Result (win / died in room boss): died

**Screenshot or photo of v3:** 

**Did Round 2 changes work?** (one line per selected change)

* Lower the attack range of skeletons and evil knight to 1: yes, more realistic.  
* Increase base attack of regular knight to 40: couldn’t test.  
* Decrease detect range to 12 and attack range to 5 for evil mages: yes, made them more reasonable  
* Boost the starting ATK for heavy knight from 20 to 30: yes, able to kill skeletons in one shot now.  
* Regular knight add dash skill: 8 tiles straight forward, 1 time per map: couldn’t test.

**Observations during play**

Heavy knight attack radius didn’t make sense, retroactively changed to make sense during play.

**Member comments and recommended changes**

| Member | Role this round (knight / enemy controller / observer) | Comments | Recommended changes |
| ----- | ----- | ----- | ----- |
| Henry Gu | Knight(Heavy Knight) | Heavy knight has a relatively balanced value | Change the upgrade card, because the swift steps is the only one I keep choosing |
| Sio Hang Yiu | Observer | Heavy Knight has the best balance between stats among all the Knights | Lower the HP of the Boss |
| Jedidiah Lindra | Observer | Stomp has too much range Boss’ charging attack feels underwhelming | Decrease range of stomp by 1 Let it hit diagonally |
| Joseph Walter | Enemy controller | 300 hp worked really well, probably should up the hp of regular and mage knight | Increase regular knight to 150 hp and mage knight to 100 |

**PM decisions**

| Change | Suggested by | Selected? | Reason | Assigned to | Done |
| ----- | ----- | ----- | ----- | ----- | ----- |
| Increase regular knight hp to 150 and mage knight to 100 | Joseph | ✅ | 300 hp worked well for heavy knight, additional bulk should help | Joseph | ✅ |
| Decrease “stomp” range by 1 | Jedidiah | ✅ | Was able to hit from really far away | Joseph | ✅ |
| Let the boss’ charging attack hit diagonally | Jedidiah | ✅ | Didn’t use the charge much | Joseph | ✅ |

**Change log for final version:**

* Increase regular knight hp to 150 and mage knight to 100  
* Decrease “stomp” range by 1  
* Let the boss’ charging attack hit diagonally

## **Final version (v4)**

This is the version outside testers use in 3b and the rubric's "prototype after 3 rounds."

**Link to prototype:** [Knights of Rancor Test Prototype](https://docs.google.com/presentation/d/12GstDgNgz0RCFzaCDy8dEv188A5LwlyujvQ3jyFvgro/edit?usp=sharing)

**Screenshot or photo of final version:** paste here.

**Version comparison** (one line per version: the biggest change and why)

| Version | Main change from previous | Why (which feedback) |
| ----- | ----- | ----- |
| v1 | Starting build | — |
| v2 | Quick slash hit diagonally | Before we had it where the player or enemy could be diagonal to each other but not able to hit each other, which was awkward. |
| v3 | Evil mages detect range set to 12 and attack range to 5 | Evil mages were far more possible to deal with with a melee character. |
| v4 (final) | Regular knight hp increased to 150 and mage knight hp increased to 100 | 300 hp on the heavy knight worked really well and balanced certain aspects. |

**Known limits going into 3b:**

* There is no way to heal damage and some damage is required to be taken (heavy knight vs evil mage)  
* Prototype still can’t fully emulate the real time feel of this type of game  
* Despite testing each knight character they might not be fully balanced yet and some knights likely have a distinct advantage over others  
* Upgrade cards are fully balanced, they are either too powerful or don’t do anything