1. Download Orion Framework source codes from here 
2. Open IIS Management console:
  1. Create application pool named orion as .NET framework 4.0, Integrated
  2. Create site orion with:
    - application pool set to already create orion application pool
    - set physical path to ($OrionRootDir)\implementation\main
    - set Port to 8080
  3. For site orion create virtual directory:
    - OrionLibraries with physical path: ($OrionRootDir)\implementation\libraries
    - OrionModules with physical path: ($OrionRootDir)\implementation\modules

9. Open application in Visual Studio 2013