### DISCLAIMER
I don't guarantee anything. This program could make your computer explode or eat your dog.
It provides a GUI (Graphical User Interface) for the desktop version of robogen. See http://robogen.org/docs/usage-examples/#Desktop_version for more information.  

### FIRST TIME ONLY
1) Either clone/build or [download](https://drive.google.com/open?id=0B7qcoWQ5sRifblpON1h4ODJoQk0) this program (windows 64bit).
2) Extract it to a folder of your choice. Let's assume `C:/path/to/robogen-gui`
3) Download [robogen-windows](https://robogen.s3.amazonaws.com/robogen-windows.zip) from http://robogen.org/docs/get-started/
4) Extract it to a folder of your choice. Let's assume `C:/path/to/robogen-windows`

### GENERAL SETUP

We need to tell this program where it can find the robogen executables (evolver, server, file-viewer).

1) Open `C:/path/to/robogen-gui/config.json`
2) Fill in the run folder of the robogen-windows as follows:

```json
{
    "__comment:" : "Set the path to the robogen build folder on the next line",
    "build-path" : "C:/path/to/robogen-windows/run"
}
```
Use the forward slash / in the path, \ causes issues.

3) Launch `C:/path/to/robogen-gui/robogen-gui.exe`
4) You can probably cancel the firewall prompt. (have to check)

### NEW PROJECT
Everything is done with a project. By default this programs start with a new empty project. 
If you need a new one, go to `File->New Project`.

1) Go to `File->Save Project` or hit `ctrl+s`. 
2) Create then select an _**empty**_ folder of your choice

A new file called `project.json` is created in this folder. This file is maintained automaticaly, don't touch it. (Unless you know what you are doing).
Two new folders will be created here during evolutions,`tmp` and `runs`. 
- `tmp` contains the setup files for the simulation, evolution and robot that are given to robogen. Don't touch this one neither.
- `runs` contains all the results of evolutions, you can access all the files but **don't** delete/change them without using this interface.

(more details coming soon)

### OUR FIRST EVOLUTION
1) Create a new configuration with the <img src="https://github.com/eagle2com/robogen-gui/blob/master/images/plus.png" width="24"> button (you can delete them using the <img src="https://github.com/eagle2com/robogen-gui/blob/master/images/minus.png" width="24"> button) and then select it in the list on the left. (you can edit its name by double clicking)
2) Check out the **evolution** tab, it contains sane default values.
3) Check out the **simulation** tab, it contains sane default values as well.
4) Check out the **robot** tab, it contains a default robot configuration with only a root node. You can load a pre-existing robot file with the Load button (.txt or .json).( Brain definitions are not yet supported.)
5) Go to the **overview** tab (not needed to evolve)
6) Make sure you configuration is selected in the list on the left
7) Hit evolve
8) A new `run_xxxxxxx` entry should appear in the middle list view. The name corresponds to the current date__time (and a number).
9) Click on the run entry. (you can rename it by double clicking and delete with the delete key)
10) A list of best generations appear in the right-most list view. Click on any of them and hit Simulate. This runs the simulation using the selected best generation of the evolution and shows it in the robogen file-viewer. You can rotate the view with your mouse.
11) While a run entry is selected, you can hit analyze to plot the fitness max, average and std across all the generations
12) You can also hit the `WebGL` button and it will generate a `web/webGL.json` file in your project directory. You can drag&drop this file onto the [robogen online viewer](http://robogen.org/app/robogen-webgl-viewer/) to see your robot in action. Don't leave the `web` folder open or the next webgl generation will fail.

Hover over a configuration or a run entry to see its folder name.
You can also specify hand-written configuration files in the `Custom File` field and check the box. This is useful for example to use a robot configuration with a brain, since the interface does not support brains yet. The most common use is probably reusing the result of an evolution.

### SOME WEIRD THINGS
- Place the custom javascript scenario/fitness into the tmp folder and use a relative path. It does not work otherwise because of some weird quirks

### BUILDING
If you need this for another platform:
1) Clone the source ...