
# Unreleased

* `defmt` requirement moved from `0.3.8` to `0.3.100` (still the 0.3 line, so the
  `defmt-03` feature keeps its meaning). `defmt` 1.x is deliberately NOT adopted:
  the feature is named `defmt-03` and encodes which `defmt::Format` trait version
  downstream embedded crates link against, so moving to 1.x is a breaking change
  that needs a separate `defmt-1` feature rather than a version bump.
* `bytemuck` requirement written out as `1.25.2` instead of the truncated `1.17`
  — this is the version already being resolved and tested against, and the
  declared floor now says so. `bytemuck` 1.25.2 is edition 2018 with no declared
  `rust-version`, so the crate's `rust-version = "1.64"` is unaffected.

# 0.8.41

* Renamed `.alpha(new_val)` method to `.with_alpha(new_val)`.
* Added Rust-idiomatic name aliases `Rgb`/`Rgba` for the `RGB`/`RGBA` structs.

# 0.8.40

* Added `.checked_add`/`sub` methods.

* Added a `Deref` trick that makes `GrayAlpha` tuple type have `.v` (value) and `.a` (alpha) fields. You should migrate to the new field names wherever possible.
  Unfortunately, `Gray` can't have that in a backward-compatible way, since it already derefs to the only field it has.

* The `Pod` trait is implemented for `RGBA<T, A>` types where `T != A`, but this is unsound if the fields have a different size or alignment that causes padding. In the future only `RGBA<T, T>` will support casting from/to raw bytes.

