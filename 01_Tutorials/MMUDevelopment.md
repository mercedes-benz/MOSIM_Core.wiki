# MMU Development

Modular Motion Units are central components of the MOSIM framework, generating motion for specific tasks (e.g. for the motion type categories below). They are partial motion models, that do not have to simulate everything in a monolithic software, but can focus on specific components of the motion. For example, an MMU implementing the type "Object/Grasp" can focus purely on the motion of the hand and the fingers, while not dealing with the problem of how to walk near the target object or how to reach it with the arm. 

### Motion Types
```mermaid
graph TD;
  Default-->Locomotion;
  Default-->Pose;
  Default-->Object;
  Default-->UseTool;
  Locomotion-->Walk;
  Walk-->Jog;
  Walk-->Run;
  Walk-->Crouch;
  Locomotion-->Turn;
  Locomotion-->ClimbLadder;
  Locomotion-->ClimbStairs;
  Pose-->Idle;
  Pose-->Reach;
  Pose-->WaiveHand;
  Pose-->StandingUp;
  Pose-->SittingDown;
  StandingUp-->_Chair;
  StandingUp-->_Car;
  SittingDown-->Floor;
  SittingDown-->Chair;
  SittingDown-->Car;
  Object-->Release;
  Object-->Move;
  Object-->Carry;
  Object-->Grasp;
  Object-->Close;
  Object-->Open;
```


## Nativ MMU Development

In order to integrate your motion synthesis technique to the MOSIM framework, it is sufficient to implement the [MMU Interface](../02_Architecture/05_interfaces_formats/Motion-Model-Unit) and use either one of the provided Adapters (Unity, Python or C#) or implement your own [Adapter](../02_Architecture/05_interfaces_formats/Adapter). 

## MMU Development using the Adapters (C#, Unity)

In order to use the C# or Unity Adapter, it is sufficient to implement the [MMU Interface](../02_Architecture/05_interfaces_formats/Motion-Model-Unit) and compile the MMU according to the adapter specification (including the required *.dlls and description.json file). Examples for this can be found in the Basic MMUs inside the MOSIM_Core repository. 


### How to develop a C# MMU
*  Creating a new library project (.NetFramework 4.6 or older)
*  Integration of MMIStandard and MMICSharp into project
*  Creating a new class for implementing the MMU functionality which inherits from MMUBase
*  (Optionally) annotation of the provided events and MMUDescription using the MAttributes
*  Building of the MMU and its artifacts and optionally automatic generation of the description file



### Automatic Description Generation

The C# repository contains a program for automatically generating description files based on annotated meta-data in the code.
The application must be executed in the postbuild of the MMU.


At the top of the class, the MMUDescription must be annotated. This MMUDescriptionAttribute contains all mandatory properties required to automatically generate an MMUDescription.

```cs
   [MMUDescriptionAttribute("Felix Gaisbauer", "1.0", "CarryMMUNested", "carryNested", "","A carry MMU", "A carry MMU realized as nested co-simulation")]
   public class CarryMMUNestedImpl:MMUBase
   {
     ... class code in here
   }
```

In addition to the MMUDescription, the parameters/constraints required by the MMU must be further specified using the MParameterAttribute. These attributes describe the name of the parameter, the type as well as if the parameter is required or mandatory. Moreover a textual description is provided.

```cs
   [MParameterAttribute("TargetID", "ID", "The id of the object which should be carried", true)]
   [MParameterAttribute("Hand", "{Left,Right}", "The hand of the carry motion", true)]
   public override MBoolResponse AssignInstruction(MInstruction instruction, MSimulationState simulationState)
   {
     ... program logic in here
   }
```

Analogously, custom events which are provided by the MMU can be annotated above the DoStep function.

```cs
   [MSimulationEventAttribute("PositioningFinished", "PositioningFinished")]
   public override MSimulationResult DoStep(double time, MSimulationState simulationState)
   {
     ... program logic in here
   }
```

After having defined all meta information, next, the description file can be automatically generated.
Please insert in the postbuild events of Visual studio as outlined in the following: 

`"../../../MMUDescriptionAutoGenerator\bin\Debug\MMUDescriptionAutoGenerator.exe" "$(TargetDir)$(ProjectName).dll"`

This will execute the generated executable of the MMIDescriptionAutoGenerator. As result a MMUDescription file will be stored in the project output directory.

Below, the outcome of the auto-generated description file is illustrated.

```json
{
  "Name": "CarryMMUNested",
  "ID": "20ab6123-22b1-4226-ae0b-41edeef91844",
  "AssemblyName": "CarryMMUNested.dll",
  "MotionType": "carryNested",
  "MotionSubType": "",
  "Language": "C#",
  "Author": "Felix Gaisbauer",
  "Version": "1.0",
  "Prerequisites": null,
  "SupportedProportions": null,
  "Properties": null,
  "Dependencies": null,
  "Events": [ "PositioningFinished" ],
  "LongDescription": "A carry MMU realized as nested co-simulation",
  "ShortDescription": "A carry MMU",
  "Parameters": [
    {
      "Name": "TargetID",
      "Type": "ID",
      "Description": "The id of the object which should be carried",
      "Required": true
    },
    {
      "Name": "Hand",
      "Type": "{Left,Right}",
      "Description": "The hand of the carry motion",
      "Required": true
    }
  ],
  "SceneParameters": null,
}
```



### Debugging a MMU

The repository contains an application named DebugAdapter which can be used for debugging developed MMUs.
The core idea of the DebugAdapter is to host a virtual adapter in debug mode which incorporates the desired MMU as direct project reference. The Adapter just acts as a proxy forwarding the commands. 
The adapter actively registers at the central MMIRegister and handles incoming requests, which will be forwarded to the MMU.
Ultimately, this allows to debug the created MMUs.
For Unity MMU a similar mechanism is integrated in the [MMUGenerator](https://github.com/Daimler/MOSIM_Tools/wiki/MMUGenerator).


Below the DebugAdapter example class is illustrated.
Please note that the code could be integrated in any project for testing purposes.
A good practise is to create a class within the developed MMU project.
By switching the application type from library to console application, the virtual adapter could be instantly started without requiring external software.


```cs
    /// <summary>
    /// Class used for debugging the MMU
    /// </summary>
    class Debug
    {
        static void Main(string[] args)
        {
            using (var debugAdapter = new DebugAdapter.DebugAdapter(typeof(CarryMMUImpl)))
            {
                Console.ReadLine();
            }
        }
    }
```




### Unity specifics
Since Unity MMUs heavily rely on the Unity engine and its functionality, the MMUs consists of two parts:
First, the source code in C#. Second, AssetBundle files which contain resources of the UnityEngine (e.g. the digital human model, GameObjects). The development of UnityMMUs should be done using the MMUGenerator.
The MMUGenerator has a separate [wiki entry](https://github.com/Daimler/MOSIM_Tools/wiki/MMUGenerator).



## MMU Development using the Adapters (Python)

As python software usually requires optimized python environments, we provided the MMIStandard and MMIPython implementation as pip-packages. After installing these packages into your python environment (e.g. by using the deploy script), you can easily start a python adapter using a similar script as below

```python

import MMIPython.PythonAdapter as PythonAdapter
from MyMMUPackage import MyMMU

description = ""

with open("./description.json", "r") as f:
	description = " ".join(f.readlines())
if __name__ == "__main__":
	PythonAdapter.start_adapter([(description, MyMMU)])
``` 

## MMU Development using the MMUGenerator

We provide an open-source Generator for MMUs integrated in Unity. This generator can assist in packaging and distributing animation-based motion models from Unity. For more information, please consider the documentation of the [MMU Generator](https://github.com/Daimler/MOSIM_Tools/wiki/MMUGenerator)

## Motion Transfer

Motion is transferred using an intermediate skeleton structure and [MAvatarPostureValues](../02_Architecture/05_interfaces_formats/Avatar). You can either generate this data on your own, following the explanation in the documentation for the [intermediate skeleton](../02_Architecture/04_concepts/intermediate-skeleton) or by using the [retargeting service](https://github.com/Daimler/MOSIM_Services/wiki/Retargeting-Service). For more information, please consider the respective documentation. 