### Wednesday 19.10.2022. Notes taken by Matt. 

This was our first proper meeting. We met in room TS135 because it is the location of the gateway Sensortag. In retrospect, the layout of the room was not great for our purposes. 

Goals for meeting:
* Make sure that everyone understands the code for the practice project we did in the Lab
* Discuss the project requirements
* Brainstorm about the project
* Set up git
* Think about the plan (due next Monday)

In particular, we spent some time thinking about how exactly the finite state machine model should be constructed. We agreed on a separate task for 'gesture analysis', which returns back to the 'data collection task' if no gesture is recognized from the data. However, we were unsure if we should implement code for listening for incoming UART signals (such as id:BEEP) inside 'data collection' or in it's own task. We will finalize the state diagram on our next meeting on Monday before the deadline. 

We also decided that we can have multiple gestures affecting a single parameter (eg. gestures for 'play' and 'walk' could both increase fitness and happiness levels, with play increasing happyness more than walk). We also discussed the possibility to add a fourth parameter, but we didn't settle on anything, although we may need to ask Ivan how exactly a fourth parameter is added.

**Next meeting:** Monday 24.10. @16.00 

Todo before next meeting:
* Everyone brainstorms for the project
* (optional) Installing and setting up node.js
* (optional) Setting up gyro/accelerometer code.