# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.5.0] - 2026-12-08

### Added

- `VoltageGainCapabilities.fixed_gain` declares a gain fixed by the hardware,
  for a device whose gain can be neither read nor written. It is legal only when
  the gain group is neither readable nor writable, must be finite and positive,
  and must agree with `default_gain` when both are declared.
- `InversionCapabilities.fixed` declares a polarity fixed by the wiring, for a
  device whose inversion can be neither read nor switched. It is legal only when
  inversion is neither readable nor writable, must be `1` or `-1`, and must agree
  with `default`.

### Changed

- `VoltageGainCapabilities.__bool__` and `InversionCapabilities.__bool__` count a
  fixed declaration, so a group with a fixed gain or fixed polarity is not an
  empty group even though its access bits are absent. `supports_gain` and
  `supports_invert_output` therefore stay `True` for a fixed declaration;
  `can_set_gain` and `can_set_invert_output` remain `False`.
- The EBIC_ADC booster now declares its gain non-readable (`fixed_gain = 2.5`,
  the board's circuit-fixed gain). `default_gain` is retained for one release
  because deployed consumers still read it.

### Notes

- A driver's `state.gain` stays `None` when the gain is fixed: the state carries
  measurements only, and the hardware constant is the
  `capabilities.gain.fixed_gain` declaration, not a reading.
