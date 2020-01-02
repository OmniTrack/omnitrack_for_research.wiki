Those who are already using external tracking devices, such as _Fitbit_, _Misfit_, and _RescueTime_ can integrate data from those devices to OmniTrack. 

In the **Services** tab of the home screen, users can choose and activate the external services that they are currently using.

![](https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/animation/anim_app_service_activation.gif)

***

## Where External Services are Used

In the current version of OmniTrack, external services are used in two parts:

1. **To feed measured values to tracker fields**

     Measures provided by external services can be attached to **tracker fields** to autocomplete their values. For example, Fitbit step count can feed number fields, and Fitbit sleep duration can feed time range fields. 
    > See [[Value Connection|Automating-Field-Inputs-through-Value-Connection]] for detailed information. 

1. **As a parameter of data-driven condition logic**
    
    Measures provides by external services can be attached to data-driven condition logic for **triggers or reminders**. The system can watch the designated measure values and actuate triggers or reminders when the values pass thresholds. For example, OmniTrack can send reminders when daily step count exceeds 5000 steps.
    > See [[Condition Settings for Triggers and Reminders|Condition-Settings-for-Triggers-and-Reminders]] for detailed information.

## Activating Services
To make use of the external services, the services must be activated in advance. In the service list, services with **Activate** button are not activated ones. Pressing the **Activate** button leads to the service activation page. Most third-party services require signing in with the service account (e.g., a user needs a Fitbit account to activate the Fitbit service).
