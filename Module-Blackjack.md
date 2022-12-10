# **Purpose of Module**

This module acts as the top level module and facilitates the function of the program. The purpose of the Blackjack Module is fourfold: 

(1) Operate the Finite State Machine

(2) Call the Display Modules (four_decimal_vals, two_decimal_vals)

(3) Call the Card Logic Modules (player, dealer) 

(4) Control the Display Toggle

### Finite State Machine

Starting with the FSM which includes 24 states. The FSM includes 3 always blocks as used in class. The first always block handles the next-state protocols. An example of this is the BET state which includes an if statement with the condition of !key4 & bet > 16'd0 and the code executed if the condition is true is NS = C_2_WAIT and if false is NS = BET. See Home page for the state diagram that shows more next-state protocols. Below is an example of the next state module described above and some other examples: 

![image](https://user-images.githubusercontent.com/79123947/206814109-60733d6c-e4fc-42ba-a934-5ee84878f2b3.png)

The second always block is controlled by the clock (PIN_Y2) and reset (SW[16]). This block has two parts. The first part resets the state to INITS (6'b000000) if reset is flipped. The second part has a case block that controls three variables (deal, value, total_money). The case block controls the deal variable by flipping it on during C_2_WAIT state triggering the random module in the dealer and player module to deal new cards. The case block controls the value variable by setting it to different card values (val2, val3, val4, val5) dependent on the state (C_2, C_3, C_4, C_5). The case block also controls the total_money by adding the bet value to it if wins and subtracting if loses. Lastly the state is set to the next-state. The last always block controls the outputs of win, tie and lose dependent on if states of WIN, TIE, and LOST are hit.

### Display Modules

Now we have the three Display module calls. The first display module call is of four_decimal_vals and its purpose is to display the total money. The second display module call is of two_decimal_vals and its purpose is to display the display1 variable (See 'Display Toggle' Section). The third display module call is of two_decimal_vals and its purpose is to display the display2 variable (See 'Display Toggle' Section). 

![image](https://user-images.githubusercontent.com/79123947/206795374-4abec2f4-448e-4277-ad4b-1ec0f3aa8880.png)

### Card Logic Modules

The third purpose is the Card Logic modules calls of player and dealer. The player module focuses on finding the value of the player's hand if the player has two cards, three cards, four cards, or five cards. The dealer module focuses on finding the value of the first card given to the dealer and the value of the completion of the dealer's turn.  

![image](https://user-images.githubusercontent.com/79123947/206795925-f1bb4729-8b32-41e9-97d3-7721651c3742.png)

### Display Toggle

The last purpose of the Blackjack module is to toggle what is displayed by the two pairs of seven segment displays. When KEY3 is held down then the first pair displays the Dealers hand value and the second pair displays the Players hand value. When KEY3 is not held down then the first pair displays the current state and the second pair displays the bet amount.

# **Place in Hierarchy**

![image](https://user-images.githubusercontent.com/79123947/206788207-8836f53e-a908-49be-8ade-4f48ffab24ee.png)

# **Inputs and Outputs**

![image](https://user-images.githubusercontent.com/79123947/206788319-6b62996c-10cf-41c2-b33c-9451d71f561d.png)

