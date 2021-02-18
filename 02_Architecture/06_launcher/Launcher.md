# Launcher

The launcher is the central component responsible for managing and starting the overall MMI framework.
The launcher is available, both as GUI as well as console build. Whereas the GUI is only compatible with Windows since using WPF, the console based version should be running on all OS.

Repository-wise the MMILauncher is split up in three projects:

*  MMILauncher.Core
*  MMILauncher.Console
*  MMILauncher

The MMILauncher.Core project contains all basic classes and source code which is required for handling the execution of processes, as well as the registration of adapters, services and MMUs.
The MMILauncher.Console comprises a specific application using the console.
The MMILauncher project provides a GUI (see image) based on WPF.
Please note, the overall Launcher code is currently realized in C#.

![launcherGUI](uploads/36357cb7127106555b6db7abded1b0b4/launcherGUI.PNG)


## Launcher Functionality:


*  MMILauncher hosts MMIRegisterService which is the central register for all components in the framework (e.g. services, adapters).
*  MMILauncher optionally starts the processes of the services and adapters if being located in the correct folder structure (Adapters, Services, MMUs)
*  The Launcher parameterization and startup is based on a settings.json file



## Workflow:

MMI Launcher hosts the MMIRegisterServerice

MMU Launcher scans the filesystem and optionally starts Adapters/Services based on the MExecutableDescription

MMI Launcher starts the processes using the following command line arguments:

`-a Address:Port -r registerAddress:registerPort -m mmuPath`

The ports for starting the respective applications is incremented for each process. The range of allowed port numbers is specified in the settins.json file.


Below a sequence diagram of the workflow is illustrated:

```mermaid
sequenceDiagram
	Launcher->>+FileSystem: Load configuration file
	Launcher->>+Launcher: Start MMIRegisterService
	Launcher->>+FileSystem: Scan filesystem for executables with description
	Launcher->>+Executable (A/S): Start Executable based on MExecutableDescription using the parameters -a -r -m
	AdapterInstance->>+Launcher: Register at MMIRegisterService
	ServiceInstance->>+Launcher: Register at MMIRegisterService
	AdapterInstance->>+Launcher: UnRegister at MMIRegisterService
	ServiceInstance->>+Launcher: UnRegister at MMIRegisterService

```




