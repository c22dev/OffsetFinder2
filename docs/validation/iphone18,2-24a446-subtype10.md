# Subtype 10 (A19) validation record: iPhone18,2 / 24A446

Runtime-validated 2026-12-26 on iPhone 17 Pro Max (`iPhone18,2`, A19 Pro,
ANE HWX CPU subtype 10) running iOS 27.0.1, build `24A446`, with the
Terminus profile `iphone18,2-24A446-kaslr`
([Revealer-team/Terminus#19](https://github.com/Revealer-team/Terminus/pull/19)).

## Derivation

- The profile was derived from the exact `iPhone18,2` 27.0.1 (`24A446`)
  kernelcache (`kernelcache.release.v54` from the Apple CDN IPSW).
- Decompressed kernelcache SHA-256:
  `349c4692a6a85df0d396681f28d2d48dc04b95c6d60df0f94d84501e3d0c57e3`,
  byte-identical to the `iPhone18,1`/`24A446` kernelcache, so the
  addresses and ANE geometry match that row.

## Validated carrier set

The set that ran on hardware is the shipped Terminus template set, not
OffsetFinder2's generated `read_s10_template`/`zero_s10_template` pair:

| slot | template | size | SHA-256 |
| --- | --- | --- | --- |
| read | `read_template` | 65536 | `40105d616b233d7cc629b5ab58f213d419ae00c2840d3d5771ce337b08cb1e24` |
| write | `write_max_template` | 81920 | `e42142a4703dc6f575eda8ce3b3044a77a4b35b51b22a731455c3585d188e280` |
| exact | `write_exact6_template` | 81920 | `8c176a4379c7c7ad30558ba5452c3f1f573f7b3bb430ddff48ae14a08cc8b636` |
| zero | `zero_h18_template` | 81920 | `c12e9328a4a7a0c16a402ad9a9706ba77c3a480853ebaab8f4db116c8747b83d` |

Geometry: `hwxCPUSubtype` 10, readSink 237/238, writeSink 93/94,
`readPostObjectLinkOffset` `0x2710`, `exactBindVectorOffset` `0x160`,
zeroMapCount 2, capabilities `0xbff`.

## Runtime evidence (2026-12-26, iPhone18,2 hardware)

- `KRW PROOF PASS`
- `KRW_API PROBE PASS`
- Kernel I/O conformance passed
- Kernel base `0xfffffe0050c14000`, kernel slide `0x49c08000`,
  capabilities `0xbff`
- KREAD restore sequence completed 6/6 with exact restore verified
- Demo SpringBoard RemoteCall overlay worked

## Scope

This validates the subtype-10 carrier set above on `iPhone18,2`/`24A446`
only. It does not validate:

- OffsetFinder2's generated `read_s10_template`/`zero_s10_template`
  carriers (still hardware untested; the generator still defaults
  subtype 10 to that plan at capabilities `0xfef`),
- any other subtype-10 device or build,
- subtypes 4/5/6/9, which still have no runtime-validated carrier.

It is also not a root, persistence, SPTM-bypass, or complete-jailbreak
claim; it validates the kernel read/write primitive on this exact
device/build.
