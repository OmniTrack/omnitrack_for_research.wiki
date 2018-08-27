This page describes how to manage Google Firebase Project paired with your OmniTrack backend server.

**Firebase** is an application back-end platform service by Google. The OmniTrack Research Kit makes use of Firebase under the hood, regarding the participants' **authentication**(sign in) via Gmail account, and **cloud messaging**.

Therefore, to allow your OmniTrack server to communicate with Firebase, you must **configure your own Firebase project** and make a connection with your OmniTrack server.


### Relationship between Firebase and OmniTrack Research Server

<img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/firebase/omnitrack_research_structure.png"/>

On your OmniTrack backend server, you can conduct an arbitrary number of experiments simultaneously (purple rectangles)

For each experiment, you build an independent OmniTrack client app tailored to a single experiment (orange rectangles).

For your OmniTrack server, you configure a Firebase project which is semantically paired to your server. 

To make your client apps independent each other (i.e., let the client device recognize them as different apps if installed on the same device), you need multiple **Firebase Apps**, each of which has a **unique package name**, defined in the Firebase project. 

### Initial Configuration of Firebase Project
