Offered API
<table style="width:100%">
  <tr>
    <th style="width: 15%;">Method Name</th>
    <th style="width: 10%;">Type</th> 
    <th>Input type</th>
<th>Output type</th>
<th>Description</th>
  </tr>
<tr>
    <td style="width: 15%;">/{id}/prepareControl</td>
    <td style="width: 10%;">PUT</td> 
    <td style="width: 10%;">application/xml</td>
      <td style="width: 10%;">-</td>
<td style="width: 65%;">Sets the rSYBL controller in "prepare mode", for receiving all the necessary information for control.</td>
  </tr>
<tr>
    <td style="width: 15%;">/{id}/description/tosca</td>
    <td style="width: 10%;">PUT</td> 
    <td style="width: 10%;">application/xml</td>
      <td style="width: 10%;">-</td>
<td style="width: 65%;">Sends to rSYBL the TOSCA description of service with ID id</td>
  </tr>
<tr>
    <td style="width: 15%;">/{id}/description</td>
    <td style="width: 10%;">PUT</td> 
    <td style="width: 10%;">application/xml</td>
      <td style="width: 10%;">-</td>
<td style="width: 65%;">Sets rSYBL specific application structural description (e.g., <a href="https://raw.githubusercontent.com/tuwiendsg/rSYBL/master/starting%20rSYBL/rSYBL%20Python%20clients/multipleEnforcementMechanisms_multiCloud/cassandraApplicationDescriptionWithRequirements.xml">here</a> ) for service with ID id. When this is sent TOSCA description is not needed.</td>
  </tr>
<tr>
    <td style="width: 15%;">/{id}/deployment</td>
    <td style="width: 10%;">PUT</td> 
    <td style="width: 10%;">application/xml</td>
      <td style="width: 10%;">-</td>
<td style="width: 65%;">Sets current service deployment description for service with ID id (e.g., <a href="https://raw.githubusercontent.com/tuwiendsg/rSYBL/master/starting%20rSYBL/rSYBL%20Python%20clients/multipleEnforcementMechanisms_multiCloud/newDeploymentDescription.xml">here</a>). </td>
  </tr>
<tr>
    <td style="width: 15%;">/{id}/elasticityCapabilitiesEffects</td>
    <td style="width: 10%;">PUT</td> 
    <td style="width: 10%;">application/json</td>
      <td style="width: 10%;">-</td>
<td style="width: 65%;">Sets effects expected for primitive operations in JSON format (e.g., <a href="https://raw.githubusercontent.com/tuwiendsg/rSYBL/master/starting%20rSYBL/rSYBL%20Python%20clients/multipleEnforcementMechanisms_multiCloud/effects.json">here</a>) for service with ID id.</td>
  </tr><tr>
    <td style="width: 15%;">/{id}/compositionRules</td>
    <td style="width: 10%;">PUT</td> 
    <td style="width: 10%;">application/xml</td>
      <td style="width: 10%;">-</td>
<td style="width: 65%;">Sets composition rules for service metrics in MELA-specific XML format (e.g., <a href="https://raw.githubusercontent.com/tuwiendsg/rSYBL/master/starting%20rSYBL/rSYBL%20Python%20clients/multipleEnforcementMechanisms_multiCloud/compositionRules.xml">here</a>) for service with ID id.</td>
  </tr>

<tr>
    <td style="width: 15%;">/{id}/startControl</td>
    <td style="width: 10%;">PUT</td> 
    <td style="width: 10%;">application/xml</td>
      <td style="width: 10%;">-</td>
<td style="width: 65%;">Starts the control for the service with ID id.</td>
  </tr>
<tr>
    <td style="width: 15%;">/{id}/startControlOnExisting</td>
    <td style="width: 10%;">PUT</td> 
    <td style="width: 10%;">application/xml</td>
      <td style="width: 10%;">-</td>
<td style="width: 65%;">Starts the control on the service with ID id, which is already deployed and monitored.</td>
  </tr>
<tr>
    <td style="width: 15%;">/{id}/stopControl</td>
    <td style="width: 10%;">PUT</td> 
    <td>application/xml</td>
      <td style="width: 10%;">-</td>
<td style="width: 65%;">Stops the control (equivalent with a pause in control, for when the service is manually modified).</td>
  </tr>
<tr>
    <td style="width: 15%;">/{id}</td>
    <td style="width: 10%;">DELETE</td> 
    <td style="width: 10%;">-</td>
      <td style="width: 10%;">-</td>
<td style="width: 65%;">De-registers from rSYBL and MELA, and <i>undeploys</i> from the cloud the service with ID id.</td>
  </tr><tr>
    <td style="width: 15%;">/managedService/{id}</td>
    <td style="width: 10%;">DELETE</td> 
    <td style="width: 10%;">-</td>
      <td style="width: 10%;">-</td>
<td style="width: 65%;">De-registers from rSYBL and MELA service with ID id (does NOT undeploy) from the cloud. </td>
  </tr>


  <tr>
    <td style="width: 15%;">/{id}/onDemandControl/unhealthy</td>
    <td style="width: 10%;">PUT</td> 
    <td style="width: 10%;">plain/txt</td>
      <td style="width: 10%;">-</td>
<td style="width: 65%;">Triggers health fix (recursive restart in top-down mode) for service with ID id, for service part sent as parameter (in the method body).</td>
  </tr>

<tr>
    <td style="width: 15%;">/{id}/startTEST</td>
    <td style="width: 10%;">PUT</td>
    <td style="width: 10%;">application/xml</td> 
      <td style="width: 10%;">-</td>
<td style="width: 65%;">Starts the rSYBL controller in testing mode</td>
  </tr><tr>
    <td style="width: 15%;">/{id}/{servicePartID}/testElasticityCapability/{capabilityID}</td>
    <td style="width: 10%;">PUT</td> 
    <td style="width: 10%;">application/xml</td>
      <td style="width: 10%;">-</td>
<td style="width: 65%;">Enforces, for service with ID id, capability with capabilityID for service part with servicePartID.</td>
  </tr><tr>
    <td style="width: 15%;">/{id}/{servicePartID}/testElasticityCapability/{pluginID}/{capabilityID}</td>
    <td style="width: 10%;">PUT</td> 
    <td style="width: 10%;">application/xml</td>
      <td style="width: 10%;">-</td>
<td style="width: 65%;">Enforces, for service with ID id, capability with capabilityID for service part with servicePartID, by using a specific enforcement plugin of rSYBL, with ID pluginID.</td>
  </tr>

<tr>
    <td style="width: 15%;">/{id}/description</td>
    <td style="width: 10%;">GET</td> 
    <td style="width: 10%;">-</td>
      <td style="width: 10%;">application/xml</td>
<td style="width: 65%;">Gets current application structural description used, in rSYBL specific format (e.g., <a href="https://raw.githubusercontent.com/tuwiendsg/rSYBL/master/starting%20rSYBL/rSYBL%20Python%20clients/multipleEnforcementMechanisms_multiCloud/cassandraApplicationDescriptionWithRequirements.xml">here</a> )</td>
  </tr>
<tr>
    <td style="width: 15%;">/{id}/elasticityRequirements/xml</td>
    <td style="width: 10%;">GET</td> 
    <td style="width: 10%;">-</td>
      <td style="width: 10%;"> application/xml</td>
<td style="width: 65%;">Returns elasticity requirements for the service with ID id, in XML format.</td>
  </tr>
<tr>
    <td style="width: 15%;">/{id}/elasticityRequirements/plain</td>
    <td style="width: 10%;">GET</td> 
    <td style="width: 10%;">-</td>
      <td style="width: 10%;">text/plain</td>
<td style="width: 65%;">Returns elasticity requirements for the service with ID id, in SYBL format.</td>
  </tr>
<tr>
    <td style="width: 15%;">/{id}/structuralData/json"</td>
    <td style="width: 10%;">GET</td> 
    <td style="width: 10%;">-</td>
      <td style="width: 10%;">application/json</td>
<td style="width: 65%;">Returns the service structural description in JSON format.</td>
  </tr><tr>
    <td style="width: 15%;">elasticservices</td>
    <td style="width: 10%;">GET</td> 
    <td style="width: 10%;">-</td>
      <td style="width: 10%;">text/plain</td>
<td style="width: 65%;">Returns the ids of all currently controlled services, separated by ','.</td>
  </tr>

<tr>
    <td style="width: 15%;">/{id}/deployment</td>
    <td style="width: 10%;">POST</td> 
    <td style="width: 10%;">application/xml</td>
      <td style="width: 10%;">-</td>
<td style="width: 65%;">Modifies current service deployment description for service with ID id (e.g., <a href="https://raw.githubusercontent.com/tuwiendsg/rSYBL/master/starting%20rSYBL/rSYBL%20Python%20clients/multipleEnforcementMechanisms_multiCloud/newDeploymentDescription.xml">here</a>).</td>
  </tr>

<tr>
    <td style="width: 15%;">/{id}/description</td>
    <td style="width: 10%;">POST</td> 
    <td style="width: 10%;">application/xml</td>
      <td style="width: 10%;">-</td>
<td style="width: 65%;">Modifies for service with ID id, the service description which is sent in the body of this call.</td>
  </tr>
<tr>
    <td style="width: 15%;">/{id}/compositionRules</td>
    <td style="width: 10%;">POST</td> 
    <td style="width: 10%;">application/xml</td>
      <td style="width: 10%;">-</td>
<td style="width: 65%;">Modifies composition rules for service with ID id (i.e., old ones are being replaced with the new ones sent in the message body). </td>
  </tr>
<tr>
    <td style="width: 15%;">/{id}/elasticityRequirements/xml</td>
    <td style="width: 10%;">POST</td> 
    <td style="width: 10%;">application/xml</td>
      <td style="width: 10%;">-</td>
<td style="width: 65%;">Modifies elasticity requirements for the service with ID id, with the ones received. The received requirements are for this method in XML format.</td>
  </tr>


<tr>
    <td style="width: 15%;">/{id}/elasticityCapabilitiesEffects</td>
    <td style="width: 10%;">POST</td> 
    <td style="width: 10%;">application/json</td>
      <td style="width: 10%;">-</td>
<td style="width: 65%;"> Modifies elasticity capabilities effects for service with ID id, with the ones sent in JSON format.</td>
  </tr>
<tr>
    <td style="width: 15%;">/{id}/replaceRequirements/plain</td>
    <td style="width: 10%;">POST</td> 
    <td style="width: 10%;">text/plain</td>
      <td style="width: 10%;">-</td>
<td style="width: 65%;">Replaces elasticity requirements for service with ID id with the ones received in SYBL format.</td>
  </tr>
</table>