# R-SYBL System Configuration

***
rSYBL exposes a RESTful API for interaction with the users, the lifecycle of an interaction being presented below, the service being produced by rSYBL Analysis component
***
<figure>
<img src="https://github.com/tuwiendsg/rSYBL/blob/master/lifecycle.jpg?raw=true" width="700px" >
 <figcaption> User interaction with rSYBL</figcaption>
</figure>
***

## Monitoring Plugin Configuration

### Ganglia Plugin 			
For working with simple ganglia plugin some information has to be specified:

*  The ganglia plugin class needs to be specified in the config file (MonitoringPlugin = at.ac.tuwien.dsg.sybl.monitorandenforcement.monitoringPlugins.gangliaMonitoring.MonitoringGangliaAPI)

* Ganglia IP needs to be specified in the config file 

* Ganglia Port needs to be specified in the config file 

### MELA Plugin 

* 	The main plugin class implementing MonitoringInterface needs to be specified in the config file (MonitoringPlugin = at.ac.tuwien.dsg.mela.apis.javaAPI.MELA_API)

* 	ACCESS_MACHINE_IP needs to be specified (a machine having ganglia installed with the same port as the rest of the application)

* GANGLIA_PORT needs to be specified

***

## Enforcement Plugin Configuration

The OpenStack plugin class needs to be specified in the config file (EnforcementPlugin =  at.ac.tuwien.dsg.sybl.monitorandenforcement.enforcementPlugins.openstack.EnforcementOpenstackAPI)   
Some basic information need to be specified for being able to connect to the cloud for enforcing actions:

*	The name of the certificate used - CertificateName

* 	The path towards the certificate - CertificatePath

* 	Type of the cloud middleware used - CloudAPIType (in this case openstack-nova)

* 	Endpoint for accessing the cloud infrastructure - CloudAPIEndpoint (in this case DSG local 
cloud 	 http://openstack.infosys.tuwien.ac.at:5000/v2.0)

* 	Username for accessing cloud infrastructure - CloudUser

* 	Password for accessing cloud infrastructure – CloudPassword

## Application Specific Configurations

The application-specific configuration can be sent to the rSYBL in three ways, depending on the information structure.

### File-based configuration

* 	The cloud service needs to be described, following the structure in the serviceDescription.xml(\analysis-engine\src\main\resources\config) example based on service units and service topologies.
SYBL supports elasticity requirements specified either through XML descriptions.

*  Elasticity requirements can be specified in an XML either separately (see ElasticityRequirementsSpecification.xml from analysisEngine\src\main\resources) or integrated in the service description file (as for the serviceDescription.xml). If specified in separate XML description file, this needs to be stated in the config file of the Control Service (SYBLDirectives = ./config/ElasticityRequirementsSpecification.xml).  

* 	The deployment description path (association between service units and snapshots, for being able to scale out when necessary) -  DeploymentDescriptionPath (e.g. config/deploymentDescription.xml)

### Runtime-based Configuration

1. _Internal module based configuration_

For the internal-module based configuration, the rSYBL service exposes a web method called setApplicationDescriptionInfoInternalModel which has the following parameters:
* the cloud service descriptor, XML description, received as String (see for example the content of the file serviceDescription.xml described in 2.1)
* the elasticity requirements which have not been added to the description of the cloud service, in XML form
* the deployment descriptor, XML description, received as String (see for example the content of the deploymentDescriptor.xml file discussed above)

2 _TOSCA based configuration_

For the internal-module based configuration, the rSYBL service exposes a web method called setApplicationDescriptionInfoInternalModel which has as parameter the TOSCA description, including the elasticity requirements injected in the TOSCA description at the necessary level (e.g. entire cloud service, topology/sub-topology level).

***

## Development Guide
For customizing r-SYBL in what Monitoring and Enforcement is concerned, the following steps need to be followed. 

For creating new plugins, an API of the plugin needs to implement the MonitoringInterface and respectively EnforcementInterface.  The basic metrics and actions appear by name, while the ones which are specific to the applications/plugins are to be interfaced through getMetric and enforceAction actions.
Moreover, the needed configuration data needs to be added and processed from the config file of the Analysis Engine, which is the main module of rSYBL tool. 
After adding new plugins, the rSYBL tool needs to be recompiled and re-deployed.