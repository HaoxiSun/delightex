# 🎣 Math Fishing Adventure
**Final Game Design Document – Primary 5 Competition Version**

---

# 1. Game Overview

**Game Title:** Math Fishing Adventure  
**Platform:** Delightex  
**Genre:** Educational Math Game + Fishing Collection Game  
**Target Audience:** Primary School students (Primary 4–6)

## Game Concept

Math Fishing Adventure is an educational game where players answer math questions to catch fish. After answering correctly, players cast a fishing rod and catch a **random fish based on probability**.

Players can:

- Keep fish for their **collection**
- Sell fish to earn **coins**
- Use coins to buy **better fishing rods**
- Use coins to buy **costumes**

The goal is to **collect rare fish and upgrade equipment while practicing math skills**.

---

# 2. Core Gameplay Loop

The main gameplay cycle works like this:

1. Player receives a math question  
2. Player enters an answer  
3. If correct → player goes fishing  
4. A random fish is generated  
5. Player chooses **Keep** or **Sell**  
6. Selling fish gives coins  
7. Coins are used to buy **rods or costumes**  
8. Player continues answering questions  

This loop encourages **continuous math practice and progression**.

---

# 3. Math Question System

Players must answer a math question before fishing.

## Question Types

| Type | Example |
|-----|-----|
Addition | 46 + 28 |
Subtraction | 92 − 37 |
Multiplication | 7 × 8 |
Division | 56 ÷ 8 |

## Game Logic

**If the answer is correct:**
- Fishing begins

**If the answer is wrong:**
- Player receives another question

This ensures the player **practices math repeatedly**.

---

# 4. Fishing System

After answering correctly, the player casts the fishing rod.

The fish caught is determined **randomly using probability**.

A random number from **1 to 100** is generated.

---

# 5. Fish Rarity System

| Rarity | Example Fish | Chance | Sell Value |
|------|------|------|------|
Common | Blue Fish | 50% | 10 coins |
Uncommon | Red Fish | 30% | 20 coins |
Rare | Golden Fish | 15% | 40 coins |
Legendary | Rainbow Fish | 4% | 80 coins |
Transcendent | Cosmic Fish | **1%** | **900 coins** |

## Random Generation Logic Example

Generate random number **1–100**.

| Number Range | Fish Type |
|------|------|
1–50 | Common |
51–80 | Uncommon |
81–95 | Rare |
96–99 | Legendary |
100 | Transcendent |

This system makes the **Transcendent Fish extremely rare and exciting**.

---

# 6. Catch Result System

After catching a fish, the player must choose:

## Option 1 — Keep Fish

The fish is stored in the **Fish Collection Book**.

Example collection screen:

| Fish | Collected |
|----|----|
Blue Fish | ✔ |
Red Fish | ✔ |
Golden Fish | ❌ |
Rainbow Fish | ❌ |
Cosmic Fish | ❌ |

Purpose:

- Encourage collecting all fish
- Show player progress

---

## Option 2 — Sell Fish

The player sells the fish and receives coins.

Coins are used for **upgrades and customization**.

---

# 7. Coin System

Coins are the main currency.

Players earn coins by:

- Selling fish
- Catching rare fish

Coins allow players to **progress and unlock new equipment**.

---

# 8. Fishing Rod Upgrade System

Fishing rods increase the chance of catching **rarer fish**.

## Rod Types

| Rod | Cost | Effect |
|----|----|----|
Basic Rod | Free | Normal probability |
Lucky Rod | 200 coins | Slightly better rare chance |
Golden Rod | 400 coins | Higher rare fish chance |
Divine Rod | **1800 coins** | Best chance for rare fish |

The **Divine Rod** is the most powerful rod and requires players to save many coins.

---

# 9. Example Probability Changes with Better Rods

## Basic Rod

| Fish | Chance |
|----|----|
Common | 50% |
Uncommon | 30% |
Rare | 15% |
Legendary | 4% |
Transcendent | 1% |

---

## Golden Rod

| Fish | Chance |
|----|----|
Common | 45% |
Uncommon | 30% |
Rare | 18% |
Legendary | 6% |
Transcendent | 1% |

---

## Divine Rod

| Fish | Chance |
|----|----|
Common | 40% |
Uncommon | 30% |
Rare | 20% |
Legendary | 8% |
Transcendent | 2% |

The Divine Rod gives the **best chance of catching rare and legendary fish**.

---

# 10. Costume System

Players can purchase costumes using coins.

Costumes change the **appearance of the character** but do not affect gameplay.

## Example Costumes

| Costume | Cost |
|------|------|
Fishing Hat | 100 coins |
Ocean Explorer Suit | 200 coins |
Golden Fisher Outfit | 300 coins |

Purpose:

- Personalization
- Fun visual rewards
- Motivation to earn coins

---

# 11. Game Screens

The game will contain several simple screens.

## Start Screen

Options:

- Start Fishing
- Shop
- Fish Collection

---

## Fishing Screen

Displays:

- Math question
- Input box for answer
- Fishing rod
- Ocean background
- Coin counter

---

## Catch Result Screen

Displays:

- Fish caught
- Keep button
- Sell button

---

## Shop Screen

Players can buy:

- Fishing rods
- Costumes

---

## Fish Collection Screen

Displays all fish types and which ones the player has collected.

This encourages players to **collect every fish**.

---

# 12. Educational Value

This game helps students practice:

- Addition
- Subtraction
- Multiplication
- Division

## Benefits

- Improves calculation speed
- Encourages repeated math practice
- Makes learning fun through gameplay

Students learn math **while playing an engaging game**.

---

# 13. Visual Design

Recommended theme: **Ocean fishing adventure**

## Visual Elements

- Ocean background
- Animated fish
- Fishing rod animation
- Coin icons

## Style

- Bright colors
- Friendly cartoon graphics
- Simple interface for young players

---

# 14. Sound Effects (Optional)

Possible sounds include:

- Water splash when fishing
- Coin sound when selling fish
- Correct answer sound
- Special celebration sound for rare fish

These effects make the game more exciting.

---

# 15. Programming Concepts Required

To build this game in Delightex, the following programming concepts are needed.

## Variables

- `coins`
- `rodType`
- `fishType`
- `fishValue`

## Coding Concepts

- User input
- If / Else logic
- Random number generation
- Variables
- Simple menu system

These are **appropriate programming concepts for a Primary 5 student**.

---

# 16. Conclusion

Math Fishing Adventure is an educational game that combines **math learning with a fun fishing experience**. Players solve math problems to catch fish, collect rare species, earn coins, and upgrade their fishing equipment.

The game encourages students to:

- Practice mathematics
- Think strategically
- Enjoy learning through gameplay

By combining **education, randomness, collection mechanics, and customization**, the project demonstrates creativity and strong game design suitable for a **Primary 5 coding competition**.

Example logic:
