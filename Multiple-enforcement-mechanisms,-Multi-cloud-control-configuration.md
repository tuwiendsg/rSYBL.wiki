rSYBL can control services which have different service parts (e.g., service topologies/composite components) deployed on different cloud providers. Moreover, rSYBL can also use user-defined control, which can be defined following the steps in the next section, in order to control cloud services.

An example of a client which follows this entire lifecycle, with two clouds, as presented in the figure below, is available <a href="https://github.com/tuwiendsg/rSYBL/tree/master/rSYBL-control-service-pom/rSYBL-client/rSYBL%20Python%20clients/multipleEnforcementMechanisms_multiCloud/lifecycle.py">here</a>. The description of the cloud service together with its requirements stays the same, for the case the cloud service is deployed on two clouds with similar functionalities. 
***
<figure>
<img src="https://raw.githubusercontent.com/tuwiendsg/rSYBL/master/docs/multi-cloudExample.jpg?raw=true" width="700px" >
 <figcaption> User interaction with rSYBL</figcaption>
</figure>
***
The configuration of enforcement mechanisms for the case above is (complete config file available <a href="https://github.com/tuwiendsg/rSYBL/blob/master/rSYBL-control-service-pom/rSYBL-client/rSYBL%20Python%20clients/config_multiCloud.properties">here</a>)

MultipleEnforcementPlugins = flexiant:at.ac.tuwien.dsg.rSybl.cloudInteractionUnit.enforcementPlugins.flexiant.EnforcementFlexiantAPI, openstack:at.ac.tuwien.dsg.rSybl.cloudInteractionUnit.enforcementPlugins.openstack.EnforcementOpenstackAPI

This way, we say that we will refer to the EnforcementFlexiantAPI as flexiant, and to EnforcementOpenstackAPI as openstack, and we will use them both. 

However, there are some differences in terms of effects description and deployment description. The single difference, next to adding extra plugins in config.properties, is that when specifying capabilities of different nodes, one needs to specify which enforcement mechanism comes from which plugin:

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


The description above is normally introduced not by the user, but by the deployment/configuration framework (e.g., SALSA) as the deployment should be done automatically.