This page describes how to manage Google Firebase Project paired with your OmniTrack backend server.

**Firebase** is an application back-end platform service by Google. The OmniTrack Research Kit makes use of Firebase under the hood, regarding the participants' **authentication**(sign in) via Gmail account, and **cloud messaging**.

Therefore, to allow your OmniTrack server to communicate with Firebase, you must **configure your own Firebase project** and make a connection with your OmniTrack server.


### Relationship between Firebase and OmniTrack Research Server

<img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/firebase/omnitrack_research_structure.png"/>

On your OmniTrack backend server, you can conduct an arbitrary number of experiments simultaneously (purple rectangles)

For each experiment, you build an independent OmniTrack client app tailored to a single experiment (orange rectangles).

For your OmniTrack server, you configure a Firebase project which is semantically paired to your server. 

To make your client apps independent each other (i.e., let the client device recognize them as different apps if installed on the same device), you need multiple **Firebase Apps** (blue rectangles), each of which has a **unique package name**, defined in the Firebase project. 

### Initial Configuration of Firebase Project

1. Create new Firebase project at https://console.firebase.google.com

1. Go the the **Authentication** menu, and click **Set up sign-in method**.

    <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/firebase/firebase_001.png"/><br><br>

1. Currently, OmniTrack Android app supports Google sign-in only. **Choose Google** as a sign-in provider.

    <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/firebase/firebase_002.png"/><br><br>


1. (1) Enable the provider, (2) select your email, (3) and save.

    <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/firebase/firebase_003.png"/><br><br>

1. Now click the cog button beside the Project Overview, and go to **Project settings**.

    <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/firebase/firebase_008.png"/><br><br>

1. Go to **Service accounts** -> **Firebase Admin SDK** tab -> and click **Generate new private key**.

    <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/firebase/firebase_009.png"/><br>

    The browser will ask you to download a JSON file. Store the file in your private folder and archive it.<br>**You will need it on the _installation wizard_ of the OmniTrack backend server later.**



> #### Wrap up: After you complete the above steps, **you should have a JSON file downloaded from the Admin SDK section.**


---

### Adding A Client App For New Experiment

**You should repeat this step whenever you need to conduct new experiment.**

#### Android:
    
1. On the _Project Overview_ page, Click **Add Firebase to your Android App**.<br>If you already have other apps, there is a **Add another app** button.

    <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/firebase/firebase_004.png"/><br><br>

1. On the _Register app_ step, configure **package name**.<br>Note the the package name is a **unique key** that the Android OS distinguishes the apps.
<br>The convention is to **reverse the domain of an website of you or your affiliation**, and append the app-specific suffixes. For example, if your affiliation is _hcil.snu.ac.kr_ and your experiment nickname is _ilikecoffee_, _**kr.ac.snu.hcil.omnitrack.ilikecoffee**_ would be reasonable unique package name.
<br><br>Use the same package name for _client app settings_ in the corresponding OmniTrack experiment.

    <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/firebase/firebase_005.png"/><br><br>

1. On the _Download config file_ step, click **Download google-services.json**. Keep the file on a safe place.<br>**You will need this file on the _Client app settings_ in the corresponding OmniTrack experiment**.

    <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/firebase/firebase_006.png"/><br><br>
   
    Ignore the description about putting the file in the Android source code directory.

1. Skip step 3 and 4. The OmniTrack backend will handle this under the hood.

    <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/firebase/firebase_007.png"/><br><br>

> #### Wrap up: After you completed the above steps, you should keep two things:
  * The package name
  * A google-services.json file

  Both will be used for _Client app settings_ in the OmniTrack experiment.