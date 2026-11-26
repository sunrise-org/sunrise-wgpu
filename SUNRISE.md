# Sunrise's wgpu

This repository is the downstream of [gfx-rs/wgpu](https://github.com/gfx-rs/wgpu) that
[Sunrise](https://github.com/sunrise-org/sunrise) builds against. It is not an official wgpu
repository; report problems with it to Sunrise, not to the wgpu developers.

## What is here

The branch `sunrise/30.0.1` is wgpu release 30.0.1 (commit
`40f4a34ebaf56f9a046231f54125ad046239d3f3`, tags `v30.0.1`, `naga-v30.0.1` and `wgpu-hal-v30.0.1`)
with Sunrise's changes on top, one commit per change, in the order they were made. Sunrise pins a
commit of this branch for `naga`, `wgpu-hal`, `naga-types`, `wgpu-naga-bridge` and `wgpu-types`;
`wgpu` and `wgpu-core` come from crates.io.

The changes are in two crates:

- **wgpu-hal**: two upstream Vulkan fixes backported
  ([#10124](https://github.com/gfx-rs/wgpu/pull/10124),
  [#10714](https://github.com/gfx-rs/wgpu/pull/10714)); the GL backend reports the context's
  sampled textures and samplers per shader stage, and copies depth and stencil textures with a
  framebuffer blit.
- **naga**: fixes to the GLSL front end that shader packs need (declarators, struct members used
  by atomic functions, size and interface limits reported as errors, scoping), an atomic operation
  on a storage image that returns the previous value, and fixes to the SPIR-V writer (float `!=`
  is unordered, a `switch` case that falls through from an empty case, layout decorations only on
  buffer-backed types, std140 handling of a two-row matrix in a nested struct).

Each commit message says what it changes and why.

## Licence

Everything here stays under wgpu's terms: MIT or Apache-2.0, at your option
([LICENSE.MIT](LICENSE.MIT), [LICENSE.APACHE](LICENSE.APACHE)). Upstream's copyright and
attribution are unchanged. Sunrise's changes to these crates are offered under the same terms.
