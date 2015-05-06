# Players

The players of our game have at least the following attributes:
* features - a vector of real numbers between -1 and 1. the dimension of the vector is defined in the configuration file.
* get_message - a function to generate a message. this is the message to be sent during a signaling game. it is a also a vector of real numbers between -1 and 1 with the same dimension as the players' features vector.
* get_action - a function to generate an action. this is the action the player during a signaling game. this needs to be 