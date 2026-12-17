.. _cm-people:

People in Cases
===============

Available with Smap Server version 27.01+.

.. contents::
 :local:

The people index finds the same person across cases: a complainant who has made several complaints, a witness in one
case who is a suspect in another.  You say which questions hold the people a case mentions and Smap keeps an index of
them, so you can search for a person and see every case they are in.

This is not the **Contacts** page of the campaign module.  When a person's email is also a contact, their page shows the
contact's status.

Setting the person roles
------------------------

Open the case settings page for the survey bundle and select the **People** tab.  Organisation administrators can set
the roles.  Add a role for each kind of person the cases mention, such as complainant, suspect or witness:

*  **Role name.**  For example *Complainant*.  Or leave it empty and choose a **Question with the role**, when one form
   holds several kinds of person and a question says which each one is.
*  **Form.**  The main form, or a repeat.  In a repeat each row is a person.
*  **Name questions.**  One or more, for example first name and surname.
*  **Date of birth**, **Phone**, **Id number** and **Email**.  Each is optional, but a role needs at least a name, phone,
   id number or email.

Only questions marked as personal data in the editor can be used.  Mark them first.

When you save the roles the existing cases of the bundle are indexed in the background, a batch at a time.  The tab shows
how many have been done.  After that each submission updates the index of its case.  Removing all the roles deletes the
bundle's index.

How people are matched
----------------------

People are matched across the whole organisation:

*  **The same id number or phone** joins two people automatically.  Phone numbers are compared by their last 9 digits, so
   a number with or without the country code is the same.  A value used by more than 10 different names, such as an
   office phone, does not join anyone and is shown on the **Issues** page.
*  **A similar name** is suggested for you to confirm or reject.  The same date of birth or email makes a suggestion more
   likely.  Two people with different dates of birth are never suggested.

Empty answers, redacted answers and placeholders such as *unknown* are ignored.

Finding a person
----------------

Select **People** in the console menu.  Search by name, phone, id number or email, or select **Suggestions to review**.
Select a person to see the cases they are in, with their role in each.  Select **Open** to open a case.

The **People** tab of a case in the console lists the people it mentions and how many other cases each one is in.

You only see a person's cases if you can see them in the console: the survey must be in one of your projects and the case
must pass your roles' row filters.  Cases you cannot see are counted but not shown.

Suggestions
-----------

A person's page lists, under **May be the same person as**, the other people with a similar name.  Each shows the
role, date of birth, form and record of the cases they are in, so you can judge whether they are the same.  Select the
name to see that person, **Same person** to join them, or **Different** so they are never suggested or joined again.
Suggestions also appear on the **Issues** page.

The person you are looking at is not listed among their own suggestions: a name found in three cases shows two
suggestions.

If two different people have been joined, select **Separate** next to the case where they are somebody else.  That
mention becomes a new person and is not joined to the first again.

Personal data
-------------

The index holds copies of answers marked as personal data, so it is treated the same way as the cases:

*  A data subject access request export includes a **People index** sheet.
*  When a case is redacted under the right to be forgotten, deleted at the end of its retention period, or the survey's
   data is erased, its people are removed from the index.

Who can use it
--------------

Analysts and administrators can search for people and decide suggestions.  Users with the manage or view data group see
the **People** tab of the cases they can open.  Organisation administrators set the roles.
