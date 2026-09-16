# Activity Details and Metadata

Select an entry from the activity log to inspect its details.

![Activity object and user metadata](images/activity-details.png)

## Object data

An entry can store:

- object type;
- object subtype;
- object name;
- object ID; and
- action.

The type and action determine the human-readable sentence shown in the log. The subtype, name, and ID connect that sentence to a WordPress object when available.

## User and session data

The activity post author identifies the acting WordPress user. Metadata can also store:

- IP address; and
- browser user-agent string.

Anonymous or system activity may use user ID `0` and be presented as site-level activity.

## Metadata keys

The plugin stores values using these keys:

- `wp_user_activity_object_type`
- `wp_user_activity_object_subtype`
- `wp_user_activity_object_name`
- `wp_user_activity_object_id`
- `wp_user_activity_action`
- `wp_user_activity_ip`
- `wp_user_activity_ua`

Use `wp_user_activity_get_meta( $activity_id )` instead of reading each key separately when application code needs the complete record.
