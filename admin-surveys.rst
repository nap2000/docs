Survey Management
=================

.. contents::
 :local:

.. note::

  The terms **survey** and **form** are used interchangeably.   However strictly speaking a survey can consist of multiple
  forms.   A main form and optionally sub-forms that are specified using the "begin repeat" question type.  
  
Getting to the survey management page
-------------------------------------

As Survey Management is the default page of the Administration module, you can open it by selecting **Modules** and then **Admin**.
Alternatively, if you are already in Administration but on a different page, select the "Forms" menu.

Types of Surveys
----------------

.. figure::  _images/surveyManagement0.jpg
   :align:   center
   :alt: Showing 4 different types of survey in different colours

   Four different types of Survey

#.  Oversight (orange). Does not appear in FieldTask. Can be used in the console to update data in records.
#.  Data (blue). Used to collect data in FieldTask or WebForms.
#.  Read only (purple). Can be used in FieldTask and WebForms to view information but does not submit results.
#.  Hidden (pink). Not shown on devices. Can be used to complete tasks but not new records.

   
Creating Surveys
----------------

.. figure::  _images/surveyManagement1.jpg
   :align:   center
   :alt: Creating a Survey

If you are creating a brand new survey using the XLS Form editor then you can first download a template by clicking on the 
**Download Template** button.

Clicking on the **Upload Form** button will show a dialog where you can select the XLS file and specify a name for
your survey.

To create a survey in the online editor instead, click on the **Create new Form** button, see :doc:`online-create`.

The dialog also includes the option of grouping the new survey with an existing survey. Refer to :ref:`survey_groups` for details
on what this means. Only do this if you want the new survey to share a common table with an existing survey. To add the
new survey to a group select the name of the survey you want to group it with from the drop down.

.. _replacing-surveys:

Replacing Surveys
-----------------

After you have made changes in Excel you can replace the existing survey.  You can also replace a survey with an XForm (XML
file), see :ref:`replacing-with-xform`.

.. figure::  _images/surveyManagement5.jpg
   :align:   center
   :alt: Replacing a Survey
   
The advantage of replacing a survey is that any data you have already collected is unaffected.  Hence **always use replace
if you are editing a survey currently in use**.  

The alternative to replacing a survey is to:

1.  Delete the old survey
2.  Upload the new version with the same name

However if you are making last minute changes to a survey before starting data collection then you run the risk
that some enumerators may not download the new version.  Then when they try and submit their results that will be
blocked because their survey has been deleted. To get around this you would need to un-delete the old version, resubmit and 
then manually merge the required records from the old version to the new one.  Hence it is again recommended that you use
**replace** particularly as you approach production in order to prevent these problems.

.. warning::

  Using replace you can change the survey as you go and collect data with different versions of it.  This is great unless the
  different versions have an impact on the data in a way that affects your analysis. However when exporting
  data for analysis the name and version of the survey used for each record is shown so you can adjust the data to take the 
  changing versions into account.

.. note::

  You can change any aspect of the survey when using **replace**.  However if you have already collected data and you change the
  type of a question then that may cause problems that will require technical support.  For example if you had a text question 
  "What is the child's age?" with response such as "Five".  Then if you change that to an integer question the old data will
  not be compatible with this new question type.

.. note::

  From Smap Server version 26.12+ the roles in an XLS Form are applied when it replaces a survey.  A role in the XLS Form
  gets the row filter, column filter and filter group from the XLS Form, and a role that is in the XLS Form but not on the
  survey is added.  A role that is on the survey but not in the XLS Form is kept, and a warning lists it.  Earlier versions
  ignored the roles in an XLS Form that replaced a survey and kept the roles the survey already had.

.. _replacing-with-xform:

Replacing a Survey with an XForm
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Requires Smap Server version 26.12+.

An XLS Form replaces everything in the survey.  An XForm cannot hold many of the settings of a Smap survey so, when an XForm
replaces a survey, those settings are kept from the survey being replaced:

*  The survey settings such as the key and key policy, data survey, oversight survey, read only, hide on device, search local
   data, allow import, auto translate, the report logo and the public link
*  Roles, including their row and column filters, and reference data filters
*  Styles
*  The display name, PII setting and style of each question, and the display name of each choice, matched by name
*  Server calculations and PDF fields, which are not in an XForm
*  Language codes

The instance name, the audit (timing) settings, the default language and the survey style are taken from the XForm if it has
them, otherwise they are kept.

Deleting Surveys
----------------

.. figure::  _images/surveyManagement2.jpg
   :align:   center
   :alt: Deleting Surveys
   

.. _restoring-surveys:

Restoring Surveys
-----------------

Surveys can be restored if they have only been deleted and not **erased**.  Restoring recreates the form definition and makes
all the previously collected data accessible again.

.. warning::

   If you delete a survey then it will be automatically **erased** after 90 days. After that you will not be able to restore
   the data or the survey definition.
   
.. figure::  _images/surveyManagement3.jpg
   :align:   center
   :alt: Restoring Surveys
   
Erasing Surveys
---------------

Surveys can be erased once they have been deleted.  This is good for security in that it will prevent the data being accessed.
However after erasure the data cannot be recovered.
   
.. figure::  _images/surveyManagement4.jpg
   :align:   center
   :alt: Erasing Surveys
   
Downloading
-----------

Select **Actions** next to a survey and then **Download**.  A dialog will be shown allowing the selection of the type of
download.  The options are:

*  XLS Form.  
*  XML Form.  This is in XForm standard and may be useful if you need to copy your survey to a different system that
   imports data in this format.
*  Codebook.  A PDF of the survey's codebook.  See :ref:`codebook`.
*  PDF Template.  A PDF view of the survey that looks a little like a paper form might look.

The current version of the survey will be downloaded.  If you want to get older XLS Form versions you can use the changes page.

.. _codebook:

Codebook
--------

Requires Smap Server version 27.01+.

A codebook describes the data a survey collects, so that somebody analysing the data knows what each column holds and what
each code means.  For example you may have specified the values for choices as a, b.  The codebook shows what these values
mean.

Open it by selecting **Actions** next to a survey and then **Codebook**, or from the survey editor by selecting **File** and
then **Codebook**.  The codebook opens in a new browser tab.

*  Only questions that hold data are included.  Notes, groups and the begin and end of repeats are left out.
*  Each form, the main form and each repeating group, has its own section.  Questions are identified by their name.
*  For each question it shows the type, the label and hint, the values the data can take, including the code and label of
   each choice, and the rules that apply to it such as relevance, constraints, calculations and whether it is required,
   read only, hidden or personal information.
*  Preloads such as the start time and device id are listed, along with the instance id and instance name.
*  A survey with several languages shows one language at a time.  Select the language at the top of the page.
*  Search filters the questions by name or label.

**Create PDF** downloads the codebook as a PDF.  The codebook option in the download dialog creates the same PDF, in
portrait or landscape.

.. _codebook-bundle:

Bundle Codebook
^^^^^^^^^^^^^^^

Requires Smap Server version 27.01+.

The surveys of a bundle share their records, see :ref:`survey-bundles`.  A bundle codebook describes the record as a whole:
the questions of every survey in the bundle that you can see, each listed once.  It is the one place to see all of a
bundle's questions together and where its surveys differ.

When a survey is in a bundle the codebook page shows **Codebook for**.  Select **Whole bundle**.

*  Questions are matched by the column they are stored in, so a question in several surveys is listed once.  Each form,
   the main form and each repeat, has its own section.
*  A question that is not in every survey shows the surveys it is in.  A question with no list of surveys is in all of them.
*  A question is shown as most of the surveys that include it have it.  If some surveys have a different label, type or
   rule, such as a different relevance or constraint, they are listed under it with what is different.
*  Choices are matched by their value.  A choice that only some surveys offer shows those surveys, and a choice with a
   different label in some surveys shows the other labels and the surveys that use them.
*  Surveys in the bundle that you do not have access to are left out, and the page says how many.

**Create PDF**, **Export** and **Frequencies** all work on the bundle codebook.  The frequencies are the same as for each
survey of the bundle, as they count the bundle's records.

.. _codebook-frequencies:

Frequencies
^^^^^^^^^^^

Turn on **Frequencies** to add figures from the collected data to the codebook.  They need the **Analyst** or **View Data**
security group, see :ref:`security-groups`.

*  The number of records and the time of the latest upload.  Each repeat shows how many rows it has.
*  For each question, how many answered and how many are missing.  A question that was not asked because of its relevance
   counts as missing.
*  For a select question, the count and percentage for each choice.  The percentage is of those that answered, so for a
   select multiple question they can add up to more than 100%.  Answers to a select one question that are not one of its
   choices are counted as other values.
*  For a number, the minimum, maximum, mean, median and standard deviation.
*  For a date or time, the earliest and latest.
*  For text, only how many answered.  Answers are never shown.

Surveys in a bundle share their records, so the figures for each survey in the bundle are for all of the bundle's records,
the same records the console shows for any of its surveys.  Only the records you can see are counted: the row filters of your roles apply, only your own records are counted if you can
only view your own data, and deleted records are left out.  A
question your roles do not let you see shows "Not shown for your role".  The rows of a repeat are counted when the record
they belong to is counted.

To stop a person being picked out, counts from 1 to 4 are shown as **<5**.  Where such a count could be worked out from the
other counts, for example from the total answered, one of the other counts is shown as **hidden** as well.  Number and date
figures are only shown when 5 or more answered.

Counting a large survey takes time, so the frequencies are kept for 10 minutes and the time they were counted is shown.
Changes made since then appear when they are next counted.  The median is not shown for more than 1,000,000 records.  If the
server is busy counting for other people, or counting takes more than two minutes, a message asks you to try again later.

With **Frequencies** on, **Create PDF** and the DDI export include the frequencies.  In the DDI export they are written as
summary statistics and category frequencies, and hidden counts are left out.  The codebook in the download dialog does not
include them.

**Export** downloads the codebook in a standard format that other tools can read.  The variables are the columns of the
data as exported to CSV, including columns added by the server and one column per choice for select multiple questions that
are not compressed.

*  DDI Codebook 2.5 (XML).  The Data Documentation Initiative standard used by data archives and catalogs such as NADA.
*  Frictionless Data Package (JSON).  A data package with a table schema for each form, giving each column's type,
   allowed values and choice labels.

.. note::

  SPSS and Stata labels are already included when data is exported from **Analysis** in those formats.

Blocking Surveys
----------------

Click the checkbox next to the survey name in the **blocked** column.

This will prevent the uploading of results to the server.  Also the survey will no longer be available to download to phones
and when the user of FieldTask presses the refresh button it will be deleted from their device.

If the user has results on their phone that belong to a survey that has been **blocked**, when they try to
submit they will see a **Not Found** message because the survey is unavailable. If you want these results you can unblock
the survey and ask the enumerator to resubmit.

Public Links to WebForms
------------------------

You can get a public link to a WebForm. To do this select **Actions** next to the survey and then **Get Link**. You can then add or
delete the link for the survey.  The **Actions** button is highlighted in orange for surveys that have a public link.

The link can be copied and emailed to someone so that they can complete a survey without having to have an account on the 
server.

.. note::

  To prevent bots filling in the form, select the "Enable Cloudflare Turnstile anti-bot protection for public form URL" checkbox in :ref:`server-settings`.
  If your administrator has set the Turnstile keys in server settings, a Turnstile control is added to the public form to validate that the user
  is not a bot.

  Available in version 26.03.09+.

.. warning::

  The public link does not expire.  If you want to stop submissions from anonymous users you can delete the link by selecting **Get Link**
  and then **delete**.
