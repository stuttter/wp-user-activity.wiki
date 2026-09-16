# Getting Started

## Install and activate

Install WP User Activity from WordPress.org or upload the plugin, then activate it from **Plugins**. The **Activity** menu appears near the top of the WordPress administration menu.

No setup is required. The plugin begins recording supported events as they occur.

## Generate and review activity

1. Create or update a post, term, user, menu, or widget, or perform another supported action.
2. Open **Activity**.
3. Use **All actions** or **All users** to narrow the log.
4. Select an action description to inspect its stored details.

## Storage model

Each activity is an `activity` custom post with related post metadata. The plugin uses WordPress's existing posts and postmeta tables; it does not create or alter custom tables.

## WP User Profiles integration

When WP User Profiles is active, an **Activity** section is added to the user profile interface. It shows activity associated with the selected user while preserving the central log.

## Before using the log for security decisions

Review your site's retention, proxy configuration, user access, and privacy policy. Activity logs provide useful operational evidence but are not an immutable audit system.
