This is an option for where we might put details about game mechanics to reference back to while developing.

Warning: take everything written here with a grain of salt, some ideas might seem ridiculous or impossible to implement, in that case I’ll scale the ideas down at a later point, working backwards from a grand ideal.

proximity based grouping + zeitgeist effects

"peoples"
* - have an origin point
* - start with nearly 100% congruent genetics
* - is a "group" of individuals

"groups"
* - can form naturally based on alignment
* - have group goals, as opposed to individual goals
* - group goals can conflict or align with individual goals
* - group goals are decided by governers
* - governers can be an individual or group

"sensors"
* - each group and each individual has them
* - is the ability to perceive "events"
* - this is important because information acquired from sensors must be transmitted, assuming an individual was not there to sense the event themselves (in short, there's a fog of war and memory mechanic)

"events"
* - anything that 'happens' so to speak
* - example:
*          	group forming
*          	group disbanding
*          	individual dying
*          	individual being birthed
*          	violence
*          	discovery of resources
*          	decision making (group or individual)
*          	Etc

"priorities"
* - each group/individual has them
* - when one priority ranks higher, said group/individual will 'prioritize' it
* - consists of needs and wants
* - ranking is based on 'emergency', and 'desire', emergency pertaining to survival
* - ie, if a group recognizes a growing threat, it will prioritize it over things like comfort, because threat to one's survival has higher 'emergency' than say getting 8 hours of sleep a night

the survival foundation
*  -survival = survivability score - comfort
*  -comfort = priority fulfillment levels
*  -priority fulfillment levels = priority level x fulfillment x time fulfilled or unfulfilled
*  -priority is based on 'emergency' and 'desire'
*  -high base 'desire' lowers 'emergency' multiplier (greediness/impulsivity)

the grouping rule
*  -in general, grouping increases survivability
*  -grouping is way easier with genetically compatible individuals (ie closely related)


basic test - random amount of resources, random guys, within sight, do something like 'interact', if perceived threat level is high enough, will 'attack', otherwise 'mostly ignore', after x amount of interactions, gain ability to group which raises survivability score, once grouped, random color is assigned to said group, groups also have perceived threat levels etc, but cannot communicate these ideas to other parts of the group unless they are within sight. perceived threat is determined by scarcity level, ie if resources are thin within sight, perceived threat increases. if hungry, infighting may start, and degrouping may happen.

class for units
class for groups
class for resources/obstacles

units have
*  -coordinates
*  -sight range
*  -color/group color (to help user visually identify groups)
*  -movement speed
* 	Varies on general build/age
*  -survivability score (steers the unit alongside comfort¹, if score reaches 0, dies)
*  -comfort (steers the unit alongside survivability score)
*  -perceived threat (by others)
*  -hunger (which factors into survivability score)
*  -states
* 	Coordinate related states
* 	Sense related states
* 	Survivability related states
* 	Comfort related states
* 	Multiple states can be active/true simultaneously
*  -interact function
* 	Changing states of objects, ex. campfire lit vs unlit
*  -group function
* 	Joining/leaving groups of other units
*  -attack function
* 	Check if target is within attack radius, if so then attempt attack (small chance  to whiff?), if not, chase
* 	If attack is successful, lower targets health (?), cooldown
*  -perceive threat function
*  -carry capacity
*  -age
* 	Changes capabilities to a certain degree, for instance ages 0-3 can’t attack
*  -general build
* 	Stocky/fat/skinny etc.

objects have
*  -coordinates
*  -size
*  -weight(?)
*  -impassibility
*      -Can units move over it? Ex. objects with > x size = impassable
