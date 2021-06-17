# Integrating Existing Animation Controllers to Unity

In order to integrate an existing Unity animation controller to MOSIM, we have to create a custom MMU script. Ideally, this can be done by using the MMU Generator. After a new MMU was created, there should be a folder containing the MMU script as well as a reference character. At the current point, we do recommend utilizing the reference avatar, but replacing it with a custom character is possible. The generated MMU script contains a custom, but empty MMU script. In the following, we will describe the functions individually. Afterwards, an example implementation using the Waving MMU is described. 

## MMU Functions
The following MMU functions must be implemented. The MMU Interface is defined in the [MMU thrift file](https://github.com/Daimler/MOSIM_Core/blob/master/Framework/LanguageSupport/thrift/mmi/mmu.thrift).
### Initialize
_Parameters_: `MAvatarDescription avatarDescription; Map<string, string> properties`

_Returns_: MBoolResponse

This function gets called when the target engine is started and initializes a new target avatar. The target avatar is described with the `avatarDescription`. In this function, the MMU can initialize the avatar, adjust the environment based on the target scene and prepare everything for the MMU execution. If there is an error during initialization, the MMU can return a negative response, which will prevent the co-simulator to load. 
### AssignInstructions
_Parameters_: `MInstruction motionInstruction; MSimulationState simulationState`

_Returns_: MBoolResponse

In this function, an instruction is assigned. The instruction should contain all required information for the MMU to be executed. In case of IDs, please consider using IDs that are referring to Constraints rather than to scene objects. 
The `simulationState` describes the current state of the simulation, containing the current avatar pose and its constraints. 
If the requirements for execution are not met, the MMU can return a negative result. 
### DoStep
### MSimulationState
The MSimulationState contains two avatar definitions. 
* **Initial** describes the initial MAvatarPosture before any MMU was executed. Usually, it is the last frames posture after merging and applying all constraints. 
* **Current** describes the current MAvatarPosture with all animations from other MMUs applied, which are running in parallel and are executed prior to the current MMU. If no MMU was executed before, it will be equal to the initial posture. 
* **Constraints** describes the list of constraints, which should be enforced currently, this field should be (at least) forwarded to the simulation result. 
* **SceneManipulations** contains all scene manipulations, which are requested by MMUs that are executed prior to this MMU for the current frame. This field should be (at least) forwarded to the simulation result. 
* **Events** contains a list of events, which are sent by MMUs that are executed prior to this MMU for the current frame. This field should be (at least) forwarded to the simulation result. 

### MSimulationResult
* **Posture** contains the avatar posture after applying this MMU in the internal skeleton format. 
* **Constraints** this field contains all constraints combined: constraints from MMUs executed prior to this MMU and constraints enforced by this MMU. 
* **Events** this field contains all events combined: events from MMUs executed prior to this MMU and events evoked by this MMU. 
* **SceneManipulations** this field contains all scene manipulations combined: manipulations requested from MMUs executed prior to this MMU and manipulations requested by this MMU. 
* **DrawingCalls** this field can contain drawing calls from this MMU

## Example MMU: Waving
### Initialize
### AssignInstructions
### DoStep
### ...
### Sending Partial Motion Information
### Blending Motions with the Blending Service


