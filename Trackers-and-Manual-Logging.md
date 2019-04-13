# Trackers and Fields: Customizing Data Format and Input UIs

## Overview

**Tracker** is a unit of data collection in OmniTrack. A spreadsheet table is analogous to a tracker. Imagine you are collecting data points in an **Excel table**. At first, you would make columns each of which stands for a field of your data entry. When inserting a data point, you will append a row in the table. Configuring a tracker is similar to this. The following analogy would be intuitive for you:

| Data table | OmniTrack Tracker |
|------------|-------------------|
| Column     | Field             |
| Row        | Item              |


In the OmniTrack app, a user can manage multiple trackers at once, producing multiple data tables semantically.

## Fields

![](https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/animation/anim_app_tracker_field_composition.gif)

**Field** is a construct of data schema, which stands for one variable and populates an input widget. A combination of fields forms the schema of the tracker and the structure of the input page.

### Supported Field Types

There are 9 types of fields in terms of data type and they can be configured to build 13 types of input widgets in terms of UI.

For a detailed description of the supported fields, refer to [[List of Supported Tracker Field Types|List-of-Supported-Tracker-Field-Types]].

### Configuring Fields
In _tracker details_ page, you can access to _field details_ page by either tapping on an input widget preview on each field or clicking a spanner button. 

In _field details_ page, users can configure properties of the fields. The list of properties depends on the type of the field, but there are also common properties:

  1. **Required:** If the field is set 'required', the user cannot insert a new item if this field value is empty. 
  1. **Value Autocompletion:** Configures the **Value Connection** settings. See [[this guide|Value-Connection:-Automating-Field-Inputs]] for more information.
  1. **Fallback Value Rule:** Defines a rule on a default value of the field. For example, a fallback rule of time point fields is set to be 'present time' by default. If value autocompletion is set, this rule is activated if the autocompletion fails.


### Policy on the On-the-go Modification of Fields
During the data collection process, fields in a tracker can be edited, removed, or added at any time, regardless of the existence of dataset. 

When fields in a tracker were modified, the previous tracker items *are not affected in terms of their raw data*. However, the way how they are displayed in item lists follows the latest schema of the tracker.

#### When properties in a field were modified:
Values of the modified field are reformatted according to the property configuration. Note that the reformatting is reversible because raw values are not affected by the property modification.

#### When a field was removed:
Values of the removed field are not displayed to the user.

#### When a new field was added:
For previous items, values of the newly-added field are displayed as *empty*. Note that adding a new field with the same name as the field that had been removed before will not restore the removed field.

***

## Shortcut Panel to Lower the Capture Burden

![](https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/app/shortcut_panel.jpg)

To provide easy access to the trackers, users can **bookmark** trackers on the **shortcut panel** that resides on the notification drawer.
To toggle a tracker on a shortcut panel, configure **Show on Shortcut** property in **tracker details page**.

The shortcut panel can contain up to 5 trackers at once. Shortcut panel provides two types of actions to streamline tracking:

  1. **Screen Open**: The tracker input screen is opened immediately.

      ![](https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/animation/anim_app_tracker_shortcut_open.gif)

  1. **Instant Logging**: A new item is recorded immediately without opening the input screen. This functionality effectively reduces the capture burden of trackers with simple schema but requiring manual initiation (e.g., recording the time of allergic reactions). 

      ![](https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/animation/anim_app_tracker_shortcut_instant.gif)

 Each tracker area has two clickable regions that behave differently on click:

1. **Tapping on a Name Region**: _Screen Open_ is prioritized.
    * **If the tracker contains one or more fields** => Screen Open
    * **If the tracker contains no fields** => Instant Logging

1. **Clicking a Round Button**: _Instant Logging_ is prioritized.
    * **If the tracker contains no _required_ fields** => Instant Logging 
    * **If the tracker contains one or more _required_ fields** => Screen Open