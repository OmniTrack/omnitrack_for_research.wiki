![](https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/omnitrack_research_kit_logo.svg)

***

## Overview

OmniTrack Research Kit is a research platform that enables researchers to conduct _in-situ_ data collection studies without programming. 

The following diagram shows simplified flows starting from the installation of the platform to the deployment of a study app to study participants:

![](https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/omnitrack_research_flow.png)

The columns indicate where the interactions occur. The blue rectangles indicate the interactions of **administrator**, who holds the master privilege on handling the server machine. The green rectangles indicate the interactions of **experimenters**, who conduct studies using the OmniTrack Research Kit.

OmniTrack Research Kit was designed to minimize the role of experimenters regarding low-level tasks such as accessing Terminal for some programming work. Also, the role of the administrator was also minimized that the installation process can be done for less than 1~2 hours from scratch.

Once the platform is installed, experimenters can do every task regarding conducting a study on a web-based research dashboard and the master app (the researcher's version of OmniTrack app). Experimenters can even deploy Android apps for their study without compiling the source code on their local computer.


***

## Guides

1. Installation guide
    - [[Part 0: Introduction|Installation-Guide-Part-0:-Introduction]]
    - [[Part 1: Platform Installation|Installation-Part-1:---Platform-Installation-and-Configuration]]
    - [[Part 2: Configuring Firebase|Installation-Part-2:-Configuring-a-Firebase-Project]]
    - [[Part 3: Building a master version of the OmniTrack mobile app|Installation-Part-3:---Building-a-Master-Version-of-the-OmniTrack-App]]

1. Conducting an Experiment
    - [[Starting a New Experiment|Starting-a-New-Experiment]]
    - [[Configuring an Experiment|Configuring-an-Experiment]]
    - [[Configuring In-app Consents|Configuring-In-app-Consents]]
    - [[Building an Android App for Study Participants|Build-an-Android-App-for-Study-Participants]]

1. Configuring an Experiment - Advanced
    - [[Combining OmniTrack items with the External Survey Website|]]

1. Maintenance
    - [[Updating your OmniTrack Research Kit|Updating-Your-OmniTrack-Research-Kit]]

1. Misc
    - [[A guide to set up the Azure server|Setting-up-an-Azure-server]]
    - [[Getting a Google Maps API Key|Generating-an-API-key-for-Google-Maps]]


## Platform Specification

### OmniTrack Client Base
1. Field types
2. Reminders
3. Triggers
4. Data synchronization
5. Usage logs

## Frequently Asked Questions

### The Research Platform
1. **Why should we run our own server to conduct the experiment? It is challenging to set up a server on my own!**


### The OmniTrack App
1. **What happens when the participant's smartphone is not connected to the network?**
1. **Can a participant use the OmniTrack app on multiple devices simultaneously?**