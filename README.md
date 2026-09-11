# Wiki documentation

This folder contains the source content used to sync the GitHub Wiki repository.

## How to update the wiki

You can update the wiki content here and then sync it to the separate GitHub Wiki repository.

### Option 1: manual sync

From the project root:

```powershell
pwsh ./scripts/Sync-GitHubWiki.ps1
```

### Option 2: direct Git commands

```bash
git clone https://github.com/nahuelzanier/TIP-video-ludoteca.wiki.git
cp docs/wiki/*.md TIP-video-ludoteca.wiki/
git -C TIP-video-ludoteca.wiki add .
git -C TIP-video-ludoteca.wiki commit -m "Update wiki"
git -C TIP-video-ludoteca.wiki push
```

## Important note

GitHub Wiki is a separate repository from the main project repo. The source files here are the editable version for the project, while the actual wiki published on GitHub is stored in the wiki repository itself.
