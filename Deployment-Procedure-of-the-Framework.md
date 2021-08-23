This document describes the deployment procedure. For easier deployment, a set of deploy.bat scripts are written. For this procedure, we assume that the meta-git repository was utilized from https://github.com/Daimler/MOSIM. In addition, we assume that Visual Studio and Unity was installed and is readily available on the system. We assume, that the folder name `Environment` should contain the deployed framework after deployment. 

# Adapters
## CSharp Adapter
In order to deploy the CSharp adapter, open the MMICSharp project in [`Core/Framework/LanguageSupport/cs`](https://github.com/Daimler/MOSIM_Core/tree/master/Framework/LanguageSupport/cs) in Visual Studio and deploy the solution. Copy the compiled files from `Core/Framework/LanguageSupport/cs/MMIAdapterCSharp/bin/Debug` to `Environment/Adapters/CSharpAdapter`.

## Unity Adapter
In order to deploy the Unity adapter, first open the MMIUnity solution in [`Core/Framework/EngineSupport/Unity`](https://github.com/Daimler/MOSIM_Core/tree/master/Framework/EngineSupport/Unity) in Visual Studio and deploy the solution. Copy the compiled binaries from `Core/Framework/EngineSupport/Unity/MMIAdapterUnity/bin/Debug` to [`Core/Framework/EngineSupport/Unity/MMIAdapterUnity/UnityProject/Assets/Plugins/`](https://github.com/Daimler/MOSIM_Core/tree/master/Framework/EngineSupport/Unity/MMIAdapterUnity/UnityProject/Assets/Plugins). Afterwards, open the Unity project at [`Core/Framework/EngineSupport/Unity/MMIAdapterUnity/UnityProject`](https://github.com/Daimler/MOSIM_Core/tree/master/Framework/EngineSupport/Unity/MMIAdapterUnity/UnityProject) with the correct Unity version. Build the Unity project as a game and copy the generated code from `Core/Framework/EngineSupport/Unity/MMIAdapterUnity/UnityProject/build` to `Environment/Adapters/UnityAdapter`

# Launcher
Open the Visual Studio solution MMILauncher in the folder [`Core/Launcher`](https://github.com/Daimler/MOSIM_Core/tree/master/Launcher). Deploy the solution and copy the generated files from `Core/Launcher/bin/Debug` to `Environment/Launcher`. 

