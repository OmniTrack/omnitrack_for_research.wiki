This page lists up the types of fields that can be used in the OmniTrack app.


## Short Text
Receives short open-ended text answer.

#### Supported Widgets
* Single-line text form


## Long Text
Receives long open-ended text answer.

#### Supported Widgets
* Multi-line text area

## Number
Receives a numeric input. The value is handled as _BigDecimal_ so it can represent almost infinite range of real number.

#### Properties
| Property | Description |
|:------------|:-------------------|
| **Unit position** | None \| Front \| Rear. Defines the positions of the unit text relative to the digits.|
| **Unit text** | The name of the unit.|
| **Pluralize unit** | If turned on, the unit text is pluralized based on the [evo-inflector](https://github.com/atteo/evo-inflector) library. For example, if the unit text is *step*, it will be displayed as 'step' or 'steps' depending on the value. |
| **Show commas** | Defines whether to put commas for every 3 digits. |
| **Show fractional part** | Defines whether the value is treated as an integer or a decimal. |
| **Inc/dec unit** | Designates the amount of increase and decrease in the value when pressed the arrow buttons. |

#### Supported Widgets
* Single-line number form with inc/dec arrow buttons

## Rating
Receives a _fractional_ score from 0 to 1. However, depending on the type of the input widget, the value is represented differently. 

#### Supported Widgets
* Start rating slider: value is represented as the number of stars.
* Likert scale slider: value is represented as a mapped result on the scale.

## Time Point
Receives a **point** in time. Under the hood, the value is stored as a set of a **unix timestamp** (the number of milliseconds that have elapsed since 00:00:00, 1 January 1970) and the **time zone** name. Depending on the widget settings, the value is formatted when shown to users.

#### Properties:
* Granularity: Day | Minute | Second

#### Supported Widgets:
* Time picker

## Timespan:
Receives a **range** in time. Under the hood, the value is stored as a pair of **unix timestamp** (the number of milliseconds that have elapsed since 00:00:00, 1 January 1970) and the **time zone** name. Depending on the widget settings, the value is formatted when shown to users.

#### Properties:
* Granularity: Day | Minute

#### Supported Widgets:
* Time range picker

## Choice
Receives the result of selection from a list. The value stores an id or ids of selected elements.

#### Properties
| Property | Description |
|:------------|:-------------------|
| **Allow multiple selections** | If turned on, the input widget becomes **checkboxes**. Otherwise, the widget becomes **radio buttons**. |
| **Entries** | Defines a list of selectable text elements. |
| **Allow Adding Entries in Form** | If turned on, a user can append new selectable element to the field. Note that the appending action modifies the **entries** property. |

#### Supported Widgets:
* Checkbox list
* Radio button list


## Location
Receives a location on the Earth. Stores latitude and longitude. Note that this field does not support a semantic location (e.g., home, workplace) label.

#### Supported Widgets:
* Location picker that wraps Google Maps

## Photo
Receives an image file upload. 

#### Supported Widgets
* Image picker that supports uploading image from either the gallery or the camera.

## Audio Note
Receives an audio file recorded from microphone.

#### Supported Widgets
* Audio recording widget
