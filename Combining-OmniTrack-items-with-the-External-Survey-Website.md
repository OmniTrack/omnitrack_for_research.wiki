_This page is under construction._

You can let participants answer an additional survey on the external website, for each input of the OmniTrack item. The redirection can be configured per tracker, in the **tracking packages** page in the **experiment dashboard**.

The redirection URL can be any arbitrary one, including a survey link of **Qualtrics** and **SurveyMonkey**.

### Configuration of the Survey Service

- **Redirect to specific URL when completed the survey**

    When the survey is complete, the service must redirect to **[ANY_URL]?code=[ANY_VALUE]**. For example, configure the survey to redirect user to **http://localhost?code=1**, when the user completed the survey.

   - In **Qualtrics**, for instance, go to **Survey Options** > **Survey Termination** > **Redirect to a full URL**. 

- **Return data to the OmniTrack item's metadata**

    When you redirect participants when they completed the external survey, you can return arbitrary value table to the paired OmniTrack item's metadata. Just concatenate the key-value pairs to the redirection URL:

    [ANY_URL]?code=[ANY_VALUE]**&KEY1=VALUE1&KEY2=VALUE2**...

    Major survey services usually provide built-in variables that can be used in the redirection URL. 
    - In **Qualtrics**, for instance, the URL **http://localhost?code=1&surveyResponseId=${e://Field/ResponseID}** saves the response id in the metadata of the OmniTrack item.

- **Receiving metadata of the OmniTrack item in the survey service**

  When opening the survey webpage from the OmniTrack input screen, OmniTrack also sends _the item's metadata_ via [Query string](https://en.wikipedia.org/wiki/Query_string) appended to the _survey URL_. The metadata is also stored in the OmniTrack server and can be accessed in the researcher web. Many survey services support receiving Query string when accessing their survey page: For example, Qualtrics support such feature named the [Embedded Data](https://www.qualtrics.com/support/survey-platform/survey-module/survey-flow/standard-elements/embedded-data/). To display the Embedded data sent from OmniTrack in the Qualtrics answer list, you must define fields you will receive in Qualtrics settings.

Here are list of metadata fields that an OmniTrack item may contain:

|Field|Type|Description|
|---|---|---|
|**itemId**|`String`|The ID of the corresponding OmniTrack item. Use this value to pair the survey answer with the OmniTrack item.|
|**userId**|`String`|The ID of the OmniTrack user.|