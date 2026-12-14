=== Social Posts Sync ===
Contributors: hylbee
Tags: facebook, instagram, social media, sync, custom post type
Requires at least: 6.0
Tested up to: 7.0
Stable tag: 1.3.2
Requires PHP: 8.0
License: GPL-2.0-or-later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Fetches posts from your social media platforms and saves them as custom WordPress post types.

== Description ==

Sync Facebook Pages and Instagram Business accounts to WordPress via the Meta Graph API.

= Features =

* Facebook login relayed by the Hylbee proxy server (`social-proxy.hylbee.pro`) — the Meta app is managed by Hylbee, no Meta app to create. A Hylbee licence key is required; licence key and access token are stored encrypted (AES-256-CBC + HMAC-SHA256 encrypt-then-MAC)
* Facebook — fetch posts from public pages (no admin rights required)
* Instagram — fetch posts from your own Business accounts (direct) or from any public Business account (Business Discovery)
* Custom Post Type `social_post` with rich metadata (platform, likes, author, permalink, media, video, gallery)
* Automatic media sideloading — images are downloaded and added to the WordPress media library, with deduplication and MIME type whitelist validation
* Incremental sync — only fetches new posts since the last run
* WP-Cron scheduling — hourly, every 6 h, every 12 h, or daily
* Rate-limit back-off — exponential back-off from 15 min to 4 h when the API throttles requests
* Elementor dynamic tags — 8 tags to display social post data inside Elementor templates
* Admin UI — four-tab settings page: API connection, sources, sync, advanced
* Sync lock — prevents concurrent syncs; manual unlock available

== Installation ==

1. Upload the `social-posts-sync` folder to `/wp-content/plugins/`.
2. Activate the plugin from **Plugins > Installed Plugins**.
3. Go to **Settings > Social Posts Sync** to configure it.

== Configuration ==

= API tab =

You do not need to create a Meta app. The Meta app is managed by Hylbee, and the OAuth flow goes through the Hylbee proxy server.

1. Get a licence key from Hylbee (see "How do I get a licence key?" in the FAQ below).
2. Go to Settings > Social Posts Sync > API Configuration, enter the key in the "License key" field and click Save license. The key is checked against the Hylbee proxy before it is stored.
3. In the "Facebook Connection" section, click Connect with Facebook and complete the login. Without a saved licence key, this button is not shown.

Once connected, the account name and token expiry date are displayed. The plugin warns you 7 days before the token expires and refreshes it daily through the proxy when it is about to expire. "Disconnect license" revokes the licence on the proxy for your domain and removes the local key.

= Sources tab =

Add the Facebook pages or Instagram accounts you want to sync by numeric page ID, numeric IG Business Account ID, or Instagram username.

= Sync tab =

* Max posts per source — 1 to 100 (default 20)
* Cron frequency — hourly / every 6 h / every 12 h / daily
* Manual sync — trigger an immediate sync from the admin
* Sync log — last 10 sync runs with success/error counts per source

= Advanced tab =

* CPT slug (default: social-posts)
* Media timeout — timeout for downloading images (10–120 s, default 30 s)
* Store raw data — save the full raw API response in `_scps_raw_data` (disabled by default)

== Frequently Asked Questions ==

= What Meta permissions are requested? =

You do not configure a Meta app yourself. When you connect with Facebook, the login goes through the Hylbee Meta app, which requests these permissions: `public_profile`, `pages_show_list`, `pages_read_engagement`, `instagram_basic`, `instagram_content_publish`

= How do I get a licence key? =

Send an e-mail to contact@hylbee.fr to request a licence key.

= Is a licence key required? =

Yes. The Facebook connection is only available once a valid licence key has been saved in the API Configuration tab.

= Does the plugin work without Elementor? =

Yes. Elementor dynamic tags are registered only when Elementor is active. All other features work independently.

= Is AUTH_KEY required? =

Yes. `AUTH_KEY` must be defined in your `wp-config.php` (it is in every standard WordPress install). The plugin uses it to derive the AES-256-CBC encryption key for stored tokens.

== Changelog ==

= 1.3.2 =
* Update: bump Meta Graph API endpoints to v25.0
* Fix: improve access token handling in MetaOAuth and FacebookFeed
* Feat: deactivate licence on proxy during hard reset
* Refacto: set default likes_count to 0 in FacebookPostNormalizer; improve error logging and 4-byte Unicode handling in PostSyncer
* Fix: sanitize error messages in PostSyncer and FacebookFeed for improved security

= 1.3.1 =
* Fix: send licence revocation request as JSON to avoid CSRF 419 error on proxy

= 1.3.0 =
* Refacto: remove delegation facades, use direct calls and static methods
* Feat: add licence revocation via dedicated LicenceManager (proxy + local cleanup)
* Fix: update translation system — rebuilt .pot and en_US .po files to match current codebase

= 1.2.2 =
* Fix: replace cURL with WP HTTP API (wp_remote_get) in media sideloader
* Fix: replace unlink() with wp_delete_file(), parse_url() with wp_parse_url()
* Fix: wrap error_log() calls with WP_DEBUG condition
* Fix: missing translators comments in GalleryMetabox and SettingsPage
* Fix: EscapeOutput false positive in MetaApiClient (int code passed to exception)
* Fix: phpcs ignore with justification for meta_query (covered by DB index)
* Fix: remove schema change (CREATE INDEX) on activation — incompatible with WordPress.org guidelines
* Add: readme.txt for WordPress.org compatibility

= 1.2.1 =
* Fix: correct Publications count in sync stats by introducing _scps_account_id

= 1.2.0 =
* Enhance encryption: AES-256-CBC + HMAC-SHA256, optional SCPS_ENCRYPTION_SALT for key rotation
* Refacto: inject PostSyncer via constructor in SyncRunner

== Upgrade Notice ==

= 1.3.2 =
Meta Graph API bumped to v25.0; security and stability improvements. No breaking changes.

= 1.3.1 =
Fix licence revocation failing with HTTP 419 on the proxy server.

= 1.3.0 =
Internal refactoring and licence management improvements. No breaking changes.

= 1.2.2 =
WordPress.org Plugin Check compliance fixes. No breaking changes.
