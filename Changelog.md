## ~~????-??-??~~ (not yet released)
~~docs.rs~~ •
~~crates.io~~ •
github [tree](https://github.com/MaulingMonkey/thindx-xinput/tree/master),
~~release~~,
[commits](https://github.com/MaulingMonkey/thindx-xinput/compare/0.0.0-2024-02-04...master)
*    ...

## 2024-02-04
[docs.rs](https://docs.rs/thindx-xinput/0.0.0-2024-02-04/) •
[crates.io](https://crates.io/crates/thindx-xinput/0.0.0-2024-02-04) •
github [tree](https://github.com/MaulingMonkey/thindx-xinput/tree/0.0.0-2024-02-04),
[release](https://github.com/MaulingMonkey/thindx-xinput/releases/tag/0.0.0-2024-02-04),
[commits](https://github.com/MaulingMonkey/thindx-xinput/compare/0.0.0-2024-01-20...0.0.0-2024-02-04)
*   Introduced [`%THINDX_XINPUT%`](crate::_doc::versions) (build-time &amp; runtime), used it to vastly improve test coverage.
*   Introduced [features](crate::_doc::features): `"undocumented"`, `"winapi-0-x"`, `"windows-0-xx"`, `"windows-sys-0-xx"`
*   Lots of improved documentation

## 2024-01-20
[docs.rs](https://docs.rs/thindx-xinput/0.0.0-2024-01-20/) •
[crates.io](https://crates.io/crates/thindx-xinput/0.0.0-2024-01-20) •
github [tree](https://github.com/MaulingMonkey/thindx-xinput/tree/0.0.0-2024-01-20),
[release](https://github.com/MaulingMonkey/thindx-xinput/releases/tag/0.0.0-2024-01-20),
[commits](https://github.com/MaulingMonkey/thindx-xinput/compare/0.0.0-2024-01-17b...0.0.0-2024-01-20)
*   ~~<code>[User](https://docs.rs/thindx-xinput/0.0.0-2024-01-17b/xinput/struct.User.html)</code>::*</code>~~ → `u8` / <code>[TryInto]&lt;[u32]&gt;</code> / <code>[xuser](https://docs.rs/thindx-xinput/0.0.0-2024-01-20/xinput/xuser/)::*</code>
*   Added [`power_off_controller`](https://docs.rs/thindx-xinput/0.0.0-2024-01-20/xinput/fn.power_off_controller.html)
*   Lots of examples / other doc improvements

## 2024-01-17b
[docs.rs](https://docs.rs/thindx-xinput/0.0.0-2024-01-17b/) •
[crates.io](https://crates.io/crates/thindx-xinput/0.0.0-2024-01-17b) •
github [tree](https://github.com/MaulingMonkey/thindx-xinput/tree/0.0.0-2024-01-17b),
[release](https://github.com/MaulingMonkey/thindx-xinput/releases/tag/0.0.0-2024-01-17b),
[commits](https://github.com/MaulingMonkey/thindx-xinput/compare/0.0.0-2024-01-17...0.0.0-2024-01-17b)
*   Fixed packaging

## 2024-01-17
~~[docs.rs](https://docs.rs/thindx-xinput/0.0.0-2024-01-17/)~~ •
[crates.io](https://crates.io/crates/thindx-xinput/0.0.0-2024-01-17) •
github [tree](https://github.com/MaulingMonkey/thindx-xinput/tree/0.0.0-2024-01-17),
[release](https://github.com/MaulingMonkey/thindx-xinput/releases/tag/0.0.0-2024-01-17),
[commits](https://github.com/MaulingMonkey/thindx-xinput/compare/forked-from-thindx-here...0.0.0-2024-01-17)
*   Forked from <code>[thindx]</code>, culled a lot of code
*   Bumped MSRV from 1.64.0 → 1.71.0 for automatic debug visualizers
*   ~~[`Guid`](https://docs.rs/thindx/0.0.0-unsound.5/thindx/struct.Guid.html)~~ → [`DSoundAudioDeviceGuid`](https://docs.rs/thindx-xinput/0.0.0-2024-01-17b/xinput/struct.DSoundAudioDeviceGuid.html)
*   ~~<code>[THINERR](https://docs.rs/thindx/0.0.0-unsound.5/thindx/errors/THINERR/index.html)::*</code>~~ (`HRESULT`s) → <code>[xinput](https://docs.rs/thindx-xinput/0.0.0-2024-01-17b/xinput/)::[error::*](https://docs.rs/thindx-xinput/0.0.0-2024-01-17b/xinput/error/index.html#constants)</code> (pre-existing non-`HRESULT` win32 error codes like XInput generally uses)

## Pre-fork `thindx`
[docs.rs](https://docs.rs/thindx/0.0.0-unsound.5/thindx/xinput/) •
[crates.io](https://crates.io/crates/thindx/0.0.0-unsound.5) •
github [tree](https://github.com/MaulingMonkey/thindx-xinput/tree/forked-from-thindx-here),
[release](https://github.com/MaulingMonkey/thindx-xinput/releases/tag/forked-from-thindx-here),
~~commits~~
*   Most of the crate developed



[thindx]:   https://docs.rs/thindx/
[TryInto]:  https://doc.rust-lang.org/core/convert/trait.TryInto.html
[u32]:      https://doc.rust-lang.org/core/primitive.u32.html
