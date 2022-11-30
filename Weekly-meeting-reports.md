## Wednesday 30.11.2022 Notes taken by Risto.

**Goals for the meeting:**

* Finalize project, this includes;
* Check for possible bugs
* Make sure everything is running as intended
* Make presentation plan
* Practice current presentation plan (start to finish)

We met in tellus around 9.00 and started working on the project. We had all the necessary pieces implemented and now we needed to put all together. We already had one working main file but this new iteration included pressure sensor, and the logic for it. Khali had come up with a neat idea that we should utilize the pressure sensor as a cheating method for the user. This way we could utilize the ACTIVATE msg. Matt had also come up with a way to send data for the backend to be visualized. We had some small problems implementing the new features to the current main project but managed to do it in the end.

We also made presentation plan and went through it couple of times, without bigger problems. There are still some things to be done, which is merging the current master with the work in progress branch (Khalil). Also we need to put together a .zip file where we are including all the files that we made changes or created, and all the other project files that are in the drive.

**TODO:**
* Merge master with Khalil (done)
* Create .zip for returnables
* Return .zip to lovelace

## Saturday 19.11.2022. Notes taken by Matti.

**Goals for the meeting:**

* Get (naive) gesture analysis working
* Lullaby playing when dark

**Summary**:

We met as Ristos home because it was a better location to work. We really wanted to get the gesture detection working at an acceptable level, but our focus was on reliability and simplicity not the sophistication of our gesture analysis. Before today we had only one gesture implemented. Risto and Khalil worked on the thresholds for the existing gesture, then added two more gestures to affect the other two parameters in the backend. They made use of the existing data we had collected from the MPU and which was visualized in a Jupyter Notebook to chose the right thresholds. 

Meanwhile, Matti started working on the lullaby. His goal was to create a new function that would play the song, but that could be seamlessly interrupted with a change in programState. Because of the need to share the Sensor Tag he did not get the functionality working acceptably. 

In the end the gesture detection was working acceptably, enabling us to change our focus to adding more features. 

**Goals from here:**

* Add wireless communication
* Add means to toggle communication method (eg. button press)
* Add pressure sensor (to detect clap)
* Add sending of data to backend to be visualized
* Fix UART problems
* Add sending of messages to be shown (eg. light level bar)
* Add PWM

## Wednesday 09.11.2022. Notes taken by Matti.

**Goals for the meeting:**

* Specify concrete plan for what to do next
* Discuss state machine changes
* Clarify how MPU data collection function will work
* Discuss communication task priority

**Summary:**

We started off discussing a few minor changes in our state machine, before delving deeper into how we want to implement certain things. We focused on the MPU data collection and real-time moving average calculation, as well as how we wanted to implement the gesture analysis task. We decided that because we can now communicate with the backend we should try to make a basic, bare-bones final product, which detects 1 simple gesture and is able to communicate to the backend. Our goal before next meeting is to get this basic product working. 

**TODO:**

* task 0: sending data to be visualized
* task 1: have sensortag sense basic left right movement and print to console
* task 2: have sensortag send uart command to backend (and have it be registered)
* task 3: add real time moving average, make sure it works
* task 4: have sensortag react to recieved BEEP message by playing short melody
* task 5: play jingle when gesture is detected
* task 6: add 1 other gesture (very simple)
* task 7: add 1 more parameter to backend
* task 8: add button to activate/deactivate state machine

## Friday 04.11.2022 Notes taken by Risto.

**Goals:**

* HIGH PRIORITY, communication working (deadline: 13.11)
* HIGH PRIORITY, finding simple gesture in a way it's repeatable (no deadline yet), ideally done next week
* NORMAL PRIO, integrate Matts music system to the program (no deadline yet)

**Summary:**

Matti had implemented music system with the Buzzer which was very impressive. We can definitely utilize it later on the project when we get the basics going. We discussed about the new data that was visualized in Jupyter notebook. The new data provided much needed insight on the behavior of the MPU sensor. By now we have pretty good understanding on how it works. We also tried to get uART working with the backend, but we were unsuccessful. In the meeting we all agreed that it is necessary to get the project moving forward in a more scheduled manner. This means we need to setup actual deadlines and actively trying to achieve those deadlines, thus we decided to prioritize on making the communication working by the end of next week.

PS. Using velocity as parameter for detecting gestures seemed trickier that originally thought. At the current state it is probably better to try to analyze gestures from the accelerometer data.

**TODO**
* uART messaging (send and rec)
* finding gestures

## Friday 28.10.2022. Notes taken by khalil. 

**Goals:**

* Get the MPU2950 to properly work
* Figure out which window is best for data gathering
* First discussion about data analysis methods
* Discuss clk interupts to send processed data to backend

**Summary:**

Matti got the MPU 2950 working, and we recorded some sample data where Risto used a moving average filter in a jupyter file to visualize how much noise we can reduce. Risto also worked on different windows to visualize data. Matti also worked on some buzzer sounds and we discussed how do we want to detect gestures from gathered data specifically for the petting motion. 
we agreed on tracking velocity and position as the Sensor tag is moving and keeping track of a max distance to be used to detect a specific motion. we will start sending data to the backend next time as they backend will be up and running next week. we also discussed the possibility of gathering data in an array then filtering it before we send it to the backend 

**Todo Before next meeting:**
* Connect to backend via node.js
* Gather more clear data to use as simple
* Collect data in an array and use moving average filter in project file
* Having some simple gestures implemented

**Next meeting:** Friday 04.11. @16.00 

## Monday 24.10.2022. Notes taken by Matt. 

**Goals:**
* Finalize project plan.
* Discuss the problems we faced with implementing I2C communication to the MPU2950 sensor.
* Agree on priorities for the week.

Risto had done great work on writing up the project plan and including graphics for the state diagram and gestures. After we all agreed on the plan, we discussed some more about how gesture analysis should be done and whether our state machine was sufficient to handle our future plans for making the gestures better. 
We agreed that figuring out how the gestures will be detected from the data is a priority because of all the potential problems we don't even know exist. Comparatively, we believe implementing program itself would be a lot easier, or at least more straightforward. We finished off out discussion on the MPU2950 and came to the conclusion that without further guidance from the staff we may not be able to set up the I2C communication with it. 

**Todo before next meeting:**
* Start working on gesture analysis with the test data we have been given.
* Set up I2C communication with the MPU2950 sensor. 
* (optional) Installing and setting up node.js

**Next meeting:** Friday 28.10. @10.00 


## Wednesday 19.10.2022. Notes taken by Matt. 

This was our first proper meeting. We met in room TS135 because it is the location of the gateway Sensortag. In retrospect, the layout of the room was not great for our purposes. 

**Goals for meeting:**
* Make sure that everyone understands the code for the practice project we did in the Lab
* Discuss the project requirements
* Brainstorm about the project
* Set up git
* Think about the plan (due next Monday)

In particular, we spent some time thinking about how exactly the finite state machine model should be constructed. We agreed on a separate task for 'gesture analysis', which returns back to the 'data collection task' if no gesture is recognized from the data. However, we were unsure if we should implement code for listening for incoming UART signals (such as id:BEEP) inside 'data collection' or in it's own task. We will finalize the state diagram on our next meeting on Monday before the deadline. 

We also decided that we can have multiple gestures affecting a single parameter (eg. gestures for 'play' and 'walk' could both increase fitness and happiness levels, with play increasing happiness more than walk). We also discussed the possibility to add a fourth parameter, but we didn't settle on anything, although we may need to ask Ivan how exactly a fourth parameter is added.

**Next meeting:** Monday 24.10. @16.00 

**Todo before next meeting:**
* Everyone brainstorms for the project
* (optional) Installing and setting up node.js
* (optional) Setting up gyro/accelerometer code.
