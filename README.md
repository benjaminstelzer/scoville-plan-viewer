# Scoville Plan Viewer

Which Step did you finish last week? Why did you decide against the other
approach? Scoville Plan Viewer lets you look that up across your local
projects without opening each repository and searching through the files.

## How it works

Add a project folder that contains `PROJECT_INDEX.md`, `docs/plans` and
`docs/decisions`. Select a Plan to see where you left off and which Steps
are still open. You can read the current Decisions and the ones they replaced.
While the Viewer is active, it refreshes the records automatically.

## What it enforces

The Viewer only reads your projects. Removing one from the list leaves
the project and all its files where they are. The Viewer can't edit a Plan
or start an agent.

## How it was developed

I worked on the Viewer and the Plan Skill together. I now keep them in
separate repositories so that a change to the Skill doesn't mean another
installer for you. Scoville measures chili heat. The Viewer makes the resulting
paperwork a little easier to digest.

## Compatibility

The Viewer reads Scoville Plan records with `format_version: 1`, including
progress on individual Steps. Builds are available for Windows x64, Linux x64 and Macs
with Apple Silicon or Intel processors.

## Install

Choose a download from the [latest release](https://github.com/benjaminstelzer/scoville-plan-viewer/releases/latest).

| Platform | Downloads |
| --- | --- |
| Windows x64 | Portable EXE, MSI or setup EXE |
| Linux x64 | Portable binary, AppImage, DEB or RPM |
| macOS | Zipped app or DMG for Apple Silicon or Intel |

Check your download against `SHA256SUMS.txt`. If you're updating the
Viewer, keep your existing `scoville-plan-viewer.xml`. That's your list
of projects.

## Configuration

A portable copy saves the XML file next to the executable or the macOS
app bundle. For an AppImage, look next to the AppImage file itself.
If you install the Viewer in a read-only system folder, it saves the
list in your user configuration directory instead.

## Limitations

The downloads are unsigned and the macOS apps aren't notarized.
A successful build alone doesn't tell you how the application behaves
on each operating system.

## How to use

Open the Viewer and add a project folder. Choose a Plan to see the
current Step, then open a Decision to read why the team chose that approach.

## Related projects

- [Scoville Plan Skill](https://github.com/benjaminstelzer/scoville-plan)
- [Scoville Suite](https://github.com/benjaminstelzer/scoville-suite)
- [Scoville Suite for Codex Mainloop](https://github.com/benjaminstelzer/scoville-suite-for-codex-mainloop)

## Developer links

The [build and release guide](development/README.md) explains how to check
the frontend locally and build the native applications with GitHub Actions.

## License

MIT. See [LICENSE](LICENSE).
