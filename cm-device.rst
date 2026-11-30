.. _mobile_case:

Updating Case Data
==================

Eligible Cases
--------------

Any case, or record, assigned to a user will appear in FieldTask or WebForms on the task tab.

Icons
-----

The case will be shown on the tasks tab as a folder icon with a blue background if un-modified and a purple background if modified,

.. figure::  _images/cm-device1.png
   :align:   center
   :alt:     Mobile device screen showing an unmodified case as a blue folder icon

   Unmodified Case

.. figure::  _images/cm-device2.png
   :align:   center
   :alt:     Mobile device screen showing a modified case as a purple folder icon

   Modified Case

Modifying an Updated Case
-------------------------

Cases can always be modified on a mobile device even after they have been updated.  The concept is that the user is assigned the case and therefore can manage it 
and make changes.  Hence the user can select the icon with the purple folder on the task screen to re-modify.

This behaviour contrasts with tasks and instances that have been filled in on a device which are by default not editable. However this behaviour can be 
changed in the mobile app settings.  (:ref:`mobile-device-settings`).  

Replicating updates to the server
---------------------------------

When the mobile device is refreshed the cases go through the following process:

#.  Updated cases are sent to the server
#.  These updated cases are retained on the device and the status changed back to accepted (no longer updated)
#.  Background processing on the server applies the changes to the database 
#.  On the next refresh if the case has been closed it is removed from the device.

Note that when a device is refreshed updated information is sent to the server first.  So any changes will always be sent before a case is closed.

Auto Refresh
------------

The device will auto refresh when a case is assigned to the user, unassigned, or the data is modified.

Bundles with several data surveys
---------------------------------

A case is downloaded once, even if the user has access to more than one data survey in its bundle.  It is opened by
the survey it was assigned with, see :ref:`create_case`.
