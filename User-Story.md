### CARD: 
As a player, I want the dealer and myself to be dealt two initial cards, one and two visible respectively, in order for me to make an informed decision on how to bet and/or proceed.

### CONVERSATION: 
Whenever the game begins, the dealer and the player will have two cards. The dealer will have one card facing down, and the player will have both cards facing up.

### CONFIRMATION: 
Every request to the "new game" controller will reset the game state and deal two cards to the user(s) and the dealer



### CARD: 
As a player, I want to be able to hit, stay, and double down during my turn in order to increase my chances of winning.

### CONVERSATION:
The player will be able to hit, stay, double down, by hitting the respective buttons. Hit will add 1 new card to his hand, stay will make it the dealer's turn, and double down will double his bet.

### CONFIRMATION:
We will need controllers for all of the possible user actions, as well as GET/POST routes for each.


### CARD:
As the dealer, I want to hit when my cards total <17, and stay when they total >=17 so that I have optimal chance of beating the player.

### CONVERSATION:
The dealer has to hit unless his card value is 17 or greater. 

### CONFIRMATION:
Decision logic will need to be written in Game.dealerTurn() to handle both situations.



### CARD: 
As a player, I want to be able to make bets during my turn if the rules of Blackjack allow, in order to increase the pot and possibly win more money.

### CONVERSATION:
Player will hit the button "bet" and increase the bet by 1

### CONFIRMATION:
Every time the player hits the button the bet increases by one

### CARD: 
As a player, I want my bet money to be doubled and added to my chips if I win the round, in order to be able to leave the game at any time with my money.

### CONVERSATION:
Player will be able to double down to double his bet by hitting "Double Down."

### CONFIRMATION:
Implement logic that returns double the bet to the player if they win.

