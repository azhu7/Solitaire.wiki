Final Goal: Solitaire GUI
* GUI
* Solitaire Logic in Command Line
  * Game AI Wizard thingy
    * IDEA: Track if you have possible moves. If not, then informs you.
    * IDEA: Suggest move
  * Card
  * Deck
    * FIXME: Show previous cards one card_queue is exhausted
  * Board
    * TODO: Verify use cases work correctly...easiest to do with print_board
    * IDEA: Maybe add a timer to game?
    * IDEA: Add testing functionality for feeding in Stack of commands and having the game start at that point...SAVE GAME?
  * Driver
    * TODO: Implement game initialize
    * TODO: Implement game logic
    * TODO: Implement game close...win screen or just quit
* Use Cases
  * Card from queue to column
  * Card from queue to foundation
  * Multiple cards from column to column
  * Card from column to foundation
  * Get next three cards
  * Reset deck
* Notes
  * Board layout:
  * Tableau (Columns and Piles)
  * Foundations
  * Deck
  * Card_Queue