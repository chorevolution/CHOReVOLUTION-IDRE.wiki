This guide describes the **CHOReVOLUTION IDRE** at work on realizing a choreography in the [Smart Mobility and Tourism (SMT)](https://github.com/CHOReVOLUTION/IDRE/wiki/Smart-Mobility-and-Tourism) domain. This choreography is used to show the realization of a choreography-based system by highlighting the roles played by the three types of users of the **CHOReVOLUTION IDRE**.

## Service Provider 
A service provider uses the IDRE in order to publish the description models of the services into the Service Inventory. The IDRE allows to deal with the heterogeneity of the services involved in a choreography. To this extent, it provides a uniform description for any service or thing, given by means of the [Generic Interface Description Language (GIDL)](https://hal.inria.fr/tel-01592623v2/document) or the [WSDL](https://www.w3.org/TR/wsdl20-primer) in case of SOAP services. GIDL supports interface description for any kind of possible services (e.g., REST services) and thing. The published services are selected in order to play the participants roles of a choreography. Then, the next phases will use the services models to synthesize the additional software artefacts (i.e., BCs, SFs, CDs, As) of the choreography.

Referring to the SMT choreography, the service provider has to create a Service/Thing project inside the **CHOReVOLUTION Studio** by using a GIDL description for the following services:
**Journey Planner**, **Parking**, **Traffic**, **Public Transportation**, **Personal Weather Stations**, **Poi** and **News**. Thus the service provider has to specify them. To allow the reader to replicate all the steps of this tutorial, all the needed services descriptions can be found in the folder [services-gidl-descriptions](https://github.com/CHOReVOLUTION/IDRE/tree/master/experiments/smart-mobility-tourism/services-gidl-descriptions). The steps, for publishing the services into the service inventory, are described only for the Personal Weather Stations service. The same steps apply to the remaining services. Moreover, the publishing of the services into the service inventory can be automatized by executing the [publish-services-into-serviceinventory](https://github.com/CHOReVOLUTION/IDRE/tree/master/experiments/smart-mobility-tourism/publish-services-into-serviceinventory) through the command `mvn exec:java@gidl`.

### Create a CHOReVOLUTION Service/Thing Project
To create a CHOReVOLUTION Service/Thing project, in the CHOReVOLUTION Studio, choose **File -> New -> CHOReVOLUTION Service/Thing Project**, as shown in the Figure.

![New_CHOReVOLUTION_Service-Thing_Project](https://github.com/CHOReVOLUTION/IDRE/blob/master/experiments/smart-mobility-tourism/images/New_CHOReVOLUTION_Service-Thing_Project.png)

Next, a wizard is shown which asks you for the CHOReVOLUTION Service/Thing project settings:
1. In the Project name field, type the name of the project, e.g. **PersonalWeatherStation**. Leave
the **Use default location** checkbox selected (as shown in the Figure). Click Next.

![New_CHOReVOLUTION_Service-Thing_Project_Wizard-1](https://github.com/CHOReVOLUTION/IDRE/blob/master/experiments/smart-mobility-tourism/images/New_CHOReVOLUTION_Service-Thing_Project_Wizard-1.png)

2. Select General Interface Description Language item and click Finish.

![New_CHOReVOLUTION_Service-Thing_Project_Wizard-2](https://github.com/CHOReVOLUTION/IDRE/blob/master/experiments/smart-mobility-tourism/images/New_CHOReVOLUTION_Service-Thing_Project_Wizard-2.png)

The project is created and opened in the IDE. In the Package Explorer view, the user can quickly navigate between the elements within the selected folder or file created, as shown in the Figure.

![Personal_Weather_Stations_Service-Thing_project](https://github.com/CHOReVOLUTION/IDRE/blob/master/experiments/smart-mobility-tourism/images/Personal_Weather_Stations_Service-Thing_project.png)

### Create the Interface Description
To create a GIDL description, right-Click on Interface folder, **New -> Other -> CHOReVOLUTION -> Generic Interface Description Language**.

![PWS_gidl_wizard-1](https://github.com/CHOReVOLUTION/IDRE/blob/master/experiments/smart-mobility-tourism/images/PWS_gidl_wizard-1.png)

Then, click next, type the interface description name and click Finish.

![PWS_gidl_wizard-2](https://github.com/CHOReVOLUTION/IDRE/blob/master/experiments/smart-mobility-tourism/images/PWS_gidl_wizard-2.png)

An empty GIDL description is created as shown in the Figure.

![PWS_gidl_wizard-3](https://github.com/CHOReVOLUTION/IDRE/blob/master/experiments/smart-mobility-tourism/images/PWS_gidl_wizard-3.png)

Starting from this empty description the user can specify all the needed elements by means of a tree editor.

![PWS_gidl_wizard-4](https://github.com/CHOReVOLUTION/IDRE/blob/master/experiments/smart-mobility-tourism/images/PWS_gidl_wizard-4.png)

The Figure shows the GIDL description of the service Personal Weather Stations. In particular, it contains an operation (named ItemService) with a complex type for the input message (named inputDataType) and a different one for the output message (named outputDataType). All the details about the GIDL description can be found at [services-gidl-descriptions](https://github.com/CHOReVOLUTION/IDRE/tree/master/experiments/smart-mobility-tourism/services-gidl-descriptions).

![PWS_gidl](https://github.com/CHOReVOLUTION/IDRE/blob/master/experiments/smart-mobility-tourism/images/PWS_gidl.png)

## Choreography Developer
A choreography developer exploits the **CHOReVOLUTION Studio** to model a choreography and to realize it. For this purpose the developer has to create a **CHOReVOLUTION Synthesis project**. The following are the steps to create a CHOReVOLUTION Synthesis project:

1. Start CHOReVOLUTION Studio, choose **File -> New -> CHOReVOLUTION Synthesis Project** and the CHOReVOLUTION synthesis project wizard is shown. Type the name of the project, e.g Smart Mobility and Tourism, the choreography name and the related choreography namespace. Leave the Use default location checkbox selected (as shown in the Figure 6.19). Note that for a proper choreography deployment description generation, the user must use the Java JDK and NOT the Java JRE.

![New_CHOReVOLUTION_Synthesis_Project_Wizard-1](https://github.com/CHOReVOLUTION/IDRE/blob/master/experiments/smart-mobility-tourism/images/New_CHOReVOLUTION_Synthesis_Project_Wizard-1.png)

2. Select the Synthesis Processor from the list of available Synthesis Processor by clicking Search and then click Next.

![New_CHOReVOLUTION_Synthesis_Project_Wizard-2](https://github.com/CHOReVOLUTION/IDRE/blob/master/experiments/smart-mobility-tourism/images/New_CHOReVOLUTION_Synthesis_Project_Wizard-2.png)

3. The next step allows to customize the default names of the project folders. Moreover, it allows to select the synthesis generation mode. The possible values are Source Code and Executable Artefacts.
Selecting the Source Code mode the IDRE returns the projects containing the source code of generated artefacts (BCs, SFs, As and CDs), whereas with selecting the Executable Artefacts mode the IDRE returns the generated artefacts in an executable format, i.e. WAR format. For this tutorial select the Source Code mode.

![New_CHOReVOLUTION_Synthesis_Project_Wizard-3](https://github.com/CHOReVOLUTION/IDRE/blob/master/experiments/smart-mobility-tourism/images/New_CHOReVOLUTION_Synthesis_Project_Wizard-3.png)

4. Click Finish and the Synthesis project is created and opened into the **CHOReVOLUTION Studio**. In the Project Explorer view, the user can quickly navigate the elements within the selected folder or file created, as shown in the Figure.

![Synthesis_Project-1](https://github.com/CHOReVOLUTION/IDRE/blob/master/experiments/smart-mobility-tourism/images/Synthesis_Project-1.png)

### Create a BPMN2 Choreography Diagram
The newly created Synthesis project contains a BPMN2 choreography diagram and an empty XML schema. The former represents a simple BPMN2 choreography containing only a choreography task, as shown in the Figure. The latter is used by the choreography developer to define the type of the messages exchanged by the participants involved in the choreography.

![Synthesis_Project-2](https://github.com/CHOReVOLUTION/IDRE/blob/master/experiments/smart-mobility-tourism/images/Synthesis_Project-2.png)

By using the palette on the right-hand side, the choreography developer can add all the needed BPMN2 choreography elements to model the final SMT choreography diagram. The SMT choreography specification (BPMN2 choreography diagram plus XML schema) can be found [here](https://github.com/CHOReVOLUTION/IDRE/tree/master/experiments/smart-mobility-tourism/choreography/bpmn).

![Synthesis_Project-3](https://github.com/CHOReVOLUTION/IDRE/blob/master/experiments/smart-mobility-tourism/images/Synthesis_Project-3.png)

### Generate the choreography-based system

Starting from the choreography specification (BPMN2 choreography diagram plus XML schema) the CHOReVOLUTION synthesis process can take place. It allows to generate the CHOReVOLUTION artifacts that are needed to implement the specified choreography. For this purpose, the choreography developer has to right-click on the BPMN2 choreography diagram, smartmobilitytourism.bpmn2, and then click on **CHOReVOLUTION Tools -> Start Synthesis Processor**.

![Synthesis_Process-1](https://github.com/CHOReVOLUTION/IDRE/blob/master/experiments/smart-mobility-tourism/images/Synthesis_Process-1.png)

* **Validation –** The first step of the CHOReVOLUTION Synthesis process is the validation of the choreography specification against the constraint imposed by the BPMN2 Specification.

![Synthesis_Process-2](https://github.com/CHOReVOLUTION/IDRE/blob/master/experiments/smart-mobility-tourism/images/Synthesis_Process-2.png)

* **Projection –** After the successful validation of the choreography specification, the CHOReVOLUTION Synthesis Processor generates a participant model for each choreography participant containing only the choreography flows that involve the considered participant, and then the CHOReVOLUTION Synthesis Processor Wizard is shown.

* **Selection –** The first step of the CHOReVOLUTION Synthesis Processor Wizard requires the choreography developer to select, for each choreography participant, its corresponding service/thing from the Service Inventory. Referring to the SMT choreography, the choreography developer has to select all the REST services published into the Service Inventory in Section [Service Provider](https://github.com/seagroup-univaq/CHOReVOLUTION-IDRE/wiki/User-Guide#Service-Provider).

![Synthesis_Process-selection](https://github.com/CHOReVOLUTION/IDRE/blob/master/experiments/smart-mobility-tourism/images/Synthesis_Process-selection.png)

* **Binding Components Generation -** 




