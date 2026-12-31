# ADR 0002: Migrate to `gpui-kit`

- **Status:** Accepted
- **Date:** 2026-12-31

## Context

`Apps/rust` pins `gpui` and `gpui_platform` to a `zed-industries/zed` git revision, and `gpui-component` and
`gpui-component-assets` to a `longbridge/gpui-component` git revision.

The proposed `fork-gpui-component-gpui-ce` change would fork `gpui-component` so that it compiles against `gpui-ce`,
reducing exposure to Zed's decisions about which features `gpui` accepts. The fork would need its compatibility patch
re-applied or re-verified on every upstream upgrade.

`gpui-kit` 1.2.0 is published on crates.io from `longbridge/gpui-kit`. It depends on `gpui` and `gpui_platform` 0.3.0,
also from crates.io, and enables `runtime_shaders` on `gpui_platform`.

## Decision

1. Abandon `fork-gpui-component-gpui-ce`.
2. Replace the four git pins in `Apps/rust` with upstream `gpui-kit = "1.2.0"` from crates.io.
3. Don't use the `pilgrimagesoftware/gpui-kit` fork. Its `v0.13.0-fernrohr.1` tag adds a menu-hover fix for Fernrohr
   that FullTime.rs doesn't need.

## Consequences

- Dependencies are versioned crates.io releases, and there's no fork to maintain.
- `gpui` stays on the Zed-maintained line (`zed-industries/gpui`), so the exposure that motivated `gpui-ce` remains.
- The migration crosses both a `gpui` and a component library upgrade, so expect source changes in `fulltime-ui` and
  `fulltime-core`, followed by a UI verification pass.
