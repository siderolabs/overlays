## [overlays 1.15.0](https://github.com/siderolabs/overlays/releases/tag/v1.15.0) (2026-12-23)

Welcome to the v1.15.0 release of overlays!



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### Linux 7.3

Update all SBC repos to include Linux 7.3, and update all other dependencies including U-Boot to the latest version.


### New Boards

The following boards are now supported:

* Pine64 SOQuartz (RK3566) on a Raspberry Pi CM4 carrier board: `soquartz-cm4` (sbc-rockchip)
* Radxa ROCK Pi E (RK3328): `rockpi-e` (sbc-rockchip)
* Outsight ALB2 (iWave iWG27M i.MX8QM SoM): `outsight-alb2` (new sbc-freescale repository)


### Pine64 Rock64

The serial console kernel argument has been fixed to `console=ttyS2,1500000n8`
(previously it was `ttyS2,115200n8` without the `console=` prefix, so it had no effect).


### Contributors

* Andrey Smirnov
* Maja Bojarska
* Mateusz Urbanek

### Changes
<details><summary>13 commits</summary>
<p>

* [`3ee4c85`](https://github.com/siderolabs/overlays/commit/3ee4c855651cf9be18212fe799db3efa76dacad6) feat: update rpi to 0.3.1
* [`99c08f4`](https://github.com/siderolabs/overlays/commit/99c08f45b7913586b57ea638e78cd71d6ddc682f) release(v1.15.0-rc.0): prepare release
* [`ecd8bbf`](https://github.com/siderolabs/overlays/commit/ecd8bbf1d426ed218affa7b49b2128f04ad85934) feat: add new Rockchip and Freescale SBCs
* [`1090377`](https://github.com/siderolabs/overlays/commit/1090377e49b4f38f77c1caa27fcfdaafa1118d2c) release(v1.15.0-beta.1): prepare release
* [`b9835c9`](https://github.com/siderolabs/overlays/commit/b9835c922c95ac174a89b03de0a28f991423ad62) release(v1.15.0-beta.0): prepare release
* [`e420129`](https://github.com/siderolabs/overlays/commit/e4201298ed3ecf2e4b47376b37470353ed37c279) feat: update all SBC overlays
* [`03f9497`](https://github.com/siderolabs/overlays/commit/03f94976f86d2a3f9a255bbc5ffc79e50c40225a) release(v1.15.0-alpha.2): prepare release
* [`2029fde`](https://github.com/siderolabs/overlays/commit/2029fde0bc705c2f64743579bf5d0701f4cfdd38) release(v1.15.0-alpha.1): prepare release
* [`45e766a`](https://github.com/siderolabs/overlays/commit/45e766a37993b2c32c45c5e39a31601016300f37) chore: run rekres
* [`a9e5b1d`](https://github.com/siderolabs/overlays/commit/a9e5b1db8826657057a2d342a2aba352c678c7dd) feat: update SBC RaspberryPi to v0.2.2
* [`1479a39`](https://github.com/siderolabs/overlays/commit/1479a39dabb937053deece158209445d192a2f0c) chore: rekres
* [`4f5d145`](https://github.com/siderolabs/overlays/commit/4f5d145e007c17e9d809e306f55eef7451de49c5) chore: update bldr to 0.6.3
* [`fc7cbd2`](https://github.com/siderolabs/overlays/commit/fc7cbd2a7a944bc302d24fe72f90db5c96fd68d9) release(v1.15.0-alpha.0): prepare release
</p>
</details>

### Changes since v1.15.0-rc.0
<details><summary>1 commit</summary>
<p>

* [`3ee4c85`](https://github.com/siderolabs/overlays/commit/3ee4c855651cf9be18212fe799db3efa76dacad6) feat: update rpi to 0.3.1
</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.14.0](https://github.com/siderolabs/overlays/releases/tag/v1.14.0)

## [overlays 1.15.0-rc.0](https://github.com/siderolabs/overlays/releases/tag/v1.15.0-rc.0) (2026-12-09)

Welcome to the v1.15.0-rc.0 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### Linux 7.3

Update all SBC repos to include Linux 7.3, and update all other dependencies including U-Boot to the latest version.


### New Boards

The following boards are now supported:

* Pine64 SOQuartz (RK3566) on a Raspberry Pi CM4 carrier board: `soquartz-cm4` (sbc-rockchip)
* Radxa ROCK Pi E (RK3328): `rockpi-e` (sbc-rockchip)
* Outsight ALB2 (iWave iWG27M i.MX8QM SoM): `outsight-alb2` (new sbc-freescale repository)


### Pine64 Rock64

The serial console kernel argument has been fixed to `console=ttyS2,1500000n8`
(previously it was `ttyS2,115200n8` without the `console=` prefix, so it had no effect).


### Contributors

* Andrey Smirnov
* Maja Bojarska
* Mateusz Urbanek

### Changes
<details><summary>11 commits</summary>
<p>

* [`ecd8bbf`](https://github.com/siderolabs/overlays/commit/ecd8bbf1d426ed218affa7b49b2128f04ad85934) feat: add new Rockchip and Freescale SBCs
* [`1090377`](https://github.com/siderolabs/overlays/commit/1090377e49b4f38f77c1caa27fcfdaafa1118d2c) release(v1.15.0-beta.1): prepare release
* [`b9835c9`](https://github.com/siderolabs/overlays/commit/b9835c922c95ac174a89b03de0a28f991423ad62) release(v1.15.0-beta.0): prepare release
* [`e420129`](https://github.com/siderolabs/overlays/commit/e4201298ed3ecf2e4b47376b37470353ed37c279) feat: update all SBC overlays
* [`03f9497`](https://github.com/siderolabs/overlays/commit/03f94976f86d2a3f9a255bbc5ffc79e50c40225a) release(v1.15.0-alpha.2): prepare release
* [`2029fde`](https://github.com/siderolabs/overlays/commit/2029fde0bc705c2f64743579bf5d0701f4cfdd38) release(v1.15.0-alpha.1): prepare release
* [`45e766a`](https://github.com/siderolabs/overlays/commit/45e766a37993b2c32c45c5e39a31601016300f37) chore: run rekres
* [`a9e5b1d`](https://github.com/siderolabs/overlays/commit/a9e5b1db8826657057a2d342a2aba352c678c7dd) feat: update SBC RaspberryPi to v0.2.2
* [`1479a39`](https://github.com/siderolabs/overlays/commit/1479a39dabb937053deece158209445d192a2f0c) chore: rekres
* [`4f5d145`](https://github.com/siderolabs/overlays/commit/4f5d145e007c17e9d809e306f55eef7451de49c5) chore: update bldr to 0.6.3
* [`fc7cbd2`](https://github.com/siderolabs/overlays/commit/fc7cbd2a7a944bc302d24fe72f90db5c96fd68d9) release(v1.15.0-alpha.0): prepare release
</p>
</details>

### Changes since v1.15.0-beta.1
<details><summary>1 commit</summary>
<p>

* [`ecd8bbf`](https://github.com/siderolabs/overlays/commit/ecd8bbf1d426ed218affa7b49b2128f04ad85934) feat: add new Rockchip and Freescale SBCs
</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.14.0](https://github.com/siderolabs/overlays/releases/tag/v1.14.0)

## [overlays 1.15.0-beta.1](https://github.com/siderolabs/overlays/releases/tag/v1.15.0-beta.1) (2026-11-26)

Welcome to the v1.15.0-beta.1 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### Linux 7.3

Update all SBC repos to include Linux 7.3, and update all other dependencies including U-Boot to the latest version.


### Contributors

* Andrey Smirnov
* Maja Bojarska
* Mateusz Urbanek

### Changes
<details><summary>9 commits</summary>
<p>

* [`b9835c9`](https://github.com/siderolabs/overlays/commit/b9835c922c95ac174a89b03de0a28f991423ad62) release(v1.15.0-beta.0): prepare release
* [`e420129`](https://github.com/siderolabs/overlays/commit/e4201298ed3ecf2e4b47376b37470353ed37c279) feat: update all SBC overlays
* [`03f9497`](https://github.com/siderolabs/overlays/commit/03f94976f86d2a3f9a255bbc5ffc79e50c40225a) release(v1.15.0-alpha.2): prepare release
* [`2029fde`](https://github.com/siderolabs/overlays/commit/2029fde0bc705c2f64743579bf5d0701f4cfdd38) release(v1.15.0-alpha.1): prepare release
* [`45e766a`](https://github.com/siderolabs/overlays/commit/45e766a37993b2c32c45c5e39a31601016300f37) chore: run rekres
* [`a9e5b1d`](https://github.com/siderolabs/overlays/commit/a9e5b1db8826657057a2d342a2aba352c678c7dd) feat: update SBC RaspberryPi to v0.2.2
* [`1479a39`](https://github.com/siderolabs/overlays/commit/1479a39dabb937053deece158209445d192a2f0c) chore: rekres
* [`4f5d145`](https://github.com/siderolabs/overlays/commit/4f5d145e007c17e9d809e306f55eef7451de49c5) chore: update bldr to 0.6.3
* [`fc7cbd2`](https://github.com/siderolabs/overlays/commit/fc7cbd2a7a944bc302d24fe72f90db5c96fd68d9) release(v1.15.0-alpha.0): prepare release
</p>
</details>

### Changes since v1.15.0-beta.0
<details><summary>0 commit</summary>
<p>

</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.14.0](https://github.com/siderolabs/overlays/releases/tag/v1.14.0)

## [overlays 1.15.0-beta.0](https://github.com/siderolabs/overlays/releases/tag/v1.15.0-beta.0) (2026-11-10)

Welcome to the v1.15.0-beta.0 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### Linux 7.3

Update all SBC repos to include Linux 7.3, and update all other dependencies including U-Boot to the latest version.


### Contributors

* Andrey Smirnov
* Maja Bojarska
* Mateusz Urbanek

### Changes
<details><summary>8 commits</summary>
<p>

* [`e420129`](https://github.com/siderolabs/overlays/commit/e4201298ed3ecf2e4b47376b37470353ed37c279) feat: update all SBC overlays
* [`03f9497`](https://github.com/siderolabs/overlays/commit/03f94976f86d2a3f9a255bbc5ffc79e50c40225a) release(v1.15.0-alpha.2): prepare release
* [`2029fde`](https://github.com/siderolabs/overlays/commit/2029fde0bc705c2f64743579bf5d0701f4cfdd38) release(v1.15.0-alpha.1): prepare release
* [`45e766a`](https://github.com/siderolabs/overlays/commit/45e766a37993b2c32c45c5e39a31601016300f37) chore: run rekres
* [`a9e5b1d`](https://github.com/siderolabs/overlays/commit/a9e5b1db8826657057a2d342a2aba352c678c7dd) feat: update SBC RaspberryPi to v0.2.2
* [`1479a39`](https://github.com/siderolabs/overlays/commit/1479a39dabb937053deece158209445d192a2f0c) chore: rekres
* [`4f5d145`](https://github.com/siderolabs/overlays/commit/4f5d145e007c17e9d809e306f55eef7451de49c5) chore: update bldr to 0.6.3
* [`fc7cbd2`](https://github.com/siderolabs/overlays/commit/fc7cbd2a7a944bc302d24fe72f90db5c96fd68d9) release(v1.15.0-alpha.0): prepare release
</p>
</details>

### Changes since v1.15.0-alpha.2
<details><summary>1 commit</summary>
<p>

* [`e420129`](https://github.com/siderolabs/overlays/commit/e4201298ed3ecf2e4b47376b37470353ed37c279) feat: update all SBC overlays
</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.14.0](https://github.com/siderolabs/overlays/releases/tag/v1.14.0)

## [overlays 1.15.0-alpha.2](https://github.com/siderolabs/overlays/releases/tag/v1.15.0-alpha.2) (2026-10-27)

Welcome to the v1.15.0-alpha.2 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### Contributors

* Maja Bojarska
* Mateusz Urbanek
* Andrey Smirnov

### Changes
<details><summary>6 commits</summary>
<p>

* [`2029fde`](https://github.com/siderolabs/overlays/commit/2029fde0bc705c2f64743579bf5d0701f4cfdd38) release(v1.15.0-alpha.1): prepare release
* [`45e766a`](https://github.com/siderolabs/overlays/commit/45e766a37993b2c32c45c5e39a31601016300f37) chore: run rekres
* [`a9e5b1d`](https://github.com/siderolabs/overlays/commit/a9e5b1db8826657057a2d342a2aba352c678c7dd) feat: update SBC RaspberryPi to v0.2.2
* [`1479a39`](https://github.com/siderolabs/overlays/commit/1479a39dabb937053deece158209445d192a2f0c) chore: rekres
* [`4f5d145`](https://github.com/siderolabs/overlays/commit/4f5d145e007c17e9d809e306f55eef7451de49c5) chore: update bldr to 0.6.3
* [`fc7cbd2`](https://github.com/siderolabs/overlays/commit/fc7cbd2a7a944bc302d24fe72f90db5c96fd68d9) release(v1.15.0-alpha.0): prepare release
</p>
</details>

### Changes since v1.15.0-alpha.1
<details><summary>0 commit</summary>
<p>

</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.14.0](https://github.com/siderolabs/overlays/releases/tag/v1.14.0)

## [overlays 1.15.0-alpha.1](https://github.com/siderolabs/overlays/releases/tag/v1.15.0-alpha.1) (2026-10-12)

Welcome to the v1.15.0-alpha.1 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### Contributors

* Maja Bojarska
* Andrey Smirnov
* Mateusz Urbanek

### Changes
<details><summary>5 commits</summary>
<p>

* [`45e766a`](https://github.com/siderolabs/overlays/commit/45e766a37993b2c32c45c5e39a31601016300f37) chore: run rekres
* [`a9e5b1d`](https://github.com/siderolabs/overlays/commit/a9e5b1db8826657057a2d342a2aba352c678c7dd) feat: update SBC RaspberryPi to v0.2.2
* [`1479a39`](https://github.com/siderolabs/overlays/commit/1479a39dabb937053deece158209445d192a2f0c) chore: rekres
* [`4f5d145`](https://github.com/siderolabs/overlays/commit/4f5d145e007c17e9d809e306f55eef7451de49c5) chore: update bldr to 0.6.3
* [`fc7cbd2`](https://github.com/siderolabs/overlays/commit/fc7cbd2a7a944bc302d24fe72f90db5c96fd68d9) release(v1.15.0-alpha.0): prepare release
</p>
</details>

### Changes since v1.15.0-alpha.0
<details><summary>4 commits</summary>
<p>

* [`45e766a`](https://github.com/siderolabs/overlays/commit/45e766a37993b2c32c45c5e39a31601016300f37) chore: run rekres
* [`a9e5b1d`](https://github.com/siderolabs/overlays/commit/a9e5b1db8826657057a2d342a2aba352c678c7dd) feat: update SBC RaspberryPi to v0.2.2
* [`1479a39`](https://github.com/siderolabs/overlays/commit/1479a39dabb937053deece158209445d192a2f0c) chore: rekres
* [`4f5d145`](https://github.com/siderolabs/overlays/commit/4f5d145e007c17e9d809e306f55eef7451de49c5) chore: update bldr to 0.6.3
</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.14.0](https://github.com/siderolabs/overlays/releases/tag/v1.14.0)

## [overlays 1.15.0-alpha.0](https://github.com/siderolabs/overlays/releases/tag/v1.15.0-alpha.0) (2026-09-07)

Welcome to the v1.15.0-alpha.0 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### Contributors


### Changes
<details><summary>0 commit</summary>
<p>

</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.14.0](https://github.com/siderolabs/overlays/releases/tag/v1.14.0)

## [overlays 1.14.0-beta.1](https://github.com/siderolabs/overlays/releases/tag/v1.14.0-beta.1) (2026-07-31)

Welcome to the v1.14.0-beta.1 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### Contributors

* Andrey Smirnov
* Maja Bojarska
* Mateusz Urbanek

### Changes
<details><summary>6 commits</summary>
<p>

* [`3c0f15b`](https://github.com/siderolabs/overlays/commit/3c0f15b06fb821c98bb1a2ae22a560edc9a36042) release(v1.14.0-beta.0): prepare release
* [`3e0ce53`](https://github.com/siderolabs/overlays/commit/3e0ce5319bd156de1b8f04576be8ff714b92f45f) chore: rekres
* [`5802fa3`](https://github.com/siderolabs/overlays/commit/5802fa3e3de6691ef3c979feb0f2f201decaaf97) release(v1.14.0-alpha.2): prepare release
* [`fcc20d3`](https://github.com/siderolabs/overlays/commit/fcc20d3a17ad76f726a1200c080a395d8cec8c52) fix: image-signer depends on _out dir
* [`8348e2f`](https://github.com/siderolabs/overlays/commit/8348e2fcde307d0614bf7fc0d8b8c13affa7653d) release(v1.14.0-alpha.1): prepare release
* [`ee045df`](https://github.com/siderolabs/overlays/commit/ee045dfbda76b5243eb1ed2f7d623293800f4359) release(v1.14.0-alpha.0): prepare release
</p>
</details>

### Changes since v1.14.0-beta.0
<details><summary>0 commit</summary>
<p>

</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.13.0](https://github.com/siderolabs/overlays/releases/tag/v1.13.0)

## [overlays 1.14.0-beta.0](https://github.com/siderolabs/overlays/releases/tag/v1.14.0-beta.0) (2026-07-23)

Welcome to the v1.14.0-beta.0 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### Contributors

* Andrey Smirnov
* Maja Bojarska
* Mateusz Urbanek

### Changes
<details><summary>5 commits</summary>
<p>

* [`3e0ce53`](https://github.com/siderolabs/overlays/commit/3e0ce5319bd156de1b8f04576be8ff714b92f45f) chore: rekres
* [`5802fa3`](https://github.com/siderolabs/overlays/commit/5802fa3e3de6691ef3c979feb0f2f201decaaf97) release(v1.14.0-alpha.2): prepare release
* [`fcc20d3`](https://github.com/siderolabs/overlays/commit/fcc20d3a17ad76f726a1200c080a395d8cec8c52) fix: image-signer depends on _out dir
* [`8348e2f`](https://github.com/siderolabs/overlays/commit/8348e2fcde307d0614bf7fc0d8b8c13affa7653d) release(v1.14.0-alpha.1): prepare release
* [`ee045df`](https://github.com/siderolabs/overlays/commit/ee045dfbda76b5243eb1ed2f7d623293800f4359) release(v1.14.0-alpha.0): prepare release
</p>
</details>

### Changes since v1.14.0-alpha.2
<details><summary>1 commit</summary>
<p>

* [`3e0ce53`](https://github.com/siderolabs/overlays/commit/3e0ce5319bd156de1b8f04576be8ff714b92f45f) chore: rekres
</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.13.0](https://github.com/siderolabs/overlays/releases/tag/v1.13.0)

## [overlays 1.14.0-alpha.2](https://github.com/siderolabs/overlays/releases/tag/v1.14.0-alpha.2) (2026-06-26)

Welcome to the v1.14.0-alpha.2 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### Contributors

* Andrey Smirnov
* Maja Bojarska
* Mateusz Urbanek

### Changes
<details><summary>3 commits</summary>
<p>

* [`fcc20d3`](https://github.com/siderolabs/overlays/commit/fcc20d3a17ad76f726a1200c080a395d8cec8c52) fix: image-signer depends on _out dir
* [`8348e2f`](https://github.com/siderolabs/overlays/commit/8348e2fcde307d0614bf7fc0d8b8c13affa7653d) release(v1.14.0-alpha.1): prepare release
* [`ee045df`](https://github.com/siderolabs/overlays/commit/ee045dfbda76b5243eb1ed2f7d623293800f4359) release(v1.14.0-alpha.0): prepare release
</p>
</details>

### Changes since v1.14.0-alpha.1
<details><summary>1 commit</summary>
<p>

* [`fcc20d3`](https://github.com/siderolabs/overlays/commit/fcc20d3a17ad76f726a1200c080a395d8cec8c52) fix: image-signer depends on _out dir
</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.13.0](https://github.com/siderolabs/overlays/releases/tag/v1.13.0)

## [overlays 1.14.0-alpha.1](https://github.com/siderolabs/overlays/releases/tag/v1.14.0-alpha.1) (2026-05-28)

Welcome to the v1.14.0-alpha.1 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### Contributors

* Mateusz Urbanek

### Changes
<details><summary>1 commit</summary>
<p>

* [`ee045df`](https://github.com/siderolabs/overlays/commit/ee045dfbda76b5243eb1ed2f7d623293800f4359) release(v1.14.0-alpha.0): prepare release
</p>
</details>

### Changes since v1.14.0-alpha.0
<details><summary>0 commit</summary>
<p>

</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.13.0](https://github.com/siderolabs/overlays/releases/tag/v1.13.0)

## [overlays 1.14.0-alpha.0](https://github.com/siderolabs/overlays/releases/tag/v1.14.0-alpha.0) (2026-04-29)

Welcome to the v1.14.0-alpha.0 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### Contributors


### Changes
<details><summary>0 commit</summary>
<p>

</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.13.0](https://github.com/siderolabs/overlays/releases/tag/v1.13.0)

## [overlays 1.13.0-alpha.2](https://github.com/siderolabs/overlays/releases/tag/v1.13.0-alpha.2) (2026-02-24)

Welcome to the v1.13.0-alpha.2 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### Raspberry Pi 5 Support

Added support for Raspberry Pi5 support (via sbc-raspberrypi:v0.1.8).


### Contributors

* Noel Georgi
* Andrey Smirnov
* Mateusz Urbanek

### Changes
<details><summary>8 commits</summary>
<p>

* [`675ef6e`](https://github.com/siderolabs/overlays/commit/675ef6eb64998727f70ee7267db180e2f3810109) feat: bump overlays
* [`3d66698`](https://github.com/siderolabs/overlays/commit/3d666988a0f5a12408edffbae41f00f35132ba32) fix: typo with rpi_5 profile name
* [`0f4366d`](https://github.com/siderolabs/overlays/commit/0f4366ddaf622044215efddcb4e79e76d6155c85) release(v1.13.0-alpha.1): prepare release
* [`8503702`](https://github.com/siderolabs/overlays/commit/8503702ec2294b710fa6cfc243a91404707b61b3) chore: update image signer
* [`5711094`](https://github.com/siderolabs/overlays/commit/5711094b9926e79dd6b0b666f104f00ddfa58c60) feat: add new rockchip SBC's
* [`d35c7a2`](https://github.com/siderolabs/overlays/commit/d35c7a2b05fad87c620bb2bdf5e8379c85f6db6e) feat: add Raspberry Pi 5 support
* [`7d06e10`](https://github.com/siderolabs/overlays/commit/7d06e10be7bba6784dabf2cdc65d942acb0f5f50) release(v1.13.0-alpha.0): prepare release
* [`44086a7`](https://github.com/siderolabs/overlays/commit/44086a7b25faf1eb72835bbc5cff9da9cfc725d6) chore: update sbc-raspberrypi overlay
</p>
</details>

### Changes since v1.13.0-alpha.1
<details><summary>2 commits</summary>
<p>

* [`675ef6e`](https://github.com/siderolabs/overlays/commit/675ef6eb64998727f70ee7267db180e2f3810109) feat: bump overlays
* [`3d66698`](https://github.com/siderolabs/overlays/commit/3d666988a0f5a12408edffbae41f00f35132ba32) fix: typo with rpi_5 profile name
</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.12.0](https://github.com/siderolabs/overlays/releases/tag/v1.12.0)

## [overlays 1.13.0-alpha.1](https://github.com/siderolabs/overlays/releases/tag/v1.13.0-alpha.1) (2026-02-03)

Welcome to the v1.13.0-alpha.1 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### Raspberry Pi 5 Support

Added support for Raspberry Pi5 support (via sbc-raspberrypi:v0.1.8).


### Contributors

* Andrey Smirnov
* Noel Georgi
* Mateusz Urbanek

### Changes
<details><summary>5 commits</summary>
<p>

* [`8503702`](https://github.com/siderolabs/overlays/commit/8503702ec2294b710fa6cfc243a91404707b61b3) chore: update image signer
* [`5711094`](https://github.com/siderolabs/overlays/commit/5711094b9926e79dd6b0b666f104f00ddfa58c60) feat: add new rockchip SBC's
* [`d35c7a2`](https://github.com/siderolabs/overlays/commit/d35c7a2b05fad87c620bb2bdf5e8379c85f6db6e) feat: add Raspberry Pi 5 support
* [`7d06e10`](https://github.com/siderolabs/overlays/commit/7d06e10be7bba6784dabf2cdc65d942acb0f5f50) release(v1.13.0-alpha.0): prepare release
* [`44086a7`](https://github.com/siderolabs/overlays/commit/44086a7b25faf1eb72835bbc5cff9da9cfc725d6) chore: update sbc-raspberrypi overlay
</p>
</details>

### Changes since v1.13.0-alpha.0
<details><summary>3 commits</summary>
<p>

* [`8503702`](https://github.com/siderolabs/overlays/commit/8503702ec2294b710fa6cfc243a91404707b61b3) chore: update image signer
* [`5711094`](https://github.com/siderolabs/overlays/commit/5711094b9926e79dd6b0b666f104f00ddfa58c60) feat: add new rockchip SBC's
* [`d35c7a2`](https://github.com/siderolabs/overlays/commit/d35c7a2b05fad87c620bb2bdf5e8379c85f6db6e) feat: add Raspberry Pi 5 support
</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.12.0](https://github.com/siderolabs/overlays/releases/tag/v1.12.0)

## [overlays 1.13.0-alpha.0](https://github.com/siderolabs/overlays/releases/tag/v1.13.0-alpha.0) (2025-12-25)

Welcome to the v1.13.0-alpha.0 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### Contributors

* Mateusz Urbanek

### Changes
<details><summary>1 commit</summary>
<p>

* [`44086a7`](https://github.com/siderolabs/overlays/commit/44086a7b25faf1eb72835bbc5cff9da9cfc725d6) chore: update sbc-raspberrypi overlay
</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.12.0](https://github.com/siderolabs/overlays/releases/tag/v1.12.0)

## [overlays 1.12.0-alpha.2](https://github.com/siderolabs/overlays/releases/tag/v1.12.0-alpha.2) (2025-10-27)

Welcome to the v1.12.0-alpha.2 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### Contributors

* Andrey Smirnov
* Noel Georgi

### Changes
<details><summary>4 commits</summary>
<p>

* [`ce6ae25`](https://github.com/siderolabs/overlays/commit/ce6ae25e6a9e2fe3a17471c647a3c3660575bf0f) feat: use `image-signer`
* [`051b8c1`](https://github.com/siderolabs/overlays/commit/051b8c13069038f03f832049cefe50cb7fd72e7f) release(v1.12.0-alpha.1): prepare release
* [`a58cc39`](https://github.com/siderolabs/overlays/commit/a58cc3981a05c2f632530e70d33a9e1987310bbb) feat: add new rockchip sbcs
* [`abe467b`](https://github.com/siderolabs/overlays/commit/abe467bbc530575d625a27d74c6c5bb0de362b92) release(v1.12.0-alpha.0): prepare release
</p>
</details>

### Changes since v1.12.0-alpha.1
<details><summary>1 commit</summary>
<p>

* [`ce6ae25`](https://github.com/siderolabs/overlays/commit/ce6ae25e6a9e2fe3a17471c647a3c3660575bf0f) feat: use `image-signer`
</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.11.0](https://github.com/siderolabs/overlays/releases/tag/v1.11.0)

## [overlays 1.12.0-alpha.1](https://github.com/siderolabs/overlays/releases/tag/v1.12.0-alpha.1) (2025-10-01)

Welcome to the v1.12.0-alpha.1 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### Contributors

* Andrey Smirnov
* Noel Georgi

### Changes
<details><summary>2 commits</summary>
<p>

* [`a58cc39`](https://github.com/siderolabs/overlays/commit/a58cc3981a05c2f632530e70d33a9e1987310bbb) feat: add new rockchip sbcs
* [`abe467b`](https://github.com/siderolabs/overlays/commit/abe467bbc530575d625a27d74c6c5bb0de362b92) release(v1.12.0-alpha.0): prepare release
</p>
</details>

### Changes since v1.12.0-alpha.0
<details><summary>1 commit</summary>
<p>

* [`a58cc39`](https://github.com/siderolabs/overlays/commit/a58cc3981a05c2f632530e70d33a9e1987310bbb) feat: add new rockchip sbcs
</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.11.0](https://github.com/siderolabs/overlays/releases/tag/v1.11.0)

## [overlays 1.12.0-alpha.0](https://github.com/siderolabs/overlays/releases/tag/v1.12.0-alpha.0) (2025-09-02)

Welcome to the v1.12.0-alpha.0 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### Contributors


### Changes
<details><summary>0 commit</summary>
<p>

</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.11.0](https://github.com/siderolabs/overlays/releases/tag/v1.11.0)

## [overlays 1.11.0-alpha.3](https://github.com/siderolabs/overlays/releases/tag/v1.11.0-alpha.3) (2025-07-02)

Welcome to the v1.11.0-alpha.3 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### Contributors

* Andrey Smirnov
* Noel Georgi

### Changes
<details><summary>4 commits</summary>
<p>

* [`270a3b2`](https://github.com/siderolabs/overlays/commit/270a3b2e23383e0a27e806ecb2bf384dd46e35c6) release(v1.11.0-alpha.2): prepare release
* [`7b39a44`](https://github.com/siderolabs/overlays/commit/7b39a44165eea81554c71f1a0b621defcd08b223) release(v1.11.0-alpha.1): prepare release
* [`9c44926`](https://github.com/siderolabs/overlays/commit/9c4492694aa01aa0422f3191004827c17dcf3b11) fix: use overlay versions with grub bootloader
* [`cc24675`](https://github.com/siderolabs/overlays/commit/cc246758e303b32fab1a3b45c6e0e17cb99e550d) release(v1.11.0-alpha.0): prepare release
</p>
</details>

### Changes since v1.11.0-alpha.2
<details><summary>0 commit</summary>
<p>

</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.10.0](https://github.com/siderolabs/overlays/releases/tag/v1.10.0)

## [overlays 1.11.0-alpha.2](https://github.com/siderolabs/overlays/releases/tag/v1.11.0-alpha.2) (2025-07-01)

Welcome to the v1.11.0-alpha.2 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### Contributors

* Andrey Smirnov
* Noel Georgi

### Changes
<details><summary>3 commits</summary>
<p>

* [`7b39a44`](https://github.com/siderolabs/overlays/commit/7b39a44165eea81554c71f1a0b621defcd08b223) release(v1.11.0-alpha.1): prepare release
* [`9c44926`](https://github.com/siderolabs/overlays/commit/9c4492694aa01aa0422f3191004827c17dcf3b11) fix: use overlay versions with grub bootloader
* [`cc24675`](https://github.com/siderolabs/overlays/commit/cc246758e303b32fab1a3b45c6e0e17cb99e550d) release(v1.11.0-alpha.0): prepare release
</p>
</details>

### Changes since v1.11.0-alpha.1
<details><summary>0 commit</summary>
<p>

</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.10.0](https://github.com/siderolabs/overlays/releases/tag/v1.10.0)

## [overlays 1.11.0-alpha.1](https://github.com/siderolabs/overlays/releases/tag/v1.11.0-alpha.1) (2025-06-05)

Welcome to the v1.11.0-alpha.1 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### Contributors

* Andrey Smirnov
* Noel Georgi

### Changes
<details><summary>2 commits</summary>
<p>

* [`9c44926`](https://github.com/siderolabs/overlays/commit/9c4492694aa01aa0422f3191004827c17dcf3b11) fix: use overlay versions with grub bootloader
* [`cc24675`](https://github.com/siderolabs/overlays/commit/cc246758e303b32fab1a3b45c6e0e17cb99e550d) release(v1.11.0-alpha.0): prepare release
</p>
</details>

### Changes since v1.11.0-alpha.0
<details><summary>1 commit</summary>
<p>

* [`9c44926`](https://github.com/siderolabs/overlays/commit/9c4492694aa01aa0422f3191004827c17dcf3b11) fix: use overlay versions with grub bootloader
</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.10.0](https://github.com/siderolabs/overlays/releases/tag/v1.10.0)

## [overlays 1.11.0-alpha.0](https://github.com/siderolabs/overlays/releases/tag/v1.11.0-alpha.0) (2025-05-01)

Welcome to the v1.11.0-alpha.0 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### Contributors


### Changes
<details><summary>0 commit</summary>
<p>

</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.10.0](https://github.com/siderolabs/overlays/releases/tag/v1.10.0)

## [overlays 1.10.0-alpha.3](https://github.com/siderolabs/overlays/releases/tag/v1.10.0-alpha.3) (2025-03-24)

Welcome to the v1.10.0-alpha.3 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### Contributors

* Andrey Smirnov
* Noel Georgi

### Changes
<details><summary>10 commits</summary>
<p>

* [`668b65e`](https://github.com/siderolabs/overlays/commit/668b65e3b4467386c8c34a4d139dc780fd7c80a2) chore: unify buildkits
* [`a2e2bfe`](https://github.com/siderolabs/overlays/commit/a2e2bfe1c532af6dbbae414585e50af28eaf3b9b) release(v1.10.0-alpha.2): prepare release
* [`f657517`](https://github.com/siderolabs/overlays/commit/f657517ce9c5bc7b3a2cf9b11352d87c3a994f83) feat: update sbc-raspberrypi to v0.1.3
* [`9a04f39`](https://github.com/siderolabs/overlays/commit/9a04f391bf707ab94608736ac526fc24f478249b) release(v1.10.0-alpha.1): prepare release
* [`da6ab61`](https://github.com/siderolabs/overlays/commit/da6ab6160b278ab9c20215765a7c92e32e432f9a) feat: bump raspberrypi to 0.1.2
* [`0195af3`](https://github.com/siderolabs/overlays/commit/0195af325416be3a701ac9ac30a9ba47a25f49f7) feat: update rockpi to 0.1.3
* [`833e595`](https://github.com/siderolabs/overlays/commit/833e595ef2b19758a4f63f9dfb3707b0285a85e8) feat: add radxa rock5b overlay
* [`76c08bb`](https://github.com/siderolabs/overlays/commit/76c08bbea1c36b9f8f8f3997c282acd95529c575) release(v1.10.0-alpha.0): prepare release
* [`33050d3`](https://github.com/siderolabs/overlays/commit/33050d303f76cbe3d19342e51238cf7f88b3e962) feat: update sbc-raspberrypi to v0.1.1
* [`274a083`](https://github.com/siderolabs/overlays/commit/274a083215c43e60a3d39c6620682c09875b2691) feat: update sbc-rockchip to v0.1.1
</p>
</details>

### Changes since v1.10.0-alpha.2
<details><summary>1 commit</summary>
<p>

* [`668b65e`](https://github.com/siderolabs/overlays/commit/668b65e3b4467386c8c34a4d139dc780fd7c80a2) chore: unify buildkits
</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.9.0](https://github.com/siderolabs/overlays/releases/tag/v1.9.0)

## [overlays 1.10.0-alpha.2](https://github.com/siderolabs/overlays/releases/tag/v1.10.0-alpha.2) (2025-03-05)

Welcome to the v1.10.0-alpha.2 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### Contributors

* Andrey Smirnov
* Noel Georgi

### Changes
<details><summary>8 commits</summary>
<p>

* [`f657517`](https://github.com/siderolabs/overlays/commit/f657517ce9c5bc7b3a2cf9b11352d87c3a994f83) feat: update sbc-raspberrypi to v0.1.3
* [`9a04f39`](https://github.com/siderolabs/overlays/commit/9a04f391bf707ab94608736ac526fc24f478249b) release(v1.10.0-alpha.1): prepare release
* [`da6ab61`](https://github.com/siderolabs/overlays/commit/da6ab6160b278ab9c20215765a7c92e32e432f9a) feat: bump raspberrypi to 0.1.2
* [`0195af3`](https://github.com/siderolabs/overlays/commit/0195af325416be3a701ac9ac30a9ba47a25f49f7) feat: update rockpi to 0.1.3
* [`833e595`](https://github.com/siderolabs/overlays/commit/833e595ef2b19758a4f63f9dfb3707b0285a85e8) feat: add radxa rock5b overlay
* [`76c08bb`](https://github.com/siderolabs/overlays/commit/76c08bbea1c36b9f8f8f3997c282acd95529c575) release(v1.10.0-alpha.0): prepare release
* [`33050d3`](https://github.com/siderolabs/overlays/commit/33050d303f76cbe3d19342e51238cf7f88b3e962) feat: update sbc-raspberrypi to v0.1.1
* [`274a083`](https://github.com/siderolabs/overlays/commit/274a083215c43e60a3d39c6620682c09875b2691) feat: update sbc-rockchip to v0.1.1
</p>
</details>

### Changes since v1.10.0-alpha.1
<details><summary>1 commit</summary>
<p>

* [`f657517`](https://github.com/siderolabs/overlays/commit/f657517ce9c5bc7b3a2cf9b11352d87c3a994f83) feat: update sbc-raspberrypi to v0.1.3
</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.9.0](https://github.com/siderolabs/overlays/releases/tag/v1.9.0)

## [overlays 1.10.0-alpha.1](https://github.com/siderolabs/overlays/releases/tag/v1.10.0-alpha.1) (2025-01-31)

Welcome to the v1.10.0-alpha.1 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### Contributors

* Andrey Smirnov
* Noel Georgi

### Changes
<details><summary>6 commits</summary>
<p>

* [`da6ab61`](https://github.com/siderolabs/overlays/commit/da6ab6160b278ab9c20215765a7c92e32e432f9a) feat: bump raspberrypi to 0.1.2
* [`0195af3`](https://github.com/siderolabs/overlays/commit/0195af325416be3a701ac9ac30a9ba47a25f49f7) feat: update rockpi to 0.1.3
* [`833e595`](https://github.com/siderolabs/overlays/commit/833e595ef2b19758a4f63f9dfb3707b0285a85e8) feat: add radxa rock5b overlay
* [`76c08bb`](https://github.com/siderolabs/overlays/commit/76c08bbea1c36b9f8f8f3997c282acd95529c575) release(v1.10.0-alpha.0): prepare release
* [`33050d3`](https://github.com/siderolabs/overlays/commit/33050d303f76cbe3d19342e51238cf7f88b3e962) feat: update sbc-raspberrypi to v0.1.1
* [`274a083`](https://github.com/siderolabs/overlays/commit/274a083215c43e60a3d39c6620682c09875b2691) feat: update sbc-rockchip to v0.1.1
</p>
</details>

### Changes since v1.10.0-alpha.0
<details><summary>3 commits</summary>
<p>

* [`da6ab61`](https://github.com/siderolabs/overlays/commit/da6ab6160b278ab9c20215765a7c92e32e432f9a) feat: bump raspberrypi to 0.1.2
* [`0195af3`](https://github.com/siderolabs/overlays/commit/0195af325416be3a701ac9ac30a9ba47a25f49f7) feat: update rockpi to 0.1.3
* [`833e595`](https://github.com/siderolabs/overlays/commit/833e595ef2b19758a4f63f9dfb3707b0285a85e8) feat: add radxa rock5b overlay
</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.9.0](https://github.com/siderolabs/overlays/releases/tag/v1.9.0)

## [overlays 1.10.0-alpha.0](https://github.com/siderolabs/overlays/releases/tag/v1.10.0-alpha.0) (2024-12-23)

Welcome to the v1.10.0-alpha.0 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### Contributors

* Andrey Smirnov

### Changes
<details><summary>2 commits</summary>
<p>

* [`33050d3`](https://github.com/siderolabs/overlays/commit/33050d303f76cbe3d19342e51238cf7f88b3e962) feat: update sbc-raspberrypi to v0.1.1
* [`274a083`](https://github.com/siderolabs/overlays/commit/274a083215c43e60a3d39c6620682c09875b2691) feat: update sbc-rockchip to v0.1.1
</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.9.0](https://github.com/siderolabs/overlays/releases/tag/v1.9.0)

## [overlays 1.9.0-alpha.3](https://github.com/siderolabs/overlays/releases/tag/v1.9.0-alpha.3) (2024-11-25)

Welcome to the v1.9.0-alpha.3 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### Contributors

* Andrey Smirnov

### Changes
<details><summary>3 commits</summary>
<p>

* [`40f6d31`](https://github.com/siderolabs/overlays/commit/40f6d312a139b5d42b1f13e3aa9bf3fe755d769b) release(v1.9.0-alpha.2): prepare release
* [`d057232`](https://github.com/siderolabs/overlays/commit/d057232a82f123f361ef11f1c92247bc63f5b501) release(v1.9.0-alpha.1): prepare release
* [`aa6bbfc`](https://github.com/siderolabs/overlays/commit/aa6bbfc0aba2517c4ee5d519cfdb4f4f1e409d76) release(v1.9.0-alpha.0): prepare release
</p>
</details>

### Changes since v1.9.0-alpha.2
<details><summary>0 commit</summary>
<p>

</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.8.0](https://github.com/siderolabs/overlays/releases/tag/v1.8.0)

## [overlays 1.9.0-alpha.2](https://github.com/siderolabs/overlays/releases/tag/v1.9.0-alpha.2) (2024-11-08)

Welcome to the v1.9.0-alpha.2 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### Contributors

* Andrey Smirnov

### Changes
<details><summary>2 commits</summary>
<p>

* [`d057232`](https://github.com/siderolabs/overlays/commit/d057232a82f123f361ef11f1c92247bc63f5b501) release(v1.9.0-alpha.1): prepare release
* [`aa6bbfc`](https://github.com/siderolabs/overlays/commit/aa6bbfc0aba2517c4ee5d519cfdb4f4f1e409d76) release(v1.9.0-alpha.0): prepare release
</p>
</details>

### Changes since v1.9.0-alpha.1
<details><summary>0 commit</summary>
<p>

</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.8.0](https://github.com/siderolabs/overlays/releases/tag/v1.8.0)

## [overlays 1.9.0-alpha.1](https://github.com/siderolabs/overlays/releases/tag/v1.9.0-alpha.1) (2024-11-08)

Welcome to the v1.9.0-alpha.1 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### Contributors

* Andrey Smirnov

### Changes
<details><summary>1 commit</summary>
<p>

* [`aa6bbfc`](https://github.com/siderolabs/overlays/commit/aa6bbfc0aba2517c4ee5d519cfdb4f4f1e409d76) release(v1.9.0-alpha.0): prepare release
</p>
</details>

### Changes since v1.9.0-alpha.0
<details><summary>0 commit</summary>
<p>

</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.8.0](https://github.com/siderolabs/overlays/releases/tag/v1.8.0)

## [overlays 1.9.0-alpha.0](https://github.com/siderolabs/overlays/releases/tag/v1.9.0-alpha.0) (2024-10-18)

Welcome to the v1.9.0-alpha.0 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### Contributors


### Changes
<details><summary>0 commit</summary>
<p>

</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.8.0](https://github.com/siderolabs/overlays/releases/tag/v1.8.0)

## [overlays 1.8.0-alpha.2](https://github.com/siderolabs/overlays/releases/tag/v1.8.0-alpha.2) (2024-08-30)

Welcome to the v1.8.0-alpha.2 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### SBC support

Updates for the following overlays:

* [Raspberry Pi](https://github.com/siderolabs/sbc-raspberrypi/)
* [RockChip](https://github.com/siderolabs/sbc-rockchip/)


### Contributors

* Andrey Smirnov
* Noel Georgi

### Changes
<details><summary>6 commits</summary>
<p>

* [`eab2050`](https://github.com/siderolabs/overlays/commit/eab2050382724b95da407cd8d760ff21d94687c0) chore: update overlays
* [`9dfc7cc`](https://github.com/siderolabs/overlays/commit/9dfc7cc15ee9472add3240951ad7c930a8ff1408) release(v1.8.0-alpha.1): prepare release
* [`6992852`](https://github.com/siderolabs/overlays/commit/6992852bb8b5633fed594bda0b366b524ac551e3) feat: bump overlays rockchip & raspberrypi
* [`1a3848b`](https://github.com/siderolabs/overlays/commit/1a3848be2d0b6908d6f86019f4d20993145f0788) release(v1.8.0-alpha.0): prepare release
* [`37c0575`](https://github.com/siderolabs/overlays/commit/37c057526a1c3cab8cce067fb767c68711f219d5) feat: update sbc-rockchip to v0.1.0-beta.1
* [`c2bec3b`](https://github.com/siderolabs/overlays/commit/c2bec3b4a33c7a0b8eef628f6cfa47b5c0779329) release(v1.7.0-beta.0): prepare release
</p>
</details>

### Changes since v1.8.0-alpha.1
<details><summary>1 commit</summary>
<p>

* [`eab2050`](https://github.com/siderolabs/overlays/commit/eab2050382724b95da407cd8d760ff21d94687c0) chore: update overlays
</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.7.0](https://github.com/siderolabs/overlays/releases/tag/v1.7.0)

## [overlays 1.8.0-alpha.1](https://github.com/siderolabs/overlays/releases/tag/v1.8.0-alpha.1) (2024-07-08)

Welcome to the v1.8.0-alpha.1 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### SBC support

Updates for the following overlays:

* [Raspberry Pi](https://github.com/siderolabs/sbc-raspberrypi/)
* [RockChip](https://github.com/siderolabs/sbc-rockchip/)


### Contributors

* Andrey Smirnov

### Changes
<details><summary>4 commits</summary>
<p>

* [`6992852`](https://github.com/siderolabs/overlays/commit/6992852bb8b5633fed594bda0b366b524ac551e3) feat: bump overlays rockchip & raspberrypi
* [`1a3848b`](https://github.com/siderolabs/overlays/commit/1a3848be2d0b6908d6f86019f4d20993145f0788) release(v1.8.0-alpha.0): prepare release
* [`37c0575`](https://github.com/siderolabs/overlays/commit/37c057526a1c3cab8cce067fb767c68711f219d5) feat: update sbc-rockchip to v0.1.0-beta.1
* [`c2bec3b`](https://github.com/siderolabs/overlays/commit/c2bec3b4a33c7a0b8eef628f6cfa47b5c0779329) release(v1.7.0-beta.0): prepare release
</p>
</details>

### Changes since v1.8.0-alpha.0
<details><summary>1 commit</summary>
<p>

* [`6992852`](https://github.com/siderolabs/overlays/commit/6992852bb8b5633fed594bda0b366b524ac551e3) feat: bump overlays rockchip & raspberrypi
</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.7.0](https://github.com/siderolabs/overlays/releases/tag/v1.7.0)

## [overlays 1.8.0-alpha.0](https://github.com/siderolabs/overlays/releases/tag/v1.8.0-alpha.0) (2024-05-01)

Welcome to the v1.8.0-alpha.0 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### SBC support

Initial support for the following overlays:

* [Raspberry Pi](https://github.com/siderolabs/sbc-raspberrypi/)
* [RockChip](https://github.com/siderolabs/sbc-rockchip/)
* [Jetson](https://github.com/siderolabs/sbc-jetson/)
* [Allwinner](https://github.com/siderolabs/sbc-allwinner/)


### Contributors

* Andrey Smirnov

### Changes
<details><summary>2 commits</summary>
<p>

* [`37c0575`](https://github.com/siderolabs/overlays/commit/37c057526a1c3cab8cce067fb767c68711f219d5) feat: update sbc-rockchip to v0.1.0-beta.1
* [`c2bec3b`](https://github.com/siderolabs/overlays/commit/c2bec3b4a33c7a0b8eef628f6cfa47b5c0779329) release(v1.7.0-beta.0): prepare release
</p>
</details>

### Dependency Changes

This release has no dependency changes

Previous release can be found at [v1.7.0](https://github.com/siderolabs/overlays/releases/tag/v1.7.0)

## [overlays 1.7.0-beta.0](https://github.com/siderolabs/overlays/releases/tag/v1.7.0-beta.0) (2024-04-04)

Welcome to the v1.7.0-beta.0 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### SBC support

Initial support for the following overlays:

* [Raspberry Pi](https://github.com/siderolabs/sbc-raspberrypi/)
* [RockChip](https://github.com/siderolabs/sbc-rockchip/)
* [Jetson](https://github.com/siderolabs/sbc-jetson/)
* [Allwinner](https://github.com/siderolabs/sbc-allwinner/)


### Contributors

* Noel Georgi

### Changes
<details><summary>6 commits</summary>
<p>

* [`f76bdf3`](https://github.com/siderolabs/overlays/commit/f76bdf3f4c95e7baa7a6ef318875d7371c91cd3c) chore: update sbc references
* [`a0f9249`](https://github.com/siderolabs/overlays/commit/a0f9249e801c88e5d2883dbb87a2fc34381e8b1f) docs: add overlays docs
* [`2aad9ab`](https://github.com/siderolabs/overlays/commit/2aad9ab6bec03dcccf466bb7e350845a31b1e4d6) fix: image signing script
* [`61e6760`](https://github.com/siderolabs/overlays/commit/61e6760398e210f7acd5ba37ae1e40f4813b62a7) release(v1.7.0-alpha.1): prepare release
* [`ad6a6ba`](https://github.com/siderolabs/overlays/commit/ad6a6ba134dedea1da8d161d4c422ea435fe377d) feat: add initial overlays
* [`4bdd2d4`](https://github.com/siderolabs/overlays/commit/4bdd2d4942e2343335fbd54425d4a2c14488fc44) feat: initialize Overlays repo
</p>
</details>

### Changes since v1.7.0-alpha.1
<details><summary>3 commits</summary>
<p>

* [`f76bdf3`](https://github.com/siderolabs/overlays/commit/f76bdf3f4c95e7baa7a6ef318875d7371c91cd3c) chore: update sbc references
* [`a0f9249`](https://github.com/siderolabs/overlays/commit/a0f9249e801c88e5d2883dbb87a2fc34381e8b1f) docs: add overlays docs
* [`2aad9ab`](https://github.com/siderolabs/overlays/commit/2aad9ab6bec03dcccf466bb7e350845a31b1e4d6) fix: image signing script
</p>
</details>

### Dependency Changes

This release has no dependency changes

## [overlays 1.7.0-alpha.1](https://github.com/siderolabs/overlays/releases/tag/v1.7.0-alpha.1) (2024-03-18)

Welcome to the v1.7.0-alpha.1 release of overlays!  
*This is a pre-release of overlays*



Please try out the release binaries and report any issues at
https://github.com/siderolabs/overlays/issues.

### SBC support

Initial support for the following overlays:

* [Raspberry Pi](https://github.com/siderolabs/sbc-raspberrypi/)
* [RockChip](https://github.com/siderolabs/sbc-rockchip/)
* [Jetson](https://github.com/siderolabs/sbc-jetson/)
* [Allwinner](https://github.com/siderolabs/sbc-allwinner/)


### Contributors

* Noel Georgi

### Changes
<details><summary>2 commits</summary>
<p>

* [`ad6a6ba`](https://github.com/siderolabs/overlays/commit/ad6a6ba134dedea1da8d161d4c422ea435fe377d) feat: add initial overlays
* [`4bdd2d4`](https://github.com/siderolabs/overlays/commit/4bdd2d4942e2343335fbd54425d4a2c14488fc44) feat: initialize Overlays repo
</p>
</details>

### Dependency Changes

This release has no dependency changes

