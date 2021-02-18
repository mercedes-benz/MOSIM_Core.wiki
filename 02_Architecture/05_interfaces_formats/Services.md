# Services

Services are essential to ease the implementation for the MMU developers, co-simulation, behavior execution and target engine users. Within the MMI framework, a set of fundamental services is available. The interfaces of the specific services are listed below.

In analogy to the Adapters, the services also offer a standardized description format.

## Service Description

| MServiceDescription |
| ------ |
| +Name: string <br /> +ID: string <br /> +Language: string <br /> +Addresses: list<MIPAddress> <br /> +Properties: map<string,string> <br /> +Parameters: list<MParameter> |

<ins> Detailed description of available parameters:
| Parameter Name | Required | Description                                             |
|----------------|----------|---------------------------------------------------------|
| Name           | x        | The name of the service.                                |
| ID             | x        | A unique ID of the service.                             |
| Language       | x        | The supported programming language of the service.      |
| Addresses      | x        | A list of address under which the service is available. |
| Properties     |          | Optional properties of the service.                     |
| Parameters     |          | A list of optional parameters of the service.           |

## Service Base

Each provided service must implement and extend the MMIServiceBase. In particular, the base service contains a setup and a generic consume method, as outlined below.

| &lt;&lt;interface&gt;&gt; <br /> MMIServiceBase|
| ------ |
| +GetStatus(): map<string,string> <br /> +GetDescription(): MServiceDescription <br /> +Setup(avatar: MAvatarDescription, properties: map<string,string>): MBoolResponse <br /> +Consume(properties: map<string,string>): map<string,string> <br /> +Dispose(properties: map<string,string>): MBoolResponse <br /> +Restart(properties: map<string,string>): MBoolResponse |

<ins> Detailed description of available parameters:
| Function Name  | Description                                                                                                                                                                                                                      |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| GetStatus      | Returns the present status of the service.                                                                                                                                                                                       |
| GetDescription | Returns the specific MServiceDescription for the service.                                                                                                                                                                        |
| Setup          | Basic method to setup the service. This function can be used to reduce the network traffic. For instance, instead of transferring the full hierarchy, only the posture values can be transmitted if being initialized in before. |
| Consume        | Function to consume a service without needing the explicit interface. This can be utilized if new services are added to the framework which signature is not known yet.                                                          |
| Dispose |                                                                                                                                                                         |
| Restart |                                                                                                                                                                         |

## Retargeting Service

The MRetargetingService depicts a fundamental service within the proposed MMI framework. In particular, the MMU developers can utilize the service to map between the intermediate and the specific skeleton. Moreover, the target engine developers can further take usage of the proposed service.

| &lt;&lt;interface&gt;&gt; <br /> MRetargetingService|
| ------ |
| +SetupRetargeting(globalTarget: MAvatarPosture): MAvatarDescription <br /> +RetargetToIntermediate(globalTarget: MAvatarPosture): MAvatarPostureValues <br /> +RetargetToTarget(intermediatePostureValues: MAvatarPostureValues): MAvatarPosture |

<ins> Detailed description of available parameters:
| Function Name          | Description                                                                           |
|------------------------|---------------------------------------------------------------------------------------|
| SetupRetargeting       | Sets up the retargeting given the different postures.                                 |
| RetargetToIntermediate | Retargets the posture values to the intermediate skeleton.                            |
| RetargetToTarget     | Retargets the posture values from the intermediate skeleton to the specific skeleton. |

## Path Planning Service

A further service, which is provided by the MMI framework, is the MPathPlanningService. The service allows computing a collision-free path given a start and end-configuration. In particular, the service provides multiple operations modes for computing paths with different dimensionalities and criteria.

| &lt;&lt;interface&gt;&gt; <br /> MPathPlanningService|
| ------ |
| +ComputePath(start: MVector3, goal: MVector, sceneObjects: list<MSceneObject>, properties: map<string,string>): MPathConstraint |

<ins> Detailed description of available parameters:
| Function Name | Description                                                       |
|---------------|-------------------------------------------------------------------|
| ComputePath   | Computes a path using the specified parameters and scene objects. |

A more detailed description can be found in the [UnityPathPlanning Documentation](02_Architehttps://github.com/Daimler/MOSIM_Services/wiki/UnityPathPlanning/Home)

## Collision Detection Service

An essential service within the framework is the MCollisionDetectionService. The service allows detecting collisions between specified colliders, as frequently required for digital human simulations.

| MCollisionDetectionService|
| ------ |
| +ComputePenetration(colliderA: MCollider, transformA: MTransform, colliderB: MCollider,  transformB: MTransform): MVector3 <br /> +CausesCollision(colliderA: MCollider, transformA: MTransform, colliderB: MCollider,  transformB: MTransform): bool |

<ins> Detailed description of available parameters:
| Function Name      | Description                                                                                  |
|--------------------|----------------------------------------------------------------------------------------------|
| ComputePenetration | Computes the penetration between two colliders given their hypothetical position/rotation.   |
| CausesCollision    | Indicates whether the two specified colliders cause a collision given the position/rotation. |

## Inverse Kinematics Service

Since inverse kinematics is a fundamental aspect of human motion synthesis and used throughout different technologies, the framework also provides a service for computation of inverse kinematics. 

| MInverseKinematicsService|
| ------ |
| +ComputeIK(postureValues: MAvatarPostureValues, properties: list<MIKProperty>):MAvatarPostureValues <br /> +CalculateIKPosture(postureValues: MAvatarPostureValues, constraint: list<MConstraint>, properties: map<string, string>): MIKServiceResult |

<ins> Detailed description of available parameters:
| Function Name | Description                                                                                                                                    |
|---------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| ComputeIK     | The method computes a novel posture based on the given MIKProperties. In particular, the posture values of the resulting posture are returned. |
| CalculateIKPosture | |

### IK Property

The IK service comes with a set of additional structures that simplify the utilization of the service. The provided formats are presented below:

| MIKProperty |
| ------ |
| +Values: list<double> <br /> +Weight: double <br /> +Target: MEndeffectorType <br /> +OperationType: MIKOperationType |

<ins> Detailed description of available parameters:
| Parameter     | Required | Description                                                                |
|---------------|----------|----------------------------------------------------------------------------|
| Values        | x        | The values for the specified MIKOperationType (e.g. positions, rotations). |
| Weight        | x        | The weight of the property ([0; 1]).                                       |
| Target        | x        | The MEndeffectorType, which should be adjusted.                            |
| OperationType | x        | The specific operation that should be carried out using the IK.            |

### IK Operation Type

| MIKOperationType (enum) |
| ------ |
| SetPosition <br /> SetRotation |

### End Effector Type

| MEndeffectorType (enum) |
| ------ |
| LeftHand <br /> LeftFoot <br /> RightHand <br /> RightFoot <br /> Root |

### IK Service Result

| MIKServiceResult |
| ------ |
| +Posture: MAvatarPostureValues <br /> +Success: bool <br /> +Error: list<double> |

<ins> Detailed description of available parameters/functions:
| Parameter Name | Required | Description                                             |
|----------------|----------|---------------------------------------------------------|
| Posture          |         |                                |
| Success          |         |                                |
| Error          |         |                                |

## Blending Service

To blend between consecutive posture for motion synthesis or transition modeling, the so-called MBlendingService is provided in the framework.

| MBlendingService |
| ------ |
| +SetBlendingMask(mask: map<MJointType, double>, avatarID: string) MBoolResponse <br /> +Blend(startPosture: MAvatarPostureValues, targetPosture: MAvatarPostureValues, weight: double): MAvatarPostureValues |

<ins> Detailed description of available parameters:
| Function Name   | Description                                                                                    |
|-----------------|------------------------------------------------------------------------------------------------|
| SetBlendingMask | Method sets the blending mask for the given avatar id.                                         |
| Blend           | Method performs a blend from the start to the target posture using the specified blend weight. |

## Service Access

To access all services, the MServiceAccess interface is provided. It is accessible from the MMUs and co-simulation. It contains all defined interfaces of the previously described services. Since Apache Thrift does not allow using services as class members, the specific MServiceAccess must be manually provided for each Adapter implementation.

| &lt;&lt;interface&gt;&gt; <br /> MServiceAccess |
| ------ |
| +InverseKinematics: MInverseKinematicsService <br /> +Retargeting: MRetargetingService <br /> +PathPlanning: MPathPlanningService <br /> +CollisionDetection: MCollisionDetectionService <br /> +MotionBlending: MMotionBlendingService |

<ins> Detailed description of available parameters:
| Function Name      | Description                               |
|--------------------|-------------------------------------------|
| InverseKinematics  | Access to the InverseKinematics service   |
| Retargeting        | Access to the retargeting service         |
| PathPlanning       | Access to the path planning service       |
| CollisionDetection | Access to the collision detection service |
| MotionBlending     | Access to the motion blending service     |

| Note |
| ------ |
| Deprecated: Couldn't find MServiceAccess in the thrift files |

## Posture Blending Service

| &lt;&lt;interface&gt;&gt; <br /> MPostureBlendingService |
| ------ |
| +Blend(startPosture: MAvatarPostureValues, targetPosture: MAvatarPostureValues, weight: double, mask: map<MJointType, double>, properties: map<string,string>): MAvatarPostureValues <br /> +BlendMany(startPosture: MAvatarPostureValues, targetPosture: MAvatarPostureValues, weight: list<double>,  mask: map<MJointType, double>, properties: map<string,string>): list<MAvatarPostureValues> |

<ins> Detailed description of available parameters:
| Function Name      | Description                               |
|--------------------|-------------------------------------------|
| Blend  |    |
| BlendMany        |          |

A more detailed description can be found in the [PostureBlending Documentation](02_Architehttps://github.com/Daimler/MOSIM_Services/wiki/PostureBlending/home)

## Grasp Pose Service

| &lt;&lt;interface&gt;&gt; <br /> MGraspPoseService |
| ------ |
| +GetGraspPoses(posture: MAvatarPostureValues, handType: MJointType, sceneObject: MSceneObject, repositionHand: bool): list<MGeometryConstraint> |

<ins> Detailed description of available parameters:
| Function Name      | Description                               |
|--------------------|-------------------------------------------|
| GetGraspPoses  |    |

A more detailed description can be found in the [GraspPointService Documentation](02_Architehttps://github.com/Daimler/MOSIM_Services/wiki/GraspPointService/home)

| Note |
| ------ |
| The following interfaces is not used by the grasp pose service anymore and probably can be removed savely.  |


| MHandPose |
| ------ |
| +Joints: list<MJoint> <br /> +Properties: map<string, string> |

<ins> Detailed description of available parameters/functions:
| Parameter Name | Required | Description                                             |
|----------------|----------|---------------------------------------------------------|
| Joints         |         |                                |
| Properties          |         |                                |


## Walk Point Estimation Service

| &lt;&lt;interface&gt;&gt; <br /> MWalkPointEstimationService |
| ------ |
| +EstimateWalkPoints(sceneObjects: list<MSceneObject>, target: MSceneObject, amount: i32, properties: map<string, string>): list<MWalkPoint> |

<ins> Detailed description of available parameters:
| Function Name      | Description                               |
|--------------------|-------------------------------------------|
| EstimateWalkPoints  |    |

A more detailed description can be found in the [WalkPointEstimation Documentation](02_Architehttps://github.com/Daimler/MOSIM_Services/wiki/WalkPointEstimation/home)

| MWalkPoint |
| ------ |
| +PositionConstraint: MGeometryConstraint <br /> +Suitability: double |

<ins> Detailed description of available parameters/functions:
| Parameter Name | Required | Description                                             |
|----------------|----------|---------------------------------------------------------|
| PositionConstraint          |         |                                |
| Suitability          |         |                                |


## Coordinate System Mapper

| &lt;&lt;interface&gt;&gt; <br /> MCoordinateSystemMapper |
| ------ |
| +TransformToMMI_L(transform: MTransform, coordinateSystem: list<MDirection>): MTransform <br /> +TransformToMMI(transform: MTransform, firstAxis: MDirection, secondAxis: MDirection, thirdAxis: MDirection): MTransform <br /> +TransformFromMMI_L(transform: MTransform, coordinateSystem: list<MDirection>): MTransform <br /> +TransformFromMMI(transform: MTransform, firstAxis: MDirection, secondAxis: MDirection, thirdAxis: MDirection): MTransform <br /> +QuaternionToMMI_L(quat: MQuaternion, coordinateSystem: list<MDirection>): MQuaternion <br /> +QuaternionToMMI(quat: MQuaternion, firstAxis: MDirection, secondAxis: MDirection, thirdAxis: MDirection): MQuaternion <br /> +QuaternionFromMMI_L(quat: MQuaternion, coordinateSystem: list<MDirection>): MQuaternion <br /> +QuaternionFromMMI(quat: MQuaternion, firstAxis: MDirection, secondAxis: MDirection, thirdAxis: MDirection): MQuaternion <br /> +VectorToMMI_L(quat: MVector3, coordinateSystem: list<MDirection>): MVector3 <br /> +VectorToMMI(quat: MVector3, firstAxis: MDirection, secondAxis: MDirection, thirdAxis: MDirection): MVector3 <br /> +VectorFromMMI_L(quat: MVector3, coordinateSystem: list<MDirection>): MVector3 <br /> +VectorFromMMI(quat: MVector3, firstAxis: MDirection, secondAxis: MDirection, thirdAxis: MDirection): MVector3 |

<ins> Detailed description of available parameters:
| Function Name      | Description                               |
|--------------------|-------------------------------------------|
| TransformToMMI_L  |    |
| TransformToMMI  |    |
| TransformFromMMI_L  |    |
| TransformFromMMI  |    |
| QuaternionToMMI_L  |    |
| QuaternionToMMI  |    |
| QuaternionFromMMI_L  |    |
| QuaternionFromMMI  |    |
| VectorToMMI_L  |    |
| VectorToMMI  |    |
| VectorFromMMI_L  |    |
| VectorFromMMI  |    |

A more detailed description can be found in the [CoordinateSystemMapper Documentation](02_Architehttps://github.com/Daimler/MOSIM_Services/wiki/CoordinateSystemMapper/home)

| MDirection |
| ------ |
| +Right <br /> +Left <br /> +Up <br /> +Down <br /> +Forward <br /> +Backward |

<ins> Detailed description of available parameters/functions:
| Parameter Name | Required | Description                                             |
|----------------|----------|---------------------------------------------------------|
| Right         |         |                                |
| Left          |         |                                |
| Up          |         |                                |
| Down          |         |                                |
| Forward          |         |                                |
| Backward          |         |                                |




## AJAN Service

| &lt;&lt;interface&gt;&gt; <br /> MAJANService |
| ------ |
| +CreateAgent(name: string, template: string, knowledge: MRDFGraph): string <br /> +DeleteAgent(agentName: string): bool <br /> +ExecuteAgent(agentName: string, endpoint: string, content: MRDFGraph): string <br /> +ReceiveAsync(actionID: string, answer: i32) |

<ins> Detailed description of available parameters:
| Function Name      | Description                               |
|--------------------|-------------------------------------------|
| CreateAgent |    |
| DeleteAgent |    |
| ExecuteAgent |    |
| ReceiveAsync |    |

| Note |
| ------ |
| Deprecated: Couldn't find this in the thrift files |