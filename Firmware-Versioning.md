# FujiNet Firmware Versioning

Version numbers are manually increased by developers in the `include/version.h` file. This doc describes what constitutes a change to the version number and the process for pushing a new release build.

# Semantic Versioning

Rules for version bumps go here

# Initiate a Release Build

Release builds are triggered by pushing a Tag in the form of `vXX.XX.XX` where X contains digits (the version number). Any tag beginning with `v` will trigger a release. The build system uses the Tag description as a display for the end user to show any relevant important changes to the end user. This description should be succinct describing the most important notable changes.

In addition to the description, a change log is created in the release that can be referenced. This change log contains a bulleted list of the commit messages since the last release. It is important for developers to describe commit changes clearly so that end users and other developers can understand what changes have been made. Non descriptive messages such as `Tweaks` should not be used.

The following steps are to be followed when creating a release build:

### Phase 1: The Release

1. Verify all platforms build with `master` branch (check Github Actions)
1. Ensure latest CONFIG binary is pushed into all platforms on master
1. Test that all officially released platforms can boot/use firmware built from `master` branch (as of July 2023: ATARI, APPLE2, ADAM)
1. Create a new branch for the release:  
    ```
    git checkout -b release/v1.n.0 master
    ```
1. Modify `include/version.h` in `master` branch with version and version date/time.  
    ```
    ./debug-version --set_version v1.n.0 > new_version.h
    mv new_version.h include/version.h
    ```
1. Commit the change and open a PR  
    ```
    git commit -a
    git push -u origin $(git symbolic-ref --short HEAD)
    ```
1. After PR is merged then  
    ```
    git checkout master ; git pull
    ```
1. Tag new release:  
    ```
    git tag -a v1.n.0 -m "FujiNet Firmware v1.n.0 May 2026"
    ```
1. Push new tag:  
    ```
    git push origin v1.n.0
    ```

### **Phase 2: The Kickoff**
*We do this immediately so that any code written after this moment is clearly marked as "Work in Progress." This prevents development builds from being misidentified as the stable release in bug reports.*

1. Create a branch for the release: `git checkout -b kickoff/v1.n.1-dev`
1. Bump `include/version.h` to the next patch level with a `-dev` suffix (e.g., `v1.n.1-dev`)  
    ```
    ./debug-version --set_version v1.n.1-dev > new_version.h
    mv new_version.h include/version.h
    ```
1. Commit the change and open a PR and merge it into `master`
1. **NO TAG:** **Do not tag the `-dev` commit.** Tags are strictly for frozen release snapshots; the `-dev` string in the code is the only identifier needed to begin the next cycle.