# Technical Architecture

In order to combine several heterogeneous digital human simulation approaches in practice, a technical architecture fulfilling the requirements of the different use-cases and technology provider is necessary. In the following, a detailed presentation of the derived technical architecture for the MMI framework is provided.

## Overview

The proposed framework comprises several components interconnected by a platform independent middleware. The following figure visualizes the overall framework and the involved components. 

![image](uploads/27e68f11c9288f10bd3e7803775c158d/image.png)

## Interface Components

### Motion Model Unit

To incorporate heterogeneous motion synthesis approaches in a common framework, it is indispensable to provide compatibility for many platforms. Therefore, each MMU can be realized in the particular programming language of the simulation approach. Each MMU implements the platform-independent interface as illustrated in Figure 2. The suggested interface is limited in its functionality to ease the cross-platform implementation.  Additionally, each MMU provides a description file in which the motion type, specific parameters and the name of the unit are specified. To enlarge the possible portfolio of compatible algorithms, the MMUs can furthermore comprise a specific skeleton as required by the respective approach. The retargeting from/to the reference skeleton can be semi-automatically performed by a dedicated retargeting service, which is available to the MMU.  The MMUs itself have a programming language specific format: Utilizing languages such as C#, or C++, the MMUs are represented as dll.files and can be instantiated during runtime. It is important to note, that the co-simulation and MMU have an identical interface in order to allow nested MMUs. The specific interface of the MMU is described in 3.2. Overall, independent of the programming language an MMU is represented as zip archive, with a contained description file and the programming language specific files.

Relevant Interface Descriptions:
* [Motion Model Units](./Interfaces_formats/motion_model_unit)
* [MMU Description](./Interfaces_formats/MMUDescription)

### Adapter
If the MMUs are realized as separate standalone applications, each MMU must implement the communication by itself, which induces potential error sources and an implementation overhead. For instance, if the communication formats change over time (e.g., a new version of the standard is introduced), each MMU must be manually adjusted, which induces uneconomically high implementation efforts. Moreover, MMUs being realized as separately hosted applications might lead to performance bottlenecks, since the scene has to be synchronized multiple times for each MMU. To avoid this and counterbalance the drawbacks, the so-called adapters are proposed. 
The adapters implement the communication protocols and functionality and are responsible for managing the MMUs, whereas the adapters act as proxy for the communication. In particular, the adapters are provided for each compatible programming language (e.g. C#, C++, Java, Python). The components contain a session handling to allow multiple avatars and consumers using the same adapter instance. Moreover, the adapters buffer the scene, whereas only the deltas are transmitted.  Given the buffered scene, the MMUs contained in the adapter can access the scene with very low latency, since no further web- or inter-process communications needs to be carried out. The adapter further provides access to the available services of the framework. A detailed overview of the specific interface of the adapter is available in section 3.2.

Relevant Interface Descriptions:
* [MMI Adapter](interfaces_formats/Adapter)

### Target Engine
As central accessing point of the end-user and the different use-cases, the target engine is responsible for the visualization of the scene and the digital human model. The component provides the ground truth scene and is realized in a specific programming language.
Additionally, an internal skeleton can be utilized within the target engine, whereas the retargeting from/to the reference skeleton can be semi- automatically performed by a retargeting service. The target engine needs to provide a standardized accessing functionality of the scene (e.g. get object with name "x", get transform of "y"). Furthermore, manipulations of the scene as intended by MMUs or the co-simulation must be applicable to the scene.

Relevant Interface Descriptions:
* 

### Communication Layer:
Closely linked to the target engine, the so-called communication layer encapsulates the communication to the MMUs. The layer provides the accessing functionalities of the MMUs as they were on the local machine. The abstraction layer should be provided as implementation for each programming language, whereas the functionality might be adapted to specific applications.

Relevant Interface Descriptions:
* 

### Middleware
As an essential component for connecting the different components of the framework, the middleware is a crucial aspect.  In general, vast amounts of different middleware solutions are available. For the desired MOSIM framework, different state of the art solutions have been examined. To ease cross-platform implementation, Apache Thrift [9] is utilized. Reasons for the selection of Apache Thrift for the planned standard are the availability as open source project, and the definition of the interfaces using a single source represented as Interface Definition Language (IDL) file.  Moreover, the compatibility to the major programming languages and the performance were further major aspects that led to the selection of Apache Thrift.
The overall communication-formats and services of the framework are defined using the Thrift interface description language, whereas the source-code for the different platforms can be automatically generated.  In addition to the proposed document, the Thrift IDL files describing the MOSIM framework are provided as additional files online with the deliverable.

Relevant Interface Descriptions:
* 

### Services
To further increase the usability and shrink implementation efforts, functionality, which is oftentimes required by MMUs, is provided by so-called services. In particular, methods such as path planning, inverse kinematics, retargeting and collision-detection are offered as service. The services are realized using the common Apache Thrift middleware and implemented in a stateless manner, providing the capability to be used my multiple consumers. A detailed overview of the provided services in the MOSIM framework is given in section 3.2.

Relevant Interface Descriptions:
* 

### Launcher
Despite the previously mentioned components, the novel framework additionally comprises a component that starts the adapters/services and provides a register for managing the respective component in the framework.  The so-called launcher hosts a service, which acts as an entry point for the different components in the framework. In particular, the available adapters, services, as well as the respective connection information are provided. Moreover, the adapters and services actively register at the register service. In this way, the users of the MOSIM framework only need the address information of this centralized service in order to gather all required information being necessary for the utilization of the framework. A detailed overview of the Launcher interface and the workflow is given in section 3.2 and 3.3. The launcher application is provided in addition to this document as part of the MOSIM deliverable.

Relevant Interface Descriptions:
* [Launcher](./interfaces_formats/Launcher)

### Intermediate Skeleton
Event though not depicting a separate component, the so-called intermediate skeleton is an important concept of the proposed framework.  The intermediate skeleton is a standardized skeleton hierarchy/structure, which is utilized to transfer the posture data between the different components. Therewith, each avatar/skeleton must be mapped to the intermediate skeleton. A detailed overview of the specific format is given in 3.2.5.

Relevant Interface Descriptions:
* [Avatar Description](./interfaces_formats/Avatar_Representation)

