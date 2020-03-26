This guide describes the **CHOReVOLUTION IDRE** at work on realizing a choreography in the [Smart Mobility and Tourism (SMT)](https://github.com/chorevolution/CHOReVOLUTION-IDRE/wiki/Smart-Mobility-and-Tourism) domain. This choreography is used to show the realization of a choreography-based system by highlighting the roles played by the following types of users of the **CHOReVOLUTION IDRE**:

* [Service Provider](#service-provider)
* [Choreography Developer](#choreography-developer)

## Service Provider 
A service provider uses the IDRE in order to publish the description models of the services into the Service Inventory. The IDRE allows to deal with the heterogeneity of the services involved in a choreography. To this extent, it provides a uniform description for any service or thing, given by means of the [Generic Interface Description Language (GIDL)](https://hal.inria.fr/tel-01592623v2/document) or the [WSDL](https://www.w3.org/TR/wsdl20-primer) in case of SOAP services. GIDL supports interface description for any kind of possible services (e.g., REST services) and thing. The published services are selected in order to play the participants roles of a choreography. Then, the next phases will use the services models to synthesize the additional software artefacts (i.e., BCs, SFs, CDs, As) of the choreography.

Referring to the SMT choreography, the service provider has to create a Service/Thing project inside the **CHOReVOLUTION Studio** by using a GIDL description for the following services:
**Journey Planner**, **Parking**, **Traffic**, **Public Transportation**, **Personal Weather Stations**, **Poi** and **News**. Thus the service provider has to specify them. To allow the reader to replicate all the steps of this tutorial, all the needed services descriptions can be found in the folder [services-gidl-descriptions](https://github.com/chorevolution/CHOReVOLUTION-IDRE/tree/master/experiments/smart-mobility-tourism/services-gidl-descriptions). The steps, for publishing the services into the service inventory, are described only for the Personal Weather Stations service. The same steps apply to the remaining services. Moreover, the publishing of the services into the service inventory can be automatized by executing the [publish-services-into-serviceinventory](https://github.com/chorevolution/CHOReVOLUTION-IDRE/tree/master/experiments/smart-mobility-tourism/publish-services-into-serviceinventory) through the command `mvn exec:java@gidl`.

To publish a service into the service inventory, the following steps are needed:

* [Create a CHOReVOLUTION Service/Thing Project](#--create-a-chorevolution-servicething-project)
* [Create an Interface Description](#--create-an-interface-description)

### - Create a CHOReVOLUTION Service/Thing Project
To create a CHOReVOLUTION Service/Thing project, in the CHOReVOLUTION Studio, choose **File -> New -> CHOReVOLUTION Service/Thing Project**, as shown in the Figure.

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/New_CHOReVOLUTION_Service-Thing_Project.png" alt="New_CHOReVOLUTION_Service-Thing_Project" height="360"/>

Next, a wizard is shown which asks you for the CHOReVOLUTION Service/Thing project settings:
1. In the Project name field, type the name of the project, e.g. **PersonalWeatherStation**. Leave
the **Use default location** checkbox selected (as shown in the Figure). Click Next.

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/New_CHOReVOLUTION_Service-Thing_Project_Wizard-1.png" alt="New_CHOReVOLUTION_Service-Thing_Project_Wizard-1" height="360"/>

2. Select General Interface Description Language item and click Finish.

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/New_CHOReVOLUTION_Service-Thing_Project_Wizard-2.png" alt="New_CHOReVOLUTION_Service-Thing_Project_Wizard-2" height="360"/>

The project is created and opened in the IDE. In the Package Explorer view, the user can quickly navigate between the elements within the selected folder or file created, as shown in the Figure.

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/Personal_Weather_Stations_Service-Thing_project.png" alt="Personal_Weather_Stations_Service-Thing_project" height="360"/>

### - Create an Interface Description
To create a GIDL description, right-Click on Interface folder, **New -> Other -> CHOReVOLUTION -> Generic Interface Description Language**.

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/PWS_gidl_wizard-1.png" alt="PWS_gidl_wizard-1" height="360"/>

Then, click next, type the interface description name and click Finish.

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/PWS_gidl_wizard-2.png" alt="PWS_gidl_wizard-2" height="360"/>

An empty GIDL description is created as shown in the Figure.

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/PWS_gidl_wizard-3.png" alt="PWS_gidl_wizard-3" height="360"/>

Starting from this empty description the user can specify all the needed elements by means of a tree editor.

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/PWS_gidl_wizard-4.png" alt="PWS_gidl_wizard-4" height="360"/>

The Figure shows the GIDL description of the service Personal Weather Stations. In particular, it contains an operation (named ItemService) with a complex type for the input message (named inputDataType) and a different one for the output message (named outputDataType). All the details about the GIDL description can be found at [services-gidl-descriptions](https://github.com/chorevolution/CHOReVOLUTION-IDRE/tree/master/experiments/smart-mobility-tourism/services-gidl-descriptions).

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/PWS_gidl.png" alt="PWS_gidl" height="360"/>

## Choreography Developer
A choreography developer exploits the **CHOReVOLUTION Studio** to model a choreography and to realize it. For this purpose, the steps to follow are these:

* [Create a CHOReVOLUTION Synthesis project](#--create-a-chorevolution-synthesis-project)
* [Create a BPMN2 Choreography Diagram](#--create-a-bpmn2-choreography-diagram)
* [Generate the choreography-based system](#--generate-the-choreography-based-system)
* [Deploy the choreography-based system in the local environment](#--deploy-the-choreography-based-system-in-the-local-environment)

### - Create a CHOReVOLUTION Synthesis project
The following are the steps to create a CHOReVOLUTION Synthesis project:

1. Start CHOReVOLUTION Studio, choose **File -> New -> CHOReVOLUTION Synthesis Project** and the CHOReVOLUTION synthesis project wizard is shown. Type the name of the project, e.g Smart Mobility and Tourism, the choreography name and the related choreography namespace. Leave the Use default location checkbox selected (as shown in the Figure 6.19). Note that for a proper choreography deployment description generation, the user must use the Java JDK and NOT the Java JRE.

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/New_CHOReVOLUTION_Synthesis_Project_Wizard-1.png" alt="New_CHOReVOLUTION_Synthesis_Project_Wizard-1" height="360"/>

2. Select the Synthesis Processor from the list of available Synthesis Processor by clicking Search and then click Next.

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/New_CHOReVOLUTION_Synthesis_Project_Wizard-2.png" alt="New_CHOReVOLUTION_Synthesis_Project_Wizard-2" height="360"/>

3. The next step allows to customize the default names of the project folders. Moreover, it allows to select the synthesis generation mode. The possible values are Source Code and Executable Artefacts.
Selecting the Source Code mode the IDRE returns the projects containing the source code of generated artefacts (BCs, SFs, As and CDs), whereas with selecting the Executable Artefacts mode the IDRE returns the generated artefacts in an executable format, i.e. WAR format. For the purpose of this tutorial, the user has to select the Source Code mode.

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/New_CHOReVOLUTION_Synthesis_Project_Wizard-3.png" alt="New_CHOReVOLUTION_Synthesis_Project_Wizard-3" height="360"/>

4. Click Finish and the Synthesis project is created and opened into the **CHOReVOLUTION Studio**. In the Project Explorer view, the user can quickly navigate the elements within the selected folder or file created, as shown in the Figure.

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/Synthesis_Project-1.png" alt="Synthesis_Project-1" height="360"/>

### - Create a BPMN2 Choreography Diagram
The newly created Synthesis project contains a BPMN2 choreography diagram and an empty XML schema. The former represents a simple BPMN2 choreography containing only a choreography task, as shown in the Figure. The latter is used by the choreography developer to define the type of the messages exchanged by the participants involved in the choreography.

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/Synthesis_Project-2.png" alt="Synthesis_Project-2" height="360"/>

By using the palette on the right-hand side, the choreography developer can add all the needed BPMN2 choreography elements to model the final SMT choreography diagram. The SMT choreography specification (BPMN2 choreography diagram plus XML schema) can be found [here](https://github.com/chorevolution/CHOReVOLUTION-IDRE/tree/master/experiments/smart-mobility-tourism/choreography/bpmn).

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/Synthesis_Project-3.png" alt="Synthesis_Project-3" height="360"/>

### - Generate the choreography-based system

Starting from the choreography specification (BPMN2 choreography diagram plus XML schema) the CHOReVOLUTION synthesis process can take place. It allows to generate the CHOReVOLUTION artifacts that are needed to implement the specified choreography. For this purpose, the choreography developer has to right-click on the BPMN2 choreography diagram, smartmobilitytourism.bpmn2, and then click on **CHOReVOLUTION Tools -> Start Synthesis Processor**.

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/Synthesis_Process-1.png" alt="Synthesis_Process-1" height="360"/>

* **Validation –** The first step of the CHOReVOLUTION Synthesis process is the validation of the choreography specification against the constraint imposed by the BPMN2 Specification.

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/Synthesis_Process-2.png" alt="Synthesis_Process-2" height="360"/>

* **Projection –** After the successful validation of the choreography specification, the CHOReVOLUTION Synthesis Processor generates a participant model for each choreography participant containing only the choreography flows that involve the considered participant, and then the CHOReVOLUTION Synthesis Processor Wizard is shown.

* **Selection –** The first step of the CHOReVOLUTION Synthesis Processor Wizard requires the choreography developer to select, for each choreography participant, its corresponding service/thing from the Service Inventory. Referring to the SMT choreography, the choreography developer has to select all the REST services published into the Service Inventory in Section [Service Provider](https://github.com/chorevolution/CHOReVOLUTION-IDRE/wiki/User-Guide#Service-Provider).

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/Synthesis_Process-selection.png" alt="Synthesis_Process-selection" height="360"/>

* **Binding Components Generation -** The Figure shows the step of the wizard that is performed to configure the Binding Components generator for those selected concrete services that do not use the [SOAP](http://www.w3.org/TR/soap/) protocol. Moreover, the choreography developer has to specify the interaction paradigm used by the client participant of the choreography, by choosing either REST or SOAP.

Considering the SMT example, since all the services selected in the previous step are REST services, they are listed in the wizard together with their GIDL description. Moreover, the SMT choreography aims to provide information to an "Electronic Touristic Guide" in a mobile application. Thus, the choreography developer has to choose REST as the interaction paradigm of the client participant **STApp**.

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/Synthesis_Process-BC_generation.png" alt="BC generation" height="360"/>

* **Security Filters Generation -** None of the selected services has security policies associated, thus the choreography developer does not have to provide the related security details. Therefore, the SF Generation step is skipped.

* **Adapters Generation -** The Figure shows the view of the wizard used to solve interface mismatches. These mismatches can arise due to possible heterogeneities between the interfaces of the participant services in the choreography specification and the ones of the selected concrete services. The mismatches that the **CHOReVOLUTION Studio** is able to solve concern operation names mismatches and I/O data mapping mismatches. 

Regarding the SMT choreography, all the selected services suffer some mismatches with the related choreography participants. As shown in the Figure, this step of the wizard requires the choreography developer to specify the adaptation logic for each service and each choreography task in which the service is involved.

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/Synthesis_Process-AD_generation-1.png" alt="Synthesis_Process-AD_generation-1" height="360"/>

The wizard shows all the choreography tasks that require the choreography developer to specify the adaptation logic, they are grouped by their initiating participant. By clicking on the button labeled with "..." a new dialog window is opened. 

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/Synthesis_Process-AD_generation-2.png" alt="Synthesis_Process-AD_generation-2" height="360"/>

By interacting with this new dialog window, the choreography developer specifies the mapping between the choreography task messages, reported on the left-most column, and the service operations messages, reported on the right-most column. The elements identified with the red shapes are mandatory to be mapped, whereas those in orange are optional. First, the choreography developer has to map the choreography task with a service operation, and then the related Input and Output messages are auto-mapped.

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/Synthesis_Process-AD_generation-3.png" alt="Synthesis_Process-AD_generation-3" height="360"/>

Furthermore, the items forming the message(s) associated to the choreography task under study have to be mapped with the related items forming the specific service message. Each item has the occurrence indicator enclosed in brackets and it can have the following values:

• (0) : it means that has 0 occurrences.

• (?) : it means that can have 0 or 1 occurrence.

• (*) : it means that can have 0 to unbounded occurrences. 

• (1) : it means that has exactly 1 occurrence.

• (+) : it means that has from 1 to unbounded occurrences. 

• (*) : it means that has unbounded occurrences.

This mapping can be realized in the ways, as explained in the following:

• connecting one choreography message item with one service message item;

• assigning a “static value” to a choreography message item or to a service message item. This is done by double clicking on the item and exploiting the window shown in Figure 6.33. The choreography developer can specify a static value or a concatenation of static values into the text field by possibly exploiting the message items;

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/Synthesis_Process-AD_generation-4.png" alt="Synthesis_Process-AD_generation-4" height="360"/>

• associating several choreography message items with several service message items by means of a transformation rule. For this purpose the choreography developer has to exploit the wizard shown in Figure 6.34. By means of this wizard, the choreography developer can apply several functions to the members of the transformation rule and the fields of the request. The available functions are:

   ◦ +: concatenates two or more strings;
   ◦ static value: specifies a static value;
   ◦ valueof(elementName,"elementValue_0":"returnValue_0","elementValue_1":"returnValue_1", ...): replaces the values {elementValue_0, elementValue_1 ... } of elementName with {returnValue_0, returnValue_0 ... };
   ◦ json(elementName,"elementValue") takes "elementValue" from "elementName" represented in json;
   ◦ parseDate(elementName, "regexpToBeParsed") takes an element with a "elementName" and extracts the datum using the regular expression "regextToBeParsed".

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/Synthesis_Process-AD_generation-5.png" alt="Synthesis_Process-AD_generation-5" height="360"/>

Moreover, the adaptation logic wizard provides the **AUTO-MAP** and **USE-CASES-MAP** buttons. The former automatically generates the mappings by performing a syntactic binding, whereas the latter automatically sets the mapping for the SMT and UTC use cases. For the purpose of this tutorial, the user has to specify the adaptation logic by using the **USE-CASES-MAP** button. 

* **Coordination Delegates Generation -** The last step of the wizard concerns the generation of the Coordination Delegates. 

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/Synthesis_Process-CD_generation-1.png" alt="Synthesis_Process-CD_generation-1" height="360"/>

The choreography developer has to specify the so called Correlations Tasks, i.e., "causality" correlations between different choreography tasks. Two tasks in the choreography specification are correlated, although they may not appear one immediately after the other, when they respectively represent an asynchronous request (the first task) and the subsequent callback (the second task) required to send back the response to that request. This also means that the initiating (resp., receiving) participant of the first task must be the receiving (resp., initiating) one of the second correlated task.

Considering the SMT choreography, the mobile application starts the choreography by sending the user preferences (current position, type of transport mode to use, etc.) and finally it gets back all the information needed to show an "Electronic Touristic Guide" to the user, so the choreography developer has to specify a correlation between the task **Get Tourist Guide** and the task **Set Tourist Guide**.

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/Synthesis_Process-CD_generation-2.png" alt="Synthesis_Process-CD_generation-2" height="240"/>

By clicking on the Finish button, all the software artefacts (BCs, SFs, ADs, CDs) are generated. In case the selected synthesis generation mode is **Source Code**, the projects containing the source code of generated artefacts are imported and opened in the CHOReVOLUTION Studio, as shown in the Figure.  

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/Synthesis_Process-generated_artefacts.png" alt="Synthesis_Process-generated_artefacts" height="360"/>

In addition, for each choreography participant that acts as both an initiating participant in some task and a receiving participant in some different task (i.e., **Tourist Agent**, **Mobility Information Planner** and **Tourism Information Planner**) a project containing the skeleton of its business logic is generated. In particular, the choreography developer has to provide the implementation of the business logic internal to the choreography tasks where the service is involved, as either the initiating participant or the receiving one. This is the internal logic needed for the construction of the messages exchanged within the considered choreography tasks. To complete this code the developer can exploit a repository layer providing the retrieval of the messages previously exchanged by the considered participant, see right-hand side of the Figure. The business logic is specified in the **<BusinessLogic>ServiceImpl** class, where **<BusinessLogic>** is the related service name (e.g., **MobilityInformationPlanner**), see left-hand side of the Figure. 

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/Synthesis_Process-prosumer-business-logic_1.png" alt="Synthesis_Process-prosumer-business-logic_1"/>

The Figure below shows the code of the business logic added by the developer. It is the construction logic of the message **getMobilityInfoResponse** (see local variable **result**). The implemented logic starts with the retrieval of the message **tripsResponse** sent by Journey Planner within the choreography task **Get Trips Information** (line 295). The content of this message is used to set the trip information of **getMobilityInfoResponse** (line 296). Then, the message **getMobilityInfoRequest** sent by **Tourist Agent** - in correspondence with the choreography task **Get Mobility Information** - is retrieved (lines 297-298). Based on the transportation mean chosen by the user, which is contained in the **transportMode** element of the message, different data can be used to construct the response message **getMobilityInfoResponse**.

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/Synthesis_Process-prosumer-business-logic_2.png" alt="Synthesis_Process-prosumer-business-logic_2"/>

If the chosen transportation mean is car (lines 299-304), then the message **parkingResponse** sent by Parking - within the choreography task **Get Parking Information** - and the message **trafficResponse** sent by Traffic - within the choreography task **Get Traffic Information** - are retrieved (lines 300 and 302). Afterward, the parking information contained in **parkingResponse** and the traffic information contained in **trafficResponse** are used to set the related elements of **getMobilityResponse** (lines 301 and 303).

If the chosen transportation mean is public transport (lines 305-309), the latest public transportation news contained in the message **latestPTResponse** sent by Public Transportation - within the choreography task **Get Public Transportation Info** - are retrieved (lines 306-307) and the related element of **getMobilityResponse** is set (line 308).

The whole implementation of the business logic of the participants **Tourist Agent**, **Mobility Information Planner** and **Tourism Information Planner** can be found [here](https://github.com/chorevolution/CHOReVOLUTION-IDRE/tree/master/experiments/smart-mobility-tourism/prosumers).

* **Choreography Architecture Generation -** Considering the selected services and the generated BCs, SFs, ADs, and CDs, an architectural description is automatically generated. A graphical representation of the choreographed system shows the architectural description related to the SMT use case. As described in the previous steps, each selected service is a REST service (R purple label) wrapped by a Binding Component (BC black label) and by an adapter (A dark blue label). The green boxes correspond to the generated Coordination Delegates. The blue box represents the mobile application.

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/Synthesis_Process-Choreography_Architecture_Generation.png" alt="Synthesis_Process-Choreography_Architecture_Generation" height="360"/>

### - Deploy the choreography-based system in the local environment

To deploy the choreography-based system on the local environment two different instances of the tomcat webserver are needed. They have to be downloaded from the latest [release](https://github.com/chorevolution/CHOReVOLUTION-IDRE/releases) of CHOReVOLUTION IDRE. In particular, one instance (`apache-tomcat-8.5.40_ode`) contains the [Apache ODE engine](https://ode.apache.org/) and it is used to run the CDs; whereas in the other instance (`apache-tomcat-8.5.47`) all the services involved in the choreography will be deployed.

After downloading and extracting the archives, the tomcat webservers have to be setup within the CHOReVOLUTION Studio. To setup the tomcat instance with Apache ODE, the following steps are needed: 

1. Inside CHOREeVOLUTION Studio click on `No Servers are available. Click this link to create a new server...` in the `Servers` tab and select `Ode v1.x Server`

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/New_Server-tomcat_ode-1.png" alt="New_Server-tomcat_ode-1" height="360"/>

2. Click Next and set ODE’s home directory and Tomcat’s home directory from tomcat instance, finally click on Finish.

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/New_Server-tomcat_ode-2.png" alt="New_Server-tomcat_ode-2" height="360"/>

3. Right click on the ODE server entry and select Start and you will get the following error from the Console:

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/New_Server-tomcat_ode-3.png" alt="New_Server-tomcat_ode-3" height="150"/>

4. To fix the error, double click on the ODE server entry in the Server View to open the server configuration and then click on `Open launch configuration`. 

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/New_Server-tomcat_ode-4.png" alt="New_Server-tomcat_ode-4" height="200"/>

5. Under the tab Classpath select User Entries, click on `Add External JAR...` and select `tomcat-juli.jar` from `$TOMCAT_HOME/bin`, apply the change by clicking on Apply and then click on OK.

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/New_Server-tomcat_ode-5.png" alt="New_Server-tomcat_ode-5" height="360"/>

6. Right click again on the ODE server entry and select `Start`, this time the Console will show you the correct Startup of ODE server.

To setup the other tomcat instance, the following steps are needed: 

1. In the Servers tab right click and then clink on `New -> Server`. In Apache server type menu select `Tomcat v8.5 Server`, then click `Next`.

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/New_Server-tomcat-1.png" alt="New_Server-tomcat-1" height="360"/>

2. Click `Next` and set the Tomcat installation directory, finally click on `Finish`.

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/New_Server-tomcat-2.png" alt="New_Server-tomcat-2" height="360"/>

Start Ode server, right click on `Ode v1.x Server at localhost` entry in the Servers tab, click on `Add and Remove`, then select **cdMobilityInformationPlanner**, **cdSTApp**, **cdTourismInformationPlanner** and **cdTouristAgent** from the available resource and click `Add >`.

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/Deploy_CDs-1.png" alt="Deploy_CDs-1" height="360"/>

Finally, click on `Finish` and the CDs will be deployed.

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/Deploy_CDs-2.png" alt="Deploy_CDs-2" height="180"/>

Start the other tomcat instance, right click on `Tomcat v8.5 at localhost` entry, click on `Add and Remove`, then select adJourneyPlanner, adNews, adParking, adPersonalWeatherStations, adPoi, adPublicTransportation, ad Traffic, bcJourneyPlanner, bcNews, bcParking, bcPersonalWeatherStations, bcPoi, bcPublicTransportation, bcSTApp, bcTraffic, MobilityInformationPlanner, TourismInformationPlanner and TouristAgent from available resource and click `Add >`.

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/Deploy_services-1.png" alt="Deploy_services-1" height="360"/>

Finally, click on Finish and the services will be deployed. 

<img src="https://github.com/chorevolution/CHOReVOLUTION-IDRE/blob/master/experiments/smart-mobility-tourism/images/Deploy_services-2.png" alt="Deploy_services-2" height="360"/>