.. _admin-users:

Users
=====

.. contents::
 :local:
 
To get to the user management screen select the **Admin** module and then **Users**.

.. warning::

  The **admin** security group is required in order to access the users page.

User Management has multiple tabs.  The first one, **users** contains the list of actual users, the remaining tabs
can be used to group and mange the users by project, role, organisation and enterprise. 

.. figure::  _images/users.jpg
   :align:   center
   :width:   600px
   :alt:     User Management
   
   User Management
   
The top part of the tab has a number of filters that you can use to restrict the list of users.  This can be useful
if you have a lot of users.  You can also use it to verify which users are assigned to a particular project or role.
You can filter on:

*  Security group
*  Projects
*  Roles
*  Organisations
*  Two factor authentication - see :ref:`admin-security-two-factor`

Add User
--------

Click on the green **Add User** button to add a user.

Edit 
-----

Click on the user's name to edit their details.

Move to another organisation
----------------------------

Select the checkbox next to one or more users and click **Move To Organisation**, then choose the organisation to move
them to.  The same button on the **Projects** tab moves the selected projects.  It requires the administrator or
organisational administrator security group.

User Details
------------

.. figure::  _images/users1.jpg
   :align:   center
   :width:   500px
   :alt:     User Details
   
   User Details
   
*  **ident**.  This is readonly.  Once a user has an ident with which they logon to the system then this cannot
   be changed.
*  **Name**.  The user name.
*  **Current Organisation**.  If you have organisation administration privilege then you can move a user
   to a different organisation.
*  **Enterprise**.  If you have the enterprise administration privilege then you can move a user to a different 
   enterprise.
*  **Email**.  Set the users email address.

If you are editing a user then you will see a **reset password** checkbox that allows you to change their password.

Alternatively if you are creating a new user then you will see radio buttons and can select:

*  Send email to new user,
*  or Specify password.

If you select "send email" then the new user will get an email asking them to set their own password.  You should
use this option when creating analyst or admin users.  If you select specify password then you can set the password
for the new user.  This may be appropriate if you are creating "enumerator" users.

.. note::

  Admin and Analyst users have access to collected data and should all have their own accounts that they do not share. In addition they should
  specify strong passwords.  

  However if the user only has enumerator privilege then you may decide to allow multiple
  enumerators to share the same account. This may simplify administration of devices shared by multiple users. 

.. _security-groups:

Security Groups
+++++++++++++++

Specify the security groups that they user belongs to. These include:

*  Administrator:  Can manage users and passwords
*  Analyst: Can view, modify or delete collected data
*  Manage Console:  Can assign users in the console (v25.01+)
*  Data Protection Officer:  Can use the data protection tools, see :ref:`admin-data-protection` (v26.05+)
*  Enterprise Admin:  Can create enterprises and move between them
*  Enumerator: Can download surveys and submit data
*  Manage Data: Can access the console
*  Manage Tasks: Can create and manage tasks
*  Organisational Admin:  Can create organisations and move between them
*  Security Manager:  Can create and assign security roles, set password strength, require two factor authentication
   in the organisation, clear a user's two factor authentication or change the date they must set it up by, turn
   redactions on or off, change how long a bundle keeps its cases, place and release legal holds, and view the audit
   of erased data (v27.01+)
*  Template Data Submit:  Can send report files in the Ingest module, see :ref:`ingest` (v27.01+)
*  View Data.  Can view data but not modify it
*  View Own Data.  Can view their own data, that is data records that they submitted

.. note::

  The view own data security group can currently only be used to access data using the data API (:ref:`survey-data-json`).  However if the user also
  has the "manage" security privilege then they can see their data in the console.

Refer to :ref:`organisational-hierarchy` for an overview of how these security groups can be used to compartmentalise data.

Projects
+++++++++

Users will only be able to access forms that are in the projects they have been given access to.  
This can be used to prevent enumerators and analysts access forms that they are not working on.  
However users with the admin security group can always give themselves access to any project.

Roles
+++++

Assign roles to the user.

.. _user-modules:

Modules
+++++++

Requires Smap Server version 27.01+.

Choose the modules shown in the user's **Modules** menu, and the module they start in when they log on.

*  **Modules**.  Only the modules that the ticked security groups give access to are listed, and the list changes
   as soon as you tick or untick a security group.  Untick a module to hide it from the user's Modules menu and from the menu bar on the home page.
   This only changes the menus.  The user's security groups still decide what they can use, so a user who could
   reach a hidden module before can still open its pages and use its services.  The **Admin** module cannot be
   hidden from a user who has the Administrator security group, as they would no longer be able to change this.
*  **Start module**.  The module the user is taken to after logging on from the home page.  Only modules that the
   user's security groups give access to and that are shown are offered, so an enumerator cannot start in
   **Analysis**.  The list changes as you tick security groups and modules.  Leave it at **Default** to start the user
   in **Admin** if they have access to it, otherwise in **Analysis**, otherwise in **Web Forms**.  If the user's
   security groups later change so that they can no longer use their start module, they start in the default instead.

Organisation
++++++++++++

If multiple organisations are selected then the user will be able to move between them using their profile.
You can use this option to give a user the ability to change organisation even if they do not have the **org admin**
privilege.

Managing Users in Bulk
----------------------

Users can be exported to a spreadsheet and also imported from a spreadsheet.

Exporting Users
+++++++++++++++

On the users page select the users tab and then the menu "File" and then "Export"

.. figure::  _images/users2.jpg
   :align:   center
   :alt:     A spreadsheet with a list of user names and the security groups that they belong to
   
   Exported User List

All the users in the organisation will be included in the exported spreadsheet along with their security groups, projects, roles,
hidden modules and start module.  The password column will be empty, it is only used when importing a new user.

Importing Users
+++++++++++++++

The exported spreadsheet above, can be used as a template to add new users.  Specify:

*  user ident
*  name
*  email
*  password
*  security roles - specify "yes" in the security role column if you want the user to have that role
*  projects - Project names separated by semicolons
*  roles - Role names separated by semicolons
*  language - the users default language
*  hidden_modules - Modules to hide from the user's Modules menu, separated by semicolons, see :ref:`user-modules`.  The
   names are edit, admin, webforms, console, analysis, workflow, mailouts, api, reports, locations, operations, billing
   and privacy.  Requires Smap Server version 27.01+.
*  start_module - The module the user starts in after logging on, one of the names above.  Leave it empty for the
   default.  A row whose start module the user's security groups do not give access to, or that is hidden, is refused.
   Requires Smap Server version 27.01+.

Then to import the users select the menu "File" and then "Import".  Select the checkbox if you want the users in the file to replace users currently on
the system.

.. note::

  Users who have been manually added will not be replaced or modified in a bulk upload.  Hence you can manage bulk users by adding, modifying and deleting them
  but not manually added users.

.. Warning::

  When importing in bulk the password is set from the spreadsheet.  Hence i would recommend against using bulk imports to create users who have analyst or admin rights.
  It is better to add these users manually and allow them to set their own passwords before logging on.


Managing Users FieldTask Logon tokens
-------------------------------------

Users of FieldTask can sign in with a token instead of a password, by scanning a QR code shown on the user
management page.  Users with the "enumerator" security group have a QR code button next to their name.

.. figure::  _images/ftLogin3.png
   :align:   center
   :alt:     User administration page with an arrow pointing to the QR code button

   Button to show QR Code

Press the button to see whether the user already has a token, and to issue one.

.. figure::  _images/ftLogin4.png
   :align:   center
   :alt:     Popup showing QR Code

   QR Code to Scan

.. warning::

  The QR code can only be scanned while it is on screen.  The server keeps only a hash of the token and
  cannot display it again, so re-opening the dialog later shows that a token exists but not what it is.
  Have the device to hand before creating one.

Creating a token withdraws any the user already had, as does deleting one.  In either case a device
holding the old token stops being able to connect and has to scan the new code.