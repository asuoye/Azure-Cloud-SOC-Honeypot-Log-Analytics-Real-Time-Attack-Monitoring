<h1>Building a Cloud-Based Home SOC Using Azure: Honeypot Deployment, Log Analytics, and Real-Time Attack Visualization</h1>


<h2>Project Statement</h2>
In today’s evolving cyber threat landscape, organizations and security professionals must proactively understand attack vectors and malicious behaviours to strengthen their defences. This project aims to simulate a real-world Security Operations Center (SOC) environment using a **free-tier Azure subscription**, providing a cost-effective and educational platform for monitoring and analyzing cybersecurity threats.

The objective is to **deploy a honeypot virtual machine (VM)** in Azure that is intentionally exposed to the public internet, acting as bait for attackers. The honeypot will be configured to simulate vulnerable services (such as SSH or RDP) to attract brute force and unauthorized access attempts from malicious actors across the globe.

A **Log Analytics Workspace** will be set up and connected to the VM to collect security-relevant logs, including **failed login attempts, network traffic, and system events**. These logs will be forwarded to **Microsoft Sentinel (SIEM)** to perform security correlation, threat detection, and alerting.

Furthermore, the project will include the design of an **interactive attack map** that uses geolocation services to visualize the origin of detected attacks based on IP addresses. This map will present real-time insights into the geographic sources of threats targeting the honeypot, serving both as an analytical tool and a visual demonstration of global cyber activity.


<h2>Project Goals</h2>

<h3>1. Deploy a Honeypot VM in Azure</h3>

- <b>Use a Linux or Windows VM exposed to public IP (I used Windows VM)</b>
- <b>Simulate vulnerable services (e.g., SSH, RDP)</b>

<h3>2. Configure Network Security and Monitoring</h3> 

- <b>Apply NSG rules to allow external access to targeted ports</b>
- <b>Enable logging and monitoring for inbound/outbound traffic</b>

<h3>3. Set Up Log Analytics Workspace</h3> 

- <b>Connect VM diagnostics and logs to Log Analytics</b>
- <b>Collect and query failed login attempts and other security logs</b>


<h3>4. Integrate with Microsoft Sentinel</h3> 

- <b>Create a Sentinel workspace</b>
- <b>Connect Log Analytics as a data source</b>
- <b>Build workbooks, alerts, and incident rules</b>


<h3>5. Build a Real-Time Attack Map</h3> 

- <b>Extract attacker IP addresses from logs</b>
- <b>Use IP geolocation APIs to determine source countries</b>
- <b>Visualize using Power BI, Grafana, or a custom dashboard</b>


<h2>Expected Outcomes</h2>

- <b>A live cloud-based honeypot capturing real attack data</b>
- <b>Automated collection and analysis of logs using Azure-native tools</b>
- <b>Real-time alerting and correlation via Microsoft Sentinel</b>
- <b>An interactive dashboard that shows the global origin of attacks</b>
- <b>Hands-on understanding of SOC workflows, SIEM operations, and cloud-based monitoring</b>


<h2>Tools and Services Used</h2>

<h3>Microsoft Azure</h3>
- <b>Virtual Machine</b>
- <b>Network Security Groups</b>
- <b>Log Analytics Workspace</b>

<h3>Microsoft Sentinel (SIEM)</h3>

<h3>IP Geolocation API (e.g., ip-api.com, MaxMind)</h3>

<h3>Power BI / Grafana / Custom Dashboard (for Attack Map)</h3>


<h2>Target Audience:</h2>

<b>This project is ideal for aspiring SOC analysts, cybersecurity students, and IT professionals who want hands-on experience with cloud-based security monitoring and threat intelligence in a simulated but realistic environment.</b>



<h2>Documentation Link:</h2>

(https://brief-foam-edd.notion.site/Build-a-Cyber-Home-Lab-from-Scratch-and-Hunt-Hackers-with-Microsoft-Sentinel-2025-Guide-1e58ff75bed380c69ac5f1b1a4638657?source=copy_link)


<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
