# CS 370 | Pirate Intelligent Agent

[Vandenberg_Raymond_ProjectTwo.ipynb](Vandenberg_Raymond_ProjectTwo.ipynb)

This agent uses deep Q-learning to train the pirate to find treasure in an 8 x 8 maze. This challenge lay in making sure the pirate found the treasure no matter where in the maze they started without being able to show it a map to follow.

## What code was I given, and what did I write?

Included in the project were the maze and the rewards in TreasureMaze.py, the replay memory in GameExperience.py, and a notebook file with the neural network, some helper functions, and an outline of qtrain() where I needed to implement the training process.

In qtrain(), I set up each game at a random location, reducing the randomness over time, and saved results after each movement, while training the network using previous game history and updating the target networks every 50 moves. I kept track of wins to trigger an agent evaluation at certain points.

## What do computer scientists do, and why does it matter?

Computer scientists translate a problem to steps that a computer can do and determine metrics for success. In this case, the neural network had to calculate an expected score of a certain action. What mattered from the perspective of playing the game was if the pirate successfully finished it regardless of their starting position.

## How do I approach a problem as a computer scientist?

I first determine what constitutes success and divide the problem up so it can be tested. In this project, the success of training is separate from the success of playing in the end. In the training portion, the pirate won 230 times in 420 trials, and the last 32 were all successes, which justified trying the agent from every playable starting cell with exploration off to see if the training was successful enough. The pirate did pass.

## What are my ethical responsibilities to users and the organization?

It is my responsibility to keep user data safe, evaluate the software for possible harm to individuals and the business, and report enough details to let my teammates assess whether it can be released. Without proper documentation, there would have been a risk of a false 100% success rate without the detail on how that success rate was achieved. I would explain to the audience that the success rate was based on the 32 games played at the end of the learning cycle. I would emphasize that it was one maze that I used, and more tests are needed before I claim that an agent successfully plays any maze.

## Running the notebook

There are some trained outputs already in this notebook. To run it again, put `TreasureMaze.py`, `GameExperience.py`, and `requirements.txt` from the course materials in the same folder and run the notebook's cells one by one in Jupyter. Results will vary as training is random due to random starting and moves.
# cs370
