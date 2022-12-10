# Purpose of Module

Player.v is responsible for storing the values of the drawn cards and then determining if they meet the requirements for blackjack each time around. Also calls the random module to receive a set of five random cards.  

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

# Place in Hierarchy

![image](https://user-images.githubusercontent.com/79123947/206789268-5a264753-52ca-4530-8165-68cb55ae52ad.png)

# Inputs and Outputs

![image](https://user-images.githubusercontent.com/79123947/206789169-56172ebd-cfbf-4a21-8855-8ecc9b52bd76.png)

