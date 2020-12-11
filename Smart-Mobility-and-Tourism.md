**Introduction**
The main scope of the Smart Mobility and Tourism use case is to realize a Collaborative Travel Agent System (CTAS) through the cooperation of several content and service providers, organizations and authorities publicly available in Genoa. The SMT use case involves a mobile application as an "Electronic Touristic Guide" that exploits CTAS in order to provide both smart mobility and touristic information.

![SMT](https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/choreography/image/smt.png)

The figure shows the SMT choreography specification by means of a BPMN2 Choreography Diagram. 
The use case starts with the mobile application **STApp** detecting the current position of the user, and asking for which type of point of interest to visit and which type of transport mode to use. From this information, **Tourist Agent** initiates two parallel flows in order to retrieve the information required by the "Electronic Touristic Guide". In particular, the left-most branch retrieves smart mobility information according to the selected transport mode, while the right-most branch gathers touristic information. Finally, the two parallel flows are joined together to produce the data needed for the "Electronic Touristic Guide". Finally, the guide is shown to the user by means of **STApp**.

**Experiment** The experiment conducted for the SMT use case employed the following experimental units.
* **Experimental unit 1:** _CHOReVOLUTION approach_ - full usage of the CHOReVOLUTION platform except for the development of the mobile application, which is out of scope. 

* **Experimental unit 2:** _General-purpose enterprise-oriented technology_ - full usage of the technologies daily adopted by the industrial partner, i.e., Microsoft .Net, C#, and Visual Studio. 

* **Experimental unit 3:** _Domain-specific system integration platform_ - full usage of the proprietary platform developed by the industrial partner, i.e., emixer. It is a content and system integrator that is specific for the travel and mobility information domain.

The technologies of the experimental units 2 and 3 were selected considering that the industrial partner was already familiar and skilled with them. It is clear that there exist many other equivalently powerful alternatives. However, opting for an alternative would have required a training effort that could not be afforded by the partner because of budget constraints. In any case, apart from budget constraints and assuming the possibility to opt for an alternative, we can argue that, whatever (reasonably) long the training could last, it would be not easy to reach the same level of expertise, hence possibly compromising the validity of the experiment.

As reported in following table, when assigning the experimental tasks to the developers: Dev1, Dev2 and Dev3, we took care to eliminate the potential bias of person-task links. This means that none of them was involved in the same task across the two experimental units. Instead, Dev4 was involved in the system design task in all the experimental units. In fact, Dev4 is an expert researcher and a domain expert that supervises the design task to ensure that the systems specified in the different notations are the same in terms of the admissible flows among the business tasks, and hence they require the same coordination logic.

| **Experimental tasks** | **Experimental unit 1** | **Experimental unit 2** | **Experimental unit 3** |
| :--------: | :--------: | :--------: | :--------: |
| System design | Dev1, Dev4| Dev2, Dev4| Dev3, Dev4 |
| Coordination logic | Dev1 | Dev3 | Dev2 |
| Prosumer services | Dev2 | Dev1 | Dev3 |
| Adaptation logic | Dev3 | Dev2 | Dev1 |

**Hypothesis 1 -** We found that the proposed approach significantly decreased the time required to implement the use case. The table below describes the activities performed within each experimental unit for accomplishing the experimental tasks. It is worth noticing that the proposed approach provides a higher support to automation with respect to the other approaches, which require a manual implementation or a manual customization.

| **Tasks** | **Experimental unit 1 (ph)** | **Experimental unit 2 (ph)** | **Experimental unit 3 (ph)** |
| :--------: | :--------: | :--------: | :--------: |
| System design | The services involved in the system and their interaction flows are specified in terms of a BPMN2 choreography diagram | The services involved in the system and their interaction flows are specified by means of the informal box-line notation adopted by the industrial partner | The services involved in the system and their interaction flows are specified by means of the informal box-line notation adopted by the industrial partner |
| Coordination logic | The code realizing the distributed coordination logic is automatically generated into a set of CDs, without requiring any manual intervention | Concurrency and coordination issue must be solved manually by coding the specified parallel and alternative flows | The coordination logic is realized by customizing emixer for handling parallel and alternative branches |
| Prosumer services | The skeleton code of the prosumer services is automatically generated. Thus, developers are required to only fill in the blanks of highlighted and partially ready pieces of code | The prosumer services are manually implemented. For each choreography task of a specific choreography participant, a C\# method is coded | Prosumers services are realized through customization and manual coding of emixer Adapters |
| Adaptation logic | Starting from an adapter model the adaptation logic is automatically generated into a set of Adapters | The adaptation logic to bind the interface of external services and the related abstract interface is manually implemented | The adaptation logic is realized through customization and manual coding of emixer Adapters |	

For each experimental unit, the table below reports the ph employed to carry out the experimental tasks together with the total amounts of ph. In particular, regarding the system design task of the experimental unit 1, the total amount of ph denotes in brackets the time required to train the developers in the use of the CHOReVOLUTION IDRE. Whereas, the total amount for the experimental units 2 highlights in brackets the ph saved by using the CHOReVOLUTION approach. Although the CHOReVOLUTION approach performed worse in the system design task, on the whole, it performed better. In fact, the general-purpose enterprise-oriented approach took more than 0.9 times longer than the CHOReVOLUTION approach. The domain-specific system integration platform took more than 0.2 times longer.

| **Tasks** | **Experimental unit 1 (ph)** | **Experimental unit 2 (ph)** | **Experimental unit 3 (ph)** |
| :--------: | :--------: | :--------: | :--------: |
| System design | 60 **(+12)** | 40 | 40 |
| Coordination logic | 0 | 100 | 24 |
| Prosumer services | 3,5 | 6 | 24 |
| Adaptation logic | 3,5 | 7 | 10,5 |
| **Total** | **79** | **153 (74)** | **98,5 (19,5)** |
| **Total** | **7** | **113 (106)** | **58,5 (51,5)** |

**Hypothesis 2 -** We found that the proposed approach provides a meaningful decrease of the time required to maintain the choreography-based system. In the maintenance phase, a different service is selected to play the role of the **Parking** participant. This results in a service substitution. The selected service has a different interface with respected to the one required by the choreography specification, hence, an adapter is needed. In particular, the proposed approach provides automatic support to the generation of the adapter, whereas the other approaches require a manual implementation or a manual customization.

For each experimental unit, the following table reports the ph employed to carry out the experimental tasks together with the total amounts of ph. The total amounts for the experimental units 2 and 3 highlight in brackets the ph saved by using the proposed approach. The general-purpose enterprise-oriented approach took more than thirteen times longer than the CHOReVOLUTION approach. The domain-specific system integration platform took more than eleven times longer.

| **Tasks** | **Experimental unit 1 (ph)** | **Experimental unit 2 (ph)** | **Experimental unit 3 (ph)** |
| :--------: | :--------: | :--------: | :--------: |
| Coordination logic | 0 | 8 | 3 |
| Prosumer services | 0,2 | 1 | 4 |
| Adaptation logic | 0,5 | 1 | 5 |
| **Total** | **0,7** | **10 (9,3 saved)** | **8,5 (7,8 saved)** |

**Hypothesis 3 -** We found that the proposed approach significantly reduces the time required to evolve the choreography-based system. In the evolution phase, the choreography is modified by removing the task G**et Parking Information** in the left-most parallel branch and the conditional branch concerning the public transportation mode. This results in the need of a new coordination delegate and a new prosumer corresponding to the **Mobility Information Planner** participant. 

For each experimental unit, the table below reports the ph employed to carry out the experimental tasks together with the total amounts of ph. The general-purpose enterprise-oriented approach took twenty-six times longer than the CHOReVOLUTION approach. The domain-specific system integration platform took thirteen times longer. In this phase the choreography has been modified by removing parts of it. This allowed all the experimental units to leverage on code reuse. It is worth to note that the time saving obtained in this phase is due to the high support to automation provided by the proposed approach with respect to the other approaches that require a manual implementation or customization, although reusing some code.

| **Tasks** | **Experimental unit 1 (ph)** | **Experimental unit 2 (ph)** | **Experimental unit 3 (ph)** |
| :--------: | :--------: | :--------: | :--------: |
| Coordination logic | 0 | 25 | 6 |
| Prosumer services | 1 | 2 | 8 |
| Adaptation logic | 0 | 0 | 0 |
| **Total** | **1** | **27 (26 saved)** | **14 (13 saved)** |

The following table summarizes the results of the experiment on the SMT use case by distinguishing the implementation, maintenance, and evolution phases. In particular, the experimental units 2 and 3 highlight in bold the person-hour saved by using the proposed approach. It is worth to note that the **CHOReVOLUTION** approach results in a decrease of the required development time in all the considered development phases: implementation (hypothesis 1), maintenance (hypothesis 2) and evolution (hypothesis 3). Concerning the implementation phase, the decrease of the development time is due to the high support to automation provided by the proposed approach with respect to the other approaches. Regarding the maintenance and the evolution phases, the decrease is more significant in the latter, where the changes affect the choreography specification, than in the maintenance phase, where the changes affected the services involved in the choreography-based system. Moreover, the last columns contain the total amounts of ph saved for each experimental unit. This result, together with the amount of ph saved in each experimental unit, reveals that the **CHOReVOLUTION** approach has great potential in developing choreography-based systems, and the use case got a full benefit from it.

| **Experimental units** | **Implementation (ph)** | **Maintenance (ph)** | **Evolution (ph)** | **Time saving (ph)** |
| :--------: | :--------: | :--------: | :--------: | :--------: |
| 1 | 7 | 0,7 | 1 | - |
| 2 | 113 (**106 saved**) | 10 (**9,3 saved**) | 27 (**26 saved**) | 141,3 |
| 3 | 58,5 (**51,5 saved**) | 8,5 (**7,8 saved**) | 14 (**13 saved**) | 72,3 |