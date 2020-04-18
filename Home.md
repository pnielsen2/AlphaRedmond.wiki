Welcome to the AlphaRedmond wiki!

	• Fix the grouping bug
		○ Comment code so it's presentable to Jan
		○ Get story straight on exactly what the problem is
		○ Send to Jan
		○ Fix the bug
	• Github
		○ Learn how to use Github
		○ Put everything on Github
		○ Migrate this list to work with Github
	• Separate project into multiple files
	• Implement AlphaZero trainer
		○ Generate game data using current best network using MCTS
			§ MCTS
			§ Fix scoring duplication bug
			§ Input to network is from the perspective of the current player, not in absolute terms.
			§ Choose moves proportionally to visit count for first 8 moves, then choose with most visits
			§ Implement dynamic PUCT
			§ Average in some Dirichlet noise (just to the root node): P(s, a) =(1 −ε)pa+εηa, where η∼ Dir(0.03) and ε= 0.25
			§ Chosen move becomes the new root node and subtree and statistics are saved
			§ Resign if below resignation threshold
			§ Implement automatic game over and scoring after 162 moves
			§ Find the lowest board state evaluation from the winner's perspective for each game and set the resignation threshold to the 5th percentile of these evaluation values
			§ Save Data
				□ For each board position, save the board state, game outcome (from the current player's perspective), and policy (visit counts/total rollouts). It was not clear from the alphago paper whether the temperature should go to zero for training as well as self-play (something I caught!) but in the ELF paper, they mention that they keep it fixed at 1 for training.
		○ Train network on game data
			§ Take a saved network
			§ Randomly sample a minibatch (size 512)
			§ Random Dihedral transformations
			§ Forward and backprop
			§ Momentum is .9, cross entropy for policy and MSE for value are equally weighted
			§ L2 regularization parameter is c= 10^-4
			§ Repeat 1000 times
			§ Save the network as a checkpoint
		○ Test latest network against current best bot to see if it's better
			§ Play 400 games with some randomness against the current best network
			
	• Get cuda working
	• Train
	• Website
	• Go Places to promote the website
		○ Life in 19x19
		○ r/baduk and r/cbaduk
		○ Ask for feature on goproyeonwoo, michael redmond, nick sibicky, dwyrin, haylee
		○ Usgo mailing list
		○ Gotham go group mailing list
		○ Us go congress
Chess