# Building a Master App

This page covers the undimmed parts of the flow.

![](https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/omnitrack_research_flow_build_master_app.png)



## What is a master app?

Using the research dashboard, you can build and use your own OmniTrack app, connected to your server.

This is the **master version** of OmniTrack, where the full functionalities are unlocked, and exclusive to researchers. We call this a **master app** hereinafter.

With the master app, you can do the following things:

  1. You can use every feature in OmniTrack.
  1. You can export the tracking components designed with the master app, and use them to define _tracking plans_ to be deployed to the study participants. 

## Step 1 - Go to server settings

After signing in the research dashboard, go to **Settings** on the top navigation bar.
  
<img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/building-master/building-master-001.png"/><br><br>

## Step 2 - Initialize the Android build config

  On the _Unlocked OmnitTrack Apps_ panel, click **Initialize** to initialize a new build config for Android.

  <img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/building-master/building-master-002.png"/><br><br>

  Then, a configuration panel will be initialized.

  <!--<img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/building-master/building-master-003.png"/><br><br>-->


## Step 3 - Check Package Name

  A **package name** is a _unique_ key that the Android OS distinguishes the apps.
  The convention is to reverse the parts of the domain of an website of you or your affiliation, and append the app-specific suffixes. For example, if your affiliation is **hcil.snu.ac.kr**, **kr.ac.snu.hcil.omnitrack** would be a reasonable, unique package name.

  The default value is **io.github.omnitrack.[YOUR_EMAIL_ID]**. You can change this.

#### Note that the master app is on a higher level than the experiments in your server. You should maintain only one package name for the master app on your server, and do not put the experiment-specific suffix on the package name.


## Step 4 - Configure a Signing Keystore

  To deploy the APK file to participants' Android devices, you should _sign_ the APK file with your own keystore. 
The keystore file usually has (.jks) extension and **you can use a single keystore file in signing multiple apps**.

  <img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/keystore_structure.png"/>

  A keystore file contains one or more _keypairs_, and each keypair is used for signing an Android app. However, you can use a single keypair for signing all of your OmniTrack android apps, including the master app and the experiment apps.
  
  If you don't have your own keystore file yet, you can generate one in the build configuration panel.

  1. Click **Create New Keystore** button.

      <img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/experiment/keytool_01.jpg" width="400px">

  1. Fill form cells in the dialog, and click **Generate & Download** to generate the keystore file and download. 

      <img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/experiment/keytool_02.jpg" width="600px">

      You must **memorize the following three variables:**
        1. **Keystore password (or store password)**: A main password for the keystore itself. 
        2. **alias**: an alias of keypair. The alias is used as an ID.
        3. **key password (or keypair password)**: a password of keypair. This can be the same value as the keystore password. 

  1. Register your jks file to the **Keystore file** field, and fill up the other fields.


## Step 5 - Validate the Keystore information

  After configuring the keystore information, click **Save Changes & Validate the Keystore**:

  <img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/building-master/building-master-004.png"/><br><br>


  If the information is all set and valid, the button will be replaced with this message:

  <img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/building-master/master_keystore_validation_valid.jpg" width="500"/><br>

  If the information is incomplete or invalid, the panel will notify this:
  
  <img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/building-master/master_keystore_validation_invalid.jpg" width="500"/><br>

  You cannot start a build process until the keystore settings are verified. 

<!--
## Step 6 - Register the Master App to Firebase Project

  You will register the information of the master OmniTrack app to your Firebase project.


  1. In _Project Overview_ page, click **Add new Android App**:

      <img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/firebase/firebase_004.png"/><br><br>

      In the creation panel, copy and paste the **package name** and **signing certificate** from the dialog in **8-6**.

      For app nickname, use a name which clearly explains that the app is the master app.

      <img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/building-master/building-master-006.png"/><br><br> 

  1. Click **Register app** to proceed to the next step.

  1. On the _Download config file_ step, click **Download google-services.json**.

      <img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/firebase/firebase_006.png"/><br><br>
   
  1. Ignore the description about putting the file in the Android source code directory.

  1. Skip the step **Add Firebase SDK** and **Run your app to verify installation**. The OmniTrack backend will handle this under the hood.

      <img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/firebase/firebase_007.png"/><br><br>


## Step 7 - Register google-services.json to the Build Config

  Return to the OmniTrack web, and register **google-services.json** you downloaded in the previous step to the **google-services.json** field.

-->
## Step 6 - Register Third-party API Keys

Because the OmniTrack app makes use of other self-tracking services, you should insert your API key of these services if you want to integrate them. If you do not set the API keys, such services will not be displayed in the app.

One important API key you should add in most cases is the **Google Maps API key**, as the **Location fields** use a Google map view. Follow [[our guide|Generating-an-API-key-for-Google-Maps]] to get a Google Maps API key.

Register the API keys in the _Third-party service credentials_ pane:

<img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/building-master/building-master-007.png"/><br><br> 


## Step 7 - Build the Master App

After you finish the configuration, click the **Start Build** button on the bottom of the panel.

The build process will take about 5 ~ 10 minutes depending on the performance of the server machine. The build process is done asynchronously in the server, so turning off the browser won't hurt the process.

On the panel, you can check whether the build process is ongoing or not:

<img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/building-master/building-master-009.png"/><br><br>
<img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/building-master/building-master-010.png"/><br><br> 

## Step 8 - Download the Master App and Test on Your Device

After the build process finishes, you can see the client information on the _Client Binaries_ list:

<img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/building-master/building-master-008.png"/><br><br> 

You can directly download the installation file, or copy a shortened URL to share with you or colleagues.

#### Do NOT share a master app with study participants. When you conduct an experiment, you will build the experiment-specific version of the OmniTrack app and deploy it to your study participants.


## Step 9 - Registering a Master App Account 

To use the master app, install the app on your Android device and run the app.

<img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/building-master/master_app_signin.jpg"/><br><br> 

* **(a):** This is the first screen you will see. Tap "Create New Account" to create a new account. 
* **(b):** You can register the account using an arbitrary username, but **use the e-mail address that you use for the research dashboard.**
* **(c):** After you successfully create an account, you can use all the features of the OmniTrack app.


---

# Next Step
> Now you are done with the installation. Refer to [[Starting a New Experiment|Starting-a-New-Experiment]] to start your first experiment with OmniTrack!