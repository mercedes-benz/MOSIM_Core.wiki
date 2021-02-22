# Installing the Pre-Compiled Framework

The core framework consists of the so-called launcher which starts all further components, Adapters and MMUs.
The easiest way to run the system, is to use a predefined release package comprising a working environment. If you prefer to build the individual components manually, please consider the respective tutorial on [how to build the framework](./CompileFramework). The MOSIM framework is currently only tested on Windows 10. 

In order to install the precompiled framework, please download the [MMIEnvironment](https://assar.his.se/nextcloud/index.php/s/DA9DwDjEjH9WPZw) and extract the contents to a new folder (e.g. Environment). Inside the released framework, you will find the following structure:
- Environment/Launcher - contains the launcher
- Environment/Adapters - contains the C# and Unity Adapter
- Environment/MMUs - contains several basic MMUs from our open-source release
- Environment/Services - contains several serves (partially from our open-source release

To start the framework, please execute the Launcher. Upon first execution, it will ask for the location of the environment. Please provide the path to your environment folder (the folder containing adapters, mmus and services). Afterwards, the launcher will find and start all components automatically. During this process, several notifications from your firewall will appear and will require elevated rights to register the components with the firewall. This step is required for the different components to communicate. Afterwards, the MMILauncher should be started and display several Adapters, MMUs and Services, similar to the image below. 

![image](uploads/3ccd910c43e8fc8f76184f4f0f4ae2cc/image.png)

For more information on the launcher, please consider the [Launcher documentation](../02_Architecture/06_launcher/Launcher).

<!-- In general, for each programming language the MMIStandard artificat is generated.
This artifact comprises the auto-generated code by Thrift. 
Moreover, the so called MMI[CSharp,CPP,Python,..] represents a further core library, providing functions on top of the MMIStandard artifact.
Finally, depending on the programming languages, adapters are built on top of these programming languages.
For utilizing and setting up the actual simulation in a target engine, the Framework/EngineSupport projects can be used.
In particular, Framework/EngineSupport/MMIUnity.TargetEngine provides a comprehensive library for using the MMI framework inside the Unity Engine.
Please be aware that the actual Unity.dll is not part of this repository and must be manually included. -->