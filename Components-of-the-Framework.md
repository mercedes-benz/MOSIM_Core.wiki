## Overview

The proposed framework comprises several components interconnected by a platform independent middleware. The following figure visualizes the overall framework and the involved components. 

![image](uploads/27e68f11c9288f10bd3e7803775c158d/image.png)

## Components
### Target Engine
The term **Target Engine** is used to describe the central clock and entity containing the scene-graph. It is the end-point using the MOSIM Framework to simulate a specific digital human model (target avatar) and is responsible for visualizing the scene and human model. It provides functionality in a communication layer to access the scene-graph and processes changes to the scene-graph triggered by the MOSIM Framework. 

<details>
<summary>More Information</summary>

The target engine contains the specific target avatar that is to be simulated. It initializes a new session in the MOSIM Framework with the anthropomorphic description of the target avatar. It provides a scene access service and a scene manipulation service to enable engine agnostic interaction with the scene graph. During the simulation, it provides the central clock to and queries frames from the co-simulation with the `DoStep` method of the co-simulator (see below). 

Relevant interface functions: 

* MSceneAccess
* MSceneManipulationService
* MAvatarDescription
* MCoSimulator

***

</details>

### Motion Model Unit (MMU)
Motion Model Units (MMUs) simulate motions for specific tasks. MMUs are not stateless and have to implement the `MotionModelUnit` interface. Sessions have to be initialized with an anthropometric description of the specific avatar that has to be simulated. Instructions have to be assigned to the MMU through the co-simulator to provide context to the MMU and a goal (e.g. where to reach to, where to walk to, etc.). MMUs can utilize services to solve additional tasks, e.g. for path-planning, inverse-kinematics, and posture blending. 

<details>
<summary>More Information</summary>

A MMU has to implement the `MotionModelUnit` interface containing the following functions: 

* Initialize
* AssignInstruction
* DoStep
* ...

Relevant Interface Functions: 
* MotionModelUnit
* MSimulationState
* MSimulationResult


***

</details>

### Co-Simulation
A co-simulation is utilized to orchestrate the specific scheduling and execution of MMUs. It implements the same functional interface as a MMU. It utilizes boundary constraints of MMUs to schedule the execution and combines the result of different MMUs to produce a single output pose per frame to be visualized in the target engine. A single instance of a co-simulator always simulates a single humanoid target avatar. The co-simulator does not simulate any other entities in the scene (e.g. robots, production line, etc.). 

<details>
<summary>More Information</summary>
The Co-Simulation should provide an additional co-simulator access service to enable communication with the behavior modeling. Although different implementations of a co-simulation are possible, a reference implementation was provided. This reference implementation utilizes a hierarchical execution scheme. 

Relevant Interface Functions: 
* MotionModelUnit
* MSimulationState
* MSimulationResult
* ...

***

</details>

### Behavior Modelling 

<details>
<summary>More Information</summary>
</details>

### High-Level Task Description

<details>
<summary>More Information</summary>
</details>

### Services
Services are used to encapsulate functionality that is required by different MMUs. For example, inverse kinematics (IK) solvers, path planning, motion blending, and retargeting are steps that many MMUs require. In order to re-use this functionality, several service interfaces are defined for these common tasks. In addition, a generic service interface was proposed to enable further implementation of services. 

<details>
<summary>More Information</summary>
There are different service interfaces, providing very specific functionality. In addition, there is a generic interface, to enable the further extension of new services without the requirement to change the core framework. 

Relevant Interface Functions:
* ...

*** 
</details>

### Adapters 

<details>
<summary>More Information</summary>
</details>

### Launcher (Registry)

<details>
<summary>More Information</summary>
</details>

### Middleware: Apache Thrift

<details>
<summary>More Information</summary>
</details>

### Intermediate Skeleton and Retargeting

<details>
<summary>More Information</summary>
</details>


<details>
<summary>Test</summary>
This is a test. 
</details>