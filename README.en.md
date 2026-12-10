# Cloudflare® - MediaWiki

This extension purges Cloudflare cache when updating pages or re-uploading images, with the primary aim of clearing image cache.

It's recommended to read the page [Using CloudFlare with MediaWiki – harugon's blog](https://blog.r9g.net/archives/121) before installation.

## Requirements
- PHP 8.0 (8.3 or later on MediaWiki 1.47)
- MediaWiki 1.43 or later (supports 1.47 LTS)

## Install

Download the file `Cloudflare-{version}.tar.gz` from the URL [Releases · harugon/mediawiki-extensions-cloudflare](https://github.com/harugon/mediawiki-extensions-cloudflare/releases) and extract it to the extensions directory.

Add the following to LocalSettings.php along with your Cloudflare API information:

```php
wfLoadExtension('Cloudflare');
$wgCloudflareAPIToken = '';
$wgCloudflareZoneID = '';
```

The preferred authentication method is `$wgCloudflareAPIToken`. Create one at [API Tokens - Cloudflare](https://dash.cloudflare.com/profile/api-tokens) with the "Cache Purge" permission.

The deprecated `$wgCloudflareEmail` and `$wgCloudflareAPIKey` combination is still supported but will be removed in a future release.

```php
// Deprecated:
$wgCloudflareEmail = '';
$wgCloudflareAPIKey = '';
```

## Config

| Variable                 | Default value | Notes                                                                                                                   |
| ------------------------ | ------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `$wgCloudflareAPIToken`    | `""`          | API token (create one at [API Tokens - Cloudflare](https://dash.cloudflare.com/profile/api-tokens) with Cache Purge permission) |
| `$wgCloudflareEmail`      | `""`          | **Deprecated.** Email address for legacy Cloudflare auth. Use `$wgCloudflareAPIToken` instead. |
| `$wgCloudflareAPIKey`     | `""`          | **Deprecated.** Global API key for legacy Cloudflare auth. Use `$wgCloudflareAPIToken` instead. |
| `$wgCloudflareZoneID`    | `""`          | Site (URL) ID (You can get it from the dashboard of the site)                                                           |
| `$wgCloudflarePurgePage` | `false`       | Purge cache when articles are updated                                                                                   |
| `$wgCloudflarePurgeFile` | `true`        | Purge cache when files (images) are updated                                                                             |
|

### Caching Article Pages

If enabling `$wgCloudflarePurgePage`, it's necessary to set a Page Rule of Bypass Cache on Cookie. (Only available on Business and Enterprise plans.)

## Issues

- API Rate limits
- When Varnish is in place... (There's a possibility that Cloudflare may disappear first in the sequence Cloudflare->Varnish->origin?)

## Disclaimer

Cloudflare, the Cloudflare logo, and Cloudflare Workers are trademarks and/or registered trademarks of Cloudflare, Inc. in the United States and other jurisdictions.
