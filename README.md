# Magma

Magma is a web runtime built from Gecko's HTML/CSS engine with V8 as its only JavaScript engine,
meant to be embedded into other applications the way CEF is. This repository pins the two source
trees it is built from and the build changes that live outside them.

| Path | Source | Branch |
|---|---|---|
| `gecko` | [vibegameengine/firefox](https://github.com/vibegameengine/firefox), a fork of `mozilla-firefox/firefox` | `vge/bedrock-runtime` |
| `v8` | [vibegameengine/v8](https://github.com/vibegameengine/v8), a fork of `v8/v8` | `vge/bedrock-v8-15.7` |
| `patches/v8-chromium-build.patch` | changes to the Chromium `build` directory inside the V8 checkout (at `aa268127b8`) | |

The Magma code lives in `gecko/vge/bedrock`: the JS API layer that runs Gecko on V8 (`jsapi`), the
runtime host (`runtime`), tools and documentation (`docs`). The V8 branch adds concurrent gray
marking for Gecko's cycle collector. `gecko/vge/bedrock/docs/decision-log.md` records the decisions,
every attempt with its measurement, and the open questions.

## Getting the sources

Both forks are used as shallow copies on top of an upstream commit:

```bash
git clone https://github.com/vibegameengine/magma.git
cd magma
git submodule update --init --depth 1
```

The V8 checkout also needs its dependencies (`gclient sync` with depot_tools, as for any V8
checkout); then apply the build patch:

```bash
git -C v8/build apply ../../patches/v8-chromium-build.patch
```

## Building

V8 is built as a static `v8_monolith` with the same clang that builds Gecko, with profile-guided
optimization from our own workload and ThinLTO; the steps are in
`gecko/vge/bedrock/docs/v8-pgo.md`. The library and headers go to a directory named by
`VGE_V8_DIR`, and Gecko is built with `gecko/vge/bedrock/config/mozconfig`.
