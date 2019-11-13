**Informed consent** is a process for getting permission before conducting a human-subject intervention study. Through informed consent, researchers ensure that participants voluntarily participate in the study, by describing what information will be collected and how it will be reported. If you are going to use OmniTrack for **research purposes** and are employed by an **academic institution**, your study probably must be approved by the Institutional Review Board (IRB).

To ease the process of obtaining informed consent from participants, OmniTrack For Research supports **in-app consenting**. 

### **If you plan to use paper-based consents in person, you may skip this page.**



In the **Informed Consent** page of an experiment dashboard, You can configure a consent document and preliminary questionnaire. By default, neither is defined and nothing is asked at the initial signup process.

![](https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/experiment/consent/experiment_consent_page.png)

## Configuring Informed Consent Document

Click **Write a Consent** on the *Consent Form* panel.

![](https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/experiment/consent/experiment_consent_consent.png)

The consent form can be written in [Markdown](https://guides.github.com/features/mastering-markdown/) format. The right-side panel shows a realtime preview.


## Configuring Preliminary Questionnaires

Click **Define Questionnaires** on the *Preliminary Questionnaires* panel.

![](https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/experiment/consent/experiment_consent_questionnaires_config.png)

Preliminary questionnaire is defined in JSON and it builds a form by [JsonForm](https://github.com/jsonform/jsonform) library. You can refer to [JsonFrom Playground](https://jsonform.github.io/jsonform/playground/index.html) to learn what kinds of input forms can be configured. 

The answer is stored in the participant's account.

***

In the client app, participants go through up to these three steps after the initial sign in.

![](https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/experiment/consent/experiment_consent_process.jpg)

1. First, an invitation code is required.
1. If informed consent is configured, consent approval is asked.
1. If preliminary questionnaire is configured, the questionnaire form is asked.