# Modifying the environnement

To test the response of te model to a different initial state, 
we tried to change the nitrate concentration of the soil. 

To achieve that, we dig in the environnement file, in the nitrate section and we change de value of the nitrate concentration in the soil. The full path is: in inputfiles, you go to environnement, then in WageningseBovenBuurt (if it is the environnement that you enabled in the run xml file). In that file you will find a xml called nitrate, it is in, line 55.

Be aware that the results were not coherent. The simulation does not show any sign of difference if the initial nitrate concentration in the soil is five time smaller than the normal one... 
![](https://github.com/LBRAI2219/working-with-models-team-vin-chaud/blob/master/outputs/Nitrates_cc/nutrient_evolution.jpg)



