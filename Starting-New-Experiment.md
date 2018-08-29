
## Step 1 - Add a New OmniTrack Experiment

To conduct new experiment, go to **Experiments** page and click **Add new experiment**.
 
  <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/experiment/experiment_001.png">


## Step 2 - Managing Client Apps

You can build a client application from server and deploy the download link to study participants.

In the Experiment page, Go to **Client Apps**, and **Initialize** the platform you want to configure.

### Step 2-1. Add an Experiment App Information to Firebase

#### Android:
    
1. On the _Project Overview_ page, Click **Add Firebase to your Android App**.<br>If you already have other apps, there is a **Add another app** button.

    <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/firebase/firebase_004.png"/><br><br>

1. On the _Register app_ step, configure **package name**.<br>Note the the package name is a **unique key** that the Android OS distinguishes the apps.
<br>The convention is to **reverse the parts of the domain of an website of you or your affiliation**, and append the app-specific suffixes. For example, if your affiliation is _hcil.snu.ac.kr_ and your experiment nickname is the _patientEMA_, _**kr.ac.snu.hcil.omnitrack.patientema**_ would be reasonable unique package name.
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


### Step 2-2. Follow the Guides for each platform you want to build:
  - **Android**: [[Build an Android App for Experiment|Build-an-Android-App-for-Experiment]]