<p align="center">
  <img src="resources/overlay_photo.png" alt="Terminus logo" width="128">
</p>

<h1 align="center">
  <a href="https://github.com/Revealer-team/Terminus">Terminus</a>
</h1>

Terminus is an Apple Neural Engine kernel read/write primitive for iOS 27.0
through 27.2.1. It uses exact device/build profiles to recover KASLR, prepare
the required ANE models and expose serialized kernel buffer I/O. Tested
device/build pairs are listed under [Device support](#device-support). iOS
26.x and iOS 18.x are not susceptible to this bug.

The repository also includes a demo that uses Terminus for RemoteCall access
to SpringBoard.

## ANE parser bug

HWX models describe inputs and outputs as numbered planes. As of iOS 27.2.1,
the parser trusted the plane ID supplied by each `PlanarMap` through property
`0x581`, although only values `0` through `3` were valid. The parser then used
that ID as an index into temporary stack and heap tables, allowing a larger ID
to read or overwrite 32-bit values outside those tables.

Terminus arranges otherwise valid HWX graphs so those misplaced writes become
useful zero and unsigned-max kernel stores. Combined with a normal kernel
copyout path, this provides the read/write primitive described below.

Apple fixed the issue in iOS 27.3 beta 1 (`24C5037i`) by rejecting plane IDs
above `3` before they reach the vulnerable code.

## Kernel I/O primitive

Terminus redirects a `host_statistics64` cache for kernel reads and composes
kernel writes. It restores the affected cache state before returning to the
caller. H12 targets can keep an acknowledged bulk session open for repeated
operations. The public API is in [krw.h](sources/krw/krw.h).

On iPad mini (A17 Pro, `iPad16,1`) and iPhone SE (2nd generation,
`iPhone12,8`) with build `24B156`, `krw_init` uses ANE to set up one Unix
socket whose receive queue is managed by the kernel. Later `krw_kreadbuf` and
`krw_kwritebuf` calls use that socket without loading an ANE model. Each call
accesses at most eight bytes within one 16 KiB page; writes are verified and
restored on failure. One public write is limited to 1 MiB, and the caller must
supply a mapped kernel address.

For these targets, build with `ARCHS=arm64e`. `RUN TESTS` or `--auto` checks a
kernel read, an eight-byte write-and-restore, 128 additional reads after ANE
stops, and `krw_deinit`. Deinitialization restores the socket queue, releases
both file descriptors and unlocks the app page. Five earlier physical-device
runs passed 50,000 reads and 2,500 write-and-restore cycles; this is a
correctness check, not a long-term reliability claim.

### Stable socket carrier

During `krw_init`, ANE locates the app's socket and the kernel address mapping
the same physical memory as one locked 16 KiB app page. The app places a
synthetic `mbuf` header on that page, and one ANE write points the kernel-owned
receive-queue tail at it. After ANE stops, each chunk updates the header's data
address to the requested mapped kernel address: `recv(MSG_PEEK)` copies up to
eight bytes from it and `send` copies up to eight bytes to it.
`krw_deinit` restores the queue, closes the sockets, and unlocks and unmaps the
page.

## Demo

After a successful `RUN TESTS`, the main Terminus app exposes a `Launch demo`
button. It uses SpringBoard RemoteCall to install the bundled
`overlay_photo.png` (pre-scaled from `photo_2026-12-24_15-06-38 copy.png`) as a
DVD-style bouncing overlay across SpringBoard.

The standalone `Demo` app provides the same SpringBoard RemoteCall
demonstration. Both overlays exist only in SpringBoard's current-boot window
hierarchy and disappear after a reboot. The standalone demo also leaves a
`Documents/bulk_session.open` marker while its bulk session is open; reboot
before retrying if that marker survives a run.

## KASLR slide recovery

Terminus recovers the slide from freed kernel-stack pages. A truncated LZFSE
`bvxn` stream makes a sandboxed compressed-file read return pages the
decompressor did not initialize. The resolver grooms freed kernel stacks,
recognizes frame chains, and votes their saved return addresses against the
exact kernelcache. It publishes a slide only when the leading vote has at
least 12 distinct return addresses and twice the runner-up's support.

On a cold run, Terminus uses the vendored `libgrabkernel2` path to download the
current machine/build kernelcache from Apple's firmware CDN and caches it in
the app's Caches directory. A bundled `kernelcache.<profile>` or `kernelcache`
resource can be used for offline runs. The resolver checks the kernel UUID (or
`kern.version` when UUID access is restricted) and verifies the static kernel
base against the exact target profile.

The LZFSE disclosure is fixed in iOS 27.3. Supported builds remain vulnerable;
on a fixed build, the resolver fails closed after the trigger stops returning
pages.

## Device support

Support is tied to an exact device and OS build, not to an iOS version alone.
Terminus has been tested on these device/build pairs:

| Device | iOS version | Build |
| --- | --- | --- |
| iPad mini (A17 Pro, `iPad16,1`) | 27.2.1 | `24B156` |
| iPhone 11 (`iPhone12,1`) | 27.2.1 | `24B156` |
| iPhone 11 Pro (`iPhone12,3`) | 27.2.1 | `24B156` |
| **iPhone 12 mini** (`iPhone13,1`) | 27.0 | `24A437` |
| iPhone SE (2nd generation, `iPhone12,8`) | 27.0.1 | `24A446` |
| iPhone SE (2nd generation, `iPhone12,8`) | 27.2.1 | `24B156` |
| iPhone 18 Pro (`iPhone19,2`) | 27.0.1 | `24A446` |
| iPhone Duo (`iPhone19,4`) | 27.1 | `24A94425` |

Each profile records the exact kernel addresses, scratch and copyout layout,
ANE subtype and plane geometry, and required carriers. Details can differ
between devices on the same release and between builds for the same device;
some targets load precompiled carriers directly while others require a
compiler-created clone. Unknown combinations fail before ANE initialization.
Derivation records and model-building helpers are in
[device_profiles](device_profiles/) and [tools](tools/).

Runtime validation includes:

- `iPhone19,2` / `24A446`: `arm64e.x1` layout, H18 carrier planes, scratch
  window, kernel I/O proof and acknowledged bulk session verified on iPhone 18
  Pro.
- `iPhone13,1` / `24A437`: H13 carriers, compiler-clone transport and kernel
  I/O conformance passed on iPhone 12 mini with kernel base
  `0xfffffff04d470000`, slide `0x46464000`, and capabilities `0xbff`.

### iPhone 12 mini (`iPhone13,1`, `24A437`)

The profile is derived from the exact 24A437 fileset kernelcache and includes:

- exact kernel text/data, scratch, HostStatistics cache and bulk-session
  addresses;
- HWX CPU subtype `4` for the `AppleH11ANEInterface` H13 ANE configuration;
- H13 sink planes (`237/238` reads, `251/252` read context, `93/94` max write,
  `105/106` zero, `163/164` exact-write caller procedure);
- bundled `read_h13_template.hwx` and two-map zero-redirect
  `zero_h13_template.hwx` carrier;
- the compiler-clone transport route using the `h13` ANE architecture.

The derivation record is in
[device_profiles/iphone13,1-24a437.json](device_profiles/iphone13,1-24a437.json).

## Credits

- [0xjohnny](https://x.com/0xjohnny) for developing the ANE kernel exploit.
- [@ecc521](https://x.com/ecc521) for the freed-page KASLR slide resolver.
- [forcequit](https://x.com/forcequitOS) for the RemoteCall work.
- [htrowii](https://x.com/htrowii) for ANE research that helped exploit the
  bug.
- [weezerOSINT](https://x.com/weezerOSINT) for facilitating the team effort
  and creating [Zword](https://github.com/sai2fast/zword), used for high-speed
  reverse engineering.

### Additional credits

- [libgrabkernel2](https://github.com/alfiecg24/libgrabkernel2) by
  [Alfie CG](https://github.com/alfiecg24) for exact-build kernelcache
  downloading.
- [XPF](https://github.com/opa334/XPF) by opa334.
- [darksword-kexploit-fun](https://github.com/wh1te4ever/darksword-kexploit-fun)
  by wh1te4ever.
- [Dopamine](https://github.com/opa334/Dopamine) by opa334.
- [libkrw](https://github.com/Siguza/libkrw) by Siguza.

## License

Terminus is licensed under the GNU General Public License 3.0, with exceptions to [Dopamine](https://github.com/opa334/Dopamine) and any **open-source, MIT licensed** forks derived from Dopamine.
