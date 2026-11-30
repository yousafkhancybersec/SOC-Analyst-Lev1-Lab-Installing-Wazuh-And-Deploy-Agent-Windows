# SOC Analyst Level 1 Home Lab: Wazuh Deployment & Windows Agent Onboarding

![Project](https://img.shields.io/badge/Project-Personal%20SOC%20Home%20Lab-2ea44f)
![Focus](https://img.shields.io/badge/Focus-Blue%20Team%20%7C%20SIEM-blue)
![Platform](https://img.shields.io/badge/Server-Ubuntu-orange)
![Endpoint](https://img.shields.io/badge/Endpoint-Windows-0078D4)

## Project Overview

This repository documents my **first hands-on SOC Analyst Level 1 home-lab project**, built independently as part of my practical cybersecurity learning journey.

The goal of this lab is to build a small, working Security Operations Center (SOC) monitoring environment from the ground up. I am setting up an Ubuntu-based system, deploying the Wazuh SIEM platform, accessing its web dashboard, and onboarding a Windows endpoint by installing and configuring the Wazuh Agent.

This is a **personal learning project**. It is not affiliated with, sponsored by, or conducted on behalf of any company or organization.

## Lab Objectives

- Prepare and configure an Ubuntu environment for the Wazuh server.
- Install and deploy the Wazuh central components.
- Access the Wazuh web dashboard and verify the server deployment.
- Deploy the Wazuh Agent on a Windows endpoint.
- Configure the Windows Agent to communicate with the Wazuh Manager.
- Confirm that the Windows endpoint is enrolled and visible in the Wazuh environment.
- Document the setup process with screenshots, commands, and useful resources.

## Lab Architecture

The lab follows this basic monitoring flow:

```text
                 Ubuntu Server
                      |
          +-----------+-----------+
          |           |           |
     Wazuh Manager  Indexer   Dashboard
          |
          |  Agent communication
          |
     Windows Endpoint
       Wazuh Agent
          |
     Endpoint telemetry
          |
          v
      Wazuh Manager
          |
     Alerts / Events
          |
          v
     Wazuh Dashboard
```

### Components

| Component | Role |
|---|---|
| **Ubuntu** | Host operating system for the Wazuh deployment |
| **Wazuh Manager** | Receives and analyzes endpoint data and generates security alerts |
| **Wazuh Indexer** | Stores and indexes security event data |
| **Wazuh Dashboard** | Web interface for monitoring and reviewing collected data |
| **Windows Wazuh Agent** | Runs on the Windows endpoint and forwards configured event data to the manager |

## Tools & Technologies

- Ubuntu Linux
- Wazuh SIEM
- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard
- Wazuh Windows Agent
- Windows
- Linux terminal / command line
- PowerShell (Windows-side administration)

## Implementation Workflow

### 1. Ubuntu Environment Preparation

I started by preparing the Ubuntu environment that will host the Wazuh server. This stage includes working in the Linux terminal, updating the system, and preparing it for the Wazuh installation.

### 2. Wazuh Deployment

I proceeded with the Wazuh installation on Ubuntu and worked through the deployment of its central components:

- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard

The objective is to bring up the central monitoring platform and make the dashboard accessible for administration and monitoring.

### 3. Dashboard Access & Verification

After deployment, I accessed the Wazuh Dashboard and checked that the platform was available. The dashboard provides the central interface for managing agents and reviewing security information collected by the lab.

### 4. Windows Agent Deployment

Next, I moved to the Windows endpoint and used the Wazuh Agent deployment process to connect it to the Ubuntu-based Wazuh environment.

This stage covers:

- Selecting Windows as the monitored endpoint.
- Generating or obtaining the agent installation instructions from the Wazuh deployment interface.
- Installing the Wazuh Agent on Windows.
- Configuring the Wazuh Manager address.
- Starting the agent service.
- Checking the endpoint's enrollment and connection status in the dashboard.

### 5. Evidence & Documentation

I have kept screenshots of the practical setup process in the `Screenshots/` directory. These are included to make the lab easier to follow and to preserve evidence of the steps performed.

## Screenshots & Lab Evidence

Open the [Screenshots folder](./Screenshots/) to view the captured setup evidence.

| Evidence | Screenshot |
|---|---|
| 01 | [Screenshot 1](./Screenshots/Screenshot%201.png) |
| 02 | [Screenshot 2](./Screenshots/Screenshot%202.png) |
| 03 | [Screenshot 3](./Screenshots/Screenshot%203.png) |
| 04 | [Screenshot 4](./Screenshots/Screenshot%204.png) |
| 05 | [Screenshot 5](./Screenshots/Screenshot%205.png) |
| 06 | [Screenshot 6](./Screenshots/Screenshot%206.png) |
| 07 | [Screenshot 7](./Screenshots/Screenshot%207.png) |
| 08 | [Screenshot 8](./Screenshots/Screenshot%208.png) |
| 09 | [Screenshot 9](./Screenshots/Screenshot%209.png) |
| 10 | [Screenshot 10](./Screenshots/Screenshot%2010.png) |
| 11 | [Screenshot 11](./Screenshots/Screenshot%2011.png) |
| 12 | [Screenshot 12](./Screenshots/Screenshot%2012.png) |
| 13 | [Screenshot 13](./Screenshots/Screenshot%2013.png) |
| 14 | [Additional Screenshot 11](./Screenshots/Screenshot%20%2011.png) |
| 15 | [Additional Screenshot 12](./Screenshots/Screenshot%20%2012.png) |

## Skills Practiced

- Ubuntu Linux installation and command-line navigation
- SIEM deployment fundamentals
- Wazuh Manager, Indexer, and Dashboard setup
- Windows endpoint onboarding
- Wazuh Agent installation and service management
- Basic endpoint-to-server connectivity concepts
- Technical documentation and lab evidence collection

## Learning Outcomes

Through this project, I am building practical familiarity with how a SIEM monitoring environment is assembled, how an endpoint is connected to a central security platform, and how the Wazuh interface is used to manage and monitor that endpoint.

This deployment is the foundation for extending the lab into further SOC exercises, including Windows event-log monitoring, alert review, investigation, and detection practice.

## Useful Resources

- [Wazuh Official Documentation](https://documentation.wazuh.com/current/index.html)
- [Wazuh Quickstart Guide](https://documentation.wazuh.com/current/quickstart.html)
- [Wazuh Installation Guide](https://documentation.wazuh.com/current/installation-guide/index.html)
- [Wazuh Agent Deployment Guide](https://documentation.wazuh.com/current/user-manual/agent/agent-enrollment/index.html)
- [Wazuh Windows Agent Installation](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package-windows.html)

## Disclaimer

This repository is intended strictly for **educational and defensive cybersecurity learning purposes**. All configurations and activities are performed in my own lab environment on systems under my control. This is an independent personal project and does not represent the work, infrastructure, or endorsement of any organization.

---

**Author:** [Yousaf Khan](https://github.com/yousafkhancybersec)  
**GitHub:** [yousafkhancybersec](https://github.com/yousafkhancybersec)
