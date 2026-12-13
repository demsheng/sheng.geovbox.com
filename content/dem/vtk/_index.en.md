---
date: 2020-10-06
title: Building VTK on Windows 10 with Qt 5 and VTK 8
weight: 3
---

Reference: https://blog.csdn.net/annjeff/article/details/88597051

1. Plan the directories
    Before building, plan where the generated files go; a clear directory layout is a good habit. Create a VTK folder as VTK's home, and four folders inside it: VTK-8.2.0-src (extract the source here); VTK-8.2.0-build (binaries generated during the build); VTK-8.2.0-Install-VS2017-x64-Release (lib and include files of the Release build); VTK-8.2.0-Install-VS2017-x64-Debug (lib and include files of the Debug build). The VTK website also provides VTK-8.2.0-Data, which is only needed to run the VTK examples.

2. Configure VTK with CMake
    1. Open cmake-gui and set the source path and the binary path (VTK-8.2.0-src and VTK-8.2.0-build). Click Configure.
    2. Choose Visual Studio 15 2017 Win64 (64-bit VS 2017) and click Finish.
    3. After the first Configure the window turns red and some options must be set. Optionally check BUILD_EXAMPLES to build VTK's examples (this adds build time). Make sure BUILD_SHARED_LIBS is checked (it is by default in VTK 8.2.0); it builds shared libraries (DLLs).
    4. This step matters: CMAKE_INSTALL_PREFIX is where the VTK libraries are installed. Set it to VTK-8.2.0-Install-VS2017-x64-Debug. The plan is to build Release first, then move all files to VTK-8.2.0-Install-VS2017-x64-Release, and then build Debug, which lands in the Debug folder. This is because CMAKE_INSTALL_PREFIX cannot be changed afterwards.
    5. Since we use Qt, check VTK_Group_Qt.
    6. By convention Debug libraries carry a "d" suffix, e.g. opencv_world400.lib (Release) vs. opencv_world400d.lib (Debug). Set CMAKE_DEBUG_POSTFIX to d so Debug libraries get the suffix.
    7. If you downloaded VTK-8.2.0-Data, set VTK_DATA_STORE to its path (optional). Click Configure again.
    8. There are still red entries asking for the Qt 5 location, usually Qt_DIR/5.12.0/msvc2017_64/lib/cmake/Qt*; fill them in by name.
    9. Make sure VTK_QT_VERSION is 5, then click Configure again.
    10. After "Configuring done" the entries are white, meaning no errors. If anything is still red, go back and check the steps above, and Configure until everything is white. Then click Generate.
    11. After "Generating done" the CMake stage is complete.

3. Build and install VTK with Visual Studio
    1. Open VTK.sln in the VTK-8.2.0-build folder with Visual Studio 2017. If you use the Visual Assist X plugin, disable it temporarily as it slows things down. The project is very large and loads slowly.
    2. Wait until VS shows "Ready" at the bottom left.
    3. Choose Build --> Batch Build.
    4. Check ALL_BUILD Release x64 and click Build. This takes a long time, about half an hour on a typical PC.
    5. Wait for the build to finish.
    6. Uncheck ALL_BUILD Release and check INSTALL Release, then build. This installs the Release libraries and is quick.
    7. The Release libraries are now in VTK-8.2.0-Install-VS2017-x64-Debug (the folder chosen in CMake). Move them to VTK-8.2.0-Install-VS2017-x64-Release.
    8. The VTK library folder contains

        ```
        bin
        include
        lib
        share
        ```
    9. Release libraries have no "d" suffix. These are the files used for VTK development.
    10. For the Debug libraries, uncheck INSTALL Release in Build --> Batch Build, check both ALL_BUILD Debug x64 and INSTALL Debug, and build. The libraries are generated in VTK-8.2.0-Install-VS2017-x64-Debug.
    11. Debug libraries carry the "d" suffix.

4. Post-install setup
Both Release and Debug libraries are built. Now prepare to use them in Qt Creator.
    1. Put QVTKWidgetPlugin from the Release build into Qt Designer.
Copy D:\VTK\VTK-8.2.0\VTK-8.2.0-Install-VS2017-x64-Release\plugins\designer\QVTKWidgetPlugin.dll to D:\Qt\5.12.0\msvc2017_64\plugins\designer\. Qt Designer (msvc2017_64) then shows the QVTK widget, which can be dragged into a UI.
    2. Add VTK to the environment variables.
Control Panel --> System and Security --> System --> Advanced system settings --> Environment Variables: create a variable VTK_DIR whose value is the folder containing VTKConfig.cmake, so that VTK programs can be built with CMake.

5. Further reading
For learning VTK, the official "VTK User's Guide" (PDF on the VTK website) is recommended.
