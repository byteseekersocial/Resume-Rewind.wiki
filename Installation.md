# Installation

Resume Rewind is distributed through a Jellyfin plugin repository.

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
- Users can configure their personal preferences through the Resume Rewind preferences page.

See the [Administrator Guide](Administrator-Guide) and [User Guide](User-Guide) for instructions.