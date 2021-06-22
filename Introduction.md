The MOSIM Framework is an open modular framework for efficient and interactive simulation and analysis of realistic human motions for professional applications. It provides a simulation environment to combine task descriptions with behavior modeling and motion simulation in a modular and extendible fashion.

## What is the MOSIM Framework? 

In classical approaches, motions are simulated directly in the target engine. In the example of a manufacturing simulation of a car inside of the Unity Game Engine, all components would be implemented directly in the engine environment. Components are thus are not necessarily exchangeable with other simulation engines. For example, motions generated in [RAMSIS](https://www.human-solutions.com/de/produkte/ramsis-allgemein/index.html) or [IPS IMMA](https://industrialpathsolutions.se/ips-imma) are not directly applicable in Unity and vice-versa. The MOSIM Framework is focused on human simulation only, hence all other components inside a simulation (e.g. robots, production lines, etc.) are not simulated inside of the MOSIM Framework, but have to be simulated by another component (e.g. the FMI Framework) and are indirectly coupled in the target engine. 

The MOSIM Framework aims to separate motion simulation, task description, and behavior modeling in an engine agnostic simulation framework, allowing for the modular combination of different simulation frameworks and exchange of simulation models. The framework describes several components, among others:
* The **Target Engine** 
  * maintains the 3D scene (scene graph), 
  * contains the **Target Avatar**, which is simulated with the Framework
  * controls and integrates the simulation of other components (e.g. robots, production line, FMI simulations, etc.) which are not simulated by the MOSIM framework
  * provides a central clock
* **Modular Motion Unity (MMUs)** simulate human motions 
  * for a given goal (e.g. where to reach to, where to walk to, where to point at)
  * based on the current state of the simulation
  * with different techniques (e.g. kinematic models, physical simulations, neural networks)
  * and provide the result in discrete time steps (e.g. new pose based on a simulation duration of 0.03 seconds)
* A **Co-Simulation** is used to
  * schedule the execution of MMUs
  * combine results of parallel executed MMUs
  * manage constraints of MMUs
* A **Behavior Model** is used to 
  * incorporate higher-level task descriptions
  * provide information on the parameterization of MMUs to the co-simulator
  * create a logical order of MMUs to solve a higher-level task


As these frameworks are implemented in various programming languages, remote procedure calls with the [Apache Thrift](https://thrift.apache.org/) software are used to communicate between components. 

A complete description of the technical architecture and its components can be found in the [next page](https://github.com/Daimler/MOSIM_Core/wiki/Components-of-the-Framework).