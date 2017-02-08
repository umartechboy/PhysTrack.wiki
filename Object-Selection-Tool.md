Both of the automated object trackers, the "BOT" and the "KLT", require a collection of objects in the very first frame of the video which they track through the reset of the video. To obtain the objects graphically, the object selection GUI is  great tool.
![Object Selection Tool](http://i.imgur.com/Mb5Nw4V.png)

Using the controls shown in the above screenshot, the user can manually identify the objects by drawing bounding boxes around them, remove them and modify them. It is also possible to try to automatically detect objects based on a binary threshold or movement detection. Both of the later method are not absolute and may not work in all the scenarios. Mostly, it is is desirable to manually identify the objects.

Following routine can be used to get a collection of objects in an RGB video

```matlab
vro = PhysTrack.VideoReaderObject; % Crop and trim the video to desired paramters.
obs = PhysTrack.GetObjects(vro); 
% and manually draw tight bounding boxes around the object
% pressing the "manually add objects" button each time
```

Following routine can be used to get a collection of objects in a binary video

```matlab
vro = PhysTrack.VideoReaderObject; % Crop, trim threshold the video to desired paramters.
obs = PhysTrack.GetObjects(vro); 
% Press the "detect binary objects" button to automatically detect all the objects based on the threshold of the first frame of the binary video.
```