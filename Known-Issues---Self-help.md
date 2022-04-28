# Currently known issues in AMS

## SoapAPIValidationFailed 

#### Sample error message
Failed to create provider <provider name> for <server name>. Error: The provider settings validation operation has failed with code 'SoapAPIValidationFailed'. Possible Causes: The operation failed with error: 'Unable to reach the hostname: <host name>. Error occurred while validating SOAP client API calls for SAP system.'. Recommended Action: 'Please check the input hostname, instance number, and host file entries. Ensure that the SOAP web service methods are unprotected correctly.'.

#### Recommended actions
Validate whether you are able to reach the host by typing this on web browser: https://<IP>:50014/?wsdl, https://<shortname>:50014/?wsdl, https://<FQDN>:50014/?wsdl. 
Most likely you are using private DNS in your environemnt therefore you need to use FQDN. To resolve please recrate SAP NetWeaver provider by using FQDN.



## sapHanaConnectionFailed

#### Sample error message
Failed to create provider <provider name> for <server name>. Error: The provider settings validation operation has failed with code 'sapHanaConnectionFailed'. Possible Causes: The operation failed with error: 'Connection to SAP HANA Failed.'. Recommended Action: 'Please Update connection settings.'.

#### Recommended actions
Check port number, to do so please log into HANA and execute this command: SELECT DISTINCT (sql_port) FROM SYS.M_SERVICES WHERE SQL_PORT > 0.
Check HANA username and password. To resolve please recrate SAP HANA provider by using correct values of port, tenant, username and password. 



## Azure functions quota unavailable 

#### Sample error message
{"code":"DeploymentFailed",**"message":"At least one resource deployment operation failed. Please list deployment operations for details. Please see https://aka.ms/DeployOperations for usage details.","details":[{"code":"ArmOperationFailed","message":"\n      The Azure operation failed with code 'InternalSubscriptionIsOverQuotaForSku'.\n **  **Possible Causes: The operation failed with error: 'This region has quota of 1 instances for your subscription. Try selecting different region or SKU.** Please email AntCapLoop@microsoft.com for more information.'.\n      Recommended Action: Review the resource settings and retry the operation. If the issue persists, please create an issue here :- https://aka.ms/AAgc4fy.\n    "}]}

#### Recommended actions
Please open a support ticket from Azure portal and request for following Azure functions configuration: sku name name": "EP1", tier: "ElasticPremium", size: "EP1", family: "EP", capacity: 1. Wait to receive the capacity and then re-deploy AMS. 

<img width="561" alt="image" src="https://user-images.githubusercontent.com/33844181/165194224-a4b2d283-4bb0-4b21-8efb-5c5b985a5c2d.png">


## Cannot find new version of Azure Monitor for SAP solutions.  

#### Problem replication  
<img width="773" alt="image" src="https://user-images.githubusercontent.com/33844181/162500982-ce628a58-b778-44f3-b50b-4d30fc2590c9.png">


#### Recommended actions
Please use https://aka.ms/amsprod.

<img width="560" alt="image" src="https://user-images.githubusercontent.com/33844181/162501250-a9d3088d-1f53-4a96-8f72-2b4a7b9a2424.png">



## Not able to delete Azure Monitor Alerts 

#### Recommended actions
To solve this issue, please follow the steps:
* Go to the resource group for AMS,
* Then in the left panel select "Locks".
* On this page remove the lock, to remove this lock you might require contributor or Admin access to subscription. After this step, you will be        able to remove the alert rule.
