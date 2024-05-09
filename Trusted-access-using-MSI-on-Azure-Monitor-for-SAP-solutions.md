One of the challenges for customers is that the key vault and storage account that are created as part of the Azure Monitor for SAP solutions Managed Resource Group have their public access enabled. Customers want to disable this public access to be security compliant, but blocking the public access on these resources can lead to functional issues within AMS.
With this feature, you can use the system-assigned identity of the Azure Monitor for SAP solutions resource and our service will use trusted access mode to interact with the key vault and storage account. With this, you can then block public access and only allow traffic from AMS subnet on your key vault and storage account in AMS managed resource group.
This feature provides more security and control over your AMS resources, as you can limit the access to the key vault and storage account to the AMS service and subnet only and prevent any unauthorized or malicious access from outside.
# Prerequisites and steps to enable trusted access using MSI
To use the trusted access using MSI feature, you need to meet the following prerequisites and follow the steps below:
1.	Register for the preview feature: You need to register for the following preview feature in your Azure subscription: AMSPreviewFeaturesAccess. Refer [Set up preview features in Azure subscription - Azure Resource Manager | Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/preview-features?tabs=azure-portal). You can also use the Azure PowerShell commands to do this. 
2.	Add the service endpoints to AMS subnet: You need to add the following service endpoints to the AMS subnet: Microsoft.KeyVault and Microsoft.Storage. Refer [Tutorial: Restrict access to PaaS resources with service endpoints - Azure portal | Microsoft Learn](https://learn.microsoft.com/en-us/azure/virtual-network/tutorial-restrict-network-access-to-resources)
3.	Migrate to Dedicated app service plan: [Follow steps here](https://github.com/Azure/Azure-Monitor-for-SAP-solutions-preview/wiki/_new#_Cost_optimization_using)
# Steps to follow while creating new AMS
* Use this link https://aka.ms/amsdedicatedskuandmsi 
* Login to the Azure portal using the above link and create a new Azure Monitor for SAP solutions resource.
* Fill in the required fields, such as the name, description etc.
* Under the Identity section, select Enable System Assigned Managed Identity.
![image](https://github.com/Azure/Azure-Monitor-for-SAP-solutions-preview/assets/11134463/8e0ced96-faae-45da-a8c9-13a98ccd76a5)

* Click on Save to create the monitor instance.
* Migrate to Dedicated app service plan: [Follow steps here](https://github.com/Azure/Azure-Monitor-for-SAP-solutions-preview/wiki/_new#_Cost_optimization_using)
* Create all the providers that are needed.

# Steps to follow for existing AMS
* Use this link https://aka.ms/amsdedicatedskuandmsi Log in to the Azure portal and navigate to your Azure Monitor for SAP solutions resource.
* Add Microsoft.KeyVault and Microsoft.Storage service endpoints to AMS Subnet. Refer [Tutorial: Restrict access to PaaS resources with service endpoints - Azure portal | Microsoft Learn](https://learn.microsoft.com/en-us/azure/virtual-network/tutorial-restrict-network-access-to-resources)
* Go to the identity tab and enable the system assigned identity and wait for the operation to complete and monitor should be in succeeded state after the operation.
![image](https://github.com/Azure/Azure-Monitor-for-SAP-solutions-preview/assets/11134463/45e1c1ec-7f85-4508-bba9-8c121901fcd4)

*  This step will automatically enable private end points for keyvault. To enable private endpoints for storage accounts, [follow the steps provided](https://github.com/Azure/Azure-Monitor-for-SAP-solutions-preview/wiki/_new#_Disable_public_access).

## Troubleshooting
* In case during assigning an identity to existing monitor if operation is not succeeded and monitor is in failed state.
* Please check if following service endpoints are added to AMS subnet and add them.Microsoft.KeyVault and Microsoft.Storage [Tutorial: Restrict access to PaaS resources with service endpoints - Azure portal | Microsoft Learn](https://learn.microsoft.com/en-us/azure/virtual-network/tutorial-restrict-network-access-to-resources)
* Go to identity tab.
* Disable and save the identity and then enable and save the identity.
![Picture11](https://github.com/Azure/Azure-Monitor-for-SAP-solutions-preview/assets/11134463/55cc3546-78e1-411f-a34d-c1e3035b3134)

 
# Disable public access
* After the above steps navigate to Managed resource group from the overview page of AMS.
* Navigate to the storageaccount in the MRG (name stars with sapsto*) and click on the security and networking tab and then click on the networking tab.
* Under Firewalls and Virtual Networks section Select enabled for selected virtual networks and IP addresses and then add the AMS Subnet to virtual networks section.
* Ensure that “Allow Azure services on the trusted services list to access this storage account.” Option is selected.
* Save the details.
* Public access for the keyvault is disabled while assigning the identity from the service side.
![image](https://github.com/Azure/Azure-Monitor-for-SAP-solutions-preview/assets/11134463/93e41603-59b6-4300-af3b-1330451f1b51)


# Disable Identity on existing AMS
* Navigate to Managed resource group from the overview page of AMS.
* Navigate to the storage account in the MRG and click on the security and networking tab and then click on the networking tab.
* Under public network access, select ‘enabled from all networks’ option and save.
* Go to Identity tab for AMS and disable the identity and save.

## Important: 
* Please note that using the portal link is mandatory to use the preview feature as this link has the portal URL appended with a feature flag. You will not see the Identity tab in AMS without this. https://aka.ms/amsdedicatedskuandmsi
* Once the above option is selected any new providers with a different type which are not currently present cannot be created.








































