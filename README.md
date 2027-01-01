# VMmac

**Windows gaming in a virtual machine on your Mac, using the Mac's own GPU.**

Most virtual machines on the Mac are slow at 3D games because Windows can't use
the Mac's GPU directly. VMmac aims to fix that with a simple, gaming-focused app
built on the open-source [UTM](https://github.com/utmapp/UTM) project.

> [!WARNING]
> VMmac is at an early stage and there is no release to download yet. The app
> builds and opens, but Windows and games haven't been tested in it. It still
> looks like UTM and uses UTM's name inside the app.

## How it works

macOS has no public way to hand the GPU over to a virtual machine. Instead, a
driver inside Windows sends the game's graphics commands to the Mac, which
translates them to Metal and runs them on the real GPU:

```text
Game → DirectX 11 → Windows graphics driver → virtual GPU → DXMT → Metal → Mac GPU
```

This graphics system comes from UTM and the projects it builds on. Its Windows
driver is still experimental.

## Status

- [x] Builds from source on Apple silicon
- [x] Opens and runs separately from an installed copy of UTM
- [ ] Windows 11 ARM installs and starts
- [ ] The Windows graphics driver works
- [ ] First test game: Euro Truck Simulator 2
- [ ] Own name, icon and design inside the app
- [ ] Guided Windows setup
- [ ] Per-game settings
- [ ] Signed download for everyone

## Limits

- **DirectX 12 isn't supported.** VMmac uses DXMT, which covers DirectX 11.
- **Games run slower than on a similar Windows PC**, because both the graphics and,
  for most games, the processor code have to be translated.
- **Some games won't run**, including those whose anti-cheat blocks virtual machines.
- **Windows isn't included.** You need your own copy of Windows 11 ARM and a licence.

## Build it yourself

You need a Mac with Apple silicon, Xcode, and a free GitHub account. It has been
built with Xcode 27.3 on macOS 27.3.

1. Install Apple's Metal Toolchain:

   ```bash
   xcodebuild -downloadComponent MetalToolchain
   ```

2. Sign in to GitHub and download `Sysroot-macos-arm64` from
   [UTM's v5.0.9-2 build](https://github.com/utmapp/UTM/actions/runs/44272292460).
   Put the zip in this folder. GitHub deletes this file on 16 February 2027; after
   that, see [Building Dependencies](Documentation/MacDevelopment.md#building-dependencies-advanced).

3. Unpack it:

   ```bash
   unzip -p Sysroot-macos-arm64.zip sysroot.tgz | tar -xz
   ```

4. Build the app:

   ```bash
   ./scripts/build_utm.sh -k macosx -s macOS -a arm64 -o "$PWD/build/UTM"
   ```

5. Package it as `build/UTM.dmg`:

   ```bash
   ./scripts/package_mac.sh unsigned "$PWD/build/UTM.xcarchive" "$PWD/build"
   ```

If `xcodebuild` says it requires Xcode, run
`export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer` first.

## Credits and licence

VMmac is based on [UTM](https://github.com/utmapp/UTM) v5.0.9-2 and is not
affiliated with or endorsed by the UTM project. Thanks to the developers of UTM,
[QEMU](https://www.qemu.org), [DXMT](https://github.com/3Shain/dxmt) and
[virglrenderer](https://gitlab.freedesktop.org/virgl/virglrenderer).

UTM's code is under the [Apache 2.0 licence](LICENSE). The app also uses GPL and
LGPL components, which have their own terms.

- [UPSTREAM.md](UPSTREAM.md): what was copied, what changed, and the rules for
  distributing it
- [UTM's original README](Documentation/UTM-README.md): full component credits

Windows and DirectX are trademarks of Microsoft. Mac, macOS and Metal are
trademarks of Apple.
