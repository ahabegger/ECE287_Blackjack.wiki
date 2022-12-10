# **Purpose of Module**

Dealer.v is the module responsible for storage of the dealer card values and determining if the requirements for blackjack have been met. Also calls the random module to receive a set of five random cards.

# Card Logic
	
> Card_code % 13 + 1 == card_value
>
> Aces = 1

**Suit Order:** Hearts, Diamonds, Clubs, Spades

**Card Examples:**
	
8'd0 - Ace (Hearts)

8'd1 - 2 (Hearts)
	
8'd11 - Queen (Hearts)
	
8'd12 - King (Hearts)
	
8'd13 - Ace (Diamonds)
	
8'd14 - 2 (Diamonds)
	
8'd39 - Ace (Spades)
	
8'd51 - King (Spades)

# **Place in Hierarchy**

![image](https://user-images.githubusercontent.com/79123947/206789032-1c17392c-3551-4501-ad33-afff553a9953.png)

# **Inputs and Outputs**

![image](https://user-images.githubusercontent.com/79123947/206788951-3b2864cc-1d0a-481c-9d63-ac4431be9c2e.png)