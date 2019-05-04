# Configuring a Firebase Project

This page covers the undimmed parts of the flow.

![](https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/omnitrack_research_flow_installation_wizard.png)


## Step 1 - Configure a Firebase Project

**Firebase** is an application back-end platform service by Google. OmniTrack For Research makes use of Firebase under the hood, regarding the participants' **authentication**(sign in) via Gmail account, and **cloud messaging**.

Therefore, to allow your OmniTrack server to communicate with Firebase, you must **configure your own Firebase project** and make a connection with your OmniTrack server.

### Initial Configuration of Firebase Project

1. Create new Firebase project at https://console.firebase.google.com
  
    ![](https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/firebase/firebase_000.png)

1. Go to the **Authentication** menu, and click **Set up sign-in method**.

    <img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/firebase/firebase_001.png"/><br><br>

1. Currently, OmniTrack Android app supports Google sign-in only. **Choose Google** as a sign-in provider.

    <img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/firebase/firebase_002.png"/><br><br>


1. (1) Enable the provider, (2) select your email, (3) and save.

    <img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/firebase/firebase_003.png"/><br><br>

1. Now click the cog button beside the Project Overview, and go to **Project settings**.

    <img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/firebase/firebase_008.png"/><br><br>

1. Go to **Service accounts** -> **Firebase Admin SDK** tab -> and click **Generate new private key**.

    <img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/firebase/firebase_009.png"/><br>

    The browser will ask you to download a JSON file. Store the file in your private folder and archive it.<br>**You will need it on the _installation wizard_ of the OmniTrack backend server later.**


## Step 2 - Complete an installation wizard

On your web browser, connect to
```web
[SERVER_ADDRESS]
```

If everything was successful, you will see this screen:

<img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/installation_wizard.png"/>

Follow and complete the steps on the server initialization panel.

1. **Register admin researchers.**
  You can register e-mail addresses of whom will be administrators of the research dashboard, before they sign up. The system will automatically give the admin privileges to researcher accounts with the registered e-mails.

    These are what admin researchers can do:
    1. Approve or reject normal researcher accounts.
    1. Build and manage master apps (covered in the next step).
    1. Explorer mobile app error logs.
    
    **Admin researchers cannot see or access to the experiments that they are not participating in.**

    **Note that you must register your e-mail account to use the research dashboard.**


1. **Set JWT secret.**
  JWT secret is an arbitrary text that is used to securely generated private keys in the authorization process. Insert any arbitrary text you want to use.

1. **Register Firebase admin certificate.**
  Register the JSON file you downloaded from the Firebase Admin SDK settings.

After completing the installation wizard, sign up the research dashboard with the e-mail you registered as a super-user, and sign in.

---

### Next: [[Part 3: Building a master app|Installation-Part-3:---Building-a-Master-Version-of-the-OmniTrack-App]]