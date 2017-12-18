[Back to Home](https://github.com/LBRAI2219/working-with-models-team-vin-chaud/wiki)  
# Différence entre Nitrate basic, Nitrate BC et Nitrate 3D
- le BC: utilise le modèle Barber-Cushman
- le 3D: utilise le modèle SWMS (#MathieuJavaux)
- Le BC inclut un facteur de stress par rapport au basic
- le 3D ajoute la fixation de l'azote et la dimension sol par rapport au BC
- Le basic: utilise pour l'uptake des constantes pour toute la plante
- The basic model uses constants to simulate the uptake of nutrients by the plant. For that reason, it does not return an output (in the tablet output) for the uptake of the various nutrients.

- The Barber-Cushman model (BC) includes a stress function that the basic model does not have. Moreover, this model
is more suitable to immobile nutrients such as Phosphorus.

- The 3D function uses the SWMS model. It includes a nutrient fixation function (for the bean) and a soil dimension in contrast with the BC model. It is most suitable for mobile nutrients such has nitrates. 


