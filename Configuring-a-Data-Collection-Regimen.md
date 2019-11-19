Depending on the study design, you need to decide the participants' scenario of tracking. A typical scenario is where participants use a **predefined set** of trackers, triggers, and reminders. In other cases, **participants define their own trackers** on their own or in collaboration with other people. A scenario where a pair of a dietitian and a patient configure a tracker together to fit in the patient's lifestyle could be such case.

In OmniTrack, experiments can be designed by using two components: **participant grouping** and **tracking plans**.

To devise your experimental design, check these questions:

1. **Are participants to use predefined trackers?**
    - **Yes (Participants are given predefined tracking components to use)**: <br>🡒 Define tracking plans.
    - **No (Participants are free to customize or create their own trackers)**: <br>🡒 Skip defining tracking plans.

1. **Will participants be partitioned into groups with different experiences of tracking?**
    - **Yes (Multiple groups):** Define multiple groups.
    - **No (No groups):** Use a default group.



<!--
<table>
  <tr><td rowspan=2 colspan=2 width=20%></td><td colspan=2><b>Will participants be partitioned into groups with different experience of tracking?</b></td></tr>
  <tr><td><b>Yes</b> (Multiple groups)</td><td><b>No</b> (No groups)</td></tr>
  <tr><td rowspan=2><b>Are participants to use predefined trackers?</b></td><td><b>Yes</b> (Participants are given predefined tracking entities to use)</td> 
  <td>
    - Define multiple groups<br>- Define tracking packages
  </td>
  <td>
     - Use a default group<br>- Define a tracking package
  </td>
  <tr><td><b>No</b> (Participants are free to customize or create their own tracking entities)</td>
  <td>- Define multiple groups<br>- Skip defining tracking packages</td>
  <td>- Use a default group<br>- Skip defining tracking packages</td>
  </tr>
</table>
-->


***


# Defining Tracking Plans

> Skip this step if you do not need predefined tracking components.

If you want to define the tracking schema and associated triggers or reminders beforehand, you must use **Tracking plans**, JSON documents defining a set of trackers, triggers, and reminders. For instance, a plan for an experience sampling study may consist of a tracker and an EMA reminder assigned to it. When a new participant joins the experiment, a designated tracking plan populates the components defined in it into the participant's account.

Tracking plans can be exported from the master app: After you use the **master app** for designing and testing the tracking experience, you can select specific components and export them as a tracking plan into the experiment.

> For a detailed description on OmniTrack mobile experience, see **OmniTrack App Specification** section in the sidebar.

### Exporting a Tracking Plan from the Master App

1. In the master app, click the hamburger menu button at the top-left corner of the home screen.
1. Click **Export a Tracking Plan**.

<img src="https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/experiment/tracking_plan/export_tracking_plan_button.jpg" width=80%><br>

3. Select trackers, triggers, and reminders to export. You can select multiple components at once. Click **Export** and choose **Instant Share to Research Kit**.

![](https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/experiment/tracking_plan/export_tracking_plan.jpg)

4. In the experiment dashboard, go to the **Tracking Plans** page and click **Add New Tracking Plan**.

5. In the dialog, choose **From Instant Share** and **insert the 4 digits** displayed on your master app screen. 

![](https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/experiment/tracking_plan/export_tracking_plan_add.jpg)

6. Click **Load** and **Add Tracking Plan** to complete the creation process.

> You can enable participants a certain level of customization for their tracker settings. Refer to the [[Controlling Participant-side Customization|Controlling-Participant-side-Customization]] page.

***

# Configuring Participant Groups

> Use the default group if you do not need multiple participant groups.

Participants can be partitioned into groups in the experiment. Each group may hold one tracking plan that will be populated into the group members' accounts when they first join the experiment. 

**Note that a participant cannot switch into another group without dropping and rejoining the experiment.**

In **Groups** page, you can manage the group list of the experiment. By default, a default group is already defined when creating an experiment:

![](https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/experiment/groups/experiment_group_list.png)

By clicking **Add New Group** button, you can add a new group with name and a tracking plan:

![](https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/experiment/groups/experiment_group_new.png)

Group names and assigned tracking plans can be changed anytime. **Note that the change of assigned tracking plan is applied to future participants.**


***

# Configuring Invitations

Invitations are **entry points** for study participants to an experiment, plus groups. Each invitation has a **unique access code** that is required to activate the participant account in app. <!-- Each participant in the group should receive the same access code.--> 

There are two ways of connecting invitees to groups:
- Assign invitees to a specific group.
- Assign invitees to a randomly selected group.

For example, if you experiment has two groups (A, B) defined, you can configure invitations by either of two options:
- Make two invitations each of which assigns invitees to group A and B, respectively.
- Use one invitation that randomly assigns invitees to either of the groups.

To create a new invitation, click **Add new invitation** in the **Invitations** page.

![](https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/experiment/invitation/experiment_invitation_new_dialog.png)

The **Invitation Code** is what participants should insert when they first sign in the client app. You can designate a specific code or generate a random string by leaving the form blank.

![](https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/experiment/invitation/experiment_invitation_list.png)

In the invitation list, you can copy the code and share it with associated participants.