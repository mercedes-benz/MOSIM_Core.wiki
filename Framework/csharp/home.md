# MMI CSharp Repository

## Overview

This repository contains projects related to C# and Unity.
In particular, the repository is structured in the following sub-projects:

*  MMIStandard
*  MMICSharp
*  MMIUnity
*  MMIAdapterCSharp
*  MMIAdapterUnity

## Deployment 


## Components
Within the following, a detailled description of the components/sub-projects is provided.

### MMIStandard

The MMIStandard comprises the auto-generated files and classes based on the common thrift interface.
The specific files are integrated via git submodules.

### MMICSharp

The MMICSharp projects provides helper functionalities on top of the MMIStandard specifically for C#.
Below, the most important components are described.



#### Access
In particular, clients for accessing the services are provided. 
Additionally, code for a user-friendly access of the components (MMUs,Adapters) is provided.

#### Adapter
Within the adapter namespace, several classes are contained which allow to host an adapter as required by the utilized DebugAdapters or the realzations of the UnityAdapter oder CSharpAdapter.

#### MMUBase

Moreover, for MMU development the base class MMUBase is provided. 
This class implements the required IMotionModelUnit.IFace interface defined in the Thrift IDL.

```mermaid
classDiagram
        IMotionModelUnitIface<|-- IMotionModelUnitDev
  	IMotionModelUnitDev<|-- MMUBase
			
```
### MMIUnity

MMIUnity adds functionality on top of the MMICSharp specifically for Unity.
Within the following, the most relevant components are discussed in detail.

#### MainThreadDispatcher

The proposed framework and its network communication works asynchronosuly in terms of utilized thread. The request and corresponding method invocations of thrift are carried out on a different thread than the main thread. To use the functionality of the Unity Engine, such as the animator, it is however required to perform these operations on the Unity main thread.
To overcome this issue, the MainThreadDispatcher can be utilized. This components internally uses a queue and accepts delegates which are executed. The MainThreadDisptacher can be used both, blocking and non-blocking.

#### UnityAvatarBase

The UnityAvatarBase is an important class which handles the interaction with a Unity based avatar.
It provides the functionality to read and write joint values as well as retargeting.

#### UnityMMUBase
The UnityMMUBase is the base class for MMU development in Unity. It inhertis from UnityAvatarBase.



```mermaid
classDiagram
	MonoBehavior<|-- UnityAvatarBase
	UnityAvatarBase<|-- UnityMMUBase
  	IMotionModelUnitDev<|-- UnityMMUBase
  	IMotionModelUnitIface<|-- IMotionModelUnitDev

	class UnityAvatarBase{
		+List<Transform> Bones
		+Transform RootTransform
		+Transform RootBone
		+bool AutoComputeRootTransform

		+SetupRetargeting()
                +AssignPostureValues()
                +GetPosture():MAvatarPostureValues
                +GetZeroPosture():MAvatarPosture
                +GetRetargetedPosture():MAvatarPostureValues
                +GetSkeletonAccess():MSkeletonAccess.IFace

	}
	class UnityMMUBase{
		+MSceneAccess.Iface SceneAccess
		+IServiceAccess  ServiceAccess
		+MSkeletonAccess.Iface SkeletonAccess
		+AdapterEndpoint AdapterEndpoint


	}
	class IMotionModelUnitDev{
	}
					

```



### MMIAdapterCSharp

The MMIAdapterCSharp is an executable program which realizes an adapter for the programming language C#.
The application is realized as console application and utilizes the adapter classes provided in the MMICSharp project.


### MMIAdapterUnity
Incorporates the functionalty of MMICSharp/Adapter.
Starts the AdapterController.
Provides custom MMUInstantiator.
Deployed as server build.
