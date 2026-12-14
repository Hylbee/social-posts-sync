# Social Posts Sync

Fetches posts from your social media platforms and save them as custom WordPress post types.

**Stable Tag:** 1.3.2
**Tested up to:** 7.0
**Requires at least:** 6.0
**Requires PHP:** 8.0
**License:** GPL-2.0-or-later
**License URI:** https://www.gnu.org/licenses/gpl-2.0.html

---

## Features

- **Facebook login relayed by the Hylbee proxy server** (`social-proxy.hylbee.pro`) — the Meta app is managed by Hylbee, so you do not create one. A Hylbee licence key is required; licence key and access token are stored encrypted (AES-256-CBC + HMAC-SHA256 encrypt-then-MAC)
- **Facebook** — fetch posts from public pages (no admin rights required)
- **Instagram** — fetch posts from your own Business accounts (direct) or from any public Business account (Business Discovery)
- **Custom Post Type** `social_post` with rich metadata (platform, likes, author, permalink, media, video, gallery)
- **Automatic media sideloading** — images are downloaded and added to the WordPress media library, with deduplication, MIME type whitelist validation, and parallel curl_multi downloads
- **Incremental sync** — only fetches new posts since the last run
- **WP-Cron scheduling** — hourly, every 6 h, every 12 h, or daily
- **Rate-limit back-off** — exponential back-off from 15 min to 4 h when the API throttles requests
- **Elementor dynamic tags** — 8 tags to display social post data inside Elementor templates
- **Admin UI** — four-tab settings page: API connection, sources, sync, advanced
- **Sync lock** — prevents concurrent syncs; manual unlock available

---

## Requirements

| Requirement | Minimum version |
|---|---|
| WordPress | 6.0 |
| PHP | 8.0 |
| Elementor *(optional)* | any recent version |
| Hylbee licence key | obtained from Hylbee by e-mail (see below) |

### Licence key

A Hylbee licence key is required to enable the Facebook connection. For now, licence keys are obtained by e-mail: write to [contact@hylbee.fr](mailto:contact@hylbee.fr).

### Meta permissions requested at login

You do not create or configure a Meta app. When you connect with Facebook, the login goes through the Hylbee Meta app, which requests these permissions:

`public_profile`, `pages_show_list`, `pages_read_engagement`, `instagram_basic`, `instagram_content_publish`

> **Note:** `AUTH_KEY` must be defined in your `wp-config.php` (it is in every standard WordPress install). The plugin uses it to derive the AES-256-CBC encryption key and the HMAC-SHA256 key for stored tokens.
>
> **Optional:** define `SCPS_ENCRYPTION_SALT` in `wp-config.php` to use a custom salt for encryption key rotation instead of the default `AUTH_KEY`-derived salt.

---

## Installation

1. Upload the `social-posts-sync` folder to `/wp-content/plugins/`.
2. Activate the plugin from **Plugins > Installed Plugins**.
3. Go to **Settings > Social Posts Sync** to configure it.

---

## Configuration

### 1 — API tab

The Meta app is managed by Hylbee and the OAuth flow is relayed by the Hylbee proxy server (`https://social-proxy.hylbee.pro`): there is no Meta app, App ID, App Secret or Callback URI to configure.

1. Get a licence key from Hylbee by e-mail ([contact@hylbee.fr](mailto:contact@hylbee.fr)).
2. Go to **Settings > Social Posts Sync > API Configuration**, enter the key in the **License key** field and click **Save license**. The key is validated against the proxy before it is stored.
3. In the **Facebook Connection** section, click **Connect with Facebook** and complete the login. This button only appears once a licence key is saved.

The connected account name and token expiry date are shown once you are authenticated. The plugin warns you 7 days before the token expires, and a daily task refreshes the token through the proxy when it is about to expire.

**Disconnect** removes the stored access token. **Disconnect license** revokes the licence on the proxy for your domain and deletes the local key.

### 2 — Sources tab

Add the Facebook pages or Instagram accounts you want to sync:

| Identifier type | Platform | Example |
|---|---|---|
| Numeric page ID | Facebook | `123456789012345` |
| Numeric IG Business Account ID | Instagram (own account) | `987654321098765` |
| Instagram username | Instagram (Business Discovery) | `mybrand` |

You can load your own pages/accounts from the connected Meta account, or add any public page or Instagram Business account by entering its ID or username.

### 3 — Sync tab

- **Max posts per source** — 1 to 100 (default 20)
- **Cron frequency** — hourly / every 6 h / every 12 h / daily
- **Manual sync** — trigger an immediate sync from the admin
- **Sync log** — last 10 sync runs with success/error counts per source

### 4 — Advanced tab

| Setting | Default | Description |
|---|---|---|
| CPT slug | `social-posts` | Base URL for social post archives |
| Media timeout | 30 s | Timeout for downloading images (10–120 s) |
| Store raw data | `false` | Save the full raw API response in `_scps_raw_data` (disabled by default to save space) |

**Danger zone:**
- **Reset sync timestamps** — forces a full re-fetch on next sync (does not delete existing posts)
- **Purge posts** — deletes all `social_post` entries and their sideloaded media
- **Full reset** — purge + delete connection, settings, and all plugin options

---

## Custom Post Type

Posts are saved as the `social_post` post type and tagged with the `scps_platform` taxonomy (Facebook / Instagram).

### Meta fields

| Meta key | Description |
|---|---|
| `_scps_platform` | `facebook` or `instagram` |
| `_scps_source_id` | Original post ID on the platform |
| `_scps_content` | Caption / message |
| `_scps_permalink` | URL to the original post |
| `_scps_published_at` | Publication date (ISO 8601) |
| `_scps_media_urls` | JSON array of image URLs |
| `_scps_media_ids` | JSON array of sideloaded attachment IDs |
| `_scps_gallery_ids` | Comma-separated gallery attachment IDs |
| `_scps_video_url` | Video URL (not sideloaded) |
| `_scps_author_name` | Page or account name |
| `_scps_author_avatar` | Avatar URL |
| `_scps_likes_count` | Like count |
| `_scps_raw_data` | Full raw API response (JSON) |

---

## Elementor Dynamic Tags

When Elementor is active, the plugin registers a **Social Posts Sync** group with 8 dynamic tags usable inside any Elementor template applied to `social_post`:

| Tag (en_US title) | Tag ID | Output |
|---|---|---|
| Original Post Link | `scps-permalink` | URL — original post permalink |
| Social Platform | `scps-platform` | Text — `facebook` / `instagram` |
| Original Publication Date | `scps-published-at` | Text — formatted publication date |
| Page / Account Name | `scps-author-name` | Text — author name |
| Page / Account Avatar | `scps-author-avatar` | Image — author avatar |
| Like Count | `scps-likes-count` | Number — like count |
| Video URL | `scps-video-url` | URL — video URL |
| Post Images | `scps-gallery` | Gallery — sideloaded media attachments |

---

## Developer Hooks

### Actions

```php
// Fired just before a sync run starts.
// @param array $sources The enabled sources array.
do_action( 'scps_before_sync', $sources );

// Fired after a sync run completes.
// @param array $log The sync log entry for this run.
do_action( 'scps_after_sync', $log );
```

### Filters

```php
// Modify a normalized post before it is saved.
// @param array $normalized  The normalized post data.
// @param array $raw         The raw API response.
// @return array
apply_filters( 'scps_normalize_post', $normalized, $raw );
```

### Dependency injection

`SyncRunner` accepts an optional `PostSyncer` instance via its constructor, making it testable and extensible:

```php
$syncer = new PostSyncer();
$runner = new SyncRunner( $syncer );
$runner->run();
```

When called without arguments, `SyncRunner` instantiates its own `PostSyncer` internally.

### Normalized post structure

```php
[
    'platform'      => 'facebook' | 'instagram',
    'source_id'     => string,   // Platform post ID
    'content'       => string,   // Caption / message
    'permalink'     => string,   // URL to original post
    'published_at'  => string,   // ISO 8601
    'media_urls'    => string[], // Image URLs
    'video_url'     => string,   // Video URL or ''
    'author_name'   => string,
    'author_avatar' => string,
    'likes_count'   => int,
    'raw'           => array,    // Original API data
]
```

---

## Directory Structure

```
social-posts-sync/
├── social-posts-sync.php
└── includes/
    ├── helpers.php
    ├── ScpsHelpers.php
    ├── Auth/
    │   ├── MetaOAuth.php
    │   └── TokenStorage.php
    ├── Api/
    │   ├── FeedInterface.php
    │   ├── MetaApiClient.php
    │   ├── MetaApiException.php
    │   ├── FacebookFeed.php
    │   └── InstagramFeed.php
    ├── CPT/
    │   └── SocialPostCPT.php
    ├── Sync/
    │   ├── PostSyncer.php
    │   ├── SyncRunner.php
    │   └── CronSync.php
    ├── Cron/
    │   └── CronScheduler.php
    ├── Helpers/
    │   ├── Encryption.php
    │   ├── FacebookPostNormalizer.php
    │   ├── InstagramPostNormalizer.php
    │   ├── MediaSideloader.php
    │   └── ProxyClient.php
    ├── Admin/
    │   ├── SettingsPage.php
    │   ├── AjaxHandlers.php
    │   ├── AssetLoader.php
    │   ├── Tabs/
    │   │   ├── ApiTab.php
    │   │   ├── SourcesTab.php
    │   │   ├── SyncTab.php
    │   │   └── AdvancedTab.php
    │   └── Metaboxes/
    │       ├── SocialInfoMetabox.php
    │       └── GalleryMetabox.php
    └── Elementor/
        ├── DynamicTags.php
        └── Tags/
            ├── ScpsPermalinkTag.php
            ├── ScpsPlatformTag.php
            ├── ScpsPublishedAtTag.php
            ├── ScpsAuthorNameTag.php
            ├── ScpsAuthorAvatarTag.php
            ├── ScpsGalleryTag.php
            ├── ScpsLikesCountTag.php
            └── ScpsVideoUrlTag.php
```

---

## Changelog

### 1.3.2
- Update: bump Meta Graph API endpoints to v25.0
- Fix: improve access token handling in MetaOAuth and FacebookFeed
- Feat: deactivate licence on proxy during hard reset
- Refacto: set default `likes_count` to 0 in `FacebookPostNormalizer`; improve error logging and 4-byte Unicode handling in `PostSyncer`
- Fix: sanitize error messages in `PostSyncer` and `FacebookFeed` for improved security

### 1.3.1
- Fix: send licence revocation request as JSON to avoid CSRF 419 error on proxy

### 1.3.0
- Refacto: remove delegation facades, use direct calls and static methods
- Feat: add licence revocation via dedicated `LicenceManager` (proxy + local cleanup)
- Fix: update translation system — rebuilt `.pot` and `en_US` `.po` files to match current codebase

### 1.2.2
- Fix: replace cURL with WP HTTP API (`wp_remote_get`) in media sideloader
- Fix: replace `unlink()` with `wp_delete_file()`, `parse_url()` with `wp_parse_url()`
- Fix: wrap `error_log()` calls with `WP_DEBUG` condition
- Fix: missing translators comments in `GalleryMetabox` and `SettingsPage`
- Fix: `EscapeOutput` false positive in `MetaApiClient` (int code passed to exception)
- Fix: phpcs ignore with justification for `meta_query` (covered by DB index)
- Fix: remove schema change (`CREATE INDEX`) on activation — incompatible with WordPress.org guidelines
- Add: `readme.txt` for WordPress.org compatibility

### 1.2.1
- Fix: correct Publications count in sync stats by introducing `_scps_account_id`

### 1.2.0
- Enhance encryption: AES-256-CBC + HMAC-SHA256, optional `SCPS_ENCRYPTION_SALT` for key rotation
- Refacto: inject `PostSyncer` via constructor in `SyncRunner`

---

## License

GPL-2.0-or-later — see [https://www.gnu.org/licenses/gpl-2.0.html](https://www.gnu.org/licenses/gpl-2.0.html).
