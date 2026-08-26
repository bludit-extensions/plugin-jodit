# Jodit for Bludit

HTML editor for formatting content, a lightweight WYSIWYG alternative to
writing Markdown.

## Install

From the Bludit admin panel: **Plugins → Add a plugin**, then look for *Jodit*
in the plugins directory.

To install a specific version by hand, download the zip from the
[releases](../../releases) and unpack it into `bl-plugins/` so the files end up
in `bl-plugins/jodit/`.

## Releasing

Push a tag and the release workflow builds `jodit.zip` and attaches it:

```bash
git tag v4.13.10
git push origin v4.13.10
```

The version in `metadata.json` has to match the tag, the workflow checks it.
The sha256 printed in the build log is what
[bludit/plugins](https://github.com/bludit/plugins) records in `index.json`.

## Licence

The plugin is MIT. Jodit itself is MIT, see <https://xdsoft.net/jodit/>.
