# Today Facts in History for WordPress

A legacy WordPress plugin that displays historical events for the current calendar date. The `[tdfacts]` shortcode fetches events from the On This Day feed and tries to augment them with Wikipedia summaries and thumbnails.

![Flow from WordPress shortcode through the historical event feed to event cards](docs/overview.svg)

## Try it locally

1. Install this folder under a disposable site's `wp-content/plugins/` directory, then activate **Today Facts In History**.
2. Add `[tdfacts]` in a Shortcode block on a test page.
3. Preview the page. The event feed and the Wikipedia summary endpoint must be reachable from WordPress.

The shortcode and remote requests live in [`today-facts-history.php`](today-facts-history.php). The included `sample.html` is a reference fragment, not a standalone demo.

**Status:** Historical plugin; current compatibility is unverified. It also registers a site-wide plugin auto-update filter, so test it only on an isolated WordPress install. Third-party text and imagery retain their own licensing terms.
