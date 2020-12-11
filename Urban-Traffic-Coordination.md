**Introduction** The Urban Traffic Coordination (UTC) use case has been implemented in cooperation with the industrial partner from the Götheborg city (Sweden). The main scope of the UTC use case is to realize a Cooperative intelligent transport systems (C-ITS) that allows vehicles and transport infrastructure to interconnect, share information and use it to coordinate their actions. The C-ITS provides traffic coordination services exploited through a mobile app for assisting drivers in the most eco-friendly and comfortable driving experience.
The UTC use case includes two choreographies: Situation- and Eco-Aware Driving Application (SEADA) and Traffic Information Collection.

![SEADA](https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/urban-traffic-coordination/choreographies/seada/images/utc_seada.png)

The figure shows the SEADA choreography. The application is triggered when driver starts the navigation app, i.e., **ND** and inputs the origin and destination information. Afterwards, **ND** interacts with **SEADA-SEARP** through the Get Eco Routes task. After, **SEADA-SEARP** retrieves routes information from **DTS-GOOGLE** and **DTS-HERE** through the parallel flows involving the choreography tasks Routes Requests. By exploiting routes information, **SEADA-SEARP** requests eco routes information by means of the Eco Friendly Routes Information sub-choreography. Once eco information is available, **SEADA-SEARP** will return the routes information to **ND** through the Set Eco Routes task and thus an eco-optimized route is chosen.
Considering the given route, **ND** continuously updates traffic information with the purposes to give driving advisory to the drivers for eco-friendly driving. This is done through the Get Eco Speed Route Information task where **ND** interacts with **SEADA-SEATSA** for eco-speed information. In order to collect traffic information, **SEADA-SEATSA** interacts with **DTS- AREA-TRAFFIC** through the Get Traffic Route Information task and gets cached traffic information. **SEADA-SEATSA** then evaluates the eco factors and interacts with **ND** and presents eco-speed information through the Set Eco Speed Route Information task.

![Eco Friendly Routes Information](https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/urban-traffic-coordination/choreographies/seada/images/utc_eco_friendly_routes_information.png)

The figure shows the Eco Friendly Routes Information sub-choreography. It consists of a set of tasks involving interactions between different provider services for collecting traffic information and calculating eco-related information. Firstly, **SEADA-SEARP** interacts with **SEADA-SEATSA** through the Get Eco Friendly Routes Information task to request eco information for the available routes. Afterwards, **SEADA-SEATSA** interacts with **DTS-AREA-TRAFFIC** through the Get Traffic Route Information task to get information for a given route. Notice that this task is a loop task where it collects information for each of the available route. After all information is available, **SEADA-SEATSA** interacts with **SEADA-SEARP** through the Set Eco Friendly Routes Information task to return routes with eco information.

![Traffic Area Information Collection](https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/urban-traffic-coordination/choreographies/trafficAreaInformationCollection/images/utc_traffic_information_collection.png)

As shown in the figure, Traffic information collection choreography is a long- running choreography. It is designed to continuously collect traffic related information and using it for fast response upon requesting. Leveraging the city area related information managed by Traffic Information Collector, **SEADA-TRAFFIC** firstly requests segment information for a given area by interacting with **DTS-AREA-TRAFFIC** through the Get Area Segments task. This starts the timely executed flow for continuous traffic information collection. A Traffic Segment Information Collection sub-choreography is executed to collect all types of traffic information and make it available to **SEADA-TRAFFIC**. Afterwards, **SEADA-TRAFFIC** feeds the information through the Set Traffic Area Information task to **DTS-AREA-TRAFFIC** for fast response such as in the previous choreography.

![Traffic Segment Information Collection](https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/urban-traffic-coordination/choreographies/trafficAreaInformationCollection/images/utc_traffic_segment_information_collection.png)

The figure illustrates the Traffic Segment Information Collection sub-choreography. After **SEADA-TRAFFIC** receives all segment information, it interacts with **DTS-SEGMENT-TRAFFIC** for traffic information for each of the given segment through the Get Segment Traffic Information task. Afterwards, for a given road segment, **DTS-SEGMENT-TRAFFIC** requests related traffic information concurrently to **DTS-ACCIDENT** through the Segment Accident Information task; to **DTS-BRIGE** through the Bridge Status Information task; to **DTS-CONGESTION** through the Segment Congestion Information task; and to the **DTS-WEATHER** through the Segment Weather Information task. Once all information is available, **DTS-SEGMENT-TRAFFIC** interacts with **SEADA-TRAFFIC** for feeding the traffic information through the Set Segment Traffic Information task.


**Experiment** The experiment conducted for the UTC use case employed the following experimental units. 

**-Experimental unit 1:** _CHOReVOLUTION approach_ - full usage of the **CHOReVOLUTION** platform except for the development of the mobile application, which is out of the scope.

**-Experimental unit 2:** _General-purpose enterprise-oriented technology_ - full usage of the development technology daily adopted by the industrial partner, i.e., NodeJS, ExpressJS framework together with other supporting libraries (xml2js, node-soap, nodemon), and Visual Studio.

The technologies of the experimental unit 2 were selected considering that the industrial partner was already familiar and skilled with them. It is clear that there exist many other equivalently powerful alternatives. However, opting for an alternative would have required a training effort that could not be afforded by the partner because of budget constraints. In any case, apart from budget constraints and assuming the possibility to opt for an alternative, we can argue that, whatever (reasonably) long the training could last, it would be not easy to reach the same level of expertise, hence possibly compromising the validity of the experiment.

As reported in the table below, when assigning the experimental tasks to the developers: Dev1, Dev2 and Dev3, we took care to eliminate the potential bias of person-task links. This means that none of them was involved in the same task across the two experimental units. Instead, Dev4 was involved in the system design task in both experimental units. In fact, Dev4 is an expert researcher and a domain expert that supervises the design task to ensure that the two systems specified in the different notations are the same in terms of the admissible flows among the business tasks, and hence they require the same coordination logic.

| **Experimental tasks** | **Experimental unit 1** | **Experimental unit 2** |
| :--------: | :--------: | :--------: |
| System design | Dev1, Dev4 | Dev3, Dev4 |
| Coordination logic | Dev1 | Dev3 |
| Prosumer services | Dev2 | Dev1 |
| Adaptation logic | Dev3 | Dev2 |

**Hypothesis 1 -** We found that the proposed approach significantly decreased the time required to implement the use case. The following table describes the activities performed within each experimental unit for accomplishing the experimental tasks. It is worth noticing that, regarding the tasks: coordination logic, prosumer services and adaptation logic, the proposed approach provides a higher support to automation with respect to the other approaches, which require a manual implementation. 

| **Tasks** | **Experimental unit 1 (ph)** | **Experimental unit 2 (ph)** |
| :--------: | :--------: | :--------: |
| System design | The services involved in the system and their interaction flows are specified in terms of BPMN2 choreography diagrams | The services involved in the system and their interaction flows are specified by means of the informal box-line notation adopted by the industrial partner | 
| Coordination logic | The code realizing the distributed coordination logic is automatically generated into a set of CDs, without requiring any manual intervention | Implement the coordination logic and the business logic for each of the distributed workflows with NodeJS and Visual Studio Code IDE. Design the session handling mechanism. Design a mechanism to realize distributed workflow (subsequent tasks, parallel/decision gateways). Design a mechanism to handle asynchronous tasks in parallel | 
| Prosumer services | The skeleton code of the prosumer services is automatically generated. Thus, developers are required to only fill in the blanks of highlighted and partially ready pieces of code | The prosumer services are manually implemented. In particular, for each choreography task involving a specific participant, all the logic to manipulate received messages and to build the messages to be sent need to be coded from scratch. The developers have to maintain the data and message storage to ensure the messages are well parsed and routed through different distributed flows with no data lost |
| Adaptation logic | Starting from an adapter model the adaptation logic is automatically generated into a set of Adapters | The adaptation logic to bind the concrete services to the choreography participants in case of interfaces mismatches is manually implemented |	

For each experimental unit, the table below reports the ph employed to carry out the experimental tasks together with the total amounts of ph. In particular, regarding the system design task of the experimental unit 1, the total amount of ph employed in the task for the experimental unit 1 denotes in brackets the time required to train the developers in the use of the CHOReVOLUTION IDRE. Whereas, the total amount for the experimental units 2 highlights in brackets the ph saved by using the proposed approach. Although the CHOReVOLUTION approach performed worse in the system design task, on the whole, it performed better. In fact, the general-purpose enterprise-oriented approach took more than 0.6 times longer than the \chorevolution approach.

| **Tasks** | **Experimental unit 1 (ph)** | **Experimental unit 2 (ph)** | 
| :--------: | :--------: | :--------: |
| System design | 120 **(+12)** | 80 |
| Coordination logic | 0 | 120 |
| Prosumer services | 5 | 14 |
| Adaptation logic | 3 | 18 |
| **Total** | **140** | **232 (92)** |

**Hypothesis 2 -** We found that the proposed approach provides a meaningful decrease of the time required to maintain the choreography-based system. In the maintenance phase, a different service is selected to play the role of the **DTS-HERE** participant. This results in a service substitution. The selected service has a different interface with respected to the one required by the choreography specification, hence, an adapter is needed. In particular, the proposed approach provides automatic support to the generation of the adapter, whereas the other approaches require a manual implementation or a manual customization.

For each experimental unit, the following table reports the ph employed to carry out the experimental tasks together with the total amounts of ph. The total amounts for the experimental units 2 and 3 highlight in brackets the ph saved by using the proposed approach. The general-purpose enterprise-oriented approach took more than sixteen times longer than the CHOReVOLUTION approach. 

| **Tasks** | **Experimental unit 1 (ph)** | **Experimental unit 2 (ph)** |
| :--------: | :--------: | :--------: |
| Coordination logic | 0 | 8 |
| Prosumer services | 0,2 | 1,5 |
| Adaptation logic | 0,5 | 3 |
| **Total** | **0,7** | **12,5 (11,8 saved)** |

**Hypothesis 3 -** We found that the proposed approach significantly reduces the time required to evolve the choreography-based system. In the evolution phase, the choreography task **Segment Traffic Light Information** between the participant **DTS-SEGMENT-TRAFFIC** and the new participant **DTS-TRAFFICLIGHT** is introduced into the **Traffic Segment Information Collection** sub-choreography. The service selected to play the role of the participant **DTS-TRAFFICLIGHT** has a different interface with respected to the one required by the choreography specification. Thus, an adapter, a new coordination delegate and a new prosumer corresponding to the **DTS-SEGMENT-TRAFFIC** participant are needed.

For each experimental unit, the table below reports the ph employed to carry out the experimental tasks together with the total amounts of ph. The general-purpose enterprise-oriented approach took more than sixteen times longer than the CHOReVOLUTION approach. In this phase the UTC choreography has been modified by adding a new choreography task together with the a new participant. This allowed all the experimental units to leverage on code reuse. It is worth to note that time saving obtained in this phase is due to the high support to automation provided by the proposed approach with respect to the other approaches that require a manual implementation or customization, although reusing some code.

| **Tasks** | **Experimental unit 1 (ph)** | **Experimental unit 2 (ph)** |
| :--------: | :--------: | :--------: |
| Coordination logic | 0 | 20 |
| Prosumer services | 1 | 3,5 |
| Adaptation logic | 0,5 | 3 |
| **Total** | **1,5** | **26,5 (25 saved)** |

The following table summarizes the results of the experiment on the SMT use case by distinguishing the implementation, maintenance, and evolution phases. In particular, the experimental unit 2 highlights in bold the person-hour saved by using the proposed approach. It is worth to note that the **CHOReVOLUTION** approach results in a decrease of the required development time in all the considered development phases: implementation (hypothesis 1), maintenance (hypothesis 2) and evolution (hypothesis 3). Concerning the implementation phase, the decrease of the development time is due to the high support to automation provided by the proposed approach with respect to the other approaches. Regarding the maintenance and the evolution phases, the decrease is more significant in the latter, where the changes affect the choreography specification, than in the maintenance phase, where the changes affected the services involved in the choreography-based system. Moreover, the last column contains the total amounts of ph saved for each experimental unit. This result, together with the amount of ph saved in each experimental unit, reveals that the **CHOReVOLUTION** approach has great potential in developing choreography-based systems, and the use case got a full benefit from it.

| **Experimental units** | **Implementation (ph)** | **Maintenance (ph)** | **Evolution (ph)** | **Time saving (ph)** |
| :--------: | :--------: | :--------: | :--------: | :--------: |
| 1 | 140 | 0,7 | 1,5 | - |
| 2 | 232 (**92 saved**) | 12,5 (**11,8 saved**) | 26,5 (**25 saved**) | 128,8 |