## Overview
Before start guiding the installation, we first illustrate an overview of the OmniTrack Research Kit.

### Semantic Architecture

<img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/firebase/omnitrack_research_structure.png"/><br>

The OmniTrack Research Kit is installed on your server machine (or a _virtual machine_).
Once you installed the research kit, **you can conduct multiple experiments** on a single platform.

For each experiment, the research kit yields (builds) an independent client app which is based on the OmniTrack mobile code, tailored to the experiment's configuration.


### Technical Architecture 

<img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/omnitrack_research_services.png"/>

The OmniTrack Research Kit runs upon three persistent OS-level services, which are functionally depending on each other. In this guide, you will learn how to configure these three services and keep running on your server machine.

#### A. The MongoDB database
  MongoDB is a JSON-based, non-relational database. All the data needed to manage the research platform (e.g., experiments, participants, app users, and self-tracking data) are stored in MongoDB running on the server machine.

#### B. OmniTrack backend server
  The backend server is a Node.js application that manages the database (A) through REST API. By default, we use [[PM2|http://pm2.keymetrics.io/]] to make the server persistent.

#### C. Research dashboard
  Research dashboard is [[Angular|https://angular.io/]]-based web application that provides functionalities regarding the study. Most of the activities of researchers are done on the research dashboard.




## Researcher's Flow to Conduct a Study

![](https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/omnitrack_research_flow.png)




---
Now, follow the list of guides step by step to configure your own OmniTrack platform.

- [[Part 1: Platform Installation|Installation-Part-1:---Platform-Installation-and-Configuration]]
- [[Part 2: Configuring Firebase|Installation-Part-2:-Configuring-a-Firebase-Project]]
- [[Part 3: Building a master app|Installation-Part-3:---Building-a-Master-Version-of-the-OmniTrack-App]]

---

