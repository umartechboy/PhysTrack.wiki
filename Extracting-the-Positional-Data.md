Once the video is ready for processing, and the objects for tracking are selected, one of the automated trackers are used to track the objects through the rest of the video.

## The Automated Object Trackers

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

### Binary Object Tracker (BOT)

The other tracker works on a background difference technique. Its called the Binary Object Tracker (BOT). The algorithm takes the first frame of the binary image and identifies objects by detecting connected regions. Each connected region is an object. Then it matches the location and size of these objects with the object collection given for tracking. By doing this, it actually tries to map each desired object with a detected object approximately sharing it's location and size. It then updates the new location of these objects and repeats the process through the rest of the video.

```matlab
vro = PhysTrack.VideoReader2; 
% select a video file, trim and crop it as required.
% Also, convert the video to binary using the GUI presented in the process.
obs = PhysTrack.GetObjects(vro); % Use the binary object detector to detect the objects
trajectories = PhysTrack.BOT(vro, obs);
% the algorithm tracks the objects throughout the video, also showing which objects lose the track.
% Eventually, it returns the trajectories in form of a struct containing sub-structs named tpX,
% namely, trackPointX for each object identified in the second step. 
```

## Real World Coordinate System 

Both of the trackers return the trajectories in Image's native coordinate system. It is obvious that we need to convert this data to some real world coordinate system with appropriate distance units. For this purpose, PhysTrack includes a Coordinate System Tool. 

We can either define a stationary coordinate system which remains at a fixed place of the image through out the video, or we could stitch a coordinate system to one or two trajectories. When stitching to one point, a coordinate system will move through out the video with that tracked point without changing the orientation. When stitching to two points, the system will also rotate with the two points in addition to translation.

Read more about the <a href="https://github.com/umartechboy/PhysTrack/wiki/Coordinate-System-Tool">Coordinate System Tool</a>
