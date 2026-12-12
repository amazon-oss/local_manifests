# LineageOS local manifests for Amazon devices

Dependencies for building LineageOS 14.1 on the MT8127, MT8135 and MT8695-based Amazon Fire tablets and Fire TV devices.

Currently supporting:
- Fire TV Stick 2016 (2nd Gen) - `tank`
- Fire HD 6 / HD 7 2014 (4th Gen) - `ariel`
- Fire HD 8 / HD 10 2015 (5th Gen) - `thempis`
- Fire TV Stick 4K 2018 (1st Gen) - `mantis`

## Usage

### 1. Initialize the LineageOS 14.1 source (optional)

> [!NOTE]
> Skip this step if you already have a LineageOS 14.1 tree synced.

> [!TIP]
> A shallow init (`--depth=1`) is recommended to save disk space and bandwidth, the full git history isn't needed to build.

```bash
mkdir -p cm-14.1 && cd cm-14.1
repo init -u https://github.com/LineageOS/android.git -b cm-14.1 --depth=1
```

### 2. Add these manifests and sync

```bash
git clone https://github.com/amazon-oss/local_manifests.git -b cm-14.1 .repo/local_manifests
repo sync -c --no-clone-bundle --no-tags -j$(nproc --all)
```

Apply the required source patches (synced into `patches/` by this manifest):

```bash
./patches/apply.sh
```

> [!IMPORTANT]
> These patches are required for a working build. Run `./patches/apply.sh` after every fresh `repo sync`.
> Use `./patches/reset.sh` to roll them back to the upstream branch state.

Then pick a device and build, e.g.:

```bash
. build/envsetup.sh
breakfast tank   # or ariel / thempis / mantis
mka bacon
```

> [!NOTE]
> LineageOS 14.1 needs OpenJDK 8 and Python 2 as `python`. On recent distributions, also `export LC_ALL=C` before building.
