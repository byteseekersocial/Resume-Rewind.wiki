# Administrator Guide

Resume Rewind allows administrators to configure default rewind settings for the entire Jellyfin server.

## Opening the Configuration Page

1. Open the Jellyfin Dashboard.
2. Navigate to **Plugins → My Plugins**.
3. Select **Resume Rewind**.
4. Open its configuration page.

## Available Settings

### TV Episodes

- **Enable Episode Rewind:** Enable or disable episode rewinding by default.
- **Episode Rewind Seconds:** Choose how many seconds episodes rewind.

### Movies

- **Enable Movie Rewind:** Enable or disable movie rewinding by default.
- **Movie Rewind Seconds:** Choose how many seconds movies rewind.

The rewind duration can be set between **0 and 60 seconds**.

Setting the duration to `0` effectively disables rewinding for that media type.

## Saving Changes

After changing the settings, select **Save**.

These settings become the defaults for users who have not customized their individual preferences.

## Individual User Preferences

Users can override administrator defaults independently for movies and episodes.

For example, a user can use the server's episode settings while choosing different movie settings.

Resetting a user's preferences for a media type restores the corresponding administrator defaults.

See the [User Guide](User-Guide) for more information.