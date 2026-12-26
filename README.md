# Lunaris AOSP 16.2 - Realme 6 (RMX2001)

This repository contains a local-manifest template for a future Lunaris AOSP 16.2 build.

## Initialize Lunaris

```bash
mkdir lunaris-rmx2001 && cd lunaris-rmx2001
repo init -u https://github.com/Lunaris-AOSP/android -b 16.2 --git-lfs
mkdir -p .repo/local_manifests
curl -L https://raw.githubusercontent.com/us863747462-coder/lunaris_local_manifests_RMX2001/main/rmx2001.xml -o .repo/local_manifests/rmx2001.xml
repo sync -c -j"$(nproc --all)" --force-sync --no-clone-bundle --no-tags
```

## Build target

```bash
. build/envsetup.sh
lunch lineage_RMX2001-bp4a-user
m bacon
```

The target name and Makefile must match the final device directory. This is a planned build flow, not a verified working configuration.