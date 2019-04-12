![](https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/amination/anim_app_tracker_value_connection.gif)

For each tracker field, you can configure **Value Connection** to let the system insert the field value from other sources.
Value connection can be configured in the field detail page. Once configured, a visual indicator is displayed under the field.

## Mechanism of Value Connection
The value-connected fields are automatically filled when **initiating** the logging of the tracker. 

1. **Opening The Tracker Input Page**

    When a user opens the tracker input page, all the value-connected fields are actuated and retrieves values from their connected sources.

1. **Instant Logging (On shortcut panel or app widget)**

    When a user initiates the instant logging on a shortcut panel or an app widget, a new item is recorded with all the value-connected fields filled.

1. **Trigger Logging**

   When a trigger is actuated, a new item is recorded with all the value-connected fields filled. 


## When Value Retrieval Fails
There are occasions when OmniTrack fails to retrieve a value for a value-connected field. For example, if the source requires a network connection and the smartphone is not connected to the internet, OmniTrack cannot request to the source. If the value retrieval fails, the field follows the **fallback policy** settings for it. If no fallback policy is set, the field gets an empty value.

## Connectable Sources
* Measures from the external services
* Metadata from the attached data-driven triggers


