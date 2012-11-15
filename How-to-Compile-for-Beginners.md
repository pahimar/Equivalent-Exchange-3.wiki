# This is Work in Progress and might not work yet!

## Setup MCP

Prerequisites: If you don't know what a JDK is and how to install it, you probably won't be able to follow this tutorial properly.

This has only been tested on Linux and currently is NOT an official How To.

1. Create an empty directory for EE3 development. This directory is referenced as _mcdev_ from now on
2. Download the latest version of MCP from http://mcp.ocean-labs.de/index.php/MCP_Releases , e.g. mcp719.zip. Install MCP dependencies as listed on the website if neccessary. Also install ant.
3. Inside mcdev, create a directory named mcp and unzip the MCP ZIP file into it
4. To verify, check if a file name CHANGELOG exists inside the mcp directory.
5. Get a clean (unmodded!) copy of minecraft. Currently EE3 runs on 1.4.2 but that might have changed.
6. From your .minecraft directory, copy the _bin_ and the resources directory to the jars directory inside the mcp directory. 
7. Get a clean (unmodded!) copy of minecraft_server.jar and also place it into the jars directory inside mcp
8. Download the **latest** forge **source** for Minecraft 1.4.2 and unzip it into the mcp directory so that mcp/forge/install.sh exists. You need at least Forge 6.0.1, best way is to get it from here: http://files.minecraftforge.net/  NOTE:  6.0.1.355 was the last version to support 1.4.2, do not get anything later than that for 1.4.2 versions of EE3!
9. Execute mcp/forge/install.sh or mcp/forge/install.cmd, depending on your platform. On Linux you might have to chmod +x install.sh before you can execute it. On some system configurations you need to execute install.sh from within the forge directory whereas on others it doesn't matter. Just check the output for error messages to find out what you need to do.

## Setup EE3

1. Inside the mcdev directory, create a directory named _source_. Clone EE3 into this directory.
2. Inside sources/Equivalent-Exchange-3 execute **ant build -Ddir.development=../../** . If you've done everything right, _BUILD SUCCESSFUL_ is displayed.
3. Execute **ant recompile -Ddir.development=../../**
4. Execute **ant reobfuscate -Ddir.development=../../**
5. If you've done everything right AND the source code currently compiles, you can execute startclient.sh or startclient.bat inside the mcp directory now to start Minecraft with EE3.