[Back to Home](https://github.com/LBRAI2219/working-with-models-team-vin-chaud/wiki)  
# Installation
No installation is needed, you just need the executables which are in the [code](https://github.com/LBRAI2219/working-with-models-team-vin-chaud/tree/master/code/OpenSimRoot) directory.
You can also download it from their [website](https://rootmodels.gitlab.io/OpenSimRoot/).

# First Simulation
- on windows:  
Launch the OpenSimRoot.exe and then specify an input file (runBean.xml, runMaize.xml, runStraightRoot.xml)
- on Linux:  
Open the terminal and write `./pathToDownload/OpenSimRoot_Linux_x64 -f ./pathToUnzippedArchive/InputFiles/`
`runBean.xml`

# Outputs 
Your simulation has created several outputs:
- tabled output that you can open with a text editor or excel  
To have a better view on it, we recomand the use of 'R' to plot the results you want to analyse.
- visualisationRoots.pvd that you can open in paraview
- some VTU files which are used by paraview

# Paraview
[Download](http://www.paraview.org/download/)
- Launch paraview
- Click on "open file"
- Select a .pvd file (the vtu files have to be in the same folder)
- Your file appears in the pipeline browser, click on the eye on the left
- Click on play and watch the result

Be aware that you will not see much with paraview. You will have a nice image, but nothing more and no comparison possible between various simulations. At this stage, our soil image from simulations do not show anything relevant either.
***
[Back to Home](https://github.com/LBRAI2219/working-with-models-team-vin-chaud/wiki)  
