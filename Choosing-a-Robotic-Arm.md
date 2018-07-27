## REQUIREMENTS
Because of the restraints of our lab, we were forced to hold the initial prototype to several constraints.
  
   - Accuracy

The movement required to accurately model an orbit must be precise enough so that the movement is both smooth and repeatable. We initially considered this ["Kick-ass Robotic Arm,"](https://lifehacker.com/build-a-kickass-robot-arm-the-perfect-arduino-project-1700643747) however when you start to look at the robotic arm, it utilizes servo motors. Servo motors are a terrible chose for the movement required. [As you can see in this demo,](https://www.youtube.com/watch?v=B2fl8-L6xcA) servo motor movement is **very** imprecise.


- Cost

Due to the small size and recent inception of the lab, we did not have much funding at the beginning of this project. The robotic arm must have been under $1000. This price range had its own separate disadvantages. 


  - Degrees of Freedom (DoF)

 In order to fully control an object in a three dimensional space, there must be at least 6 DoF.
 
 `[translation in x, y, and z; and rotation about each axis] `

When coupled with any ground platform, at least 2 degrees are achieved which are translations in the xy-plane. Early on, we settled on the [3WD Omni-Directional Nexus Robot](https://www.robotshop.com/en/3wd-compact-omni-directional-arduino-compatible-mobile-robot.html) which allows simultaneous movements in the xy-plane and rotation about the z-axis. Because of our chose of ground platform, we were now given the chose of several robots that have less than 6 DoF.
     