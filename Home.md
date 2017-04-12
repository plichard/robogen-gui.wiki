### FIRST TIME ONLY
1) Either clone or download 
2) Download [robogen-windows](https://robogen.s3.amazonaws.com/robogen-windows.zip) from http://robogen.org/docs/get-started/
3) Extract it to a folder of your choice. Let's assume it is `C:/path/to/robogen-windows`


### GENERAL SETUP

We need to tell this program where it can find the robogen executables (evolver, server, file-viewer).

1) Open the `config.json` file located in the same directory as this executable
2) Fill in the run folder of the robogen-windows as follows:

```json
{
    "__comment:" : "Set the path to the robogen build folder on the next line",
    "build-path" : "C:/path/to/robogen-windows/run"
}
```

3) Re-open this program

The specified folder should always be used as default
If you don't set it in this config file, you need to specify on a per-project basis in file->settings

### NEW PROJECT
Everything is done with a project. By default this programs opens with a new empty project. To re-create a new empty one, go to file->new project.

1) Go to File->Save Project or hit ctrl+s. 
2) Select an empty folder

A new file called project.json is created in this folder. This file is maintained automaticaly, don't touch it. (Unless you know what you are doing)
Two new folders will be created here during evolutions.,"tmp" and "runs". 
- "tmp" contains the setup files for the simulation, evolution and robot that are given to robogen. Don't touch this one neither.
- "runs" contains all the results of evolutions, you can access all the files but don't delete/change them without using this interface.

(will be more detailed)

### OUR FIRST EVOLUTION
1) Create a new configuration with the green + button  (you can delete them using the red - button)  and the select it in the list on the left. (you can edit its name by double clicking)
2) Check out the "evolution" tab, it contains sane default values.
3) Check out the "simulation" tab, it contains sane default values as well.
4) Check out the "robot" tab, it contains a default robot configuration with only a root node. You can load a pre-existing robot file with the Load button (.txt or .json).( Brain definitions are not yet supported.)
5) Go to the "overview" tab (you don't need to)
6) Make sure you configuration is selected in the list on the left
7) Hit evolve
8) A new "run_xxxxxxx" entry should appear in the middle list view. The name corresponds to the current date__time (and a number).
9) Click on the run entry. (you can rename it by double clicking)
10) A list of best generations appear in the right-most list view. Click on any of them and hit Simulate. This runs the simulation using the selected best generation of the evolution and shows it in the robogen file-viewer. You can rotate the view with your mouse (WebGL rendering coming soon).
11) While a run entry is selected, you can hit analyze to plot the fitness max, average and std across all the generations