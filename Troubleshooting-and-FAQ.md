# Troubleshooting and FAQ

## No activity appears

Confirm the plugin is active, generate a supported event after activation, and verify the current user can list users. Activity is not reconstructed retroactively.

## An expected third-party action is missing

The plugin records its built-in WordPress hooks. A third-party plugin may use a custom workflow that does not fire them. That integration should register a custom type or call `wp_insert_user_activity()`.

## The IP address is the proxy address

Review the web server or trusted-proxy configuration. Do not blindly trust forwarded headers from arbitrary clients.

## Activity disappeared

The scheduled retention task trashes older entries. Check the trash and review the `wp_user_activity_trash_days_to_keep` filter.

## Does it create database tables?

No. It uses the `activity` post type and WordPress post metadata.

## Is the log immutable?

No. Authorized administrators can edit or delete entries, and database administrators can change stored data. Treat it as an operational activity log, not cryptographic audit evidence.

## Where should bugs be reported?

Use [GitHub Issues](https://github.com/stuttter/wp-user-activity/issues) for reproducible development issues or the [WordPress.org support forum](https://wordpress.org/support/plugin/wp-user-activity/) for site support.
