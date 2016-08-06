Both global and local Orders can be enabled or disabled via the Order administrative interface. Global Orders can be further configured to assign order activities and permissions.

Global Orders can be shared to projects and used with project issues for accounting purposes. They are hidden to unprivileged users.

![OrderManagement](https://github.com/maxrossello/redmine_app_timesheets/blob/master/screenshots//AdministrativeView.png)

## Activity selection

The left pane of a global Order's configuration page allows to select the activities associated to the specific Order.
The set of activities selected for a global Order assigned to a timelog over a project issue has no relation with the issue's project activities.

![OrderManagement](https://github.com/maxrossello/redmine_app_timesheets/blob/master/screenshots//ActivitySelection.png)

## Permissions assignment

The right pane of a global Order's configuration page allows to select individual users and/or user groups who are able to use the Order, and assign readonly/readwrite permissions over other users' timesheets for the given Order.

Redmine administrators and Orders administrators (those who can access the interface) always have Edit permission on
every Order where they are listed (marked with an angel icon). The requirement to be listed is a help to reduce clutter
in timesheet interface for admins on systems with many Orders.

![OrderManagement](https://github.com/maxrossello/redmine_app_timesheets/blob/master/screenshots/OrderPermissions.png)

