# C# MMUs 

This is the wiki document for the MMU/CS repository, which contains MMUs realized using the programming language C#.
In the following, an overview as well as instructions for developing MMUs are provided.


## Overview
The repository contains realized MMUs, as well as additional helper tools.
In particular, an application for automatic generation of the description files from source code, as well as a virtual adapter for debugging are provided.


## How to develop a C# MMU
*  Creating a new library project (.NetFramework 4.6 or older)
*  Integration of MMIStandard and MMICSharp into project
*  Creating a new class for implementing the MMU functionality which inherits from MMUBase
*  (Optionally) annotation of the provided events and MMUDescription using the MAttributes
*  Building of the MMU and its artifacts and optionally automatic generation of the description file



## Automatic Description Generation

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



## Debugging a MMU

The repository contains an application named DebugAdapter which can be used for debugging developed MMUs.
The core idea of the DebugAdapter is to host a virtual adapter in debug mode which incorporates the desired MMU as direct project reference. The Adapter just acts as a proxy forwarding the commands. 
The adapter actively registers at the central MMIRegister and handles incoming requests, which will be forwarded to the MMU.
Ultimately, this allows to debug the created MMUs.
For Unity MMU a similar mechanism is integrated in the [MMUGenerator](https://git.hb.dfki.de/mosim/tools/mmugenerator/-/wikis/home).


Below the DebugAdapter example class is illustrated.
Please note that the code could be integrated in any project for testing purposes.
A good practise is to create a class within the developed MMU project.
By switching the application type from library to console application, the virtual adapter could be instantly started without requiring external software.

```cs
        static void Main(string[] args)
        {
            //Creating a dummy adapter description
            MAdapterDescription adapterDescription = new MAdapterDescription()
            {
                ID = Guid.NewGuid().ToString(),
                Language = "C#",
                Name = "Debug Adapter C#",
                Properties = new Dictionary<string, string>(),
                Addresses = new List<MIPAddress>() { new MIPAddress("127.0.0.1", 8999) }
            };

            //Create an adapter controller which hosts a new adapter at the given address using the MMUProvider and Instantiator
            using (AdapterController adapterController = new AdapterController(SessionData, adapterDescription, RegisterAddress, new MMUProvider(), new MMUInstantiator()))
            {
                adapterController.Start();
                Console.ReadLine();
            }
        }

        //Implementation of a MMU provider which directly uses the description of the MMU
        public class MMUProvider : IMMUProvider
        {
            public event EventHandler<EventArgs> MMUsChanged;

            public Dictionary<string, MMULoadingProperty> GetAvailableMMUs()
            {

                //Load the description from path -> Change this line for testing a different MMU
                MMUDescription mmuDescription = MMICSharp.Common.Communication.Serialization.FromJsonString<MMUDescription>(System.IO.File.ReadAllText("../../../ReachMMU/bin/Debug/description.json"));


                return new Dictionary<string, MMULoadingProperty>()
                {
                    {mmuDescription.ID, new MMULoadingProperty(){ Description = mmuDescription} }
                };
            }
        }

        //Implementation of a MMUInstantiator which directly instaniates the desired MMU
        public class MMUInstantiator : IMMUInstantiation
        {
            public IMotionModelUnitDev InstantiateMMU(MMULoadingProperty loadingProperty)
            {
                //Instantiate the respective MMU -> Change this line for testing a different MMU
                return new ReachMMU.ReachMMUImpl();
            }
        }
```

Update, the Debugging process has been further simplified. Now, only the following lines have to be used.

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




## Unity specifics
Since Unity MMUs heavily rely on the Unity engine and its functionality, the MMUs consists of two parts:
First, the source code in C#. Second, AssetBundle files which contain resources of the UnityEngine (e.g. the digital human model, GameObjects). The development of UnityMMUs should be done using the MMUGenerator.
The MMUGenerator has a separate [wiki entry](https://git.hb.dfki.de/mosim/tools/mmugenerator/-/wikis/home).


## Known Issues