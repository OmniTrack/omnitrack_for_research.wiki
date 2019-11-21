In some cases, you may want to allow the study participants to modify their trackers or create new trackers as they want. By default, participants cannot modify their tracker setup.

To modify the customization permission settings, you should use the **Plan Builder** in the experiment dashboard.

1. In the experiment dashboard, go to the **Tracking Plans** page.

1. In the tracking plans list, open a *plan builder* by clicking the **pencil icon** on the plan you want to edit.
    <img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/experiment/tracking_plan/open_plan_builder.jpg">

1. In the plan builder, you can configure the permissions of customization for each entity level: app-level, tracker-level, trigger/reminder-level, and field-level.

***

## App-level Customization Permissions

The app-level permissions cover the settings that are applied to the application level. Each tracking plan can have its own settings.

To configure the app-level permissions, click the **Configure..** button on the leftmost panel.
  <img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/experiment/tracking_plan/app_level_permission_button.jpg">


You will see the panel showing the list of the permissions.

  <img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/experiment/tracking_plan/app_level_permissions.jpg">



### Add new trackers
Allows participants to create new trackers as they want. The users possess full authority on the trackers that they created, although those trackers will also be shown in the tracking data list.

### Access the triggers tab
Displays the *Triggers* tab on the main page of the application. If participants don't have to manage their own triggers, this permission need not be allowed.

### Access the services tab
Displays the *Services* tab on the main page of the application. If participants don't have to manage external services, this permission need not be allowed.

### Use the shortcut panel
A shortcut panel for bookmarked trackers is displayed on the notification drawer. If not allowed, participants cannot use the shortcut panel. Even if it is allowed, participants are able to disable the shortcut from the app settings or the entire notification for OmniTrack in the system settings.

### Use screen widgets
Allows participants to place a shortcut panel as a screen widget on the Android home screen.

***

## Tracker-level Customization Permissions

Each tracker in a plan holds its own permission settings. The tracker-level permissions can be configured by clicking the **Configure..** button on the tracker detail panel:

  <img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/experiment/tracking_plan/tracker_level_permission_button.jpg">


You will see the panel showing the list of the permissions.

  <img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/experiment/tracking_plan/tracker_level_permissions.jpg">


### Visible to participants
Allows this tracker to be shown on the list. Useful when you want to hide the tracker from participants. Even if the tracker is hidden, participants can log the items when they receive a reminder on it. Also, the tracker item is logged if it is attached to a trigger. 

> If **Visible to participants** is disallowed, all other permissions are automatically disallowed because participants cannot access the tracker manually.

### Access the item list
Allows participants to access the item list of the tracker. Disallow this permission if you want to prevent participants from browsing the items they recorded.

### Modify the items
Allows participants to modify the items they recorded. If allowed, participants may remove items or edit the item content after logging. 

> If **Access the item list** is disallowed, **Modify the items** is automatically disallowed because participants cannot access any items.

### Access the visualization page
Allows participants to open the visualization page for the tracker.

### Manual input without receiving a reminder
If allowed, participants can tap on the tracker in the list, and record an item whenever they want. If this permission is disallowed, participants cannot manually access the tracker input screen.

***

## Trigger- and Reminder-level Permissions

Each trigger or reminder in a plan holds its own permission settings.

<img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/experiment/tracking_plan/trigger_level_permissions.jpg">

### Visible to participants
Allows this trigger/reminder to be shown on the list. Even if the trigger or reminder is shown to the participant, the participant cannot turn off the switch of it.