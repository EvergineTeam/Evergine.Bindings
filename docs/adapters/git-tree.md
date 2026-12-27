# Adapter: `git-tree`

The upstream specification is one or more files living inside another repository, copied into this one rather than referenced as a submodule. Read them from a pinned ref, compare, and regenerate when they differ.

Used by the C-header bindings: **WebGPU.NET**, **RenderDoc.NET**, **Meshoptimizer.NET**, **xatlas.NET**, **Cesium.NET**, **JoltPhysics.NET**, **Evergine.Bindings.Metal**.

The first six share an identical generator skeleton — `CsCodeGenerator.cs`, `Headers/`, `Helpers.cs`, `Program.cs` — so one adapter and one agent prompt cover all of them without branching.

## Manifest shape

```yaml
upstream:
  kind: git-tree
  language: cpp                   # JoltPhysics is C++; JoltPhysicsC exposes a C API
  project: https://github.com/jrouwe/JoltPhysics
  version-from: git-release
  sources:
    - repo: EvergineTeam/JoltPhysicsC
      ref: main                   # see "Why ref is pinned" below
      remote-path: JoltC/include/JoltC
      path: JoltPhysicsGen/Headers/JoltC
      format: c-header
```

This is also the clearest illustration of why `language` and `format` are separate fields. The upstream project is C++, so that is what `language` records — it tells the agent what kind of codebase it is reasoning about when a declaration looks wrong. But what actually gets parsed is a C header, which is what `format` records. Cesium.NET is the same shape: `cesium-native` is C++, surfaced through `CesiumC`.

## How it is fetched

1. Read `remote-path` from `repo` at `ref` through the GitHub contents API. No clone: these are a handful of headers, not a tree.
2. Compare with the local `path`.
3. Unchanged → `noop`, no model invoked.
4. Changed → write and continue to generation.

## Why `ref` is pinned to a tag

This is the difference that matters against `http-file`. A C header is a *contract*: taking it from `main` means the binding can silently drift ahead of the shipped native library, and the managed struct layout stops matching the binary users actually load. Getting that wrong produces memory corruption at runtime, not a build error.

So `ref` names a **release tag**, and moving it is a deliberate act:

- The agent may propose a bump to a newer tag, but it opens it as a separate, clearly-labelled pull request.
- The bump and the regeneration land together, never apart.
- If the native library is distributed as a NuGet or a binary artifact, the tag must match the version of that artifact. Verify it before proposing the bump.

## When upstream only tags

`release.track: tags` follows the highest plain version tag of a repository that never cuts a GitHub Release. When its tags are not plain versions, `tag-pattern` says which ones count and what to order them by:

```yaml
  release:
    track: tags
    tag-pattern: 'release/metal-cpp_macOS(\d+(?:\.\d+)*)_iOS(\d+(?:\.\d+)*)'
    current: release/metal-cpp_macOS27.0.1_iOS27.0.1
```

The pattern has to match the whole tag. Each group is a number or a dotted version, compared part by part, so `27` comes before `27.0.1`.

## Caveats

- **Headers are not self-describing.** There is no version attribute inside `wgpu.h`; the version *is* the tag. `version-from: git-release` is therefore the only sound option here.
- Several sources may come from different repositories — ImGui-style projects split across `cimgui`, `cimplot`, and so on. Each entry in `sources` carries its own `repo` and `ref`.
- A header that only gains comments or reorders declarations still produces a textual diff. Compare the parsed declarations, not the raw text, before claiming the API changed.
