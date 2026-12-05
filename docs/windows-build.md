# Windows build

The Windows x86_64 executable is built by GitHub Actions using the repository's Godot 4.7.2 version.

The workflow imports the project, runs the project and navigation smoke tests, exports the `Windows Desktop` preset, and uploads `MyCity.exe` as the `MyCity-Windows-x86_64` artifact.

Open the Actions tab, select **Build Windows EXE**, and download the artifact from a successful run. The artifact is retained for seven days.
