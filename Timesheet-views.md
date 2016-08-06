# Weekly view

The weekly view reports aggregated timelogs over an Order/activity/issue triple (issue can be missing). This means that each cell may sum values of two or more time entries, related to a specific day, Order and Activity, into the same row. 
Changing the value will create a new timelog entry (if the cell was empty), or will change values or delete entries 
starting from the last one.

Local Orders' Target Versions, their project and (if any) the issues are linked in the display if visible.

The week view starts from monday to sunday around the current day. It is also possible to have different period length
 by changing the 'view' parameter on the URL to a numeric one. For a more detailed view of each entry, refer to the daily view (which is different from setting view=1). 
 
Clicking on a day label will bring to the related day view, or you may use the link in the contextual menu.

Entries in a row can be:
* deleted in one shot
* copied to the next period, if the next period is empty
* removed from the timesheet in one shot
* changed activity (after saving)

![Timesheets](https://github.com/maxrossello/redmine_app_timesheets/blob/master/screenshots/WeeklyView.png)

# Daily view

The daily view reports every single timelog (even when having the same Order/activity/issue), and allows for commenting.

![Timesheets](https://github.com/maxrossello/redmine_app_timesheets/blob/master/screenshots/DailyView.png)