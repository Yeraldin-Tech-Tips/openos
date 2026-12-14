# Third-party notices

The repository's [Apache-2.0 license](LICENSE) covers original OpenOS work.
The Rust dependencies below remain under their upstream terms. This inventory
covers registry packages pinned in `Cargo.lock`, including build-time and
transitive dependencies. Each notice is copied from the exact release archive
verified against the lockfile checksum. Where MIT is offered as an alternative,
this inventory uses that option; additional applicable terms are listed.

| Package | Locked version | License and copyright notice |
| --- | --- | --- |
| [`bit_field`](https://crates.io/crates/bit_field/0.10.3) | 0.10.3 | [MIT](LICENSES/bit_field-0.10.3/LICENSE-MIT) |
| [`bitflags`](https://crates.io/crates/bitflags/2.10.0) | 2.10.0 | [MIT](LICENSES/bitflags-2.10.0/LICENSE-MIT) |
| [`cfg-if`](https://crates.io/crates/cfg-if/1.0.4) | 1.0.4 | [MIT](LICENSES/cfg-if-1.0.4/LICENSE-MIT) |
| [`itoa`](https://crates.io/crates/itoa/1.0.17) | 1.0.17 | [MIT](LICENSES/itoa-1.0.17/LICENSE-MIT) |
| [`log`](https://crates.io/crates/log/0.4.29) | 0.4.29 | [MIT](LICENSES/log-0.4.29/LICENSE-MIT) |
| [`memchr`](https://crates.io/crates/memchr/2.8.0) | 2.8.0 | [MIT](LICENSES/memchr-2.8.0/LICENSE-MIT) |
| [`proc-macro2`](https://crates.io/crates/proc-macro2/1.0.106) | 1.0.106 | [MIT](LICENSES/proc-macro2-1.0.106/LICENSE-MIT) |
| [`ptr_meta`](https://crates.io/crates/ptr_meta/0.3.1) | 0.3.1 | [MIT](LICENSES/ptr_meta-0.3.1/LICENSE) |
| [`ptr_meta_derive`](https://crates.io/crates/ptr_meta_derive/0.3.1) | 0.3.1 | [MIT](LICENSES/ptr_meta_derive-0.3.1/LICENSE) |
| [`quote`](https://crates.io/crates/quote/1.0.44) | 1.0.44 | [MIT](LICENSES/quote-1.0.44/LICENSE-MIT) |
| [`serde`](https://crates.io/crates/serde/1.0.228) | 1.0.228 | [MIT](LICENSES/serde-1.0.228/LICENSE-MIT) |
| [`serde_core`](https://crates.io/crates/serde_core/1.0.228) | 1.0.228 | [MIT](LICENSES/serde_core-1.0.228/LICENSE-MIT) |
| [`serde_derive`](https://crates.io/crates/serde_derive/1.0.228) | 1.0.228 | [MIT](LICENSES/serde_derive-1.0.228/LICENSE-MIT) |
| [`serde_json`](https://crates.io/crates/serde_json/1.0.149) | 1.0.149 | [MIT](LICENSES/serde_json-1.0.149/LICENSE-MIT) |
| [`syn`](https://crates.io/crates/syn/2.0.115) | 2.0.115 | [MIT](LICENSES/syn-2.0.115/LICENSE-MIT) |
| [`ucs2`](https://crates.io/crates/ucs2/0.3.3) | 0.3.3 | [MPL-2.0](LICENSES/ucs2-0.3.3/LICENSE) |
| [`uefi`](https://crates.io/crates/uefi/0.36.1) | 0.36.1 | [MIT](LICENSES/uefi-0.36.1/LICENSE-MIT) |
| [`uefi-macros`](https://crates.io/crates/uefi-macros/0.19.0) | 0.19.0 | [MIT](LICENSES/uefi-macros-0.19.0/LICENSE-MIT) |
| [`uefi-raw`](https://crates.io/crates/uefi-raw/0.13.0) | 0.13.0 | [MIT](LICENSES/uefi-raw-0.13.0/LICENSE-MIT) |
| [`uguid`](https://crates.io/crates/uguid/2.2.1) | 2.2.1 | [MIT](LICENSES/uguid-2.2.1/LICENSE-MIT) |
| [`unicode-ident`](https://crates.io/crates/unicode-ident/1.0.23) | 1.0.23 | [MIT](LICENSES/unicode-ident-1.0.23/LICENSE-MIT), [Unicode-3.0](LICENSES/unicode-ident-1.0.23/LICENSE-UNICODE) |
| [`zmij`](https://crates.io/crates/zmij/1.0.21) | 1.0.21 | [MIT](LICENSES/zmij-1.0.21/LICENSE-MIT) |

## Distributing compiled images

Include the relevant upstream licenses and notices with distributed images.
The `ucs2` dependency has file-level MPL-2.0 obligations. For an image that
includes its compiled code, tell recipients where they can obtain the
corresponding MPL-covered source (including any changes), under MPL-2.0.
For the unmodified locked version, the source is in the
[ucs2 0.3.3 release archive](https://static.crates.io/crates/ucs2/ucs2-0.3.3.crate).
See the [MPL 2.0 distribution FAQ](https://www.mozilla.org/en-US/MPL/2.0/FAQ/).

This list does not grant rights to redistribute external applications,
toolchains, emulators, firmware, or assets. Check their terms separately before
bundling any of them, and refresh this inventory when `Cargo.lock` changes.
