# Creating a Release

This guide describes how to manually build, package, and publish a Resume Rewind release using Windows PowerShell.

Replace `VERSION` with the new version number throughout the instructions. For example, `0.1.2.6`.

## 1. Update the Version

Open:

```text
Jellyfin.Plugin.Template/Jellyfin.Plugin.Template.csproj
```

Update the package, assembly, and file version values to the new version.

Commit and push your code changes to the appropriate branch.

- `testing` for development releases.
- `latest` for stable releases.

## 2. Build the Plugin

From the repository root, run:

```powershell
dotnet build .\Jellyfin.Plugin.Template\Jellyfin.Plugin.Template.csproj -c Release
```

Do not continue if the build fails.

## 3. Create the ZIP

Set the version and run:

```powershell
$version = "VERSION"
$source = ".\Jellyfin.Plugin.Template\bin\Release\net10.0"
$destination = ".\release\resume-rewind_$version.zip"

New-Item -ItemType Directory -Force -Path ".\release" | Out-Null

Compress-Archive -Path `
    "$source\ResumeRewind.dll", `
    "$source\ResumeRewind.deps.json", `
    "$source\ResumeRewind.pdb", `
    "$source\ResumeRewind.xml" `
    -DestinationPath $destination -Force
```

The ZIP should contain:

```text
ResumeRewind.dll
ResumeRewind.deps.json
ResumeRewind.pdb
ResumeRewind.xml
```

## 4. Verify the ZIP

Check the ZIP contents:

```powershell
tar -tf ".\release\resume-rewind_VERSION.zip"
```

Calculate its MD5 checksum:

```powershell
Get-FileHash ".\release\resume-rewind_VERSION.zip" -Algorithm MD5
```

Copy the MD5 value. You will need it for the manifest.

## 5. Update the Manifest

Open `manifest.json` on the branch you are releasing:

- Stable: `latest`
- Testing: `testing`

Update the release entry with:

- Version number.
- ZIP download URL.
- MD5 checksum.
- UTC timestamp.

Generate a timestamp with:

```powershell
(Get-Date).ToUniversalTime().ToString("yyyy-MM-ddTHH:mm:ss.fffZ")
```

The stable ZIP URL follows this format:

```text
https://github.com/byteseekersocial/Resume-Rewind/releases/download/vVERSION/resume-rewind_VERSION.zip
```

For testing releases, use the testing tag:

```text
testing-vVERSION
```

Keep the existing manifest structure and make sure the JSON is valid.

## 6. Commit and Push the Manifest

Run:

```powershell
git add manifest.json
git commit -m "Update manifest for VERSION"
git push origin BRANCH
```

Replace `BRANCH` with `latest` or `testing`.

## 7. Publish the GitHub Release

1. Open [[GitHub Releases](https://github.com/byteseekersocial/Resume-Rewind/releases)](https://github.com/byteseekersocial/Resume-Rewind/releases).
2. Select **Draft a new release**.
3. Create the appropriate tag:
   - Stable: `vVERSION`
   - Testing: `testing-vVERSION`
4. Select the matching target branch.
5. Set the release title to `Resume Rewind VERSION`.
6. Add release notes describing the changes.
7. Upload `resume-rewind_VERSION.zip`.
8. Mark testing releases as pre-releases. Leave stable releases unchecked.
9. Publish the release.

## 8. Verify the Release

After publishing:

1. Confirm the ZIP is attached to the release.
2. Open the raw manifest for the appropriate branch.
3. Check the version, download URL, MD5, and timestamp.
4. Refresh the Jellyfin plugin catalog.
5. Confirm the new version appears.

**Important:** The GitHub release and ZIP must exist at the download URL advertised by the manifest. Make sure the release is published and the asset is uploaded before users attempt to install it.

## Release Checklist

- [ ] Version updated.
- [ ] Project builds successfully.
- [ ] ZIP created.
- [ ] ZIP contents verified.
- [ ] MD5 checksum calculated.
- [ ] Manifest updated.
- [ ] Manifest committed and pushed.
- [ ] GitHub release and tag created.
- [ ] ZIP uploaded.
- [ ] Release published.
- [ ] Manifest and plugin catalog verified.