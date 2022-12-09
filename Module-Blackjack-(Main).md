Module Blackjack (Main)

***

Purpose of Module -

The purpose of the Blackjack Module is fourfold: 

(1) Operate the FSM

(2) Call the Display Modules (four_decimal_vals, two_decimal_vals)

(3) Call the Card Logic Modules (player, dealer) 

(4) Control the Display Toggle

Starting with the FSM which includes 24 states. The FSM includes 3 always blocks as used in class. The first always block handles the next-state protocols. An example of this is the BET state which includes an if statement with the condition of !key4 & bet > 16'd0 and the code executed if the condition is true is NS = C_2_WAIT and if false is NS = BET. See Home page for the state diagram that shows more next-state protocols. The second always block is controlled by the clock (PIN_Y2) and reset (SW[16]). This block has two parts. The first part resets the state to INITS (6'b000000) if reset is flipped. The second part has a case block that controls three variables (deal, value, total_money). The case block controls the deal variable by flipping it on during C_2_WAIT state triggering the random module in the dealer and player module to deal new cards. The case block controls the value variable by setting it to different card values (val2, val3, val4, val5) dependent on the state (C_2, C_3, C_4, C_5). The case block also controls the total_money by adding the bet value to it if wins and subtracting if loses. Lastly the state is set to the next-state. The last always block controls the outputs of win, tie and lose dependent on if states of WIN, TIE, and LOST are hit. 

***

Place in Hierarchy - 

![image](https://user-images.githubusercontent.com/79123947/206788207-8836f53e-a908-49be-8ade-4f48ffab24ee.png)

***

Inputs and Outputs - 

![image](https://user-images.githubusercontent.com/79123947/206788319-6b62996c-10cf-41c2-b33c-9451d71f561d.png)

***
