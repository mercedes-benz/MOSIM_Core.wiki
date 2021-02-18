# Turn Object MMU

## Scope
The TurnObjectMMU is an advanced MMU focusing on modeling turning motions of objects.

![image](https://github.com/Daimler/MOSIM_Core/wiki/BasicMMUs/cs/CSMMUImages/TurnObjectMMU.png)

## Overall Data


| Property             |  Values |
| --- | ------ |
| Name                 |TurnObjectMMU|
| ID | daimler.com:TurnObjectMMU/1.0 |
| VendorDomain | daimler.com |
| Vendor | Daimler Buses |
| Author |Felix Gaisbauer|
| Short description    |MMU models a turning motion related to objects (e.g. fastening a screw).|
| Long description    |MMU models a turning motion related to objects (e.g. fastening a screw).|
| Programming Language | C# |
| Development Tools    | Visual Studio 2017 |
| Service dependencies | IKService|
| MMU dependencies (Motion types) | - |
| File dependencies |TurnMMU.dll|
| Application dependencies | requires .Net 4.5 or newer|
| Additional Libraries | - |
| MotionType | Object/Turn |
| Events| End |
| Basic MMU | no|
| License | MIT|





## Functionalities
In the following an overview of the functionalities and parameters of the UnityLocomotionMMU are provided.


### Parameters


#### Runtime Parameters

| Name | Type | Required| Description|
| ------ | ------ | ----- |----- |
| SubjectID| MGeometryConstraint(ID)| yes| The id of the object that should be turned".|
| TargetID| MGeometryConstraint(ID)| no| Optionally defined target where the object should be turned towards.|
| Hand| {Left,Right}| no |The defined hand type.|
| MaxVelocity| float| no |The maximum velocity of the turning motion|
| Repetitions| int| no |How often the turning should be executed.|
| Angle| float| no |Specifies if the identical environment should be reused.|
| Axis| MGeometryConstraint(ID)| no |The axis around which the object is turned (the z direction is used).|
| MinAngle| float| no |The start angle for the turning motion.|
| MaxAngle| float| no |The end angle for the turning motion.|




#### Scene Parameters

The TurnObjectMMU does not require explicit scene parameters.

### Examples

```cs
MInstruction turnObjectInstruction = new MInstruction(Guid.NewGuid().ToString(), "turn: " + ObjectToTurn.name, "Object/Turn")
{
     Properties = new Dictionary<string, string>()
     {
           { "SubjectID", ObjectToTurn.MSceneObject.ID },
           { "Axis", this.TurnAxis.MSceneObject.ID },
           { "Repetitions", this.Repetitions.ToString() },
           { "Angle", this.Angle.ToString(System.Globalization.CultureInfo.InvariantCulture) },
           { "Hand", Hand.ToString() }
     },
     StartCondition = reachInstruction.ID +":" +mmiConstants.MSimulationEvent_End           
};
```



### Known Issues


## Technical Information

The TurnObjectMMU uses similary mechanisms compared to the MoveMMU.
However, the MMU is especially tailored to turning motions of objects.
The MMU utilizes inverse kinematics and local motion planning.


## Licensing
Provided as basic MMU with MIT license.

