**Reminders** are used to inform users to input a new tracking entry, delivered as a system notification. Reminder is a useful technique when the tracker need to be manually recorded punctually, periodically, or around specific moments.

![](https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/animation/anim_app_reminder_setting.gif)

## Configuring a Reminder

Reminders for a tracker are managed in **reminders** tab of _tracker details_ page.

Press **+** button to add a new reminder.

### Condition Settings 
Reminders are fired based on their condition settings. Regarding condition settings, refer to [[Condition Settings for Triggers and Reminders|Condition-Settings-for-Triggers-and-Reminders]].

### Message Displayed on Reminders
By default, a reminder notification says 'Please log the [tracker name] entry.' To override this with a custom message, configure this property.

### Expire when delayed
By default, reminder notifications remain on the notification drawer until a new item is logged for the tracker. To make notifications from the reminder expire after some time, configure this property.

## Behaviors of Reminder Notifications
![](https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/app/reminder_notification.jpg)

### Basic Behaviors
* Only one latest notification remains for each tracker.
* Reminder notifications are not dismissed unless a new item for their trackers is actually recorded.
* Tapping on a notification opens a tracker input screen, and the notification is not dismissed.

### Description on Notification UI
1. **Main message**: The text can be replaced by defining the **Message Displayed on Reminders** property.
1. **Sub message**: The text cannot be changed. If the **Expire when delayed** property is on, the actual expiry time is also displayed.
1. **Respond now**: Tapping this action opens a new tracker input page. As mentioned earlier, _this action does NOT dismiss the notification_.
1. **Skip response**: Force dismiss the notification without responding it.