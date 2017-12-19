
[Back to Home](https://github.com/LBRAI2219/working-with-models-team-vin-chaud/wiki)  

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
   - path = template
      - plant
      - shoot
      - hypocotyl
          - simulalink: prend une même valeur pour toutes les uptakes? -> pas cohérent avec 3D
      - sibling roots
          - même chose que hypocotyl
      - datapoints
- `templates/plantTemplate.IncludeNitrateBC.xml`
   - path = template
      - plant
      - shoot
      - hypocotyl
           - précise les uptakes en fonction des endroits
      - sibling roots
          - même chose que hypocotyl
      - datapoints
- `templates/plantTemplate.IncludeNitrate3D.xml`
   - path = soil
       - caractérise les nitrates dans le sol
   - path = plant
       - sum of nutrients uptakes
   - path = template
      - plant
      - shoot
      - hypocotyl
          - fusionne basic et bc (simulalink + uptakes)
      - sibling roots
      - datapoints
- `templates/plantTemplate.IncludeRootHairs.xml`
- `templates/plantTemplate.IncludeWaterModule.xml`
   - sol: model SWMS
   - plants
       - différentes fonctions sur l'eau
   - shoot
       - transpiration
   - hypocotyl
   - datapoints : utilise SWMS (backward euler) pour calculer le volume d'eau à la surface des racines
- `templates/plantTemplate.IncludeStress.xml`
   - active la fonction stress factor et l'applique à différents niveaux (photosynthèse, croissance, respiration,...)
- `environments/Rocksprings/Rocksprings-bean.xml`

- `environments/pots/pot.xml`

- `plantParameters/Bean/Carioca/carioca.xml` 
   - Here are the parameters of the plant so if you want to simulate another plant, you should begin here

***
[Back to Home](https://github.com/LBRAI2219/working-with-models-team-vin-chaud/wiki)  