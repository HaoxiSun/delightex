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

Example logic:
