# Adapter

Strongly related to the MMUs and the co-simulation, the adapters encapsulate the communication and instantiate the respective MMUs. Therefore, it is important to note, that the interface of the adapter is essential for the data transmission within the MMI framework.

| &lt;&lt;interface&gt;&gt; <br /> MMIAdapter|
| ------ |
| +Language: string <br /> +Address: MIPAddress|
| +GetStatus(): map<string, string> <br /> +GetAdapterDescription(): MAdapterDescription <br /> +CreateSession(sessionID: string): MBoolResponse <br /> +CloseSession(sessionID: string): MBoolResponse <br /> +PushScene(sessionID: string, sceneChanges: MSceneUpdate): MBoolResponse <br /> +GetLoadableMMUs(): list<MMUDescription> <br /> +GetMMUs(sessionID: string): list<MMUDescription> <br /> +GetDescription(mmuID: string, sessionID: string): MMUDescription <br /> +GetScene(sessionID: string): list<MSceneObject> <br /> +GetSceneChanges(sessionID: string): MSceneUpdate <br /> +LoadMMUs(sessionID: string, list<string> mmus): map<string, string> <br /> +CreateCheckpoint(mmuID: string, sessionID: string): binary <br /> +RestoreCheckpoint(mmuID: string, sessionID: string, checkpointData: binary): MBoolResponse
---------------------------------------------------MMU specific functions--------------------------------------------------------------
+Initialize(avatarDescription: MAvatarDescription, properties: map<string,string>, mmuID: string, sessionId: string):  MBoolResponse <br /> +AssignInstruction(instruction: MInstruction, simulationState: MSimulationState, mmuID: string, sessionID: string): MBoolResponse <br /> +DoStep(time: double, simulationState: MSimulationState, mmuID: string, sessionId: string): MSimulationResult <br /> +CheckPrerequisites(instruction: MInstruction, mmuID: string, sessionId: string): MBoolResponse <br /> +GetBoundaryConstraints(instruction: MInstruction, mmuID: string, sessionID: string): list<MConstraint> <br /> +ExecuteFunction(name: string, parameters: map<string,string>, mmuID: string, sessionID: string):  map<string,string> <br /> +Abort(instructionID: string, mmuID: string, sessionId: string):MBoolResponse <br /> +Dispose(mmuID: string, sessionId: string):MBoolResponse |

The adapter provides all functionalities, which a single MMU has according to the specified interface. In addition, the adapters also provide functions to manage multiple MMUs and synchronize the scene.
In particular, the adapters provide an internal session handling for multiple clients. Moreover, the adapter need to load and instantiate the MMUS during runtime.

<ins> Detailed description of available parameters/functions:
| Function Name          | Description                                                                                                                                  |
|------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| GetStatus          |  
| GetAdapterDescription           |                                                                                 |
| CreateSession              |                                                                               |
| CloseSession        |                                                                                 |
| PushScene              |                                                                                                           |
| GetLoadableMMUs               |                                                                                               |
| GetMMus             |                                                                   |
| GetDescription      |                                                                        |
| GetScene                 |                                                                                              |
| GetSceneChanges     |                                                                       |
| LoadMMUs |                                                                  |
| CreateCheckpoint                  |                                                                                               |
| RestoreCheckpoint                |                                                                                            |
| Initialize        |                                                                 |
| AssignInstruction        |                                                                 |
| DoStep        |                                                                 |
| GetBoundaryConstraints        |                                                                 |
| CheckPrerequisites        |                                                                 |
| Abort        |                                                                 |
| Dispose        |                                                                 |
| ExecuteFunction        |                                                                 |

## Adapter Description

Similarly, to the MMUs, the Adapters contain also a description format (MAdapterDescription). The class contains useful information about the name and id of the adapter. Furthermore, the address information required for accessing the adapters is contained.

| MAdapterDescription|
| ------ |
| +Name: string <br /> +ID: string <br /> +Language: string <br /> +Addresses: list<MIPAddress> <br /> +Properties: map<string,string> <br /> +Parameters: list<MParameter> |

<ins> Detailed description of available parameters/functions:
| Parameter Name | Required | Description                                             |
|----------------|----------|---------------------------------------------------------|
| Name           | x        | The name of the adapter.                                |
| ID             | x        | A unique ID of the adapter.                             |
| Language       | x        | The supported programming language of the adapter.      |
| Addresses      | x        | A list of address under which the adapter is available. |
| Properties     |          | Optional properties of the adapter.                     |
| Parameters     |          | A list of optional parameters of the adapter.           |

## IP - Addresses

Since the overall framework takes intense usage of web-based communication, IP addresses are frequently exchanged. To allow a platform-independent exchange of this information in a standardized way, the MIPAddress class is provided.

| MIPAddress|
| ------ |
| +Address: string <br /> +Port: int |

<ins> Detailed description of available parameters:
| Parameter Name | Required | Description         |
|----------------|----------|---------------------|
| Address        | x        | The address url.    |
| Port           | x        | The specified port. |
