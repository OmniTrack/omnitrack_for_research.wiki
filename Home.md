<img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/omnitrack_for_research_logo.svg" width=500px>

***

## Overview

OmniTrack For Research is a research platform that enables researchers to conduct _in-situ_ data collection studies without programming. 

The following diagram shows simplified flows starting from the installation of the platform to the deployment of a study app to study participants:

![](https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/omnitrack_research_flow.png)

The columns indicate where the interactions occur. The blue rectangles indicate the interactions of **administrator**, who holds the master privilege on handling the server machine. The green rectangles indicate the interactions of **experimenters**, who conduct studies using OmniTrack For Research.

OmniTrack for Research was designed to minimize the role of experimenters regarding low-level tasks such as accessing Terminal for some programming work. Also, the role of the administrator was also minimized that the installation process can be done for less than 1~2 hours from scratch.

Once the platform is installed, experimenters can do every task regarding conducting a study on a web-based research dashboard and the master app (the researcher's version of OmniTrack app). Experimenters can even deploy Android apps for their study without compiling the source code on their local computer.


***




### Table of Contents

#### Installation guide
  - [[Part 0: Introduction|Installation-Guide-Part-0]]
  - [[Part 1: Platform Installation|Installation-Guide-Part-1]]
    - [[Setting up the Azure VM|Setting-up-an-Azure-server]]
  - [[Part 2: Configuring Firebase|Installation-Guide-Part-2]]
  - [[Part 3: Building a master app|Installation-Guide-Part-3]]

> ##### Advanced Topics
> - [[Updating your OmniTrack for Research|Updating-Your-OmniTrack-for-Research]]
> - [[Getting a Google Maps API Key|Generating-an-API-key-for-Google-Maps]]

#### Study guide
  1. [[Starting a New Experiment|Starting-a-New-Experiment]]
  1. [[Configuring an Experiment|Configuring-an-Experiment]]
  1. [[Configuring In-app Consents|Configuring-In-app-Consents]]
  1. [[Building an Android App for Study Participants|Build-an-Android-App-for-Study-Participants]]

> ##### Advanced Topics
> - [[Controlling Participants' Modification (TBA)|Controlling-Participants'-Modification]]
> - [[Combining OmniTrack items with the External Survey Website|Combining-OmniTrack-items-with-the-External-Survey-Website]]

---

#### Research Dashboard
  - [[Researcher Authentication|Researcher-Authentication]]

---

#### OmniTrack App Specification
  - [[Trackers and Manual Logging|Trackers-and-Manual-Logging]]
    - [[Supported Field Types|List-of-Supported-Tracker-Field-Types]]
  - [[Integrating External Tracking Services|Integrating-External-Tracking-Services]]
  - [[Value Connection: Automating Field Inputs|Automating-Field-Inputs-through-Value-Connection]]
  - [[Reminders|Reminders]]
  - [[Triggers for Automated Logging|Triggers-for-Automated-Logging]]
  - [[Condition Settings for Triggers and Reminders|Condition-Settings-for-Triggers-and-Reminders]]

---

## Frequently Asked Questions

### The Research Platform
1. **Why should we run our own server to conduct the experiment? It is challenging to set up a server on my own!**


### The OmniTrack App
1. **What happens when the participant's smartphone is not connected to the network?**
1. **Can a participant use the OmniTrack app on multiple devices simultaneously?**