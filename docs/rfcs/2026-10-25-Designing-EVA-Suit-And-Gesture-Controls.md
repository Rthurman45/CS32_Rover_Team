# RFC: [EVA Suit and Astronaut Follow Command]

| Field | Value |
| --- | --- |
| Author | Zion Moreau |
| Date | 2026-10-24 |
| Status | Proposed |
| Decision Date | (fill when decided) |
| Deciders | (who agreed to the outcome) |
| Superseded By | (link, if applicable) |

## Problem and Context

For the Mars Rover Autonomous Capstone project a requirement is to add software that enables a challenge where the rover must work with an "astronaut" in an EVA suit (which must be built by the team) who will use gestures to issue commands to the rover. The Rover has a series of cameras in all directions, but these cameras may be subject to weather and elemental conditions.  
Specifically the Rover must see the Astronaut perform a gesture and after recognizing it it must begin following the Astronaut and stop when it reaches within 3 meters of them. Completing this task is worth 15 points in the URC (University Rover Competition). During this part of the competition if the Rover loses track of the Astronaut or does not correctly follow them zero or partial points may be awarded.
A decision is needed of how this functionality will be implemented and how that implementation will deal with different weather and elemental conditions. There is a limited budget and time available to work on this project so the ideal solution should be cost effective and practical to implement while still scoring well at the University Rover Competition.

## Options

### Option A: Use Existing Cameras and Create a computer vision model

	This option involves using the existing cameras on the rover and training a model using openCV to be able to detect a human figure and understand what gesture they are performing. The benefit of this option is that no additional hardware on the rover is necessary, just work implementing the software and training the computer vision model to handle this. However the downside of this is that the performance of this majorly depends on both how well trained the computer vision model is, and how clear the weather and camera view is during the competition. Using the existing cameras with no modification means that the results of detecting the Astronaut might be wildly dependent on the weather conditions of the environment as well as the lighting. This option would be the right choice in a situation where the rover club has already met its total budget for URC and is not able to allocate any additional funds to our group. This would require more effort from us on the software side but would allow for the best possible results in this scenario. Allowing us to potentially mask by the color of the EVA suit to ideally get close results to using the retroreflective tape.

### Option B: Retroreflective Tape on EVA Suit and Additional Front-Facing Flashlight
	
	This option involves putting retroreflective tape on the EVA suit in certain known parts (for example on the wrists and arms), and mounting a forward-facing flashlight onto the rover itself. This would allow the EVA suit to appear to be extremely bright from the front facing camera on the rover whenever the astronaut is in front of the rover, which we know it will be for this challenge. The Astronaut appearing to be extremely bright would allow for our computer vision model to use brightness to filter out objects from their surroundings to isolate the Astronaut’s silhouette. Because there are no other sources of light on mars other than the sun (no man made lights) This would work extremely well since the only thing that appears as bright as the retroreflective tape should be the sun itself. However the downside and cost of this option is that we must physically buy retroreflective tape when making the EVA suit, and a powerful flashlight to attach to the rover. However this option would likely reduce the time taken to implement the computer vision model, and would reduce the dependence on clear weather as the retroreflective glow would make finding the astronaut easier in bad conditions. This option would be the right option in the scenario that the rover club has enough available budget to allocate us $40 to purchase the retroreflective tape. This option would be a strict upgrade over option A as it would still allow us to do everything the same, even masking by color, with the additional benefit of being able to mask it using the light levels from the reflection. However this is assuming that the flashlight would be bright enough to make the retroreflective tape glow bright enough. If this is not able to happen then this is not the right decision.

### Option C: Do Nothing

Doing nothing means that this functionality is not implemented and we will miss out on the 15 points for the URC. But it also means that there is no cost, both in actual money and in development time. This option will never be the right option as it will always result a complete loss of the 15 points as there is no existing functionality on the rover to be able to perform this task.


## Analysis

The tradeoffs that matter for this decision are cost, effort, and performance. This decision must also take safety into account, to make sure the astronaut does not face any danger. The ideal solution would be as cheap as possible, requiring as little effort as possible, but perfectly able to detect the Astronaut’s gesture and follow them within 3 meters until they stop regardless of weather/lighting conditions. The source for this analysis of tradeoffs comes from the URC 2027 rulebook and discussions with the OSU Robotics Club
The cost of this project has only 2 possible options. We could either go with the cheaper $0 option that will rely more on an elegant software solution and potentially a better trained computer vision model, or a very effective open source python library. Or we could go with the $40 option that allows for the same type of computer vision but with the added benefit of being able to put a brightness mask over the video received from the camera.
	To ensure the safety of the implementation of this project, no matter what implementation is selected there must be thorough testing to ensure that the rover is able to identify the astronaut when it is very close to the astronaut. This may require a specific color of the EVA suit’s shoes because the rover cameras are not very high up as their primary objective is to scout the ground for potential obstacles. The rover must be able to tell when it is within 3 meters of the astronaut both because this is required for the University Rover Competition rules to receive full points and because failing to recognize position relative to the astronaut may cause the rover to keep moving forward and collide with the astronaut which we must make sure does not happen.
	To analyze the tradeoff between training our own custom YOLO model or using an open source python library we must do research as a team to compare and find out if the performance of existing libraries meets what we need for this project. If the libraries are good enough and we can ensure the safety of using them then that would free up a lot of time for our team members to work on other parts of the project instead of needing to train another YOLO model on the EVA suit. We only need one gesture for this project (which will likely be a T pose) so the detection does not need to be advanced, basically only detecting if the astronaut is performing a gesture or not. Our gesture of choice is the T pose because it is something that the Astronaut would not do when walking around normally, meaning that it will not accidentally trigger the rover.
	One additional piece of analysis must be done if a normal consumer flashlight will be bright enough to cause the retroreflective tape to give off enough light to allow us to brightness mask the silhouette of the astronaut. If we cannot get a bright enough flashlight then the option for the retroreflective tape is not the right option for this decision. However the drawback is that this is very difficult to test in our specific scenario without physically having the retroreflective tape, which we cannot have without the budget being accepted.


## Recommendation and Verification Plan

The decision above that I suggest is to go with option B, and use the retroreflective tape and the flashlight. Though this is the only option that requires external spending, both the tape and the flashlight should be very inexpensive, but this option should make the computer vision model significantly easier to implement, because it can start with a simple brightness mask. The information that led me to this conclusion is looking up the cost of simple retroreflective tape which ranges from $10-$30. I also believe this would allow for us to score much better when at the URC event, because if the lighting is poor (such as overcast and dim, or even foggy) then the flashlight and tape would allow the Astronaut to stand out much more from its surroundings, allowing the rover to find it. 
To verify that this implementation is successful the rover should be able to recognize the astronaut and begin to execute the command within 2 seconds of performing the gesture (a T pose), and from there the rover should stop within 1 second of the astronaut stopping to make sure that it does not collide with the astronaut. Additionally the computer vision and rover following should be tested in harsh sunlight with glare to best mimic the environment that it will have in competition (the Utah desert with at least 100,000 lux or as high as we can get here in Corvallis). When testing in the harsh sunlight the rover should be able to complete these requirements with a minimum of at least 90% success rate taken as an average of over at least 20 different tests. Finally the test should be ran many times in testing here at Oregon State and the distance that the rover stops from the astronaut should be recorded across all tests in the different lighting environments. This data should be used to tune the computer vision to make sure that the rover stops within 3 meters of the astronaut, but does not collide with the astronaut to make sure that nobody is put in danger.

## Constraints

One constraint that applies to this decision is if the Rover Club has enough budget to allocate approximately $40 to us for us to be able to buy retroreflective tape and a flashlight. The rover club must list all purchases and total budget before attending URC and there is a specific budget cap that they may not exceed. If this budget is close to being fulfilled then it is likely that they will not be able to give us the funds to make this purchase. If this constraint is not able to be met then it rules out the idea of using the retroflective tape since we would not have the funds to purchase it and would be forced to either do nothing or to use computer vision without the tape, potentially relying on the color of the EVA suit to mask it out.
The Dam Robotics club is not under any NDA so this is not a constraint that affects our implementation of this decision.
If we end up having to go with training a new YOLO model instead of using an existing open source python library, we must ensure that anyone we ask for help building our dataset to train the model consents to their image being taken and their appearance being used to train the model. We will make sure to make this known to anyone we ask for help should we have to go with this option.
All of the options for this decision are fully compliant with the URC rulebook, so that is not a constraint restricting this decision.

## Delegation and Validation

Nothing is given to AI tools for this assignment. For our project there is no CI/CD pipeline implementation, because all tests must be physically done on the rover. To test the decision that is made for this assignment, we will have to prepare a mock EVA suit and observe how well the cameras are able to detect and understand the Astronaut’s gestures. We will have to devise a method to simulate poor conditions, for example testing in different light levels.

What is assessed is in the [AI policy](https://capstone.alexulbrich.com/assignments/introduction/#ai-policy-applies-to-every-assignment).

No AI was used in any part of this assignment. I did not use AI for this because a lot of the constraints of this decision come from personally talking to the people managing the Dam Robotics club and our project sponsor. We have to make sure that our solution is both feasible and works with other groups who are also working on the rover, so I did not believe that AI would have been effective at coming up with ideas or constraints on this specific decision.

## Decision

Proposed.
