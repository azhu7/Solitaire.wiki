Final Goal: Solitaire GUI
* GUI
* Solitaire Logic in Command Line
  * Game AI Wizard thingy
    * IDEA: Track if you have possible moves. If not, then informs you.
    * IDEA: Suggest move
  * Card
  * Deck
    * TODO: Change deck implementation
    * TODO: Make sure shuffle is actually random
  * Board
    * TODO: Test case for board print method
    * TODO: Verify use cases work correctly...easiest to do with print_board
    * TODO: Move cards from foundation back to cols
    * FIXME: Move multiple cards from one col to other!!!!!!!
    * FIXME: Automatically flip pile to col when col is empty and pile is not empty
    * IDEA: Maybe add a timer to game?
  * Driver
    * TODO: Implement game initialize
    * TODO: Implement game logic
    * TODO: Implement game close...win screen or just quit
* Use Cases
  * Card from queue to column
  * Card from queue to foundation
  * Card from column to column
  * TODO: Multiple cards from column to column
  * Card from column to foundation
  * Flip pile card
* Notes
  * Board layout:
  * Tableau (Columns and Piles)
  * Foundations
  * Deck
  * Card_Queue