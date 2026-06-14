# pixi-version-resolution-test-fixtures

Test fixtures for verifying LIM Conda/Pixi dependency classification (LIM-41037).

Each top-level folder is one scenario. The Pixi analyzer emits a mixed graph of
`DependencyType.Conda` and `DependencyType.Pip` nodes from `pixi.toml`
(`[dependencies]` / `[pypi-dependencies]`) and optionally `pixi.lock`.

## `VersionResolution` scenarios

| Folder | Files present | Expected `VersionResolution` | `VersionResolutionReference` |
|---|---|---|---|
| `with-pixi-lock/` | `pixi.toml` + `pixi.lock` (committed) | `LockFile` | `with-pixi-lock/pixi.lock` |
| `manifest-only/` | `pixi.toml` only, conda deps inline-pinned | `Manifest` | `manifest-only/pixi.toml` |
| `manifest-only-mixed/` | `pixi.toml` only, conda + pypi deps inline-pinned | `Manifest` | `manifest-only-mixed/pixi.toml` |

Pixi has no dynamic resolver in LIM (we never run `pixi install`), so the
`Dynamic` / generated-not-committed branch does not apply — there is no
equivalent scenario for it.

Nodes with empty `PackageVersion` or `IsUnresolvedDependency` stay `Unknown`.

## Per-node `DependencyType` coverage

Each scenario contains at least one conda dependency and at least one pypi
dependency so that both `DependencyType.Conda` and `DependencyType.Pip`
emitted-node paths get exercised by the analyzer.

## Notes

* `pixi.lock` v6 format is the lockfile schema parsed by LIM
  (`PixiManifestAnalyzer` + `PixiAnalysis`).
* Channel namespacing: conda nodes get `PackageName = "<channel>/<name>"` and
  PURLs of the form `pkg:conda/<channel>/<name>@<version>[-<build>]`. pypi
  nodes get standard `pkg:pypi/<name>@<version>` PURLs.
