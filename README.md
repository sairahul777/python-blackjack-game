# 🃏 Blackjack Game — Python Console Project

A simple **Blackjack (21)** game built using Python for the terminal. This game simulates the classic card game where you play against the computer dealer. It includes score calculation logic, game decision rules, and even a fun ASCII art welcome banner.

---

## 🎮 How to Play

- Both the player and the computer get 2 cards.
- The goal is to get a score as close to **21** as possible without going over.
- **Face cards** (Jack, Queen, King) count as 10.
- **Ace (11)** can be counted as **1** if total score exceeds 21.
- The computer draws cards until the score is **17 or more**.
- Player can decide to `"hit"` (get another card) or `"stand"` (pass).

---

## ⚙️ Features

- 🎴 Random card dealing using `random.choice`
- 📊 Real-time score calculation
- 🤖 Computer follows dealer rules
- 💥 Ace logic for dynamic score
- 🔁 Replay option
- 💬 Interactive command-line prompts

---

## 🧠 Game Logic Summary

- Blackjack is represented as a score of **0** (used to check win condition).
- Ace (11) automatically turns into 1 if the total goes over 21.
- Win/loss/draw is decided by comparing player and dealer scores using `compare()` function.

---

## 💻 How to Run

1. Save the file as `blackjack.py`
2. Open terminal and run:

python black_jack.py


---

📁 File Structure


blackjack.py  # Main game logic


🎯 Learning Outcomes
Working with lists and random module

Function-based program design

Score tracking and condition handling

Game loop and user input handling



---


✅ Example Gameplay

<pre>

  


                                                                                   
88          88                       88        88                       88         
88          88                       88        ""                       88         
88          88                       88                                 88         
88,dPPYba,  88 ,adPPYYba,  ,adPPYba, 88   ,d8  88 ,adPPYYba,  ,adPPYba, 88   ,d8   
88P'    "8a 88 ""     `Y8 a8"     "" 88 ,a8"   88 ""     `Y8 a8"     "" 88 ,a8"    
88       d8 88 ,adPPPPP88 8b         8888[     88 ,adPPPPP88 8b         8888[      
88b,   ,a8" 88 88,    ,88 "8a,   ,aa 88`"Yba,  88 88,    ,88 "8a,   ,aa 88`"Yba,   
8Y"Ybbd8"'  88 `"8bbdP"Y8  `"Ybbd8"' 88   `Y8a 88 `"8bbdP"Y8  `"Ybbd8"' 88   `Y8a  
                                              ,88                                  
                                            888P"                                  




Do you want to play a game of black jack? type 'y' or 'n': y



your cards: [9, 10] current score: 19
computer first card: 3
type 'y' to get a new card or type 'n' to pass: n
Your final hand [9, 10], your final score: 19
computer's final hand [3, 10], computer's final score: 13
You win
Do you want to play a game of black jack? type 'y' or 'n': 



  
</pre>

