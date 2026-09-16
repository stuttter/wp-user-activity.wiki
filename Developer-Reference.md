# Developer Reference

## Core functions

- `wp_insert_user_activity( $args )` inserts an activity and returns its post ID.
- `wp_user_activity_get_meta( $post_id )` returns normalized activity metadata.
- `wp_user_activity_get_all_actions()` returns registered type objects.
- `wp_register_user_activity_type( $class_name )` instantiates a type class.
- `wp_user_activity_register_action_callback()` registers a message formatter.
- `wp_get_user_activity_action()` builds human-readable output.
- `wp_get_user_activity_type_icon()` builds the type icon.
- `wp_get_user_activity_ip()` and `wp_get_user_activity_ua()` retrieve session context.

## Important filters

- `wp_get_default_user_activity_types`
- `wp_pre_insert_user_activity`
- `wp_user_activity_get_meta`
- `wp_user_activity_get_post_type`
- `wp_user_activity_get_post_type_args`
- `wp_user_activity_meta_caps`
- `wp_user_activity_menu_humility`
- `wp_user_activity_show_action_filter`
- `wp_user_activity_show_user_filter`
- `wp_user_activity_current_user_ip`
- `wp_user_activity_current_user_ua`
- `wp_user_activity_manage_posts_columns`

## Moving the menu

Returning `true` from `wp_user_activity_menu_humility` moves Activity beneath Dashboard:

```php
add_filter( 'wp_user_activity_menu_humility', '__return_true' );
```

## Post type

The default post type is `activity`. It is private and administration-only, supports export, and does not expose public archives or queries.
