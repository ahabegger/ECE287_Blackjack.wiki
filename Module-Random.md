# Purpose of Module

Random.v is the module that is used to determine the value of the cards drawn by both the player and dealer. This module is able to generate the random values through the use of a LFSR that oscilates through the values of 0-51 with every tick, and pulls the value(s) held at the instance where it is called. Random.v takes the value from the LFSR, stores it, and the determines the value. Below are both the LFSR and formulas used to determine the aforementioned values.

![image](https://user-images.githubusercontent.com/79123947/206813849-dc7f2cd1-8e84-43ac-89a3-5978c4934b87.png)

# Place in Hierarchy

(Called by dealer module)

![image](https://user-images.githubusercontent.com/79123947/206789671-7ecacbd2-3e20-4847-a6d4-33864d5f211a.png)

(Called by player module)

![image](https://user-images.githubusercontent.com/79123947/206789506-8e91956e-e409-4035-ac13-c259fa39b803.png)

# Inputs and Outputs

![image](https://user-images.githubusercontent.com/79123947/206789461-d118ecb7-7cf9-42c3-8cd5-83a4ca37173a.png)
