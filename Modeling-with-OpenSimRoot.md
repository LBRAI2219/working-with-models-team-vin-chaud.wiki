
[Back to Home](https://github.com/LBRAI2219/working-with-models-team-vin-chaud/wiki)  

##The tree structure of the xml files

`runBean.xml` 
- `simulationControlParameters.xml` 
    - simulation time
    - optimisation/vitesse du modèle
    - VTU, VTP (outputs)
    - time interval


- `templates/plantTemplateFullModel.xml` 
    - Call the templates (simulabase)
         - plant 
         - shoot
         - hypocotyl
         - sibling roots 
         - data points
    - Simulation of the architecture (growth direction, branching roots),gathers the models
- `templates/plantTemplate.IncludeGeometry.xml`
   - plant
       - applies a function and generates a variable with its units
   - shoot
   - hypocotyl
       - various functions 
   - sibling roots
       - the same functions as for the hypocotyl
   - datapoints
       -  the same functions as for the hypocotyl (mostly)
- `templates/plantTemplate.IncludeDryweight.xml`
   - plant
       - dry weight of plant, shoot, roots
       - carbontoDryWeight ratio
   - shoot
       - leafs -> surface, surface index, dry weigth
       - stem dry weight
       - surface per plant
   - hypocotyl
       - other paths (growth point)
       - root segment dry weigth
       - dry weigth of: root, root system
   - sibling roots
       - other paths (growth point)
       -  the same functions as for the hypocotyl
   - datapoints
       - root segment dry weigth
- `templates/plantTemplate.IncludeNitrateBasic.xml`
   - path = template
      - plant
      - shoot
      - hypocotyl
      - sibling roots
      - datapoints
- `templates/plantTemplate.IncludeNitrateBC.xml`
   - path = template
      - plant
      - shoot
      - hypocotyl
           - specifies the uptakes in correlation with the spatial state 
      - sibling roots
          - some as for the hypocotyl
      - datapoints
- `templates/plantTemplate.IncludeNitrate3D.xml`
   - path = soil
       - characterizes the nitrates
   - path = plant
       - sum of nutrients uptakes
   - path = template
      - plant
      - shoot
      - hypocotyl
          - fusion of basic and bc (simulalink + uptakes)
      - sibling roots
      - datapoints
- `templates/plantTemplate.IncludeRootHairs.xml`
- `templates/plantTemplate.IncludeWaterModule.xml`
   - sol: model SWMS
   - plants
       - various function about water
   - shoot
       - transpiration
   - hypocotyl
   - datapoints : uses SWMS (backward euler) to calculate the water volume at the root surface
- `templates/plantTemplate.IncludeStress.xml`
   - enables the stress function and applies it at different levels (photosynthesis, growth, respiration,...)
- `environments/Rocksprings/Rocksprings-bean.xml`

- `environments/pots/pot.xml`

- `plantParameters/Bean/Carioca/carioca.xml` 
   - Here are the parameters of the plant so if you want to simulate another plant, you should begin here

***
[Back to Home](https://github.com/LBRAI2219/working-with-models-team-vin-chaud/wiki)  