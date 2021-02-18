# Launcher (MMIRegisterService)

The launcher is the main component that starts the overall MMI environment. In particular, the component can optionally start all services and the available adapters using the MExecutableDescription file. Moreover, the component serves as central registry and provides information regarding the available adapters, services and MMUs. Especially, the target engine uses the Launcher to access the available Motion Model Units. It can be therefore considered as logical communication layer. 

## MMI Register Service

| &lt;&lt;interface&gt;&gt; <br /> MMIRegisterService |
| ------ |
| +GetRegisteredAdapters(sessionID: string): list<MAdapterDescription> <br /> +GetRegisteredServices(sessionID: string): list<MServiceDescription> <br /> +GetAvailableMMUs(sessionID: string): map<MMUDescription,list<MIPAddress>> <br /> +RegisterAdapter(description: MAdapterDescription): MBoolResponse <br /> +UnregisterAdapter(description: MAdapterDescription): MBoolResponse <br />
+RegisterService(description: MServiceDescription): MBoolResponse <br /> +UnregisterService(description: MServiceDescription): MBoolResponse <br /> +CreateSessionID(properties: map<string, string>): string |

<ins> Detailed description of available parameters/functions:
| Function Name         | Description                                                                                                             |
|-----------------------|-------------------------------------------------------------------------------------------------------------------------|
| GetRegisteredAdapters | Returns all registered Adapters in the current MMI environment.                                                         |
| GetRegisteredServices | Returns all registered Services in the current MMI environment.                                                         |
| GetAvailableMMUs      | Returns all available MMus in the current MMI environment with the respective addresses at which the MMU is accessible. |
| RegisterAdapter       | Allows registering an adapter in the current environment.                                                               |
| UnregisterAdapter     | Allows unregistering an adapter in the current environment.                                                             |
| RegisterService       | Allows registering a service in the current environment.                                                                |
| UnregisterService     | Allows unregistering an adapter in the current environment.                                                             |
| CreateSessionID       | Returns a unique session ID                                                                                             |

In general, the proposed launcher is provided with the released version of the framework. The launcher is able to start executables applications such as adapters or services. For this purpose a description file is required.

### Executable Description

| MExecutableDescription |
| ------ |
| +Name: string <br /> +ID: string <br /> +Language: string <br />  +ExecutableName: string <br /> +Author: string <br /> +Version: string <br /> +Dependencies: list<string> <br /> +Vendor: string <br /> +VendorDomain: string <br /> +ServiceURL: string <br /> +UpdateUrl: string |

<ins> Detailed description of available parameters/functions:
| Parameter      | Required | Description                                                        |
|----------------|----------|--------------------------------------------------------------------|
| Name           | x        | The name of the application.                                       |
| ID             | x        | Unique id of the application.                                      |
| Language             | x        |                                       |
| ExecutableName | x        | The name of the executable file (e.g., adapter.exe or service.bat) |
| Author             | x        |                                       |
| Version             | x        |                                       |
| Dependencies   |          | Optional dependencies to start the application.                    |
| Vendor     |          | Optional properties.      |
| VendorDomain             |       |                                       |
| ServiceUrl             |         |                                       |
| UpdateUrl             |         |                                       |


