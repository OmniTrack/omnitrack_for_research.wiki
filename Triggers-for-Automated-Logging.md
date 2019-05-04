OmniTrack takes a *semi-automated tracking* approach by combining manual capture and automated capture using triggers. Once triggers are fired, OmniTrack retrieves tracking values from external services and automatically logs new tracker items.

Triggers are managed in the **triggers tab** next to the trackers.

## When to Use Triggers?
Triggers are used when you need to automate the entire input session. <!--This means that every field in the tracker should have proper fallback value rules or [[value connection|Value-Connection:-Automating-Field-Inputs]].--> The following are the example scenarios that triggers are useful:
* Stamping GPS location (by location field) every 5 minutes.
* Integrating multiple health services into a single tracker and collecting daily health measures every night.
 

## Configuring Triggers

### Condition Settings 
Triggers are fired based on their condition settings. Regarding condition settings, refer to [[Condition Settings for Triggers and Reminders|Condition-Settings-for-Triggers-and-Reminders]]

### Send notification on logging
If turned on, the trigger sends a notification when it is fired and record a new item. If the trigger is to be fired very often (e.g., in a 30-sec interval), turning this property on would be annoying. 

### Assigned Trackers
Manages a list of trackers that are assigned to the trigger. When the trigger is fired, the assigned trackers are recorded simultaneously.

  <img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/app/trigger_config.jpg" width=450>

**If no trackers are assigned, the trigger switch will not be turned on**.

<img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/app/trigger_switch_fail.jpg" width=450>


## Mechanism of Logging by Trigger

Triggers are activated only **when the switch is on**.

<img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/app/trigger_switch.jpg" width=450>



Basically, a trigger logs a new item just like the **Instant Logging** in [[Trackers and Manual Logging|Trackers-and-Manual-Logging#shortcut-panel-to-lower-the-capture-burden]] page.