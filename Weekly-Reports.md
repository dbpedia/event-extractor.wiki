# Week 05/09/16 - 05/13/16

* Collection of data from wikipedia natural disaster event categories
* Start to build event taxonomy [1]
 * The categories are too dissimilar to crawl. Also they contain a lot of unusable data which I would have to clean up manually. Therefore building the taxonomy by hand is more efficient.
* Comparrison of various classification algorithms (flat hierarchy) on the gathered natural disaster data [2]
* Start of testing of hierarchy clasification

[1]
Draft for event hierarchy. First two categories "completed".

* Event
	* Accident
		* Building Collapse
		* Friendly Fire
		* Industrial Accident
			* Chemical Accident
			* Construction Accident
			* Energy Accident
				* Nuclear Accidents
				* Oil spills
				* Gas Explosion
			* Environmental Disaster
			* Firework Accident
			* Industrial Fire & Explosion
			* Mining Disaster
			* Nuclear Accident
			* Pipeline Accident
			* Waste-Disposal Incident
		* Transport Accident
			* Arson Attack on Vehicle
			* Aviation Accident
			* Maritime Accident
			* Railway Accident
	* Conflict
		* Ethnic Conflict
			* Ethnicity-based civil war
			* Ethnic riots
		* International Disputes
			* Fishing Conflict
			* Aircraft Shootdown
			* Diplomatic incidents
			* International maritime incidents
			* Territorial Dispute
				* Annexation
				* Occupation
				* Partition
		* Natural Resource Conflict
		* Organized Crime Conflict
		* Rebellion
			* Revolution
			* Terrorism
			* Mutiny
			* Coup d'état‎
		* War
			* Civil War
			* Corporate War
			* Invasion
			* Religion-based War
			* War of Succession
			* War of Independence
	* Disaster
		* ...
	* International Incident
		* ...
	* Legal Event
		* ...
	* Natural Event
		* ...
	* Organized Event
		* ...
	* Protest
		* ...
	

[2]
Prediction error in percent for various classification algorithms


| Algorithm\TestSet    | Binominal Flood | Binominal Fire | Binominal Drought | Binominal Earthquake | Polynominal |
|----------------------|-----------------|----------------|-------------------|----------------------|-------------|
| DecTree              | 1,196           | 2,153          | 1,194             | 5,742                | 5,981       |
| SVM                  | 0,957           | 1,675          | 1,435             | 2,871                | 4,067       |
| k Nearest Neighbours | 16,268          | 12,44          | 2,871             | 58,373               | 75,359      |
| Multi-layer Perceptron | 1,675           | 3,589          | 1,914             | 2,632                | 8,134       |
| Naive Bayes          | 19,378          | 15,55          | 2,871             | 38,278               | 38,517      |
| Random Forest        | 1,675           | 3,349          | 2,632             | 1,914                | 4,545       |

The resulting mean values for binominal classification are as follows:

| Algorithm\Mean        | Mean          |
|------------------------|---------------|
| Decision Tree          | 2,57125       |
| SVM                    | 1,7345        |
| k Nearest Neighbours   | 10,5263333333 |
| Multi-layer Perceptron | 2,4525        |
| Naive Bayes            | 12,5996666667 |
| Random Forest          | 2,3925        |
