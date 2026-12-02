# Start-up Solver

## Problem
Small indie game developers have limited time and money, so choosing the wrong genre can sink a game before it launches. Start-up Solver helps a small developer decide what kind of game to make.

## What it does
Start-up Solver uses data on the 1,000 most-reviewed Steam games to answer three questions:
1. Which genres do players rate highest?
2. Which genres are crowded, and which are underserved?
3. Which genres keep players playing the longest?

A `StartupSolver` class runs all three and recommends the best opportunity: the genre rated 85% positive or higher with the fewest competing games. The app also uses the Gemini API to label game descriptions as singleplayer, multiplayer, or both, which the dataset doesn't include, and compares ratings across those labels.

## How to run it
1. Download `steam_games.csv` from this repository.
2. Open `Startup_Solver.ipynb` in Google Colab.
3. Click the folder icon on the left and upload `steam_games.csv` at the top level, not inside a folder.
4. Click the key icon on the left, add a secret named `GOOGLE_API_KEY` with your Gemini API key, and turn on Notebook access.
5. Click **Runtime → Run all**. The Gemini cell takes about a minute because it pauses between requests to stay under the free limit.

## Example output
**Highest-rated genres (average % positive reviews):** Indie 89.6%, Casual 88.6%, Simulation 86.7%. Lowest: Sports 76.2%.

**Longest playtime:** Massively Multiplayer 44.8 hours, Strategy 36.3 hours, RPG 32.4 hours.

**Best opportunity:** Racing, the genre rated 85% or higher with the fewest competing games.

**Gemini labels (sample of 10 games):** games with both singleplayer and multiplayer averaged 91.2% positive reviews, compared with 75.4% for multiplayer-only games. The sample is small because of free API limits, so this is a starting point, not a firm conclusion.

## AI Use Disclosure
- **Tools:** Claude (AI assistant) and the Gemini API (the app's outside tool).
- **What I asked Claude:** how to set up my GitHub repo, how to split games with multiple genres, how to structure my functions and class, how to call Gemini from Colab, and how to fix errors like FileNotFoundError, KeyError, and indentation problems.
- **What I changed:** [for example: the variable names, the 85% rating cutoff, comments, the questions in my text cells]
- **What I wrote myself:** my project idea, sub-questions, and proposal; I typed and tested all of the code in Colab.
- **Understanding:** I can explain every line of my code.
