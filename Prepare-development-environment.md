1. Download Orion Framework source codes from here 
2. Open IIS Management console:
  1. Create application pool named orion as .NET framework 4.0, Integrated
  2. Create site orion with:
    - application pool set to already create orion application pool
    - set physical path to ($OrionRootDir)\implementation\main
    - set Port to 8080
  3. For orion site create virtual directories:
    - OrionLibraries with physical path: ($OrionRootDir)\implementation\libraries
    - OrionModules with physical path: ($OrionRootDir)\implementation\modules
3. Open application in Visual Studio 2013
  1. Open SQL Script Solution -> SQL Scripts -> Orion.SQL -> InitAll.sql
  2. Turn on SQLCMD mode ON
  3. Connect to your Microsoft SQL Server and run script
  4. Start Windows services configuration and start Distributed Transaction Coordinator. Also set its start as automatic
  5. Build application and start project Orion.Web
4. An Installation screen will be shown, click Install and installation result should show successful installation
5. Click Back to default page to show Orion Framework home screen
6. You can login with credentials login: admin, passoword: admin