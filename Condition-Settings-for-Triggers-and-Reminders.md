Triggers and reminders share the same conditioning logic for actuation. A basic type of condition can be chosen when creating a new trigger or reminder.

## Time-based Condition

![](https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/app/conditions/time_condition_overview.jpg)

The time-based condition has three types that can be selected with the topmost combobox.

### Common properties 
* **Repeat:** When this property is turned off, the condition is actuated **only once**. This means that the trigger or reminder is turned off automatically after being actuated once. If the property is turned on, the condition is repeated. Also, the days of the week and finish date can be configured if the repeat property is on.

### At specific time points (Alarm)
The condition is actuated once a day, at the designated time. The minimum time unit is _minute_. If the condition is set to be repeated, it is actuated every day. 

### Repeated with interval (Interval)
The condition is repeatedly actuated based on the interval length of time. An hour-unit time window can be designated to limit the range of actuation within the day.

### At random moments (Sampling)

![](https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/app/conditions/random-sampling-points.png)

The condition is actuated at random-sampled moments of the day. This type of configuration is especially helpful for implementing the **Experience Sampling** mechanisms.
**The repeat property is always on for this type.**

## Data-driven Condition

![](https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/app/conditions/data-driven-condition.png)
