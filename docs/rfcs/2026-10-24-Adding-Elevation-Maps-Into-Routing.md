# RFC-001:  Adding Elevation Maps into Autonomous Routing

| Field | Value |
| --- | --- |
| Author | Noah West |
| Date | 2026-11-21 |
| Status | Proposed |
| Decision Date | TBD |
| Deciders | Zion, Robert, Jared |
| Superseded By | N/A |

## Problem and Context

Our project is focused on improving the Mars Rover Club's autonomous navigation system for their Mars Rover robot. Our goal is to get the current system working on their new software version and add improvements so the robot can compete in the yearly competitions. The Nav2 (Navigation 2) framework is responsible for autonomously moving the rover from its current position to a desired goal while avoiding obstacles and navigating its environment. The framework provides the high-level navigation capabilities that sit between the rover's sensors, localization system, and motion-control hardware.

The sensors tell the rover what is around it. The localization system determines where the robot is in space using GPS data. The Nav2 framework determines where the robot should go and how to get there. The controllers convert the navigation plans into velocity commands. The hardware drivers execute the velocity commands to move the rover.

The current autonomous routing system uses a depth camera to determine object distance. The Nav2 framework then uses the distances to make cost estimates for how long it would take the rover to route to different areas. The rover will be used in bright and dusty environments where camera accuracy could be limited.

We need to provide a baseline for how the environment looks based on elevation maps so that the routing system can use that information when the conditions don't permit accurate camera images. The elevation maps are Digital Elevation Model (DEM) elevation maps which provide a digital representation of the Earth's terrain surface, where each data point represents the elevation of the ground at a specific geographic location. The DEM elevation maps are provided by the rover competition hosts.

The specific decision we need to make is how to incorporate the elevation maps into the existing routing system's cost analysis. We need to make this decision now because we need to plan for the type of architecture we will be using for navigation. Everything else will be built off of the autonomous routing functionality. If we don't make a decision, the routing system will be faulty to poor camera conditions.

## Options

### Option A: Preprocess to Occupancy Grid

Converting elevation maps into an occupancy grid before launching Nav2. When given a DEM elevation map, the program could perform slope and roughness analysis beforehand. The benefits are that it provides a simpler setup, uses standard Nav2 components, and is easy to debug since cost values can be directly compared beforehand.

This approach is used by the company PickNik pro in their implementation
of their MoveIt Pro system [1]. The company builds 2D occupancy grids using LiDAR and the SLAM toolbox which handles GPS data conversion. This approach appears to be common in structured environments like warehouses and manufacturing facilities.

The cost of this option is relatively low since a lot of the functionality is already provided by built in Nav2 components. However, this approach is less expressive for outdoor terrain where specific slope and roughness levels affect traversability. This is because terrain is either marked traversable or not, losing the specific elevation and roughness levels in the original data.

This option would be the right choice when we would want to simply mark unsafe slopes or terrain as obstacles and treat everything else as traversable.

### Option B: Preprocess to Graded Costs

Converting elevation maps into a 0-100 cost grid and then using a custom cost map layer. When given a DEM elevation map, the program could convert the slope and roughness of different sections into a 0-100 cost value. The cost value for all the sections could then be given to a custom cost map layer which informs the Nav2 stack of areas with the lowest cost. The benefits are that it allows the planner to specifically prefer gentle slopes instead of avoiding all steep terrain.

This approach is used by the company Terra Agent Robotics in their implementation of their Off-Road UGV's system [2]. The company uses elevation maps and traversability cost maps in its perception architecture for deep cost grid analysis. This approach appears to be common in environments were the terrain changes often and where there are multiple factors determining whether an area is traversable.

The cost of this option is medium since it requires developing and tuning a custom conversion mechanism that maps slop/roughness values from an elevation map to a 0-100 cost value. This option also requires developing a custom cost map layer that then utilizes the cost values to inform the Nav2 stack. This option would be the right choice when we want to grade costs based on steepness rather than simply mark slopes as obstacles.

### Option C: Do Nothing

Doing nothing means that we would retain the existing Nav stack that relies on only the camera images for informing routing decisions.

This option has the cost of making our navigation system faulty to poor lighting or dust conditions which we are likely to encounter during the competition. This cost would arrive during the competition and likely during our testing phase. There would be no implementation cost though since we wouldn't be changing anything.

This approach is used by the company John Deere in their implementation of their autonomous 8R tractor [3]. The company uses 16 cameras that provide 360 degree environmental perception. Neural networks analyze the images to determine whether areas are safe to drive over. However, the rover only has one camera that captures depth information so our approach wouldn't be able to follow their implementation design directly.

This option would be the right choice if we run out of time and have to focus on implementing the other requirements for the competition. This option could also be the right choice if we determine that the existing system works well enough and isn't worth changing. For example, if the existing system has 80-90% object detection and routing accuracy, then it may not be worth our limited time to improve it further.

## Analysis

The technical tradeoffs that matter for this decision are performance and complexity. We need our Nav2 routing system to be efficient since the rover will constantly be receiving new route information from the astronaut it is following. We also need the system to not be too complex so that we can finish our implementation on time and so future teams can build upon it easily.

### Option A: Preprocess to Occupancy Grid

It is unknown what the exact performance of this option will be since we can't test it. I can estimate that it would perform better on simple terrain since it will have the added information from the elevation maps, but it might not do well on complex terrain since this approach causes it to lose the exact elevation differences between the different terrain. This is because areas are simply marked as traversable or not and the specific elevation levels are not used to compare routes.

I can also reason that the processing speed will be about the same since the occupancy grid is precomputed once and then re-used at run time. The only added processing is the addition of the occupancy grid costs in the calculations which shouldn't add too much compute time. The complexity would be higher, but not by too much since it relies on standard Nav2 components.

### Option B: Preprocess to Graded Costs

It is unknown what the exact performance of this option will be since we can't test it. I can estimate that it would perform better on simple and complex terrain since it will have the added information from the elevation maps, which feed the elevation levels into cost calculations. Using cost values allows routes to be compared based on the collection of elevation levels rather than just traversability.

I can also reason that the processing speed will be about the same since the graded cost map layer is precomputed once and then re-used at run time. It will likely be slower than option A, however, since at run time it has to use a custom translation layer that goes from the graded costs to route recommendations. The complexity would be higher with the addition of a custom cost grader and translation layer.

### Option C: Do Nothing

It is unknown what the exact performance of this option is since the existing system doesn't work anymore. The system had worked on a previous version of the software, but has since stopped working after the club upgraded their software version. There was also no documentation of tests or performance metrics on the previous system so we don't have any metrics until we fix the past system to work on the new software version. We have been told that it worked well enough, but had a hard time with poor lighting and weather conditions.

This option has the benefit of not changing the processing speed or complexity since no implementation details are changed. This option will be the fastest since there is no additional layers or translations that need to be performed in order to make navigation recommendations. I have relied on our group mentor Jared for this information and the current code base.

## Recommendation and Verification Plan

Based on our progress speed and our current knowledge of the existing system's functionality, I would propose adopting Option A. Our progress has been relatively slow because of the lack of documentation of the existing system's functionality and our group's lack of experience working in the club's development environment. We are still working on getting the existing navigation system functioning and we don't have much time left in this term. Option A has the benefit of being an improvement to the navigation recommendations without adding too much complexity, which shouldn't impact our timeline as much as Option B.

As much as it would be nice to have specific cost analysis for different terrain to fine tune decisions, I'm not confident that we would be able to deliver this solution along with our other obligations. Option B would require a much deeper understanding and integration of custom Nav2 layers that we don't have experience in. If that was our only obligation, then I think we could do it but unfortunately we have many other parts to do as well.

The competition specifically requires being able to determine what hills are passable and which aren't. The current implementation works, but is highly susceptible to performance issues in poor lighting conditions which we are likely to encounter. Options A and B both provide improvements, but Option A comes with the simpler improvement method since it relies on a simple boolean to determine whether terrain is passable or not.

I believe Option A aligns better with the requirements our mentor proposed since the rover specifically can't traverse terrain that has greater than a 30 degree incline. We can then use that 30 degree rule to simply mark terrain as passable or not passable. The performance over the existing system (Option C) would be better since even in poor lighting conditions we would at least know what areas the rover can traverse.

We will know that Option A worked by testing the system in a simulation and physically on the rover. If the rover successfully reaches the goal post and navigates around hazardous terrain, then we will know that the occupancy grid is working and informing the routing decisions correctly. This will be checked as soon as we have a proof of concept running. We don't have any specific metrics besides reaching the goal. Failure would mean stopping early, going out of bounds, running out of time (30 min), or flipping the rover.

## Constraints

There are no licensing, IP, or partner confidentiality boundaries. All the code is open source and freely available. The only data we will be using is collected by our hardware and provided by the competition hosts. All data is free use and doesn't come with any constraints.


## Delegation and Validation

- **AI Tools Usage:** We haven't given anything to AI tools yet. The mentor's coding environment doesn't have a good way of supporting a built in tool, but we do plan on using it for answering specific questions. We will specifically ask it about conceptual topics that we can then research as well as formatting for libraries and function calls.

- **Automatic Checks:** We are using a separate branch that only gets merged to main when everything performs on the actual hardware. We don't have any existing hard-coded review gates besides our agreed terms. The staging/practice environment is the simulation where we simulate the rover navigating before moving the real rover. The rollback path would be going back to main branch or moving back in commits.

- **Personal Checks:** I haven't performed personal checks on the decision yet since we are just in the proposal stage.

## Decision

There is no decision at the moment since this is just the proposal.

## References

[1] MoveIt Pro Website, Mobile Base Support in MoveIt Pro, https://docs.picknik.ai/how_to/mobile_navigation/mobile_base_support/?utm_source=chatgpt.com, Accessed: 11/21/2026

[2] Tar Robotics Website, OFF-ROAD PHYSICAL AI, https://tar-robotics.com/?utm_source=chatgpt.com, Accessed: 11/21/2026

[3] John Deere Website, Why Do I Need Autonomy?, https://www.deere.com/en-us/products-solutions/tractors/autonomous-tractor/?utm_source=chatgpt.com, Accessed: 11/21/2026