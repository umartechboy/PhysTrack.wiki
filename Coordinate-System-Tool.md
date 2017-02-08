![Coordinate System Tool GUI](http://i.imgur.com/qLxxPRD.png)

This tool can be used to create a coordinate system. The user can define a distance calibration constant. As shown in above screenshot, using the coordinate system, controls, user can place the coordinate system at a desired place and orientation. Each operation is performed after pressing the respective button on the screen. Following Codes can be used to define different kinds of coordinate systems

```matlab
% create a video reader object if not already present
% vro = PhysTrack.VideoReader2;
[rwRCS1, ppm] = PhysTrack.DrawCoordinateSystem(vro);

% to obtain a floating coordinate system, we first need to track objects. then we will stitch our system to those objects.
objs = PhysTrack.GetObjects(vro); % graphically select up to two objects to be tracked
trajectories = PhysTrack.KLT(vro, objs);
rwRCS2 = PhysTrack.DrawFloatingCoordinateSystemNonRotating(vro, trajectories.tp1, rwRCS);
rwRCS3 = PhysTrack.DrawFloatingCoordinateSystem(vro, trajectories.tp1, trajectories.tp2, rwRCS);
```