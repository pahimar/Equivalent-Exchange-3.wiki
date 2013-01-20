# This is Work in Progress and might not work yet!
Prerequisites: If you don't know what a JDK is and how to install it, you probably won't be able to follow this tutorial properly.

This is currently is NOT an official How-To.
You might also want to see [here] (https://github.com/pahimar/Equivalent-Exchange-3#compiling-equivalent-exchange-3), it's usually always more up-to-date.

## Setup MCP
1. Create an empty directory for EE3 development. This directory is referenced as `mcdev` from now on
2. Download the latest version of MCP from [here] (http://mcp.ocean-labs.de/index.php/MCP_Releases), e.g. `mcp726.zip`. Install MCP dependencies as listed on the website if necessary. Also install Ant [here] (http://ant.apache.org/bindownload.cgi).
3. Inside `mcdev`, create a directory named mcp and unzip the MCP .zip file into it.
4. To verify, check if a file named `CHANGELOG` exists inside the mcp directory.
5. Get a clean (unmodded!) copy of Minecraft. Currently EE3 runs on 1.4.7 but that might have changed.
6. Download the **latest** forge **source** for Minecraft 1.4.7 and unzip it into the `mcp` directory so that `mcp\forge\install.sh` exists. You need at least Forge 6.6.0.xxx, best way is to get it from [here] (http://files.minecraftforge.net/).
7. Execute `mcp\forge\install.sh` or `mcp\forge\install.cmd`, depending on your platform. On Linux you might have to `chmod +x install.sh` before you can execute it. On some system configurations you need to execute `install.sh` from within the forge directory whereas on others it doesn't matter. Just check the output for error messages to find out what you need to do.

## Setup EE3
1. Inside `mcdev`, create a directory named `source`. Clone EE3 into this directory.  Your EE3 directory structure should now look like `mcdev\source\Equivalent-Exchange-3`.
2. Create a file named `build.properties`, and open it up with any text editor.  Inside it, type the following (**NOTE**:  These are fully customizable, except for dir.development): `dir.development=../../` `dir.release=Releases` `release.minecraft.version=1.4.7` `release.mod.version=[version number goes here]`.
3. Inside `source\Equivalent-Exchange-3` execute `ant release` (using the command prompt on Windows). If you've done everything right, `BUILD SUCCESSFUL` is displayed.  **NOTE**:  This generally takes around 5-15 minutes, depending on your computer.
4. Go to `mcdev\Releases\1.4.7\[version number goes here]`, and copy the .jar file to your Minecraft mods directory.  Happy Minecrafting!