
# **NetWeaver Provider**

## Prerequisites

To fetch specific metrics, you need to unprotect some methods for the current release. Follow these steps for each SAP system:

1. Open an SAP GUI connection to the SAP server.
2. Sign in by using an administrative account.
3. Execute transaction RZ10.
4. Select the appropriate profile (_DEFAULT.PFL_).
5. Select  **Extended Maintenance**  \&gt;  **Change**.
6. Select the profile parameter &quot;service/protectedwebmethods&quot; and modify to have the following value, then click Copy:

 `  service/protectedwebmethodsCopy`

   `SDEFAULT -GetQueueStatistic -ABAPGetWPTable -EnqGetStatistic -GetProcessList`

7. Go back and select  **Profile**  \&gt;  **Save**.
8a. After saving the changes for this parameter, please restart the SAPStartSRV service on each of the instances in the SAP system. (Restarting the services will not restart the SAP system; it will only restart the SAPStartSRV service (in Windows) or daemon process (in Unix/Linux)) 8a. On Windows systems, this can be done in a single window using the SAP Microsoft Management Console (MMC) / SAP Management Console(MC). Right-click on each instance and choose All Tasks -\&gt; Restart Service.

![](https://github.com/Azure/Azure-Monitor-for-SAP-solutions-preview/blob/main/Media/8.%20SAP%20Management%20Console.png)

8b. On Linux systems, use the below command where NN is the SAP instance number to restart the host which is logged into.

`RestartServiceCopy`

`sapcontrol -nr \&lt;NN\&gt; -function RestartService`

* Once the SAP service is restarted, please check to ensure the updated web method protection exclusion rules have been applied for each instance by running the following command:

`Logged as \&lt;sidadm\&gt;**  sapcontrol -nr \&lt;NN\&gt; -function ParameterValue service/protectedwebmethods`

`Logged as different user**  sapcontrol -nr \&lt;NN\&gt; -function ParameterValue service/protectedwebmethods -user &quot;\&lt;adminUser\&gt;&quot; &quot;\&lt;adminPassword\&gt;&quot;`

The output should look like :- 

![](https://github.com/Azure/Azure-Monitor-for-SAP-solutions-preview/blob/main/Media/9.%20SAP%20Control%20Output.png)

1. To conclude and validate, a test query can be done against web methods to validate ( replace the hostname , instance number and method name ) leverage the below powershell script

`PowershellCopy

`$SAPHostName = &quot;\&lt;hostname\&gt;&quot;`

`$InstanceNumber = &quot;\&lt;instancenumber\&gt;&quot;`

`$Function = &quot;ABAPGetWPTable&quot;`

`[System.Net.ServicePointManager]::ServerCertificateValidationCallback = {$true}`

`$sapcntrluri = &quot;https://&quot; + $SAPHostName + &quot;:5&quot; + $InstanceNumber + &quot;14/?wsdl&quot;`

`$sapcntrl = New-WebServiceProxy -uri $sapcntrluri -namespace WebServiceProxy -class sapcntrl`

`$FunctionObject = New-Object ($sapcntrl.GetType().NameSpace + &quot;.$Function&quot;)`

`$sapcntrl.$Function($FunctionObject)`

1. \*\*Repeat Steps 3-10 for each instance profile \*\*.

  **Important**

It is critical that the sapstartsrv service is restarted on each instance of the SAP system for the SAPControl web methods to be unprotected. These read-only SOAP API are required for the NetWeaver provider to fetch metric data from the SAP System and failure to unprotect these methods will lead to empty or missing visualizations on the NetWeaver metric workbook.

## **Add SAP NetWeaver Provider Steps (Using Portal UI):**

1. Click on the Providers Tab in the left column of the AMS Resource Page, then click on &quot;Add&quot; button to go to the &quot;Add Provider&quot; Page

![](https://github.com/Azure/Azure-Monitor-for-SAP-solutions-preview/blob/main/Media/10.%20Create%20Provider%20NetWeaver.png)

2. Select Type as SAP NetWeaver

![](https://github.com/Azure/Azure-Monitor-for-SAP-solutions-preview/blob/main/Media/11.%20NEtweaver%20-%20Details.png)

3. System ID (SID)- Provide the unique SAP system identifier which is a three-character identifier of an SAP system.
4. Application Server- Provide the IP address or the fully qualified domain name (FQDN) of the SAP NetWeaver system to be monitored. For example - sapservername.contoso.com where sapservername is the hostname and contoso.com is the subdomain. When using a hostname, please ensure connectivity from within the similar vnet which you used while creating the AMS resource.
5. Instance Number- Specify the instance number of the SAP NetWeaver [00-99]
6. Host file Entries- In case the SAP system is using virtual hostnames, enter the host file mappings, each comma separated, in the format [IP HOSTNAME FQDN].
 For example: 192.X.X.X sapservername sapservername.contoso.com,192.X.X.X sapservername2 sapservername2.contoso.com.

# HANA Provider

## Add SAP HANA Provider Steps (Using Portal UI):

1. Click on the Providers Tab in the left column of the AMS Resource Page, then click on &quot;Add&quot; button to go to the &quot;Add Provider&quot; Page

![](https://github.com/Azure/Azure-Monitor-for-SAP-solutions-preview/blob/main/Media/12.%20HANA%20Provider.png)

2. Select Type as SAP HANA

![](https://github.com/Azure/Azure-Monitor-for-SAP-solutions-preview/blob/main/Media/13.%20Hana%20details.png)

3. IP address- Prov the IP address or hostname of the server running the SAP HANA instance to be monitored; when using a hostname, please ensure connectivity from within the Vnet.
4. Database tenant- Provider the HANA database to connect against (we strongly recommend using SYSTEMDB, since tenant databases don&#39;t have all monitoring views). Leave this field blank for legacy single-container HANA 1.0 instances.
5. SQL port- For MDC HANA instances, provider the port as 3xx15; for legacy single-container HANA instances, enter the port as port 3xx13 (with xx being the SAP HANA instance number).
6. Database username- Provide the dedicated SAP HANA database user with MONITORING role assigned (alternatively, use SYSTEM for non-production SAP HANA instances)
7. Database password- Provide the password corresponding to the database username.
