# What is room accretion

If you really want to get into it, Brian Walker, the creator of Brogue, talks about it quite in depth. A lot of information can be found on the Brogue fandom wiki too. However, simply put, room accretion is the method of procedural generation wherein you generate a room, and then procedurally connect that room to other generated rooms. Most of the time, creating a branching tree structure. The devil is in the details of determining when, where, and how to connect the rooms as they're being accrued repeatedly.

# How I use room accretion

Although I tried to use Brian Walker's approach initially; where he generates a room with doors (and occasionally a corridor) then connects that to another room by aligning the door. I have since constructed my own method that I have found suitable for me. Like with all procedural content, I think that's the best way to go. So in my method, instead of connecting doors to doors, I simply slide the room over the coordinates of an already generated room until `x` number of walls overlap. Once that condition is met, I then check if this room would intersect any other rooms previously placed that are not the `target` room. If that condition is also met, then the room can be placed.

I take special consideration into certain room types, such as hallways, but I'll get into that later.

# Since I don't connect with predetermined door locations, how are doors factored?

Since I always overlap `x` number of walls with the room I'm connecting to, there is always `x` number of candidates for a door. Since a door is always going to be placed at the boundary of two existing rooms. Therefor, I iterate over each overlapped wall and determine which is the best candidate for the door (randomly). There are some kinks in this method, however. For instance, if you diagonally connect two circular rooms, the door is often placed on a diagonal tile. (where there are more than 2 floor tiles adjacent). For this reason, I have a post-process system to determine which direction the door should be accessible by, and insert walls in the two opposite directions. For example: If a door is to be traversed east/west. Then the north/south tiles should always be walls.

# What about corridors and hallways?

This is a soft spot. Undoubtedly using Brian Walker's method would have netted me much easier corridors and hallways, but I digress. My method for implementing corridors is parallel with room accretion. Except, instead of placing a conventional `room`, I place a `hallway`. A hallway is a special room, wherein it's generated from a prefab with special conditions. Most notably, the floor, wall, and door tiles are already created. So when I generate a hallway and place it into the world, I do not resolve overlaps to determine door locations.

There's a lot more to this unfortunately. Since my previous rule of connecting rooms only factors in overlapping wall tiles, I had to extend that behavior slightly to also factor in hallways. For this reason, hallways will always have 2 ends, and those 2 ends will always have 1 door tile surrounded by 2 adjacent wall tiles. This is the "connection point". All other tiles are to be ignored by the placement, and other rooms. This ensures hallways are always connected-to and with at those designated connection points. The reason for this special behavior, is that if you simply generate rectangles (1x8 for example), then other rooms will try to connect at the mid-point (or anywhere along) of the hallway. Which makes for bad hallways.