Welcome to the LifePoints-412-Comp5 wiki!

## Jeeves - Delivery Robot

### Objective:
In this project we will create a robot that is able to take input from requesters and then capable of carrying
a payload to a designated location specified by the requester. The robot will receive a request with a
location and move to that set location. It will wait for input that a payload has been secured and a location
selected, before navigating safely to the requested location carrying the payload. The robot, once arrived
at the specified location will then wait until it has received input that the payload has been removed and it
is able to take on further requests. This system will navigate carefully through an environment avoiding
collisions maintaining the safety and integrity of the payload. This system will be able to handle a queue
of requests answering them in the order that they were received. It will adapt to cancellations of requests
before they are answered as well as during transportation of the payload, having the ability to return to
the requester.

### Background:
Robots are being used as transportation within large warehouses, reducing costs, increasing reliability,
and minimizing risk of injury.
For about a decade now, restaurants have started to use robots as a replacement for waiters with
success and a reduction in costs. This technology that has been applied successfully has many uses
within other fields and being provided with a smaller and cheaper alternative, would allow for simple
transportation within any environment to become streamlined and allow for increased productivity.Therefore, our idea will revolutionize the food service industry. Instead of having paid workers that might deliver the order to the wrong table, there are robots that will automatize deliveries.
Or if there are places where other people have a hard time going, we can send a robot there to deliver things instead of risking people.

### Material:
We're given a robot part of the TurtleBot 2 Family, specifically the TurtleBot2
As shown by the picture below. 
![Turtlebot family picture](http://www.turtlebot.com/assets/images/turtlebot_family.png)
We're also given a Asus Xtion Pro sensor which can both record RGB images and a depth image. It also has about a view of 58 degrees horizontal and a 45 degree vertical view.

### Hypothesis
Our robot will be capable of delivering payloads between multiple points in a safe manner. It will move to the correct locations within the map that are selected by users, due to the simplicity of the conversion and the robustness of AMCL. For the users we believe that they will be able to connect to the robot remotely, requesting the robot and the robot arriving promptly to the exact location once they are next within the queue. Our robot will properly handle requests within a queue, completing one task before continuing to the next.

### Approach:
Our system requires three individual components for correctly running our system. First there is a server component that is capable of handling task requests as well as requests from the robot when the robot sends a request that it has no current task. The second component is for users to be capable of requesting the robot to a location they specify. This is done by a simple script that once run, displays the map, waits for the user to select a location on the map and then creates a message to send through ROS to the server that contains the coordinates of the mouse click on the map.

The final component is the program that is in control of the robot that is currently in service. This program uses an eight state SMACH machine. The first state is to wait for a request, where it sends a message to the server requesting a task. If the robot is currently docked it will stay in this state indefinitely sending requests until there is a task request. If the robot is not docked, after ten seconds it will begin the process to return to its docking station. The second state is when the robot has received a task and will move towards that location. This is done using AMCL to navigate the robot towards the designated location for the task. This will then transition to a state where it waits for the payload to be loaded or for the task to be cancelled. The third state where it waits for the object to be loaded has two steps, initially the robot will prompt the user on the onboard computer if the user has loaded the payload or if they wish to cancel. If they cancel, the robot will return to waiting for a request, otherwise it will display its own copy of the map and wait for the requester to select a location as the spot that they wish to have their payload delivered. Once this is complete the robot will move to a state to make a delivery, which is nearly identical to the moving to request state as it uses AMCL once again to navigate to the location that was previously specified. Once the robot has arrived at the designated location, it will once again have a prompt for the receiver if the payload has been offloaded. If they say that it has then it will transition to wait for a new request. If they select the option that they do not wish to receive the payload and wish to return it, the robot will transition to return the payload to the sender, in a state similar to the other navigation states, using AMCL to safely navigate back to the original request location. At this point it will transition to waiting for the requester to reload the object and select a new point or cancel the task entirely. Finally the last two states are in regards to when there are no tasks. If there are no tasks, it will return to its base using a navigation state that has a designated location, where the robot will use AMCL to return to that location. Once at that location, the robot will use its final state to dock at the charging station and await more requests.

![State Machine](https://github.com/erichsueh/LifePoints-412-Comp5/blob/master/Screenshot%20from%202018-04-05%20090252.png)

### Final Results:
The system as a whole was a success in the major components. We were able to send a request from a separate computer to the robot, although this was not tested extensively due to limited range, and have it recognize the new request correctly. Our state machine that was used, was functional and allowed us to correctly handle the various situations that arose. The robot was capable of navigating between any two locations within the map that we used and it correctly adjusted for unforeseen objects that were placed in its path. The robot was capable of handling a small payload and moved to locations without dropping the payload. The only result that was not a success was docking. While the docking on its own worked correctly, when added to the state machine and through how we implemented using the auto-docking, it stopped functioning and we had to reset the robot. However, with minor fixes this issue should be easily correctable.

https://www.youtube.com/watch?v=MjVHIKPOf8E&feature=youtu.be

### Analysis:


### Conclusion

