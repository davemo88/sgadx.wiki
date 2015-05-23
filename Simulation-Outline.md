# Intro

Our goal is to plausibly simulate a online ad exchange based on signaling games. Additionally, we want to provide some basic tools to facilitate the creation of other signaling game simulations. This wiki will be used to document the code as well as project itself.

First we wish show that the basic function of an ad exchange is appropriately described by signaling games. Given that is the case, we will conduct simulations in which advertisers will periodically revise their strategy using the default ROI model used by real digital advertisers. We will replace the default model with our own in an effort to improve upon it. We will analyze the dynamics of the exchange under each ROI model.


Our ad exchange simulation consists of two sequential games: the Auction Game followed by the Ad Game.


# Players

We begin with the `Player` class. Since we are simulating signaling games, the `Player` class provides the attributes and functions we are used to in signaling games. Thus each player has features which describe its type and methods to send messages and perform actions. A `Player` object can be either sender or receiver in a signaling game.

For our ad exchange signaling game, we define four subclasses of `Player`: `Consumer`, `Advertiser`, `Recommender`, and `Verifier`.

## Consumers

`Consumer` objects represent the users who browse the internet and are shown ads.