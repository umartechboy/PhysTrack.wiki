This tool can let the user graphically determine a starting and ending frame and a region of interest.

![Video Trimming Tool Screenshot](http://i.imgur.com/3lwX5R6.png)

This GUI assumes to see a specific variable in the global workspace, namely vtt_vr2o_00. For a more useful usage, the GUI shouldn't be called directly, instead, TrimVideo should be used.

```matlab
% vro = PhysTrack.VideoReader; % define a video reader 2 object first
vroTrimmed = PhysTrack.TrimVideo;
```

The GUI contains a lot of useful tools which can be used in different scenarios. The seek bar is used to quickly walk through the whole video. The control buttons are used to precisely and carefully move to specific frames to mark the in/out frames. 

Kindly note that when working with compressed videos, the video trimming tool may take a very long time to scroll through different parts of the video. This problem and a possible resolve is suggested in VideoDecoder section on the 
<a href="https://github.com/umartechboy/PhysTrack/wiki/PhysTrack-Package#videodecodder">PhysTrack  Package page</a>