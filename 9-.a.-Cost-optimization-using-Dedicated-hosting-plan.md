One of the features of Azure Monitor for SAP solutions is that it uses an Azure function to collect and process the data from your SAP systems. The Azure function is deployed and managed by the service, and you do not need to configure or maintain it. However, you may want to optimize the cost and reliability of the Azure function based on your monitoring needs and usage patterns.
To enable this, we are introducing a new feature that allows you to switch the hosting plan of the Azure function that is used inside of Azure Monitor for SAP solutions. With this feature, you can migrate to the dedicated plan for the Azure functions. 
The hosting plan of the Azure function determines how the function app is scaled and billed. The Dedicated plan has a significant improvement in cost and scaling efficiency when used on AMS
# Prerequisites and steps to enable dedicated hosting plan
* Register for the preview feature: You need to register for the following preview feature in your Azure subscription: AMSPreviewFeaturesAccess. Refer [Set up preview features in Azure subscription - Azure Resource Manager | Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/preview-features?tabs=azure-portal). You can also use the Azure PowerShell commands to do this. 
# Steps to Update App Service Plan
1.	Use the portal link: You need to use this portal link to access the feature: https://aka.ms/amsdedicatedskuandmsi. This link has the portal feature flag enabled, and you will not see the feature without it.
2.	Navigate to Overview Section of the AMS monitor. Verify the hosting option is Elastic Premium. Then click on Edit Option.
![image](https://github.com/Azure/Azure-Monitor-for-SAP-solutions-preview/assets/11134463/feb60859-131d-45ce-a255-d94a3121e1eb)

3.	In the popup that opens click on Update and then Confirm.
![image](https://github.com/Azure/Azure-Monitor-for-SAP-solutions-preview/assets/11134463/47e6808b-b1b3-4687-821d-91ab122c8220)

4.	When deployment succeeds. Hosting plan is updated in overview section.
 
## Steps to revert to Elastic Plan on unhealthy AMS.
If the deployment fails with code FunctionAppRestoreFailed or if restoration to Elastic Premium Plan is needed after multiple failure, then follow the below steps to revert to Elastic Premium Plan.
1. Install Azure CLI, refer [install Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) . Run the below command to set subscription.
    ``az account set --subscription "<Subscription Name>"``

1. Install Workloads CLI extension.

    ``az extension add --name workloads``

1. Execute az monitor create with required properties as per your AMS.

    ``az workloads monitor create -g <rg-name> -n <ams_name> -l <location> --app-location <app-location> --managed-rg-name <managed_rg_name> --monitor-subnet <subnet_arm_id> --rouring-preference <routing_preference>``
1. Monitor will be restored once operation completes.