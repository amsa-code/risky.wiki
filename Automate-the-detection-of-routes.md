Given a point A and a point B we have timestamped vessel positions for vessels travelling from *close to* A to *close to* B. (*Close to* is really defined by the set of positions chosen and the boundary fragments described below).

For both A and B we also have a boundary fragment (perhaps a straight line for convenience) corresponding to the perpendicular to the route. We need to describe this perpendicular because if we are to appropriately resample and rescale the tracks into a route we need to accurately interpolate or extrapolate the start and end points of each vessel in terms of the positions on the A and B boundary fragments. 

Choose a timestep say &delta;t (it might be 5 minutes).

For a vessel V predict the time and position of the vessel as (t<sub>0</sub>, p<sub>0</sub>) on the A boundary fragment. 

Translate all the positions in time so their origin is now t<sub>0</sub> and then scale all the position times so that the time to travel from the A boundary fragment to the B boundary fragment is T seconds.

Now for i = 0 to trunc(T/&delta;t) predict the position of the vessel V (based on the translated and scaled times) at time i*&delta;t

