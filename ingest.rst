.. _ingest:

Report Ingest
=============

Requires Smap Server version 27.01+.

.. contents::
 :local:

The Ingest module loads data from report files into surveys.  A report file is a spreadsheet (xlsx), a csv file or a
fillable pdf form that someone has filled in, for example a monthly return sent in by another organisation.  A
**mapping** says which cells, columns or fields of the file go to which questions of one or more surveys.  When a file
is sent its data is checked against the mapping and then saved as records, exactly as if they had been submitted from
a form, so notifications, tasks and case management all follow as they do for any submission.

To open it select the ``Modules`` menu and then ``Ingest``.

Who can use it
--------------

*  Users with the **Administrator** security group create and change the mappings, test them with a file, send files
   and see every file sent in their organisation.
*  Users with the **Template Data Submit** security group can send files and see what happened to the files they sent,
   including the reason a file failed.  They cannot see or change the mappings.

In both cases the person sending the file also needs access to the surveys the mapping loads data into, through their
projects and roles.  Other users, including enumerators, cannot use the module.

Sending a file
--------------

On the **Uploads** tab choose the file and either the mapping to use or ``Match by the file's rules``, then select
**Send**.  With ``Match by the file's rules`` the server finds the mapping whose rules the file passes (see
`Identifying a file`_); exactly one active mapping must match.

The file is applied in the background, usually within a few seconds, and the list of uploads updates itself while
it waits.  The status of an upload is one of:

*  **Waiting** - the file has been received
*  **Checking** - the file is being read and every value checked
*  **Applying** - the records are being saved
*  **Applied** - the records have been saved; the list shows how many were created and how many updated
*  **Failed** - nothing was saved; select the upload to see each problem with its row and column

Select an upload to see its details and to download the file as it was sent.  Files are deleted after the number of
days set by the server's **Days report files are kept** setting, 365 by default, see :ref:`server-settings`.  The upload
stays in the list, marked ``file removed``.

.. note::

  A file is applied in full or not at all.  If any value in it cannot be used, or anything goes wrong while the
  records are saved, then no record from the file is saved, in any survey.  Correct the file and send it again.

Creating and updating records
-----------------------------

Every survey in a mapping has a **key**: one or more questions that identify a record, for example a facility code
and a reporting month.  For each record in the file the survey is searched for a record with the same key:

*  If there is none a new record is created.
*  If there is one it is updated.  Only the questions the mapping loads are changed.  A blank cell in the file leaves
   the existing answer as it was, and the record's other answers and repeats are kept.
*  If more than one record has the key the file fails.

The same key cannot appear twice in one file.  Records marked as deleted are not matched.

Records from a file are recorded as submitted by the person who sent the file, and appear in the record's history as
created or changed by them.

Mappings
--------

Mappings are managed on the **Mappings** tab.  Each mapping has a name, the type of file it reads (xlsx, csv or pdf),
an **Active** setting and a definition.  Only active mappings are used.  Each time a mapping is saved its version goes
up by one, and each upload records the version that was used.

The definition is written in JSON.  Use **Test** to try the mapping you are editing on a file: the test shows any
problems with the mapping, whether the file passes its rules, every error in the file, and the records that would be
created or updated.  Nothing is saved by a test.

A definition has these parts:

.. code-block:: text

  {
    "identify": [ ... rules that recognise the file ... ],
    "values":   [ ... single values read once from the file ... ],
    "targets":  [ ... one entry for each survey ... ],
    "timezone": "Australia/Perth"
  }

Identifying a file
++++++++++++++++++

``identify`` is a list of rules.  A file matches the mapping when it passes every rule.  A rule names a place in the
file and, optionally, what must be there:

*  ``sheet`` and ``cell`` (xlsx), for example ``{"sheet": "Summary", "cell": "A1", "equals": "Monthly return"}``
*  ``column`` (csv), a heading that must be present, for example ``{"column": "Facility code"}``
*  ``field`` (pdf), the name of a form field, for example ``{"field": "form_name", "equals": "Monthly return"}``
*  ``equals``: the value must be this text, ignoring case and spaces at either end
*  ``regex``: the value must match this regular expression

A rule with neither ``equals`` nor ``regex`` only needs the value to be there and not blank.

File values
+++++++++++

``values`` reads single values from the file once, for example a reporting period written above a table, so they can
be loaded into every record.  Each has a ``name`` and a place: ``sheet`` and ``cell`` for xlsx or ``field`` for pdf.

Surveys
+++++++

Each entry in ``targets`` loads records into one survey:

.. code-block:: json

  {
    "survey": "s1_123",
    "key": ["facility", "month"],
    "rows": {"sheet": "Data", "headerRow": 3},
    "fields": [
      {"question": "facility", "column": "Facility code", "required": true},
      {"question": "month", "value": "period", "format": "MMM-yy"},
      {"question": "volume", "column": "Volume (m3)", "min": 0}
    ]
  }

*  ``survey``: the survey identifier, see :ref:`survey-ident`.  Only the questions of the survey's main form can be
   loaded, not questions in repeats.
*  ``key``: the questions that identify a record.  Each must be loaded by the mapping.
*  ``rows``: where the records are.  Leave it out for a file that holds a single record.

   *  For xlsx and csv: ``sheet`` (for xlsx; the first sheet if not given), ``headerRow`` (the row of column headings,
      default 1), ``firstRow`` (default the row after the headings), ``lastRow`` (default no limit) and ``stop``:
      ``blank`` (the default) stops at the first blank row, ``end`` skips blank rows and reads to the end.
   *  For pdf: fields whose name includes ``{n}`` are read for each number from ``from`` (default 1) to ``to``
      (default 200), so ``site_{n}`` reads ``site_1``, ``site_2`` and so on.  Reading stops at the first number for which
      none of the fields are filled in.

*  ``fields``: one for each question loaded, with exactly one source:

   *  ``column``: the heading of a column in the header row (matched ignoring case and extra spaces)
   *  ``sheet`` and ``cell``: a single cell, the same for every record
   *  ``value``: the name of a file value
   *  ``field``: a pdf form field, which can include ``{n}``
   *  ``constant``: a fixed value

   and optionally:

   *  ``required``: the value cannot be blank
   *  ``min`` and ``max``: limits for a number
   *  ``regex``: a regular expression the value must match
   *  ``format``: the date format of a date written as text, for example ``dd/MM/yyyy`` or ``MMM-yy``

A mapping can have up to 20 surveys.

Values
++++++

Values are checked against the type of the question they are loaded into:

*  Integer and decimal: numbers, which may be written with thousands separators such as ``1,200``.  An integer must be a
   whole number.
*  Date, date and time, and time: a spreadsheet date, or text in ISO form (``2026-01-31``) or in the field's ``format``.
   Dates that do not exist, such as 31 February, are refused.  Dates with a time and no time zone are taken to be in
   the mapping's ``timezone``, which defaults to UTC.
*  Select one: the choice's value or its label.  Select multiple: several values or labels separated by commas,
   semicolons or spaces.
*  Text, barcode and calculate: up to 10,000 characters.

Other question types cannot be loaded.

Files
-----

*  xlsx: formulas are read as the value the spreadsheet last calculated.
*  csv: the first row is normally the header row.
*  pdf: only the fields of a fillable pdf form are read.  Text in the body of a pdf, and scanned documents, cannot be
   loaded.

A file can be up to 20 MB, with up to 100,000 rows and 500 columns.

Security groups
---------------

The Template Data Submit security group is set on the user's details, see :ref:`admin-users`.
