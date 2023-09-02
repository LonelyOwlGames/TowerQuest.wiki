# What are they?

Chasms, otherwise known as Lakes, are `negative` spaces in the map that act as either a hazard, or bridge between gaps in rooms. Inspired by Brian Walker's Brogue implementation, chasms are great for utilizing characteristics other than walls and floors to construct dungeons that are pleasant to look at and explore. In my implementation a chasm is simply a construct of fill tiles, and edge tiles, where both respectively can be set to any number of other tile. For example, they can be made into pits, lava, water, etc.

# Implementation

Initially tried to to use a method wherein I flood fill empty pockets in the map (empty tiles completely surrounded by wall tiles) in order to generate large chasms that always connect with rooms. I like this idea, because it create very spacious and coherent chasms. However, this entirely relies on the map generating maps with these pockets which might not always happen. I also ran into a lot of difficulty with implementing this method because of how my data structure for rooms and tiles is implemented. If you're working on a game where your map is one data structure of tiles, then this method may be simpler. Here is an image describing how I was going to do it.
![main_large](https://github.com/LonelyOwlGames/TowerQuest/assets/142066197/22acd540-68b7-421b-b3de-39bc7d0eda98)
