[Back to Home](https://github.com/LBRAI2219/working-with-models-team-vin-chaud/wiki)  
Without going in the make files, this is the organisation of OpenSimRoot. 

It is really important for those who are starting to play with this model to understand that structure well. 

- dossier: OpenSimRoot/src/
   - cli/
      - contains the `OpenSimRoot.cpp`file that runs the rest.
      - user interface (message, warnings, etc)
   - engine/
      - contains the various motors of the simulation(simulabase, simulavariable, etc)
   - export/
      - creates the outputs (3D for paraview, VTU)
   - import/
      - this is where the xml reader is. We suggest you do not modify this one.  
   - math/
      - modules for matrix calculus, interpolations,...
   - modules/
      - "mini models"
   - tools/
      - various tools, mostly for the time.
