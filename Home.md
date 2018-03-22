## RaceBot Lab Report

### Objective:
The goal of this competition was to make a robot go around four corners without hitting the cones. 

### Background:
We're given a robot part of the TurtleBot 2 Family, specifically the TurtleBot2
As shown by the picture below. 
![Turtlebot family picture](http://www.turtlebot.com/assets/images/turtlebot_family.png)
We're also given a Asus Xtion Pro sensor which can both record RGB images and a depth image. It also has about a view of 58 degrees horizontal and a 45 degree vertical view.

However, we shrunk the base down until it's only one layer, for both the camera and the laptop to sit on top of. That unfortunately created some unforeseen problems. When the robot decelerated fast, the laptop would bump into the camera and reduce the field of view that the robot had. After this problem is repeated too many time, the robot would only be able to see the ground and nothing else, causing it to crash into walls and other things as it has "no vision". This problem was fixed by moving the camera to the bottom of our robot and thereby causing a very small and stable robot. 

### Hypothesis
Our hypothesis is that if we enter in the coordinate for a robot to move, then it would allow said robot to navigate around 4 cones twice without hitting anything.


### Approach:
Our solution is split into a two sections. The first section is considered the image segmentation phase.
It is the code below where we take only the images that are below a certain point and only if they're white enough. Then we segment that three times for our three different midpoints. On for the right, one for the left and one for the middle. The code below shows us the procedure.
![](https://cdn.discordapp.com/attachments/189921427716046848/418673594080559104/unknown.png)


### Final Results:

Our robot did not work very well. It only made it around 3 of the 4 cones and didn't even finish a lap. 

### Analysis:

These results show that this algorithm that we created is able to follow a track while staying within the boundaries provided using eight states. While we were able to follow the track consistently, there were times when the robot would break away from the track due to minor complications. These complications were most likely due to the sharp turns when three lines were found, causing sporadic movement that would lead to more sporadic movement until it finally diverged completely and left the track.

From experimentation, we also found that the robot, once settled into a route, would follow that route indefinitely, which is what we would expect from our algorithm, due to the static values that exist within each state. This made for a dependable algorithm that we could trust to follow the track a second time should it find that path after the first path around the track. This did however lead to the issue of the robot not taking the most optimal path around the track, which would help bring down the time even further. To fix this, we would have liked to implement a velocity controller based upon the relationships of the three centroids given by the lines on the left, center, and right. This was partially implemented when we determine which way to turn when three lines are found, but it still maintains a static speed just changing the sign. This additional functionality would have allowed our robot to avoid it's sporadic movement that led to the leaving of the track and allowed the robot to more closely adapt to exactly what is scene by the camera and the location of the lines.

### Conclusion

The goal was to follow a track, while staying within the boundaries and we have shown that this is achievable using eight states that have unique velocities that will be transmitted to the robot. This shows that this algorithm will provide a base to work from when working on tasks similar to this competition. For using this algorithm, it does require tuning for each state, depending on how the track is setup.

This leads to the main improvement to this algorithm as briefly mentioned in the analysis, which is to add a velocity controller within each state that sets the velocities, dependent on the relationship between the centroids that exist for lines on the left, center, and right. This would potentially allow the robot to follow any shape of track in either direction without any change to the program. This however, would require careful tuning and testing through multiple different environments before this could be proven to work for all tracks.