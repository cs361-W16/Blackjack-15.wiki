### CARD: 
As a player, I want the dealer and myself to be dealt two initial cards, one and two visible respectively, in order for me to make an informed decision on how to bet and/or proceed.

### CONVERSATION: 
Every request to the "new game" controller will reset the game state and deal two cards to the user(s) and the dealer

### CONFIRMATION:


### CARD: 
As a player, I want to be able to hit, stay, double down, or fold during my turn in order to increase my chances of winning.

### CONVERSATION:
We will need controllers for all of the possible user actions, as well as GET/POST routes for each.

### CONFIRMATION:


### CARD:
As the dealer, I want to hit when my cards total <17, and stay when they total >=17 so that I have optimal chance of beating the player.

### CONVERSATION:
Decision logic will need to be written in Game.dealerTurn() to handle both situations.

### CONFIRMATION:



### CARD: 
As a player, I want to be able to make bets during my turn if the rules of Blackjack allow, in order to increase the pot and possibly win more money.

### CONVERSATION:

### CONFIRMATION:


### CARD: 
As a player, I want my bet money to be doubled and added to my chips if I win the round, in order to be able to leave the game at any time with my money.

### CONVERSATION:
Implement logic that returns double the bet to the player if they win.

### CONFIRMATION:

