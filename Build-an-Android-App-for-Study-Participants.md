**Study apps** are clients used by **study participants**. Unlike the master app, **study apps have unique package identities**, dedicated to the associated experiment. For example, if the same person participates in two experiments, he or she has *two distinct apps* on his or her smartphone. Most of the build configurations are similar to those of building the master app, but you need to configure some other features to build study apps.

When you initialize the Android configuration on _Study Apps_ page, you can see the panel similar to the one you used for the master app.

## Step 1 - Configure Basic App Info

- **App name**: You can override the name of the app displayed on an Android screen, instead of "OmniTrack."

- **Package name**: Use a **unique** package name dedicated for **the current experiment**. One convention is to append an experiment-specific suffix to your master app's package.

  For example, if the master package name is **io.github.omnitrack.yhkim** and your package name could be **io.github.omnitrack.yhkim.ema**, with "ema" as an experiment-specific suffix.

## Step 2 - Register a signing keystore file
  You can use the same alias as the one you've used for building a master app. 

  Refer to **Step 4** in [[the master app build guide|Installation-Guide-Part-3#step-4---configure-a-signing-keystore]].

## Step 3 - Build a study app
  It takes about 5~10 minutes depending on the performance of the server machine.

After the build process finishes, you can see the client information on the _Client Binaries_ list:

<img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/experiment/experiment_apps.png"/><br><br> 

  - **App Version:** The version of the app. If you use the official Github repository, this version would be exactly the same as the one defined in version.properties of the app source code (https://github.com/muclipse/omnitrack_android/blob/master/version.properties).

  - **Click to Publish:** The app will not be released unless you publish it by clicking this button. After a new release is published, the participants who have been using the older version of the app will receive an update notification dialog in the application. 

## Now you are ready to deploy the study app!

Publish the application and send a link to participants. Also, don't forget to send an invitation code to them.