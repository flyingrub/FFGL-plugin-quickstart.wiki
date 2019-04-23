# Create your first plugin from scratch
## Create a new Visual Studio project
You remember that `FFGL Plugin.sln` corresponds to the solution containing all of the example project. Each project is represented as a `.vcxproj` file. The simplest way to start a new project is the following : 

1. Duplicate one of the existing `.vcxproj` file for example `Add.vcxproj`
2. Rename the new one to `YourPluginName.vcxproj`.
3. Open `YourPluginName.vcxproj` 
4. Delete the line that looks like this : `<ProjectGuid>{FC65EF1A-9029-40B9-B703-F1A8F563D458}</ProjectGuid>`
5. Replace `Add` by `YourPluginName` in those lines : 
```
    <ClCompile Include="src\examples\Add.cpp" />
    <ClInclude Include="src\examples\Add.h" />
```
5. Create two files named `YourPluginName.cpp` and `YourPluginName.h` in `src/examples` that will hold your plugin's code.

## Add your project to the solution
1. Open the `FFGL Plugin.sln` file
2. Right click on `Solution 'FFGL Plugin` in the solution explorer
3. Click on Add then Existing Project
4. Select the `YourPluginName.vcxproj`

