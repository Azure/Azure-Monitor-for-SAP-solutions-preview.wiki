# Overview

## What is Azure Monitor for SAP solutions?

Azure Monitor for SAP Solutions _**(AMS)**_ is an Azure-native monitoring product for anyone running their SAP landscapes on Azure. It works with both SAP on Azure Virtual Machines and SAP on Azure Large Instances.

With Azure Monitor for SAP Solutions, you can collect telemetry data from Azure infrastructure and databases in one central location and visually correlate the data for faster troubleshooting.You can monitor different components of an SAP landscape like SAP HANA database, SAP NetWeaver, and so on, by adding the corresponding provider for that component.

Azure Monitor for SAP Solutions uses the Azure Monitor capabilities of Log Analytics and Workbooks. With it, you can:

- Create custom visualizations by editing the default Workbooks provided by Azure Monitor for SAP Solutions.
- Write custom queries.
- Create custom alerts by using Azure Log Analytics workspace.
- Take advantage of the flexible retention period in Azure Monitor Logs/Log Analytics.
- Connect monitoring data with your ticketing system.

## How does it work?

![](https://github.com/Azure/Azure-Monitor-for-SAP-solutions-preview/blob/main/Media/4.%20AMS%20Architecture.png)


Once setup, Azure monitor for SAP solutions provisions azure function instance along with a managed resource group ( which contains azure log analytics, Azure Key vault , storage queue and other azure resources). And after monitor setup, different providers can be created to pull data form SAP components.

## Supported Regions

Azure monitor for SAP solutions preview will be available following regions:

- US
  - Central US
  - East US
  - East US 2
  - East US 3
  - North Central US
  - South Central US
  - West Central US
  - West US
  - West US 2
  - West US 3
- Europe –
  - North Europe
  - West Europe
- Australia and India (by April,22)

## Supported Scenarios

The following scenarios are supported in Azure Monitor for SAP solutions preview:

- Create AMS Monitor
- Create NetWeaver Provider
- Create HANA Provider
- Set Alerts for NetWeaver and HANA providers
- Delete monitor and providers

The following providers will be available at later stages of preview. Please add these providers when available.

- Linux OS Provider (March)
- DB2 Provider (April)
- HA Provider (May)
- SQL Provider (May)


## What data is collected by providers ?

Data collection in Azure Monitor for SAP Solutions depends on the providers that you configure. During private preview, the following data is collected.

**SAP HANA telemetry:**

You can configure one or more providers of provider type SAP HANA to enable data collection from SAP HANA database. The SAP HANA provider connects to the SAP HANA database over SQL port, pulls telemetry data from the database, and pushes it to the Log Analytics workspace in your subscription. The SAP HANA provider collects data every 1 minute from the SAP HANA database.

In public preview, you can expect to see the following data with the SAP HANA provider:

- CPU, memory, disk, and network use
- HANA system replication (HSR)
- HANA backup
- HANA host status
- Index server and name server roles
- Database growth
- Top tables
- File system use
- Multi Version Concurrency Contro
- HANA IO SavePoint Count
- Delta Merge
- License Status and
- Statistic Alerts

**SAP NetWeaver telemetry:**

You can configure one or more providers of provider type SAP NetWeaver to enable data collection from SAP NetWeaver layer. AMS NetWeaver provider uses the existing SAPControl Web service interface to retrieve the appropriate telemetry information.

For the current release, the following SOAP web methods are the standard, out-of-box methods invoked by AMS.

![](https://github.com/Azure/Azure-Monitor-for-SAP-solutions-preview/blob/main/Media/5.SAP%20SOAP%20Methods.png)

In public preview, you can expect to see the following data with the SAP NetWeaver provider:

- System and instance availability
- Work process usage
- Queue usage
- Enqueue lock statistics

## Prerequisites

- _ **Subscription allow-listing** _: If you are an existing customer of the older version of Azure Monitor for SAP Solutions, your subscription is already allow-listed. If you are a new customer, please _ensure_ that your Azure Subscription is allow-listed by reaching out to your Microsoft contact.
- _ **Register resource provider** _RP - Please ensure you have registered resource provider (RP) &quot;Microsoft.WorkloadMonitor&quot; in your subscription. You can register for a new RP by logging in Azure portal, navigating to your Subscription -\&gt; Settings -\&gt; Resource Providers.
- _ **Quote for Azure functions:** _ Please ensure you have quota in your subscription for Azure Functions in region in which target systems that you wish you monitor are deployed.
- _ **Network pre-requisite** _: Please create a new empty subnet that&#39;s an IPv4/28 block or larger and ensure there is network connectivity between this new subnet and target systems you wish to monitor. This new subnet will be used to host Azure Functions. Azure Function is the telemetry collection engine for AMS. Please refer [this](https://docs.microsoft.com/en-us/azure/app-service/overview-vnet-integration) article for more details and [learn more](https://docs.microsoft.com/en-us/azure/azure-functions/functions-networking-options#subnets) about subnets for Azure functions.

