Depending on the study design, you need to decide the participants' scenario of tracking. A typical scenario is where participants use a **predefined set** of trackers, triggers, and reminders. In other cases, **participants define their own trackers** on their own or in collaboration with other people. A scenario where a pair of a dietitian and a patient configure a tracker together to fit in the patient's lifestyle could be such case.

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


# Defining Tracking Packages

If you want to define the tracking schema and associated triggers or reminders beforehand, you must use **Tracking Packages**, JSON schematics for trackers, triggers, and reminders. When a new participant joins the experiment, a designated tracking package populates the entities defined in it into the participant's account.

