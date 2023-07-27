# Building for Visual Studio 2022

## Project Files
The current project uses [premake](https://github.com/premake/premake-core) for building the project. Contained within the Premake folder of the project is a bat file for generating the project.

Being by downloading the premake.exe from [this link](https://github.com/premake/premake-core/releases). This can either be placed locally, in the Premake folder, or placed in a global directory (Program Files?) and added to the Path environment variable.

Run the .bat file labeled "VS2022.bat". This will call the premake executable and direct it to the premake file.


## Library Files
The project is currently configured to operate as a static library. When compiled the project will generate a .lib file.
