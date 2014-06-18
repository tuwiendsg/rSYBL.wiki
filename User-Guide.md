# R-SYBL Deployment & Configuration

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

* 	The main plugin class implementing MonitoringInterface needs to be specified in the _config.properties_ file:

          MonitoringPlugin =  at.ac.tuwien.dsg.rSybl.dataProcessingUnit.monitoringPlugins.melaPlugin.MELA_API

          MonitoringServiceURL = http://MELA_HOST_IP:MELA_HOST_PORT/MELA/REST_WS

* The user should consult the configurations needed for running MELA on the MELA <a href="https://github.com/tuwiendsg/MELA/wiki">wiki</a>.

***

## Enforcement Plugin Configuration
Current version of rSYBL has the following plugins:
* OpenStack, for your OpenStack-based private cloud
* Flexiant, for controlling your application with rSYBL on <a href="www.flexiant.com">Flexiant</a> cloud, using <a href="http://www.flexiant.com/flexiant-cloud-orchestrator/">FCO</a> for controlling resources.
* DryRun, for testing purposes. It outputs the actions rSYBL would like to enforce, without further enforcement.

The OpenStack enforcement plugin needs to be specified in _config.properties_ 

      EnforcementPlugin =  at.ac.tuwien.dsg.rSybl.cloudInteractionUnit.enforcementPlugins.openstack.EnforcementOpenstackAPI 

      CertificateName= e.g., mycert - The name of the certificate used 

      CertificatePath=e.g., config/mycert.pem - The path towards the certificate

      CloudAPIType = e.g., openstack-nova -  Type of the cloud middleware used

      CloudAPIEndpoint= e.g., in this case DSG local cloud 	 http://openstack.infosys.tuwien.ac.at:5000/v2.0 - Endpoint for accessing the cloud infrastructure

      CloudUser= e.g., georgiana.copil - Username for accessing cloud infrastructure 

      CloudPassword= e.g., georgianaPassword - Password for accessing cloud infrastructure  

The Flexiant enforcement plugin needs to be specified in _config.properties_ 

      EnforcementPlugin =  at.ac.tuwien.dsg.rSybl.cloudInteractionUnit.enforcementPlugins.flexiant.EnforcementFlexiantAPI

      UserEmailAddress = x@domain.com - Email address of Flexiant user

      ApiUserName=x@domain.com - User name of Flexiant user (usually matches e-mail address)

      CustomerUUID =XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX - customer UUID on the FCO platform, can be obtained from user interface -> settings

      Password =georgianaPassword - your password on Flexiant cloud

      ENDPOINT_ADDRESS_PROPERTY=https://api.sd1.flexiant.net:4442  -current endpoint exposed by Flexiant

      VdcUUID=XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX - the virtual datacenter where your application will be deployed & controlled

      DefaultProductOfferUUID=XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX - the default type of VM which you would like to start (e.g., 886ae014-0613-3cc8-a790-16251471e624)

      DeploymentInstanceUUID=XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX - the deployment instance to which the resources will be added

      ClusterUUID=XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX - the current cluster where the application is deployed

      NetworkUUID=XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX - the network which the application is using

      SSHKey=XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX - the UUID of the ssh key with which the VMs need to start (in case one needs passwordless access to them)

The DryRun enforcement plugin, used for testing purposes, needs to be specified in _config.properties_ 

      EnforcementPlugin =  at.ac.tuwien.dsg.rSybl.cloudInteractionUnit.enforcementPlugins.dryRun.DryRunEnforcementAPI



## Application Specific Configurations

The application-specific configuration can be sent to the rSYBL in three ways, depending on the information structure.


### REST-WS-based Configuration

For these configurations, rSYBL needs to be deployed and started (see steps below)

#### _XML-based configuration_
For configuring rSYBL using its predefined, simple XML descriptions, the rSYBL service exposes the following web methods to be called in this order:

1. **prepareControl(cloudServiceID)** (PUT method, accepting xml/application)- prepare cloudServiceID cloud service for control

1. **serviceDescription(descriptionInfo)** (PUT method, accepting xml/application) - example of such a description is available <a href="https://raw.githubusercontent.com/tuwiendsg/rSYBL/master/rSYBL-control-service-pom/rSYBL-analysis-engine/src/main/resources/config/serviceDescription.xml">here</a> and is described on the rSYBL <a href="http://www.infosys.tuwien.ac.at/research/viecom/SYBL">webpage</a>.

1. **serviceDeployment(deploymentInfo)** (PUT method, accepting xml/application) - example of such a description is available <a href="https://github.com/tuwiendsg/rSYBL/blob/master/rSYBL-control-service-pom/rSYBL-analysis-engine/src/main/resources/config/newDeploymentDescription.xml">here</a> and is described on the rSYBL <a href="http://www.infosys.tuwien.ac.at/research/viecom/SYBL">webpage</a>.
 
1. _Optional_: **metricsCompositionRules(metricsCompositionRules)** (PUT method, accepting xml/application) - example of such a description is available <a href="https://github.com/tuwiendsg/rSYBL/blob/master/rSYBL-control-service-pom/rSYBL-analysis-engine/src/main/resources/config/compositionRules.xml">here</a> and is described on the MELA <a href="tuwiendsg.github.io/MELA">webpage</a>.

1. _Optional_: **elasticityCapabilitiesEffects(elasticityCapabilitiesEffects)** (PUT method, accepting json/application) - example of such a description is available <a href="https://github.com/tuwiendsg/rSYBL/blob/master/rSYBL-control-service-pom/rSYBL-analysis-engine/src/main/resources/config/effects.json">here</a> and is described on the rSYBL <a href="http://www.infosys.tuwien.ac.at/research/viecom/SYB">webpage</a>.

1. **startControl(cloudServiceID)** (PUT method, accepting xml/application)- start cloudServiceID cloud service control

1. When done, gracefully shut down rSYBL control service: **stopControl(cloudServiceID)** (PUT method, accepting xml/application)- stop cloudServiceID cloud service control

1. During runtime, replace existing requirements: **replaceRequirements(cloudServiceID,cloudServiceRequirements)** (PUT method, accepting xml/application)- replace existing requirements with others cloudServiceID cloud service control

Note: We offer examples of the needed sequence of calls in order to successfully initialize the control for a cloud service, both multi-cloud and single cloud <a href="https://github.com/tuwiendsg/rSYBL/tree/master/rSYBL-control-service-pom/rSYBL-client/rSYBL%20Python%20clients">here</a>.

#### _TOSCA based_ - in alpha version

For the internal-module based configuration, the rSYBL service exposes a web method called setApplicationDescriptionInfoInternalModel which has as parameter the TOSCA description, including the elasticity requirements injected in the TOSCA description at the necessary level (e.g. entire cloud service, topology/sub-topology level).
### File-based configuration

* 	The cloud service needs to be described, following the structure in the serviceDescription.xml(\analysis-engine\src\main\resources\config) example based on service units and service topologies.
SYBL supports elasticity requirements specified either through XML descriptions.

*  Elasticity requirements can be specified in an XML either separately (see ElasticityRequirementsSpecification.xml from analysisEngine\src\main\resources) or integrated in the service description file (as for the serviceDescription.xml). If specified in separate XML description file, this needs to be stated in the config file of the Control Service (SYBLDirectives = ./config/ElasticityRequirementsSpecification.xml).  

* 	The deployment description path (association between service units and snapshots, for being able to scale out when necessary) -  DeploymentDescriptionPath (e.g. config/deploymentDescription.xml)

***
## Deployment
For deploying and starting rSYBL, there are two options:

1. Deploy the war artifact generated by the rSYBL-analysis-engine component in an existing Web Server (e.g., Tomcat)

2. Start the executable war artifact which also contains the web server

3. Run rSYBL-service which can be found on the root of rSYBL repo (this works in Linux-based systems)

_Note: in case Java version is less than 7, the following jvm options are needed -Djsse.enableSNIExtension=false -Djavax.xml.bind.JAXBContext=com.sun.xml.internal.bind.v2.ContextFactory_

<a id="multiCloud"></a>
## Multiple enforcement mechanisms/ Multi-cloud control configuration

rSYBL can control services which have different service parts (e.g., service topologies/composite components) deployed on different cloud providers. Moreover, rSYBL can also use user-defined control, which can be defined following the steps in the next section, in order to control cloud services.

An example of a client which follows this entire lifecycle, with two clouds, as presented in the figure below, is available <a href="https://github.com/tuwiendsg/rSYBL/tree/master/rSYBL-control-service-pom/rSYBL-client/rSYBL%20Python%20clients/multipleEnforcementMechanisms_multiCloud/lifecycle.py">here</a>. The description of the cloud service together with its requirements stays the same, for the case the cloud service is deployed on two clouds with similar functionalities. 
***
<figure>
<img src="https://raw.githubusercontent.com/tuwiendsg/rSYBL/master/multi-cloudExample.jpg?raw=true" width="700px" >
 <figcaption> User interaction with rSYBL</figcaption>
</figure>
***
The configuration of enforcement mechanisms for the case above is (complete config file available <a href="https://github.com/tuwiendsg/rSYBL/blob/master/rSYBL-control-service-pom/rSYBL-client/rSYBL%20Python%20clients/config_multiCloud.properties">here</a>):

`MultipleEnforcementPlugins = flexiant:at.ac.tuwien.dsg.rSybl.cloudInteractionUnit.enforcementPlugins.flexiant.EnforcementFlexiantAPI, openstack:at.ac.tuwien.dsg.rSybl.cloudInteractionUnit.enforcementPlugins.openstack.EnforcementOpenstackAPI
`
This way, we say that we will refer to the EnforcementFlexiantAPI as flexiant, and to EnforcementOpenstackAPI as openstack, and we will use them both. 

However, there are some differences in terms of effects description and deployment description. The first one is that when specifying capabilities of different nodes, one needs to specify which enforcement mechanism comes from which plugin:

<lala>

<DeploymentUnit serviceUnitID="EventProcessingServiceUnit" 
defaultFlavor="m1.tiny" defaultImage="d279e72d-4bba-3c7f-8330-9ad4d29e8dfe">

	<AssociatedVM IP="109.231.122.250" UUID="131627fe-d5f3-3518-8bf5-7d16a932df8c"/>

	<AssociatedVM IP="109.231.122.251" UUID="9c99d99b-b2c4-30ee-a87f-67e7370291ad"/>	

	<ElasticityCapability Name="flexiant.scaleIn"/>

	<ElasticityCapability Name="flexiant.scaleOut"/>

</DeploymentUnit>

<DeploymentUnit serviceUnitID="DataNodeServiceUnit" 
defaultFlavor="m1.tiny" defaultImage="728a8bfc-2af7-4e8c-a782-05e292deef81" >

	<AssociatedVM IP="10.99.0.91"/>

	<ElasticityCapability Name="openstack.scaleIn"/>

	<ElasticityCapability Name="openstack.scaleOut"/>

</DeploymentUnit>

</lala>

The description above is normally introduced not by the user, but by the deployment/configuration framework (e.g., SALSA) as the deployment should be done automatically.

The second difference from simple single-cloud deployment is that when specifying the effects, one needs to also describe the cloud provider on which these effects actually occur:

<lala>

"scaleout":{

		"openstack.scaleOutEffectForDataNode": {

			"targetUnit":"DataNodeServiceUnit",

			"effects":{

				"DataNodeServiceUnit": {

						"cpuUsage":-30.0,

						"cost":0.12

						},

				"DataControllerServiceUnit": {

						"cpuUsage":-30.0

						},

				"DataEndServiceTopology": {

						"cpuUsage":-30.0

						}

					}

					},

		"flexiant.scaleOutEffectForEventProcessingServiceUnit": {

			"targetUnit":"EventProcessingServiceUnit",

			"effects":{

				"EventProcessingServiceUnit": {

						"cpuUsage":-40.0,

						"responseTime":-1000.0,

						"throughput":200,

						"cost":0.12

						},

				"EventProcessingServiceTopology": {

						"cpuUsage":-20.0,

						"responseTime":-1000.0,

						"throughput":200,

						"cost":0.12

						}

					}

					}

		},
</lala>

## Development Guide
For customizing r-SYBL in what Monitoring and Enforcement is concerned, the following steps need to be followed. 

For creating new plugins, an API of the plugin needs to implement the MonitoringInterface and respectively EnforcementInterface.  The basic metrics and actions appear by name, while the ones which are specific to the applications/plugins are to be interfaced through getMetric and enforceAction actions.
Moreover, the needed configuration data needs to be added and processed from the config file of the Analysis Engine, which is the main module of rSYBL tool. 

After adding new plugins, the rSYBL tool needs to be recompiled and re-deployed, and these plugins need to be specified in _config.properties_ and associated, in the case of the enforcement plugin, in the deployment description, with the node (e.g., service unit, service topology) which exposes this implemented capability. 