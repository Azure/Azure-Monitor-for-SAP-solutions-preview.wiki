## Create Monitor

Follow the steps in this section to create Azure Monitor for SAP solutions resource. Going forward, older version of the product will be referred to as Azure Monitor for SAP Solutions (classic) or AMS (classic)

1. Sign in to the [Azure portal](https://portal.azure.com/).
2. In the search box type _Azure Monitor for SAP solutions_. Please do _not_ use the older version Azure Monitor for SAP Solutions (classic).

![](https://github.com/Azure/Azure-Monitor-for-SAP-solutions-preview/blob/main/Media/6.%20AMS%202.0.png)

3. On the  **Basics**  tab, provide the required values. 

![](https://github.com/Azure/Azure-Monitor-for-SAP-solutions-preview/blob/main/Media/7.Create%20Provider.png)

Description of each input is as follows:

* **Subscription** : Choose a subscription in which you want to deploy AMS resource. This should be the same subscription in which target systems that you wish to monitor are deployed.
* **Resource group** : Choose an existing resource group or create a new resource group to place AMS resource.

  _Please note_: If you choose to create a new resource group, new resource group will be automatically created in the region where AMS service is running also known as AMS _service location_.

* **Resource name** : Choose a friendly name for your AMS resource. This resource will be your one-stop-shop for SAP telemetry collection, visualization and setting alerts.

 _Please note_: Your AMS resource will always be deployed in the region where AMS service is running also known as service location.

* **Workload region** : Choose the region in which target systems that you wish to monitor are deployed.

* **Service location** : ????

* **Virtual network** : Choose VNET in which target systems that you wish to monitor are deployed.

* **Subnet** : Choose the subnet that you created as part of pre-requisite. This subnet should be empty IPv4/28 block or larger. Please ensure network connectivity between this new subnet and target systems you wish to monitor. This can be done by creating subnet in same VNET in which target system you wish to monitor are deployed or there is VNET peering between the VNET in which target system you wish to monitor are deployed and VNET in which this new subnet is deployed.

* **Route all** : Route-all is a standard feature in Azure Functions. [Learn more](https://docs.microsoft.com/en-us/azure/azure-functions/functions-networking-options#virtual-network-integration) about route-all in Azure functions. If outbound internet access is not allowed from your environment, please select _&#39;disable&#39;_ for this field. If outbound internet access is allowed from your environment, you can leave this selection as &#39;_enable_&#39;.

_Please note__:_ Your selection (enable/disable) for route-all during AMS create experience only affects traffic from Azure functions. This selection does not affect any other incoming/outgoing traffic within your VNET.


* **(Highly recommended) Use existing Log Analytics workspace:** If you are an existing Azure Monitor for SAP Solutions (classic) customer, we recommend that you check this box. From the drop down choose log analytics workspace associated with your existing AMS (classic) resource. Name of log analytics workspace will be in format &quot;sapmon-log-xxxxxxxxxx&quot;. You can find the exact name by navigating to your exisitng AMS (classic) resource overview blade -\&gt; Managed resource group. This selection will have you retain previously collected telemetry data from AMS (classic) alongside new telemetry data from AMS.


If you are a new customer, this is optional for you. If you want to use an existing log analytics workspace, check this box. If you do not select this option, a new log analytics workspace will be created for you as part of AMS deployment.

**(Optional) Managed resource group name:** A managed resource group is created as part of AMS deployment. You can choose a name for this managed resource group. Once a name is given it cannot be renamed. You can choose to keep this blank, in this case AMS will pick a name for managed resource group in the format sapmonrg-xxxxxxxx.