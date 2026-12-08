# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The `fnmock` and `fnmock-derive` crates share a single version and are released
together.

## [Unreleased]

## [0.3.1] - 2026-12-08

### Changed

- `in_sequence` takes `&Sequence` instead of `&mut Sequence`, so a sequence doesn't have to be declared `mut`. Existing calls with `&mut seq` keep compiling.

### Fixed

- A parameter named `implementation` no longer breaks `fakeable` and `mockable`: the generated local that holds the fake no longer shadows it.
- A function or method whose body is on one line (`fn f(a: i32) -> i32 { a }`) no longer triggers an `unused_braces` warning, which broke builds with `-D warnings`.
- `impl Trait` nested inside a parameter or return type (`Vec<impl Display>`, `Option<impl Display>`) is now rejected with fnmock's `impl Trait` error instead of raw compiler errors from the generated code.
- `Self` in a method's generic bounds (`fn f<T: Into<Self>>(t: T) -> Self`, inline or in a `where` clause) now compiles.
- A reference with no lifetime written, nested in a container (`Option<&str>`, `Vec<&str>`, `(&str, i32)`), now works for `spyable` and `mockable` instead of failing with raw compiler errors. It no longer has to be spelled `&'static`; match it with `expectf`.
- Raw identifiers as function, method or type names (`fn r#type`) no longer make the macros panic. The generated names drop the `r#` prefix: `fn r#type` gets the accessor `type_fake`.
- User items or macros named like std items (`Option`, `Some`, `Box`, `Into`, `Fn`, `Clone`, `ToString`, `format!`, `write!`, `thread_local!`) next to an annotated item no longer break the generated code, which now spells out the full std paths.
- Items whose generated module names used to collide now compile side by side: a free fn `foo__bar` next to `impl Foo { fn bar }`, and impl blocks for types whose names differ only in case and underscores (`FooBar` and `Foo_bar`). Modules generated for methods keep the type name's case and carry a `_method` marker, e.g. `UserService__get_user_fake_method_module`.

## [0.3.0] - 2026-09-24

### Added

- `fnmock` now supports faking and spying on functions and methods at the same time by the `mockable` attribute.

## [0.2.1] - 2026-09-23

### Added

- `clear` method on spies to reset the call history, expectations and sequences.

## [0.2.0] - 2026-09-22

### Added

- `fnmock` now supports spying on functions and methods by the `spyable` attribute.

### Changed

- Fakes match the visibility of the faked function, instead of being always `pub(crate)`.
- Fake interface methods `setup` and `clear` use `&self` instead of `self`, so they can't be chained anymore and `let fake = fake.clear()` doesn't work anymore.

### Removed

- Fake interface method `get` is removed, as it was a internal implementation detail and not part of the public API.

### Fixed

- `a::Struct` and `b::Struct` impls in the same module no longer collide, even if they have the same name.
- `Struct<u8>` and `Struct<u16>` impls in the same module no longer collide, even if they have the same function names.
- A type parameter's `'static` bound is now recognised when it is reached through a named lifetime (`T: 'a` with `'a: 'static`), including through a chain of lifetimes and when either half is written in the `where` clause.
- A `where` predicate's `for<..>` binder is no longer dropped when the predicate is merged into its parameter, so `where for<'x> F: Fn(&'x str) -> String` compiles.
- A bound that names a lifetime which will not be in scope on the generated items is now rejected with a spanned error instead of expanding to a bare `use of undeclared lifetime name`.

## [0.1.0] - 2026-07-22

### Added

- Initial release of `fnmock`, a mocking framework for standalone functions and
  methods in an `impl` block.
- Initial release of `fnmock-derive` - a procedural macro crate powering `fnmock`.

[Unreleased]: https://github.com/jakob-rzeppa/fnmock/compare/v0.3.1...HEAD
[0.3.0]: https://github.com/jakob-rzeppa/fnmock/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/jakob-rzeppa/fnmock/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/jakob-rzeppa/fnmock/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/jakob-rzeppa/fnmock/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/jakob-rzeppa/fnmock/releases/tag/v0.1.0
