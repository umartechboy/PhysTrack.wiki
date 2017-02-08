![Coordinate System Tool GUI](http://i.imgur.com/qLxxPRD.png)

This tool can be used to create a coordinate system. The user can define a distance calibration constant. As shown in above screenshot, using the coordinate system, controls, user can place the coordinate system at a desired place and orientation. Each operation is performed after pressing the respective button on the screen. Following Codes can be used to define different kinds of coordinate systems

```matlab
% create a video reader object if not already present
% vro = PhysTrack.VideoReader2;
[rwRCS, ppm] = PhysTrack.DrawCoordinateSystem(vro);
rwRCS = PhysTrack.DrawFloatingCoordinateSystem(vro, trajectory1, trajectory2);
rwRCS = PhysTrack.DrawFloatingCoordinateSystemNonRotating(vro, tracjectory);