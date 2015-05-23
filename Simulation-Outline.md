Intro

We begin with the `Player` class. Since we are simulating signaling games, the `Player` class provides the attributes and functions we are used to in signaling games. Thus each player has features which describe its type and methods to send messages and perform actions. A basic `Player` object can be either sender or receiver in a signaling game.

For our ad exchange signaling game, we define four subclasses of `Player`: `Consumer`, `Advertiser`, `Recommender`, and `Verifier`.

