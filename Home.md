Welcome to the code-club wiki!

I'm just testing the Git facilities to figure out how to use it.  So, if this is what I think it is, this would be the place to list your project ideas.  Describe the project, current state if any, future (finished) state and gaps.  So if I try this with my camera trap:

**Project Description:**
A simple and robust camera trap program to take pictures and/or short video clips based on motion activation.  The motion activation can be based on PIR or detecting movement on the camera module itself.

**Current State:**
I have a program working with a simple pushbutton which takes 1 picture when triggered, names the file with an ISO datetime stamp and saves it in a specified location.

**Future State:**
I need the camera to be activated by a PIR sensor (no motion detection on the camera for now) threshold at close range.  For a first pass, this will be still images only.  Once I know that works well, I will try to get video working.  What would be good is if the camera, upon detecting movement, takes a 5 second video, checks whether there is still movement after 5 sec and if so, continues to record to the same file.  It will keep on doing this until a timeout is reached (to prevent erroneous readings causing it to record forever and exhaust storage.

**Gaps:**

**Future Additions/Developments:**

