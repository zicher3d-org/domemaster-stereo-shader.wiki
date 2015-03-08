# Introduction #

The Dome Diagnostics tool provides a markdown formatted report log that analyses your current Maya session information using a MEL script. It is a powerful tool that can help troubleshoot configuration issues with hardware, networking, mapped network drives, environment variables, Maya scene files, Maya plugins, and 3rd party renderers.

![Diagnostics Log in Stackedit](http://www.andrewhazelden.com/projects/domemaster3D/wiki/diagnostics/diagnostics-stackedit.png)


# Launching the Diagnostics Tool #

After you run the Dome Diagnostics tool a log is saved to your desktop. If you have notepad++ installed on your system, the log file will be opened in a new notepad++ window.


## Domemaster3D Shelf Item ##

The Dome Diagnostics tool can be launched from the Domemaster3D shelf by clicking on the `Diag` shelf icon.

![Dome Diag Shelf Tool](http://www.andrewhazelden.com/projects/domemaster3D/wiki/diagnostics/diagnostics-shelf-item.png) 

## Domemaster3D Menu Item ##

If you switch to the Rendering menu set, you can open the Domemaster3D menu and select the `Create Diagnostics Report` menu item.

![Diagnostics Menu Item](http://www.andrewhazelden.com/projects/domemaster3D/wiki/diagnostics/diagnostics-menu-item.png)

## Launching domeDiagnostics.mel in MayaBatch ##

![Maya Batch Windows Command Prompt](http://www.andrewhazelden.com/projects/domemaster3D/wiki/diagnostics/maya-batch-command-prompt-windows.png)

It is possible to launch the diagnostics tool from the command line using the terminal / command prompt window. This can be handy if you are using SSH or screen sharing to investigate render node issues. 

### Windows Diagnostics ###

Here is an example using Maya Batch with the domeDiagnostics() MEL function on Windows:

    mayabatch -script "C:\Program Files\Domemaster3D\maya\common\scripts\domeDiagnostics.mel" -command "domeDiagnostics();"

### Mac Diagnostics ###

Here is an example using Maya Batch with the domeDiagnostics() MEL function on Mac OS X. The Mac example assumes you are using the Autodesk Maya provided terminal file "Maya Terminal.term", or you have added the mayabatch program folder to your system path variable using your ~/.bash_profile document.

    mayabatch -script "/Applications/Domemaster3D/maya/common/scripts/domeDiagnostics.mel" -command "domeDiagnostics();"

### Linux Diagnostics ###

Here is an example using Maya Batch with the domeDiagnostics() MEL function on Linux. For the example it is expected that the mayabatch program folder is in your system path variable.

    mayabatch -script "/opt/Domemaster3D/maya/common/scripts/domeDiagnostics.mel" -command "domeDiagnostics();"


# Diagnostics Report #

The DomeDiagnostics function creates a dynamically generated report using Maya and MEL scripting with the following Maya specific outputs:

- Computer Name  
- User Account  
- Hardware
	- Processor Type
	- Number of Processors & Speed
	- Physical Memory
	- Free System Memory  
- Networking
	- Network Adapters
	- IP addresses
	- MAC Addresses
- Hard Disks
- Graphics
	- Graphics Card Model
	- Free GPU Memory
	- Open GL version
- Active Processes
- Maya Details
	- Maya Version + Platform
	- Maya Install Location
	- Maya UI Language Format
	- Maya Locale (Codeset) Format
	- `MAYA_LICENSE`
	- `MAYA_LICENSE_METHOD`
	- `MAYA_ALT_EN`
	- Rendering Software Available  
	- Active Renderer
	- Current Maya Scene
	- Recent Scenes 
	- Current Workspace
	- Recent Workspaces
	- Renderable Cameras
	- Maya Home Folder Path
	- Maya Render Log File Path
	- `Maya.env` File Path
	- `Maya.env` File Contents
	- `MAYA_MODULE_PATH`
	- `MAYA_SHELF_PATH`
	- `MAYA_SCRIPT_PATH`
	- `SHARED_MAYA_DIR`
	- `PYTHONPATH`
	- `MAYA_PRESET_PATH`
	- `XBMLANGPATH`
	- `MAYA_PLUG_IN_PATH` 
	- Loaded Maya Plugins
	- Image Formats  
- Domemaster3D Environment Variables
	- `DOMEMASTER3D_MAYA_DIR`
	- `DOMEMASTER3D_MAYA_TARGET`  
- OS Environment Variables
	- PATH
	- TEMP
	- USERPROFILE PATH  
- Mental Ray Environment Variables
	- `MI_CUSTOM_SHADER_PATH`
	- `MI_LIBRARY_PATH`
	- `MENTALRAY_LOCATION`
	- `MENTALRAY_BIN_LOCATION`
	- `MENTALRAY_SHADERS_LOCATION`
	- `MENTALRAY_INCLUDE_LOCATION`
	- `MI_MAYA_SOCKETS`
	- `MAYA_EXR_LONGNAME`
	- Mental Ray Include Directory Contents
	- Mental Ray Shader Directory Contents  
- Arnold Environment Variables
	- `solidangle_LICENSE`
	- `ARNOLD_PLUGIN_PATH`
	- `MTOA_EXTENSIONS_PATH`  
- PlayblastVR Variables and OptionVars
	- `PlayblastVR Panorama Format`
	- `Show Batch Sequence viewer`
	- `PlayblastVR Module Path`
- Maxwell Environment Variables
	- `MAXWELL3_ROOT`
	- `MAXWELL3_LICENSE_SERVER`
	- `MAXWELL3_MATERIALS_DATABASE`  
- Vray Environment Variables
	- `VRAY_PLUGINS_x64`
	- `VRAY_AUTH_CLIENT_FILE_PATH`
	- `VRAY_FOR_MAYA2010_MAIN_x64`
	- `VRAY_FOR_MAYA2010_PLUGINS_x64`
	- `VRAY_TOOLS_MAYA2010_x64`
	- `VRAY_FOR_MAYA2011_MAIN_x64`
	- `VRAY_FOR_MAYA2011_PLUGINS_x64`
	- `VRAY_TOOLS_MAYA2011_x64`
	- `VRAY_FOR_MAYA2012_MAIN_x64`
	- `VRAY_FOR_MAYA2012_PLUGINS_x64`
	- `VRAY_TOOLS_MAYA2012_x64`
	- `VRAY_FOR_MAYA2013_MAIN_x64`
	- `VRAY_FOR_MAYA2013_PLUGINS_x64`
	- `VRAY_TOOLS_MAYA2013_x64`
	- `VRAY_FOR_MAYA2014_MAIN_x64`
	- `VRAY_FOR_MAYA2014_PLUGINS_x64`
	- `VRAY_TOOLS_MAYA2014_x64`
	- `VRAY_FOR_MAYA2015_MAIN_x64`
	- `VRAY_FOR_MAYA2015_PLUGINS_x64`
	- `VRAY_TOOLS_MAYA2015_x64`
	- `VRAY_FOR_MAYA2016_MAIN_x64`
	- `VRAY_FOR_MAYA2016_PLUGINS_x64`
	- `VRAY_TOOLS_MAYA2016_x64`
- Fabric Engine Environment Variables
	- `FABRIC_CAPI_DIR`
	- `FABRIC_DIR`
	- `FABRIC_DOCUMENTATION_DIR`
	- `FABRIC_EDK_DIR`
	- `FABRIC_PYTHON_MODULE_DIR`
	- `FABRIC_TOOLS_DIR`
	- `FABRIC_EXTS_PATH`
	- `FABRIC_SPLICE_UNGUARDED`
	- `FABRIC_CUDA_LOG` 

# Viewing the Markdown Formatted Log #

The diagnostics report is saved automatically to the system's desktop folder with the following naming convention:  
`Domemaster3D_Report_<Computer Name>_<User Account Name>.md`  

Using the above naming template, running the analysis report on a computer with the name "HP" and a user account of "hazelden" will create a diagnostics file named:  
`Domemaster3D_Report_HP_hazelden.md`  

The diagnostics output is formatted in plain text format using the "markdown" syntax and can be opened in [Markdown Pad](http://www.markdownpad.com/) / [StackEdit](https://stackedit.io/) /  [Notepad++](http://www.notepad-plus-plus.org/) / [TextWrangler](http://www.barebones.com/products/textwrangler/)  / [BBedit](http://www.barebones.com/products/bbedit/) or any other plain text editor. My personal favorite "visual" markdown document editors are **StackEdit** and **Markdown Pad** and they both are available as free to use programs.

## StackEdit ##
![Diagnostics Log in Stackedit](http://www.andrewhazelden.com/projects/domemaster3D/wiki/diagnostics/diagnostics-stackedit.png)

## Markdown Pad ##
![Diagnostics Log in Markdown Pad](http://www.andrewhazelden.com/projects/domemaster3D/wiki/diagnostics/diagnostics-markdown-pad.png)

## Notepad++ ##
![Diagnostics Log in Notepad++](http://www.andrewhazelden.com/projects/domemaster3D/wiki/diagnostics/diagnostics-notepad++.png)

