Influence Maps are a powerful Game AI pathfinding tool used to influence (as the name entails) the path selected by a unit to traverse in order to reach its goal. The main idea behind influence maps is to give each unit on a 2D (usually) grid a value, or influence, that propagates, or spreads, out across the map from the units location on the map. There is usually some formula involved for the propagation which controls how much the influence of a unit decreases as it gets further from the units location on the map. For example, the units position and its surrounding square might have an influence value of 100 and then spreading out to the next layer of tiles the value might decrease to 66 and then to 33 and then to 0. The influence value will not usually go below 0, but it might go to -1 to represent an impassible wall. When multiple units exist on the same influence map and each one uses the same formula for propagation, then each tile will hold a value of the sum of all influence values from units that are affecting those tiles. The tiles might even hold multiple, separate values to indicate different influence maps for different teams.

For the purposes of this project. I decided to work on a positive-negative basis for how my units will set up their influence. Essentially all units on the map will be given a unit type which affects the strength of their influence, and therefore their propagation values, but to differentiate between the teams, one team will use a positive influence while the other team uses a negative influence. Wherever, these units meet, they will reach a zero value at some given location and so those locations define where influence is at its weakest. Units will attempt to navigate towards the enemy towers and destroy these towers, by using pathing that is being affected by the influence maps. 

# Propagation Calculation
The Propagation Calculation used in this project involves getting the unit type to determine the strength of the propagation and from their using a formula based on distance to spread influence values. Areas that are closest to the unit have the greatest influence amount which decreases (or increases if on the negative team) by a set amount per cell away from the propagator. The maximum propagation distance is varied by unit type, but will ultimately reach a zero value. 

# Possible uses
 - Heat maps
 - Positioning and grouping of units
 - Defining borders for opposing groups
 - Provide player feedback when navigating enemy territory
 - Provide limits and set restrictions for AI pathfinding

To view the project and see the use of an Influence Map in a tower defense setting, see the video demonstration tab to the right.