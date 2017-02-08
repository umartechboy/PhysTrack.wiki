Once the video is ready for processing, and the objects for tracking are selected, one of the automated trackers are used to track the objects through the rest of the video.

### Kanade Lucas Tomasi Tracker (KLT)
PhysTrack includs a KLT based tracker which uses the KLT algorithm from computer vision toolbox of Matlab to automatically track the desired objects through the video. The tracker identifies some distinct trackable points, called "features", in the small region of interests of the objects and tries to track them in the coming frames. Corners and tiny objects are the ideal features to be tracked. A track point may also lose track somewhere between the processing and the user must manually remove those points using the KLT track point filtration tool. The tracker then averages the position of these trackers in each individual frame to obtain the trajectory of the selected object in all of the video.

Following code can be used to use a KLT tracker.

```matlab
vro = PhysTrack.VideoReader2; % select a video file, trim and crop it as required.
obs = PhysTrack.GetObjects(vro); % graphically select all the objects to be tracked
trajectories = PhysTrack.KLT(vro, obs);
% the algorithm first tracks and continuously shows the progress of the process. 
% Once done, it presents a GUI to filter out the wrong track points. 
% Eventually, it returns the trajectory in form of a struct containing sub-structs named tpX,
% namely, trackPointX for each object identified in the second step. 
```