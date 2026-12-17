.. _cm-links:

Links Between Cases
===================

Available with Smap Server version 27.01+.

.. contents::
 :local:

A *link* joins two cases, so that each shows the other.  The cases can be in the same survey or in different surveys,
for example a complaint and the investigation it led to, or two reports of the same incident.

Types of link
-------------

*  **Related to.**  The cases are connected in some other way.
*  **Duplicate of.**  The case is a duplicate of the other one.  The other case shows **Has duplicate**.
*  **Parent of.**  The case is the parent of the other one, for example an investigation and the complaints it covers.
   The other case shows **Child of**.

Adding a link
-------------

Open a case in the console and select the **Links** tab, then **Add link**.

#.  Choose the type of link.
#.  Choose the survey of the other case.  It starts as the survey of the open case.
#.  Search for the other case by its key, the text of an answer in its main form, or its record number, and select it.
    Leave the search empty to list the latest records.
#.  Optionally add a note saying why they are linked, then select **Add link**.

The link is added to the timeline of both cases.  A case cannot be linked to itself, and two cases can only have one link
between them at a time.  When a case is updated the link stays with it.

Working with links
------------------

The **Links** tab lists each linked case with the type of link, its survey, its key or record number, whether it is open,
closed or deleted, who it is assigned to, the note and who linked it.  Select **Open** to open the linked case.

You only see a linked case if you can see it in the console: its survey must be in one of your projects and the case must
pass your roles' row filters.  Links to cases you cannot see are counted but not shown.  The timeline names the survey of
the linked case but not its key.

Removing a link
---------------

Select **Remove** next to the link.  The link is removed from both cases and the removal is added to the timeline of both.

When a case is deleted at the end of its retention period, or the survey's data is erased, its links are deleted.  A case
that is anonymised at the end of its retention period keeps its links.
A legal hold on one case does not extend to the cases linked to it.

.. _cm-linked-access:

Access to linked cases
----------------------

Turn on **Give access to linked cases** in the bundle's case settings, see :ref:`case-management-config`, so that the
people a case is assigned to can also view the cases it is linked to as related, parent or child.  It works in both
directions, and duplicates give no access.  The setting belongs to the bundle of the assigned case: with it on for
the bundle of a committal but not for the bundle of a bail application, the person assigned the committal can view
the bail application but not the other way round.

*  The linked case is given to them as a read only reference, see :ref:`cm-references`.
*  Only people who can already see the linked case get the reference: its survey must be in one of their projects and
   the case must pass their roles' row filters.
*  The reference is taken away when the case is reassigned or closed, the link is removed or the setting is turned off,
   and given again when it is reopened or the setting turned back on.
*  Giving and taking away the reference is added to the linked case's timeline.  In :ref:`operations` the person is
   shown under **Who has this case** as *via link from* the linked case's survey.
*  References added by hand are not changed.  A reference from a link that is removed by hand comes back the next time
   the case or its links change.

Who can link cases
------------------

Analysts, administrators and users with the manage group can add and remove links.  Users with the view data group can see
them.
