A cached page keeps the tracking tag it was rendered with. When a site's tag changes, the plugin fires an action so the site's cached pages can be purged.

```php
do_action( 'owa_wp_tag_changed', int $blog_id );
```

It fires once per affected site, inside that site's context (`switch_to_blog()` on multisite), when a save changes any of:

- Enable OWA, or the site's Tracking switch on the network page
- OWA Server Endpoint
- Observation Profile

It also fires when a check finds a different OWA version at the endpoint. A save that changes none of them fires nothing.

## Proxy Cache Purge

The plugin adds `owa_wp_tag_changed` to Proxy Cache Purge's `varnish_http_purge_events` and `varnish_http_purge_events_full` filters. Proxy Cache Purge purges the whole site on it. No setup needed.

## Other caches

Hook the action and purge the current site:

```php
add_action( 'owa_wp_tag_changed', function () {
	// purge every cached page of the current site
} );
```
