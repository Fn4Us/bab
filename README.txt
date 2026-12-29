BAB WEBSITE — UPDATED PACKAGE

This package keeps the visual design of the Dictionaries page and applies it consistently across the site.

Files:
  index.html          Homepage
  site.css            Shared styling for all pages
  common/index.html   Dictionary links
  quiz/index.html     Thirteen-question language quiz
  unicode/index.html  Latin-script to Unicode converter
  wordle/index.html   Bab Wordle game

Installation:
1. Replace the repository's index.html.
2. Replace site.css in the repository root.
3. Replace common/index.html, quiz/index.html, and unicode/index.html.
4. Add wordle/index.html.
5. Keep bab.pdf and english.pdf in the repository root.

Wordle:
- Uses the original eight Bab words as both answers and accepted guesses.
- Answers and guesses may have different lengths; the board has five positions to accommodate the longest word.
- Provides six attempts, physical keyboard input, and on-screen keys.
- Uses duplicate-aware letter scoring (exact matches first, then misplaced letters).
- Prevents duplicate guesses and prevents input after the game ends.
- Has no external libraries or third-party scripts.

The homepage includes the existing Amazon book link and Scottsdale.org article link.
The quiz retains the original thirteen questions, answers, and scoring thresholds.
The Unicode converter retains the existing conversion mappings and dotted-word handling.
