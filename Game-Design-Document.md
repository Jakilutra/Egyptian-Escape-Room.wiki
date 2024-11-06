# Ancient Cursed Collecting

![IMG_1997](https://github.com/user-attachments/assets/e56faf4e-de71-4bb2-ad4c-060f8260a0fd)
<br/>&emsp; &emsp; &emsp; &emsp; &emsp;_Art by Iqra Tanveer_
<br/>

## Overview

Ancient Cursed Collecting is a 2D top-down action-adventure video game featuring escape room gameplay.

The story is set in modern day, but is centred around an Egyptian temple built in an ancient Hellenistic style.

One day, the female protagonist, an archaeologist, uncovers part of the roof of this temple buried beneath the sands of the Sahara desert. While kneeling on top of this roof, she claws away at the sand to reveal the head of a statue of a snake. At first, she hypothesises that this could be a temple for Apep, also known as Apophis, the god of disorder. But as she uncovers more of the snake, she notices something strange—the markings on the snake don’t resemble any native Egyptian species. Instead, they appear to resemble those of an anaconda! She attempts to stand, but stumbles and falls down a chute, plunging her deep inside the temple. A series of puzzles now stand in the way of her escaping the temple and making it out alive!

Each puzzle revolves around moving her to collect coloured variants of gemstones in an efficient way and under a time limit which varies for each puzzle. Failure to acquire the necessary gem stone variants within the time limit results in the serpent god’s curse activating, which swaps the colours around of the gemstones randomly. This means the player is not able to tell, outside of memorising, which gemstone variants they are collecting, perhaps resulting in further delay. The player is rewarded with items for completing puzzles after they collect the necessary gemstones. These items can be used to make successive puzzles or subsections of puzzles easier, or be hoarded for a collector/completionist achievement.

### Controls & Interface

#### The Escape Room

* The player character’s movement is controlled by standard WASD keys.
* Holding down 1 key or 2 adjacent keys allows for a total of 8 directions of movement, 45 degrees apart.
* Movement in a direction causes the player character to speed up until they hit a maximum speed.
* The ‘P’ key is used to quickly restart a puzzle and its timer.
* A quarter of the room is displayed at once, with the camera following the player.
* There is a timer, as well as a points total and health bar displayed at the top of the screen.

#### The Inventory

* The inventory screen is accessible by toggling with Space. It takes up the whole camera view.
* WASD keys are used to navigate through highlighted power-ups, and ‘M’ consumes/activates a power-up.

### Core Gameplay Mechanic

The player character moves through different variants of gemstones [💎] to collect them. 

These gemstones spawn at the following rates:
* 40% for **$${\color{#00A550}Green}$$** — worth 1 point
* 30% for $${\color{#CE8946}Bronze}$$ — worth 10 points
* 20% for $${\color{#88878b}Silver}$$ — worth 50 points
* 9% for $${\color{#FFD700}Gold}$$ — worth 500 points
* 1% for **$${\color{#71d8ef}Diamond}$$** — worth 1000 points

The odds of spawning change based on the amount still ‘in the bag’. Gemstones aren’t put back in the bag until a puzzle is completed.

Each puzzle has a different set of locations where the gemstones spawn. The gemstones spawn in 5 different sets—once the player collects a set, another set is generated. Each set is generally more difficult to collect than the previous set. 

The rarity of the gemstones collected determines its value—each puzzle requires a certain amount of points to be deposited in a statue in order to clear it.

### The Curse Mechanic

Each puzzle has a different time limit to complete all 5 sets. If the player doesn’t clear the puzzle within the time limit, a curse activates. For early puzzles, this will just swap the colours around of the variants of how they appear until collected; but in later puzzles, it can change the appearance of multiple variants to a certain colour. The timer will start again after the curse activates, but when the times runs out for a second time, the player is force-restarted.

### Health & Enemy Damage

* For every puzzle, the player will start with five hearts [♥︎♥︎♥︎♥︎♥︎] and never exceed this amount. 
* Snake enemies cause a heart to be removed when the player character collides with them.
* The player has an invincibility period where their character flashes white for 2 seconds after a heart is lost.
* Snake enemies home in on the player when they are 2 or less tiles away.

### Motivational Comments

* Nice Job! – For clearing the first set within 20% of the time limit.
* Great! – For clearing the second set within 40% of the time limit.
* Excellent! – For clearing the third set within 60% of the time limit.
* Fantastic! – For clearing the fourth set within 80% of the time limit.
* Super Amazing! – For clearing the fifth set within the time limit.

## Replayability

The puzzles are designed to be replayed in order for the player to obtain faster times. The variants of gemstones are shuffled, but in a constrained way that tries to prevent very unlikely events being necessary for the best times and rewards good execution and strategy.

Alongside this, the puzzles can be repeatedly played to accumulate more of an item. There’s a cap of 9 for each item in the inventory, except for the keys and clues which are only obtainable once. The amount of an item in the inventory turns gold to signify a cap is reached. A percentage completion count also appears in the inventory. When it’s maxed out, the temple can be escaped.

This strikes a balance between completion (a state that should be accessible to most given enough time investment) and the endless pursuit of perfection in the form of faster times.

## Overworld

![IMG_1961](https://github.com/user-attachments/assets/ce08cc4d-2ad2-433c-8b94-067a49bb3288)

#### Puzzle Activation

Each puzzle apart from the first is activated by tracing a shape revealed by a cryptic clue.  5 tiles are lit up to highlight the tracing of these shapes. These tiles correspond to the latest 5 locations of the player character.

* Puzzle 1 – Trace a right angle of 5 steps that encloses the South West corner.
* Puzzle 2 – Trace a vertical line of 5 steps by the North West corner.
* Puzzle 3 – Trace a T-shape of 5 steps by the North East corner.
* Puzzle 4 – Trace a U-shape of 5 steps by the South East corner.
* Puzzle 5 – Trace a cross shape with 5 steps in the centre of the room.

Once the correct tiles have been lit up, a 3-2-1 countdown starts, allowing for the player to prepare for a fast start to their run. As for the cryptic clues, they are tied to game objects hidden in cages requiring a key to unlock. These cages appear once a puzzle is started, in the starting area; and once a puzzle is cleared, the player receives the key to enable the cage to be unlocked.

## The Inventory

#### Spare Gemstones [💎]

These are spare gemstones that the statue gives back. It gives back 5 of these per puzzle, with the same rates as before.

* $${\color{#00A550}Green}$$, $${\color{#CE8946}Bronze}$$, $${\color{#88878b}Silver}$$, $${\color{#FFD700}Gold}$$, and $${\color{#71d8ef}Diamond}$$.

#### Clues [?]

* Anubis’s Clue, Set’s Clue, Apep’s Clue, Apep’s 2nd Clue, and Mysterious Clue.

#### Keys [🗝]

* Anubis’s Key, Set’s Key, Apep’s Key, and Apep’s 2nd Key.

### Power-ups

Although the player can store up to 9 of an item, only 1 of each power-up can be used per puzzle.

#### Anti-Curse Items [☉]

* Crook of Osiris [𓋿: Resurrection God] — Movement is faster when the curse activates.
* Beak of Thoth [☾: Moon God] — Delays the curse for 10 seconds.
* Halo of Ra [☼: Sun God] — Prevents the curse from activating for the remainder of the set.

#### Disorder Items [𓆙]

* Staff of Set [𓌁: Desert God] – The gemstones are shuffled.
* Ankh of Anubis [☥: Afterlife Guide God]  – All gates currently locked will open, and all gates currently open will lock.
* Eye of Apep [𓁹: Snake God] –  Movement oscillates back and forth between fast and slow, 5 seconds periods.

#### Health Items [♥︎]

* Torch of Isis [╿: Healing Goddess] — Recovers 1 heart (20% health) after every set.
* Feather of Shu: [𓆃: Wind God] — Movement is faster for one set but only at full health.
* Star of Nut [✷: Sky Goddess] — Takes no damage for the remainder of the set.

## Puzzle 1: Anubis’s Scales

This puzzle centres around gates being locked and unlocked based on the current points collected so far. The strategy is to trigger this locking and unlocking at the right points in order to minimise the time spent clearing the puzzle.

![IMG_1963](https://github.com/user-attachments/assets/3788f9f1-d561-44f0-89d4-7ae185d171e6)

### Set 1

* **Maximum Points:** 92
* **Minimum Points:** 20

In the first set of gemstones, you have 12 green gems surrounding 3 green or bronze gems. Since bronze gems are only slightly less likely than green gems, there is a good chance at least one is a bronze gem. 

If they collect a bronze gem, and most of the green gems, the gate will lock, making their route slightly harder. Also the next set is to the lower right, so this part of the puzzle is designed to nudge the player towards deliberately missing some gems early and then going back for them to complete the set.

### Set 2

* **Maximum Points:** 709
* **Minimum Points:** 637

For the second set, a gate is locked preventing the gold gem from being acquired quickly. The player is forced to move around the perimeter, quite possibly having to pick up both silver gems so that the gate unlocks.

### Set 3

* **Maximum Points:** 3982
* **Minimum Points:** 3910

In the third set, there’s an unlock-able gate if you collect 1000 pts. The only way to unlock is to collect another gold gem first.

### Set 4

* **Maximum Points:** 5722
* **Minimum Points:** 5650

This fourth set tests you to determine which side to collect first, the silver side or the gold side. It turns out the gold side is the better option: 1040 vs 700. You’ll still need to grab a silver first if you want to ensure the unlocking though.

### Set 5

* **Total Points:** 6840

The final set takes you through a corridor-esque gate where you collect the remaining gems. The diamond gem awaits you at the end!

### Cursed Example

![IMG_1966](https://github.com/user-attachments/assets/1fb2d25e-9ffc-4a53-96c2-04c72fd6db80)

When the curse activates, green gems appear diamond blue, bronze gems appear silver, silver gems appear bronze, gold gems appear green and diamond gems appear gold.

### Rewards

* 1x Ankh of Anubis (first completion)
* 1x Anti-Curse or Disorder item (subsequent completions)
* 5x Spare Gemstones

## Puzzle 2: Set’s Shuffling

This puzzle focuses on gemstones being shuffled around when certain points thresholds are reached. Similar to the first puzzle, triggering the shuffling at the right point warrants some planning; but in addition, memorising the shuffled patterns of gemstones may help too.

![IMG_1970](https://github.com/user-attachments/assets/154ddeaf-8700-4881-9684-a9e3d59dee50)

### Set 1

* **Total Points:** 1250

For the first set, the gems swap according to the numbers they are given. These numbers don’t actually appear in the room, so you have to replay to get the hang of things.

So the goal is to navigate the X-shape once to activate the swap, the new gems then replace the old gems, so you don’t have to move to the lower X-shape. You still have to make sure you finish in a good place to start the second set in the upper right though.

### Set 2

* **Total Points:** 1360

In the second set, the idea is to go around the first loop twice. If you start with the 5 greens (10, 9, 8, 7, 6) and then move to the bronzes, you don't exceed 1300 until the last bronze. You can then go around the same loop collecting the other 10 pairs which have been swapped in.

### Set 3

* **Maximum Points:** 2516
* **Minimum Points:** 2026

For the third, the idea is to leave the gold gem until last in the left part, so the shuffle is only forced at the end.

### Set 4

* **Maximum Points:** 3780
* **Minimum Points:** 3290

In the fourth, if you already have a high points total, you are forced to move right; but as long as you leave the number 3 gold to the end, you only have to move for the 3, 4, 5 tiles on the right.

### Set 5

* **Total Points:** 6840

For the last set, you just have to speed towards the gold and the diamonds basically, as the what will net you 3000 points. If you are on the minimum points, you still only need a bronze more. Once you have 6300 points, you can clear the puzzle without having to collect all 100 gems.

### Cursed Example

![IMG_1972](https://github.com/user-attachments/assets/e6ac842c-6d7a-41e5-a244-209cdcd7ece6)

The green gems appear bronze, the bronze gems appear gold, the silver gems appear diamond blue, the gold gems appear green and the diamond gem appears silver.

### Rewards

* 1x Staff of Set (first completion)
* 1x Anti-Curse or Disorder item (subsequent completions)
* 5x Spare Gemstones

## Puzzle 3: Apep’s Snakes

This puzzle introduces enemy snakes, while featuring the gates and shuffling introduced in the previous puzzles.

![IMG_1957](https://github.com/user-attachments/assets/5e5d83eb-46af-4422-89f4-4fd2f23566f6)

### Set 1

* **Total Points:** 20

In set 1, the concept of the snakes is introduced. You simply have to dodge the snakes while collecting the 20 green gems. The gate unlocks to signify it is ready for set 2.

### Set 2

* **Total Points:** 2090

In this second set, collecting any gold gem or several silver ones will trigger the shuffle. The aim is to find a quick path while also avoiding the snakes.

### Set 3

* **Total Points:** 3260

For the third set, 20 more points will trigger the gate unlocking. There's also a shuffle happening after collecting the second gold gem. So, you will have to consider how many gems you collect before the gate and what order to collect the gems actually within the gate, in order for you to have a good path to set 3.

### Set 4

* **Total Points:** 3490

In the fourth set, there's not any obvious strategy to employ, but after five green gems or any 1 bronze gem, a 4-way shuffle will happen according to a gem's number. 

### Set 5

* **Total Points:** 6840

For the final set, the gems can be any non-green one (since all 40 green ones have been placed already) or non-diamond one. You don't need every gem, so as long as you can get all the gold and most of the silver, you can head to to the snake statue after collecting the diamond gem.

The shuffle will trigger straight away. You just have to hope a diamond or gold aren't shuffled to the final four gem tiles. 

### Cursed Example

![IMG_1968](https://github.com/user-attachments/assets/535ed11d-2642-4930-83aa-c45cf79c313d)

The green and bronze gems turn diamond blue, the silver and gold gems turn green, and the diamond gem turns bronze.

### Rewards

* 1x Eye of Apep (first completion)
* 1x Anti-Curse or Disorder item (subsequent completions)
* 5x Spare Gemstones

## Puzzle 4: Apep’s Revenge

Rather than triggering based on the point thresholds, the gemstone locations and gates now have two different states, each triggering one another 10 seconds apart. 

![IMG_1975](https://github.com/user-attachments/assets/32e0dd12-57fe-43ca-8e23-ecae46758bd5)

### Set 1

* **Total Points:** 510

For set 1, you just want to speed through every gem while avoiding every snake.

### Set 2

* **Total Points:** 1760

For the puzzle's second set, you have to decide whether to wait the 10 seconds out or get some gems beyond the enemy snake barrier. 

### Set 3

* **Total Points:** 4610

In the third set, the gates are unlocked to the right, so you are tempted to go through them to get all the A's, but will that be time-efficient when you realize all the B's are compact together at the top? The B's will inevitably switch to A's once the 10 seconds is up.

### Set 4

* **Maximum Points:** 5821
* **Minimum Points:** 4630

For the fourth set, you collect the non-diamond gems in a snake-like shape. The gate will unlock after 10 seconds, but it's surrounded by snakes. 

Can you get through there or do you have to go back through the snake-like shape you've just gone through? The latter means you have to travel further for the next set. 

### Set 5

* **Total Points:** 6840

In the final set, the diamond is hidden inside a wall that is permanent. The one catch is it that it time swaps with another gem, which is in a temporarily locked gate.

Once you have 6700 pts, it's time to go to the snake statue and get ready for the final puzzle.

### Cursed Example

![IMG_1979](https://github.com/user-attachments/assets/986ce1fd-851a-413b-a4b2-bb0b2937f478)

All the gems turn gold, so it's impossible to tell which is which.

### Rewards

* 1x Halo of Ra (first completion)
* 1x Any Power-up item (subsequent completions)
* 5x Spare Gemstones

## Puzzle 5: Yacumama’s Final Test

In the final puzzle, all the mechanics from the previous puzzles are used, in addition to rotating parts of the floor. The rotations can either be by value or be timed and 5 seconds apart.

![IMG_1992](https://github.com/user-attachments/assets/f649e30d-6758-48dd-86ea-c70f90d7df4b)

* Shuffle 2 is meant to be 3700 pts.

### Set 1

* **Total Points:** 1710

In the first set, you'll probably want to navigate through all the other gems to get to the diamond gem. This will trigger both a rotation and shuffle.  The shuffle will get you an outlier green gem and you can mop up the rest after.

### Set 2

* **Total Points:** 2350

For the second set, there's the potential for a gate, which you can't see down fully, to waste a bit of time after you get the gold and silver gems. It also blocks the other gems until you collect them.

The final thing is to take into account a time shuffle the swap three gems with another three. Collecting all gems will unlock the gate.

### Set 3

* **Total Points:** 3680

In the third set, the idea of a timed rotation is a introduced. So the idea is to take this rotation into account when you are collecting the gems on the square. There is also a time shuffle that mixed in gold and silver gems amongst the green ones.

### Set 4

* **Total Points:** 4810

In the fourth set, you have to decide whether it's best to go left or right basically, before climbing on the rotating rectangle.

This is a real test of managing multiple different timings.

### Set 5

* **Total Points:** 6840

And finally, in the final set, you mostly collect gems on the rotating squares, while waiting for the snakes to pass and for your path to the final snake statue to be revealed. Collecting every gem is required.

Collecting the gold gem to the left before the silver one in the top right is a possibility.

### Cursed Example

![IMG_1989](https://github.com/user-attachments/assets/f0e2c657-c1d2-456d-947b-e6e3faa80a2c)

All the gems turn green this time!

### Rewards

* 1x Star of Nut (first completion)
* 1x Any Power-up item (subsequent completions)
* 5x Spare Gemstones

## Escape the Temple!

With the player’s inventory maxed out, it’s time to escape! The exit door magically unlocks, sensing the player’s true worthiness. Beyond the door, a tunnel then leads to the outside. The player is then met with this screen:

![IMG_2001](https://github.com/user-attachments/assets/b220ea09-41d7-4fdf-90e2-589544822580)

## Sounds Checklist

* Receiving gems
* Receiving damage
* Receiving items
* Equipping a power up
* Locking and unlocking gates and cages
* Triggering a shuffle/state change/rotation
* Snake moving
* Clearing sets
* Starting and clearing puzzles
* Curse Activation
* Countdown
* Motivational comments

## Final Designer Thoughts

I'm a little concerned that things will either be too easy or too difficult with regard to how much time is left on the timer.

Although, I can see the power-ups helping mitigate some difficulty later on; and for early puzzles, I can set the player's speed to something reasonable relative to the timer.