# Carry MMU

## Scope
The Carry MMU allows to model the corresponding carry behavior for single handed, as well as both handed carry motions.
The MMU furthermore allows to concurrently handle the left and right hand independently.


![image](https://raw.githubusercontent.com/wiki/Daimler/MOSIM_Core/BasicMMUs/cs/CSMMUImages/CarryMMU.png?token=AQDBO3RA557CFVXXC2F7DXK7ZH6YC)

## Overall Data



| Property             |  Values |
| --- | ------ |
| Name                 |CarryMMU|
| ID | daimler.com:.CarryMMU/1.0 |
| VendorDomain | daimler.com |
| Vendor | Daimler Buses |
| Author |Felix Gaisbauer|
| Short description    |Implementation of a comprehensive carry MMU.|
| Long description    |A carry MMU that supports both, single handed and both handed. The MMU utilizes a model-driven approach based on inverse kinematics.|
| Programming Language | C# |
| Development Tools    | Visual Studio 2017 |
| Service dependencies | IKService|
| MMU dependencies (Motion types) | - |
| File dependencies | CarryMMU.dll|
| Application dependencies | requires .Net 4.5 or newer|
| Additional Libraries | - |
| MotionType | Object/Carry|
| Events| PositioningFinished |
| Basic MMU | yes |
| License | MIT|





## Functionalities
In the following an overview of the functionalities and parameters of the CarryMMU are provided.


### Parameters


#### Runtime Parameters

| Name | Type | Required| Description|
| ------ | ------ | ----- |----- |
| TargetID| MGeometryConstraint(ID)| yes | The id of the object which should be carried.|
| Hand| {Left,Right,Both}| true| The hand of the carry motion.|
| AddOffset| bool| no |Specifies whether an offset is automatically added to the carry position considering the object dimensions.|
| CarryTargetID| MGeometryConstraint(ID)| no |Specifies an optional carry target. If defined, this is used instead of the underlying posture as target.|
| Velocity| float| no |The max velocity of the hand motions contained in the carry motion.|
| CarryDistance| float| no |Specifies an optional distance for both handed carrying without a carry target.|
| CarryHeight| float| no |Specifies an optional height for both handed carrying without a carry target.|



The most important parameter required by the MMU is the TargetID.
This parameter defines the target object that should be carried.
The parameter is an ID pointing to a respective MGeometryConstraint embedded in the instruction.
In addition, the Hand parameter must be set to define which hand is used for carrying.
Furthermore the MMU provides several optional parameters that can be set and affect the actual carry motion.


#### Scene Parameters

The CarryMMU does not require explicit scene parameters.

### Examples

```cs
MInstruction carryInstruction = new MInstruction("ID", "carry object", "Object/Carry")
{
     Properties = PropertiesCreator.Create("TargetID", UnitySceneAccess.Instance["GraspObject"].ID, "Hand", "Right"),
     StartCondition = reachInstruction.ID +":"+ mmiConstants.MSimulationEvent_End + "+ 0.01"
};
```


### Known Issues


## Technical Information

The CarryMMU utilizes a model-based approach using local motion planning.
To start the MMU, the avatar should have a respective object in the hand/ feasible grasping posture.
Consecutively, for one handed carry operations the object/hand is moved from the initial posture to the underlying posture (e.g. idle) with a maximum angular velocity and joint velocity.
Once finished an event of type PositioningFinished is provided.


## Licensing
Provided as basic MMU with MIT license.

