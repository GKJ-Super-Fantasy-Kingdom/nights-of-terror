# Contributing to Nights of Terror

## Report a Bug

Include the game, mod and BepInEx versions, plus your kingdom, day and reproduction steps. For a display or controls issue, include the UI scale and input scheme. Share the relevant log excerpt with local user paths removed.

## Build and Test

Use the .NET SDK, Python 3, a reviewed Super Fantasy Kingdom build, and a BepInEx 5 profile. Set both paths in the PowerShell session that runs the build and packaging recipe.

~~~powershell
$env:GameDir = 'C:/path/to/Super Fantasy Kingdom'
$env:ProfileDir = 'C:/path/to/BepInEx profile'
dotnet build NightsOfTerror.csproj -c Release
python package.py
~~~

Use the game directory containing `Super Fantasy Kingdom_Data/Managed` and the profile directory containing `BepInEx/core`. Individual builds accept `-p:GameDir=…` and `-p:ProfileDir=…`. Install any Python dependencies required by the package recipe. See the [test directory](tests) for this mod’s checks. Live playtests use a reviewed private player and copied saves.

### Repository Checks

Use the .NET SDK, Python with Pillow, the managed assemblies from your game installation and a BepInEx 5 profile. Set the `GameDir` and `ProfileDir` environment variables to the game and profile directories. Run `python package.py` to build the local ZIP in `dist`.

Run `tests/VerifyRuntime.ps1` in PowerShell 7 against that package and the installed assemblies. For live testing, use a copied save. Keep game binaries, save files, personal logs and local build output out of commits.

## Submit a Change

Fork the repository, make the change on a branch and describe the player-visible effect and the tests you ran. Use Conventional Commits for commit messages and pull request titles.

## Commit Messages

Use Conventional Commits, for example `fix(ui): restore selection after closing the panel`.
