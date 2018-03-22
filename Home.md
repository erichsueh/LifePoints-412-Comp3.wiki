## RaceBot Lab Report

### Objective:

To program a robot to follow a a track going counter-clockwise, while staying within two lines to denote the track. The track is shown below as follows.
![](https://github.com/erichsueh/LifePoints-412-Comp2/blob/master/P1000211.JPG?raw=true)

### Background:
We're given a robot part of the TurtleBot 2 Family, specifically the TurtleBot2

![](http://www.turtlebot.com/assets/images/turtlebot_family.png)
We're also given a Asus Xtion Pro sensor which can both record RGB images and a depth image. It also has about a view of 58 degrees horizontal and a 45 degree vertical view.

However, we shrunk the base down until it's only one layer, for both the camera and the laptop to sit on top of. That unfortunately created some unforeseen problems. When the robot decelerated fast, the laptop would bump into the camera and reduce the field of view that the robot had. After this problem is repeated too many time, the robot would only be able to see the ground and nothing else, causing it to crash into walls and other things as it has "no vision". This problem was fixed by moving the camera to the bottom of our robot and thereby causing a very small and stable robot. 

### Hypothesis

This experiment will show that a robot can complete a track going counter-clockwise while staying within the lines using eight states.

### Initial Approach:

Our initial approach was based upon machine learning using supervised learning. The plan was to capture images and their associated velocity vectors and then through those determine a velocity from any image input once training was complete. The original thought was to use TensorFlow through a convolutional neural network for determining the weights for association. Due to time constraints for learning the intricacies, we then transitioned to pooling each 4x4 square and replacing the value for that square with a 1 if there existed a line within that 4x4 square and 0 otherwise. Then this would form a matrix with the images as the A matrix and velocities as the b matrix and solving using least squares to find the association matrix. 

### Initial Results:

This method did not work at all, when images were run through this association matrix, on average velocities were on the magnitude of 10^10 and there was no consistency, leading to jerky motion that would not move through the path. This was primarily caused by how the image processing was completed. When an image was taken as input it found the highest value in the grayscale image and thresholded away everything that max value minus a set value to find the lines. When this method originally used the average of the points in the 4x4 pooling, this would remove the consistency. It was expected that the changing to a binary pooling would fix this issue, but it did not fix the issue. Had more time been available, I would have liked to run the original grayscale cropped image through a true CNN and find how reliable this would become. We personally believe that this approach is viable, but it requires careful tuning and planning. 

### Final Approach:
Our solution is split into a two sections. The first section is considered the image segmentation phase.
It is the code below where we take only the images that are below a certain point and only if they're white enough. Then we segment that three times for our three different midpoints. On for the right, one for the left and one for the middle. The code below shows us the procedure.
![](https://cdn.discordapp.com/attachments/189921427716046848/418673594080559104/unknown.png)

We split the next part into multiple cases.

Case 1:
Nothing is detected:
In that case, we would go forward with a little bit of a turn in hopes that we were still on the course. 

Case 2:
Only right side detected:
In this case we would turn left while moving forward at full speed in order to decrease the time per lap.

Case 3:
Only left side detected:
Like the case above, we would go as fast as we could while turning right a little bit. 

Case 4:
If we detect Left and Right:
We would go forward as quickly as we could.

Case 5:
Only Middle Detected:
We would go forward assuming that it can only see both sides of the lane

Case 6:
Left and Middle Detected:
This case we would decrease our speed while maximizing our turn to the right.

Case 7:
Right and Middle Detected:
This case we would decrease our speed while maximizing our turn to the left.

Case 8:
If all 3 are detected:
Assume that the line is right in front of us, so we turn sharply, to the side that has it's marker farthest away to the robot while trying to maintain a respectable speed. 

### Final Results:

The robot worked exceptionally well as you can tell by the video below
On average, the robot ran around the course at about 15-20's per lap.
https://youtu.be/lUxzxe5--Vo

### Analysis:

These results show that this algorithm that we created is able to follow a track while staying within the boundaries provided using eight states. While we were able to follow the track consistently, there were times when the robot would break away from the track due to minor complications. These complications were most likely due to the sharp turns when three lines were found, causing sporadic movement that would lead to more sporadic movement until it finally diverged completely and left the track.

From experimentation, we also found that the robot, once settled into a route, would follow that route indefinitely, which is what we would expect from our algorithm, due to the static values that exist within each state. This made for a dependable algorithm that we could trust to follow the track a second time should it find that path after the first path around the track. This did however lead to the issue of the robot not taking the most optimal path around the track, which would help bring down the time even further. To fix this, we would have liked to implement a velocity controller based upon the relationships of the three centroids given by the lines on the left, center, and right. This was partially implemented when we determine which way to turn when three lines are found, but it still maintains a static speed just changing the sign. This additional functionality would have allowed our robot to avoid it's sporadic movement that led to the leaving of the track and allowed the robot to more closely adapt to exactly what is scene by the camera and the location of the lines.

### Conclusion

The goal was to follow a track, while staying within the boundaries and we have shown that this is achievable using eight states that have unique velocities that will be transmitted to the robot. This shows that this algorithm will provide a base to work from when working on tasks similar to this competition. For using this algorithm, it does require tuning for each state, depending on how the track is setup.

This leads to the main improvement to this algorithm as briefly mentioned in the analysis, which is to add a velocity controller within each state that sets the velocities, dependent on the relationship between the centroids that exist for lines on the left, center, and right. This would potentially allow the robot to follow any shape of track in either direction without any change to the program. This however, would require careful tuning and testing through multiple different environments before this could be proven to work for all tracks.