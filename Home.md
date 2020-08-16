# How to build wdk-devcon

* Download and install [Visual Studio Community](https://visualstudio.microsoft.com/downloads/) and select the **Desktop Development with C++** workflow from the installer.
* Furthermore select and install the latest **Windows SDK** within the Visual Studio Installer from the section **Individual Components** and search also for the latest **MSVC Libraries with Spectre Mitigations** since the Windows WDK depends on it.
* Download and install the [Windows Driver Kit](https://docs.microsoft.com/en-us/windows-hardware/drivers/download-the-wdk) and let it install the Visual Studio plugin.
* Import the project in Visual Studio and build it for the desired architecture and variant.
