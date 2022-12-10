# **Purpose of Module**

Dealer.v is the module responsible for storage of the dealer card values and determining if the requirements for blackjack have been met.

# Card Logic

Defining Card Logic (1-52)
	
Suit Order : Hearts, Diamonds, Clubs, Spades
	
8'd0 - Ace (Hearts)

8'd1 - 2 (Hearts)

8'd2 - 3 (Hearts)
	
8'd3 - 4 (Hearts)
	
8'd4 - 5 (Hearts)
	
8'd5 - 6 (Hearts)
	
8'd6 - 7 (Hearts)
	
8'd7 - 8 (Hearts)
	
8'd8 - 9 (Hearts)
	
8'd9 - 10 (Hearts)
	
8'd10 - Jack (Hearts)
	
8'd11 - Queen (Hearts)
	
8'd12 - King (Hearts)
	
8'd13 - Ace (Diamonds)
	
8'd14 - 2 (Diamonds)
	
8'd15 - 3 (Diamonds)
	
8'd16 - 4 (Diamonds)
	
8'd17 - 5 (Diamonds)
	
8'd18 - 6 (Diamonds)
	
8'd19 - 7 (Diamonds)
	
8'd20 - 8 (Diamonds)
	
8'd21 - 9 (Diamonds)
	
8'd22 - 10 (Diamonds)
	
8'd23 - Jack (Diamonds)
	
8'd24 - Queen (Diamonds)
	
8'd25 - King (Diamonds)
	
8'd26 - Ace (Clubs)
	
8'd27 - 2 (Clubs)
	
8'd28 - 3 (Clubs)
	
8'd29 - 4 (Clubs)
	
8'd30 - 5 (Clubs)
	
8'd31 - 6 (Clubs)
	
8'd32 - 7 (Clubs)
	
8'd33 - 8 (Clubs)
	
8'd34 - 9 (Clubs)
	
8'd35 - 10 (Clubs)
	
8'd36 - Jack (Clubs)
	
8'd37 - Queen (Clubs)
	
8'd38 - King (Clubs)
	
8'd39 - Ace (Spades)
	
8'd40 - 2 (Spades)
	
8'd41 - 3 (Spades)
	
8'd42 - 4 (Spades)
	
8'd43 - 5 (Spades)
	
8'd44 - 6 (Spades)
	
8'd45 - 7 (Spades)
	
8'd46 - 8 (Spades)
	
8'd47 - 9 (Spades)
	
8'd48 - 10 (Spades)
	
8'd49 - Jack (Spades)

8'd50 - Queen (Spades)
	
8'd51 - King (Spades)


More Logic for Card Values:	

- Card_code % 13 + 1 == card_value

- Aces = 1

# **Place in Hierarchy**

![image](https://user-images.githubusercontent.com/79123947/206789032-1c17392c-3551-4501-ad33-afff553a9953.png)

# **Inputs and Outputs**

![image](https://user-images.githubusercontent.com/79123947/206788951-3b2864cc-1d0a-481c-9d63-ac4431be9c2e.png)