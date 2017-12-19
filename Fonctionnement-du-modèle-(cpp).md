[Back to Home](https://github.com/LBRAI2219/working-with-models-team-vin-chaud/wiki)  
Without going in the make files, this is the organisation of OpenSimRoot. 

It is really important for those who are starting to play with this model to understand that structure well. 

- dossier: OpenSimRoot/src/
   - cli/
      - contient le fichier `OpenSimRoot.cpp` qui fait tourner tout le reste
      - interface utilisateur (message, warnings, etc)
   - engine/
      - contient les différents moteurs de simulation (simulabase, simulavariable, etc)
   - export/
      - crée les outputs (3D pour paraview, VTU)
   - import/
      - contient le xml reader 
   - math/
      - modules de calcul matriciel, interpolation,...
   - modules/
      - "mini modèles"
   - tools/
      - outils divers (temps)
