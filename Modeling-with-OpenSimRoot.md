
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
         - sibling roots (racines secondaires?)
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
       - même fonctions appliquées (sauf une partie)
- `templates/plantTemplate.IncludeDryweight.xml`
   - plant
       - dry weight of plant, shoot, roots
       - carbontoDryWeight ratio
   - shoot
       - leafs -> surface, surface index, dry weigth
       - stem dry weight
       - surface per plant
   - hypocotyl
       - autres chemins (growth point)
       - root segment dry weigth
       - dry weigth of: root, root system
   - sibling roots
       - autre chemin (growth point)
       - même fonctions qu'hypocotyl
   - datapoints
       - root segment dry weigth
- `templates/plantTemplate.IncludeNitrateBasic.xml`
   - plant
   - shoot
   - hypocotyl
   - sibling roots
   - datapoints
- `templates/plantTemplate.IncludeNitrateBC.xml`
   - path = plant template
      - plant
      - shoot
      - hypocotyl
      - sibling roots
      - datapoints
- `templates/plantTemplate.IncludeNitrate3D.xml`
   - path = soil
       - caractérise les nitrates dans le sol
   - path = plant
       - sum of nutrients uptakes
   - path = plant template
      - plant
      - shoot
      - hypocotyl
      - sibling roots
      - datapoints
- `templates/plantTemplate.IncludeRootHairs.xml`
- `templates/plantTemplate.IncludeWaterModule.xml`
- `templates/plantTemplate.IncludeRootLengthProfile.xml`
- `templates/plantTemplate.IncludeStress.xml`
- `environments/Rocksprings/Rocksprings-bean.xml`
- `environments/pots/pot.xml`
- `plantParameters/Bean/Carioca/carioca.xml` 
