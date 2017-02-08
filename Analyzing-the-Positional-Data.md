Once the trajectories are extracted, its now time for analyzing the positional data. PhysTrack provides several tools to perform some important operations on the data including transformation, numerical differentiation, curve fitting, stitching and video plotting.

## TransformCart2Cart (trajectories, coordinateSystem) and InverseTransformCart2Cart (trajectories, coordinateSystem)

One of the very useful functions in PhysTrack is TransformCart2Cart. Once we have a coordinate system, we can transform our calculated trajectories to any coordinate system we define using the coordinate system tool. This function can work well with all three kinds of coordinate systems used in PhysTrack.

One interesting application of using a floating coordinate system is that we don't need complex transformation functions to view the trajectory of one moving object with reference to another moving object. We can simply stitch a coordinate system with the moving object and the coordinate system starts to move with the object. Transforming the trajectory from image's coordinate system to the floating coordinate system would give us out desired trajectory.

The inverse transformation is not a lot different. Once a trajectory is transformed in a specific coordinate system, inverse transforming it with respect to the original coordinate system will return the original trajectory from which that transformation took place.

```matlab
% select a video file, trim and crop it as required.
vro = PhysTrack.VideoReader2; 
% graphically select all the objects to be tracked
obs = PhysTrack.GetObjects(vro); 
% track the objects
% Once done, it use the GUI to filter out the wrong track points. 
trajectories = PhysTrack.KLT(vro, obs); 
% define a coordinate system
[rwRCS, ppm] = PhysTrack.DrawCoordinateSystem(vro); 
% transform into the coordinate system.
transformedTrajectories = PhysTrack.TransformCart2Cart(trajectories , rwRCS);
```

## GenerateTimeStamps(vro)

The trajectories of the objects are actually arrays of positional data. This data isn't very useful without knowing the time stamps at which that position is observed in the video. This function uses the frame rate information of the video to generate time stamps for the tracked points. 
```matlab
% vro = PhysTrack.VideoReader; % define a video reader 2 object first
t = PhysTrack.GenerateTimeStamps(vro);
```

## StitchObjectToPoints(PointOrPointsToStitch, Trajectory1, Trajetory2)

Object Stitching is an extremely useful technique primarily inspired from Adobe After Effects. The idea is to find out the trajectory of an object/point on the object, on which we cannot attach a physical track marker for tracking. So instead, we track the trajectories of two other points and affix the required point with the computed trajectories. You can read more on this technique in <a href="http://physlab.org/wp-content/uploads/2016/03/primer_videoTracking.pdf">This Document</a>

To stitch a graphically acquired point with an object with two track marker, we can use the following code:

```matlab
% suppose we have untransformed trajectories of two points on the same rigid body as "traj.tp1" and "traj.tp2", and the video reader 2 object as vro.
% We can acquire a point from user using ginput().
% display a new figure
figure;
% fetch the first frame of the video
imshow(PhysTrack.read2(vro, 1));
% acquire the point
P1 = ginput(1);

% stitch this point to the trajectory
trajofP1 = PhysTrack.StitchObjectToPoints(P1, traj);
```
 
## GetAngDispFrom2DtrackPoints(traj1, traj2)

When we have the trajectories of two points on a rigid body, we can compute its angular displacement without knowing the center. Angular displacement will actually be the angle of the vctor formed by the two points whose trajectory is known. You can read more on this technique in <a href="http://physlab.org/wp-content/uploads/2016/03/primer_videoTracking.pdf">This Document</a>

```matlab
% suppose we have untransformed trajectories of two points on the same rigid body as "traj.tp1" and "traj.tp2"
dAng = PhysTrack.GetAngDispFrom2DtrackPoints(traj.tp1, traj.tp2);
% actually, while working with struct, we also can simplify it even more, 
% the following statement will give the same result as the previous one
% dAng = PhysTrack.GetAngDispFrom2DtrackPoints(traj);
```

## deriv(xdata, ydata, order)

Numerical differentiation is a very important part of the analysis. For example, we can differentiate displacement computed from the trajectories of the objects with time to obtain velocity and acceleration. 

% suppose we already have a trajectory named "traj", and time stamps named "time"
horizontalVelocity = deriv(time, traj.x, 1);
verticalAcceleration = deriv(time, traj.y, 2);

## lsqCFit(xdata, ydata, dependent, model, independent, startingValues)

This function uses the Matlab's in-built curve fitting tool "cftool" to optain a least squars fit of the xdata and the ydata on a mathematical model. Suppose we need to fit the displacement obtained from a trajectory on Newton's second equation of motion, then we could use the following code

```matlab
% suppose we have the displacement as "disp", time stamps as "time", and we need to 
% fit this data in the model S = So + Vi * t + 0.5 * g * t ^ 2, (So, Vi, and g are unknown).

dispFit = PhysTrack.lsqCFit(time, disp, 'S', 'So + Vi * t + 0.5 * g * t ^ 2', 't');
% use the fit result to find displacement at some interval 0.452)
dispAtMyTime = dispFit(0.452);
```
## VidPlot(vro, xdata, ydata)

This tiny function can create a video plot of the given data. It previews the x and the y data on the actual frame using a continuously changing color. This way, one can visualize how the trajectory was constructed, which, definitely, is useful in  understanding the physics behind the motion.


```matlab
% suppose we have the trajectory of a track marker as "traj", and the video reader as "vro"
% Create the video plot
VidPlot(vro, traj.x, traj.y);
% the function automatically allows the user to specify a file for saving the video into.
```
