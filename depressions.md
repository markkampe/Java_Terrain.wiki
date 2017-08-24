# Oceanic and In-land Depressions and Water Flow

## INTRODUCTION
There are a few related problems:
* deciding which points are ocean, and lakes
* filling lakes
* redirecting all flow into a lake to its exit point

The most obvious definition of ocean is:
* any sub-sea-level point along the edge
* any sub-sea-level point that borders an ocean point

Unfortunately, this is a recursive (i.e. computationally expensive) definition, and I wanted an O[N] solution.  The obvious solution was a lowest-to-highest enumeration where any sub-sea-level point who has a down-hill neighbor that is ocean, is ocean.  This heuristic fails for local depressions, which are evaluated BEFORE their (uphill) neighbors have been identified as oceanic.

There is a related problem involving inland lakes.  If they receive more water than they can absorb, they fill until they reach a point that drains to somewhere else; Then, all points in the depression should be considered to be part of that "somewhere else watershed" and the low point of the local depression should be treated as if it were up-hill from the exit point.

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

## THE PROBLEMS

The approach I have taken to consolidating local depressions into larger bodies is:
* find the exit point
* (TRICK) relocate all points in the local depression to be epsilon higher than the exit point, and preserve their relative height orderings (to ensure correct highest-to-lowest processing).
* make the exit point be the down-hill neighbor of the local minimum.
* re-designate all points in the local depression to be in the same depression as the exit point
* iterate until no further changes are made.

The good news is that this approach successfully consolidates local depressions until reaching something that drains to the ocean.  The bad news is that (despite many attempts) I have been unable to find a way to distinguish a sub-oceanic depression (that is legitimately ocean) from an inland sub-sea-level depression that drains to the sea but is not, itself oceanic.



