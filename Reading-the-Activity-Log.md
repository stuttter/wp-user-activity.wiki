# Reading the Activity Log

Open **Activity** to view the log. The table is newest-first by default.

![Activity entries with action, date, and session columns](images/activity-log.png)

## Columns

- **Type** uses a Dashicon to identify the object family.
- **Action** describes who did what and links to relevant users or objects when possible.
- **Date** shows the stored WordPress date and time.
- **Session** displays the IP address and exposes the user agent as supporting context.

## Filters

- **All actions** groups actions by object type, such as Posts → Update or Users → Login.
- **All users** limits entries to a selected activity author.
- Search uses the standard WordPress list-table search.

## Sorting

The Type, Action, Date, and Session columns can participate in list-table sorting. Date remains the most useful default when reconstructing a sequence of events.

## Editing and deletion

Users with activity-management capabilities can inspect, update, trash, restore, or delete entries through standard WordPress controls. Creating arbitrary activity entries from the normal “Add New” flow is disabled.
