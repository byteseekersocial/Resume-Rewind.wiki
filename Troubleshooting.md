# Troubleshooting

This page covers common Resume Rewind problems.

## Playback Does Not Rewind

1. Make sure Resume Rewind is installed and enabled.
2. Check that rewinding is enabled for the affected media type.
3. Make sure the rewind duration is greater than zero.
4. Check your individual preferences. They may override the administrator's settings.

## Preferences Page Says "Page Not Found"

1. Make sure Resume Rewind is installed and enabled.
2. Make sure the **Plugin Pages** plugin is installed and enabled.
3. Try opening the preferences page through Jellyfin Web.
4. Restart the Jellyfin application and try again.

Some clients may handle custom plugin pages differently. Playback rewinding can still work even if the preferences page does not.

## Settings Are Not Being Applied

Check whether you have customized the affected media type. Individual preferences take priority over administrator defaults.

You can use the reset option to return to the administrator's settings.

## Reporting a Problem

If you cannot resolve the issue, [[open a GitHub issue](https://github.com/byteseekersocial/Resume-Rewind/issues)](https://github.com/byteseekersocial/Resume-Rewind/issues).

Please include:

- Jellyfin server version.
- Resume Rewind version.
- Affected Jellyfin client.
- Description of the problem.
- Relevant server logs, if available.

Do not include passwords, API keys, or other sensitive information.