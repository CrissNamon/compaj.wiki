# Before contributing
Read information for contributors in [CONTRIBUTING.md](https://github.com/CrissNamon/compaj/blob/main/CONTRIBUTING.md)

# Development and release
Before each release all contributors make their features and fixes in separate branches which are created from _dev_ branch. For feature/fix to be added into next release it must be merged into _dev_ branch with PR. Then _dev_ branch is merged into main with new release version.

# Build project on Apple Silicon
On Apple M series chips there can be errors while building JavaFX application. Use [Temurin JDK 20](https://adoptium.net/temurin/releases/?version=20) for aarch64 as project SDK.

