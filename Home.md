Welcome to the LifePoints-412-Comp5 wiki!

## Easter Lab Report

### Objective:
The goal of this competition was to make a robot go around the room searching for "easter eggs" once the easter egg is found, a specific sound was to play and dock in front of said object. The docking means that they have to approach the object and be within the box drawn on the floor. The pictures below show the two different "easter eggs" as well as the box. 
![UA Logo](https://brainever.files.wordpress.com/2017/04/ua-1c-solid.jpg?w=322&h=421)
![AR TAG](https://brainever.files.wordpress.com/2017/04/ar_tag.jpg?w=286&h=421)
![Docking Schema](https://brainever.files.wordpress.com/2017/04/graph3.png?w=616)
### Background:
In the real world., a robot is required to locate itself within a map and then plan its way to a set destination.
We are trying to emulate both the mapping portion, as well as the cost planning portion and apply that upon our robot.
If this is successful, then we're able to move onto more complex examples such as SLAM.
SLAM otherwise known as Simultaneous localization and mapping, is a way for the robot to both map and localize itself. The real world also requires the robot to find navigate to specific goals and do specific things, therefore this competition is very valuable.  

### Material:
We're given a robot part of the TurtleBot 2 Family, specifically the TurtleBot2
As shown by the picture below. 
![Turtlebot family picture](http://www.turtlebot.com/assets/images/turtlebot_family.png)
We're also given a Asus Xtion Pro sensor which can both record RGB images and a depth image. It also has about a view of 58 degrees horizontal and a 45 degree vertical view.

We also have a side mounted webcam in order to detect Easter eggs on the side. We also had to change the structure of our robot as the robot is too close to the ground and it's harder to detect when the field of view is too short. Therefore we included another base for both the asus xiton pro and the home usb webcam.

### Hypothesis
Our hypothesis is that our robot will be able to traverse around a map following any given waypoints in the correct order and that through this it will be able to avoid any obstacles that are provided in front of the robot, without a loss in localization or missing any of the given waypoints. This will be achieved by using two ROS packages, one that uses AMCL for route planning and determining where the robot is located within a given map, and the other allows for waypoint selection to occur in a simple manner, allowing one to select any path for the robot to follow. As well,  our hypothesis includes the robot being able to find a easter egg using the side camera with feature matching and be able to stop in front of the easter egg while playing a sound.

### Approach:
Our approach was to use a side camera as well as a front camera. Therefore we would be able to detect the image using the side camera as well as still be able to navigate. To solve this problem using both cameras, we used a four-state smach machine as seen below, beginning with localization.
![State machine here](https://cdn.discordapp.com/attachments/189921427716046848/431372538841661441/unknown.png)

#### Localization State:
The localization state would begin by resetting the localization giving the robot to have an equal chance to be anywhere within the given space, before finding its specific location. Once this had been done, the robot would then rotate for a set time to determine what position the robot is in with a high probability. Once the robot had done this process, it would move to the exploration state.

#### Exploration State:
Within the exploration state, we created four waypoints that were placed in the corners of the space, for planning traversal. The robot would then calculate which waypoint was closest to the robot once it was localized and move towards that waypoint before beginning its traversal. Once at the initial waypoint, we planned to have the robot move counter-clockwise through these waypoints maintaining a closeness to the wall as well as maintaining orthogonality between the side camera and the wall, to simplify the detection of the templates. As it explored it examined the images through the side camera and checked if they matched with a high enough percentage to move to the found state.

#### Found State:
Once the robot arrived in the found state our approach was to reduce the reliability on the vision of the robot, instead due to maintaining an orthogonality to the wall, once the template was centered in the image, it would rotate 90 degrees, and then move forward until the laser scan returned a low enough value to indicate that we were close enough to the wall to be within the square designated. Once this movement was completed it moved to the found state.

#### Sound State:
After the robot completed it's movement from the found state, it would complete a final image detection using the front camera, and determine whether the image more closely matched the U of A emblem or the AR tag. Once this was determined, it would then play the corresponding sound, rotate 180 degrees, before returning to the exploration state. This was done to prevent the robot from immediately detecting the tag again, as it would have no camera facing the wall, until the previous tag was out of view.

### Final Results:
 
![Poor Robot Map from Brainever's team](https://brainever.files.wordpress.com/2017/04/untitled-drawing-1.png)

Our robot performed extremely poorly, being unable to search within the space, for all of the three trials. This provided little insight into the viability of the approach and we determine that these results are inconclusive of the approach, but using the current code that was used for the competition, that it has zero viability, as it does not provide a method for searching for the tags, in any designated way. For one of the trials, using a random walk, this provided other issues as it drove directly into walls, not allowing for relevant results. These results do however show the difficulties that can occur within localization and movement via waypoints. This competition also provided insight into some of the intricacies of Smach as there were scenarios in which the states would not change correctly, despite having the requirements filled for the transition.

### Analysis:

The robot being unable to search within the space showed that, when designing a robot that needs to autonomously operate within a space, special attention needs to be paid to the development of the navigation as the entirety of the project will be dependent on the autonomous navigation. This also provided insight into the intricacies of localization and then navigation, by finding methods to counteract local minima within the localization procedure that include things such as spreading potential locations throughout the space at intervals. To solve these issues for further trials, we believe that breaking the navigation down further would provide an easier debug phase and potentially moving the navigation to its own file as then it can be tested separately and debugged from a much earlier stage, instead of depending on incomplete code, that can raise further concerns.

This competition also showed one of the major drawbacks of having dependencies on vision software as it can be unreliable, as was seen during testing, when given an image of the template at approximately the same scale, it still provided a match of just over 10% and only briefly as when shifting the image, it dropped once again to a low percentage. This also made it difficult to differentiate between the two images as the matches were low percentages, which introduced large errors into, which tag actually existed within the image. This was then compounded by the issue of determining actually finding a tag versus a false alert as both usually gave the same percentages. For this issue, in the future, it would be best to use multiple forms of matching, as the template matcher provides a field of view, where the template could exist and then using a feature matcher, like ORB or FLANN could allow for these tags to be more easily detected provided it only has to search within a set region.

During testing, we found that relying on odometry for movement was also not entirely reliable as, when given a motion that would turn until the odometry returned a 90 degree turn, it actually moved less than the set amount and this needed to be tested, to determine which values were necessary for accomplishing these precise turns. This can lead one to believe that it may provide to be more useful and dependable to use vision for movement in addition. By doing so, provided the detection works properly, one could determine if the robot is facing directly towards the tag by placing the template in the middle. Using the odometry aides the movement by vision, by preventing the robot from finding false flags that would prematurely stop the robot’s motions as it could set a threshold that the robot needs to turn before it can be deemed to give true signals of where the tag is located.

### Conclusion

This competition proved that time and testing are a necessity when using navigation and vision within a project, as both can prove to be unreliable during execution. With this we found that having backups for each piece of a robotics project should be included, whether that be an emergency method for handling movement in a space, given that the localization can not occur, or if something crashes during execution as well as having varied methods for detection, as it is not at a point that can be deemed completely reliable without false flags. 
Our approach for this competition was seen in parts through other competitors, so that leads us to believe that the approach we used for this competition would be something to further explore, but the execution needs to be improved upon. Time needs to be focused on the most pressing areas first before continuing to the less essential components of a project.


https://www.youtube.com/watch?v=MjVHIKPOf8E&feature=youtu.be
MATT VIDEO HERE