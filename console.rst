
.. _console:

Console
=======

.. contents::
 :local:  
 
The console provides a view of the individual records so that they can be managed.  It is a key component of the Case Management 
capability but is also useful when tracking
submitted result for an Evaluation. 

To get here select the menus *Modules* and then *Console*.

Data Views
----------

Table
+++++

.. figure::  _images/console.jpg
   :align:   center

   The Console
   
Records are shown in order with most recent at the top.  

Map
+++

The map show the location of cases if they include GPS coordinates.  Clicking on a location will show the details of the case.

Chart
+++++

.. figure::  _images/cm-charts1.jpg
   :align:   center
   :alt:  Shows the 4 charts included in the chart page

   Chart View

The chart tab currently show 4 vertical column charts:

*  Status.  For the cases currently included shows the frequency of each status value.
*  Assigned.  For the cases currently included shows how many cases are assigned to each person.
*  Alert.  The frequency of alerts that have been triggered by the cases.
*  Criticality.  The frequency of occurrence of values in the criticality column.

.. _console-filters:

Changing the records and columns displayed
------------------------------------------

Records
+++++++

The top half of the page contains the record filters.  These are:

* **Project:** Choose the project containing the survey.
* **Survey:** Select the primary survey, that is the one whose data you want to view.
* **Oversight Survey:** Choose a second survey containing questions that you want to add or edit in the primary survey.
* **Form:** The name of a subform whose data you want to view.  This defaults to "none" which means show the data from the main form.
* **Date Question:** If you only want to see data within a date range then use this to choose the date question that you want to filter by. For example the Upload time, start time of the survey or any other date question in the survey.
* **From Date:** The start date of the filter.
* **To Date:** The end date of the filter. This date range is inclusive, so all date that falls on the selected dates and any date between will be shown.
* **Include Deleted:** Select this if you want to see records that have been deleted.
* **My records:** Records that you have selected for editing.
* **Unassigned Records:** Records that no one has selected for editing.
* **Other Records:** Records being edited by other people.
* **Filter:** This is the advanced filter. For help on how to use this click on the (i) info symbol.  An example might be: ${age} < 25.  This would then only show records where the answer to the question "age" was less than 25.
* **Max Records:** The maximum number of records you want to load.  If you set this to 0 then all records will be loaded.  By default this is set to 1,000 so that loading does not take too long when you have a lot of data.  If you have a lot of records you may want to apply other filters to find the ones you are interested in.
* **Show Entries:** Show records in pages with the specified number of rows.  This filter is found just above the table on the left.
* **Include Completed Cases** Include cases that have a completed status and are not assigned to a user.  By default these are not shown.
* **Search:** Only show records which have the specified text somewhere within them.

Select Filters
^^^^^^^^^^^^^^

A drop down select is automatically created for each question of type select_one and placed underneath the colum that it filters.

.. figure::  _images/filter.jpg
   :align:   center

   A select filter on gender

Sorting
^^^^^^^

Clicking on a column heading will sort on that column.  Clicking again will change the sort direction.

Columns
+++++++

Click on the settings button, as shown below, in order to access the columns dialog.

.. figure::  _images/console_settings.jpg
   :align:   center

   The settings button
   
The dialog allows you to select the columns that are shown and the order in which they should be shown.

.. figure::  _images/console-columns.jpg
   :align:   center

   The columns dialog

Assigning a case to a user
--------------------------

A person with :ref:`Admin<security-groups>` privilege can click on the "Assign User" button to assign the case to 
any user who has access to the survey. Administrators can reassign cases to different people using this button. They
can also set a case to "Unassigned" by assigning it to "None".   From version 25.01 of the server a user can be given the
security privilege :ref:`Console Admin<security-groups>` and they too can assign users on the console without having all the
other privileges of an administrator.

Any person with :ref:`Analyst or Manage Data<security-groups>` privilege can click on the "Lock for Editing" button
to assign themselves to an unassigned case. If the user has finished with a case they can click the "Release" button
to send it back to unassigned.

From version 26.12.01 a bundle can allow a case to be assigned to several people at once, see :ref:`multiple_assignees`.

Editing a record
----------------

Using Oversight Surveys
+++++++++++++++++++++++

Restricting editing of records to using oversight surveys provides a lot of control over what can and cannot be changed.
For example you may have a survey that is used to record customer feedback.  The back office staff are allowed to change
the original status and add comments and resolution but they cannot change any other information collected in the original
feedback.  In this case the oversight form will just have the questions that the back office staff can change.

1.  Select the oversight survey that has the questions to be changed,  the available oversight surveys are those
    surveys in the same group as the main survey
2.  Select the record to be edited
3.  Lock the record.  Only the person who has locked a record, and therefore assigned it to themselves, can
    edit the record.  Administrators can assign records, including those currently locked, to someone else.
4.  Click on the edit button

From version 25.01 of the server this will open the oversight form in a WebForm for editing.  WebForms allow you to include
relevance rules in your oversight forms just as you do in normal data surveys.  However WebForms do not support the "source" parameter
of questions that make annotating answers to other questions easy.  Instead you can do this annotation in the "View" mode.

The user will need **manage data** or **enumerator** security privilege to click on the green edit button to open the oversight form.  T

Oversight survey specific configuration
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

For the most part an oversight survey is the same as a normal survey and you just specify it in the console as being used as an oversight survey,
in other words for editing data in the console.  To allow a survey to be used in this way it needs to be loaded into the same group as the survey
whose data you are editing.

There are some configuration settings you can use with oversight surveys:

#.  In the survey settings make it explicit that the survey is for oversight.  If you do this the survey will not be downloaded to fieldTask or
    made available via Web Forms.  Conversely you can specify that a survey is for data collection only so that it cannot be selected as the editing
    survey in the console.
#.  For a text question specify a source parameter which points to an image question.  For example:  "source=issue_photo".  This will cause the text
    question to be automatically populated with labels identified in the image. The AWS Rekognition service is used to do this.

View Records and Annotation
---------------------------

The view button can be clicked even when a record is not locked in order to get a detailed view of the record data.  From version 25.01
this is also where you will also do annotations.   This means that updates can be made to questions that reference other questions using a
source parameter even when the user has not locked the record.

Annotating Answers
++++++++++++++++++

You may have collected image, audio or video data and you want to label that media or transcribe it into text.  If it is a text question
you may want to translate that response into a different language.

To do this:

#.  Create a text question in an oversight survey to hold the annotation
#.  Add a parameter source with a value of the name of the question that you want to translate.  For example: "source=comment".
#.  Setting the rows parameter to something like 5, will also make it easier for the user to type in the annotation

Having done this when you view a record in the console the source question will be shown next to the annotation question so that you can
easily update one from the other.

Example 1. Translate a text answer
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. figure::  _images/annotation1.jpg
   :align:   center
   :alt: Showing the process of annotating a text response

   Annotating a text response
   
.. note:: 

  The user has unselected "Form Data" at top left so that they can focus on the questions that are in the oversight form.
 
Example 2. Transcribe an audio recording
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. figure::  _images/annotation2.jpg
   :align:   center
   :alt: Showing the process of transcribing an audio response

   Transcribe an audio response
   
Example 3. Transcribe a video recording
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. figure::  _images/annotation3.jpg
   :align:   center
   :alt: Showing the process of transcribing a video response

   Transcribe a video response
   
.. _automation:

Automation
^^^^^^^^^^

.. warning::

  Automatic translations, transcriptions, and image labelling using AWS services for which they charge a fee.  Hence its use is restricted on servers hosted
  by Smap.  If you need this feature contact us to organise for the restriction to be lifted.

Automatic Translation
#####################

The translation can be done automatically by `AWS Translate  <https://aws.amazon.com/translate>`_.  The following additional parameters
need to be added to the question in the oversight form that is going to show the translation:

#.  Add the parameter: auto_annotate=yes
#.  Add a parameter **from_lang** with the value set to the language code of the source language
#.  Add a parameter **to_lang** with the value set to the language code of the language you are translating to

The above parameters are required in addition to the "source" parameter identifying the question that contains the original text.

:ref:`language-codes` 

Automatic Audio Transcription
#############################

Audio can be done transcribed automatically using `AWS Transcribe  <https://aws.amazon.com/transcribe/>`_.  The following additional parameters
need to be added to the text question in the oversight form that is going to show the transcription:

#.  Add the parameter: auto_annotate=yes
#.  Add a parameter **from_lang** with the value set to the language code of the audio file

The above parameters are required in addition to the "source" parameter identifying the question that contains the original audio file.

:ref:`language-codes-audio` 

Medical Transcriptions
######################

If the audio file contains medical terms then you can add some additional parameters to use `AWS Transcribe  Medical <https://aws.amazon.com/transcribe/medical>`_

#.  Add the parameter: auto_annotate=yes
#.  Add the parameter: medical=yes
#.  Add a parameter to identify the source question which must be of type 'audio':  source=qname
#.  Set the audio type to either "dictation" or "conversation":  med_type=dictation

Only US English is supported as a language for medical transcriptions.

Automatic Labelling of Images
#############################

Images can be labelled automatically using `AWS Rekognition  <https://aws.amazon.com/rekognition/>`_.  The following additional parameters
need to be added to the text question in the oversight form that is going to show the transcription:

#.  Add the parameter: auto_annotate=yes
#.  Add a parameter to identify the source question which must be of type 'image':  source=qname

The above parameter is required in addition to the "source" parameter identifying the question that contains the original image file.

:ref:`language-codes-audio` 

Automatic Sentiment Analysis
############################

A sentiment can be automatically calculated for text responses entered in any of the following languages;
English, German, Spanish, Italian, Portuguese, French, Japanese, Korean, Hindi, Arabic and Chinese.
This is done using Amazon Web Services (AWS) Comprehend service. The sentiment can have one of the following
values; Positive, Negative, Neutral or Mixed. A confidence value in the sentiment can also be generated.

#.  Add the parameter: auto_annotate=yes
#.  Add the parameter: sentiment=yes
#.  Add a parameter to identify the source question:  source=qname
#.  Add a parameter to specify the from language:  from_lang=en


The above parameter is required in addition to the "source" parameter identifying the question that contains the original image file.

Updating Multiple Records at once
+++++++++++++++++++++++++++++++++

.. note::

  From version 25.10 of the server this function will be restricted to administrators, analysts and security managers.

You can select multiple records using your mouse and the shift or the control key after which the "Bulk Change" button will be shown.

.. figure::  _images/console-bulk1.jpg
   :align:   center
   :alt: Showing console after selecting multiple records

   Multiple Records Selected for a Bulk Change

A page is then displayed that allows you to make changes to all selected records.

.. note::

  Select Multiple questions behave differently to other questions.   Rather than setting the final value of the question in all the records
  you are allowed to either add a selected choice to all records or remove a selected choice.  Hence the value you can select is a select one
  question.  You can then optionally specify the "clear" checkbox to remove the selected choice.

.. warning::

  Bulk updates do not require you to reserve the record.  Hence you can update a record that someone else is working on.
  If the permitted values of a select question are determined by another value in the record then the values you can select
  will be determined by the first record that you are updating.  This might allow you then to set invalid values for other 
  records.

.. _console_history:

.. _console_timeline:

Timeline Tab
++++++++++++

Requires Smap Server version 26.12+.  Earlier versions show the same events in a **History** tab.

The timeline tab shows everything that has happened to a record, newest first, grouped by day.  Each entry has an icon,
the time, what happened and who did it, the program that acted for them if there was one, and the survey used.
Select **Show details** under an entry to see more, and **Hide details** to close them again:

*  An update shows the old and new value of each answer it changed.  A change to a location, such as a work area, is
   shown on a map with the old value in blue and the new value in red.  The rows of a repeating group that changed are
   shown in tabs.
*  A task shows each change to its status, who it is assigned to and when it is scheduled.
*  A notification shows the text that was sent and its attachments.  An email reply shows its text and attachments.
*  A conflicting update shows the answers in conflict, where it can be reviewed, see :ref:`console_conflicts`.

A notification has a **Resend** button and a task has an **Edit Task** button.

Select the buttons at the top to show or hide:

*  **Forms**.  Submissions, updates, deletes and restores, and the case being opened, closed and reopened.
*  **Messages**.  Notifications sent, email replies, and SMS and WhatsApp messages received and sent.
*  **Tasks**, **Assignments**, **Alerts** and **Conflicts**.
*  **Files**.  A list of the files that came with the record's messages: files attached to notifications that were sent
   and files attached to email replies.  Click a file to open it.  Photos and other files that are answers to questions
   are part of the record's data, an update that changes one shows the old and new file in its details.

Select **Newest first** to change the order to oldest first.  The choices are remembered in your browser.  The timeline
shows the record itself, not the records in its sub forms.

Assigning Tasks
+++++++++++++++

When editing a record the user can request that somebody else update the record by assigning a task.   To do this click on 
the **Add Task** button.  A dialog will be shown with similar options as for adding an ad-hoc task.  (:ref:`editing-adding-tasks`).

The differences compared to the task management page are:

1.  The task is automatically set to update the existing record.
2.  The list of surveys that you can select for the task are restricted to those in the current survey group.  All of these surveys
    can work on the current record where as other surveys not in the survey group cannot.
3.  A task group with the same name as the selected survey will be created automatically to hold this task.

Tasks assigned to a record are shown in the Timeline tab where you can see their status and edit them.

Sending Notifications
+++++++++++++++++++++

Click **Send Notification** to send a notification about the record.  The types available are:

*  Email.  An email that can have an attached PDF or a link to a WebForm containing the record data.
*  Message Conversation.  A reply by SMS or WhatsApp to the number that started the case.  Only offered for cases that were
   started by a message, see :ref:`replying-to-messages`.

Notifications are shown in the Timeline tab.  Next to each notification is a button labelled "Resend" that can be
clicked to resend it.

.. note::

    Notifications can also be added while editing a record in a WebForm.  They are sent when the form is submitted.  This
    is switched off by default and is enabled for the organisation by the setting **Allow notifications to be sent from
    WebForms** in the **Other Options** tab of the settings page, see :ref:`other-settings`.

Replies to emails, including attachments, will also be shown in the Timeline. This is currently only available when AWS SES is configured as
the email server.

Case management alerts that have been triggered for the record are also shown in the Timeline.  Use the **Alerts** button to
show or hide them.  Notifications sent by an alert are shown as separate entries.

.. _console_conflicts:

Conflicting Updates
+++++++++++++++++++

Requires Smap Server version 26.12+.

Two people can work on the same record at the same time, for example a case worker on a phone that was offline and a
manager in the console, or two stages of a case management process each with their own survey.  When a record is saved
from a version that somebody else has changed since it was opened, the changes are merged:

*  An answer that the person saving did not change keeps the other person's change.  So a survey that shows the
   status of a case read only, or simply did not change it, will not put back the old status.
*  Rows added to a repeating group by either person are kept.  Rows added by the other person are placed after the
   rows of the person saving.
*  An answer that both people changed is a **conflict**.  The answer of the person who saved last is kept.  This also
   applies to a repeating group row that one person deleted and the other changed.

Merges without a conflict are not recorded separately, they appear as a normal change in the history.  Each conflict is
recorded in the record's history, with the status **Unresolved**.  Use the **Conflicts** button in the Timeline tab to show or
hide them.

Select **Show details** under the conflict to see the answers.  For each answer in conflict the timeline shows:

*  **When opened**.  The value when the person saving opened the record.
*  **Other change**.  The value saved by the other person, who is named along with the time of their change.
*  **Applied**.  The value that was kept.

For a location question, such as a point, polygon or line, the three values are shown on one map instead.  When opened is
blue, the other change is light blue and the applied value is red, as listed under the map.  Click a location on the map to
see which value it is.

To review a conflict choose, for each answer, **Keep applied** or **Use other change** and then select **Save** at the
bottom of the panel.  Each answer starts as **Keep applied**, so saving without changing anything accepts the values
that were applied.
Choosing **Use other change** puts the other person's value back, and this is shown as a new change in the timeline.
When every answer has been reviewed the conflict status becomes **Resolved** and shows who reviewed it.

**Editing in the console** (27.01+).  A change made in the console is checked when it is saved.  If somebody else has
changed one of the same answers since you opened the record, the save is refused and the message shows the answer as it
is now, so neither change is lost without anyone knowing.  Check the record and make your change again if it is still
needed.  Answers that only you changed are saved as normal, and keep any other answers the other person changed.

A record with unresolved conflicts can still be updated and closed as normal.  To be told when a conflict happens create a
notification with the trigger **Conflicting update**, see :ref:`notifications`.

.. note::

  Repeating group rows are matched between versions of a record using a hidden identifier that is added to each row.
  Rows saved before version 26.12, or from a copy of the form downloaded to a phone before the upgrade, do not have one
  and are matched by their answers.  FieldTask downloads a new copy of a form when the survey is next changed.

.. note::

  A change to a single record made in the console is saved as a new version of the record, as a submission is.  This means a
  phone that opened the record before the change will not undo it when it is submitted.  Bulk changes to many records are
  still made directly to the record.

Drilling Down to Related Data
-----------------------------

The console shows one form of data at a time.  It does not attempt to merge data from a sub form into a parent form. Instead if you have
sub forms in your survey then you can drill down to see their data.  You can also drill down to data in other surveys that can be launched from the 
survey you are viewing in the console.


When you select a record, if there is data that can be drilled down to see then you a drill down button will appear above the data.

.. figure::  _images/dd1.png
   :align:   center
   :alt: Select a record

   Select a Record
   
After clicking on the Drill Down button, the data in the sub form that is connected to the selected record will be shown.  An **Up** button will now
also be shown.  If you can't drill down any further the **Drill Down** button will be hidden.

.. figure::  _images/dd2.jpg
   :align:   center
   :alt: Sub form records

   Sub form records

After clicking on **Up** and selecting a different record then drilling down again we can see the data related to the newly selected record.

.. figure::  _images/dd3.jpg
   :align:   center
   :alt: Sub form records with a different parent

   Sub form records with a different parent


.. _language-codes-audio:

Styling the output
------------------

The color of a data cell can be set using style lists. There are two steps to this:

1. First specify your style list in the **styles** worksheet of an XLSForm

.. csv-table:: Styles Worksheet
  :header: list_name, value, color

  status,success,green
  status,failure,red

2. Second specify the style list for a question to use in the column **style list** of the survey worksheet

.. csv-table:: Survey Worksheet
  :header: type, name, label, style list

  text,project_report,What is the status of the project?, status

.. figure::  _images/console-styles.jpg
   :align:   center

   Styled output

Reports
-------

Reports created from the console use the same filters
(:ref:`console-filters`) used to determine what is displayed on the screen.
To download a report, select the **File** menu and then select Excel or Word
format. Word format is not useful if there are many columns.

*  Word. Downloads the current records and columns into a Word document. QR
   codes are shown in this report. All reports are generated in landscape
   mode. Reduce the number of columns to fewer than 10 before proceeding.
*  Excel. Downloads the current records into a spreadsheet.


Languages Supported for Automatic Transcription
-----------------------------------------------

The languages available for automatic transcription differ from the languages that can be automatically translated.  There are less languages
supported however some languages have many dialects that are not included in the list of languages for translation.

.. csv-table:: Transcription Languages:
  :width: 100
  :widths: 20,80
  :header-rows: 1
  :file: tables/transcribe.csv
