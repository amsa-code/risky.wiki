Given a point A and a point B we have timestamped vessel positions for vessels travelling from *close to* A to *close to* B. (*Close to* is really defined by the set of positions chosen and the perpendiculars described below).

For both A and B we also have a heading corresponding to the angle of the perpendicular to the track at that point. We need to describe this perpendicular because if we are to appropriately aggregate the tracks into a route we need to accurately interpolate or extrapolate the start and end points of each vessel in terms of A and B. 

Choose a timestep say &delta;t (it might be 5 minutes).

For a vessel V predict the time and position of the vessel as (t<sub>0</sub>, p<sub>0</sub>) on the A perpendicular