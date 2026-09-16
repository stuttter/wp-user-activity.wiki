# Logged Actions

WP User Activity organizes events into object types and actions.

## Built-in types

- **Attachments:** upload, edit, delete
- **Comments:** create, pending, approve, unapprove, trash, untrash, spam, unspam, delete
- **Core:** update, automatic update
- **Exports:** download
- **Menus:** create, update, delete
- **Plugins:** install, update, activate, deactivate, file edit, delete
- **Posts:** create, update, delete, trash, untrash, spam, unspam, schedule
- **Settings:** update
- **Terms:** create, update, delete
- **Themes:** customize, install, update, activate, file edit, delete
- **Users:** login, failed login, logout, register, update, delete
- **Widgets:** update, delete

Custom post types and taxonomies are represented through their registered labels. Poorly labeled object types may fall back to their technical identifiers.

## Events that are not recorded

The plugin records its known hook integrations. It does not automatically capture every PHP function call, database query, HTTP request, page view, or third-party action. Extensions can register additional types and insert activity explicitly.

## Loop prevention

Activity insertion temporarily removes relevant post-status callbacks while creating the activity post. This prevents the act of logging an event from recursively creating more activity.
