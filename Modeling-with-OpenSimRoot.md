
***
# Welcome to the working-with-models-team-vin-chaud wiki!
Here we're going to explain how to prepare your input files and run OpenSimRoot with it.

## Arborescence des fichiers .xml

`runBean.xml` 
- `simulationControlParameters.xml` 
    - simulation time
    - optimisation/vitesse du modèle
    - VTU, VTP? (outputs)
    - time interval?
- `templates/plantTemplateFullModel.xml` 
    - Appel de templates (simulabase)
         - plant 
         - shoot
         - hypocotyl
         - sibling roots
         - data points
    - Simulation de l'architecture (direction de croissance, racines latérales), rassemble les différents modèles?
- `templates/plantTemplate.IncludeGeometry.xml`
   - plant
       - applique une fonction et sort une variable avec son unité (ex: root length)??
   - shoot
       - rien
   - hypocotyl
       - plusieurs fonctions appliquées 
   - sibling roots
       - plusieurs fonctions appliquées (les mêmes que pour "hypocotyl")
   - datapoints
- `templates/plantTemplate.IncludeDryweight.xml`
- `templates/plantTemplate.IncludeNitrateBC.xml`
- `templates/plantTemplate.IncludePotassium3D.xml`
- `templates/plantTemplate.IncludeRootHairs.xml`
- `templates/plantTemplate.IncludeNitrateBasic.xml`
- `templates/plantTemplate.IncludeWaterModule.xml`
- `templates/plantTemplate.IncludeNitrate3D.xml`
   - Mouvements de nitrates dans le sol
- `templates/plantTemplate.IncludePotassium3D.xml`
- `templates/configurationCarbon.xml`
* templates/plantTemplate.IncludeRootLengthProfile.xml
* templates/plantTemplate.IncludeAerenchyma.xml
* templates/plantTemplate.IncludeStress.xml
* environments/Rocksprings/Rocksprings-bean.xml
* environments/pots/pot.xml
* plantParameters/Bean/Carioca/carioca.xml 
