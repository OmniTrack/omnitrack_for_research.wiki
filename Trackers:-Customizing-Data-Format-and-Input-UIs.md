## Overview

**Tracker** is a unit of data collection in OmniTrack. A spreadsheet table is analogous to a tracker. Imagine you are collecting data points in an **Excel table**. At first, you would make columns each of which stands for a field of your data entry. When inserting a data point, you will append a row in the table. Configuring a tracker is similar to this. The following analogy would be intuitive for you:

| Data table | OmniTrack Tracker |
|------------|-------------------|
| Column     | Field             |
| Row        | Item              |


In the OmniTrack app, a user can manage multiple trackers at once, producing multiple data tables semantically.


## Fields

**Field** is a construct of data schema, which stands for one variable and populates an input widget. A combination of fields forms the schema of the tracker and the structure of the input page.

There are 9 types of fields in terms of data type and they can be configured to build 13 types of input widgets in terms of UI.

***

### Short Text
Receives short open-ended text answer.

#### Supported Widgets
* Single-line text form

***

### Long Text
Receives long open-ended text answer.

#### Supported Widgets
* Multi-line text area

***

### Number
Receives a numeric input. The value is handled as _BigDecimal_ so it can represent almost infinite range of real number.

#### Supported Widgets
* Single-line number form with inc/dec arrow buttons

***

### Rating
Receives a _fractional_ score from 0 to 1. However, depending on the type of the input widget, the value is represented differently. 

#### Supported Widgets
* Start rating slider: value is represented as the number of stars.
* Likert scale slider: value is represented as a mapped result on the scale.

***

### Time Point
Receives a **point** in time. Under the hood, the value is stored as a set of a **unix timestamp** (the number of milliseconds that have elapsed since 00:00:00, 1 January 1970) and the **time zone** name. Depending on the widget settings, the value is formatted when shown to users.

#### Properties:
* Granularity: Day | Minute | Second

#### Supported Widgets:
* Time picker

***

### Timespan:
Receives a **range** in time. Under the hood, the value is stored as a pair of **unix timestamp** (the number of milliseconds that have elapsed since 00:00:00, 1 January 1970) and the **time zone** name. Depending on the widget settings, the value is formatted when shown to users.

#### Properties:
* Granularity: Day | Minute

#### Supported Widgets:
* Time range picker

***

1. Location:

1. Photo:

1. Audio note:

1. Choice:

