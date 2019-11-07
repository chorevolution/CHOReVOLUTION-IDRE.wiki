**Introduction** The Urban Traffic Coordination (UTC) use case has been implemented in cooperation with the industrial partner from the Götheborg city (Sweden). The main scope of the UTC use case is to realize a Cooperative intelligent transport systems (C-ITS) that allows vehicles and transport infrastructure to interconnect, share information and use it to coordinate their actions. The C-ITS provides traffic coordination services exploited through a mobile app for assisting drivers in the most eco-friendly and comfortable driving experience.
The UTC use case includes two choreographies: Situation- and Eco-Aware Driving Application (SEADA) and Traffic Information Collection.

![SEADA](https://github.com/CHOReVOLUTION/use-cases/blob/master/urban-traffic-coordination/choreographies/images/utc_seada.png)

The figure shows the SEADA choreography. The application is triggered when driver starts the navigation app, i.e., **ND** and inputs the origin and destination information. Afterwards, **ND** interacts with **SEADA-SEARP** through the Get Eco Routes task. After, **SEADA-SEARP** retrieves routes information from **DTS-GOOGLE** and **DTS-HERE** through the parallel flows involving the choreography tasks Routes Requests. By exploiting routes information, **SEADA-SEARP** requests eco routes information by means of the Eco Friendly Routes Information sub-choreography. Once eco information is available, **SEADA-SEARP** will return the routes information to **ND** through the Set Eco Routes task and thus an eco-optimized route is chosen.
Considering the given route, **ND** continuously updates traffic information with the purposes to give driving advisory to the drivers for eco-friendly driving. This is done through the Get Eco Speed Route Information task where **ND** interacts with **SEADA-SEATSA** for eco-speed information. In order to collect traffic information, **SEADA-SEATSA** interacts with **DTS- AREA-TRAFFIC** through the Get Traffic Route Information task and gets cached traffic information. **SEADA-SEATSA** then evaluates the eco factors and interacts with **ND** and presents eco-speed information through the Set Eco Speed Route Information task.

![Eco Friendly Routes Information](https://github.com/CHOReVOLUTION/use-cases/blob/master/urban-traffic-coordination/choreographies/images/utc_eco_friendly_routes_information.png)

The figure shows the Eco Friendly Routes Information sub-choreography. It consists of a set of tasks involving interactions between different provider services for collecting traffic information and calculating eco-related information. Firstly, **SEADA-SEARP** interacts with **SEADA-SEATSA** through the Get Eco Friendly Routes Information task to request eco information for the available routes. Afterwards, **SEADA-SEATSA** interacts with **DTS-AREA-TRAFFIC** through the Get Traffic Route Information task to get information for a given route. Notice that this task is a loop task where it collects information for each of the available route. After all information is available, **SEADA-SEATSA** interacts with **SEADA-SEARP** through the Set Eco Friendly Routes Information task to return routes with eco information.

![Traffic Area Information Collection](https://github.com/CHOReVOLUTION/use-cases/blob/master/urban-traffic-coordination/choreographies/images/utc_traffic_information_collection.png)

As shown in the figure, Traffic information collection choreography is a long- running choreography. It is designed to continuously collect traffic related information and using it for fast response upon requesting. Leveraging the city area related information managed by Traffic Information Collector, **SEADA-TRAFFIC** firstly requests segment information for a given area by interacting with **DTS-AREA-TRAFFIC** through the Get Area Segments task. This starts the timely executed flow for continuous traffic information collection. A Traffic Segment Information Collection sub-choreography is executed to collect all types of traffic information and make it available to **SEADA-TRAFFIC**. Afterwards, **SEADA-TRAFFIC** feeds the information through the Set Traffic Area Information task to **DTS-AREA-TRAFFIC** for fast response such as in the previous choreography.

![Traffic Segment Information Collection](https://github.com/CHOReVOLUTION/use-cases/blob/master/urban-traffic-coordination/choreographies/images/utc_traffic_segment_information_collection.png)

The figure illustrates the Traffic Segment Information Collection sub-choreography. After **SEADA-TRAFFIC** receives all segment information, it interacts with **DTS-SEGMENT-TRAFFIC** for traffic information for each of the given segment through the Get Segment Traffic Information task. Afterwards, for a given road segment, **DTS-SEGMENT-TRAFFIC** requests related traffic information concurrently to **DTS-ACCIDENT** through the Segment Accident Information task; to **DTS-BRIGE** through the Bridge Status Information task; to **DTS-CONGESTION** through the Segment Congestion Information task; and to the **DTS-WEATHER** through the Segment Weather Information task. Once all information is available, **DTS-SEGMENT-TRAFFIC** interacts with **SEADA-TRAFFIC** for feeding the traffic information through the Set Segment Traffic Information task.


**Experiment** The experiment conducted for the UTC use case employed the following experimental units. 

**-Experimental unit 1:** _CHOReVOLUTION approach_ - full usage of the **CHOReVOLUTION** platform except for the development of the mobile application, which is out of the scope.

**-Experimental unit 2:** _General-purpose enterprise-oriented technology_ - full usage of the development technology daily adopted by the industrial partner, i.e., NodeJS, ExpressJS framework together with other supporting libraries (xml2js, node-soap, nodemon), and Visual Studio.

The technologies of the experimental unit 2 were selected considering that the industrial partner was already familiar and skilled with them. It is clear that there exist many other equivalently powerful alternatives. However, opting for an alternative would have required a training effort that could not be afforded by the partner because of budget constraints. In any case, apart from budget constraints and assuming the possibility to opt for an alternative, we can argue that, whatever (reasonably) long the training could last, it would be not easy to reach the same level of expertise, hence possibly compromising the validity of the experiment.

The table below reports the experimental tasks assignment for the UTC use case. Specifically, Dev1 was assigned to the coordination logic in the experimental unit 1 and the prosumer services in the experimental unit 2. Dev2 was assigned to the prosumer services in the experimental unit 1 and the adaptation logic in the experimental unit 2. Finally, Dev3 was assigned to the adaptation logic in the experimental unit 1 and the coordination logic in the experimental unit 2.

| **Experimental tasks** | **Experimental unit 1** | **Experimental unit 2** |
| :--------: | :--------: | :--------: |
| Coordination logic | Dev1 | Dev3 |
| Prosumer services | Dev2 | Dev1 |
| Adaptation logic | Dev3 | Dev2 |

All developers had equivalent professional skills, and familiarity with the BPMN2 choreography notation and the concerned technologies. All of them started performing their tasks out of an already specified choreography. Thus, the choreography specification phase was not part of the experiment.

**Hypothesis 1 -** We found that the proposed approach significantly decreased the time required to implement the use case. The following table describes the activities performed within each experimental unit for accomplishing the experimental tasks. It is worth noticing that the proposed approach provides a higher support to automation with respect to the other approaches, which require a manual implementation or a manual customization.


| **Tasks** | **Experimental unit 1 (ph)** | **Experimental unit 2 (ph)** |
| :--------: | :--------: | :--------: |
| Coordination logic | The code realizing the distributed coordination logic is automatically generated into a set of CDs, without requiring any manual intervention | Implement the coordination logic and the business logic for each of the distributed workflows with NodeJS and Visual Studio Code IDE. Design the session handling mechanism. Design a mechanism to realize distributed workflow (subsequent tasks, parallel/decision gateways). Design a mechanism to handle asynchronous tasks in parallel | 
| Prosumer services | The skeleton code of the prosumer services is automatically generated. Thus, developers are required to only fill in the blanks of highlighted and partially ready pieces of code | The prosumer services are manually implemented. In particular, for each choreography task involving a specific participant, all the logic to manipulate received messages and to build the messages to be sent need to be coded from scratch. The developers have to maintain the data and message storage to ensure the messages are well parsed and routed through different distributed flows with no data lost |
| Adaptation logic | Starting from an adapter model the adaptation logic is automatically generated into a set of Adapters | The adaptation logic to bind the concrete services to the choreography participants in case of interfaces mismatches is manually implemented |	

For each experimental unit, the table below reports the ph employed to carry out the experimental tasks together with the total amounts of ph. In particular, the total amounts for the experimental units 2 and 3 highlight in brackets the ph saved by using the proposed approach. The general-purpose enterprise-oriented approach took more than twelve times longer than the CHOReVOLUTION approach.

| **Tasks** | **Experimental unit 1 (ph)** | **Experimental unit 2 (ph)** | 
| :--------: | :--------: | :--------: |
| Coordination logic | 0 | 120 |
| Prosumer services | 5 | 14 |
| Adaptation logic | 3 | 18 |
| **Total** | **11** | **152 (141 saved)** |
