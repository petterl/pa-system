# Contract: Filter definitions and chime assets

Both live in `assets/` in the repository and are copied to `/var/lib/pa-hub/assets/` by the
install script. The hub rescans at start and on `POST /api/themes/rescan` (FR-006).

## Chimes: `assets/chimes/<id>.<ext>`

- `<id>` is a slug (`[a-z0-9-]+`) and becomes the chime id; the display name is the slug with
  dashes replaced by spaces unless a sidecar `<id>.yaml` with `name:` exists.
- Any format ffmpeg decodes; mono or stereo; at most 5 s.
- The chime is played unprocessed before the filtered message (FR-003). It is not passed through
  the filter so that chimes sound the same across themes.

## Filters: `assets/filters/<id>.yaml`

```yaml
# assets/filters/old-ferry-pa.yaml
name: Old ferry PA
description: Narrow, overdriven tannoy with a hint of engine-room hum
# ffmpeg filter graph. The message arrives on [in]; the graph MUST produce [out].
# Generator sources (anoisesrc, sine, ...) may be added and mixed in.
filtergraph: >
  anoisesrc=color=pink:amplitude=0.015:duration=25[noise];
  [in]highpass=f=300,lowpass=f=3400,
  acompressor=threshold=-20dB:ratio=6:attack=3:release=80,
  aecho=0.7:0.4:40|90:0.25|0.15[voice];
  [voice][noise]amix=inputs=2:duration=first:normalize=0[out]
output_gain_db: 2.0   # optional make-up gain applied after the graph, default 0
```

Rules:
- `name` and `filtergraph` are required; `description` and `output_gain_db` are optional.
- The graph is inserted verbatim into one `-filter_complex` string. The hub maps the decoded
  message to `[in]` and expects `[out]`; it then concatenates the chime, applies
  `output_gain_db`, resamples to 48 kHz 16-bit stereo and writes the WAV. Filter authors never
  touch sample rate or channel layout.
- A `clean` filter (`filtergraph: "[in]anull[out]"`) ships with the system.
- Validation at load (`hub/src/pa_hub/audio/filters.py`): YAML schema, slug id, then a dry-run
  render of a 1 s sine fixture. A filter that fails is listed in the rescan response and hidden
  from the theme picker; it never breaks a session.

## Rendering command (reference, implemented in `audio/render.py`)

```bash
ffmpeg -y -i chime.wav -i message.webm \
  -filter_complex "[1:a]aformat=sample_rates=48000:channel_layouts=stereo[in];<filtergraph>;[out]volume=<gain>dB[msg];[0:a]aformat=sample_rates=48000:channel_layouts=stereo[ch];[ch][msg]concat=n=2:v=0:a=1[final]" \
  -map "[final]" -ar 48000 -ac 2 -sample_fmt s16 rendered.wav
```

## Validation of uploads (reference, `audio/validate.py`)

`ffprobe -show_entries format=duration -of json` for duration; `ffmpeg -af volumedetect` for the
mean level. Reject when duration is less than 0.5 s or greater than 20 s, or when the mean volume
is below -50 dB (treated as "empty").
