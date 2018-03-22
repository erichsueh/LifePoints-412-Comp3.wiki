## RaceBot Lab Report

### Objective:
The goal of this competition was to make a robot go around four pylons without hitting the cones or other things.
The placed used as the competition ground is the second floor of CSC (computing science center)
As shown by the picture below
![Map of CSC](https://cdn.discordapp.com/attachments/189921427716046848/426253167626289152/unknown.png)

The big red box is the area where the competition took place, and the yellow indicators are a rough estimate of where the pylons are.

### Background:
In the real world., a robot is required to locate itself within a map and then plan its way to a set destination.
We are trying to emulate both the mapping portion, as well as the cost planning portion and apply that upon our robot.
If this is successful, then we're able to move onto more complex examples such as SLAM.
SLAM otherwise known as Simultaneous localization and mapping, is a way for the robot to both map and localize itself.  

### Material:
We're given a robot part of the TurtleBot 2 Family, specifically the TurtleBot2
As shown by the picture below. 
![Turtlebot family picture](http://www.turtlebot.com/assets/images/turtlebot_family.png)
We're also given a Asus Xtion Pro sensor which can both record RGB images and a depth image. It also has about a view of 58 degrees horizontal and a 45 degree vertical view.

However, we shrunk the base down until it's only one layer, for both the camera and the laptop to sit on top of. That unfortunately created some unforeseen problems. When the robot decelerated fast, the laptop would bump into the camera and reduce the field of view that the robot had. After this problem is repeated too many time, the robot would only be able to see the ground and nothing else, causing it to crash into walls and other things as it has "no vision". This problem was fixed by moving the camera to the bottom of our robot and thereby causing a very small and stable robot. 

### Hypothesis
Our hypothesis is that if we enter in the coordinate for a robot to move, then it would allow said robot to navigate around 4 cones twice without hitting anything.


### Approach:
Our solution is to borrow the acm algorithm that came along with Ros. 
ACM is a ros package that uses a map and calculates both the starting position of the robot. ACM also uses the cost map in order to figure out where and how to navigate through an environment. 


### Final Results:

Our robot did not work very well. It only made it around 3 of the 4 cones and didn't even finish a lap. 
If you take a look at the map below, you can see that our map turned out very poorly. It is a very poor map because of time constraints as well as people walking through the hallway as we were recording the map. All of this contributes to a bad map. 
![Poor Robot Map](https://cdn.discordapp.com/attachments/189921427716046848/426254178990424065/unknown.png)

### Analysis:



### Conclusion
We definitely could have used a more precise method as our method of inputting locations was very ineffective. Since the map is also slanted, the robot had a hard time locating where it wants to go.