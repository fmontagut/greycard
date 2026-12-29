# Film reference white balance

When Film is on, a real film stock does not adapt to the scene's light the way a camera's auto white balance does: daylight film (D55) goes warm under tungsten lamps and cool in open shade, while tungsten film (Vision3 200T / 500T, `T`) goes neutral under lamps and blue in daylight.

Issue #1078 adds a live **Film reference** white balance option (`WhiteBalance::FilmReference`) so a raw can be white-balanced to the active film stock's taking light rather than the camera's recorded white.

## Model and sidecar format

`WhiteBalance::FilmReference` is stored as a mode of its own (`"mode": "film_reference"` under `white_balance`), with no temperature or tint numbers alongside it. Because `WhiteMode` already carries `#[serde(other)] Unknown`, older builds read it as `As shot` without rejecting the sidecar.

Storing the mode rather than snapping the sliders to a fixed temperature means switching film stocks — for instance from a daylight stock (`D55`, ~5503 K) to a tungsten cine stock (`T`, ~2813 K) — updates the white balance automatically with no hardcoded table.

## Resolution and fallbacks

`greycard_engine::film::reference_temp_tint` reads `profile.reference_illuminant` from the loaded film pack, computes its CIE 1931 2° chromaticity via `greycard_film::spectra::xy`, and converts `(x, y)` to `(cct, duv)` through `greycard_core::color::xy_to_temp_tint`.

In `stages()`, `WhiteBalance::FilmReference` resolves to `WhitePoint::TempTint(tt)` on color raws when Film is active and the pack has the stock, and falls back to `WhitePoint::AsShot` when:

- Film is switched off, or the film pack / stock is unavailable;
- the input is a non-raw picture or a monochrome sensor frame;
- Negative conversion is active (which always develops the scan at `As shot` and applies white balance on the positive).

## UI behavior

To start opt-in and keep the change small, **Film reference** appears as a switch below **As shot** in the Color panel's White Balance section whenever Film is on and known on a raw, and no Negative converts:

- Switching **Film reference** on turns **As shot** off and shows the active stock's Temperature and Tint on the sliders.
- Switching **Film reference** off returns to **As shot** so flipping the switch compares the two directly.
- Dragging Temperature or Tint (or using Auto, Neutral, or a preset) turns **Film reference** off and switches to `Custom`, starting from the stock's light when dragging a slider.
- Turning Film off, or a Negative's conversion on, falls back visually to **As shot** while preserving `WhiteBalance::FilmReference` in the edit, which comes back with Film on and the conversion off if the white balance was not changed. The masks' own white balances are then taken from the scan's As shot white, as the export takes them.

Keeping `WhiteBalance::FilmReference` as a first-class mode in `greycard-edit` and `greycard-engine` means any future White Balance menu refactor can expose it as a single entry without changing the engine or sidecar format.
