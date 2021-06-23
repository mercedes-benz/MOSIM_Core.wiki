If you want to develop MMUs, you need to prepare your system with a few tools and components. In general, you require the following three components

1. **Existing MMI Environment**: The MMI Environment is required to execute the MMU and integrate it into the framework. For an easy setup, please consider using the [precompiled environment](https://github.com/Daimler/mosim_core/wiki/InstallPrecompiled)
2. **Target Engine (Unity)**: A target engine is required to trigger the execution and visualize the result. You can find an example Unity target engine project in the [Github Demo Repository](https://github.com/Daimler/MOSIM_Demos) and more information the [documentation](https://github.com/Daimler/mosim_core/wiki/IntegratingFramework)
3. **MMU Development Tools**: Depending on the programming language you are using, different tools are provided, which help for MMU Development. 

If you get started with the MOSIM Framework, we do recommend starting with the Unity Demo repository. Here, we provide several example scenes, e.g. the [SingleMMUs Scene](https://github.com/Daimler/MOSIM_Demos/tree/master/Unity/Assets/MMI/Scenes/SingleMMUs) located in `Assets/MMI/Scenes/SingleMMUs`, which is perfectly suited for MMU development and testing. 

In order to invoke an MMU, a `MInstruction` must be created inside the target engine and sent to the co-simulator. The co-simulator will activate and interact with the MMU depending on the instructions. For example, we can create an instruction to wave at a goal object with the following code inside of a [Avatar Behavior Component](https://github.com/Daimler/MOSIM_Demos/blob/master/Unity/Assets/MMI/Scenes/SingleMMUs/TestSingleMMU.cs). 

```cs

MInstruction idleInstruction = new MInstruction(MInstructionFactory.GenerateID(), "Idle", "Pose/Idle");

MInstruction waveObject = new MInstruction(MInstructionFactory.GenerateID(), "wave to", "Pose/Wave")
{
   Properties = PropertiesCreator.Create("TargetID", UnitySceneAccess.Instance["WaveObject"].ID),
};

this.CoSimulator.Abort();
this.CoSimulator.AssignInstruction(idleInstruction, new MSimulationState() { Initial = this.avatar.GetPosture(), Current = this.avatar.GetPosture() });
this.CoSimulator.AssignInstruction(waveObject, new MSimulationState() { Initial = this.avatar.GetPosture(), Current = this.avatar.GetPosture() });


```

For more information on how to use the MMI framework inside a Unity target engine, please consider reading the documentation on [Integrating the MOSIM Framework to Unity](https://github.com/Daimler/mosim_core/wiki/IntegratingFramework). 

## MMU Development in Unity

For MMU development in Unity, we do recommend using the MMU Generator, which currently is provided in a stable release for Unity 2018.4.1.f1. To develop MMUs in Unity, you require an installation of Unity 2018.4.1.f1 and Visual Studio. If you want to utilize the MMU Generator in its released form, first create an empty 3D Project and integrate the MMU Generator. For more information on the MMU Generator, please consider [its documentation](https://github.com/Daimler/MOSIM_Tools/wiki/MMU-Generator). 

In order to create more complex MMUs, you can use the Unity Animation Controller. For more information on how to use the animation controller, please consider reading our [Introduction to Unity Animators](https://github.com/Daimler/MOSIM_Core/wiki/Introduction-to-Unity-Animators). 

Unity MMUs with a working animator have to be integrated to the MOSIM Framework. For more information about the integration, please check our documentation on [MMUs in Unity](https://github.com/Daimler/MOSIM_Core/wiki/MMUs-in-Unity). 


## MMU Development in native C#
- MMICSharp.dll, MMIStandard.dll, MMIAdapter.dll
- Visual Studio

## MMU Development in native Python
- Python environment with MMIStandard and MMIPython installed