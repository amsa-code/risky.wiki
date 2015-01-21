Given a point A and a point B we have timestamped vessel positions for vessels travelling from *close to* A to *close to* B. (*Close to* is really defined by the set of positions chosen and the boundary fragments described below).

For both A and B we also have a boundary fragment (perhaps a straight line for convenience) corresponding to the perpendicular to the route. We need to describe this perpendicular because if we are to appropriately time translate and time rescale the tracks into a route we need to accurately predict the start and end points of each vessel in terms of the positions on the A and B boundary fragments. 

Choose a timestep say &delta;t (it might be 5 minutes).

Choose a constant voyage duration T (say one day) that is an integer multiple of &delta;t.

For a vessel V predict the time and position of the vessel as (t<sub>0</sub>, p<sub>0</sub>) on the A boundary fragment. 

Translate all the positions of V in time so their origin is now t<sub>0</sub>  (t := t - t<sub>0</sub>) and then scale all the position times so that the time to travel from the A boundary fragment to the B boundary fragment is T seconds.

Now for i = 0 to trunc(T/&delta;t) predict the position of the vessel V (based on the translated and scaled times) at time i*&delta;t. That position is p<sub>i</sub>.

So for each vessel for each timestep i we have their adjusted position p<sub>i</sub>. For a given timestep i we thus have a set of positions P<sub>i</sub>. On the assumption that the vessels would spread out perpendicular to the route we seek to describe, we need an algorithm to deduce the spread and orientation of that perpendicular. We also will likely want to choose a subset Q<sub>i</sub> of P<sub>i</sub> that contains say z=90% of the points in P<sub>i</sub> but minimizes the physical spread of the points use that to calculate the spread and orientation of the route at that timestep.

For the case where between A and B there are multiple distinct routes, we would hope that an appropriate percentage z would pick out the *primary* route if one existed. If not the route width could be undesirably large and the route detection would be considered to have failed.
