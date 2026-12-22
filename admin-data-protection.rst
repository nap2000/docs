.. _admin-data-protection:

Data Protection (GDPR)
======================

.. note::

   The features on this page require server version **26.05 or later**.

.. contents::
 :local:

Overview
--------

Smap acts as a **Data Processor** on behalf of the organisation, which is the **Data Controller**.
The Data Controller owns responsibility for responding to Data Subject requests, notifying
regulators of breaches, and defining retention policies. Smap provides the tools to execute
those obligations.

Access to the data protection tools requires the **Data Protection Officer** security group.  From SmapServer v26.10
no other security group gives access, including Analyst.  The group can be granted by a security manager, an
organisational administrator, an enterprise administrator or the server owner, but not by an ordinary administrator.

The Data Subject Access Request and Right to be Forgotten tools search every survey in the Data Protection Officer's
organisation, whether or not they are a member of the survey's project or hold its roles, so that nothing held about a
person is missed.  Every search, export and redaction is recorded in the :ref:`logs`.

.. _pii-question-flags:

PII Question Flags
------------------

Questions in a survey can be marked to indicate whether they contain personal data.
Each question can be set to one of three states:

- **Not Personal Data** — default; no special handling
- **Personal Data** — flagged as PII; included in DSAR exports and RTBF searches
- **Anonymise on Submit** — value is SHA-256 hashed client-side (in WebForms and FieldTask)
  before transmission; the server never receives the plain-text value

Setting PII flags
+++++++++++++++++

In the **Online Editor**, set the property to be edited to **PII (Personal Data)** using the properties menu, which shows the
property currently selected (by default **Question Text**).  Each question then shows three buttons: **Not Personal Data**,
**Personal Data** and **Anonymise on Submit**.  Select one for each question and save the survey.

.. figure::  _images/dpo-pii.png
   :align:   center
   :alt:     Shows 3 questions in the online editor, each selecting a different PII flag

   Setting the PII flag in the online editor

In **XLSForm**, add a ``pii`` column to the ``survey`` sheet and set values to ``pii`` or
``anonymise`` (leave blank for not personal data).

Effect on email notifications
+++++++++++++++++++++++++++++

Fields marked as **Personal Data** or **Anonymise** are automatically suppressed from
notification email bodies. The notification is still sent but the PII field values are
omitted, satisfying requirements to keep personal data out of email bodies.

.. _dsar:

Data Subject Access Request (DSAR)
------------------------------------

A DSAR export produces a single XLSX file containing all records that match a given
identifier value across every survey in the organisation.

Accessing the DSAR tool
++++++++++++++++++++++++

The DSAR tool is on the **Privacy** page.  Select the **Modules** menu and then **Privacy**.  The menu entry is shown to
users with the Data Protection Officer security group.

Running a DSAR
++++++++++++++

1. Enter the identifier value (e.g. a name, ID number, or email address).
2. Optionally tick **Partial match** to find records where the identifier appears as a substring.
3. Click **Export**.

The downloaded XLSX contains one sheet per survey/form. Each sheet includes:

- **Project**, **Survey**, **Form**, **Status** columns followed by all PII-flagged columns
- **Status** is colour-coded: green = Live record, yellow = Edit history, coral = Deleted record
- PII column headers are bold and highlighted; PII data cells are highlighted

The export includes active records, edit-history rows, and soft-deleted records so that
the full data held for an individual is disclosed.

.. figure::  _images/dpo-dsar.png
   :align:   center
   :alt:     Shows a form with an identifier entered and a button labelled "Export".

   Requesting a DSAR

.. _rtbf:

Right to be Forgotten
---------------------

The Right to be Forgotten (RTBF) workflow allows a DPO to search for an individual's
records and selectively redact PII fields. Redaction replaces field values with
``[REDACTED]``. Non-PII data is preserved for statistical integrity.

RTBF is a **two-phase** process — search first, then confirm — to prevent accidental
or over-broad redaction.

Phase 1 — Search
+++++++++++++++++

1. Open the **Privacy** page from the **Modules** menu.
2. Enter the identifier to search for. Tick **Partial match** if needed.
3. Click **Search**.  PII questions that the user has access to are then searched.

Results are displayed in a table with columns for Project, Survey, Form, Status (Live /
History / Deleted), and the matching field values. Each row has a checkbox selected by
default. Deselect any rows that are false positives before proceeding.

.. figure::  _images/dpo-rtbf.png
   :align:   center
   :alt:     Shows a table for results from an RTBF search with a button labelled "Redact Selected"

   Completed RBTF Search, ready to redact

Phase 2 — Redact
+++++++++++++++++

4. Review the results and deselect any false positives using the row checkboxes.
5. Click **Redact Selected**.

Only the checked rows are redacted. Redaction cascades to any child (repeat) forms
linked to the selected parent records. All redaction actions are audit-logged at
the organisation level.

The same answers are also removed from the other places the server keeps them (27.01+):

- **History** - the record's events keep what happened, when and who did it, and which questions changed, but not the
  values, message text or addresses, task details or notification content.  The record's :ref:`Timeline <console_history>`
  shows these events with *Details removed for data protection*.
- **Files** - the files of media questions flagged as personal data, their thumbnails, and the files sent with
  notifications and email replies of the record are deleted, from the server and from S3 if it is used.
- **Submissions** - in the files the record was submitted in, the answers to personal data questions are replaced with
  ``[REDACTED]``.  The files are kept so that data can still be restored from them.  The audit file of the submission is
  deleted, and so is the raw audit kept with the record, as these can hold earlier answers.

A redacted photo, audio, video or file answer is shown as ``[REDACTED]`` in the console, exports and the API, rather
than as a link, and stays redacted if the survey's data is restored from its submissions.

If the S3 bucket keeps versions of files, earlier versions stay until the bucket's own rules remove them.

This final step will be disabled unless the option to enable redactions is set in the :ref:`other-settings` tab of the settings page.
The search can still be used when it is off.  Turn it on only when the organisation is ready to act on requests, as a
redaction cannot be undone.

.. _erased-data:

Audit of Erased Data
--------------------

When a survey is erased, by hand or automatically, or its results are deleted, the server keeps a record that it
happened (27.01+).  It keeps the fact and not the content:

- **The erasure** - the survey, the tables and the number of records, cases and events erased, how it was erased and
  who erased it and when.  It holds no record data.
- **A summary of each case** that had history - when it was created and closed, the status that closed it, its
  owners as user ids, and how many events of each type it had.  The case's key is not kept, as keys are often names or
  identity numbers.
- **The history of each case** - what happened, when and who did it, and which questions changed, but not the
  values, message text or addresses, task details or notification content.

Redactions for a data subject made with the :ref:`right to be forgotten <rtbf>` are also recorded, without saying who
they were about.

Security managers can view this audit from **Reports** > **Erased data** on the Logs page.  Each view is
recorded in the log.  The audit cannot be changed or deleted, and is removed 7 years after the erasure, or when the
organisation is deleted.  The number of years can be changed in the :ref:`server-settings`.

.. _legal-hold:

Legal Hold
----------

A legal hold keeps data that may be needed for a legal matter, an investigation or an audit (27.01+).  It can be placed on
a whole survey bundle, or on one case.  While a hold is in place nothing it covers can be erased or redacted:

- the survey cannot be erased, by hand, automatically after it was deleted, or by deleting its project
- the survey's results cannot be deleted
- a held case cannot be redacted with the :ref:`right to be forgotten <rtbf>`, and nothing in a held bundle can be

Records can still be edited, deleted and restored, as each change is kept in the record's history.  A hold on one case
stops the results of its survey being deleted, as that would erase the case too.

Holds are placed and released by **security managers**.  Each needs a reason, such as the matter it is held for, and
the release can have one too.  A released hold is kept, with who placed and released it and when.

- **A bundle** - open the case settings page for a survey of the bundle and select the **Legal hold** tab.  The tab
  lists the bundle's holds, current and released, and a hold can be released from there.
- **A case** - in the console select the record and choose **Legal hold**.  The hold and its release are shown in the
  case's **Timeline**.

A survey whose bundle, or one of whose cases, is held is marked on the forms page and the Operations page, and the
console shows when the bundle is held.  Placing and releasing a hold is recorded in the :ref:`logs`.

.. _data-retention:

Data Retention
--------------

A survey bundle can keep its cases for a set number of months and then dispose of them automatically (27.01+).  Set
it on the **Settings** tab of the case settings page.  Only a security manager can change it; administrators and
analysts can see it:

- **Keep cases for (months)** - how long a case is kept after it is closed.  A record that was deleted is counted from
  its last submission.  Leave it empty to keep cases for ever, which is the default: nothing is disposed of unless
  this is set.  Only a bundle set up for cases, with a status question and closed statuses, can set it.
- **At the end of the retention period** - what happens to the case:

  - **Delete** removes every version of the record, its sub form records, its files and its submissions.  A restore
    of the survey's data does not bring it back.
  - **Anonymise** keeps the record and replaces the answers to questions flagged as :ref:`personal data
    <pii-question-flags>` with ``[REDACTED]``, as the :ref:`right to be forgotten <rtbf>` does.  Other answers are
    kept, so the case can still be counted and reported on.  The case is not disposed of again.

Either way the case's history keeps what happened and loses the content, as for the :ref:`audit of erased data
<erased-data>`, and each disposal is listed in **Reports** > **Erased data** on the Logs page.

Cases are disposed of once a day, at most 500 cases of a bundle at a time.  A case or bundle under :ref:`legal hold
<legal-hold>` is kept until the hold is released.  The settings page shows how many cases are due now and within 30
days, and when the last disposal was.  Saving a new or shorter retention period, or a change to what happens,
first says how many cases will be disposed of at the next run.  Disposal cannot be undone.

.. _cookie-compliance:

Cookie Compliance
-----------------

Smap uses only strictly necessary cookies:

- **JSESSIONID** — set by the server container for session management

No analytics, tracking, or third-party cookies are used. Under the ePrivacy Directive,
strictly necessary cookies are exempt from consent requirements; no cookie consent
banner is needed.
