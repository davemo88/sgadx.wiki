# Welcome to the sgadx wiki!
  
sgadx stands for Signaling Game Ad Exchange. The following is an outline of our project:

1. Ad Exchanges
 1. Publishers & Advertisers
 2. Role of the Exchange
 3. Mechanism of the Exchange
 4. Third Party Data
 5. Attribution
2. Signaling Games
 1. Basic Model
 2. Equilibria
 3. Costly Signaling
 4. Recommenders and Verifiers
 5. Iterated Signaling Games
3. Ad Exchange Signaling Game
 1. Consumers
 2. Advertisers
 3. Auction Game
 4. Ad Game
 5. Data Providers
 6. Attribution
4. Simulation Results
 1. Naive Attribution
 2. Improved Attribution

# Intro

Our goal is to plausibly simulate a online ad exchange based on signaling games. Additionally, we want to provide some basic tools to facilitate the creation of other signaling game simulations (probably broken into separate repository later). This wiki will be used to document the code as well as project itself.

First we wish show that the basic function of an ad exchange is appropriately described by signaling games. Given that is the case, we will conduct simulations in which advertisers will periodically revise their strategy using the default ROI model used by real digital advertisers. We will replace the default model with our own in an effort to improve upon it. We will analyze the dynamics of the exchange under each ROI model.

# Ad Exchange Simulation Outline

An Ad Exchange is a technology platform that brings the supply and demand sides of online advertising together. The supply side consists of publishers. A publisher is an entity with ad space to sell, e.g. the owner of a website. The demand side is made up of advertisers who wish to show ads to consumers via the publishers' ad space.

The publishers' ad space is usually sold via an auction. Whenever a consumer visit a page which has ad space listed on the exchange, the advertisers have a chance to bid for the opportunity to show an ad. The winning advertiser's ad is displayed on the page the consumer is visiting and the consumer may then interact with the ad or perhaps ignore it completely.

We simulate this process using two variants of signaling games: the Auction Game and the Ad Game. Each iteration of our simulation consists of an Auction Game followed by an Ad Game.

## Auction Game



## DMPs
## closed auction of advertisers with good reps / good fits
