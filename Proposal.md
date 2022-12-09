Alexander Habegger & Jake Hawkins

Doctor Peter Jamieson

ECE 287 Digital System Design

3 November 2022

Revised Proposal

***

## **Goal: Atari 2600 Blackjack Clone**

Our proposed project is to recreate blackjack on the DE2-115 board in a way similar to
that of the Atari 2600 blackjack game. This will be done through Verilog code, with the display
on the board outputting the given cards, and eventually the result of who wins. This game will
have one play type: the player versus a computer, where the computer acts as the dealer. This
game will mimic real blackjack, with the typical constraints on the dealer as to when to hold/hit,
and all of the standard options such as split, double down, hold, and hit will be available to the
player. These choices will be able to be made through multiple separate pin assignments and will
appear on the DE2-115 display. The cards available for play will be randomized out of a pool of
8 total decks creating 416 options, removing played cards from the potential count, and resetting
every 20 games. Finally, players will start with 200 credits and can wager a specific amount
(starting at 25) against the dealer through pin assignment. The game will continue to play until
the player either “breaks the bank” by reaching 1000 credits or reaches 0 credits, in both cases
the game will self-terminate.


***


## **Plan of Accomplishment**
Steps Module Designs

1. Establish output to the DE2-115
display panel.
Hold module - This module will not deal any
cards to the player/dealer when called, and
will move to the next step in the game
process.

2. Create a module that takes all 52 cards
from 8 decks and combines them in a
randomized order and takes the dealt
cards out of the pool.
Hit module - This module will deal another
card to the player/dealer until either hold is
selected, or a value over 21 is reached.

3. Create the code for stand, hit, split,
and double down.
Split module - This module will separate both
cards, allowing hit and stand to be done to
both cards.

4. Generate guidelines for the dealer
using if statements that are called
when the dealer should hit (values
under 17) and when the dealer should
stand (values 17 and over)
Double Down module - This simply doubles
the wager placed by the player.

5. Generate the player entity that will
receive cards and credits based on the
player's actions and results.
Result module - This module takes the final
values of both the player and dealer, as well as
the player wager, and compares card values to
determine the winner. Following a win on the
player's side, credits will be returned at a
value of double the bet. If the dealer were to
win, no credits will be returned to the player,
and if there were to be a push the player will
receive their bet back.

6. Develop a way & order for both the
dealer & player to receive their cards
from the randomized pool.

7. Create a hierarchy for the card totals
to decide who wins within the result
module.

8. Create a ‘win’ method to call when the
game concludes. This will consist of a
condition for paying back a 2-3 value
if the player wins and paying back
nothing if the player loses.

9. Create pin assignments that allow for
the modules/options to be accessed
physically by the player
