**Wazuh SIEM Lab Setup and Windows Endpoint Integration**

*A practical lab report documenting the preparation of a virtualized environment, deployment of the Wazuh virtual appliance, access to the Wazuh dashboard, and integration of a Windows endpoint using the Wazuh Agent.*

**Course Information**

*Field	Details*

**Course Title**: Threat Modelling and Security Monitoring Sessional
Department	Cyber Security Engineering (CySE)

**Course Code**: SEC 204

**Institution**:	University of Frontier Technology, Bangladesh

**Submitted By**:	

**Faria Yasmin Jui**

**Student ID**: 2404036

**Introduction**

Wazuh is an open-source Security Information and Event Management (SIEM) and Extended Detection and Response (XDR) platform. It collects and analyzes security events from monitored systems and provides a centralized dashboard for security monitoring.
The objective of this lab was to prepare a virtual machine environment, deploy and access the Wazuh server, review its dashboard, and configure a Windows endpoint using the Wazuh Agent.

**Lab Objectives**

Prepare and configure a virtual machine using Oracle VirtualBox.
Download and import the Wazuh virtual appliance (OVA).
Review the virtual machine's display and network settings.
Access the Linux server locally and through an SSH client.
Review Wazuh server setup commands and service information.
Access the Wazuh web dashboard.
Configure and install the Wazuh Agent on a Windows endpoint.
Check endpoint registration and agent status in the dashboard.

**Tools and Technologies**

Wazuh: Centralized security monitoring and endpoint visibility.
Oracle VirtualBox: Virtual machine creation and appliance deployment.
Linux: Operating environment for the Wazuh server.
PuTTY / SSH: Remote command-line access to the server.
Windows PowerShell: Windows agent installation and service management.
Wazuh Dashboard: Web interface for viewing monitored endpoints and security information.
FileZilla and MobaXterm: Supporting tools reviewed during the environment preparation.

**Practical Workflow**

1. **Virtual Machine and Environment Preparation**
Prepared the virtual machine environment in VirtualBox.
Reviewed operating system, hardware, memory, processor, storage, and network settings.
Started the Linux virtual machine and checked the console environment.

3. **Remote Access and Linux Preparation**
Reviewed remote administration and file-transfer tools.
Prepared SSH connection settings using PuTTY.
Ran and reviewed Linux server preparation commands.

5. **Wazuh Virtual Appliance Deployment**
Opened the Wazuh documentation and located the virtual appliance package.
Downloaded the Wazuh OVA file.
Imported the appliance into VirtualBox.
Reviewed the virtual machine's display settings and started the Wazuh server.

7. **Wazuh Server Access and Dashboard**
Prepared an SSH session to access the server remotely.
Reviewed Wazuh-related setup commands and server configuration output.
Opened the Wazuh web interface from the host computer.
Accessed the dashboard and reviewed its overview.

9. **Windows Agent Deployment**
Selected Windows as the endpoint operating system in the Wazuh agent deployment interface.
Configured the endpoint details and generated the installation command.
Used an Administrator PowerShell session to install the Wazuh Agent.
Started the Wazuh Agent service.
Checked the Endpoints page to review the Windows host registration and status.

**Screenshots and Lab Evidence**

The accompanying Word lab report contains 41 screenshots, arranged in practical-work sequence. Each screenshot is followed by a figure caption and a description of the activity shown.
*The evidence is organized into these sections:*
Initial Virtual Machine and Environment Preparation
Remote Access Tools and Linux Terminal Preparation
Wazuh OVA Download and VirtualBox Import
Wazuh Server Startup and Configuration
Wazuh Dashboard Access
Windows Agent Deployment and Verification

**Result and Discussion**

The practical work documented the preparation of the virtual machine environment, deployment of the Wazuh virtual appliance, server access, dashboard navigation, and the Windows endpoint-agent deployment workflow.
The Wazuh dashboard and Endpoints page were used to review the Windows endpoint registration and status. The screenshots provide visual evidence of the steps performed during the lab.

**Conclusion**

This lab provided practical experience in preparing a virtualized server environment and working with Wazuh as a centralized security-monitoring platform. It covered virtual appliance deployment, Linux server access, dashboard navigation, and Windows agent installation and verification.

**References**

Wazuh Documentation
Wazuh Official Website
Oracle VirtualBox
PuTTY
---
**Note:** This README summarizes the practical activities documented in the lab report. Refer to the accompanying Word document for the complete screenshot-by-screenshot explanations.
