## Making Images

The power of Paraview lies in its ability to customize its
visualizations. Both methods of visualization - use of the gui and use
of python scripts - have an immense amount of options. The fact that
paraview visualization can be scripted into python code makes it very
good for cookie-cutter video-making scripts, or doing things that seem
impossible with the gui's options. I suggest using the gui if you only
want to make one frame, or if you don't have many options you would like
to change in your movie. Otherwise, it is much more efficient to use the
developed scripts, or modify one of them to suit your data.

## Using the Gui

In order to access the gui, simply execute the "paraview" script from
inside the paraview binary. As mentioned previously, the gui is useful
if you only want to do a simple visualization or visualization task. The
gui is also very helpful in testing out certain visualization techniques
and strategies, as the gui can export the current visualization setup as
a python script. Most aspects of the gui are very intuitive. Several
topics are also covered in the "Tips and Tricks" page linked below.

## Using Scripts

In order to use scripts in paraview, you must be able to access pvpython
and/or pvbatch, both of which are located in the paraview binary folder.
In order to get a basic idea of how Paraview Python scripting works,
please look some of .py files in
spec/Support/Visualization/ParaviewPythonScripting and its
subdirecotries. Most of the scripts are thoroughly-commented and easily
adaptable to whatever kind of data you wish to visualize
(ParaviewPythonScripting.py was created for black hole binaries and
VolumeImage.py was created for neutron star-black hole data). In
addition, an outline of some aspects of Paraview scripting is linked
below.

Scripting can sometimes be a difficult process, depending on what it is
you want to do with your data. Although nearly anything imaginable is
possible in paraview, that does not mean it will be easy. Thus, try to
stick to simple variations of the referenced scripts if you hope to
finish your visualization process quickly. Otherwise, I suggest testing
ideas out in the gui and then going to File -\> Save State, and save the
state as a .py file. This will create a very bloated version of a python
script that will visualize your data in the exact same way as displayed
in the gui when saved. If you are having significant trouble after doing
this, please contact the Cornell undergraduate visualizers: Robert
McGehee (rsm247@cornell.edu) or Alexandre Streicher (aas276@cornell.edu)
