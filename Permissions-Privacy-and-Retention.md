# Permissions, Privacy, and Retention

## Capabilities

Reading or managing activity maps to the ability to list users. Creating activity manually through the post-type UI is denied. Site owners should review who has `list_users`, because activity can include operational and personal information.

The post type defines activity-specific capabilities such as `read_activity`, `edit_activities`, and `delete_activities`; the plugin's meta-capability mapping resolves them to WordPress capabilities.

## Privacy

IP addresses and user-agent strings can be personal data. Document why the site records them, restrict access, define retention, and honor applicable privacy requirements.

Reverse proxies and CDNs can affect the apparent client IP. The plugin reads request context; it does not independently verify proxy trust.

## Retention

A daily scheduled task trashes published activity older than 14 days by default. It processes up to 100 entries at a time and can schedule another pass after 60 seconds when a full batch is found.

These values are filterable:

```php
add_filter( 'wp_user_activity_trash_days_to_keep', function () {
	return 30;
} );
```

- `wp_user_activity_trash_days_to_keep` changes the age threshold.
- `wp_user_activity_trash_each` changes the batch size.
- `wp_user_activity_trash_time` changes the follow-up delay.

Trashed entries remain subject to WordPress's normal trash-deletion policy.
