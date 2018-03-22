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
Our hypothesis is that our robot will be able to traverse around a map following any given waypoints in the correct order and that through this it will be able to avoid any obstacles that are provided in front of the robot, without a loss in localization or missing any of the given waypoints. This will be achieved by using two ROS packages, one that uses AMCL for route planning and determining where the robot is located within a given map, and the other allows for waypoint selection to occur in a simple manner, allowing one to select any path for the robot to follow.

### Approach:
Our solution is to use a package known as follow_waypoints that allows the user to place waypoints through rviz and once a command is sent to the robot to begin, it will follow these waypoints in the order that they were entered into the queue. This then uses the AMCL package to determine a costmap between the current expected location and the waypoints and creates a path for the robot to follow that minimizes the distance between the two points and avoids any obstacles introduced through replanning of the cost map.


### Final Results:

The robot was unable to complete the competition without many redeeming takeaways. On the first trial, it quickly lost track of where the robot existed and then it began to spin in circles trying to find it's current location so it could move to the waypoints. This we assume is due to where the waypoints were placed and the quality of the map. The second trial the robot did not move, but this was due to human error as when moving the robot, trying something new, we let the amcl program continue to run and it triggered both the bump sensor when it was placed on the ground as well as the edge sensor when it was lifted into the air. This led to the robot being unable to plan to leave it's current location as both the bump sensor and edge sensors were triggered. The third trial was our best trial as the robot made it 3/4 of a lap around before crashing into a pylon. This was due to the robot not fully moving towards the waypoints, which may be due to error in human placement of the waypoints as well as the map that was used, which was highly skewed and would lead to difficulties when trying to determine where the waypoints were and if they had been reached. 
 
![Poor Robot Map](https://cdn.discordapp.com/attachments/189921427716046848/426254178990424065/unknown.png)

### Analysis:

With the second trial being incomplete due to human error, we are able to determine that the system that we were using for following these waypoints through our map, is highly susceptible to human error and that it has no ability to recover once the costmap has been compromised. This leads one to believe that the approach used for this task requires checks for errors within the costmap and also localization, so it becomes possible to reset these during a run so it can recompute where the robot exists and re-calculate the costmap removing the issues that were caused due to human error, but which could easily occur within a run with the robot bumping into a pylon or wall or person stepping in front of them, while the edge sensor could be triggered by an unexpected staircase or being lifted by a human or going up on a ramp in the same space. 

The first and third trial showed the importance of having a clean map that does not contain ambiguities within the map and have walls that are skewed and not parallel on either side if the walls are parallel in reality. With a map that has these impurities within it, the robot can believe that it is in a position that is different from where it is truly by an extent that even within this experiment was off by more than two meters. This was most noticed on the third trial where the robot moved to it's third waypoint which within rviz was placed in the far corner on the other side of the small bathroom hallway, but when it began to move from that waypoint it was located right beside the pylon, showing a distance estimated to be close to two meters in expected vs actual position in the world. While this was an issue, the approach that we used was versatile had it been effective, as we were able to handle any path that was requested of us without any additional time taken to change anything within the code as the waypoints were selected through rviz allowing for ease of use for those unfamiliar with robotics. As it was expected that we would be placed in random postions around the course, our approach would be optimal for that scenario, had it moved to waypoints correctly.


### Conclusion

The approach that we used was ineffective for this competition as it was highly sensitive to both human error and errors within the map, which were plentiful. This leads us to conclude that ensuring quality data for the robot is essential when working through any sort of navigation procedure as poor data leads to robots being multiple meters away from where they expect with data that is only somewhat skewed and had the data been even worse, we believe that it would be exponentiated. However, on the one trial where the robot did have minimal success, it was seen that there is hope for this approach with this package that we used and it is worth attempting to improve upon this and determine what was the root cause of the errors, whether it be the map as expected or if the errors were introduced primarily due to human error when inputting the data points. In conclusion, there are many other better methods for this competition, but with ease of use and versatility we believe that this approach has some validity, given additional testing.