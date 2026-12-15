Features
========

.. contents::
 :local:  

Surveys
-------

.. csv-table:: 
  :header: Feature, FieldTask, WebForms, Versions
  :widths: 55,15,15,15

  :ref:`charts`, yes, no
  last-saved value retrieval, yes, no
  :ref:`launch a survey from within a survey<launch-survey>`, yes, yes
  :ref:`Multi-language<languages>`, yes, yes
  works offline, yes, yes,
  audit (timing; location per question; question changes), yes, no
  :ref:`image` questions, yes, yes
  video questions, yes, yes
  audio questions, yes, yes
  :ref:`Read and record barcode and QR codes<barcode-questions>`,yes, no, 
  :ref:`Read and record NFC chip identifiers<nfc-questions>`,yes, no, 
  :ref:`Read and match finger prints<feature-fingerprints>`,yes, no, SmapServer 23.01
  :ref:`background-audio-recording`, yes, no, FieldTask 6.300 - SmapServer 21.03
  :ref:`choices-from-repeat`,yes, yes, SmapServer 21.04
  :ref:`Matrix layout of questions<matrix>`,no, yes, 

Using Reference Data in Surveys
-------------------------------

.. csv-table:: 
  :header: Feature, FieldTask, WebForms, Versions
  :widths: 55,15,15,15

  :ref:`Referring to reference data in a csv file while offline<looking-up-data-csv>`, yes, yes
  :ref:`Referring to reference data in another survey while offline<looking-up-data-survey>`, yes, yes
  :ref:`Include local data not submitted to the server in reference data lookups.<looking-up-data-local>`, yes, no, FieldTask 6.400 - SmapServer 21.05
  :ref:`Lookup repeating data from other surveys or collections of surveys.<looking-up-data-pulldata>`, yes, no, FieldTask 6.200
  :ref:`Lookup data collected by other surveys while online without requiring an offline copy of the data<looking-up-data-survey-online>`, yes, yes
  :ref:`Lookup images online and use them in a survey (dynamic images)<dynamic-images>`, yes, yes

Administration
--------------

.. csv-table:: 
  :header: Feature, Versions
  :widths: 80,20

  :ref:`online-editor`,
  :ref:`Offline spreadsheet editor<xls-editor>`,
  :ref:`A history of all changes made to a survey<survey-change-history>`,
  :ref:`Administration reports including access to forms; usage by user; usage of resources such as reference csv files by surveys; notifications that have been set etc<admin-reports>`,

Geospatial
----------

.. csv-table:: 
  :header: Feature, Versions
  :widths: 80,20

  Data is stored in PostGIS; a PostgresSQL database with geospatial extensions,
  :ref:`Point; Line and Area type location data can be collected<locations>`,
  :ref:`Specify custom base maps when visualising location data on the server<shared-maps>`,
  :ref:`Upload offline map layers once and have FieldTask download them to the devices in the projects you choose<offline-maps>`, FieldTask 5.3.01 - SmapServer 26.08

Analysis
--------

.. csv-table:: 
  :header: Feature, Versions
  :widths: 80,20

  Data is stored in a PostgresSQL relational database,
  :ref:`An internal dashboard is included which easily allows the creation of table; map; chart and image views of data. This is particularly useful for doing quality assurance and gaining quick insights into the data without requiring the effort and expense to setup a full featured BI tool<dashboard>`,
  Integration with external dashboards such as PowerBI and Tableau using the data API. `example live dashboard <https://www.meqadata.com/ul-reading-camps-bangladesh>`_,
  

Case Management
---------------

.. csv-table::
  :header: Feature, Versions
  :widths: 80,20

  :ref:`A workflow page<workflow>`, 26.05
  :ref:`Cases <case-management>`,
  :ref:`Tasks<editing-adding-tasks>`,
  :ref:`Email tasks that can be completed by people who do not have an account on the system and are instead identified by their email address <email_tasks>`,
  :ref:`Notification Messages<notifications>`,
  :ref:`Manage work using the console<console>`,
  :ref:`Audit trail of all changes including emails sent while editing a WebForm<console_history>`,
  :ref:`Automatic labelling of images; translation of text and transcription of audio<automation>`, 
  :ref:`Automatically escalate cases if they have not been addressed in a specified time or based on the data<case_escalation>`, 20.06
  :ref:`Message conversations by SMS or WhatsApp that create and update cases<sms_case>`, 24.09
  :ref:`Connect WhatsApp directly to Meta without a messaging provider<whatsapp-meta>`, 26.10
  :ref:`References that give users read only access to a case<cm-references>`, 26.06
  :ref:`An operations monitor showing workload; trends; overdue work and the performance of units<operations>`, 26.06
  :ref:`A report of operational issues to fix; such as unreviewed conflicts and failing notifications<operational-issues>`, 26.12
  :ref:`Assign a case to more than one person<multiple_assignees>`, 26.12
  :ref:`Conflicting updates are merged; answers changed by two people are kept for review<console_conflicts>`, 26.12
  :ref:`Several statuses can close a case; a case reopens when its status moves back to an open value<case_reopen>`, 26.12
  :ref:`A timeline of everything that has happened to a case<console_timeline>`, 26.12
  :ref:`Link cases as related; duplicate or parent and child<cm-links>`, 27.01
  :ref:`Find the same person across cases with a people index<cm-people>`, 27.01
  :ref:`Legal hold on a survey bundle or a single case<legal-hold>`, 27.01
  :ref:`Delete or anonymise cases automatically after a retention period<data-retention>`, 27.01


Security
--------

.. csv-table::
  :header: Feature, Versions
  :widths: 80,20

  :ref:`Multiple isolated enterprises on a single server<enterprises>`
  :ref:`Multiple isolated organisations on a single server<organisations>`
  :ref:`Manage access to surveys by teams by using projects<projects>`
  :ref:`rbac`
  :ref:`security-groups`
  :ref:`password-strength`, 22.04
  :ref:`Optional two factor authentication using any standard authenticator app<two-factor-authentication>`, 26.08
  :ref:`Named API tokens that can be given an expiry and revoked individually<user-profile-api-key>`, 26.08
  :ref:`html-sanitisation`, 23.02
  :ref:`delete-restore`
  :ref:`logs`
  :ref:`admin-data-protection`, 26.05
  `Strong privacy commitment <https://smap.com.au/privacy.shtml>`_


Connectivity
------------

.. csv-table::
  :header: Feature, Versions
  :widths: 80,20

  :ref:`Server APIs that allow programmatic access to collected data as well as other data such as survey definitions and administration information such as users and projects<apis>`,
  :ref:`APIs for the FieldTask Android App that support customisation and extension of the capabilities of the app<fieldtask-api>`,
  :ref:`Call web hooks when an event happens such as a data submission or data is updated.<webhooks>`, 21.05
  :ref:`sharepoint`, 26.05
  :ref:`Send aggregate data to DHIS2 and use its organisation units and option sets in forms<dhis2>`, 26.09
  :ref:`Load report files (xlsx; csv or fillable pdf forms) into one or more surveys; creating or updating records by a key<ingest>`, 27.01

