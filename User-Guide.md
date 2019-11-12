This section describes the \chorevolution IDRE at work on realizing a choreography in the [Smart Mobility and Tourism (SMT)](https://github.com/CHOReVOLUTION/IDRE/wiki/Smart-Mobility-and-Tourism) domain. This choreography is used to show the realization of a choreography-based system by highlighting the roles played by the three types of users of the **CHOReVOLUTION IDRE**.

## Service Provider 
A service provider uses the IDRE in order to publish the description models of the services into the Service Inventory. The IDRE allows to deal with the heterogeneity of the services involved in a choreography. To this extent, it provides a uniform description for any service or thing, given by means of the [Generic Interface Description Language (GIDL)](https://hal.inria.fr/tel-01592623v2/document) or the [WSDL](https://www.w3.org/TR/wsdl20-primer) in case of SOAP services. GIDL supports interface description for any kind of possible services (e.g., REST services) and thing. The published services are selected in order to play the participants roles of a choreography. Then, the next phases will use the services models to synthesize the additional software artefacts (i.e., BCs, SFs, CDs, As) of the choreography.

Referring to the SMT choreography, the service provider has to create a Service/Thing project inside the **CHOReVOLUTION Studio** by using a GIDL description for the following services:
**Journey Planner**, **Parking**, **Traffic**, **Public Transportation**, **Personal Weather Stations**, **Poi** and **News**. Thus the service provider has to specify them. To allow the reader to replicate all the steps of this tutorial, all the needed services descriptions can be found in the folder [services-gidl-descriptions](https://github.com/CHOReVOLUTION/IDRE/tree/master/experiments/smart-mobility-tourism/services-gidl-descriptions). The steps, for publishing the services into the service inventory, are described only for the Personal Weather Stations service. The same steps apply to the remaining services. Moreover, the publishing of the services into the service inventory can be automatized by executing the [publish-services-into-serviceinventory](https://github.com/CHOReVOLUTION/IDRE/tree/master/experiments/smart-mobility-tourism/publish-services-into-serviceinventory) through the command `mvn exec:java@gidl`.

### Create a CHOReVOLUTION Service/Thing Project
To create a CHOReVOLUTION Service/Thing project, in the CHOReVOLUTION Studio, choose **File -> New -> CHOReVOLUTION Service/Thing Project**, as shown in the Figure.

![New_CHOReVOLUTION_Service-Thing_Project](https://github.com/CHOReVOLUTION/IDRE/blob/master/experiments/smart-mobility-tourism/images/New_CHOReVOLUTION_Service-Thing_Project.png)

Next, a wizard is shown which asks you for the CHOReVOLUTION Service/Thing project settings:
1. In the Project name field, type the name of the project, e.g. **PersonalWeatherStation**. Leave
the **_Use default location_** checkbox selected (as shown in the Figure). Click Next.

![New_CHOReVOLUTION_Service-Thing_Project_Wizard-1](https://github.com/CHOReVOLUTION/IDRE/blob/master/experiments/smart-mobility-tourism/images/New_CHOReVOLUTION_Service-Thing_Project_Wizard-1.png)

2. Select General Interface Description Language item and click Finish.

![New_CHOReVOLUTION_Service-Thing_Project_Wizard-2](https://github.com/CHOReVOLUTION/IDRE/blob/master/experiments/smart-mobility-tourism/images/New_CHOReVOLUTION_Service-Thing_Project_Wizard-2.png)

The project is created and opened in the IDE. In the Package Explorer view, the user can quickly navigate between the elements within the selected folder or file created, as shown in the Figure.

![Personal_Weather_Stations_Service-Thing_project](https://github.com/CHOReVOLUTION/IDRE/blob/master/experiments/smart-mobility-tourism/images/Personal_Weather_Stations_Service-Thing_project.png)
