# Oceanic and In-land Depressions and Water Flow

## INTRODUCTION
Martin O'Leary came up with a very simple/efficient river generation heuristic:
* identify the most down-hill neighbor of every mesh point
* all water flows to that most down-hill neighbor
* erosion is a linear function of speed (determined by slope) and flow volume

This did a very nice job for river generation, but as nearly as I can tell, 
he had an approach to (but had not completed) lakes
and had not yet tried to address deposition. 
I wanted to implement lakes, alluvial deposition, and flood-plains
(the former being key land features, and the latter two creating farm land).
As I worked on this, I started to gain some appreciation for:
* How much complexity O'Leary avoided by the "all flows to the most downhill neighbor" simplification (we know where all excess water flows, and can calculate all flow in a single highest-to-lowest pass)
* The limitations of this approach for filling depressions and creating flood-plains (where water flows to places other than the lowest neighbor, or even up-hill).

There are a few related problems:
* deciding which points are ocean, and lakes
* filling lakes (from rain, and from rivers)
* redirecting all flow into a lake to its exit point
* spread water out over flood plains and around obstacles

### Defining the Ocean and Filling Lakes

The most obvious definition of ocean is "any point below sea level" ...
but that includes inland depressions (like "Death Valley"). 
My next attempt was:
* any sub-sea-level point along the edge
* any sub-sea-level point that borders an ocean point

Unfortunately, this is a recursive (i.e. computationally expensive) definition, and I wanted an O[N] solution.  The obvious solution was a lowest-to-highest enumeration where any sub-sea-level point who has a down-hill neighbor that is ocean, is ocean.  This heuristic fails for local depressions, which are evaluated BEFORE their (uphill) neighbors have been identified as oceanic.

There is a related problem involving inland lakes.  If they receive more water than they can absorb, they fill until they reach a point that drains to somewhere else; Then, all points in the depression should be considered to be part of that "somewhere else watershed" and the low point of the local depression should be treated as if it were up-hill from the exit point.

My approach was:
1. identify all depressions: low-points (that drain to nowhere) and their watersheds (points that drain to them).
2. for each depression, find the lowest neighbor that drains to somewhere else.  This, I will call the escape point.
3. designate the escape point to be down-hill from the low-point, and then raise all points in the depression (that are below the escape point) to be epsilon above the escape point.  This is necessary so that flow from these points is evaluated before and contributes to the flow through the exit point.

This consolidation of local depression into larger bodies is a recursive process (find a depression, find its exit point, adjust all points in the depression accordingly).  But 
(a) the number of depressions, and points in them is probably relatively small
(b) exit points can be found by walking the tree of neighbors until we hit the outer rim
and these seemed to me to be sufficiently bounded that the cost did not greatly concern me.

## ALGORITHMIC CONTEXT

We construct an array of (per Mesh Point) down-hill pointers in a single pass, noting for each MeshPoint, the index of the lowest down-hill neighbor.  If a Mesh Point is a local minimum, that index is -1.  We then identify the depressions in a second (not very) recursive lowest-to-highest pass:
1. sub-sea-level edges are defined to be ocean. 
2. a local minimum defines a depression.
3. anything else is in the same depression as its downhill neighbor.

Subsequent hyrdological processing (for water flux, absorbtion, erosion, and sedimentation) proceeds from highest-to-lowest, so that by the time we process any point, we already know how much water it has received from its up-hill neighbors.

## BETTER INFORMED ALGORITHMS

Mei, Decaudin, Hu:
* each cell has a terrain height and an (instantaneous) water level (associated with rain-fall and evaporation).
* water flows out of a cell based on hydrostatic pressure (differences in terrain and water height).  We can iteratively adjust the flow rates based on changing hydrostatic pressure.  Compute all four flows, and then normalize the result back to the available water.
* the iteration converges faster and avoids oscillation if we use the average of the last two heights rather than the last height.
* Given the length of the boundary between two cells and the dZ we can compute the flow velocity.
* Transport Capacity of a cell is a capacity constant * sin(slope) * |velocity| ... but this results in negligible erosion (despite velocity) at low slopes.  It may be useful to use a minimum value for slope.
* If C > disolved soil, some more erodes;  if C < disolved soil; some falls out;  There can be distinct capacity constants for disolving and precipitation.
* There is transport to/from each neighbor, and these must be normalized to the sum total velocity and soil remaining for transport.
* The evaporation rate is a function of the temperature ... and they say, of the volume (vs the area).