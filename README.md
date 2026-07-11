# Share to Karakeep for Tiny Tiny RSS

A Tiny Tiny RSS plugin that adds a bookmark button to articles and saves their original links directly to a [Karakeep](https://karakeep.app/) instance.

## Features

- One-click saving from the article toolbar
- Optional default tags
- Optional automatic favourite and archive flags
- Visual saving/saved state and useful API error messages

## Installation

Clone the repository into TT-RSS's local plugin directory using the required plugin directory name:

```bash
cd /path/to/tt-rss/plugins.local
git clone https://github.com/TheVerwalter/tt-rss-share-to-karakeep.git share_to_karakeep
```

Enable **share_to_karakeep** under **Preferences → Plugins**.

## Configuration

Open **Preferences → Plugins → Karakeep** and enter:

- **Karakeep URL**, for example `https://karakeep.example.com`
- **API key** created in Karakeep
- optional comma-separated default tags
- optional favourite/archive defaults

The plugin automatically appends `/api/v1` when the configured URL does not already end in an API-version path.

The API key is sent only to the configured Karakeep server as a Bearer token. TT-RSS stores the setting in its plugin preference storage; protect access to your TT-RSS account and database accordingly.

## Requirements

- A current Tiny Tiny RSS installation
- PHP cURL support
- A reachable Karakeep instance with its v1 REST API

The plugin uses `POST /api/v1/bookmarks` and, when tags are configured, `POST /api/v1/bookmarks/{bookmarkId}/tags`.

## Maintenance

This plugin is independently maintained and is not part of the official Tiny Tiny RSS or Karakeep distributions.

Original plugin by [BigFabe](https://github.com/bigfabe), maintained by [TheVerwalter](https://github.com/TheVerwalter).

## License

No license has been specified yet.
