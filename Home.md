Welcome to the code-club wiki!

I'm just testing the Git facilities to figure out how to use it.  So, if this is what I think it is, this would be the place to list your project ideas.  Describe the project, current state if any, future (finished) state and gaps.  So if I try this with my camera trap:

**Project Description:**
A simple and robust camera trap program to take pictures and/or short video clips based on motion activation.  The motion activation can be based on PIR or detecting movement on the camera module itself.

**Current State:**
I have a program working with a simple pushbutton which takes 1 picture when triggered, names the file with an ISO datetime stamp and saves it in a specified location.

**Future State:**
I need the camera to be activated by a PIR sensor (no motion detection on the camera for now) threshold at close range.  For a first pass, this will be still images only.  Once I know that works well, I will try to get video working.  What would be good is if the camera, upon detecting movement, takes a 5 second video, checks whether there is still movement after 5 sec and if so, continues to record to the same file.  It will keep on doing this until a timeout is reached (to prevent erroneous readings causing it to record forever and exhaust storage.

**Gaps (1 = small, 10 = large):**
* Need the camera to reset after taking a picture, to be ready to accept another push of the button/activation of the PIR threshold (2)
* Need to have it working reliably with PIR (5)
* Need to configure the Pi with a script which stops it booting the GUI and insted runs this Python program.  I have seen how to do that on the internet somewhere... (5)


**Future Additions/Developments:**
1. Once the fundamentals work reliably, I want this to be battery and/or solar powered.  Some intelligence needs to built in to notify the owner before the available power diminishes completely so that the owner is aware the trap is no longer running.  This could be done through power management hardware and code, or a simpler method could be that the device 'checks-in' every 24 hrs with some sort of notification.  For this to work, it needs some sort of wireless connectivity.
2.Wifi connectivity.  There are various 'how-tos' online describing how you can get a RPi to send you short notifications via Twitter.  This could be used to send capture metatdata to the owner of the device, as well as power management data.  There is also the future possibility of having the camera trap functioning as a webcam server so that a live feed can be streamed from it, although this is probably pretty power hungry.

