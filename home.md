This Page provides an overview of the available documentation of the MOSIM/MMI framework.

![mosim](https://mosim.eu/____impro/1/onewebmedia/MOSIM%20Logo%20white%20background%20150.png?etag=%221b8a-5c57fd19%22&sourceContentType=image%2Fpng&ignoreAspectRatio&resize=150%2B84&extract=0%2B7%2B149%2B59)



# Framework
- [Setup Guide](https://github.com/Daimler/MOSIM_Core/wiki/MMI-Framework-Setup-Guide)

![concept](https://mosim.eu/____impro/1/onewebmedia/Artchitecture.png?etag=W%2F%2217ea6-5d566ea0%22&sourceContentType=image%2Fpng&ignoreAspectRatio&resize=845%2B366&extract=20%2B22%2B801%2B334)

## Language Support
To date, the MMI framework supports different programming languages out of the box.

### CSharp
- [CSharp Overview](https://github.com/Daimler/MOSIM_Core/wiki/CSharp)

- [MMU Development Guide C#](https://github.com/Daimler/MOSIM_Core/wiki/CSMMUs)



### Python
- [Python Overview](https://github.com/Daimler/MOSIM_Core/wiki/Python)

### C++

Although the basic C++ projects are provided within the repository, a completely running C++ environment is currently not provided. 
It is planned to release a working C++ version in 12-2020.


### Java

Although the basic Java projects are provided within the repository, a completely running Java environment is currently not provided. 
It is planned to release a working Java version in q1-2021.





## Constraints
The constraints are an important concept of the MMI framework and required to restrict and define a desired behavior and motion.
Hereinafter, links to the documentation of the available constraints are provided.

- [MTranslationConstraintType](https://github.com/Daimler/MOSIM_Core/wiki/01-MTranslationConstraintType)
- [MInterval](https://github.com/Daimler/MOSIM_Core/wiki/02-MInterval)
- [MInterval3](https://github.com/Daimler/MOSIM_Core/wiki/03-MInterval3)
- [MTranslationConstraint](https://github.com/Daimler/MOSIM_Core/wiki/04-MTranslationConstraint)
- [MRotationConstraint](https://github.com/Daimler/MOSIM_Core/wiki/05-MRotationConstraint)
- [MGeometryConstraint](https://github.com/Daimler/MOSIM_Core/wiki/06-MGeometryConstraint)
- [MVelocityConstraint](https://github.com/Daimler/MOSIM_Core/wiki/07-MVelocityConstraint)
- [MAccelerationConstraint](https://github.com/Daimler/MOSIM_Core/wiki/08-MAccelerationConstraint)
- [MPathConstraint](https://github.com/Daimler/MOSIM_Core/wiki/09-MPathConstraint)
- [MJointConstraint](https://github.com/Daimler/MOSIM_Core/wiki/10-MJointConstraint)
- [MJointPathConstraint](https://github.com/Daimler/MOSIM_Core/wiki/11-MJointPathConstraint)
- [MPostureConstraint](https://github.com/Daimler/MOSIM_Core/wiki/12-MPostureConstraint)

# Launcher
The Launcher represents the entry point of the framework and starts all required components.

- [Overview](https://github.com/Daimler/MOSIM_Core/wiki/Launcher)


# CoSimulation
The so-called co-simulation is the component responsible for orchestrating multiple MMUs and handling respective instructions such as "pick-up object x" or "walk to".

- [Overview](https://github.com/Daimler/MOSIM_Core/wiki/CoSimulation)


# Basic MMUs
The MOSIM Core repository comprises a multitude of so-called basic MMUs that model humanoid motions.
In the following an overview of the MMUs and the corresponding documentation is provided:

- [CarryMMU](https://github.com/Daimler/MOSIM_Core/wiki/CarryMMU)
- [DefaultMMU](https://github.com/Daimler/MOSIM_Core/wiki/DefaultMMU)
- [MoveFingersMMU](https://github.com/Daimler/MOSIM_Core/wiki/MoveFingersMMU)
- [MoveMMU](https://github.com/Daimler/MOSIM_Core/wiki/MoveMMU)
- [ReachMMU](https://github.com/Daimler/MOSIM_Core/wiki/ReachMMUConcurrent)
- [ReleaseMMU](https://github.com/Daimler/MOSIM_Core/wiki/ReleaseMMU)
- [TurnObjectMMU](https://github.com/Daimler/MOSIM_Core/wiki/TurnObjectMMU)

- [UnityIdleMMU](https://github.com/Daimler/MOSIM_Core/wiki/UnityIdleMMU)
- [UnityLocomotionMMU](https://github.com/Daimler/MOSIM_Core/wiki/UnityLocomotionMMU)