Client apps are ones used by **study participants**. Unlike the master app, **client apps have unique package identities**, dedicated to the associated experiment. For example, if the same person participates in two experiments, he or she has *two distinct apps* on his or her smartphone. Most of the build configurations are similar to those of building the master app, but you need to setup some other features to build client apps.

When you initialize the Android configuration on _Client Apps_ page, you can see the panels:

# Build Configuration

<img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/experiment/experiment_002.png">

## Basic App Info

- **App name**: The name displayed on the Android screen.

- **Package name**: 

    The unique package name for your experiment app. **Insert the package name you set for the Firebase app**.

    The package name must follow below rules:
    - It must have at least two segments (one or more dots).
    - Each segment must start with a letter.
    - All characters must be alphanumeric or an underscore [a-zA-Z0-9_].


- **Source code**:
    
    Configure the source code you will use to build an app. The default setting is configured to use the latest code in the _master_ branch of the official repository (https://github.com/muclipse/omnitrack_android).


## Functionality Locks

- **Disable tracker creation** / **Disable trigger creation**
    
    These settings disable participants to add their own tracking entities. Turn them on if participants must use the very entities predefined by you.

- **Hide trigger list** / **Hide service list**

    These settings hide corresponding tabs in the main screen of the app. 

    <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/experiment/client_build_config_lock_trigger_service_tab.jpg" width="400px">


- **Show tutorials**

    When this flag is on, the app shows tutorial popups describing the functionality of the app. This feature is mostly targetted on the scenario where participants are allowed to use OmniTrack's flexible features as they want.
    
    <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/experiment/client_build_config_show_tutorial.jpg" width="350px">


## Android Build Settings

- **google-services.json**

    Upload the json file you downloaded from your **Firebase project** after you added a new Firebase App for this experiment.

- **Keystore file**

    To deploy the APK file to participants' Android devices, you should _sign_ the APK file  with your own keystore. The keystore file has (.jks) extension, and you can generate one on the keystore configuration panel by following the guide in [this step](https://github.com/OmniTrack/omnitrack_research_kit/wiki/Installation-Part-3%3A---Building-a-Master-Version-of-the-OmniTrack-App#step-4---configure-a-signing-keystore)).

- **Keystore password** / **Keypair alias** / **Keypair password**
  
    Designate a key pair for signing this app.

## Third-party service credentials

Because the OmniTrack app makes use of other self-tracking services, you should insert your API key of these services if you want to integrate. If you do not set the API keys, such services will not be displayed in the app.

One important API key you should add in most case is **Google Maps API key**, as the Location fields use a Google map view. You can get the Google Maps API key in their website (https://cloud.google.com/maps-platform).

---
> When you are done with the settings, click **Start New Build** button to start build. The build process would take more than 15 minutes.


# Registering the App Signature to Firebase app

After you built your first app, go to **Server Settings** page.<br>

1. On the **Certified Client Signatures** panel, you can find an entry with the **package name** of your experiment.<br>

    <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/experiment/experiment_003.png"><br>

    **Copy the _Fingerprint_ string to the clipboard.**<br>


1. In your Firebase project, go to **Project Settings** and find the app for this experiment.<br>
 There is a SHA certificate fingerprints_ section. Click **Add Fingerprint**.

    <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/experiment/experiment_004.png"><br><br>

1. Paste the fingerprint copied in **1**, and save.

   <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/experiment/experiment_005.png"><br><br>
    
---

To test the OmniTrack App is successfully connected to Firebase, install the app on your Android device and try signing in with Google. If it succeeds, the Firebase app is allowing your app to use the Google sign-in feature.
