# Ch4nKyy's Mod Loader

For lack of a better name.

DLL mod loader for Windows x64 using a version.dll proxy.

Find it on [Nexusmods](https://www.nexusmods.com/baldursgate3/mods/25474).

Usage:

- Put version.dll next to your game's exe.
- Create a directory called NativeMods next to the exe and put your DLL mods in there.

## Notes

Instead of forwarding the exports to the system version.dll, it forwards them to kernelbase.dll.
Loading the system version.dll by name is complicated, when the proxy version.dll is already loaded.
kernelbase.dll offers all the needed exports anyway.

Mods are loaded synchronously from a hook on the executable's \_initterm_e import. This keeps
LoadLibrary calls out of the mod loader's DllMain while still ensuring that mods are initialized
before the game continues past \_initterm_e. It requires the executable to import \_initterm_e from
api-ms-win-crt-runtime-l1-1-0.dll.

Loaded mods may optionally export void Init(). If present, the loader calls it once immediately
after successfully loading the DLL. Using Init() is recommended over performing substantial
initialization inside DllMain or deferring initialization to a worker thread, as it keeps
initialization synchronous and outside the loader lock.

The mods are loaded in case-insensitive, lexicographic order.

## BG3 Notes

This loader was originally created for Baldur’s Gate 3. The popular NativeModLoader works by
replacing the game’s bink2w64.dll, which can be replaced when verifying the game files or during
game updates. Then the mods stop working. This loader instead uses a version.dll proxy. Since BG3
loads this DLL but does not ship its own copy, this avoids the issue.

It can be used alongside NativeModLoader. It automatically detects when NativeModLoader is present
and, in that case, does not load any mods itself. This avoids both loaders hooking \_initterm_e and
calling Init() on the same mods.

## Manual Build

```
git clone https://github.com/Ch4nKyy/Ch4nKyys_Mod_Loader.git
cd Ch4nKyys_Mod_Loader
.\build-release.ps1
```

Requires [CMake](https://cmake.org/) on your PATH.

publish.ps1 requires [7zip](https://www.7-zip.org/) installed to the default directory.

## Automatic Build

GitHub Actions builds the x64 Release DLL on pushes to `main`, `v*` tags,
pull requests, and manual runs. Download `version.dll` from the workflow's
`Ch4nKyys-Mod-Loader-windows-x64` artifact under **Actions > Build DLL**.
The artifact ZIP contains `version.dll` at the root and is retained for 30 days.

Pushing a version tag such as `v1.0.0` builds that tagged commit and publishes a
GitHub release using the same tag, with `version.dll` attached and automatically
generated release notes. Update `VERSION` in `CMakeLists.txt` before tagging a
new version. Rerunning the workflow skips publication if that release already
exists.

### Verifying a download

You can check that your downloaded `version.dll` matches the one built by this
project's automatic build on GitHub. This helps you spot a file that someone
has changed or replaced, even if you downloaded it from another website.

To check your download:

1. Install the [GitHub CLI](https://cli.github.com/)
2. Open the folder containing your downloaded `version.dll` in File Explorer.
   Click the address bar, type `powershell`, and press Enter.
3. If you have not used the GitHub CLI before, enter `gh auth login` and follow
   the instructions to sign in to your GitHub account. Then paste the command
   below and press Enter:

```powershell
gh attestation verify version.dll --repo Ch4nKyy/Ch4nKyys_Mod_Loader --signer-workflow Ch4nKyy/Ch4nKyys_Mod_Loader/.github/workflows/build.yml
```

The command compares your file with GitHub's signed record of this project's
build. A successful check confirms that your file is an exact match for one
produced by the project's automatic GitHub build.
