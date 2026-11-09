# Installation

Resume Rewind is distributed through a Jellyfin plugin repository.

## Requirements

Before installing Resume Rewind, install these two Jellyfin plugins:

- **[[Plugin Pages](https://github.com/IAmParadox27/jellyfin-plugin-pages)](https://github.com/IAmParadox27/jellyfin-plugin-pages)** – Adds the navigation entry for users to access their personal Resume Rewind preferences.
- **[[File Transformation](https://github.com/IAmParadox27/jellyfin-plugin-file-transformation)](https://github.com/IAmParadox27/jellyfin-plugin-file-transformation)** – Required for Plugin Pages to inject its navigation entry into the Jellyfin interface.

Both plugins must be installed and enabled. Restart Jellyfin after installing or enabling them.

## Stable Installation

1. Open the Jellyfin Dashboard.
2. Navigate to **Plugins → Repositories**.
3. Add a repository with the following information:

   **Repository Name:** Resume Rewind

   **Repository URL:**
   ```text
   https://raw.githubusercontent.com/byteseekersocial/Resume-Rewind/latest/manifest.json
   ```

4. Save the repository.
5. Refresh the plugin catalog.
6. Find **Resume Rewind** and install it.
7. Restart your Jellyfin server.

## Testing Installation

Testing releases contain development versions that may have bugs or unfinished features.

To install them, add another repository:

**Repository Name:** Resume Rewind Testing

**Repository URL:**
```text
https://raw.githubusercontent.com/byteseekersocial/Resume-Rewind/testing/manifest.json
```

Save the repository and refresh the plugin catalog.

**Note:** The testing repository is intended for users who are comfortable testing development releases.

## After Installation

Once Jellyfin has restarted:

- Administrators can configure the plugin through its configuration page.
- Users can access their personal preferences through the **Resume Rewind** entry in the Jellyfin navigation menu.
- If the preferences entry does not appear, verify that Plugin Pages and File Transformation are both installed and enabled.

See the [Administrator Guide](Administrator-Guide) and [User Guide](User-Guide) for instructions.