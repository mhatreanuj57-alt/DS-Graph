# Work through graph traversal traces

## Trace a breadth-first frontier

Start with A linked to B and C, both linked to D. Visit neighbors alphabetically.

After expanding A the queue is B, C. D appears once at depth two.

## Follow a depth-first return

Use undirected edges A-B, B-D and A-C. Visit B before C.

The traversal returns through B to A before entering C. Backtracking does not add new discoveries.

## Check an unreachable vertex

Add isolated E to a connected four-node graph and start from A.

E remains unreachable in a single-source trace. A full component sweep starts a separate traversal for E.

## Identify an articulation point

Join two triangles at a single shared vertex V.

Removing V leaves two disconnected edges. Removing an unshared vertex leaves one connected component.

## Trace a weighted relaxation

Use directed edges A to B of weight 6, A to C of weight 2 and C to B of weight 1.

Relaxing through C improves the distance to B from 6 to 3. The predecessor becomes C.
