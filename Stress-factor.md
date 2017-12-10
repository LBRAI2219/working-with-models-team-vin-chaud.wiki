# Tentative de compréhension du stress factor
## Extrait de code (src/modules/GrowthRegulation)

` 
 StressFactor::StressFactor(SimulaDynamic* pSD) :
		DerivativeBase(pSD) {
	//impact factor: extract from name
	std::string target(pSD->getName());
	target.erase(0, 13);					//remove 'stressFactor4' from name

	//parameter set
	SimulaBase * param(nullptr);
	std::string plantType;
	if (target.size() > 0) {
		pSD->getSibling("plantType")->get(plantType);
		param = GETPLANTPARAMETERS(plantType);
		//changed this for otherwise 1:1 relation is assumed
		param = param->getChild("stressImpactFactors")->existingChild(target);
		if (!param)
			msg::warning(
					"StressFactor: " + target
							+ " not found in stressImpactFactors for plant type "
							+ plantType);
	}

	//list of nutrient stress factors and their impact factors
	SimulaBase::List n;
	pSD->getParent()->getAllChildren(n);
	for (auto & it : n) {
		//add stress factors
		SimulaBase * l((it)->existingChild("nutrientStressFactor"));
		if (l) {
			// add to list of nutrient stress factors
			nutrients.push_back(l);
			// add corresponding impact factor
			std::string nutrient(l->getParent()->getName());
			if (param) {
				SimulaBase * p(param->getChild("impactBy:" + nutrient));
				impactFactors.push_back(p);
			} else {
				impactFactors.push_back(nullptr);
				if (pSD->getName() != "stressFactor")
					msg::warning(
							"StressFactor: no impact found for " + nutrient
									+ " and " + pSD->getName(), 1);
			}
		}
	}
	if (nutrients.empty())
		msg::warning("StressFactor: No nutrient stresses found");
}
void StressFactor::calculate(const Time &t, double &m) {
	//find the minimum factor
	m = 1e10 * (double) nutrients.size() + 1.;//1 one if there are not nutrients in the container.
	double n, e;
	for (std::size_t i(0); i < nutrients.size(); ++i) {
		nutrients[i]->get(t, n);
		if (impactFactors[i]) {
			impactFactors[i]->get(n, e);
			n = e;
		}
		m = fmin(m, n);
	}
	//if(m<0)m.value=0;
	//if(m>1)m.value=1; #turned this off so that we can have increased root growth as well.
	//hack
	//m.estimate=false;
}
std::string StressFactor::getName() const {
	return "stressFactor";
}

DerivativeBase * newInstantiationStressFactor(SimulaDynamic* const pSD) {
	return new StressFactor(pSD);
}
 `